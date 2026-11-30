
# TimelineMessagePromptButtonAction


## Properties

Name | Type
------------ | -------------
`clientEventInfo` | [CtaClientEventInfo](CtaClientEventInfo.md)
`dismissOnClick` | boolean
`onClickCallbacks` | [Array&lt;Callback&gt;](Callback.md)
`url` | string

## Example

```typescript
import type { TimelineMessagePromptButtonAction } from 'twitter-openapi-typescript-generated'

// TODO: Update the object below with actual values
const example = {
  "clientEventInfo": null,
  "dismissOnClick": null,
  "onClickCallbacks": null,
  "url": null,
} satisfies TimelineMessagePromptButtonAction

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TimelineMessagePromptButtonAction
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


