# Identity Lab: AuthN/AuthZ Demo Application Plan

> Status: draft v1, 2026-11-24
> Scope: a Python application with a GUI that demonstrates **SAML SSO, OIDC, OAuth 2.x, token-based auth, SCIM provisioning, and multi-tenant access control**, against a reproducible local identity environment.

---

## 1. Summary of recommendations

| Decision | Recommendation | Why |
|---|---|---|
| **Primary IdP** | **Keycloak 26.8.x** in Docker (pin the exact patch) | Self-hosted, free, offline. It is a full SAML IdP and has the widest set of OAuth/OIDC grants (PKCE, client credentials, device, standard token exchange, introspection, revocation, PAR, DPoP). It also supports both multi-tenancy models: **Organizations** and **realm-per-tenant**. |
| **Enterprise IdP track** | **Your Microsoft Entra ID tenant** as a real "customer" IdP (tenant **Contoso**): OIDC via a **multi-tenant app registration**, SAML via a non-gallery enterprise app, SCIM push via the provisioning service | It is the IdP most enterprise customers actually bring. It also adds a third multi-tenancy model (`tid`-based) and real-world quirks (v1/v2 tokens, groups overage, OBO in place of RFC 8693). |
| **SCIM driver** | The app is the **SCIM 2.0 server**. It is driven by: (1) a built-in SCIM console in the GUI, (2) **Entra ID provisioning** through a tunnel (user provisioning works on Entra ID Free; **group** provisioning needs P1), (3) **Okta Integrator Free** as a second SCIM dialect, (4) optionally **authentik** for a fully local push | Keycloak's native SCIM (supported in 26.8) is **inbound only**, so Keycloak acts as a SCIM *server*. It does not push to apps. Pushing from the IdP to the SaaS app is the real-world pattern we want to show. |
| **App shape** | **Desktop GUI (PySide6)** plus a **FastAPI backend** ("Demo SaaS") plus a small **downstream API** | SAML ACS, OIDC callbacks, back-channel logout, and SCIM endpoints all need a server. The desktop GUI is itself a **native OAuth client** (RFC 8252), which a web-only UI can't demonstrate. |
| **Authorization** | Policy enforcement in the app, decisions from **OPA** (Rego), **Postgres row-level security** as a second line of defense | Shows the PEP/PDP split, policy-as-code, and tenant isolation that holds even when application code has a bug. |
| **Environment** | Windows 11 + Docker Desktop (WSL2), **Caddy + mkcert TLS**, `.test` hostnames in the hosts file, `uv` for Python | Real HTTPS, real cross-site cookie behavior, a single stable `iss` value inside and outside containers, and no internet needed for the core lab. |

---

## 2. Goals and non-goals

### Goals
1. Each protocol can be demonstrated **end-to-end from the GUI in under 2 minutes** after `docker compose up`.
2. Every exchange is **observable**: raw request/response, decoded payload, and a checklist of validation steps with pass/fail.
3. Every protocol has a **"break it" gallery** of tampered or replayed inputs that the app must reject. These double as regression tests.
4. The design is **IdP-agnostic**: tenants are configured by connection records, so Keycloak, Okta, or Entra can be swapped in per tenant.
5. It shows **production-grade patterns** (validation, key rotation, tenant isolation, deprovisioning), not shortcuts.

### Non-goals
- Not a production IdP or authorization server. Keycloak and the cloud IdPs play that role.
- No deprecated flows except as "don't do this" exhibits: OAuth implicit grant and ROPC (see RFC 9700).
- No mobile clients. The desktop GUI covers the native-client patterns.

---

## 3. Architecture

```
                                Windows 11 host
┌────────────────────────────────────────────────────────────────────────────┐
│  Identity Lab GUI (PySide6)                 System browser (Edge/Chrome)    │
│   • Native OAuth client (PKCE, loopback     • SAML / OIDC front-channel     │
│     redirect 127.0.0.1)                       redirects and POSTs           │
│   • Device-flow, client-credentials,                                         │
│     SCIM and API consoles                                                    │
│   • Protocol trace viewer ◄─── WebSocket wss://app.test/lab/events ───┐     │
└──────────────┬──────────────────────────────────┬─────────────────────┼─────┘
               │      HTTPS (hosts file → 127.0.0.1:443)                │
┌──────────────▼──────────────────────────────────▼─────────────────────┼─────┐
│ Docker Desktop (WSL2)            caddy :443  (mkcert certs)            │     │
│   idp.test ──────────► keycloak         app.test, *.app.test ─► demo-app   │
│   api.test ──────────► demo-app (RS)    reports.test ─────────► reports-api│
│                                                                             │
│   keycloak 26.8 ───── postgres ───── demo-app (FastAPI) ───── opa          │
│     realm platform      (kc db,        SAML SP · OIDC RP · resource server  │
│       orgs: acme,        app db        SCIM server · PEP · trace bus        │
│             globex       w/ RLS)                                            │
│     realm globex-corp  ("customer corporate IdP")                           │
│     realm initech      (realm-per-tenant model)                             │
│                                                                             │
│   reports-api  (downstream resource server for token exchange)              │
│   [profile scim-local] authentik        [profile cloud] cloudflared tunnel  │
└─────────────────────────────────────────────────────────────────────────────┘
                                   │ (cloud profile only: /scim/* exposed)
                                   ▼
                        Okta Integrator Free org / Entra ID tenant
```

### Components and their roles

| Component | Protocol roles it plays |
|---|---|
| **Keycloak** | SAML IdP, OIDC OP, OAuth authorization server, identity broker, SCIM server (inbound, for the "HR → IdP" demo) |
| **demo-app** (FastAPI) | SAML SP (per tenant), OIDC relying party (confidential web client), OAuth **resource server**, **SCIM 2.0 service provider**, policy enforcement point, emits trace events |
| **reports-api** (FastAPI, small) | Second resource server with its own audience. It is the target for token exchange and audience-confusion demos. |
| **Identity Lab GUI** (PySide6) | Native public OAuth client (auth code + PKCE), device-flow client, client-credentials client, SCIM client, API caller, token/assertion inspector, trace viewer, scenario runner |
| **OPA** | Policy decision point (RBAC + ABAC, tenant-aware) |
| **Postgres** | Keycloak DB plus the app DB, with row-level security keyed by `tenant_id` |
| **Caddy** | TLS termination and host routing. It gives one stable hostname set to both the host and the containers. |
| **authentik** *(optional)* | Local IdP with a built-in **outbound SCIM provider**, for a fully offline "IdP pushes to app" demo |
| **cloudflared** *(optional)* | Exposes **only** `/scim/*` publicly so Okta or Entra can provision into the app |

