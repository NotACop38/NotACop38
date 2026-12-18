# Tyler Graves

**Cybersecurity AI Engineer** with a background in AI security, detection engineering, incident response, OT/ICS security, and reverse engineering.

[LinkedIn](https://www.linkedin.com/in/tyler-graves-security)

## Current Projects

- **GPU weight integrity monitor.** Re-hashes LLM weights in GPU memory with a hand-written PTX kernel and checks them against a signed BLAKE3 Merkle manifest, or against a baseline captured at load time when the serving stack repacks tensors. A flipped bit is traced to the tensor and byte, and the monitor can alert, restore the weights, or stop serving. The host library is x86-64 assembly, BLAKE3 included.
- **UEFI media-inspection kiosk.** Checks USB drives before they enter an isolated control network. It boots as one UEFI application with no operating system, never exits boot services, and reads the drive through its own GPT, FAT, and exFAT parsers: fuzzed C11 with no malloc and no recursion. Hashing is SHA-NI assembly and the policy is Ed25519-signed.
- **Air-gap red-team toolkit.** Jumps air gaps over audio (FSK with Reed-Solomon) and screen-to-camera QR. Then it works the OT network: discovery, exploitation, credential harvesting, and persistence, with C2 and exfil tunneled through Modbus registers. Built for authorized engagements.

The source for these projects is private.

**Languages:** Python, C, Rust, PowerShell, x86-64 assembly

## CVEs

- **[CVE-2026-152186](https://github.com/oban-bg/oban_web/security/advisories/GHSA-w6r9-q7f6-fcc4)** (Critical, CVSS 9.3) in Oban Web, the dashboard for the Elixir job library Oban. The standalone oban-dash image shipped a hard-coded `secret_key_base`, so an attacker could bypass Basic Auth and read-only mode. Fixed in 2.13.4.
- **[CVE-2026-142372](https://github.com/team-alembic/ash_authentication/security/advisories/GHSA-w35m-cw7f-6fpm)** (Critical, CVSS 9.1) in AshAuthentication, the authentication extension for Ash. When an OAuth2 or OIDC user lookup returned nothing, sign-in fell back to matching an account by its upsert identity, so an attacker who controls an identity provider account could be signed in as another local user. Fixed in 4.15.3 and 5.0.0-rc.20.
- **[CVE-2026-141258](https://github.com/livebook-dev/livebook/security/advisories/GHSA-wf7x-6vrg-w474)** (High, CVSS 8.9) in Livebook, the interactive notebook app for Elixir. Notebook attachments were served as HTML on the Livebook origin, so an imported notebook could run code on the host when a user clicked a link. Fixed in 0.19.12 and 0.18.8.
- **[CVE-2026-151203](https://github.com/livebook-dev/livebook/security/advisories/GHSA-qqgq-jfp9-737j)** (High, CVSS 8.9) in Livebook, the interactive notebook app for Elixir. Kino widget assets were served as HTML on the Livebook origin, so a JS-view widget could escape its cross-origin iframe and run script on that origin. Fixed in 0.19.13.
- **[CVE-2026-125657](https://github.com/ash-project/ash_graphql/security/advisories/GHSA-f6hw-6rgq-76gr)** (High, CVSS 8.7) in AshGraphql, the GraphQL extension for the Elixir framework Ash. The Relay `node` query bypassed the configured depth limit, allowing denial of service through a single deeply nested request. Fixed in 1.13.1.
- **[CVE-2026-151683](https://github.com/eclipse-ditto/ditto/security/advisories/GHSA-hx7x-932h-mq5h)** (High, CVSS 8.7) in Eclipse Ditto, the IoT digital twin framework. A rejected "create" for an existing Thing left the requester's policy ID cached, so any authenticated user who knew a Thing's ID could read, change and take over that Thing. Fixed in 3.8.17 and 3.9.12.
- **[CVE-2026-135700](https://github.com/ash-project/ash_admin/security/advisories/GHSA-jfcc-4ph7-j43x)** (High, CVSS 8.5) in AshAdmin, the admin UI for Ash. The markdown editor preview rendered stored markdown without sanitizing it, so a user who could write a markdown field could run script in an administrator's browser. Fixed in 1.5.1.
- **[CVE-2026-151685](https://github.com/eclipse-ditto/ditto/security/advisories/GHSA-822q-9r9r-ppgj)** (High, CVSS 8.4) in the Eclipse Ditto Explorer UI. Thing attribute and feature keys were written into a dropdown without escaping, so a device that could write one attribute could run script in an operator's browser and steal their credentials. Fixed in 3.8.17 and 3.9.12.
- **[CVE-2026-133564](https://github.com/ash-project/ash_admin/security/advisories/GHSA-w5m5-j8c3-86gh)** (High, CVSS 7.6) in AshAdmin. The `table` URL parameter could point a resource at any database table, letting an AshAdmin user read, update, and delete rows that no resource exposes. Fixed in 1.5.2.
- **[CVE-2026-155725](https://github.com/Kludex/starlette/security/advisories/GHSA-g2cf-gvmv-xqv6)** (High, CVSS 7.5) in Starlette, the Python ASGI framework behind FastAPI. Multipart form parsing decoded fields with any client-chosen charset, so a single unauthenticated request could pick a quadratic-time codec and block the event loop for seconds to minutes. Fixed in 1.11.0.
- **[CVE-2026-147723](https://github.com/fastify/session/security/advisories/GHSA-9cp3-677p-wg6w)** (Medium, CVSS 6.8) in @fastify/session, the session plugin for Fastify. With `secure: 'auto'`, a session first created over HTTP kept its cookie settings, so later HTTPS responses, including session regeneration at login, reissued the cookie without the `Secure` attribute. Fixed in 11.2.2.
- **[CVE-2026-149191](https://github.com/ash-project/ash_graphql/security/advisories/GHSA-j7wg-rpxf-4prp)** (Medium, CVSS 6.0) in AshGraphql. The `load_fields` helper loaded requested fields without the actor, so custom queries and mutations that called it bypassed field policies. Fixed in 1.13.2.
- **[CVE-2026-149224](https://github.com/ash-project/ash_phoenix/security/advisories/GHSA-9j89-x2fw-gqv7)** (Medium, CVSS 6.0) in AshPhoenix, the Phoenix integration for Ash. `AshPhoenix.FilterForm` built filters without applying field policies, so a user could probe the values of hidden fields through filter results. Fixed in 2.3.27.
- **[CVE-2026-144442](https://github.com/phoenixframework/phoenix_live_view/security/advisories/GHSA-j3px-pm98-mpw3)** (Medium, CVSS 5.3) in Phoenix LiveView. `dynamic_tag/1` accepted tag names containing spaces, `/`, or `=`, allowing attribute injection and cross-site scripting wherever an attacker can influence the tag name. Fixed in 1.0.21, 1.1.35, and 1.2.16.
- **[CVE-2026-137446](https://github.com/ash-project/ash/security/advisories/GHSA-q472-8jmg-pv57)** (Low, CVSS 2.1) in Ash itself. Generic actions ran their transaction hooks before authorization, so hook code executed for callers the policies deny. Fixed in 3.39.2.
- **[CVE-2026-146897](https://github.com/oban-bg/oban_web/security/advisories/GHSA-hfx3-3q4m-rqmw)** (Low, CVSS 2.0) in Oban Web. Search suggestion highlighting rendered values without escaping, allowing stored HTML injection in the dashboard. Fixed in 2.13.4.

## Open Source Contributions

- **team-alembic/ash_authentication.** Rejects an OAuth2 or OIDC sign-in when the identity's user can no longer be read. [Commit](https://github.com/team-alembic/ash_authentication/commit/c3643ab9ba81838f0d7a7f4e864b997fb3d80c8d) · [GHSA-w35m-cw7f-6fpm](https://github.com/team-alembic/ash_authentication/security/advisories/GHSA-w35m-cw7f-6fpm)
- **intlify/vue-i18n.** Closes an SVG and MathML bypass in the translated-HTML sanitizer. [Commit](https://github.com/intlify/vue-i18n/commit/f3975d2bdce79637ee93cba4fdbf92236ec92eea) · [GHSA-c5hr-7299-fgvf](https://github.com/intlify/vue-i18n/security/advisories/GHSA-c5hr-7299-fgvf)
- **fastify/session.** Re-resolves the cookie's `Secure` setting when a session is regenerated with `secure: 'auto'`. [Commit](https://github.com/fastify/session/commit/a7958a467bc5290ee55321e95fd70f450ad6d05b) · [GHSA-9cp3-677p-wg6w](https://github.com/fastify/session/security/advisories/GHSA-9cp3-677p-wg6w)
