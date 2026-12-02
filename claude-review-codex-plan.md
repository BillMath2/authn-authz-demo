# Identity Lab: Merged AuthN/AuthZ Plan

**Date:** 2026-11-24
**Status:** Merged plan. No application or infrastructure exists yet.
**Inputs:** [codex-authn-authz-plan.md](codex-authn-authz-plan.md) (base) and [claude-authn-authz-plan.md](claude-authn-authz-plan.md), after Claude's review of the Codex plan.
**Scope:** a Python application with a GUI demonstrating SAML/SSO, SCIM, OAuth, OIDC, token authentication, and multi-tenant access control.

Items marked † are version- or tenant-specific and must be confirmed in Phase 0 or at setup.

---

## 0. Review summary

The Codex plan is the base. It is stronger on scope discipline, identity linking, data modelling, and web-app hardening. It also correctly stated Entra licensing, which the Claude plan got wrong. Most of its structure is kept unchanged. The decisions below differ from either input:

| Topic | Codex plan | Claude plan | Merged decision | Why |
|---|---|---|---|---|
| GUI | Web: FastAPI + Jinja2 + HTMX | PySide6 desktop + FastAPI | **Web (Codex)** + a small CLI native client | SAML/OIDC are browser protocols; the desktop shell added Qt/asyncio and an event-stream layer for little gain. The CLI covers the native-client patterns (PKCE loopback, device flow) cheaply. |
| SSO across apps | Portal + Reports | Not demonstrated | **Portal + Reports (Codex)** | SSO is a cross-app behaviour; it needs two relying parties. |
| Platform IdP | authentik | Keycloak | **Keycloak 26.8.x** | Its API audience mappers and token `typ` claim let the Resource API validate JWTs locally (the RFC 9068 pattern). With authentik, Codex had to require introspection on every API call to tell access tokens from ID tokens. Keycloak also has device flow and token exchange built in. |
| authentik | Default IdP | Optional SCIM pusher | **Core, as the offline "customer-owned IdP" for tenant Contoso** (SSO + SCIM push) | Gives an offline, repeatable SCIM lifecycle, and the same directory handles both SSO and provisioning, so identity linking is realistic. The Resource API doesn't accept authentik-issued tokens in the core, which avoids the introspection problem. |
| Customer-owned IdPs | Deferred to "later" | Core | **Core**: tenant Contoso via authentik (local) or your Entra tenant | Routing logins to a customer's own IdP and trusting several issuers is the defining B2B multi-tenant problem. |
| Entra | Optional profile | Main track (licensing wrong) | **Main hosted track**, with Codex's licensing: users on Free, groups need P1 | You already have a tenant. |
| Hostnames | `*.identity.test` for IdP and apps | `idp.test` vs `app.test` | **IdPs on a different registrable domain from the apps** | `portal.identity.test` and `idp.identity.test` are the same site, which hides the cross-site SAML POST cookie problem that Codex itself warns about. |
| Public exposure (hosted IdPs) | Callbacks/ACS/metadata on public origins | Only `/scim/*` | **Only `/scim/*` through the tunnel** | OIDC and SAML responses travel through the user's browser, which resolves `.test` locally. Only SCIM is called server-to-server from the cloud. |
| Device flow, token exchange | Later extensions | Core | **Core** (small) | Keycloak supports both natively; they are central OAuth concepts. |
| RLS, OPA, DPoP, PAR, SLO, back-channel logout, step-up | Later | Core | **Later (Codex)** | Keep the first release achievable. Tenant IDs are in the schema from day one, so RLS can be added later without a redesign. |

---

## 1. Recommended approach

Build a **browser-based GUI with a Python FastAPI backend**. Use **Keycloak in Docker Compose as the platform IdP**, **authentik in Docker Compose as a customer-owned IdP**, and **your Microsoft Entra ID tenant as the main hosted customer IdP**. Okta Integrator Free is an optional second hosted profile.

The fictional SaaS product is **Identity Lab**, with three customer tenants:

| Tenant | Identity model | IdP | Onboarding | What it teaches |
|---|---|---|---|---|
| **Acme** | Shared platform IdP, Keycloak **Organization** `acme` | Keycloak realm `platform` | JIT from organization membership | IdP-hosted tenants; tenant bound to the token by organization |
| **Globex** | Shared platform IdP, Organization `globex` | Keycloak realm `platform` | JIT | Same person (Carol) with different roles per tenant |
| **Contoso** | **Customer-owned IdP** (bring your own IdP) | Profile `contoso-local` = **authentik**, or profile `contoso-entra` = **your Entra tenant** | **SCIM provisioned-only** | Per-tenant federation, multi-issuer trust, SCIM lifecycle, JIT vs SCIM contrast |

The Contoso tenant has exactly one active directory profile at a time. Switching profiles resets Contoso's tenant data, because identities from different directories must never be merged.

Each user-facing piece is a small application:

- **Portal:** the main GUI.
- **Reports:** a second app for showing SSO, which also exposes a small API used as the token-exchange target.
- **Resource API:** the bearer-token API and the SCIM endpoints.
- **CLI:** a public native client.

The lab shows both the user experience and the mechanics: redirects, validated identity, provisioning changes, token checks, and the exact reason each authorization decision allowed or denied an action.

### What each concept contributes (from Codex)

| Concept | Question it answers | Application responsibility |
|---|---|---|
| SAML | Who authenticated at the enterprise IdP? | Act as a SAML service provider; validate the response/assertion and establish an app session. |
| SSO | Can the same IdP session sign the user into another application? | Separate app sessions redirecting to a shared IdP. SSO is a behaviour, not a protocol. |
| OIDC | Who signed in through an OAuth-based identity flow? | Act as an OIDC relying party; validate the ID token and login transaction. |
| OAuth | What delegated or machine access was granted to an API? | Act as OAuth client and protected resource; enforce scopes and app policy. OAuth alone is not login. |
| SCIM | Which accounts and groups should exist, and are they active? | Expose a provisioning API the IdP calls. SCIM does not sign users in. |
| Token authentication | What credential accompanies this request, and is it valid? | Distinguish session cookies, ID/access/refresh tokens, and app API tokens. JWT is a format, not a policy. |
| Multi-tenant authorization | Can this principal do this action on this customer's resource? | Enforce membership, roles, ownership, scopes, and tenant isolation on the server. |

