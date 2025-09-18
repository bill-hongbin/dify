## Web Components

Location: `web/app/components/**`

Exports index examples

- File uploader
  - `FileUploaderInAttachmentWrapper`, `FileItemInAttachment`, `FileUploaderInChatInput`, `FileTypeIcon`, `FileListInChatInput`, `FileItem`
- Form base
  - `BaseForm`, `BaseField`
- Plugin auth
  - `PluginAuth`, `Authorized`, `AuthorizedInNode`, `PluginAuthInAgent`, `usePluginAuth`
- UI primitives
  - `Badge`, `Button`, `ActionButton`, `SimpleSelect`, `PortalSelect`, `Textarea`
- Prompt editor blocks
  - `HistoryBlock`, `HistoryBlockNode`, `HistoryBlockReplacementBlock`
  - `WorkflowVariableBlock`, `WorkflowVariableBlockNode`, `WorkflowVariableBlockReplacementBlock`
  - `LastRunBlock`, `LastRunBlockNode`, `LastRunReplacementBlock`
  - `ErrorMessageBlock`, `ErrorMessageBlockNode`

Usage snippets

Badge

```tsx
import { Badge } from '@/app/components/base/badge'

<Badge>Active</Badge>
```

File uploader in chat input

```tsx
import { FileUploaderInChatInput, FileList } from '@/app/components/base/file-uploader'

<FileUploaderInChatInput onFilesChange={setFiles} />
<FileList files={files} />
```

Select

```tsx
import { SimpleSelect } from '@/app/components/base/select'

<SimpleSelect value={value} onChange={setValue} options={[{ label: 'A', value: 'a' }]} />
```

