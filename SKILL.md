---
name: openclaw-agent-feishu-builder
description: Create or extend OpenClaw agents with Feishu bot integration. Use when the user wants to build a new OpenClaw assistant, connect it to Feishu, configure bot credentials such as App ID and App Secret, prepare channel settings, attach required skills, set up persona or memory files, or validate Feishu message flow.
---

# OpenClaw Agent + Feishu Builder

Create or extend an OpenClaw agent that works through Feishu.

Standardize this workflow:
- define the new agent
- inspect the local OpenClaw setup
- plan file and config changes
- handle credentials safely
- configure Feishu integration
- validate message flow

Keep the process structured. Plan first. Edit second.

## Workflow

### 1. Clarify scope

Collect the minimum required information:
- agent name
- purpose and main use case
- target users
- Feishu scope: direct, group, or both
- whether this is a new agent or an extension of an existing one
- required persona or tone
- required skills
- whether cron, heartbeat, or scheduled tasks are needed
- whether the Feishu bot has already been created

If critical details are missing, ask concise follow-up questions before editing files.

Read `references/openclaw-agent-checklist.md` when scoping a new build.

### 2. Inspect the local setup

Check the workspace and local OpenClaw docs before guessing.

Prefer existing local patterns over invented structure. Reuse working examples when possible.

Inspect for:
- current agent layout
- existing Feishu-related config
- persona, memory, and workspace conventions
- reusable local examples
- docs related to agents, channels, gateway, and Feishu integration

If a similar Feishu agent already exists, model the new work after it unless the user asks otherwise.

### 3. Plan changes

Before editing, produce a concise plan with:
- files to create
- files to modify
- credentials or config values the user must provide
- assumptions and open questions
- validation steps

Default to plan-first unless the user explicitly wants immediate execution and the setup is already clear.

### 4. Handle credentials safely

Treat App ID, App Secret, tokens, and related credentials as sensitive.

Follow these rules:
- store secrets only in local secret config or environment files
- do not echo full secrets back into chat
- do not write secrets into memory files or public docs
- do not paste raw credentials into reusable references
- use placeholders or masked values in examples and summaries
- if logs reveal secrets, warn the user and recommend cleanup

If credentials are missing, generate a scaffold with placeholders instead of inventing values.

Read `references/secrets-handling.md` before processing credentials.

### 5. Build the agent structure

Prepare the minimum viable structure needed for local OpenClaw conventions.

This may include:
- persona files
- user or context files
- memory files
- heartbeat files
- agent-specific config
- channel or provider wiring
- attached skills
- optional scheduled update logic

Keep the structure lean. Prefer reuse over duplication.

### 6. Configure Feishu integration

Prepare the Feishu-specific configuration required for the local setup.

Handle:
- provider or channel selection
- bot credential placement
- callback or event-related config if applicable
- routing expectations
- direct versus group behavior if relevant
- required permissions or prerequisites

If any field or path is uncertain, inspect local docs or working configs instead of guessing.

Read `references/feishu-bot-config.md` when configuring or troubleshooting provider-specific details.

### 7. Validate the setup

Validate in a practical order:
- config files exist and are internally consistent
- OpenClaw can recognize the setup
- gateway or service status is healthy if relevant
- Feishu configuration is complete
- the bot can receive and or reply to a safe test message

If end-to-end validation is blocked by missing credentials, permissions, or external setup, say exactly what remains pending.

### 8. Return the delivery summary

Return a concise summary with:
- what was created
- what was changed
- what still needs user input
- how to test next
- any risks or warnings

Prefer a checklist over a long narrative.

## Safety boundaries

Do not:
- send external messages without clear user intent
- overwrite important config without confirmation when risk is non-trivial
- delete existing agent files or replace major config blindly
- fabricate credentials
- assume Feishu permissions are correct without verification
- expose raw secrets in chat

Ask before destructive or high-risk changes.

When credentials or external prerequisites are missing, stop at a ready-to-apply scaffold and list the remaining manual steps.

## Output style

Default output should be:
1. short understanding of the requested agent
2. required inputs still needed from the user
3. implementation plan
4. proposed file or config changes
5. validation checklist
6. final execution summary after work is done

Keep the response operational and compact.

## References

Use these support files only when needed:
- `references/openclaw-agent-checklist.md`
- `references/feishu-bot-config.md`
- `references/secrets-handling.md`
