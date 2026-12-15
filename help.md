---
description: "Where to ask about Orbs dSPOT and dPERPS integrations, what to put in a report so it can be solved quickly, and how to reach the team for volume terms or a perps venue."
---

# Get help

Most integration questions are answered fastest with a precise report: the partner, chain, package version and the exact error. This page lists where to ask and what to include.

## Where to ask

- **Bugs and feature requests in code:** open a GitHub issue on the repo you use. Protocol, contracts and the agent skill: [orbs-network/spot](https://github.com/orbs-network/spot/issues). SDKs (`spot-ui`, `spot-react`) and integration skills: [orbs-network/spot-ui](https://github.com/orbs-network/spot-ui/issues). The example app: [orbs-network/orbs-spot](https://github.com/orbs-network/orbs-spot/issues).
- **Partner activation and configuration:** the [dTWAP Support Group](https://t.me/dTWAPSupportGroup) on Telegram is the support destination named in the SDK docs, for example when a DEX is not configured yet. It is also the main support channel for these docs.
- **News and announcements:** [Orbs on X](https://x.com/orbs_network).
- **Agents:** the [agent skill](ai/skill.md) and [MCP servers](ai/mcp.md) pages cover agent setup. Check [Errors and troubleshooting](errors.md) before filing.

## What to include in a report

Remove private keys, session keys, signatures, full signed payloads, credentials and private URLs before you send anything. Public addresses and transaction hashes are fine.

**For dSPOT** (swaps, limit, TWAP, stop loss and take profit), include:

- partner ID and chain name and ID;
- package and resolved version, for example `@orbs-network/spot-react` 2.2.6;
- the step that failed: configuration, quote, wrap, approval, signing, submission, history or cancel;
- SDK error code, HTTP status, service code and the short message;
- the order ID or hash and any wrap, approval or cancel transaction hashes;
- what you expected and what history shows now.

A ready to forward request for partner activation:

{% code title="activation-request.txt" %}
```text
Please enable or confirm Spot configuration for [DEX/partner] on [chain name and ID].
The integration uses [package and resolved version].
Read-only initialization returned [SDK code, HTTP status, service code, and short message].
Verified: [relevant host support/package resolution].
Please confirm the supported partner identifier and activation status.
```
{% endcode %}

**For dPERPS** (Perps API), include the partner chain key, account address, request ID, order or withdrawal ID if known, timestamps, HTTP status and code, and any relevant transaction hash. Describe the expected result and the current account and history result. Keep signing credentials out of support messages.

If an outcome is uncertain (a timeout, a lost response), say so and do not submit a new signed order or withdrawal while you wait: the original may still have been accepted.

## Talk to the team

To launch a dPERPS venue, start in the [partner portal](https://launch.orbs.network/). Talk to the Orbs team for volume terms and rev share or your own partner ID through the [Orbs contact page](https://www.orbs.com/contact/) or the [dTWAP Support Group](https://t.me/dTWAPSupportGroup). For pricing background, see [Fees and rev share](concepts/fees.md) and [Fees and builder share](dperps/fees.md).
