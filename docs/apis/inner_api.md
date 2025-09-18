## Inner API

Base path: `/v1/inner` (internal services, not public).

Endpoints

- Mail
  - POST `/enterprise/mail`
  - POST `/billing/mail`

- Workspace
  - POST `/enterprise/workspace`
  - GET `/enterprise/workspace/ownerless`

- Plugin Invocation
  - POST `/invoke/llm`
  - POST `/invoke/llm/structured-output`
  - POST `/invoke/text-embedding`
  - POST `/invoke/rerank`
  - POST `/invoke/tts`
  - POST `/invoke/speech2text`
  - POST `/invoke/moderation`
  - POST `/invoke/tool`
  - POST `/invoke/parameter-extractor`
  - POST `/invoke/question-classifier`
  - POST `/invoke/app`
  - POST `/invoke/encrypt`
  - POST `/invoke/summary`
  - POST `/upload/file/request`
  - GET `/fetch/app/info`

Notes

- Intended for internal orchestration. Access should be restricted at the gateway.

