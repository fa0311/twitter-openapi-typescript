
# TimelineSmartTag


## Properties

Name | Type
------------ | -------------
`typename` | [TypeName](TypeName.md)
`active` | boolean
`itemType` | [ContentItemType](ContentItemType.md)
`restId` | string
`supportsOhlc` | boolean
`themeOverride` | string
`tradablePlatforms` | Array&lt;object&gt;

## Example

```typescript
import type { TimelineSmartTag } from 'twitter-openapi-typescript-generated'

// TODO: Update the object below with actual values
const example = {
  "typename": null,
  "active": null,
  "itemType": null,
  "restId": null,
  "supportsOhlc": null,
  "themeOverride": null,
  "tradablePlatforms": null,
} satisfies TimelineSmartTag

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TimelineSmartTag
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


