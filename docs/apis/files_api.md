## Files API

Base path: `/v1/files`.

Endpoints

- POST `/upload/for-plugin`
- GET `/<file_id>/image-preview`
- GET `/<file_id>/file-preview`
- GET `/workspaces/<workspace_id>/webapp-logo`
- GET `/tools/<file_id>.<extension>`

Example

```bash
curl "$BASE_URL/v1/files/<file_id>/file-preview" -H "Authorization: Bearer $TOKEN"
```

