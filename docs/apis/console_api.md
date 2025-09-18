## Console API

Base path: `/v1/console` (admin/console operations).

Endpoints

- System
  - GET `/ping`
  - GET `/features`
  - GET `/system-features`
  - GET `/version`
  - GET `/init`
  - POST `/init`
  - GET `/setup`
  - POST `/setup`

- Auth & OAuth
  - GET `/oauth/login/<provider>`
  - GET `/oauth/authorize/<provider>`
  - POST `/forgot-password`
  - GET `/forgot-password/validity`
  - POST `/forgot-password/resets`
  - GET `/activate/check`
  - POST `/activate`
  - Data source OAuth
    - GET `/oauth/data-source/<provider>`
    - GET `/oauth/data-source/callback/<provider>`
    - POST `/oauth/data-source/binding/<provider>`
    - POST `/oauth/data-source/<provider>/<binding_id>/sync`

- Workspace
  - GET `/workspaces/current/agent-providers`
  - GET `/workspaces/current/agent-provider/<provider_name>`
  - Endpoints management
    - POST `/workspaces/current/endpoints/create`
    - POST `/workspaces/current/endpoints/list`
    - POST `/workspaces/current/endpoints/list/plugin`
    - POST `/workspaces/current/endpoints/delete`
    - POST `/workspaces/current/endpoints/update`
    - POST `/workspaces/current/endpoints/enable`
    - POST `/workspaces/current/endpoints/disable`

- Extensions
  - GET `/code-based-extension`
  - GET/POST `/api-based-extension`
  - GET/PATCH/DELETE `/api-based-extension/<id>`

- Apps statistics
  - GET `/apps/<app_id>/workflow/statistics/daily-conversations`
  - GET `/apps/<app_id>/workflow/statistics/daily-terminals`
  - GET `/apps/<app_id>/workflow/statistics/token-costs`
  - GET `/apps/<app_id>/workflow/statistics/average-app-interactions`

- Datasets (console)
  - POST `/website/crawl`
  - ... see dataset console controllers for more

Examples

List agent providers

```bash
curl -H "Authorization: Bearer $ADMIN_TOKEN" \
  "$BASE_URL/v1/console/workspaces/current/agent-providers"
```

