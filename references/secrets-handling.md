# Secrets Handling

Treat App ID, App Secret, tokens, signing secrets, webhook secrets, and related values as sensitive.

## Rules

- Store secrets only in local config files or environment files intended for secrets.
- Never write raw secrets into `MEMORY.md`, daily memory notes, or public documentation.
- Never echo full secrets back into chat after receiving them.
- Use placeholders or masked values in examples and summaries.
- Do not commit secrets into reusable assets or templates.

## Masking examples

Use formats like:
- `app_****abcd`
- `secret_****9f2a`

Do not reproduce the full original value.

## If credentials are missing

- Generate config with placeholders.
- Clearly mark required fields.
- Explain what the user still needs to provide.

## If logs or files expose a secret

- Warn the user immediately.
- Recommend rotating the secret if exposure is likely.
- Remove or replace the exposed value from non-secret files where possible.

## Preferred workflow

1. Confirm which credentials are needed.
2. Decide the local secret storage location.
3. Insert credentials only into the correct local secret file or config path.
4. Validate the configuration without reprinting the secret.
