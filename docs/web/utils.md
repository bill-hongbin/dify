## Web Utilities

Location: `web/utils/**`

Highlighted functions

- `getIconFromMarketPlace(plugin_id: string)`
- `createNavigationPath(basePath: string, preserveParams = true)`
- `createBackNavigation(...)`
- `extractQueryParams(paramNames: string[])`
- `mergeQueryParams(...)`
- `sleep(ms: number)`
- `getTextWidthWithCanvas(text: string, font?: string)`
- `randomString(length: number)`
- `getPurifyHref(href: string)`
- `correctModelProvider(provider: string)`
- `correctToolProvider(provider: string, toolInCollectionList?: boolean)`
- `canFindTool(providerId: string, oldToolId?: string)`
- `removeSpecificQueryParam(key: string | string[])`
- `isSupportMCP(version?: string)`
- Semver helpers: `getLatestVersion`, `compareVersion`, `isEqualOrLaterThanVersion`
- Permission: `hasEditPermissionForDataset(userId, datasetConfig)`
- Model config transforms: `userInputsFormToPromptVariables`, `promptVariablesToUserInputsForm`, `formatBooleanInputs`
- Formatters: `formatNumber`, `formatFileSize`, `formatTime`
- Time: `isAfter`, `formatTime({ date, dateFormat })`
- Vars: `getNewVar`, `getNewVarInWorkflow`, `checkKey`, `checkKeys`, `hasDuplicateStr`, `getVars`, `getMarketplaceUrl`
- Tool call: `supportFunctionCall(features: ModelFeatureEnum[])`
- JSON Schema helpers: `draft07Validator`, `forbidBooleanProperties`

Usage examples

Format file size

```ts
import { formatFileSize } from '@/utils/format'

formatFileSize(1024) // "1.00 KB"
```

Build navigation path with preserved params

```ts
import { createNavigationPathWithParams } from '@/utils/navigation'

const url = createNavigationPathWithParams('/apps', { q: 'search' })
```

Check version

```ts
import { isEqualOrLaterThanVersion } from '@/utils/semver'

if (isEqualOrLaterThanVersion('1.2.0', '1.1.9')) {
  // enable feature
}
```

