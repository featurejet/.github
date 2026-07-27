# FeatureJet

A hosted feedback board for teams that want customer requests in one visible
place — and for the agents that build them.

Users post and vote on feature requests with verified-email voting, so the
counts mean something. Teams publish a public roadmap and a changelog with RSS,
moderate and tag posts, and notify opted-in voters when a request ships.

One plan: **$15/month or $119/year** after a 7-day trial, with unlimited boards,
posts, votes, voters, and comments. The REST API, both SDKs, and hosted MCP
access are included — there is no higher tier to unlock them.

## Open source here

| Repository | What it is |
|---|---|
| [featurejet-mcp](https://github.com/featurejet/featurejet-mcp) | The official MCP server. Agents read posts, votes, and analytics, file requests, and work the top-voted planned item. |
| [featurejet-sdks](https://github.com/featurejet/featurejet-sdks) | Official Python (`featurejet`) and Node.js (`@featurejet/sdk`) clients for the public REST API. |

Both MIT licensed.

## Agents propose, humans confirm

An agent can pull a planned request, implement it, and attach its evidence. It
cannot tell your users something shipped — status changes that notify voters
stay a human action.

That gate is deliberate. Autonomy over your codebase and autonomy over your
public roadmap are different grants, and we don't conflate them. Board posts are
treated as untrusted input, because a public board is public on purpose.

## Links

- [featurejet.com](https://featurejet.com)
- [API reference](https://featurejet.com/docs/api) · [MCP server](https://featurejet.com/docs/mcp) · [SDKs](https://featurejet.com/docs/sdks)
- [Our own roadmap](https://feedback.featurejet.com), which runs on FeatureJet

---

*We're not trying to squeeze users for every possible cent. We build because we
like building things people enjoy using — and pricing is a statement of values,
not a revenue-optimization surface.*
