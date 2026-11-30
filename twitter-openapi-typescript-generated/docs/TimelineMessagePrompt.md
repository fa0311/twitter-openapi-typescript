
# TimelineMessagePrompt


## Properties

Name | Type
------------ | -------------
`typename` | [TypeName](TypeName.md)
`content` | [TimelineMessagePromptContent](TimelineMessagePromptContent.md)
`impressionCallbacks` | [Array&lt;Callback&gt;](Callback.md)
`itemType` | [ContentItemType](ContentItemType.md)

## Example

```typescript
import type { TimelineMessagePrompt } from 'twitter-openapi-typescript-generated'

// TODO: Update the object below with actual values
const example = {
  "typename": null,
  "content": null,
  "impressionCallbacks": null,
  "itemType": null,
} satisfies TimelineMessagePrompt

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TimelineMessagePrompt
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