---

## 2. Identity providers

| Provider | Role in the lab | Capabilities used | Constraints |
|---|---|---|---|
| **Keycloak 26.8.x** (Docker) | Platform IdP for Acme and Globex; OAuth authorization server for the Resource API | OIDC, SAML, auth code + PKCE, client credentials, **device grant**, **standard token exchange** (26.2+), introspection, revocation, Organizations (26.0+), audience mappers | Native SCIM in 26.8 is **inbound only** (Keycloak as SCIM server). It doesn't push to apps. |
| **authentik** (Docker) | `contoso-local`: offline customer-owned IdP | SAML, OIDC, **outbound SCIM provider** (static bearer token) | Use ≥ 2026.5 so grant types can be restricted per provider † (Codex's research). The OAuth-authenticated SCIM mode is Enterprise. authentik-issued access tokens are **not** accepted by the Resource API in the core (see §6.D). |
| **Microsoft Entra ID** (your tenant) | `contoso-entra`: real enterprise customer IdP | OIDC (app registrations), exposed API scopes and app roles, SAML (non-gallery enterprise app), **SCIM user provisioning** | **Free:** OIDC, SAML, SCIM *user* provisioning; apps assigned to individual users. **P1:** group provisioning, group assignment, Conditional Access. No RFC 7662 introspection; OBO is Entra's counterpart to RFC 8693. |
| **Okta Integrator Free** (optional) | Second hosted dialect | SSO, Lifecycle Management (SCIM), API Access Management (custom authorization server) | Per Codex: 10 active users, possible deactivation after 90 days without sign-ins, business-email signup † |

**Why Keycloak and not authentik for the platform:** in authentik, access tokens and ID tokens can't be reliably told apart by local validation alone. Codex's plan therefore required JWT verification **and** introspection on every API call, failing closed when the IdP is unreachable. That is a workaround, not the pattern to teach as the baseline. In Keycloak, an audience mapper puts the API's audience only in access tokens, and the `typ` claim distinguishes `Bearer`, `ID`, and `Refresh` tokens †. That allows standard local validation, with introspection as an optional mode for showing revocation.

---

## 3. Application architecture

One repository, one modular Python codebase, four small runtime entry points (Portal, Reports, Resource API, CLI). Domain services and policy code are shared. Each app keeps its own sessions and protocol registrations.

```mermaid
flowchart LR
    B[Browser] --> P[Portal GUI]
    B --> R[Reports GUI + Reports API]
    B <-->|OIDC / SAML| K[Keycloak realm platform<br/>Acme, Globex]
    B <-->|OIDC / SAML| C[Contoso IdP<br/>authentik or Entra]
    P -->|code exchange, token exchange| K
    P -->|code exchange| C
    P -->|access token| A[Resource API]
    P -->|exchanged token, aud=reports-api| R
    L[CLI native client<br/>PKCE loopback, device flow] -->|access token| A
    M[Machine client] -->|client-credentials token| A
    C -->|SCIM users and groups| S[SCIM endpoint]
    P --> Z[Authorization service]
    R --> Z
    A --> Z
    S --> D[(App PostgreSQL)]
    Z --> D
```

A SAML session authorizes GUI operations through the policy service. It does **not** become an OAuth access token. The API Explorer uses a separately obtained OAuth credential, as in the Codex plan.

### Technology choices

| Layer | Choice | Reason |
|---|---|---|
| Runtime | Python 3.12, pinned patch (3.13 if the Phase 0 spike shows the SAML/XML wheels are fine) | Conservative for `xmlsec`/`lxml` |
| Web/API | FastAPI + Uvicorn | Explicit protocol routes, dependency-based auth, inspectable API |
| GUI | Jinja2 + HTMX + small local CSS | Python-centred, normal browser redirects, no frontend build |
| OAuth/OIDC | Authlib + HTTPX | Established protocol handling, Starlette integration |
| SAML | `python3-saml`, strict mode, Linux container only | Contains the `xmlsec`/`libxml2` dependency |
| JWT | PyJWT[crypto] | Explicit algorithms, issuer/audience/time checks, controlled JWKS |
| Persistence | PostgreSQL + SQLAlchemy 2 + Alembic | Tenant constraints, transactions, provisioning state, audit |
| Sessions | Server-side PostgreSQL table; cookie holds only an opaque ID | Immediate invalidation (needed for SCIM deactivation) |
| SCIM | Dedicated FastAPI module, typed Pydantic schemas | Explicit SCIM contract, not generic JSON CRUD |
| CLI | Typer + HTTPX + `truststore` | Native public client on the Windows host; trusts the mkcert root from the Windows store |
| Ingress | Caddy, mkcert certificates | One HTTPS name set for browser, host, and containers |
| Dev | `uv`, pytest, Playwright, Ruff | Locked deps, protocol tests, browser flows |

Starlette's default session middleware stores readable signed-cookie data, so it is not used for tokens. Persisted refresh tokens are encrypted, and client secrets stay on the backend.

### Repository layout

```text
authn-authz-demo/
  claude-authn-authz-plan.md        # input
  codex-authn-authz-plan.md         # input
  claude-review-codex-plan.md       # this merged plan
  pyproject.toml
  uv.lock
  .env.example
  compose.yaml
  src/identity_lab/
    portal.py                       # main GUI
    reports.py                      # second RP (SSO) + Reports API (token-exchange target)
    resource_api.py                 # bearer API + SCIM routes
    cli.py                          # native public client: PKCE loopback, device flow
    config.py
    authn/
      oidc.py
      saml.py
      sessions.py
      tokens/                       # validation profiles (keycloak, entra), introspection, app API tokens
      providers/                    # keycloak / authentik / entra / okta adapters
    identity/linking.py             # issuer+subject, NameID, SCIM externalId rules
    authz/  context.py  policies.py  roles.py
    tenants/  resolver.py  connections.py
    scim/  schemas.py  routes.py  filters.py  service.py
    domain/                         # projects, reports, memberships
    db/                             # models, tenant-scoped repositories
    audit/
    lab/                            # trace capture, attack gallery (LAB_MODE only)
    templates/
    static/
  migrations/
  infra/
    proxy/Caddyfile
    keycloak/realms/platform-realm.json
    authentik/blueprints/contoso-local.yaml
    entra/entra-setup.ps1           # Graph PowerShell; creates Lab-* objects
    hosted/okta.md
  scripts/  bootstrap.ps1  doctor.ps1  seed.py  reset-demo.py
  tests/  unit/  integration/  protocol/  security/  e2e/
  docs/  setup-local.md  setup-entra.md  setup-okta.md  demo-scenarios.md  troubleshooting.md
```

Vendor-specific claim shapes stay in `providers/` adapters. Authorization code must not depend on one vendor's group claim format.

### Routes and registrations

The IdPs live on different registrable domains from the apps, so every IdP-to-app hop is genuinely **cross-site**.

| Purpose | Example |
|---|---|
| Portal OIDC callback | `https://portal.lab.test/auth/oidc/{connection}/callback` (e.g., `acme-kc`, `contoso-entra`) |
| Reports OIDC callback | `https://reports.lab.test/auth/oidc/{connection}/callback` |
| Portal SAML ACS / metadata | `https://portal.lab.test/auth/saml/{connection}/acs` and `/metadata` |
| SAML SP entity ID | `urn:identity-lab:portal:{tenant}` |
| Business resource | `https://api.lab.test/api/tenants/{tenant}/projects/{project_id}` |
| Reports API (exchange target) | `https://reports.lab.test/api/tenants/{tenant}/summary` (accepts only `aud=reports-api`) |
| SCIM base (local) | `https://api.lab.test/scim/{connection}/v2` |
| SCIM base (hosted IdP) | `https://<tunnel-host>/scim/contoso-entra/v2` |
| Keycloak | `https://keycloak.test/realms/platform` |
| authentik | `https://authentik.test` |

**Keycloak (`platform` realm):**
- **Clients:** `portal` and `reports` (confidential, auth code + PKCE, `organization:<alias>` scope so tokens are bound to one tenant †), `identity-lab-cli` (public, PKCE, device grant, loopback redirect), `acme-report-service` (client credentials only), and per-tenant SAML clients `urn:identity-lab:portal:acme` and `urn:identity-lab:portal:globex`.
- **Audiences:** mappers add `identity-lab-api` to access tokens. Token exchange to `reports-api` is permitted only for `portal`.
- **Grants:** unused grants are disabled per client.
- **Signing:** asymmetric signing keys only.

**authentik (`contoso-local`):**
- OIDC providers for Portal and Reports, and a SAML provider for Portal.
- A SCIM backchannel provider to `https://api.lab.test/scim/contoso-local/v2`.
- Grants are explicitly restricted; service accounts are excluded from SCIM.

**Entra (`contoso-entra`):** see §5.4.

---

## 4. GUI layout

Web app with a left navigation bar, a persistent tenant/account header, and an expandable protocol trace panel (Codex layout).

```text
+----------------------------------------------------------------------------+
| Identity Lab | Customer: Contoso | Signed in: Erin | Connection: entra   |
+-------------------+--------------------------------------------------------+
| Overview          | Scenario title and learning objective                  |
| Sign-in and SSO   |                                                        |
| OAuth API Lab     | Controls -> Result -> Why allowed / denied             |
| Token Inspector   |                                                        |
| Provisioning      | Current identity, tenant, roles, and resource          |
| Tenant Access     +--------------------------------------------------------+
| Attack Gallery    | Expand: protocol sequence and validation steps         |
| Audit Timeline    | Secrets redacted; correlation ID visible               |
| Lab Setup         |                                                        |
+-------------------+--------------------------------------------------------+
```

| Screen | Controls and visible results |
|---|---|
| Overview | Environment health, active Contoso profile, scenario checklist, expected outcomes |
| Sign-in and SSO | Pick tenant/connection; sign in via OIDC or SAML; launch Reports; show independent app sessions; local vs IdP logout |
| OAuth API Lab | Choose read/write scopes; authorize; call fixed demo endpoints; machine client; **token exchange to Reports API**; CLI device-flow instructions |
| Token Inspector | Masked token metadata; separate panels for decoding, signature, claims, introspection (optional mode), and authorization; labels ID/access/refresh/session/API/SCIM credentials |
| Provisioning | Users, groups, external IDs, active state, last sync, inbound SCIM requests, before/after diff. IdP edits stay in the IdP console. |
| Tenant Access | Per-tenant membership/role matrix, project ownership, positive and negative cross-tenant scenarios |
| **Attack Gallery** | Operator-only, `LAB_MODE` only: replayed/unsigned/wrong-audience SAML, token substitution, `alg` confusion, cross-tenant IDOR, spoofed tenant parameters, SCIM credential/path mismatch. Each must fail with the reason shown. |
| Audit Timeline | Correlated authN, token, provisioning, and authZ events with denial reasons and policy version |
| Lab Setup | Issuers, callbacks, SAML metadata, SCIM base URLs, certificate health, connection tests. Operator-only. |

**Web hardening (from Codex, unchanged):**
- **Tenant selector:** it expresses requested context and never grants membership. After sign-in, show only authorized tenant choices, and re-check them on every request.
- **CSRF:** cookie-authenticated mutations (including HTMX requests, logout, and tenant switching) need CSRF tokens and origin checks. Never use GET for mutations.
- **Sessions:** rotate the session ID on login and on privilege or context changes. Enforce idle and absolute expiry.
- **Bearer API:** never falls back to a browser session.
- **CORS:** closed.
- **Requests and traces:** limit request size, redact `Authorization` headers, and escape XML/JSON traces.
- **Operator-only actions:** machine-client execution, API-token management, resets, and identity-trust changes.
- **API Explorer:** fixed destinations only, never an arbitrary URL field.
- **Token decoding:** never send tokens to public decoding websites.

---

## 5. Environment setup

### 5.1 Machine and services

Windows 11 with Docker Desktop (WSL2), Compose v2, Git, a current browser, and `uv`. The apps run in Linux containers. Host Python is needed only for the CLI.

Plan for **16 GB RAM** with **6–8 GB allocated to Docker** and about **15 GB free disk**. These are lab estimates (Codex), not vendor minimums.

| Service | Address | Purpose |
|---|---|---|
| `proxy` (Caddy) | `:443` on loopback | TLS and routing; network aliases for every hostname |
| `portal` | `https://portal.lab.test` | Main GUI, OIDC callback, SAML ACS/metadata |
| `reports` | `https://reports.lab.test` | Second RP (own host-only cookie) + Reports API |
| `api` | `https://api.lab.test` | Business API + SCIM |
| `keycloak` | `https://keycloak.test` | Platform IdP |
| `authentik-server`, `authentik-worker` | `https://authentik.test` | Contoso-local IdP + SCIM provisioner (no Docker socket mount, no Redis on current releases) |
| `postgres` | internal only | Separate databases and credentials for app, Keycloak, authentik |
| `cloudflared` (profile `hosted`) | named tunnel | Exposes **only** `/scim/*` for Entra/Okta |

### 5.2 Network and TLS

1. **Hosts file** (bootstrap adds it, elevated):
   `127.0.0.1 portal.lab.test reports.lab.test api.lab.test keycloak.test authentik.test`
   - `lab.test`, `keycloak.test`, and `authentik.test` are different sites, so the SAML cookie behaviour matches production.
   - Portal and Reports share `lab.test` (same company), but each uses host-only cookies.
2. **Certificates:** `mkcert -install`, then issue certificates for all five names. Keep TLS verification on everywhere.
3. **Container trust:**
   - Python containers: add the mkcert root to the system bundle.
   - Keycloak: `KC_TRUSTSTORE_PATHS`.
   - authentik: needs the mkcert root to call the SCIM endpoint.
   - CLI on the host: `truststore`.
   - Never commit `rootCA-key.pem`.
4. **Same names inside Docker:** give the proxy network aliases for every hostname, so containers resolve the **same HTTPS names**. The `iss` value is then identical everywhere. Never substitute an internal Docker URL for a configured issuer.
5. **Exposure:** publish only the proxy, on loopback. Databases and raw app ports stay internal. Forwarded headers are trusted only from the proxy.
6. **Time:** keep clocks synced. Store UTC and display local time.

### 5.3 Bootstrap contract (from Codex)

`.env.example` has placeholders only. Secrets and private keys are generated locally, gitignored, and loaded at runtime.

| Category | Required values |
|---|---|
| Application | Public base URLs, DB URL, session key material, trusted hosts/proxy |
| OIDC per connection | Trusted issuer + discovery URL, client ID, secret reference, callback, permitted scopes, expected API audience, **validation profile** |
| SAML per connection | SP entity ID/ACS, trusted IdP entity ID/metadata/signing certs, SP key reference, identifier/attribute mapping |
| SCIM per connection | Base URL, bearer-token **hash**, fixed tenant/connection binding, allowed operations |
| Machine client | Client registration, secret reference, expected subject, tenant and scope grants |
| Entra | `ENTRA_TENANT_ID`, API/Portal/Reports/CLI client IDs, secret references, onboarded-`tid` allow-list |

- **`bootstrap.ps1`:** generates secrets → starts the pinned stack → migrates → imports the Keycloak realm and authentik blueprint → seeds synthetic data → prints URLs.
- **`doctor.ps1`:** checks TLS, DNS from host **and** containers, issuer consistency, metadata, DB health, and SCIM reachability, without printing secrets.
- **`reset-demo.py`:** resets only scenario data. A full destructive reset is a separate, explicit command.

### 5.4 Entra tenant setup (`contoso-entra`)

**Step 0: licence and hygiene**
- **Licence:** check Entra admin center → Overview / Licenses.
  - **Free:** OIDC, SAML, and SCIM *user* provisioning; you assign the app to individual users.
  - **P1** (included in M365 Business Premium, E3, and E5): group assignment, group provisioning, and Conditional Access.
- **Tenant:** prefer a separate lab tenant. If you use your existing tenant:
  - prefix every object with `Lab-`
  - use cloud-only `lab-*@<tenant>.onmicrosoft.com` users
  - scope assignment and provisioning to lab users (or lab groups with P1)
  - grant admin consent only to the lab registrations
  - delete everything when finished

**Objects** (created by `infra/entra/entra-setup.ps1` via Microsoft Graph PowerShell):
1. **`Lab-IdentityLab-API`**
   - Exposes `api://<id>` with scopes `projects.read` and `projects.write`.
   - App roles `Tenant.Admin`, `Editor`, `Viewer`.
   - `requestedAccessTokenVersion: 2`.
   - Registered **separately** from the clients, so that ID tokens (`aud` = client) and access tokens (`aud` = API) are distinguishable.
2. **`Lab-IdentityLab-Portal`** and **`Lab-IdentityLab-Reports`**
   - Web, confidential.
   - Exact redirect URIs (Entra has no wildcards).
   - Start **single-tenant**, as Codex sequences it.
3. **`Lab-IdentityLab-CLI`**
   - Public client with the `http://localhost` redirect.
   - Device code enabled, but tenant Conditional Access may block it †.
4. **`Lab-Contoso-SAML`** enterprise app (non-gallery)
   - Identifier `urn:identity-lab:portal:contoso`, Reply URL = the Portal ACS for `contoso-entra`.
   - NameID `user.objectid` (persistent).
   - Its App Federation Metadata URL is imported into the connection.
5. **Provisioning** on the same enterprise app
   - Tenant URL `https://<tunnel-host>/scim/contoso-entra/v2`, secret = the connection's SCIM token.
   - Map **`objectId → externalId`**, so SCIM users link to the OIDC `oid` and the SAML NameID.
   - Scope = assigned users only.
   - Use **Provision on demand** for live demos; the regular cycle is roughly 40 minutes.
6. **Later:** switch Portal/API to **multi-tenant**, validate `iss` = `https://login.microsoftonline.com/{tid}/v2.0` with `tid` in the onboarded allow-list, and demonstrate rejecting a non-onboarded tenant (a second free Entra tenant helps †).

**Tunnel:** use a **named** Cloudflare tunnel, so the Tenant URL stays stable.
- Caddy routes only `/scim/*` on the tunnel host.
- No interactive auth page sits in front of SCIM.
- SCIM is rate-limited.
- Turn the tunnel off when you're not demoing.

### 5.5 Okta (optional)

Follow the Codex plan's Okta steps, with one change: **only SCIM goes through the public tunnel**. OIDC callbacks and the SAML ACS keep their `.test` URLs. Use the **custom** authorization server (`/oauth2/default`) with an explicit API audience, scopes, and an access policy. Tokens from the org authorization server are for Okta's own APIs, not ours.

---

## 6. Protocol implementation and demo flows

### A. OIDC login and SSO
- **Login transaction:**
  - The backend starts auth code + PKCE S256 with `state` and `nonce`.
  - The transaction is bound to the chosen tenant/connection and the initiating browser, single-use and short-lived.
  - The backend exchanges the code.
- **Validation:** check issuer, signature, audience, expiry, nonce, and `azp` before creating the session.
- **Shared platform tenants:**
  - Request `organization:<alias>` from Keycloak, and require the token's organization to match the selected tenant.
  - Switching tenant starts a **new target-bound transaction**. The IdP session may satisfy it silently through SSO, but tokens are never relabelled.
- **Demo:** Carol signs into Portal (Acme), opens Reports, and gets a redirect but no credential prompt. Two independent app sessions now exist. Local logout removes one of them, and global logout is explained as depending on each app's logout integration.

### B. SAML login
- **Endpoints:** per-connection metadata, login, and ACS. HTTP-Redirect request, HTTP-POST response.
- **Identity:** persistent NameID with a documented immutable-identifier mapping.
- **Validation:** strict toolkit validation of issuer, signatures, audience/recipient/destination, time conditions, and `InResponseTo`. The response and assertion IDs go into a replay store. Never hand-write XML signature verification.
- **Cross-site POST:** a separate short-lived `Secure; HttpOnly; SameSite=None` correlation cookie is bound to the server-side AuthnRequest and a one-time RelayState. Ordinary sessions stay host-only `SameSite=Lax`.
- **Targets:** Keycloak (Acme, Globex), authentik (`contoso-local`), Entra (`contoso-entra`). One SP implementation, three IdPs.
- **Demo:** request/response sequence, validated attributes, resulting session. Then expired, replayed, unsigned, wrong-audience, and wrong-connection assertions are rejected.
- **Later:** IdP-initiated SSO, encrypted assertions, Single Logout.

### C. OAuth: delegated, machine, native, exchange
- **Delegated:**
  - Tenant-owned project endpoints require scopes, and consent is visible.
  - A read token can't write. A write scope still needs a role that permits writing. **Scope never enlarges role, and role never enlarges the tenant boundary.**
- **Machine:**
  - `acme-report-service` has `client_credentials` only.
  - It maps to a local **service principal** with a narrow Acme grant. It is not a human member.
- **Native (CLI):**
  - `identity-lab login` does auth code + PKCE via the system browser and a loopback redirect.
  - `identity-lab login --device` runs the device authorization grant.
  - The CLI holds no client secret.
- **Token exchange:**
  - Portal's backend exchanges the user's access token at Keycloak for a token with `aud=reports-api` and calls the Reports API.
  - The inspector shows `aud`/`azp`/`scope` before and after.
  - Reports rejects the original, un-exchanged token.
  - Entra's OBO flow is described as the vendor counterpart.
- **Disabled:** implicit and password grants, plus every unused grant per client. Machine secrets never reach HTML or browser storage.

### D. Tokens and validation profiles

| Credential | Used at | Validation / teaching point |
|---|---|---|
| Session cookie | Portal, Reports | Opaque ID resolved server-side; not an access token |
| ID token | OIDC login | Identity evidence for the client; rejected by APIs |
| JWT access token | Resource API, Reports API | Per-issuer **validation profile** (below) + scopes + current local authorization |
| Refresh token | Backend → IdP | Never accepted by any API |
| App-issued opaque API token | Comparison endpoint | High-entropy, stored hashed, tenant/action-scoped, expiring, revocable |
| SCIM bearer token | One SCIM connection | Separate namespace; can't call business APIs or select another tenant |

**Validation profiles.** The issuer is read from the unverified token **only** to select a profile from a closed allow-list. Discovery or JWKS URLs are never fetched from token contents.

| Profile | Checks |
|---|---|
| **Keycloak platform** | `alg` ∈ {RS256, ES256}; `iss` exact; `aud` ∋ `identity-lab-api` (or `reports-api` at Reports); `typ` claim = `Bearer` †; `azp` ∈ allowed clients; time claims with skew; `organization` = requested tenant; then local membership and policy. Keycloak refresh tokens are HS-signed and fail the algorithm allow-list †. |
| **Entra** | `iss` = `https://login.microsoftonline.com/{tid}/v2.0`; `tid` in the onboarded allow-list; `ver` = `2.0`; `aud` = the API app (separate from client apps); `scp` (delegated) or `roles` (app); identity key = `tid`+`oid`, never `email`; groups **overage** handled (prefer app roles) |
| **authentik** | **Not accepted in the core.** If added later, use Codex's profile: JWT verification **plus** introspection, with the expected client and fail-closed behaviour. |

- **Introspection mode:** an inspector toggle for the Keycloak profile, so revocation takes effect visibly and immediately. The default is local validation with short access-token lifetimes (about 5 minutes).
- **Failures:** if the IdP is down during introspection, protected operations are denied with a dependency error. There is no silent fallback.
- **Demo:** expiry, altered token, wrong issuer/audience, missing scope, ID-token and refresh-token substitution, revocation (introspection mode), signing-key rotation, opaque-token revocation, `alg: none` and RS/HS confusion. JWT payloads are encoded, not encrypted. Local logout does not revoke issued access tokens.

### E. SCIM provisioning

Direction: **customer IdP (authentik or Entra) → Python SCIM service → app membership.** Each connection has its own base URL and credential. The credential resolves to one fixed connection and tenant, and the path must agree with it.

**Interoperability subset (from Codex)**
- **Discovery:** `ServiceProviderConfig`, `Schemas`, `ResourceTypes`.
- **Resources:** `Users` and `Groups` with list/get/create/replace/patch/delete.
- **Core fields:** immutable `id`, `externalId`, `userName`, name, emails, `active`, group `displayName`, members.
- **Protocol details:** SCIM media types, schema URNs, list/error envelopes, one-based pagination, uniqueness conflicts.
- **Filters:** equality on `userName`, `externalId`, and group `displayName`. Unsupported filters are rejected explicitly.
- **Updates:** atomic PATCH, including member-removal paths; retry-safe updates and duplicate-create recovery.
- **Capabilities:** advertise only what is implemented. Bulk is off. This is a tested subset, not a conformance claim.

**IdP dialects**
- **authentik:** PUT for user changes, PATCH for membership.
- **Okta:** mostly PUT.
- **Entra:** PATCH-heavy, with known compliance quirks (see Microsoft's known-issues doc).
- Support all three, and record the actual payloads in Phase 0.

**Linking**
- Keys: SCIM `externalId` ↔ OIDC subject (`oid` for Entra) ↔ persistent SAML NameID, set through reviewed mappings.
- Never merge on email. Ambiguous links fail closed.

**Deactivation**
- `active=false` deactivates the account's membership in **that** tenant only.
- It invalidates that tenant's sessions, and every protected request re-checks membership, including requests carrying previously issued tokens.
- Delete leaves an internal tombstone plus audit history.
- **JIT can't resurrect** a deprovisioned membership, and SCIM-managed roles beat stale login claims.

**Demo** (offline with authentik; online with Entra): create Erin → sync → Erin signs in via Contoso's IdP → add a mapped group → gains an action → remove the group → loses it → deactivate → the existing session and API call are both denied. Show the IdP change time and SCIM receipt time separately.
- **Entra Free:** group steps use the authentik profile, Okta, or P1.
- **Entra with P1:** run the whole flow on Entra.

---

## 7. Multi-tenant authorization (Codex model, extended for customer-owned IdPs)

One application database, shared schema, `tenant_id` on every tenant-owned row and in repository methods, uniqueness constraints, cache keys, audit queries, background jobs, and foreign keys. Postgres RLS comes later as a second line of defence.

### Principal and data model

| Entity | Essential fields / invariant |
|---|---|
| Tenant | ID, slug, name, status, **identity model** (shared-platform / customer-owned) |
| IdentityConnection | Tenant, provider type, trusted issuer/entity ID, client/SP registration, **validation profile**, directory mapping, secret refs, active flag (one directory profile per customer-owned tenant) |
| User | Internal immutable ID; email is a profile attribute, never the identity key |
| ExternalIdentity | Connection, issuer, immutable subject (`tid`+`oid` for Entra), protocol, user; unique within its trust context |
| ProvisionedAccount | Tenant, SCIM connection, SCIM ID, `externalId`, user link, active, tombstone |
| Membership | Tenant, user, active, roles, **authoritative source** (JIT vs SCIM) |
| Group / GroupMember | Tenant/connection, immutable external group ID, members; explicit group→role mapping |
| ServicePrincipal / Grant | Trusted issuer/client/subject, active, tenant-specific scopes/actions |
| Project / Report | Tenant, resource ID, owner, classification |
| Session / LoginTransaction | App/tenant/connection binding, expiry, revocation, one-time state |
| API token / SCIM credential | Hash, kind, connection or tenant binding, grants, expiry/revocation |
| AuditEvent | Tenant, principal, action/resource, decision + reason, source, correlation ID, UTC timestamp |

**Connection trust rule:** a tenant accepts identities only from its own configured connections.
- Carol's valid Keycloak identity is **denied** at Contoso, because Contoso trusts only its own directory.
- A Contoso Entra token is denied at Acme.

### Role matrix

| Action in selected tenant | Viewer | Editor | Tenant admin | Machine reader |
|---|---:|---:|---:|---:|
| Read projects/reports | Yes | Yes | Yes | With read scope/grant |
| Create project | No | Yes | Yes | No |
| Edit own project | No | Yes | Yes | No |
| Edit another user's project | No | No | Yes | No |
| View tenant membership/audit | No | No | Yes | No |
| Configure identity trust or SCIM credentials | No | No | No | No (lab operator only) |
| Access another tenant without a grant | No | No | No | No |

Group names never grant privileges by themselves. Known external group IDs are mapped to roles explicitly.

### Evaluation order

```text
valid credential (per-issuer validation profile) and active principal
  -> connection is trusted by the requested tenant
  -> token tenant binding (organization claim / issuer / tid) equals requested tenant
  -> active human membership or machine grant exists
  -> resource belongs to that tenant
  -> role permits action and ownership/attribute conditions pass
  -> required scope passes (token-authenticated requests)
  -> allow and record the decision
```

- A syntactically valid tenant ID in a header, URL, claim, or form field is never sufficient on its own.
- Status codes:
  - **401** for an invalid credential.
  - **403** for insufficient permission in an accessible context.
  - **404** where revealing another tenant's object would leak its existence.
- The audit log keeps the specific reason in every case.

### Seed identities

| Identity | Directory | Acme | Globex | Contoso | Demonstrates |
|---|---|---|---|---|---|
| Alice | Keycloak `platform` | Tenant admin | — | — | Admin stays within Acme |
| Bob | Keycloak `platform` | Editor | — | — | Edits own projects only |
| Carol | Keycloak `platform` | Viewer | Editor | — (denied) | Same person, different roles; untrusted issuer at Contoso |
| Dave | Keycloak `platform` | — | Tenant admin | — | Second shared-platform tenant |
| Erin | authentik / Entra | — | — | Provisioned via SCIM, initially inactive | Joiner/mover/leaver |
| Frank | authentik / Entra | — | — | Tenant admin via mapped group / app role | Customer admin |
| Carol-collision | authentik | — | — | Viewer | Same email as Carol: must **not** merge |
| Acme report service | Keycloak client | Machine read grant | — | — | Non-human access, cross-tenant denial |

At least two projects per tenant with different owners; duplicate display names included.

---

## 8. Phases and exit criteria

Estimate for one experienced developer: **about 5–7 focused weeks.** That is slightly more than the Codex estimate, because the customer-owned IdP and Entra are in the core. The first runnable demo arrives in Phase 1.

| Phase | Deliverables | Exit criterion |
|---|---|---|
| **0. Feasibility, 2 days** | Pin Keycloak, authentik, and Python/SAML libs; build `xmlsec`; HTTPS with cross-site hostnames; probe Keycloak token claims (`aud`, `typ`, `organization`), authentik SCIM payloads, Entra licence | Real OIDC login on both IdPs; signed SAML parsed; ID/refresh-token substitution rejected locally; authentik SCIM requests observed; cross-site SAML POST cookie confirmed |
| **1. Foundation + OIDC, 3–4 days** | Compose, migrations, GUI shell, Acme/Globex as Organizations, server-side sessions, Portal OIDC, policy service | OIDC login per tenant; Carol sees different roles in Acme vs Globex; cross-tenant request denied |
| **2. SSO + SAML, 3–4 days** | Reports app, separate sessions, SAML metadata/ACS against Keycloak, correlation cookie, replay store | SSO across apps; cross-site SAML POST works; replayed and wrong-connection assertions fail |
| **3. OAuth + tokens, 4–5 days** | Delegated API, machine client, Token Inspector, Keycloak validation profile + introspection toggle, opaque API tokens, **CLI (PKCE loopback + device flow)**, **token exchange → Reports API** | Scope/role/tenant boundaries hold; substitution/expiry/revocation tests pass; exchanged token accepted by Reports, original rejected |
| **4. Customer-owned IdP + SCIM, 5–6 days** | Contoso tenant + connection registry, `contoso-local` via authentik (OIDC, SAML, SCIM push), SCIM server, identity linking, JIT vs provisioned-only, deactivation | Offline: authentik creates/updates/groups/deactivates Erin end to end; Carol is denied at Contoso; email collision doesn't merge |
| **5. Entra track, 3–4 days** | `contoso-entra`: API/Portal/Reports/CLI registrations, Entra validation profile, SAML enterprise app, tunnel + SCIM user provisioning (groups if P1), then multi-tenant + `tid` allow-list | Same app code works with both Contoso profiles; Provision on demand creates and deactivates a user; non-onboarded `tid` rejected |
| **6. Integration + presentation, 3–4 days** | Scenario runner, Attack Gallery, error explanations, doctor/reset, docs | Clean-machine setup runs the walkthrough with no manual DB edits |

Tenant isolation and credential validation are built as each endpoint is added. A phase is complete only when the behaviour is observed, not when a happy-path screenshot exists.

---

## 9. Verification and walkthrough

### Required verification
- **Unit:** tenant resolution, role/ownership decisions, membership state, connection trust, identity linking (including email collision).
- **Protocol:**
  - OIDC `state`/`nonce`/PKCE/replay.
  - SAML signatures/correlation/replay.
  - JWT algorithm/issuer/audience/expiry per validation profile.
  - ID/refresh-token substitution.
  - Token exchange audience.
- **SCIM contract:** pagination/filtering, duplicate creates, PUT/PATCH, group removal, malformed requests, credential/path mismatch, deactivation, retries.
- **Integration:** pinned Keycloak, authentik, and Postgres; real provisioning; introspection; IdP outage; signing-key rotation.
- **Browser (Playwright):** separate app sessions, SSO, cross-site SAML callbacks, role-aware controls, direct API bypass attempts, logout, deactivation.
- **Tenant isolation:** CRUD, group references, machine grants, audit visibility, tenant switching via body/URL/header, cross-issuer attempts.
- **Security regression:** every Attack Gallery item is a test in `tests/security/` and must fail.
- **Hosted (manual):** Entra and Okta smoke tests. The repeatable suite stays local and deterministic.

### 25–35 minute walkthrough
1. **Overview:** environment health; Acme, Globex, Contoso; authentication vs provisioning vs authorization.
2. **OIDC + tenant switch:** Carol signs into Portal (Acme, viewer) and inspects her identity and membership. She switches to Globex and becomes editor through a new target-bound login completed by SSO.
3. **SSO:** open Reports. SSO happens, and the two app sessions stay separate.
4. **SAML:** sign in with SAML in a fresh session. The protocol exchange differs, but the domain policy behaves the same.
5. **Scope vs role:** read API; write with insufficient scope fails; a write scope still can't override the Viewer role.
6. **Machine client:** no browser session, and no way into Globex.
7. **Token exchange:** Portal calls the Reports API with an exchanged token. The original token is rejected there.
8. **Token comparison:** a JWT access token next to an app-issued opaque token. Rejected ID and refresh tokens, and revocation in introspection mode.
9. **CLI device flow** *(optional)*: `identity-lab login --device`, approve in the browser, call the API.
10. **Contoso provisioning:** in authentik (or Entra), provision Erin and add a mapped group. SCIM events arrive, access appears, and Erin signs in through Contoso's IdP.
11. **Leaver:** remove the group, then deactivate Erin. Her existing session and token are denied after the SCIM update.
12. **Cross-tenant attacks:** Carol at Contoso, a Contoso token at Acme, a cross-tenant project ID. Inspect the server-side denial reasons.
13. **Reset:** reset scenario data only and show the setup is reproducible.

---

## 10. Boundaries and later extensions

The first release is a teaching application with real protocol integrations. It is not a new IdP or a production certification.

After the core is reliable, in rough priority order:
1. **Step-up authentication:** Keycloak ACR/LoA with RFC 9470 challenges, and Entra Conditional Access authentication context (P1).
2. **Logout:** OIDC back-channel logout and SAML Single Logout, per provider.
3. **RLS:** PostgreSQL row-level security as a second isolation layer. Demo: disable the app-level check, and RLS still blocks a cross-tenant IDOR.
4. **Policy engine:** OPA (or Cedar/OpenFGA) behind the existing policy-service interface.
5. **Sender-constrained and pushed requests:** DPoP and PAR (Keycloak).
6. **More SAML:** IdP-initiated SSO, encrypted assertions, certificate rollover.
7. **Okta** as a second hosted dialect.
8. **Reverse SCIM:** an "HR system" provisioning into Keycloak's native SCIM API (26.8+).
9. **authentik-issued API tokens** with Codex's introspection-based validation profile, as a provider-quirk exhibit.
10. **Desktop GUI**, if a native-app showcase beyond the CLI is wanted.

**Definition of done:**
- A fresh documented environment runs the walkthrough.
- Real IdP provisioning (authentik offline, Entra online) changes application access.
- Cross-tenant and cross-issuer requests fail on the server.
- Credential types can't substitute for one another.
- The GUI explains each outcome without revealing secrets.

---

## 11. Open decisions

| # | Decision | Default | Alternative |
|---|---|---|---|
| D1 | Entra tenant | Separate lab tenant | Existing tenant with the §5.4 hygiene rules |
| D2 | Entra P1 available? | Free: users via Entra, groups via authentik | P1: full group lifecycle and Conditional Access on Entra |
| D3 | Python version | 3.12 | 3.13 if the Phase 0 spike is clean |
| D4 | Second hosted IdP | None in the core | Okta Integrator Free |

---

## 12. References

**Standards:** [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html) · [RFC 9700 OAuth Security BCP](https://www.rfc-editor.org/rfc/rfc9700.html) · [RFC 8725 JWT BCP](https://www.rfc-editor.org/rfc/rfc8725.html) · [RFC 7662 Introspection](https://www.rfc-editor.org/rfc/rfc7662.html) · [RFC 7643 SCIM Schema](https://datatracker.ietf.org/doc/html/rfc7643) · [RFC 7644 SCIM Protocol](https://datatracker.ietf.org/doc/html/rfc7644) · RFC 7636 PKCE · RFC 8252 Native Apps · RFC 8628 Device Grant · RFC 8693 Token Exchange · RFC 9068 JWT Access Tokens

**Keycloak:** [26.8 release (SCIM API supported, inbound)](https://www.keycloak.org/2026/10/keycloak-2680-released) · [Server admin: SCIM](https://www.keycloak.org/docs/latest/server_admin/#_scim) · [26.2 standard token exchange](https://www.keycloak.org/2025/04/keycloak-2620-released) · [26.0 Organizations](https://www.keycloak.org/2024/10/keycloak-2600-released.html)

**authentik:** [OAuth2/OIDC provider](https://docs.goauthentik.io/add-secure-apps/providers/oauth2/) · [SAML provider](https://docs.goauthentik.io/add-secure-apps/providers/saml/) · [SCIM provider](https://docs.goauthentik.io/add-secure-apps/providers/scim/) · [Create SCIM provider](https://docs.goauthentik.io/add-secure-apps/providers/scim/create-scim-provider/) · [Machine-to-machine](https://docs.goauthentik.io/add-secure-apps/providers/oauth2/machine_to_machine/) · [Docker Compose install](https://docs.goauthentik.io/install-config/install/docker-compose/) · [2025.10 (Redis removal)](https://docs.goauthentik.io/releases/2025.10/) · [2026.5 (grant types)](https://docs.goauthentik.io/releases/2026.5/) · [Introspection implementation](https://github.com/goauthentik/authentik/blob/main/authentik/providers/oauth2/views/introspection.py)

**Microsoft Entra:** [Licensing (user provisioning in Free; groups P1)](https://learn.microsoft.com/en-us/entra/fundamentals/licensing) · [Use SCIM to provision users and groups](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/use-scim-to-provision-users-and-groups) · [Develop a SCIM endpoint](https://learn.microsoft.com/entra/identity/app-provisioning/enable-scim-api)

**Okta:** [Org defaults / Integrator Free Plan](https://developer.okta.com/docs/reference/org-defaults/) · [Authorization servers](https://developer.okta.com/docs/concepts/auth-servers/) · [Private SCIM connection](https://developer.okta.com/docs/guides/scim-provisioning-integration-connect/main/) · [SCIM testing](https://developer.okta.com/docs/guides/scim-provisioning-integration-test/main/)

**Libraries:** [Authlib Starlette client](https://docs.authlib.org/en/v1.7.0/oauth2/client/web/starlette.html) · [python3-saml](https://github.com/SAML-Toolkits/python3-saml) · [Starlette middleware](https://starlette.dev/middleware/)
