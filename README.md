# Corbado

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Corbado is a passkey-first authentication platform that helps companies add WebAuthn passkeys to their products. The Corbado Backend API manages users, login identifiers, sessions, passkeys/credentials, and connect tokens, while passkey intelligence and analytics surface readiness, adoption, and per-user debugging for passwordless rollouts.

**Areas:** Authentication · Passkeys · WebAuthn · Passwordless · CIAM · Identity

## Corbado on APIs.io

Everything profiled for Corbado is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/corbado/](https://apis.io/providers/corbado/)** — or go straight to one of the APIs or properties below.

### APIs (7)

- [Corbado Exports API](https://apis.io/apis/corbado/corbado-exports-api/) — Project data exports and download links.
- [Corbado Identifiers API](https://apis.io/apis/corbado/corbado-identifiers-api/) — Manage login identifiers (email, phone, username) attached to a user.
- [Corbado PasskeyEvents API](https://apis.io/apis/corbado/corbado-passkeyevents-api/) — Record and query passkey lifecycle events for a user.
- [Corbado Passkeys API](https://apis.io/apis/corbado/corbado-passkeys-api/) — WebAuthn passkey registration and login ceremonies and verification.
- [Corbado Sessions API](https://apis.io/apis/corbado/corbado-sessions-api/) — List and revoke authenticated sessions.
- [Corbado Users API](https://apis.io/apis/corbado/corbado-users-api/) — Create and manage end users and their social logins and credentials.
- [Corbado Connect Tokens API](https://apis.io/apis/corbado/corbado-connect-tokens-api/) — Short-lived tokens authorizing Corbado Connect frontend flows.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Corbado Webhooks](https://apis.io/asyncapis/corbado/corbado-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Corbado Agentic Access](https://apis.io/agentic-access/corbado/corbado-agentic-access/)

#### JSON Schema (26)

The data models the API reads and writes.

- [ConnectToken](https://apis.io/schemas/corbado/corbado-connect-token/)
- [ConnectTokenCreateReq](https://apis.io/schemas/corbado/corbado-connect-token-create-req/)
- [ConnectTokenList](https://apis.io/schemas/corbado/corbado-connect-token-list/)
- [ConnectTokenUpdateReq](https://apis.io/schemas/corbado/corbado-connect-token-update-req/)
- [CredentialList](https://apis.io/schemas/corbado/corbado-credential-list/)
- [ExportDownloadLink](https://apis.io/schemas/corbado/corbado-export-download-link/)
- [ExportList](https://apis.io/schemas/corbado/corbado-export-list/)
- [GenericRsp](https://apis.io/schemas/corbado/corbado-generic-rsp/)
- [Identifier](https://apis.io/schemas/corbado/corbado-identifier/)
- [IdentifierCreateReq](https://apis.io/schemas/corbado/corbado-identifier-create-req/)
- [IdentifierList](https://apis.io/schemas/corbado/corbado-identifier-list/)
- [IdentifierUpdateReq](https://apis.io/schemas/corbado/corbado-identifier-update-req/)
- [PasskeyAppendStartReq](https://apis.io/schemas/corbado/corbado-passkey-append-start-req/)
- [PasskeyData](https://apis.io/schemas/corbado/corbado-passkey-data/)
- [PasskeyEvent](https://apis.io/schemas/corbado/corbado-passkey-event/)
- [PasskeyEventCreateReq](https://apis.io/schemas/corbado/corbado-passkey-event-create-req/)
- [PasskeyEventList](https://apis.io/schemas/corbado/corbado-passkey-event-list/)
- [PasskeyFinishReq](https://apis.io/schemas/corbado/corbado-passkey-finish-req/)
- [PasskeyLoginStartReq](https://apis.io/schemas/corbado/corbado-passkey-login-start-req/)
- [PasskeyStartRsp](https://apis.io/schemas/corbado/corbado-passkey-start-rsp/)
- [PasskeyVerifySignedDataReq](https://apis.io/schemas/corbado/corbado-passkey-verify-signed-data-req/)
- [SessionList](https://apis.io/schemas/corbado/corbado-session-list/)
- [User](https://apis.io/schemas/corbado/corbado-user/)
- [UserCreateReq](https://apis.io/schemas/corbado/corbado-user-create-req/)
- [UserList](https://apis.io/schemas/corbado/corbado-user-list/)
- …and 1 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Corbado Context](https://apis.io/jsonld/corbado/corbado-context/)

#### Collections (8)

Postman and Open Collection request collections.

- [Corbado Backend API](https://apis.io/collections/corbado/open-corbado/)
- [Corbado Backend ConnectTokens API](https://apis.io/collections/corbado/open-corbado-connecttokens-api/)
- [Corbado Backend ConnectTokens Exports API](https://apis.io/collections/corbado/open-corbado-exports-api/)
- [Corbado Backend ConnectTokens Identifiers API](https://apis.io/collections/corbado/open-corbado-identifiers-api/)
- [Corbado Backend ConnectTokens PasskeyEvents API](https://apis.io/collections/corbado/open-corbado-passkeyevents-api/)
- [Corbado Backend ConnectTokens Passkeys API](https://apis.io/collections/corbado/open-corbado-passkeys-api/)
- [Corbado Backend ConnectTokens Sessions API](https://apis.io/collections/corbado/open-corbado-sessions-api/)
- [Corbado Backend ConnectTokens Users API](https://apis.io/collections/corbado/open-corbado-users-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Corbado API Rules](https://apis.io/rules/corbado/corbado-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Corbado Authentication](https://apis.io/security/corbado/corbado-authentication/)
- [Corbado Domain Security](https://apis.io/security/corbado/corbado-domain-security/)
- [Corbado Trust Center](https://apis.io/security/corbado/corbado-trust-center/)
- [Corbado Vulnerability Disclosure](https://apis.io/security/corbado/corbado-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Corbado Plans Pricing](https://apis.io/plans/corbado/corbado-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Corbado Rate Limits](https://apis.io/rate-limits/corbado/corbado-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Corbado Finops](https://apis.io/finops/corbado/corbado-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.corbado.com)
- [Documentation](https://docs.corbado.com)
- [Getting started](https://docs.corbado.com/corbado-connect/overview/getting-started)
- [API reference](https://docs.corbado.com/api-reference/overview)
- [Pricing](https://www.corbado.com/pricing)
- [Sign up](https://www.corbado.com/observe/sign-up-and-recovery)
- [Blog](https://www.corbado.com/blog)
- [Security](https://www.corbado.com/security)
- [Compliance](https://trust.corbado.com/)
- [Terms of service](https://www.corbado.com/terms)
- [Privacy policy](https://www.corbado.com/privacy-policy)
- [GitHub](https://github.com/corbado)

## API Evangelist rating

**Kin Score 35.8** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 55.2 |
| Contract governance | 13.6 |
| Operational transparency | 21.4 |
| Developer ergonomics | 32.1 |
| Access clarity | 17.0 |

**Agent readiness 27.7** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 22.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/corbado/](https://apis.io/providers/corbado/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Corbado: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/corbado/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
