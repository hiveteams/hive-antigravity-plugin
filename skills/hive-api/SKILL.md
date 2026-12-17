---
name: hive-api
description: >-
  Build external Hive REST, GraphQL, webhook, and MCP integrations or runnable
  scripts. Use when developing custom integrations, writing API scripts,
  configuring Hive webhooks, or troubleshooting API authentication and
  pagination. Don't use for interactive live Hive workspace tasks inside
  Antigravity (use hive-workflows) or connecting hive-mcp OAuth (use
  hive-setup).
---

# Hive API & Integrations

Use this skill when building external scripts, webhooks, or custom integrations against Hive APIs. For interactive live workspace operations inside Antigravity, prefer `hive-mcp` directly.

## API Surfaces

- **REST Base URL**: `https://app.hive.com/api/v1` (straightforward CRUD, webhooks, file-oriented endpoints)
- **GraphQL Endpoint**: `https://prod-gql.hive.com/graphql` (nested reads, rich filtering, cursor pagination, reporting queries)
- **Hive MCP Endpoint**: `https://hive-mind.hive.com/mcp` (stateless Streamable HTTP with OAuth 2.0 or `api-key` header)

## Authentication

- For interactive AI clients, prefer OAuth 2.0 against `https://hive-mind.hive.com/mcp`.
- For raw REST or GraphQL requests:
  - Pass `user_id` as a query parameter.
  - Pass `api_key` in the request header.
  - Obtain credentials inside Hive via **Main Menu > My Profile > API Info**.
  - Never hardcode, log, or commit API keys or secrets.

Credential smoke test:

```bash
curl -sS \
  -H "api_key: $HIVE_API_KEY" \
  "https://app.hive.com/api/v1/testcredentials?user_id=$HIVE_USER_ID"
```

## Integration Workflow

1. **Clarify contract**: Identify source system, trigger, object mapping, scale, error handling, and owner.
2. **Resolve IDs upfront**: Resolve workspace, project, user, label, status, and custom field IDs before writing automation code.
3. **Deliver minimal runnable artifact**: Produce the smallest working `curl` command, GraphQL operation with variables, TypeScript/Python script, or webhook handler.
4. **Validate edge cases**: Verify auth, exact field names, status casing, cursor pagination, seconds-based duration estimates, and timezone/date formatting.

## Ground Rules

- Verify exact field names against Hive docs, MCP tool schemas, or GraphQL introspection — do not guess.
- Set `Content-Type: application/json` on JSON `POST`/`PUT` requests.
- Send time estimates in **seconds**.
- Preserve exact status string casing.
- Inspect HTTP status codes and response bodies; implement backoff retries on transient `429` and `5xx` responses.
- Keep dependent writes sequential unless batch semantics are explicitly supported.

## Webhooks

When building Hive webhook integrations (common triggers include `actions::i`, `actions::u`, `projects::i`, `projects::u`):

1. Deploy and test the receiver endpoint before registering the webhook in Hive.
2. Authenticate incoming payloads with shared-secret headers or signature verification.
3. Validate `trigger`, webhook ID, and record identifiers upon receipt.
4. Make handlers idempotent and return `2xx` quickly while processing asynchronously.
5. Scope webhooks narrowly to specific project IDs and fields where possible.
