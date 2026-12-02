# Python Authentication and Authorization Lab

**Planning date:** November 24, 2026  
**Status:** Proposed architecture and implementation plan; no application or infrastructure has been created.  
**Scope:** Python application with a GUI demonstrating SAML/SSO, SCIM, OAuth, OIDC, token authentication, and multi-tenant access control.

## 1. Recommended approach

Build a **browser-based GUI with a Python FastAPI backend**, using **authentik in Docker Compose as the default identity provider**. Add **Okta Integrator Free Plan as the first hosted interoperability profile**.

Use a small fictional SaaS product, **Identity Lab**, with two customer organizations, **Acme** and **Globex**. Users manage tenant-owned projects and reports. Provide a separate Reports application so a participant can see SSO across two applications, each with its own session.

The lab should show both the user experience and the development mechanics: redirects, validated identity, provisioning changes, token checks, and the exact reason an authorization decision allowed or denied an action.

The GUI assumption is a web application running locally, opened in a normal browser. This gives SAML and OIDC their natural redirect/callback environment. A native desktop client can be added later; it would use the system browser and a public OAuth client with PKCE, and would not embed a reusable client secret.

### What each concept contributes

| Concept | Question it answers | Application responsibility |
|---|---|---|
| SAML | Who authenticated at the enterprise IdP? | Act as a SAML service provider; validate the response/assertion and establish an application session. |
| SSO | Can the same IdP session sign the user into another application? | Maintain separate app sessions and redirect each application to the shared IdP. SSO is a behavior, not another protocol. |
| OIDC | Who signed in through an OAuth-based identity flow? | Act as an OIDC relying party; validate the ID token and login transaction. |
| OAuth | What delegated or machine access was granted to an API? | Act as an OAuth client and protected resource; enforce scopes and application policy. OAuth alone is not a login identity protocol. |
| SCIM | Which accounts and groups should exist, and are they active? | Expose a provisioning API that the IdP calls. SCIM does not sign users in. |
| Token authentication | What credential accompanies this request, and is it valid? | Distinguish session cookies, ID tokens, access tokens, refresh tokens, and application API tokens. JWT is a format, not an authorization policy. |
| Multi-tenant authorization | Can this principal perform this action on this customer's resource? | Enforce membership, roles, resource ownership, scopes, and tenant isolation on the server. |

