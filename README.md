# Domain Discovery Working Group

## Goals
The Domain Discovery Working Group defines how a client, given a domain,
learns which operations the domain offers, what they cost, and how to pay
before making a request. It specifies a discovery format for x402 that builds
on OpenAPI and reuses x402's own payment fields, so that SDKs, managed
providers, and crawlers implement it the same way.

Goals of the WG are:

1. Define one open way for services to publish what they sell over x402, readable the same way by any client, agent, or aggregator.
2. Build on OpenAPI and reuse x402 v2's payment fields rather than inventing a new format.
3. Version the discovery specification on its own, so it can change without a new x402 version.
4. Let managed providers publish a service's annotations through OpenAPI Overlays, producing the same final document as direct publication.
5. Define how clients interpret what is advertised, including what is missing, so agents are not misled into calls that later demand payment.
6. Validate the approach with independent publishers and at least one crawler or aggregator before proposing it to the TSC.

## Charter
The full charter, including scope, deliverables, success metrics, and working
model, is available in [charter.md](./charter.md).

## Officers

| Role | Name | GitHub |
| ----- | ----- | ----- |
| Chair | Akash Balasubramani | [@akashneelesh](https://github.com/akashneelesh) |
| Co-Chair | Mancy Thurston | [@unblinkr](https://github.com/unblinkr) |

## Meetings

Bi-weekly on Mondays 10:00 AM CT | 11:00 AM ET | 8:00 AM PT | 4:00 PM BST | 11:00 PM SGT

A schedule of public meetings can be found and the links to join can be found [here](https://x402.org/get-involved/#calendar).

## Resources

- Past meeting notes and agendas are [online](https://docs.google.com/document/d/1BDpKlLTzOLljiZEYTkLvb3ZsLmZDpaXWiGUpnHG-WtA/edit?tab=t.0).
- Recordings of our meetings are found in LFX and are accessible through the [public calendar](https://x402.org/get-involved/#calendar).

## Communication Channels

- Public Slack: [#wg-domain-discovery](https://x402workspace.slack.com/archives/C0B9Z8C27EE)
- Mailing List: [Domain-Discovery@lists.x402.org](mailto:Domain-Discovery@lists.x402.org), Subscribe at [https://lists.x402.org/g/domain-discovery](https://lists.x402.org/g/domain-discovery)

## Proposals

- [Domain discovery through OpenAPI](proposals/openapi-publication/proposal.md): a `/.well-known/x402` entry linking to OpenAPI descriptions with operation-level `x-x402` annotations. See [example sources and verification](proposals/openapi-publication/examples/README.md).
