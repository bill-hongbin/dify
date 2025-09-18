## Web API

Base path: `/v1/web` (see routing). Intended for browser/webapp interactions.

Endpoints

- Auth & Account
  - POST `/login`
  - POST `/email-code-login`
  - GET `/email-code-login/validity`
  - POST `/forgot-password`
  - GET `/forgot-password/validity`
  - POST `/forgot-password/resets`
  - GET `/passport`

- App
  - GET `/parameters`
  - GET `/meta`
  - GET `/webapp/access-mode`
  - GET `/webapp/permission`
  - GET `/site`

- Messages & Conversations
  - POST `/completion-messages`
  - POST `/completion-messages/<task_id>/stop`
  - POST `/chat-messages`
  - POST `/chat-messages/<task_id>/stop`
  - GET/POST `/messages`
  - POST `/messages/<message_id>/feedbacks`
  - GET `/messages/<message_id>/more-like-this`
  - GET `/messages/<message_id>/suggested-questions`
  - GET/POST `/conversations`
  - GET/PATCH/DELETE `/conversations/<c_id>`
  - POST `/conversations/<c_id>/name`
  - POST `/conversations/<c_id>/pin`
  - POST `/conversations/<c_id>/unpin`

- Saved Messages
  - GET/POST `/saved-messages`
  - DELETE `/saved-messages/<message_id>`

- Files
  - POST `/files/upload`
  - GET `/remote-files/<url>`
  - POST `/remote-files/upload`
  - POST `/audio-to-text`
  - POST `/text-to-audio`

- Workflows
  - POST `/workflows/run`
  - POST `/workflows/tasks/<task_id>/stop`

- Features
  - GET `/system-features`

Examples

Run a workflow

```bash
curl -X POST "$BASE_URL/v1/web/workflows/run" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"workflow_id":"...","inputs":{}}'
```

Notes

- Web routes are under `api/controllers/web/**`.