Protocol foundations: [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html), [OAuth security best current practice](https://www.rfc-editor.org/rfc/rfc9700.html), and [SCIM protocol](https://datatracker.ietf.org/doc/html/rfc7644).

## 2. Identity provider selection

| Provider | Login and token capabilities | SCIM direction relevant to the lab | Recommendation / constraint |
|---|---|---|---|
| **authentik, self-hosted** | SAML, OAuth/OIDC, PKCE, signed access tokens, introspection and revocation | Can push users/groups into our application's SCIM service | Default. Local, repeatable, and covers the requested flows without a hosted tenant. Use static bearer authentication for SCIM; its OAuth-authenticated SCIM option is Enterprise. |
| **Okta Integrator Free Plan** | SAML/SSO, OAuth/OIDC, custom authorization server for the API | Outbound provisioning through a private SCIM integration | First hosted profile. Current plan lists SSO, Lifecycle Management, and API Access Management; allows 10 active users and can deactivate after 90 days without sign-ins. Requires eligible business-email signup. |
| **Keycloak** | SAML, OAuth/OIDC, service accounts, realms | Version 26.8 introduced supported native SCIM **into Keycloak** | Strong alternative for federation, but its inbound SCIM API does not establish outbound provisioning into our SaaS. Pair with another provisioner, or make Python-as-SCIM-client an additional lab. |
| **Microsoft Entra ID** | SAML enterprise applications, OIDC app registrations, API permissions | Outbound SCIM to custom applications | Optional enterprise profile. Current licensing distinguishes SaaS user provisioning, available in Free, from group provisioning/group application assignment, which require P1 or higher. Validate the target tenant's capabilities. |

Sources: [authentik OAuth/OIDC](https://docs.goauthentik.io/add-secure-apps/providers/oauth2/), [authentik SAML](https://docs.goauthentik.io/add-secure-apps/providers/saml/), [authentik SCIM](https://docs.goauthentik.io/add-secure-apps/providers/scim/), [Okta plan configuration](https://developer.okta.com/docs/reference/org-defaults/), [Keycloak 26.8 release](https://www.keycloak.org/2026/10/keycloak-2680-released), [Keycloak SCIM administration](https://www.keycloak.org/docs/latest/server_admin/#_scim), and [Entra licensing](https://learn.microsoft.com/en-us/entra/fundamentals/licensing).

**Important boundary:** Our two application tenants do not require the IdP itself to be a multi-tenant hosting platform. Use ordinary authentik applications/providers with explicit customer bindings. Authentik's separate enterprise tenancy feature is currently marked alpha and is outside this baseline. For a later independently administered customer-directory demonstration, run a second IdP instance or connect the second customer to Okta. [authentik tenancy](https://docs.goauthentik.io/sys-mgmt/tenancy/)

## 3. Application architecture

Use one repository and a modular Python codebase, with three small runtime entry points: Portal, Reports, and Resource API. Share domain services and policy code; keep application sessions and protocol registrations separate. This avoids a large distributed system while preserving the trust boundaries being taught.

```mermaid
flowchart LR
    B[Browser] --> P[Python Portal GUI]
    B --> R[Python Reports GUI]
    B <-->|OIDC / SAML redirects| I[authentik IdP]
    P -->|code exchange / discovery| I
    R -->|code exchange / discovery| I
    P -->|OAuth access token| A[Python Resource API]
    M[Machine demo client] -->|OAuth access token| A
    I -->|SCIM users and groups| S[Python SCIM endpoint]
    A -->|token introspection| I
    P --> Z[Shared authorization service]
    R --> Z
    A --> Z
    Z --> D[(Application PostgreSQL)]
    S --> D
```

The SAML session authorizes GUI operations through the shared policy service. It does not automatically become an OAuth access token. The API Explorer uses a separately obtained OAuth credential when the participant wants to call the bearer-token API.

### Technology choices

| Layer | Proposed choice | Reason |
|---|---|---|
| Runtime | Python 3.12 as the initial compatibility target; pin a tested patch release | Conservative starting point for native SAML/XML dependencies; verify support during the first spike. |
| Web/API | FastAPI + Uvicorn | Explicit protocol routes, dependency-based authentication, typed request models, and an inspectable API. |
| GUI | Jinja2 templates + HTMX + a small local CSS bundle | Python-centered implementation, normal browser redirects, and little frontend build machinery. |
| OAuth/OIDC | Authlib with HTTPX | Use established protocol handling and Starlette integration. |
| SAML | `python3-saml`, strict validation, Linux container | Reuse SAML validation; contain the `xmlsec`/`libxml2` dependency installation. |
| JWT verification | PyJWT with cryptographic support | Explicit algorithms, issuer/audience/time checks, and controlled JWKS resolution. |
| Persistence | PostgreSQL + SQLAlchemy + Alembic | Tenant constraints, transactions, provisioning state, audit history, and migrations. |
| Session storage | Server-side PostgreSQL session table initially | Immediate local invalidation without another service; cookie contains only an opaque session identifier. |
| SCIM | Dedicated FastAPI module with typed schemas and protocol-specific handlers | Make the supported SCIM contract explicit; do not model it as ordinary JSON CRUD. |
| Local ingress | Caddy or equivalent reverse proxy, local HTTPS certificates | Stable externally visible URLs for browser and container traffic. |
| Development | `uv`, pytest, HTTPX, Playwright, Ruff | Locked dependencies, protocol tests, browser flows, and readable implementation. |

Verify the Python/native-library combination before committing to a lockfile. Use maintained stable releases and record versions/image digests; do not let documentation examples silently pull `latest`. Authlib's [Starlette integration](https://docs.authlib.org/en/v1.7.0/oauth2/client/web/starlette.html) and the [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) are the integration references.

Starlette's default session middleware stores readable signed cookie data. It is not the token store for this design. Use server-side sessions, encrypt persisted refresh tokens, and keep client secrets on the backend. [Starlette session middleware](https://starlette.dev/middleware/)

### Suggested repository layout

```text
authn-authz-demo/
  codex-authn-authz-plan.md
  pyproject.toml
  uv.lock
  .env.example
  compose.yaml
  src/identity_lab/
    portal.py                 # Primary GUI entry point
    reports.py                # Separate application for SSO
    resource_api.py            # Bearer API and SCIM routes
    config.py
    authn/
      oidc.py
      saml.py
      sessions.py
      tokens.py
      providers/              # authentik / Okta / Entra adapters
    authz/
      context.py
      policies.py
      roles.py
    tenants/
      resolver.py
      connections.py
    scim/
      schemas.py
      routes.py
      filters.py
      service.py
    domain/                   # Projects, reports, memberships
    db/                       # Models and tenant-scoped repositories
    audit/
    templates/
    static/
  migrations/
  infra/
    proxy/
    authentik/                # Reviewed blueprint/config templates
    hosted/                   # Okta and optional Entra setup guides
  scripts/
    bootstrap.ps1
    doctor.ps1
    seed.py
    reset-demo.py
  tests/
    unit/
    integration/
    protocol/
    e2e/
  docs/
    setup-local.md
    setup-okta.md
    demo-scenarios.md
    troubleshooting.md
```

These are proposed implementation deliverables, not files that already exist. Keep provider-specific mappings in adapters/configuration; authorization code must not depend on one vendor's group claim shape.

### Route and registration examples

| Purpose | Acme example |
|---|---|
| Portal OIDC callback | `https://portal.identity.test/auth/oidc/acme-local/callback` |
| Reports OIDC callback | `https://reports.identity.test/auth/oidc/acme-local/callback` |
| Portal SAML ACS | `https://portal.identity.test/auth/saml/acme-local/acs` |
| Portal SAML metadata | `https://portal.identity.test/auth/saml/acme-local/metadata` |
| Portal SAML SP entity ID | `urn:identity-lab:portal:acme` |
| Business resource | `https://api.identity.test/api/tenants/acme/projects/{project_id}` |
| SCIM base | `https://api.identity.test/scim/acme-local/v2` |

Create separate authentik registrations such as `portal-acme`, `reports-acme`, `portal-acme-saml`, and `machine-acme`, plus the tenant's SCIM backchannel configuration. Repeat for Globex. Explicitly select an asymmetric signing certificate/key, keep per-provider issuer mode, and copy the actual issuer/audience values from the verified configuration into the application registry. Verify that JWKS publishes the expected public key. The `acme-local` route key is an application configuration lookup, not an issuer or an authorization claim.

## 4. GUI layout

Use a left navigation bar, a persistent tenant/account header, and an expandable protocol trace panel.

```text
+--------------------------------------------------------------------+
| Identity Lab | Customer: Acme | Signed in: Alice | Provider: local    |
+-------------------+------------------------------------------------+
| Overview          | Scenario title and learning objective          |
| Sign-in and SSO   |                                                |
| OAuth API Lab     | Controls -> Result -> Why allowed / denied     |
| Token Inspector   |                                                |
| Provisioning      | Current identity, tenant, roles, and resource  |
| Tenant Access     +------------------------------------------------+
| Audit Timeline    | Expand: protocol sequence and validation steps |
| Lab Setup         | Secrets redacted; correlation ID visible       |
+-------------------+------------------------------------------------+
```

| Screen | Controls and visible results |
|---|---|
| Overview | Environment health, selected IdP profile, scenario checklist, expected outcomes. |
| Sign-in and SSO | Choose a configured tenant/connection; sign in via OIDC or SAML; launch Reports; show independent app sessions; compare local logout with IdP logout. |
| OAuth API Lab | Select read/write scopes; authorize; call a fixed demo endpoint; run a machine-client example; show HTTP status and policy explanation. |
| Token Inspector | Show masked token metadata and separate panels for decoding, signature validation, claim validation, introspection, and authorization. Identify ID/access/refresh/session/API tokens clearly. |
| Provisioning | Users, groups, external identifiers, active status, last synchronization, inbound SCIM events, and a before/after change view. IdP edits remain in the IdP console. |
| Tenant Access | Tenant-specific membership/role matrix; project ownership; positive and negative cross-tenant scenarios. |
| Audit Timeline | Correlated authentication, token, provisioning, and authorization events, including denial reasons and policy versions. |
| Lab Setup | Configured issuers, callback URLs, SAML metadata, SCIM base URLs, certificate health, and connection tests. Restricted to the lab operator. |

The tenant selector expresses requested context; it never grants membership. Only authorized tenant choices are shown after sign-in, and every server operation checks them again. Trace data is operator-only, redacted, and rendered as escaped text. Do not send credentials or tokens to public token-decoding websites.

Protect cookie-authenticated mutations, including HTMX requests, local logout, and tenant switching, with CSRF tokens and origin checks; do not use GET for application data mutations. Rotate the session identifier after login and privilege/context changes; enforce idle and absolute expiration. The bearer API accepts its configured credential types without falling back to a browser session. Keep CORS closed unless a specific demo requires an explicit allowed origin. Set request-size limits, redact authorization headers/callback credentials, and escape displayed XML/JSON traces. Protocol callbacks use their protocol-specific correlation checks rather than a blanket exemption for other application routes.

Restrict machine-client execution, API-token management, reset controls, and identity-trust changes to the lab operator. A normal participant must not be able to turn the GUI into a proxy for privileged server-held credentials. Give the API Explorer fixed demo destinations rather than an arbitrary outbound URL field.

## 5. Environment setup

### Default local environment

Assume a Windows development machine with Docker Desktop using Linux containers/WSL2, Docker Compose v2, Git, an editor, and a current browser. Use Linux containers for the application as well as the IdP. Host Python/`uv` is optional if development runs entirely inside containers.

As a planning allowance, use a machine with **16 GB RAM**, allocating approximately **6-8 GB to the container environment**, and around **15 GB of free disk space** for images and test artifacts. These are lab estimates, not vendor minimums. Authentik alone documents a 2-core/2-GB minimum. Its current Compose deployment uses server, worker, and PostgreSQL; do not add Redis based on obsolete examples. [Installation](https://docs.goauthentik.io/install-config/install/docker-compose/), [Redis removal](https://docs.goauthentik.io/releases/2025.10/)

| Service | Browser-facing address | Internal purpose |
|---|---|---|
| Portal | `https://portal.identity.test` | Main GUI, OIDC callback, SAML ACS/metadata |
| Reports | `https://reports.identity.test` | Second relying party with its own host-only cookie |
| API | `https://api.identity.test` | Protected resources and tenant-specific SCIM endpoints |
| authentik | `https://idp.identity.test` | Authentication, authorization endpoints, directory, provisioning worker |
| Application database | No browser exposure | App data, sessions, policy, provisioning, audit |
| authentik database | No browser exposure | Separate IdP database and credentials |

Proposed network setup:

1. Map the four `.test` names to loopback in the Windows hosts file; this host configuration may require an administrator.
2. Issue local development TLS certificates and trust the local CA in the browser/host and relevant containers. Keep TLS verification enabled.
3. Give the reverse proxy matching Docker network aliases so containers resolve the **same HTTPS names**. A host-file entry alone does not configure container DNS.
4. Publish proxy ports on loopback. Keep databases and raw app ports internal. Forward host/protocol headers only from the trusted proxy.
5. Make discovery, JWKS, token exchange, callbacks, and SCIM reachable from the components that use them. Never substitute an internal Docker URL for the configured issuer.
6. Keep clocks synchronized. Store event timestamps in UTC and display them in the user's timezone.

Use the official authentik Compose as the reviewed starting point, pin it, and adapt it for the shared proxy/network. These protocol integrations do not require automatic outpost management, so omit an unnecessary worker Docker-socket mount. [Compose configuration](https://docs.goauthentik.io/install-config/install/docker-compose/)

Select a maintained stable authentik release **at least 2026.5**: the plan's per-provider grant restrictions depend on the Grant Types setting introduced then. Bootstrap must explicitly restrict grants rather than retain permissive defaults. [authentik 2026.5 release](https://docs.goauthentik.io/releases/2026.5/)

### Configuration and bootstrap contract

Separate nonsecret connection configuration from secret values. `.env.example` contains placeholders only. Local secrets/certificate private keys are ignored by Git and mounted or loaded at runtime.

| Configuration category | Required values |
|---|---|
| Application | Public base URLs, database URL, server-side session encryption/key material, explicit trusted hosts/proxy list |
| OIDC per connection | Trusted discovery URL and issuer, client ID, secret reference, callback, permitted scopes, expected API audience and token validation profile |
| SAML per connection | SP entity ID/ACS, trusted IdP entity ID/metadata/signing certificates, SP signing-key reference, identifier/attribute mapping |
| SCIM per connection | Base URL, bearer-token hash, fixed tenant/directory binding, allowed provisioning operations |
| Machine client | Provider/client registration, secret reference, expected machine subject, local tenant and scope grants |
| Demo seed | Acme/Globex resources, identities, group-to-role mappings, explicit connection trust relationships |

Implement `bootstrap.ps1` to generate local secret files, start the pinned stack, migrate the app database, load reviewed IdP configuration, seed synthetic identities, and report URLs. Implement `doctor.ps1` to check TLS, DNS from both host and containers, discovery issuer consistency, metadata, database health, and provisioning connectivity without printing secrets. Reset should target only the named demo environment and preserve configuration; destructive full reset must be a separate explicit operation.

### Setup required by demonstration

| Demonstration | IdP configuration | Application/environment requirement |
|---|---|---|
| OIDC login | Confidential web client per tenant/app; exact callback; signing key; `openid profile email`; authorization code + PKCE | Callback, transaction state/nonce, server-side session, trusted discovery/JWKS |
| SSO | Independent Portal and Reports registrations sharing an IdP browser session | Separate host-only cookies/session namespaces; same browser profile |
| SAML | SAML application per customer connection; SP metadata; ACS/entity ID; signed response/assertion; persistent subject | SAML toolkit/XML dependencies, trusted metadata, replay store, POST callback correlation |
| OAuth delegated API | API scopes such as `projects:read` and `projects:write`; consent/authorization policy | OAuth client flow, API token validation, scope checks and domain policy |
| OAuth machine API | Dedicated client-credentials provider/client and machine identity | Backend-only credentials, explicit machine grant in one tenant |
| SCIM lifecycle | Outbound provider, explicit assignment/group scope, endpoint and dedicated bearer token | Reachable SCIM service, Users/Groups/discovery routes, identity linking and deactivation handling |
| Token comparison | JWT access token issuance; refresh/introspection/revocation enabled as applicable | Token inspector; application-issued opaque-token store; expiry/revocation scenarios |
| Multi-tenancy | Separate connection/application bindings for Acme and Globex | Tenant-scoped data, memberships, policies, service-principal grants, cross-tenant negative tests |

### Hosted Okta profile

1. Create an Integrator Free Plan org and verify that SSO, Lifecycle Management, and API Access Management are available in that org before building on them.
2. Register Portal and Reports as OIDC web applications. Add a separate private SAML/SCIM integration using Okta's supported integration workflow; no public OIN submission is necessary for the lab.
3. Use the **custom** authorization server, normally `https://{org}/oauth2/default`, for the demo API. Set its audience, scopes, and an access policy/rule. The Integrator default server may have no basic policy initially. Access tokens from the org authorization server target Okta services and are not the demo API's credentials. Production custom-server use has a separate API Access Management licensing requirement. [Okta authorization servers](https://developer.okta.com/docs/concepts/auth-servers/)
4. Expose the necessary application endpoints through a stable public HTTPS development domain/tunnel with a publicly trusted certificate. Okta's SCIM service cannot call a localhost-only address. Update the registered callbacks/ACS/metadata to match the chosen public origins.
5. Route only the required lab endpoints through the public ingress, require the connection-specific SCIM credential, and keep operator/admin/debug pages private. Avoid an interactive tunnel authentication page in front of SCIM requests.
6. Configure user attribute mapping, assignments, and group push. Use different assignment and push groups where required by the provider workflow. Exercise create, update, group membership, and deactivation; use fixture tests for operations the provider does not send.

Follow the official [private SCIM connection guide](https://developer.okta.com/docs/guides/scim-provisioning-integration-connect/main/) and [SCIM testing guide](https://developer.okta.com/docs/guides/scim-provisioning-integration-test/main/). Treat provider access, public ingress, and group provisioning as setup checks, not assumptions.

For an optional Entra profile, create OIDC app registrations and API scopes/app roles, then a non-gallery enterprise application for SAML/SCIM. Use a dedicated test tenant and confirm group-related licensing. Start with tenant-specific issuers; add multi-directory onboarding and issuer allowlisting only after the application tenant model works. [Entra SCIM provisioning](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/use-scim-to-provision-users-and-groups)

## 6. Protocol implementation and demo flows

### A. OIDC login and SSO

Create tenant-specific Portal and Reports OIDC registrations. The backend initiates authorization code flow with PKCE S256, state, and nonce; binds the transaction to the chosen tenant/connection and initiating browser; and exchanges the code on the backend. Validate issuer, signature, audience, expiry, nonce, and applicable authorized-party claims before creating the session.

Use exact preconfigured callback URLs and return destinations. Store login transactions with a short expiry and single-use semantics. Request `offline_access` only for the refresh demonstration, and enable its provider scope mapping. [authentik provider creation](https://docs.goauthentik.io/add-secure-apps/providers/oauth2/create-oauth2-provider/)

**Demo:** Sign into Portal, open Reports, and observe another authorization redirect but no new credential prompt when the IdP session/policy permits SSO. Show that two independent app sessions now exist. Local logout removes one app session; a separate IdP logout scenario explains that global logout depends on each application's supported logout integration.

### B. SAML login

Implement metadata, login, and Assertion Consumer Service (ACS) routes under a configured connection ID. Exchange SP and IdP metadata. Use HTTP Redirect for the request and HTTP POST for the response. Configure persistent NameID and a deliberately documented immutable identifier mapping.

Require a trusted issuer, valid required signatures, expected audience/recipient/destination, time conditions, and request correlation. Record request/assertion identifiers for replay rejection. Use modern signing/digest algorithms and a toolkit's strict validation; do not write XML signature verification. IdP-initiated login, assertion encryption, and Single Logout are later extensions. [python3-saml validation](https://github.com/SAML-Toolkits/python3-saml), [authentik SAML configuration](https://docs.goauthentik.io/add-secure-apps/providers/saml/)

A cross-site SAML POST may omit the usual `SameSite=Lax` session cookie. Use a separate short-lived, `Secure`, `HttpOnly`, `SameSite=None` correlation cookie bound to the server-side AuthnRequest and one-time RelayState. Reject a missing/mismatched binding; RelayState alone is not proof of the initiating browser. Ordinary app sessions remain host-only and `SameSite=Lax`. Test this with a genuinely cross-site IdP, since sibling local hosts may conceal the problem.

**Demo:** View the request/response sequence, selected validated attributes, and resulting session. Then show expired, replayed, unsigned, wrong-audience, and wrong-connection assertions being rejected using controlled test fixtures.

### C. OAuth delegated and machine access

Expose tenant-owned project endpoints requiring scopes. Configure a visible consent step for the delegated demo. A read-scoped access token can read an authorized project but cannot write it; adding the write scope still requires a role that permits the action.

For machine access, create a dedicated provider/client per demo tenant with only `client_credentials`. Authentik supports a configured client secret that creates a service account, as well as explicit service-account/app-password credentials. Choose and document one supported method. Register the resulting subject as a local service principal with narrow tenant grants; do not treat it as a human member. [authentik machine authentication](https://docs.goauthentik.io/add-secure-apps/providers/oauth2/machine_to_machine/)

Disable unused grants in the lab configuration. Do not use implicit flow or password grant. Never put machine secrets in HTML or browser storage. [OAuth security guidance](https://www.rfc-editor.org/rfc/rfc9700.html)

### D. Token authentication and lifecycle

| Credential | Where it is used | Validation / teaching point |
|---|---|---|
| Session cookie | Portal or Reports | Opaque identifier resolved server-side; not an OAuth access token. |
| OIDC ID token | OIDC client login handling | Identity evidence for the client; rejected as API authorization. |
| JWT access token | Bearer Resource API | Signature plus issuer/audience/time checks, access-token discrimination, scopes, current local authorization. |
| Refresh token | Backend to IdP token endpoint | Obtain another access token; never accepted by the Resource API. |
| App-issued opaque API token | Dedicated comparison endpoint | Random high-entropy secret, stored as a hash, scoped to tenant/actions, expiring and revocable. Label it as an application API token, not an authentik-issued OAuth token. |
| SCIM bearer token | One provisioning connection | Separate credential namespace; cannot call business APIs or select another tenant. |

For the **authentik baseline API**, require both JWT verification and authenticated introspection against the configured issuing provider. Its implementation can introspect access and refresh tokens without a dependable token-type discriminator, so `active=true` alone is insufficient. Require the expected issuer/audience, valid JWT profile, active introspection result, expected client, necessary scopes, and local principal/tenant policy. The baseline's opaque refresh tokens fail JWT verification; ID tokens fail exact-token introspection. Test both substitution rejection paths against the pinned release before considering this gate complete. [authentik introspection implementation](https://github.com/goauthentik/authentik/blob/main/authentik/providers/oauth2/views/introspection.py), [token introspection standard](https://www.rfc-editor.org/rfc/rfc7662.html)

Record actual audience semantics for each provider: do not assume authentik uses the same audience format as Okta. Accept only explicitly configured issuer/audience/client combinations, and use the matching confidential provider's introspection credentials. Inspect an unverified issuer only to select from that closed configuration; never fetch arbitrary discovery/JWKS URLs from token contents. The cited source branch is moving: Phase 0 must verify its behavior against the selected immutable release.

The inspector should distinguish a successful signature check from current token activity and final access permission. In the baseline, avoid positive introspection caching so revocation is visible. On IdP failure, deny protected operations and report a dependency error rather than silently falling back. An optional later offline-JWT mode needs a provider-specific, unambiguous access-token validation profile and an explicit bounded-revocation explanation. [JWT validation guidance](https://www.rfc-editor.org/rfc/rfc8725.html)

**Demo:** Expiry, altered token, wrong issuer/audience, missing scope, ID-token substitution, refresh-token substitution, token revocation, signing-key rotation, and opaque-token revocation. Show that JWT payloads are encoded and signed, not automatically encrypted. Never imply that local logout universally revokes all issued access tokens.

### E. SCIM provisioning

The direction is **authentik/Okta -> Python SCIM service -> application membership**. Give each provisioning connection a base URL such as `https://api.identity.test/scim/acme-local/v2` and a separate credential. The credential resolves to a fixed connection and tenant; validate that the path agrees with it.

Implement this deliberate interoperability subset:

- Discovery: `ServiceProviderConfig`, `Schemas`, and `ResourceTypes`.
- `Users` and `Groups`: list, retrieve, create, replace, patch, and delete.
- Core fields: immutable application `id`, source `externalId`, `userName`, name, emails, `active`, group `displayName`, and group members.
- SCIM media types, schema URNs, list/error envelopes, one-based pagination, uniqueness conflicts, and supported filters.
- Filters needed by the selected providers, including equality on `userName`, `externalId`, and group `displayName`; reject unsupported filter syntax explicitly.
- Atomic PATCH handling, including member removal paths; retry-safe updates and duplicate-create recovery.

Advertise only implemented capabilities, with Bulk disabled initially. This is a tested subset, not a claim of complete SCIM conformance. [SCIM protocol](https://datatracker.ietf.org/doc/html/rfc7644), [SCIM schemas](https://datatracker.ietf.org/doc/html/rfc7643)

Attach the authentik SCIM provider as a backchannel provider. Explicitly restrict user assignment and group synchronization, exclude service accounts, and verify the actual initial synchronization payloads. Support PUT for user changes and PATCH for membership changes. Align SCIM `externalId`, OIDC subject mode, and persistent SAML NameID through reviewed mappings; never infer identity equivalence from matching emails. [SCIM provider setup](https://docs.goauthentik.io/add-secure-apps/providers/scim/create-scim-provider/), [SCIM synchronization behavior](https://docs.goauthentik.io/add-secure-apps/providers/scim/)

Treat `active=false` as deactivation of the provisioned account and its effective membership in that tenant. Invalidate that tenant's sessions and recheck current membership on every protected request, including requests carrying previously issued tokens. Preserve audit history and access in another tenant when independently authorized. Delete removes the provisioned resource from SCIM visibility while retaining an internal tombstone/audit trail.

**Demo:** Create user -> synchronize -> sign in -> add a mapped group -> gain an action -> remove group -> lose it -> deactivate user -> current session/API call denied. Display the IdP change time and SCIM receipt time separately; provisioning is asynchronous, and denial begins after the local change commits. An IdP outage does not constitute a successful synchronization.

## 7. Multi-tenant authorization design

Start with one application database and a shared schema. Every tenant-owned row has `tenant_id`. Include tenant identity in repository methods, uniqueness constraints, cache keys, audit queries, background jobs, and relevant foreign keys. PostgreSQL row-level security can be an additional phase after application checks work; it is not needed to make the first model understandable.

### Principal and data model

| Entity | Essential fields / invariant |
|---|---|
| Tenant | ID, slug, name, status |
| IdentityConnection | Tenant ID, provider type, trusted issuer/entity ID, client/SP registration, directory mapping, secret references |
| User | Internal immutable ID; email is a profile attribute, not the global identity key |
| ExternalIdentity | Connection/directory context, issuer, immutable subject, protocol, user ID; unique within its trust context |
| ProvisionedAccount | Tenant, provisioning connection, SCIM ID, external ID, user link, active state, tombstone |
| Membership | Tenant ID, user ID, active state, role assignments and authoritative source |
| Group / GroupMember | Tenant/connection, immutable external group ID, members; explicit group-to-role mapping |
| ServicePrincipal / Grant | Trusted issuer/client/subject, active state, tenant-specific scopes/actions |
| Project / Report | Tenant ID, resource ID, owner ID and any classification attributes |
| Session / LoginTransaction | App/tenant/connection binding, expiry, revocation, one-time transaction state |
| API token / SCIM credential | Hash, credential kind, connection or tenant binding, grants, expiry/revocation |
| AuditEvent | Tenant, principal, action/resource, decision/reason, source, correlation ID, timestamp |

OIDC identity uses trusted issuer plus subject; SAML identity includes trusted IdP and NameID format/value. Linking those identities to a provisioned account requires an explicitly configured immutable identifier relationship in the same directory/tenant trust context. Provider registrations may have different issuers or pairwise subjects. Ambiguous linking fails closed and requires an operator-reviewed mapping; matching an email address does not merge accounts.

Support two explicit onboarding modes: **provisioned-only** for the completed lifecycle demo, and **JIT** for an isolated comparison. A previously disabled/tombstoned membership must not be recreated by JIT login. Keep SCIM-managed role assignments authoritative; stale login claims must not restore a role removed by provisioning.

### Initial role matrix

| Action in the selected tenant | Viewer | Editor | Tenant admin | Machine reader |
|---|---:|---:|---:|---:|
| Read projects/reports | Yes | Yes | Yes | With read scope/grant |
| Create project | No | Yes | Yes | No |
| Edit own project | No | Yes | Yes | No |
| Edit another user's project | No | No | Yes | No |
| View tenant membership/audit | No | No | Yes | No |
| Configure identity trust or SCIM credentials | No | No | No | No |
| Access another tenant without a grant | No | No | No | No |

Identity-trust configuration belongs to a separate lab operator role. Tenant admins can manage permitted application settings but cannot bypass authoritative SCIM assignments. Roles demonstrate RBAC; the editor's ownership condition demonstrates an attribute-based rule. Group names do not grant privileges automatically: map known external group IDs to explicit roles.

Evaluate access in this order:

```text
valid credential and active principal
  -> configured connection permits the requested tenant
  -> active human membership or machine grant exists
  -> requested resource belongs to that tenant
  -> role permits action and ownership/attribute conditions pass
  -> required OAuth/API-token scope passes, when token-authenticated
  -> allow and record the decision
```

Syntactically valid `tenant_id` headers, URLs, claims, or form fields never suffice. A user with memberships in both companies can switch only into an authorized connection/context. Scope cannot enlarge role permissions, and a role cannot enlarge the tenant boundary. Return 401 for invalid credentials, 403 for insufficient permission on a known accessible context, and 404 where exposing another tenant's object existence would leak information. Internal audit events retain the specific denial reason.

Switching between tenant-specific connections starts a target-bound authentication transaction; the existing IdP session may satisfy it through SSO. Establish the target session context and obtain target-bound OAuth tokens instead of relabeling the old ones. Bind stored delegated credentials to application, tenant, connection, subject, client, and granted scopes. Check this binding again when the API Explorer uses a token, including with multiple browser tabs open.

### Seed identities

| Identity | Acme | Globex | Demonstration |
|---|---|---|---|
| Alice | Tenant admin | None | Administration stays within Acme |
| Bob | Editor | None | Can edit owned projects, not others |
| Carol | Viewer | Editor | Same person, different permissions by tenant |
| Dave | None | Tenant admin | Second customer's directory/access |
| Erin | Initially inactive | None | Provisioning, activation and offboarding |
| Acme report service | Machine read grant | None | Nonhuman access, cross-tenant denial |

Use synthetic accounts and at least two projects per tenant with different owners. Deliberately include duplicate display names and a cross-directory email collision in tests to verify safe identity linking.

## 8. Implementation phases and exit criteria

Planning estimate for one experienced developer: **approximately 4-6 focused weeks** for a polished local lab plus one hosted interoperability pass. Account access and native-library/provider incompatibilities can change this. The first runnable demonstration should arrive during the foundation/OIDC phase.

| Phase | Deliverables | Exit criterion |
|---|---|---|
| 0. Feasibility and versions, 1-2 days | Pin candidate images/libraries; build SAML dependencies; configure HTTPS; probe authentik token claims/introspection and SCIM traffic | Real login, signed SAML parsing, representative token-type rejection, and observed provisioning requests establish a viable stack |
| 1. Foundation and OIDC, 3-4 days | Compose, migrations, GUI shell, tenant data, session storage, Portal OIDC, initial policy service | Two tenants have isolated resources and a successful OIDC login; cross-tenant request is denied |
| 2. SSO and SAML, 3-4 days | Reports app, separate sessions, SAML metadata/ACS, correlation/replay protections | SSO works across apps; cross-site SAML POST works; replay and wrong-connection assertions fail |
| 3. OAuth and tokens, 3-4 days | Delegated API, machine client, inspector, JWT/introspection gates, opaque API-token comparison | Scope/role boundaries and token-substitution/expiry/revocation tests pass |
| 4. SCIM lifecycle, 4-5 days | Discovery/Users/Groups, mappings, deactivation, audit timeline | Actual IdP-driven provisioning and group changes work; offboarded user loses local access after sync |
| 5. Integration and presentation, 3-4 days | Full scenario runner, error explanations, reset/doctor scripts, test fixtures, docs | Repeatable local demo from a clean setup with no manual database edits |
| 6. Hosted interoperability, 2-3 days | Okta profile, public HTTPS routing, provider-specific mappings | SAML/OIDC/API and user/group provisioning pass against the hosted tenant, or exact entitlement blockers are documented |

Implement tenant isolation and credential validation as each endpoint is added. Do not defer those controls to the final phase. Completion of a phase requires observed behavior, not merely a successful happy-path screenshot.

## 9. Verification and demonstration script

### Required verification

- Unit tests: tenant resolution, role/ownership decisions, membership state, connection trust and identity linking.
- Protocol tests: OIDC state/nonce/PKCE/replay failures; SAML signatures/correlation/replay; JWT algorithms/issuer/audience/expiry; ID/refresh-token substitution.
- SCIM contract tests: pagination/filtering, duplicate creates, PUT/PATCH, group removal, malformed requests, credential/path mismatch, deactivation and retry behavior.
- Integration tests: real pinned authentik and PostgreSQL; actual provisioning and token introspection; provider outage and signing-key rotation.
- Browser tests: separate app sessions, SSO, genuinely cross-site SAML callbacks, role-aware controls, direct API bypass attempts, logout and deactivation.
- Tenant isolation tests: list/get/create/update/delete, group references, machine grants, audit visibility, and attempts to switch tenant in a request body or URL.
- Hosted smoke tests: run manually against the test tenant as needed; keep the repeatable core suite local and deterministic.

### A 20-30 minute walkthrough

1. Open environment health; introduce Acme and Globex and the distinction between authentication, provisioning, and authorization.
2. Log in to Portal with OIDC as Carol; inspect the verified identity and current membership.
3. Open Reports to demonstrate SSO and separate application sessions.
4. Use SAML in a fresh Portal session; inspect the different protocol exchange and same domain policy behavior.
5. Call a read API, attempt a write with insufficient scope, then demonstrate that write scope still cannot override a Viewer role.
6. Run a machine-client request; show that it has no browser session and cannot cross into Globex.
7. Compare a JWT access token with an app-issued opaque token; show rejected ID/refresh tokens and revocation effects.
8. In the IdP, provision Erin and add a mapped group; observe SCIM events and the resulting access.
9. Remove the group and deactivate Erin; verify denial using an existing local session/token after the SCIM update arrives.
10. Attempt a cross-tenant project request and inspect the server-side denial explanation.
11. Reset only the scenario data and demonstrate that the setup is reproducible.

## 10. Boundaries and later extensions

The first release is a teaching application with real protocol integrations, not a new general-purpose IdP or an assertion of production certification. Its baseline includes all six requested topics using one local provider and application-owned authorization.

Add these only after the core flow is reliable:

- MFA/passkeys and step-up authentication with validated assurance claims.
- OIDC back-channel logout and SAML Single Logout, tested per provider.
- Independent customer IdPs, approved connection onboarding, and certificate rollover.
- PostgreSQL row-level security or a policy engine such as OPA/OpenFGA for a comparative authorization exercise.
- OAuth device flow, token exchange, DPoP or mTLS, and explicit offline-JWT revocation tradeoffs.
- Native desktop GUI/client using the system browser and PKCE.
- Reverse-direction SCIM client provisioning into Keycloak's native SCIM API.

**Definition of done:** A fresh documented environment can run the walkthrough, real IdP provisioning changes affect application access, prohibited cross-tenant requests fail on the server, credential types cannot substitute for one another, and the GUI explains each outcome without revealing secrets.