### Why a desktop GUI plus a backend (not just one or the other)
- SAML POST binding, OIDC `redirect_uri`, OIDC back-channel logout, and SCIM all need a **server endpoint**. Those live in `demo-app`.
- A desktop app is the textbook **public native client**: no client secret, PKCE required, system browser instead of an embedded webview, loopback redirect (RFC 8252). The GUI demonstrates that directly.
- The GUI also acts as the **observer**. `demo-app` publishes structured trace events (correlation ID, protocol step, raw and decoded artifacts, validation checks) over a WebSocket, and the GUI renders them as a timeline.

---

## 4. IdP selection

### Comparison (as of Nov 2026; items marked † should be verified at setup)

| IdP | Runs locally | SAML IdP | OAuth/OIDC breadth | SCIM push to apps (outbound) | Multi-tenancy primitive | Cost |
|---|---|---|---|---|---|---|
| **Keycloak 26.8** | ✅ Docker | ✅ | ★★★★★ PKCE, client creds, device, CIBA, standard token exchange (26.2+), introspection, revocation, PAR, DPoP (supported since 26.4) | ❌ native. Native SCIM is **inbound only** (supported in 26.8). Outbound needs a community extension † | Realms **and** Organizations (supported since 26.0; isolated org groups in 26.6) | Free OSS |
| **authentik** | ✅ Docker | ✅ | ★★★★ PKCE, client creds, device; token exchange † | ✅ built-in SCIM provider (static token; OAuth mode is Enterprise) | Brands (weaker tenant isolation) | Free OSS, some features Enterprise |
| **Okta Integrator Free Plan** | ❌ cloud | ✅ | ★★★★ includes API Access Management (custom authorization servers) | ✅ via Lifecycle Management (needs a public HTTPS SCIM URL) | One org = one tenant. Org2Org not available on this plan. | Free |
| **Microsoft Entra ID** | ❌ cloud | ✅ | ★★★ no RFC 7662 introspection; OBO instead of RFC 8693 | ✅ user provisioning on Free; **group** provisioning and group assignment need P1; "Provision on demand" is handy | Multi-tenant app registrations (`tid` claim) | Free tenant; P1 for groups and Conditional Access |
| **Auth0** | ❌ cloud | ✅ (add-on) | ★★★★ | ❌ outbound to apps † (has inbound SCIM for enterprise connections) | Organizations | Free tier with limits |
| **ZITADEL** | ✅ Docker | ✅ | ★★★★ includes token exchange | Inbound SCIM server † | Instances + Organizations (native) | Free OSS |

### Decision
- **Keycloak is the backbone.** It covers SAML, OIDC, all OAuth grants, tokens, brokering, and both multi-tenancy models, entirely offline.
- **Entra ID is the enterprise "customer IdP" track.** You already have a tenant. It plays the customer **Contoso** and proves the app works against the IdP most B2B customers bring. See §7.8.
- **SCIM is demonstrated from the app's side**, which is the side a SaaS developer actually builds:
  1. **GUI SCIM console plus a compliance test suite.** Always available and offline.
  2. **Entra ID provisioning** (primary real-IdP driver). User provisioning works on Entra ID Free. Group provisioning and assigning apps to groups need **P1** (§9.5). Use "Provision on demand" for instant demos.
  3. **Okta Integrator Free Plan** (second dialect, or group push without Entra P1). Contrasts Okta's PUT-heavy SCIM with Entra's PATCH-heavy SCIM.
  4. **authentik** *(optional `scim-local` profile)*. A real IdP push with no cloud dependency.
  5. **Bonus, reverse direction:** the GUI acts as an "HR system" pushing joiners and leavers into **Keycloak's native inbound SCIM API**, so the full chain is HR → IdP → app.

---

## 5. Repository layout

`uv` workspace monorepo. `tenant_id` is in the data model from day one, because retrofitting tenancy later is painful.

```
authn-authz-demo/
├── README.md
├── claude-authn-authz-plan.md          # this plan
├── pyproject.toml                       # uv workspace root (ruff, pyright, pytest config)
├── uv.lock
├── docker-compose.yml                   # core services + optional profiles
├── .env.example                         # generated secrets go to .env (gitignored)
│
├── infra/
│   ├── caddy/Caddyfile                  # host routing, TLS with mkcert certs
│   ├── certs/                           # mkcert output (gitignored)
│   ├── keycloak/
│   │   ├── realms/
│   │   │   ├── platform-realm.json      # orgs acme+globex, clients, scopes, mappers
│   │   │   ├── globex-corp-realm.json   # simulated customer corporate IdP
│   │   │   └── initech-realm.json       # realm-per-tenant model
│   │   └── providers/                   # optional extensions (e.g., outbound SCIM)
│   ├── opa/
│   │   ├── policies/authz.rego
│   │   ├── policies/authz_test.rego
│   │   └── data/role_permissions.json
│   ├── postgres/init.sql                # databases, roles (owner vs. rw), RLS bootstrap
│   └── authentik/                       # optional profile config/blueprints
│
├── packages/
│   └── lab-core/                        # shared library
│       └── src/lab_core/
│           ├── config.py                # pydantic-settings
│           ├── trace.py                 # trace event schema + redaction rules
│           ├── jose.py                  # JWT/JWK helpers (joserfc)
│           └── tenancy.py               # tenant model shared by app + GUI
│
├── apps/
│   ├── demo-app/                        # "Demo SaaS" FastAPI backend
│   │   └── src/demo_app/
│   │       ├── main.py
│   │       ├── tenancy/                 # tenant resolution, connection registry
│   │       ├── auth/
│   │       │   ├── saml/                # python3-saml SP, per-tenant settings, metadata
│   │       │   ├── oidc/                # Authlib RP, callback, RP-initiated + back-channel logout
│   │       │   ├── tokens/              # multi-issuer JWT validation, introspection, DPoP, PATs
│   │       │   └── sessions.py          # server-side sessions (revocable)
│   │       ├── scim/                    # SCIM 2.0 server: Users, Groups, discovery, filters, PATCH
│   │       ├── authz/                   # PEP, OPA client, step-up challenges (RFC 9470)
│   │       ├── api/                     # protected domain API: projects, documents
│   │       ├── db/                      # SQLAlchemy 2 models, Alembic migrations, RLS session hook
│   │       └── lab/                     # trace bus (WebSocket), LAB_MODE tamper endpoints
│   ├── reports-api/                     # downstream resource server (token exchange target)
│   └── identity-lab-gui/                # PySide6 desktop app
│       └── src/identity_lab_gui/
│           ├── app.py                   # QApplication + qasync loop
│           ├── views/                   # one module per lab (see §7)
│           ├── clients/                 # native OAuth, device flow, client creds, SCIM, DPoP
│           ├── widgets/                 # JWT viewer, XML viewer, trace timeline, policy matrix
│           └── scenarios/               # guided demo scripts (YAML + runner)
│
├── scripts/
│   ├── bootstrap.ps1                    # prereq check, hosts entries, mkcert, .env secrets, compose up
│   ├── reset.ps1                        # tear down volumes, re-import realms
│   └── export-realms.ps1                # export Keycloak realms back to infra/keycloak/realms
│
└── tests/
    ├── unit/                            # validators, SCIM filter parser, policy inputs
    ├── integration/                     # against running compose stack
    ├── e2e/                             # Playwright browser flows (SAML/OIDC)
    ├── security/                        # "break it" gallery as tests: every attack must fail
    └── fixtures/                        # signed SAML responses, JWKS, tokens
```

