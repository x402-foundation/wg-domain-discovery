# Domain Discovery Working Group Charter

**Status:** Last Updated on 8 Dec 2026 

## Purpose

The Domain Discovery Working Group defines how a client, given a domain, learns which operations the domain offers, what they cost and how to pay, before making a request. Today services publish payment information in inconsistent formats and locations, so clients cannot reliably find what is payable. The group will specify a discovery format for x402 that builds on OpenAPI and reuses x402's own payment fields, so advertised terms can be checked against the live 402 response, which stays authoritative. The aim is a specification that SDKs, managed providers and crawlers implement the same way.

## Strategic Objectives

Define one open way for services to publish what they sell over x402, so that any client, agent or aggregator can read it the same way.

- Build on OpenAPI rather than inventing a new format. How discovery extends OpenAPI (for example, x- fields) will be decided after consulting the OpenAPI Initiative.
- Reuse x402 v2's own payment fields and names.
- Version the discovery specification on its own, so it can change without a new x402 version.
- Give managed providers (gateways, facilitators) a way to publish a service's annotations through OpenAPI Overlays, producing the same final document as direct publication.
- Define how clients interpret what is advertised, including what is missing, so agents are not misled into calls that later demand payment.
- Validate the approach with independent publishers and at least one crawler or aggregator before proposing it to the TSC, as set out under Adoption in Success Metrics.

## Scope

### In Scope

- Where a host publishes discovery information, and how it points to or extends the host's OpenAPI descriptions.
- Operation-level payment terms, reusing x402 v2's payment fields and their meanings: scheme, network, asset, and amounts in the asset's atomic units, including optional price ranges.
- Which x402 extensions an operation uses.
- Direct publication, and publication by managed providers through OpenAPI Overlays, both producing the same final document. Clients never apply overlays.
- How clients interpret discovery information, including missing information and which operations a document may describe. The live 402 response stays authoritative.
- Endpoint deprecation, using OpenAPI's deprecated flag.
- Host-wide metadata that aggregators need, starting from OpenAPI's standard info fields.
- Document refresh and caching signals.
- Authentication-only operations that advertise extensions without payment options.
- The HTTP transport.
- A JSON Schema, reference examples and an offline checker.
- Seller-side requirements given to the Identity Working Group: proving that a provider is who it claims to be, controls the domain and payment recipient, and is not being impersonated.

### Out of Scope

- Finding domains: operating registries, crawlers, search, indexing or ranking. Discovery starts from a known domain. How discovery relates to the x402 Bazaar extension is covered under Deliverables.
- Ownership and identity: proving that the domain operator controls the recipient in live payment requirements, or establishing who the operator is. This belongs to the Identity Working Group. Discovery relies on HTTPS and does not define signed discovery documents.
- Trust, reputation and service quality, including the format of third-party checks of advertised terms.
- Other transports such as MCP and A2A, and payment protocols other than x402, for v1.
- Content catalogs for sites with thousands of priced pages, for v1. v1 uses OpenAPI path parameters; a catalog format can follow as a separate proposal.
- Full endpoint lifecycle (sunset dates, successors, removed-endpoint records), for v1.
- Changes to the x402 runtime payment flow, including how SDKs make and verify payments, or to sign-in-with-x entitlement rules. SDK support for publishing and reading discovery documents is a deliverable.
- Tax metadata and determinations (Tax Working Group) and card payment representation (Card Acceptance Working Group).
- Endorsing or certifying any specific provider, gateway or aggregator.

## Deliverables / Expected Outcomes

Time windows run from charter adoption.

### 0 - 3 Months

- Approved Working Group Charter, added to the repository.
- Base proposal updated with the agreed decisions and reviewed by the group.
- Open design issues are closed or scheduled; field naming closes after OpenAPI input.
- Seller-side requirements note to the Identity Working Group.
- Decision on how discovery relates to the x402 Bazaar extension (a bridge, or kept separate), made before v1 field names are final.

### 3 - 6 Months

- v1 discovery specification approved by the working group on its calls, versioned on its own and referencing the x402 v2 HTTP transport.
- Reference examples for direct and overlay publication, including fixed-price, variable-price, omitted-terms and authentication-only operations.
- JSON Schema and an offline checker that verifies direct/overlay equivalence and reports live amounts that fall outside advertised ranges. The report is informational; clients and aggregators decide what to do with it.
- If a bridge is chosen, a documented mapping from a discovery document to Bazaar discovered-resource fields (including freshness), shown in the reference examples.
- Interoperability check that meets the Adoption bar under Success Metrics.

### 6 Months+

