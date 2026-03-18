# OpenClaw Agent Checklist

Use this checklist when planning or reviewing a new OpenClaw + Feishu agent build.

## 1. Agent definition

Confirm:
- agent name
- primary purpose
- target audience
- example user requests
- preferred language and tone
- required skills
- whether this is a new agent or an extension of an existing one

## 2. Channel scope

Confirm:
- Feishu direct chat, group chat, or both
- expected reply behavior
- whether native reply or quote behavior matters
- whether the agent is internal-only or user-facing

## 3. Files and structure

Check whether the local setup expects:
- persona files such as `SOUL.md`
- user context files such as `USER.md`
- memory files such as `MEMORY.md` or `memory/YYYY-MM-DD.md`
- heartbeat or cron files
- agent-specific config directories
- shared skills or references

## 4. OpenClaw configuration

Confirm:
- runtime type
- model choice
- provider or channel wiring
- gateway requirements
- relevant docs or local examples
- whether an existing agent can serve as a starting point

## 5. Feishu prerequisites

Confirm the human-side setup where needed:
- Feishu app created
- bot enabled
- required permissions configured
- App ID available
- App Secret available
- callback or event prerequisites understood
- test chat available

## 6. Secret handling

Before using credentials:
- decide where secrets will live locally
- avoid chat echoing
- avoid writing secrets into memory or docs
- mask values in summaries and examples

## 7. Validation plan

Define the validation sequence:
- config syntax or presence checks
- OpenClaw recognition of the setup
- gateway or service status checks
- Feishu connection completeness
- inbound test message
- outbound reply test

## 8. Delivery summary

Return:
- files created
- files changed
- missing prerequisites
- manual follow-up steps
- known risks or blockers
