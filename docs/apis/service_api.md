## Service API

Base path: `/v1` (see deployment/router config). All endpoints below are relative.

Authentication

- Bearer token via `Authorization: Bearer <token>`.

Endpoints

- Messages
  - POST `/messages`
  - POST `/messages/<message_id>/feedbacks`
  - POST `/app/feedbacks`
  - GET `/messages/<message_id>/suggested`

- Files
  - POST `/files/upload`
  - GET `/files/<file_id>/preview`

- Conversations
  - GET/POST `/conversations`
  - GET/PATCH/DELETE `/conversations/<c_id>`
  - POST `/conversations/<c_id>/name`
  - GET/POST `/conversations/<c_id>/variables`
  - DELETE `/conversations/<c_id>/variables/<variable_id>`

- Completion/Chat
  - POST `/completion-messages`
  - POST `/completion-messages/<task_id>/stop`
  - POST `/chat-messages`
  - POST `/chat-messages/<task_id>/stop`

- Workflows
  - GET `/workflows/run/<workflow_run_id>`
  - POST `/workflows/run`
  - POST `/workflows/<workflow_id>/run`
  - POST `/workflows/tasks/<task_id>/stop`
  - GET `/workflows/logs`

- Datasets
  - GET/POST `/datasets`
  - GET/PATCH/DELETE `/datasets/<dataset_id>`
  - GET `/datasets/<dataset_id>/documents/status/<action>`
  - GET/POST `/datasets/tags`
  - POST `/datasets/tags/binding`
  - POST `/datasets/tags/unbinding`
  - GET `/datasets/<dataset_id>/tags`
  - Documents
    - Multiple CRUD/ingestion endpoints under `/datasets/<dataset_id>/documents` including batch status, single document operations, and indexing status
  - Segments
    - GET/POST `/datasets/<dataset_id>/documents/<document_id>/segments`
    - GET/PATCH/DELETE `/datasets/<dataset_id>/documents/<document_id>/segments/<segment_id>`
  - Metadata
    - GET/POST `/datasets/<dataset_id>/metadata`
    - GET/PATCH/DELETE `/datasets/<dataset_id>/metadata/<metadata_id>`
    - GET `/datasets/metadata/built-in`
    - POST `/datasets/<dataset_id>/metadata/built-in/<action>`
    - POST `/datasets/<dataset_id>/documents/metadata`
  - Hit testing
    - POST `/datasets/<dataset_id>/hit-testing`
    - POST `/datasets/<dataset_id>/retrieve`

- Workspace
  - GET `/workspaces/current/models/model-types/<model_type>`

- App
  - GET `/parameters`
  - GET `/meta`
  - GET `/info`

- Audio
  - POST `/audio-to-text`
  - POST `/text-to-audio`

- Annotation
  - POST `/apps/annotation-reply/<action>`
  - GET `/apps/annotation-reply/<action>/status/<job_id>`
  - GET/POST `/apps/annotations`
  - GET/PATCH/DELETE `/apps/annotations/<annotation_id>`

Examples

Create a chat message

```bash
curl -X POST "$BASE_URL/v1/chat-messages" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"inputs": {"query": "Hello"}}'
```

Upload a file

```bash
curl -X POST "$BASE_URL/v1/files/upload" \
  -H "Authorization: Bearer $TOKEN" \
  -F file=@/path/to/file.pdf
```

Notes

- See controller source under `api/controllers/service_api/**` for full request/response schemas.