- Proposal to the TSC to adopt the discovery specification into the x402 specifications, with its own version.
- Alignment notes with other agent-commerce and payment-discovery specifications (for example MPP, UCP).
- Publisher tooling: open-source tools and SDK support that generate the discovery entry and annotations, and guidelines for writing overlays, including pricing.
- SDK support for the Bazaar bridge, if one was chosen, so facilitators can populate Bazaar listings from discovery documents.
- Follow-on proposals: content catalogs, full lifecycle.
- Security considerations for implementers.
- v1.x updates based on adoption feedback.

## Success Metrics

- **Adoption:** At least two independent implementers publish discovery documents that pass the checker (at least one directly and one through a managed provider's overlay), and at least one crawler or aggregator consumes them. After v1, the group reports the number of hosts serving a document that passes the checker, using a public crawl with a published method.
- **Quality:** Every reference example passes the JSON Schema and checker, and direct and overlay publication produce the same final document for each example.
- **Decision throughput:** Each issue discussed on a call is closed or has a proposed resolution from the chairs within two calls. A decision record is published within a week of each call.
- **Community:** Active contributors from at least five distinct organizations, with no single organization authoring most merged changes to the specification.
- **Timeliness:** Share of deliverables completed within their time window, reported to the TSC at each phase.

## Working Model

### Operating Model

- **Decision-making:** Consensus-driven, with Chair/Co-Chair & TSC representative-led resolution. If consensus cannot be reached, a formal vote will be executed as per the x402 Technical Charter.
- **Closing issues:** If the group discusses an issue without reaching consensus, the chairs propose a resolution. If objections remain after the objection window, the chairs call a vote. Participants who have attended at least 60% of Domain Discovery Working Group calls are eligible to vote, with attendance taken from the decision records. Once the issue is decided, participants disagree and commit, and the chairs close it and record the decision.
- **Base text:** The base proposal in the working group repository is the base text. Ideas from other proposals come in as branches or pull requests against it.
- **Meetings and decision records:** Each call has an agenda posted in advance and a written decision record afterwards, which the chair confirms at the next call. Decided items stay open on GitHub for about two weeks for objections before they become final.
- **Work Tracking:** GitHub issues and a project board in the wg-domain-discovery repository. Open design questions are tracked there, not in this charter, and each has an issue with a named owner. Slack is for async discussion.
- **Primary Artifacts:** Specification proposals as pull requests to the wg-domain-discovery repository, then a proposal to the TSC for the x402 specification; example documents and overlays; a JSON Schema and checker; meeting notes and decision records.
- **Contributions:** AI-assisted contributions are welcome, but contributors should use AI mindfully. Review what they post, keep it specific to the issue, and be ready to vouch for it on a call. Contributors are accountable for their content, and positions on issues are counted per person, not per comment. The group will follow any further TSC guidance on AI-assisted contributions.
- **Neutrality:** Working group materials do not endorse vendors. Participants disclose relevant commercial interests when they propose or review changes, and all work follows the Linux Foundation antitrust policy.

## Member Roles

Member roles also decide who gets write access to the working group repository.

- **Participants (Read):** Anyone attending meetings or contributing asynchronously.
- **General Contributors (Triage):** Members focused on project management, issue organization, or those who contribute code and documents infrequently.
- **Core Contributors (Write Access):** Highly active members with a proven track record of substantive, ongoing contributions.
- **Maintainers/Approvers:** Experienced, highly trusted core members who are responsible for the quality, security, and strategic alignment of the working group's outputs.
- **Chairs/Co-Chairs:** Responsible for WG operations, facilitation, and external representation.

| Role | Persona | GH Access | Primary Responsibility |
| ----- | ----- | ----- | ----- |
| Participant | Attendees & async followers | Read (Basic access) | Join meetings, open issues, join discussions |
| General Contributor | Periodic contributors | Triage | Organize boards, label issues, submit PRs via forks |
| Core Contributor | Active, ongoing contributors | Write | Push branches directly, review PRs, build solutions |
| Maintainer | Code quality & repo leads | Maintain | Approve & merge PRs, manage releases & standards |
| Chair / Co-Chair | Group Leads | Admin | Group governance, roadmap, admin settings, permissions |

- **Moving up a role:** Nominated by any member, approved by consensus of Chairs and Maintainers.
- **Assigning roles:** Chairs and Co-Chairs, with TSC representative input.
- **Review cadence:** Roles are revisited every six months, or whenever a Chair changes.

### Current Officers

| Role | Name | GitHub |
| ----- | ----- | ----- |
| Chair | Akash Balasubramani | [@akashneelesh](https://github.com/akashneelesh) |
| Co-Chair | Mancy Thurston | [@unblinkr](https://github.com/unblinkr) |