---

## 6. Tech stack

| Concern | Choice | Notes |
|---|---|---|
| Python | **3.13** (fall back to 3.12 if a binary wheel lags) | Managed with `uv` |
| Backend | **FastAPI** + Uvicorn | Async, OpenAPI docs double as API explorer |
| OIDC/OAuth client | **Authlib** | OIDC RP, PKCE, metadata discovery |
| JOSE/JWT | **joserfc** (Authlib's successor to `authlib.jose`) | Strict algorithm allow-lists, JWK sets |
| SAML SP | **python3-saml** (OneLogin) + `xmlsec` | Run in the Linux container; xmlsec/lxml builds on Windows are fragile |
| SCIM | **scim2-models** (Pydantic SCIM resources) + custom FastAPI routes; **scim2-filter-parser** for filter → SQL; **scim2-tester** for compliance † | Evaluate the python-scim libraries in Phase 6; fall back to hand-written Pydantic models |
| DB | **Postgres 17** + SQLAlchemy 2 + Alembic | RLS for tenant isolation |
| Policy | **OPA** (sidecar, REST) | `opa test` for policy unit tests; decision logs shown in GUI |
| GUI | **PySide6** + **qasync** + **httpx** | `truststore` so httpx trusts the mkcert root from the Windows store; `qrcode` for device flow |
| Browser E2E | **Playwright** (Python) | Drives SAML/OIDC logins headlessly in CI |
| Quality | ruff, pyright, pytest, pytest-asyncio, respx, pytest-qt | |

---

## 7. Demo modules

Every module uses the same structure: **Demonstrates → Flows → IdP config → App components → GUI view → Break it**.

### 7.1 Token fundamentals and the resource server (built first; everything else depends on it)

**Demonstrates:** JWT access tokens (RFC 9068 profile), signature and claims validation, JWKS discovery and key rotation, opaque tokens with introspection (RFC 7662), revocation (RFC 7009), API keys/PATs compared with JWTs, audience and scope enforcement.

**Flows**
- GUI obtains a token via **client credentials** (`acme-reporting-svc`) and calls `https://api.test/v1/projects`.
- The resource server validates `alg` (allow-list), signature against the issuer's JWKS, `iss` (allow-list of trusted issuers, **never fetched from an unverified token**), `aud`, `exp`/`nbf` with clock-skew tolerance, `scope`, and token type (an ID token presented as an access token must be rejected).
- **Introspection mode** toggle: the resource server calls Keycloak's introspection endpoint instead of local validation. Shows the latency/revocation trade-off.
- **Key rotation**: rotate the realm signing key in Keycloak. The RS sees an unknown `kid`, refreshes JWKS (rate-limited), and continues.
- **PATs**: the app issues its own opaque tokens (`lab_pat_<prefix>_<secret>`), stored **hashed**, scoped per tenant. Used later for SCIM bearer tokens.

**GUI view: Token Inspector + API Console**
- Paste or receive any JWT. Header/payload/signature panes, claim explanations, a "verify against issuer JWKS" button, and expiry countdown.
- API console: pick a token, call an endpoint, show the status and `WWW-Authenticate` error (`invalid_token`, `insufficient_scope`, `insufficient_user_authentication`) with an explanation.

**Break it:** `alg: none` · RS256→HS256 key confusion · tampered payload · expired · `aud` for `reports-api` used at `demo-api` · unknown `kid` · ID token as access token · revoked refresh token reused.

### 7.2 OIDC (authentication)

**Demonstrates:** Authorization Code + PKCE for (a) a confidential **web** client and (b) a public **native** client; discovery; ID token validation; UserInfo; `nonce` and `state`; RFC 9207 `iss` response parameter (mix-up defense); RP-initiated logout; **back-channel logout**; `acr`/step-up.

**Flows**
- **Web login**: browser → `https://acme.app.test/login` → Keycloak `platform` realm (org `acme`) → callback → server-side session (host-only `__Host-` cookie per tenant subdomain).
- **Native login (GUI)**: GUI opens the system browser with a PKCE S256 challenge. A loopback listener on `http://127.0.0.1:<port>/callback` receives the code. The GUI exchanges it and shows every step.
- **Logout**: RP-initiated logout (front-channel) and back-channel logout (Keycloak POSTs a `logout_token` to `https://app.test/oidc/backchannel-logout`, and the app kills the matching server-side session; the trace shows it).

**IdP config (realm `platform`)**
- `demo-app-web`: confidential, standard flow, PKCE required, back-channel logout URL, redirect URIs per tenant subdomain.
- `identity-lab-gui`: **public**, PKCE S256 required, loopback redirect URI, device grant enabled. Register a fixed loopback port if your Keycloak version doesn't apply RFC 8252 §7.3 any-port matching †.
- Client scopes: `openid profile email organization`, plus API scopes (`projects:read`, `projects:write`, `documents:read`).

**GUI view: OIDC Lab.** Discovery document viewer, constructed `/authorize` URL with each parameter annotated, callback parameters, token response, decoded ID token with a validation checklist, UserInfo, logout buttons.

**Break it:** missing or mismatched `state` (CSRF) · `nonce` mismatch (replay) · code reuse · PKCE verifier omitted or wrong · `redirect_uri` mismatch (IdP refuses) · mix-up attack with a second issuer (blocked by the `iss` check).

### 7.3 OAuth 2.x (authorization and delegation)

**Demonstrates:** the grant catalogue and when to use each; scopes as delegated permission compared with roles as user entitlement; refresh token rotation; advanced hardening.

| Scenario | Grant / spec | Actor |
|---|---|---|
| User delegates to native app | Auth code + PKCE (RFC 7636, 8252) | GUI |
| Service-to-service | Client credentials | GUI as `acme-reporting-svc` |
| Input-constrained device / CLI | **Device Authorization Grant** (RFC 8628) | GUI shows `user_code` + QR; user approves in browser |
| Long sessions | Refresh tokens with **rotation** and reuse detection | GUI |
| Microservice on-behalf-of | **Token Exchange** (RFC 8693, Keycloak standard token exchange) | `demo-app` exchanges the user's token for a `reports-api` audience token |
| Hardened front channel | **PAR** (RFC 9126) | GUI toggle |
| Sender-constrained tokens | **DPoP** (RFC 9449) | GUI generates a key pair and signs proofs; RS verifies `cnf.jkt` |
| Step-up authentication | **RFC 9470** challenge + `acr_values` | RS returns `insufficient_user_authentication`; GUI re-authenticates at a higher ACR (OTP) |
| Anti-patterns exhibit | Implicit, ROPC (RFC 9700 says don't) | Explained only; not enabled in Keycloak |

**GUI view: OAuth Grants Lab.** One tab per grant with a sequence diagram that highlights the current step. A "compare tokens" pane shows the same user's token before and after exchange: `aud`, `azp`, `scope`, `act` claims.

**Break it:** refresh token replay after rotation (Keycloak revokes the token family) · DPoP proof replay (`jti`) or wrong `htu`/`htm` · stolen DPoP-bound token used without the key · device code polled too fast (`slow_down`) · token exchange requested by an unauthorized client.

### 7.4 SAML 2.0 SSO

**Demonstrates:** SP-initiated SSO (HTTP-Redirect AuthnRequest → HTTP-POST Response), IdP-initiated SSO, metadata exchange, signed responses and assertions, **encrypted assertions**, NameID formats (persistent compared with email), attribute mapping, Single Logout, and **per-tenant SP configuration** (how a B2B SaaS onboards an enterprise customer).

**Flows**
- Tenant **Globex** is configured with a **direct SAML connection** to its "corporate IdP" (Keycloak realm `globex-corp`). The app is the SAML SP:
  - SP entityID `https://globex.app.test/saml/metadata`, ACS `https://globex.app.test/saml/acs`, SLO `https://globex.app.test/saml/sls`.
  - Tenant admin view in the GUI: paste IdP metadata URL → app parses it → shows signing cert fingerprint and endpoints → saves the connection.
- **IdP-initiated**: launch from Keycloak's IdP-initiated SSO URL for the client. The app can toggle *allow unsolicited responses* on or off to show the risk.
- **SAML gives you a session, not API tokens.** This teaching moment leads into 7.6, where the same tenant is switched to **broker mode** (Keycloak brokers SAML and the app only speaks OIDC, so API tokens become available).

**IdP config (realm `globex-corp`)**
- SAML client = the app's SP entityID. Sign documents and assertions, encrypt assertions with the SP's encryption cert, persistent NameID, attribute mappers (`email`, `givenName`, `sn`, `groups`).
- Users `carol@globex.test` (admin group) and `dave@globex.test` (viewer group).

**App components:** per-tenant `OneLogin_Saml2_Settings` built from the connection record; SP key pair generated by `bootstrap.ps1`; **assertion ID replay cache**; strict `Destination`, `Recipient`, `Audience`, `InResponseTo`, `NotBefore`/`NotOnOrAfter` checks.

**GUI view: SAML Lab.** Decoded (inflated and base64-decoded) AuthnRequest, pretty-printed Response XML with the signature and assertion highlighted, decrypted assertion, validation checklist, attribute → app-claim mapping table.

**Break it:** unsigned assertion · **XML Signature Wrapping (XSW)** variants · replayed assertion (same ID) · expired `NotOnOrAfter` · wrong `Audience` / `Destination` · response for tenant Globex POSTed to tenant Acme's ACS · unsolicited response when IdP-initiated is disabled.

> **Cookie note:** `idp.test` and `app.test` are different sites, so a SAML POST back to the ACS is a **cross-site POST**. Browsers won't send `SameSite=Lax` cookies with it. The SP's request-tracking cookie must be `SameSite=None; Secure`, which needs real HTTPS. This is why the lab uses TLS from day one.

### 7.5 SCIM 2.0 provisioning

**Demonstrates:** the app as a SCIM **service provider** (RFC 7643/7644); per-tenant provisioning credentials; joiner/mover/leaver lifecycle; matching SCIM users to SSO identities; JIT provisioning compared with SCIM; how different IdPs speak SCIM.

**Endpoints** (base `https://app.test/scim/v2/{tenant}`; the bearer token **must** belong to `{tenant}`):
- Discovery: `/ServiceProviderConfig`, `/ResourceTypes`, `/Schemas`
- `/Users`: core + Enterprise User extension; `GET` with `filter` (`userName eq`, `externalId eq`, `and`/`or`, `co`/`sw`), `startIndex`/`count` pagination, `POST`, `GET {id}`, `PUT`, `PATCH`, `DELETE`
- `/Groups`: members via `PATCH` with path filters (`members[value eq "…"]`)
- Errors as SCIM `urn:ietf:params:scim:api:messages:2.0:Error` with `scimType`

**Lifecycle wiring**
- **Joiner:** SCIM `POST /Users` creates an app user in `pending` state. On first SSO login the app links the identity by `externalId` ↔ IdP subject / persistent NameID.
- **Mover:** group membership PATCH → app role mapping changes → the next policy decision reflects it.
- **Leaver:** `PATCH active=false` → the app disables the user, **revokes server-side sessions and app-issued tokens**, and the trace shows the API flipping from 200 to 401. Teaching point: self-contained JWTs stay valid until `exp` unless the RS also checks user status or uses introspection.

**Drivers**
1. **GUI SCIM console**: acts like an IdP client (create/patch/deactivate), plus a live view of the app's user and group store.
2. **Compliance suite**: scim2-tester † plus our own pytest cases. Optionally Microsoft's SCIM Validator and Okta's SCIM test spec in the cloud track.
3. **Entra ID** (primary real-IdP driver): the Contoso enterprise app → Provisioning → Tenant URL `https://<tunnel>/scim/v2/contoso` + secret token (a tenant PAT) → scope "assigned users and groups" → **Provision on demand** for instant demos. Users provision on Free; groups need P1. Details in §7.8.
4. **Okta Integrator Free** (fallback or second dialect): SAML or OIDC app integration with SCIM provisioning enabled. Base URL = tunnel URL + `/scim/v2/hooli`. Auth: HTTP header bearer. Assign users, push groups.
5. **authentik** (`scim-local` profile): SCIM provider as a backchannel provider on an application, static token.
6. **Reverse direction**: the GUI's "HR system" pushes users into **Keycloak's native SCIM API** (26.8+), so the chain is HR → Keycloak → (SSO) → app.

**IdP dialect notes to surface in the GUI:** Okta uses `PUT` for most user updates and `PATCH` for activation changes. Entra is PATCH-heavy and has known compliance quirks (see Microsoft's SCIM known-issues doc and its feature-flag URL parameter). authentik uses PATCH for group membership and PUT for other updates. Matching on `userName eq` is universal; support it efficiently.

**Break it:** no token · tenant A token on tenant B base URL · malformed filter / filter injection · duplicate `userName` (409 `uniqueness`) · PATCH on an immutable attribute (`mutability`).

### 7.6 Multi-tenant access control

**Demonstrates:** the tenant isolation models, tenant resolution, per-tenant identity connections (bring-your-own IdP), RBAC + ABAC with policy-as-code, scope ∩ role, database-level isolation, and the hub/broker pattern.

**Tenants and models**

| Tenant | Isolation model | Login | Issuer | Tenant derived from |
|---|---|---|---|---|
| **Acme** | Shared realm + **Organization** | OIDC → `platform` | `https://idp.test/realms/platform` | `organization` claim |
| **Globex** | Shared realm + Organization, **BYO IdP** | (a) **direct SAML** to `globex-corp`, or (b) **broker mode**: `platform` brokers to `globex-corp` via SAML, routed by email domain `globex.test` | (a) app session; (b) `platform` | (a) SAML connection; (b) `organization` claim |
| **Initech** | **Realm-per-tenant** | OIDC → `initech` | `https://idp.test/realms/initech` | `iss` → tenant registry |
| **Contoso** | **Customer-owned IdP (Entra multi-tenant app)** | OIDC → Entra (multi-tenant app registration), or SAML → Entra enterprise app | `https://login.microsoftonline.com/{tid}/v2.0` | `tid` claim → onboarded-tenant allow-list |

**Request pipeline (every API call)**
1. **Host → candidate tenant** (`acme.app.test` or `api.test/t/acme/...`).
2. **Authenticate**: validate the token against the **allow-listed** issuer registry (multi-issuer JWKS cache).
3. **Token → tenant**: from `iss` (realm-per-tenant) or the `organization` claim (shared realm). **The tenant comes from the token, never from a header.** A spoofed `X-Tenant-ID` is ignored.
4. **Consistency check**: host tenant must equal token tenant, otherwise 403.
5. **Set DB context**: `SET LOCAL app.tenant_id = …` inside the transaction. The app connects as a **non-owner** role and tables use `FORCE ROW LEVEL SECURITY`.
6. **Policy decision**: PEP sends `{subject, tenant, roles, scopes, acr, resource attrs, action}` to OPA and receives allow/deny plus reasons.

**Authorization model**
- Roles per tenant: `tenant_admin`, `editor`, `viewer`. Mapped **in the app** from IdP groups or SCIM groups via a per-tenant mapping table, which is how real SaaS apps handle each customer's group names.
- Effective permission = **role permits** AND **token scope permits** (the native GUI might hold only `projects:read`).
- ABAC examples: editors can modify only projects they own; `confidential` documents require `acr` ≥ MFA (step-up, 7.3); a `platform_support` role can read another tenant's data **only** with an active support ticket and tenant consent (break-glass, logged).
- Optional later: ReBAC with OpenFGA for sharing ("share document with user in another tenant").

**GUI view: Tenants & Access Control**
- Tenant switcher and connection admin (SAML/OIDC config per tenant).
- **Decision matrix**: users × resources × actions, with each cell showing allow/deny and the policy rule that fired.
- Rego viewer with live reload, decision log stream, and the "why denied?" explanation.

**Break it:** Acme token against `globex.app.test` · spoofed tenant header · **IDOR**: fetch Globex document ID with an Acme token, with the **app-level check disabled in LAB_MODE**, to show RLS still blocks it · role in a token from an untrusted issuer · confused deputy via token exchange to the wrong audience · Entra token from a **non-onboarded `tid`** (the multi-tenant app accepts any Entra tenant at the IdP, so the app must reject it) · account linking by `email` claim ("nOAuth") in place of `tid`+`oid`.

### 7.8 Entra ID track (tenant "Contoso")

Your Entra tenant plays an enterprise customer that brings its own IdP. Keycloak stays the backbone for the OAuth features Entra doesn't offer (RFC 8693 token exchange, introspection, PAR, general DPoP). Entra proves the app works against a real enterprise IdP and adds its own lessons.

| Protocol | Entra object | What it demonstrates |
|---|---|---|
| **OIDC** | App registration **"Identity Lab – Demo SaaS"**, *Accounts in any organizational directory* (multi-tenant), web redirect `https://contoso.app.test/oidc/callback` | Multi-tenant SaaS sign-in: issuer varies per customer (`…/{tid}/v2.0`), so the app validates `iss` against `tid` **and** an allow-list of onboarded tenants. Admin consent as the customer onboarding step. Users are keyed by `tid`+`oid`, never `email`. |
| **OAuth (native)** | Same registration, *Mobile and desktop* platform, `http://localhost` redirect, public client flows on | GUI auth code + PKCE against Entra with the same generic client code as Keycloak. Optional comparison with **MSAL Python + WAM broker** (Windows account SSO). |
| **OAuth (API)** | *Expose an API*: App ID URI `api://<client-id>`, scopes `projects.read`/`projects.write`, **app roles** `Tenant.Admin`/`Editor`/`Viewer`, `requestedAccessTokenVersion: 2` | Validating Entra access tokens for **your** API: v1 vs v2 issuer formats, `scp` (delegated) vs `roles` (app permissions/client credentials), why you can't validate Graph tokens. |
| **OAuth (other grants)** | Client credentials (app permission), device code, **On-Behalf-Of** | OBO as Entra's counterpart to RFC 8693, shown side by side with Keycloak token exchange. The device code flow may be blocked by tenant Conditional Access policies, and the GUI should explain that error. |
| **SAML** | Enterprise app (non-gallery) → SAML SSO. Identifier `https://contoso.app.test/saml/metadata`, Reply URL `https://contoso.app.test/saml/acs`, App Federation Metadata URL imported into the app | The same per-tenant SAML SP code as Globex, against a real IdP. Entra's claim names (`http://schemas.xmlsoap.org/...` URIs) are mapped through the tenant's attribute mapping. Groups claim configuration. |
| **SCIM** | Same enterprise app → Provisioning (Automatic) → Tenant URL + secret token, scope = assigned users/groups | Real joiner/mover/leaver from Entra. Map `objectId → externalId` so SCIM users link to the OIDC `oid` / SAML NameID. Covers Entra's PATCH dialect and known SCIM quirks. Provisioning cycles run about every 40 minutes, so demos use **Provision on demand**. |
| **Step-up** *(P1)* | Conditional Access **authentication context** (e.g., `c1` = "require MFA for confidential docs") | Claims challenge from the RS → re-auth with `acrs` claim. This is the Entra version of the RFC 9470 step-up demo in 7.3. |

**Entra-specific "break it":** v1 token presented where v2 expected (issuer mismatch) · token from a `tid` not in the allow-list · groups **overage** (user in more than 200 groups: the token has `_claim_names` in place of `groups`, so the app must fall back to app roles or Graph; never treat it as "no groups") · ID token sent to the API.

**Network notes:** OIDC and SAML front-channel traffic goes through your browser, so the local `.test` hostnames work with Entra and no tunnel is needed. Only **SCIM** needs the tunnel, because Entra's provisioning service calls your endpoint from Microsoft's cloud. Entra doesn't allow wildcard redirect URIs, so register each tenant subdomain explicitly.

### 7.7 Cross-cutting: Protocol Trace and Scenarios
- **Trace timeline**: every hop (browser ↔ IdP ↔ app ↔ OPA ↔ downstream) with a correlation ID, as a swim-lane sequence. Client secrets and private keys are always redacted. Tokens are shown in full because this is a lab.
- **Scenario runner**: YAML-scripted guided demos with narration and "next step" buttons, for example:
  1. *Enterprise onboarding*: onboard Contoso: admin consent in Entra → SAML/OIDC connection → SSO → SCIM push from Entra → group-to-role mapping → access decision.
  2. *Joiner-Mover-Leaver*: HR → Keycloak SCIM → app → deactivate → session killed.
  3. *Microservices*: user login → API → token exchange → reports-api, then audience-confusion failure.
  4. *Attack gallery*: run every "break it" case and show it rejected with the reason.

---

## 8. Seed identity data

| User | Tenant | Source | Groups → app role | Notes |
|---|---|---|---|---|
| alice@acme.test | Acme | `platform` local | `acme-admins` → tenant_admin | OTP enrolled (for step-up) |
| bob@acme.test | Acme | `platform` local | `acme-staff` → editor | |
| carol@globex.test | Globex | `globex-corp` | `GX-IT-Admins` → tenant_admin | Different group naming, to show mapping |
| dave@globex.test | Globex | `globex-corp` | `GX-Readers` → viewer | Leaver in the JML scenario |
| erin@initech.test | Initech | `initech` realm | `admins` → tenant_admin | Realm-per-tenant |
| sam@platform.test | (platform) | `platform` local | `support` → platform_support | Break-glass ABAC |
| lab-frank@&lt;yourtenant&gt;.onmicrosoft.com | Contoso | **Entra** (cloud-only test user) | App role `Tenant.Admin`, assigned to the user directly on Free or through group `SG-Lab-Admins` with P1 → tenant_admin | Created in your Entra tenant; MFA registered for the step-up demo |
| lab-grace@&lt;yourtenant&gt;.onmicrosoft.com | Contoso | **Entra** | App role `Viewer` (or group `SG-Lab-Readers` with P1) → viewer | JML leaver via Entra SCIM |

| Client | Type | Grants | Purpose |
|---|---|---|---|
| `demo-app-web` | confidential | auth code + PKCE, token exchange | Web RP, exchanges for reports-api |
| `identity-lab-gui` | public | auth code + PKCE, device, refresh | Native client |
| `acme-reporting-svc` | confidential | client credentials | Service-to-service |
| `demo-api`, `reports-api` | resource (audience) | — | Audience values via mappers |
| `https://globex.app.test/saml/metadata` | SAML (in `globex-corp`) | — | Direct SAML SP |

All passwords and client secrets are generated into `.env` by `bootstrap.ps1` and injected into realm imports through Keycloak's `${ENV_VAR}` placeholders. Nothing secret is committed.

---

## 9. Environment setup

### 9.1 Prerequisites (Windows 11)
- **Docker Desktop** with the WSL2 backend (≥ 8 GB RAM allocated for Keycloak + Postgres + app + optional authentik)
- **uv** (installs and manages Python 3.13), **Git**
- **mkcert** (winget/scoop/choco) to create a local CA and trust it in the Windows store
- **Playwright** browsers (`uv run playwright install chromium`) for E2E tests
- **Entra ID tenant** (you have one) with an account holding **Application Administrator** (app registrations + enterprise apps) and **User Administrator** (test users/groups), or Global Administrator. Entra ID Free covers OIDC, SAML, and SCIM **user** provisioning. **P1** adds group provisioning, assigning apps to groups, and Conditional Access.
- **cloudflared** (or ngrok) for SCIM from Entra/Okta
- Optional: an **Okta Integrator Free Plan** org (SCIM fallback or second dialect)

### 9.2 Hostnames and TLS
- Add to `C:\Windows\System32\drivers\etc\hosts` (bootstrap does it with elevation):
  `127.0.0.1 idp.test app.test api.test reports.test acme.app.test globex.app.test initech.app.test contoso.app.test authentik.test`
- `.test` is reserved (RFC 2606), works offline, and `idp.test` and `app.test` are **different sites**, so cookie behavior matches production.
- `mkcert -install` and `mkcert idp.test app.test "*.app.test" api.test reports.test authentik.test` → Caddy serves these certs.
- **Same hostnames inside Docker**: the `caddy` service gets network aliases for every hostname. Containers then resolve `idp.test` to Caddy, so the token `iss` is identical for the browser, the GUI, and back-channel calls. This avoids the classic "localhost inside a container" issuer mismatch.
- **Trusting the mkcert CA:**
  - GUI (host): `truststore.inject_into_ssl()` uses the Windows store.
  - Python containers: copy `rootCA.pem` into the image, run `update-ca-certificates`, and point `SSL_CERT_FILE` at the system bundle. The bundle keeps public CAs, which Okta calls need.
  - Keycloak: `KC_TRUSTSTORE_PATHS` → `rootCA.pem`, needed for broker back-channel calls to `https://idp.test`.
  - **Never** commit `rootCA-key.pem`.

### 9.3 docker-compose services

| Service | Image | Profile | Key settings |
|---|---|---|---|
| `caddy` | caddy:2 | core | `:443`; routes per host; aliases for all hostnames |
| `postgres` | postgres:17 | core | `init.sql` creates `keycloak` + `demoapp` DBs, `demoapp_owner` and `demoapp_rw` roles |
| `keycloak` | quay.io/keycloak/keycloak:26.8.x | core | `start-dev --import-realm`; `KC_HOSTNAME=https://idp.test`; `KC_PROXY_HEADERS=xforwarded`; `KC_HTTP_ENABLED=true`; enable any preview features your version needs †; health on `:9000` |
| `demo-app` | built from `apps/demo-app` | core | `LAB_MODE=true`; trusted issuer registry; OPA URL; DB as `demoapp_rw` |
| `reports-api` | built from `apps/reports-api` | core | Accepts only `aud=reports-api` |
| `opa` | openpolicyagent/opa | core | `run --server --watch /policies`; decision logs to console |
| `mailpit` | axllent/mailpit | `mail` | Email verification, OTP setup emails |
| `authentik-server`/`-worker` | ghcr.io/goauthentik/server | `scim-local` | SCIM provider → `https://app.test/scim/v2/acme` |
| `cloudflared` | cloudflare/cloudflared | `cloud` | Tunnel to Caddy, which exposes **only** `/scim/*` on the tunnel hostname |

Pin every image to an exact version/digest in `docker-compose.yml`.

### 9.4 Keycloak configuration as code
- Realm JSON files in `infra/keycloak/realms/` are imported on first start. Import is skipped if the realm already exists, so use `reset.ps1` to drop volumes.
- Make changes in the admin console, then run `export-realms.ps1` to commit the diff. Consider moving to **OpenTofu/Terraform** (Keycloak provider) if realm drift becomes a problem.
- Realm `platform`: Organizations enabled (`acme`, `globex` with domain `globex.test`), identity-first login, IdP `globex-saml` linked to org `globex`, OTP + ACR/LoA mapping in the browser flow, client scopes + audience mappers, back-channel logout, refresh token rotation ("revoke refresh token", max reuse 0), DPoP and PAR settings per client, **SCIM API enabled** for the HR demo.
- Realm `globex-corp`: SAML client for the app's SP (direct mode) and a SAML client for the `platform` broker (broker mode).
- Realm `initech`: OIDC client for `initech.app.test`, separate signing keys.

### 9.5 Cloud track: Entra ID (primary) and Okta (optional)

**Step 0: check your Entra tenant**
- **Licence:** Entra admin center → Overview, or Billing → Licenses. Entra ID P1/P2 comes with M365 Business Premium, E3, and E5.
  - On **Free**, OIDC, SAML, and SCIM **user** provisioning all work. You assign the app to individual users, groups aren't provisioned, and there's no Conditional Access, so no Entra step-up demo.
  - **P1** adds group assignment, group push, and Conditional Access. Start a trial if one is offered, or use Okta for group push.
- **Tenant hygiene:** if this tenant is used for real work, prefer a **separate lab tenant**. If you do use it, keep everything lab-related in one place:
  - prefix every lab object with `Lab-`
  - use cloud-only test users (`lab-*@<tenant>.onmicrosoft.com`)
  - assign apps only to lab test users (or to lab security groups, if you have P1)
  - scope provisioning to *assigned users and groups*
  - don't grant tenant-wide admin consent to anything except the lab app registration
- **Second customer (optional):** a second free Entra tenant lets you show two customer `tid`s against one multi-tenant app, including rejecting a non-onboarded tenant †.

**Entra setup (scriptable with Microsoft Graph PowerShell or `az` CLI; `scripts/entra-setup.ps1`)**
1. App registration "Lab – Identity Lab Demo SaaS" (multi-tenant): web redirect per tenant subdomain, *Mobile and desktop* redirect `http://localhost` for the GUI, client secret, exposed API (`api://<client-id>`, scopes), app roles, `requestedAccessTokenVersion: 2`, optional `groups` claim (security groups).
2. Enterprise app "Lab – Contoso SAML" (non-gallery): Identifier, Reply URL, NameID = `user.objectid` (persistent), claims, then copy the App Federation Metadata URL into the Contoso tenant connection in the GUI.
3. Provisioning on that enterprise app: Tenant URL `https://<tunnel>/scim/v2/contoso`, secret token = Contoso SCIM PAT from the GUI, Test connection, mapping `objectId → externalId`, scope = assigned users/groups, then Provision on demand.
4. *(P1)* Conditional Access authentication context `c1` + policy "require MFA" for the step-up demo, applied **only** to the lab group.
5. Record `tenant id`, `client id`, and the secret in `.env` (`ENTRA_TENANT_ID`, `ENTRA_CLIENT_ID`, `ENTRA_CLIENT_SECRET`). Never commit them.

**Tunnel:** `cloudflared` (or ngrok) → `https://<random>.trycloudflare.com/scim/v2/{tenant}`. Caddy routes only `/scim/*` for that host. Turn the tunnel off when not demoing. Each tenant's SCIM token is a revocable PAT. Quick tunnels change URL on restart, so use a named Cloudflare tunnel if you want a stable Tenant URL in Entra.

**Okta Integrator Free (optional):** create an app integration (SAML 2.0) for tenant "Hooli", enable SCIM provisioning, set the base URL and bearer token, enable Create/Update/Deactivate users and Push Groups, then assign test users.

### 9.6 Bootstrap (one command)
`scripts/bootstrap.ps1`: check prerequisites → add hosts entries (UAC prompt) → mkcert certs → generate `.env` (random secrets, SP key pair) → `docker compose up -d --wait` → wait for Keycloak health → run Alembic migrations → seed app tenants and connections → print URLs and test credentials. Then `uv run identity-lab` launches the GUI.

---

## 10. Phased roadmap

| Phase | Deliverables | Exit criteria | Size |
|---|---|---|---|
| **0. Foundation** | uv workspace, compose (caddy, postgres, keycloak, opa, demo-app skeleton), mkcert/hosts bootstrap, realm imports, GUI shell with nav + trace viewer + WebSocket trace bus, CI (ruff, pyright, pytest) | `bootstrap.ps1` on a clean machine → GUI shows all services healthy; `iss` is identical from host and containers | M |
| **1. Tokens + resource server** | Multi-issuer JWT validation, JWKS cache/rotation, introspection mode, PATs, Token Inspector, API Console, client-credentials client | All 7.1 "break it" cases rejected with the correct `WWW-Authenticate` error; key rotation causes no outage | M |
| **2. OIDC** | Web RP login per tenant subdomain, native GUI login (PKCE + loopback), UserInfo, RP-initiated + back-channel logout; **Entra multi-tenant app registration + Contoso tenant (OIDC)** | Playwright E2E green; back-channel logout kills the web session within 1 s; 7.2 attacks rejected; the same RP code logs in against Keycloak **and** Entra; non-onboarded `tid` rejected | M |
| **3. OAuth advanced** | Device flow, refresh rotation + reuse detection, revocation, token exchange → reports-api, PAR, DPoP, RFC 9470 step-up; **Entra exposed API + app roles, OBO compared with token exchange** | Each grant runnable from the GUI with a sequence diagram; DPoP-bound token unusable without its key; RS validates Entra v2 access tokens (`scp` and `roles`) | L |
| **4. SAML** | Per-tenant SP (python3-saml), metadata import UI, SP- and IdP-initiated, encrypted assertions, SLO, replay cache, XSW test fixtures; **Contoso SAML via Entra enterprise app** | Globex SSO works direct; **Contoso SSO works against Entra**; all 7.4 attacks rejected; SAML Lab shows the decrypted assertion and checklist | L |
| **5. Multi-tenancy + authZ** | Tenant registry, resolution pipeline, Organizations + realm-per-tenant + broker mode, group→role mapping, OPA policies + tests, RLS, decision matrix UI, break-glass | Cross-tenant attack suite green **with app-level checks disabled** (RLS + PDP alone hold); `opa test` green | L |
| **6. SCIM** | SCIM server (discovery, Users, Groups, filters, PATCH), per-tenant tokens, GUI SCIM console, compliance suite, session revocation on deactivate, **Entra provisioning via tunnel**, optional Okta/authentik, HR → Keycloak SCIM | Compliance suite green; **Entra Provision on demand** creates, updates, and deactivates a user end to end; SCIM user links to the OIDC/SAML login by `oid`; leaver loses access within one policy evaluation | L |
| **7. Scenarios + polish** | Scenario runner + 4 scripted demos, README walkthrough, architecture diagrams, recorded demo script | A newcomer runs all four scenarios from README alone | M |

Phase order is deliberate. Tokens come first (everything validates them), then OIDC (simplest browser flow), then SAML, then tenancy (SCIM's per-tenant endpoints depend on it), and SCIM last.

---

## 11. Testing strategy
- **Unit:** table-driven token validation (positive + every negative case); SAML validation against **signed fixture responses** (including XSW variants); SCIM filter → SQL translation; Pydantic SCIM schema round-trips.
- **Policy:** `opa test infra/opa/policies` in CI, with a test per rule plus cross-tenant denials.
- **Integration:** pytest against the running compose stack (`docker compose up --wait` in CI). Client credentials, token exchange, SCIM CRUD, and introspection all run without a browser.
- **E2E:** Playwright drives the browser for OIDC and SAML logins (SP- and IdP-initiated), logout, and step-up.
- **Security regression:** `tests/security/` mirrors every "break it" item. A new attack demo isn't done until it has a test.
- **GUI:** pytest-qt smoke tests (views load; trace events render; device-flow dialog shows a user code).
- **SCIM conformance:** scim2-tester †, plus Microsoft's SCIM Validator and Okta's SCIM test spec in the cloud track.

---

## 12. Security guardrails for the lab itself
- **`LAB_MODE`** gates tamper endpoints, check-disabling toggles, and full-token display. The app refuses to start with `LAB_MODE=true` unless every hostname ends in `.test`.
- Only `/scim/*` is ever exposed beyond localhost, only through the tunnel, only with a per-tenant bearer token, and with rate limiting at Caddy.
- `.env`, `infra/certs/`, SP private keys, and Keycloak volumes are gitignored. Secrets are generated, never hard-coded.
- Prefer **dedicated** lab tenants for Entra and Okta. If you use an existing Entra tenant, follow the hygiene rules in §9.5: `Lab-` prefix, cloud-only test users, assignment and provisioning scoped to lab users (or lab groups with P1), Conditional Access policies scoped to the lab group only. Delete the lab app registrations when you're done.
- Redact client secrets and private keys in traces and logs at all times.

---

## 13. Open decisions and risks

| # | Item | Default | Alternative |
|---|---|---|---|
| D1 | GUI technology | **PySide6** desktop (native-client demos, rich inspectors) | NiceGUI (single web process, simpler, but no RFC 8252 native-client story) |
| D2 | Policy engine | **OPA/Rego** (industry standard, sidecar PDP) | Cedar (`cedarpy`, in-process) or OpenFGA (ReBAC) |
| D3 | Real-IdP SCIM driver | **Entra ID** (users on Free; groups with P1) | Okta Integrator Free (no licence needed), authentik (offline) |
| D5 | Entra tenant to use | **A separate lab tenant** | Your existing tenant, following the §9.5 hygiene rules |
| D6 | GUI client library for Entra | **Generic Authlib/httpx** (same code as Keycloak, shows the standard) | MSAL Python + WAM broker as a side-by-side "vendor SDK" comparison |
| D4 | Keycloak outbound SCIM | Skip, because of extension version-compatibility risk | Community extension in `infra/keycloak/providers/` |
| R1 | xmlsec/lxml version mismatch | Run SAML only in the Linux container; pin both | — |
| R2 | Keycloak feature flags change between 26.x minors | Pin the exact version; check release notes before bumping | — |
| R3 | Okta/Entra UI and plan changes | Keep cloud steps in a separate doc with screenshots dated | — |
| R4 | Loopback redirect port handling in Keycloak | Fixed registered port | Dynamic port if supported † |
| R5 | Entra tenant lacks P1 | Entra user provisioning with direct user assignment; Okta for group push; Keycloak for step-up | Trial if offered |
| R6 | Tenant Conditional Access blocks device code flow or forces unexpected MFA | Exclude the lab group, or demo device flow on Keycloak only | — |

---

## 14. References

**Standards:** SAML 2.0 (Core, Bindings, Profiles, Metadata) · OAuth 2.0 RFC 6749/6750 · PKCE RFC 7636 · Native Apps RFC 8252 · Device Grant RFC 8628 · Token Exchange RFC 8693 · Introspection RFC 7662 · Revocation RFC 7009 · JWT Access Tokens RFC 9068 · PAR RFC 9126 · DPoP RFC 9449 · `iss` parameter RFC 9207 · Step-up RFC 9470 · OAuth 2.0 Security BCP RFC 9700 · OAuth 2.1 (draft) · OpenID Connect Core, Discovery, RP-Initiated Logout, Back-Channel Logout · SCIM RFC 7642/7643/7644

**Product facts used in this plan (verified Nov 2026):**
- Keycloak native SCIM API, supported in 26.8: https://www.keycloak.org/2026/10/keycloak-2680-released
- Keycloak SCIM experimental → preview history: https://www.keycloak.org/2026/04/scim-as-experimental-feature · https://www.keycloak.org/2026/07/keycloak-2670-released
- Keycloak SCIM direction (service provider first, client side still being explored): https://www.keycloak.org/2026/02/scim-support-survey-feedback
- Keycloak standard token exchange (26.2): https://www.keycloak.org/2025/04/keycloak-2620-released
- Keycloak DPoP supported (26.4): https://www.keycloak.org/2025/09/keycloak-2640-released
- Keycloak Organizations (26.0) and org group isolation (26.6): https://www.keycloak.org/2024/10/keycloak-2600-released.html · https://www.keycloak.org/2026/04/keycloak-2660-released
- authentik SCIM provider: https://docs.goauthentik.io/add-secure-apps/providers/scim/
- Okta Integrator Free Plan features: https://developer.okta.com/docs/reference/org-defaults/
- Okta Org2Org not on Integrator Free: https://help.okta.com/en-us/Content/Topics/Provisioning/org2org/org2org-supported-features.htm
- Entra licensing (user provisioning to SaaS apps in Free; group provisioning needs P1): https://learn.microsoft.com/en-us/entra/fundamentals/licensing
- Entra SCIM endpoint guidance: https://learn.microsoft.com/entra/identity/app-provisioning/enable-scim-api
- Entra on-premises SCIM provisioning (agent-based scenario; that one needs P1): https://learn.microsoft.com/entra/identity/app-provisioning/on-premises-scim-provisioning
