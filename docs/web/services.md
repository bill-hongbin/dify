## Web Services

Location: `web/service/**`

Highlights

- `share.ts`
  - `getUrl(url, isInstalledApp, installedAppId)`
  - `sendChatMessage(body, handlers)` with streaming callbacks
  - `stopChatMessageResponding(appId, taskId, isInstalledApp, installedAppId)`
  - `sendCompletionMessage(body, handlers)`
  - `sendWorkflowMessage(body, handlers)`
  - Fetch helpers: `fetchAppInfo`, `fetchConversations`, `pinConversation`, `unpinConversation`, `delConversation`, `renameConversation`, `generationConversationName`, `fetchChatList`, `fetchAppParams`, SSO URL helpers, `fetchAppMeta`, `updateFeedback`, `fetchMoreLikeThis`, `saveMessage`, `fetchSavedMessage`, `removeMessage`, `fetchSuggestedQuestions`, `audioToText`

- `use-workflow.ts` React Query hooks for workflow operations
  - `useAppWorkflow(appID)`, `useWorkflowConfig(appId, onSuccess)`, version history hooks
  - Mutations: `useUpdateWorkflow`, `useDeleteWorkflow`, `usePublishWorkflow`
  - Inspector vars helpers and invalidation keys

- `billing.ts` current plan and URLs

- `plugins.ts` marketplace, manifests, plugin tasks, permissions

Usage examples

Send a chat message with streaming

```ts
import { sendChatMessage } from '@/service/share'

await sendChatMessage({ inputs: { query: 'Hello' } }, {
  onData: chunk => console.log(chunk),
  onCompleted: () => console.log('done'),
  onError: err => console.error(err),
  getAbortController: ctrl => { /* retain to cancel */ },
})
```

Fetch plugin manifest

```ts
import { fetchManifest } from '@/service/plugins'

const manifest = await fetchManifest('my-plugin-identifier')
```

