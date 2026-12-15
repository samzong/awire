# Module `awire`

## Source

- Backend: `openapi3`
- Source kind: `local`
- Files: `openapi/awire.yaml`
- Reproducible: no — follows the local working tree; no immutable revision recorded

## Channels

### `awirectl channels create`

- Summary: Create a delivery channel.
- HTTP: `POST /api/v1/channels`
- Auth: required; accepts: `bearerAuth (http bearer)`
- Body: required; media type `application/json`
- Flags: none
- Output: response media `application/json`

### `awirectl channels delete`

- Summary: Delete an unused delivery channel.
- HTTP: `DELETE /api/v1/channels/{id}`
- Auth: required; accepts: `bearerAuth (http bearer)`
- Body: none
- Flags:
  - `--id` (path, required): id
- Output: response media `application/json`
- Notes:
  - Channel must have zero attached repos before deletion.
- Known errors:
  - HTTP 404: Channel id does not exist
  - HTTP 409: Channel still referenced by one or more repos (response includes repos[])
- Example: `awirectl channels delete --id 2b2ed599-697c-4e83-93f4-92f18f5254e9 -o json`

### `awirectl channels get`

- Summary: Get one delivery channel.
- HTTP: `GET /api/v1/channels/{id}`
- Auth: required; accepts: `bearerAuth (http bearer)`
- Body: none
- Flags:
  - `--id` (path, required): id
- Output: response media `application/json`

### `awirectl channels list`

- Summary: List delivery channels.
- HTTP: `GET /api/v1/channels`
- Auth: required; accepts: `bearerAuth (http bearer)`
- Body: none
- Flags: none
- Output: list path `channels`; columns `name`, `kind`, `id`, `chat_id`, `created_at`, `updated_at`; response media `application/json`

### `awirectl channels test`

- Summary: Send a test card through a delivery channel.
- HTTP: `POST /api/v1/channels/{id}/test`
- Auth: required; accepts: `bearerAuth (http bearer)`
- Body: none
- Shortcuts:
  - `awirectl ping`
- Flags:
  - `--channel_id` (path, required): Delivery channel UUID or name:&lt;exact channel name>. Use name:&lt;name> to look up an ID. Preview skips the lookup.
- Output: response media `application/json`
- Example:

```
awirectl channels test --channel_id 2b2ed599-697c-4e83-93f4-92f18f5254e9 -o json
awirectl ping --channel_id "name:Feishu alerts" -o json
```

### `awirectl channels update`

- Summary: Update a delivery channel.
- HTTP: `PUT /api/v1/channels/{id}`
- Auth: required; accepts: `bearerAuth (http bearer)`
- Body: required; media type `application/json`
- Flags:
  - `--id` (path, required): id
- Output: response media `application/json`

## Repos

### `awirectl repos create`

- Summary: Create a repository route.
- HTTP: `POST /api/v1/repos`
- Auth: required; accepts: `bearerAuth (http bearer)`
- Body: required; media type `application/json`
- Flags:
  - `--channel_id` (body, required): channel_id
  - `--events` (body): events
  - `--full_name` (body, required): Repository route target. Use owner/name for one repo or owner/* for all repos under an owner.
  - `--webhook_secret` (body): webhook_secret
- Output: response media `application/json`
- Prerequisites:
  - Create a delivery channel first: use webhook_url for Feishu/Slack or bot_token plus chat_id for Telegram.
- Example:

```
awirectl repos create \
  --full_name octocat/Hello-World \
  --channel_id 2b2ed599-697c-4e83-93f4-92f18f5254e9 \
  --events pull_request.opened
```

### `awirectl repos delete`

- Summary: Delete a repository route.
- HTTP: `DELETE /api/v1/repos/{full_name}`
- Auth: required; accepts: `bearerAuth (http bearer)`
- Body: none
- Flags:
  - `--full-name` (path, required): Repository route target. Use owner/name for one repo or owner/* for all repos under an owner. Slashes must be URL-encoded in raw HTTP paths.
- Output: response media `application/json`

### `awirectl repos get`

- Summary: Get one repository route.
- HTTP: `GET /api/v1/repos/{full_name}`
- Auth: required; accepts: `bearerAuth (http bearer)`
- Body: none
- Flags:
  - `--full-name` (path, required): Repository route target. Use owner/name for one repo or owner/* for all repos under an owner. Slashes must be URL-encoded in raw HTTP paths.
- Output: response media `application/json`

### `awirectl repos list`

- Summary: List repository routes.
- HTTP: `GET /api/v1/repos`
- Auth: required; accepts: `bearerAuth (http bearer)`
- Body: none
- Flags: none
- Output: list path `repos`; columns `channel_id`, `created_at`, `full_name`, `updated_at`, `webhook_secret`; response media `application/json`

### `awirectl repos update`

- Summary: Update a repository route.
- HTTP: `PUT /api/v1/repos/{full_name}`
- Auth: required; accepts: `bearerAuth (http bearer)`
- Body: required; media type `application/json`
- Flags:
  - `--full-name` (path, required): Repository route target. Use owner/name for one repo or owner/* for all repos under an owner. Slashes must be URL-encoded in raw HTTP paths.
- Output: response media `application/json`

## System

### `awirectl system get-whoami`

- Summary: Check the current awire API token.
- HTTP: `GET /api/v1/whoami`
- Auth: required; accepts: `bearerAuth (http bearer)`
- Body: none
- Flags: none
- Output: response media `application/json`
