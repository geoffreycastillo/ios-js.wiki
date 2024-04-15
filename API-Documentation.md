<a name="Ios"></a>

## Ios
**Kind**: global class  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| distance | <code>number</code> | Distance in pixels between the circles |
| proportionOverlap | <code>number</code> | Proportion of overlap, between 0 (no overlap) and 1 (full overlap) |
| proportionDistance | <code>number</code> | Proportion of distance, between 0 (no overlap) and 1 (full overlap) |
| currentCircle | <code>number</code> | Current circle pair, between 1 and numberCircles (original and Step-choice only), or between 1 and 2 * numberCircles - 1 (extended versions) |
| currentCircleRecoded | <code>number</code> | Current circle pair, between 1 and numberCircles (original and Step-choice only). In the case of extended versions, some value will be 1.5, 2.5 etc. |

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
| [options.extended] | <code>&#x27;unbalanced&#x27;</code> \| <code>&#x27;ios11&#x27;</code> \| <code>&#x27;ios11-fixed-diameter&#x27;</code> | <code>false</code> | Whether to include intermediate circles in the first half (for 'unbalanced') or in the first and last third (for 'ios11') (original and Step-choice only). If 'ios11-fixed-diameter', the circles will have a fixed diameter, and the number of circles has to be 11. |
| [options.unbalanced] | <code>boolean</code> | <code>false</code> | If true, there are twice as many circles in the first half (original and Step-choice only) |
| [options.ios11] | <code>boolean</code> | <code>false</code> | If true, there are twice as many circles in the first and last third, inspired by IOS11 (original and Step-choice only) |
| [options.you] | <code>string</code> | <code>&quot;&#x27;You&#x27;&quot;</code> | String for the left circle |
| [options.other] | <code>string</code> | <code>&quot;&#x27;Other&#x27;&quot;</code> | String for the right circle |
| [options.buttonsClass] | <code>string</code> | <code>&quot;&#x27;&#x27;&quot;</code> | Additional class to pass to the buttons: circles if using original IOS, arrows if using Step-choice IOS |
| [options.direction] | <code>&#x27;column&#x27;</code> \| <code>&#x27;row&#x27;</code> | <code>&#x27;column&#x27;</code> | Arrangement of the buttons, if using original IOS |
| [options.leftTextWidth] | <code>number</code> | <code>40</code> | Size reserved for string of left circle, needs to be adjusted manually until the initial pair of circles has no overlap |
| [options.rightTextWidth] | <code>number</code> | <code>40</code> | Size reserved for string of right circle, needs to be adjusted manually until the initial pair of circles has no overlap |
