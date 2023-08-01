<a name="Ios"></a>

## Ios
**Kind**: global class  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| distance | <code>number</code> | Distance in pixels between the circles |
| proportionOverlap | <code>number</code> | Proportion of overlap, between 0 (no overlap) and 1 (full overlap) |
| proportionDistance | <code>number</code> | Proportion of distance, between 0 (no overlap) and 1 (full overlap) |
| currentCircle | <code>number</code> | Current circle pair, between 1 and numberCircles (original and Step-choice only) |

<a name="new_Ios_new"></a>

### new Ios(options)
Instantiate the IOS widget


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| options | <code>Object</code> |  |  |
| options.el | <code>string</code> |  | Element where IOS will be inserted |
| [options.type] | <code>&#x27;continuous&#x27;</code> \| <code>&#x27;step-choice&#x27;</code> \| <code>&#x27;original&#x27;</code> | <code>&#x27;continuous&#x27;</code> | Choose between Continuous, Step-choice, or original IOS |
| [options.numberCirles] | <code>number</code> | <code>7</code> | Number of circles (original and Step-choice only) |
| [options.circleDiameter] | <code>number</code> | <code>100</code> | Initial diameter of the circles |
| [options.unbalanced] | <code>boolean</code> | <code>false</code> | If true, the circles will be unbalanced (original and Step-choice only) |
| [options.you] | <code>string</code> | <code>&quot;&#x27;You&#x27;&quot;</code> | String for the left circle |
| [options.other] | <code>string</code> | <code>&quot;&#x27;Other&#x27;&quot;</code> | String for the right circle |
| [options.buttonsClass] | <code>string</code> | <code>&quot;&#x27;&#x27;&quot;</code> | Additional class to pass to the buttons: circles if using original IOS, arrows if using Step-choice IOS |
| [options.direction] | <code>&#x27;column&#x27;</code> \| <code>&#x27;row&#x27;</code> | <code>&#x27;column&#x27;</code> | Arrangement of the buttons, if using original IOS |
| [options.leftTextWidth] | <code>number</code> | <code>40</code> | Size reserved for string of left circle, needs to be adjusted manually until the initial pair of circles has no overlap |
| [options.rightTextWidth] | <code>number</code> | <code>40</code> | Size reserved for string of right circle, needs to be adjusted manually until the initial pair of circles has no overlap |