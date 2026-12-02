# Codex Review of Claude's Authentication and Authorization Plan

**Review date:** November 24, 2026  
**Reviewed document:** [claude-authn-authz-plan.md](claude-authn-authz-plan.md)

**I agree with the overall direction, but I would revise the plan before implementation.** It is a strong design for an advanced identity learning workbench.

Keycloak is a defensible choice for OAuth/OIDC, SAML, brokering, and organization/realm comparisons. PySide6 also adds genuine value by demonstrating a native public client using the system browser and PKCE. My earlier authentik/browser recommendation prioritized a smaller setup with built-in outbound SCIM.

## Recommended changes

1. **Complete the SCIM lifecycle architecture.**

   The joiner/mover/leaver scenario in Section 7.7 implies `HR → Keycloak → application`, but the plan correctly acknowledges that Keycloak's SCIM support is inbound. Something still needs to propagate changes into the application. Make an outbound provisioner a required component of that scenario, or explicitly implement a bridge. SSO alone does not provide that lifecycle synchronization.

2. **Make immediate deprovisioning an enforced requirement.**

   The request pipeline in Section 7.6 needs a mandatory check of current tenant membership and active status. Otherwise, a previously issued JWT can continue granting access after SCIM disables the account. Deactivation should affect the relevant tenant membership; stale group claims or JIT login must not recreate removed access.

3. **Specify identity linking per connection.**

   The SCIM linking description in Section 7.5 assumes `externalId`, OIDC subject, and persistent SAML NameID line up. They do not automatically match, especially through an identity broker. Define and test an immutable identifier mapping for each connection. The Entra-specific `objectId → externalId` mapping is a good example; its OIDC `sub` is a different, application-specific identifier. [Microsoft's claim definitions](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference)

4. **Correct the Entra licensing statements.**

   The repeated assertion that all SCIM provisioning requires P1/P2 is too broad. Microsoft currently lists automated SaaS **user provisioning under Free**, while **group provisioning requires P1 or higher**. P1 remains appropriate for the planned group and Conditional Access demonstrations, but a users-only SCIM lab should not be ruled out. [Microsoft licensing table](https://learn.microsoft.com/en-us/entra/fundamentals/licensing#features-by-license)

5. **Tighten the lab's own access controls.**

   Full-token traces in Section 7.7 and check-disabling controls in Section 12 need explicit operator authentication and restricted trace subscriptions. A `.test` hostname does not enforce localhost-only access. Bind published ports to loopback, redact tokens by default, and make full-token reveal temporary and deliberate. Treat the machine-credential console as a privileged operator tool, separate from the public native-client demonstration.

6. **Narrow the RLS guarantee.**

   The Phase 5 acceptance criterion overstates what happens when application checks are disabled. RLS can catch a missing tenant filter **when the authenticated database tenant context is correct**. It cannot repair an application setting the wrong tenant context, and OPA still requires the application to enforce its decision. Demonstrate that specific protection. [PostgreSQL RLS documentation](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)

## Token details to correct

RFC 9068 compliance requires explicit configuration and validation beyond "this is a JWT," and Entra's `roles` claim can appear in user tokens as well as application tokens. [RFC 9068](https://www.rfc-editor.org/rfc/rfc9068.html), [Entra token claims](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference)

## Implementation scope

**I would simplify the first release.** Move tenant isolation and baseline authorization into Phase 0/1, then finish OIDC, SAML, API tokens, and real SCIM provisioning. Add DPoP, PAR, token exchange, encrypted assertions, advanced logout, and multiple hosted providers afterward.

I would retain Claude's desktop/Keycloak design if native-client development is an important learning objective. The principal improvement is a smaller first milestone with precise identity linking, provisioning, and authorization guarantees.
