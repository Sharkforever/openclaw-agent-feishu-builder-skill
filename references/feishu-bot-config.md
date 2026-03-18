# Feishu Bot Config Notes

Use this file when planning or troubleshooting Feishu integration for a new OpenClaw agent.

## Gather first

- whether the Feishu app already exists
- App ID
- App Secret
- expected chat type: direct, group, or both
- whether callback or event subscription is needed for the local integration path
- whether the bot already has the needed permissions

## Configuration goals

Answer these questions:
- Where do Feishu credentials live locally?
- Which OpenClaw config path controls the Feishu channel or provider?
- Which existing local example can be copied or adapted?
- How is routing handled for direct versus group messages?
- What must be running for message delivery to work?

## Common issues

- App ID or App Secret is wrong
- permissions are incomplete
- callback or event setup is incomplete or mismatched
- OpenClaw gateway is not running
- provider or channel config path is wrong
- the bot can receive but not reply
- the bot works in direct chat but not in groups

## Troubleshooting order

1. Confirm credentials are present in the correct local location.
2. Confirm the local config points to the intended Feishu integration.
3. Check service or gateway status.
4. Compare with an existing working Feishu setup if available.
5. Run a minimal inbound and outbound test.
6. Summarize the exact blocker instead of guessing.

## Report format

Include:
- what is configured
- what is still missing
- whether the blocker is local config, permissions, or external setup
- the next smallest test to run
