<a name="Ios"></a>

## Ios
**Kind**: global class  

| Name | Type | Description |
| --- | --- | --- |
| distance | <code>number</code> | Distance in pixels between the circles |
| proportionOverlap | <code>number</code> | Proportion of overlap, between 0 (no overlap) and 1 (full overlap) |
| proportionDistance | <code>number</code> | Proportion of distance, between 0 (no overlap) and 1 (full overlap) |
| currentCircle | <code>number</code> | Current circle pair, between 1 and numberCircles (Pictorial and Step-Choice IOS only) |

<a name="new_Ios_new"></a>

### new Ios(options)
Instantiate the IOS widget

**Params**

- options <code>Object</code>
    - .el <code>string</code> - Element where IOS will be inserted
    - [.numberCircles] <code>number</code> | <code>&#x27;continuous&#x27;</code> <code> = &#x27;continuous&#x27;</code> - Choose between Continuous IOS or number of circles between (2 and 20) for Pictorial and Step-Choice IOS
    - [.manyCircles] <code>boolean</code> <code> = false</code> - Whether to use the Pictorial IOS
    - [.circleDiameter] <code>number</code> <code> = 100</code> - Initial diameter of the circles
    - [.you] <code>string</code> <code> = &quot;&#x27;You&#x27;&quot;</code> - String for the left circle
    - [.other] <code>string</code> <code> = &quot;&#x27;Other&#x27;&quot;</code> - String for the right circle
    - [.buttonsClass] <code>string</code> <code> = &quot;&#x27;&#x27;&quot;</code> - Additional class to pass to the buttons: circles if using Pictorial IOS, arrows if using Step-Choice IOS
    - [.direction] <code>&#x27;column&#x27;</code> | <code>&#x27;row&#x27;</code> <code> = &#x27;column&#x27;</code> - Arrangement of the buttons, if using Pictorial IOS
    - [.leftTextWidth] <code>number</code> <code> = 40</code> - Size reserved for string of left circle, needs to be adjusted manually until the initial pair of circles has no overlap
    - [.rightTextWidth] <code>number</code> <code> = 40</code> - Size reserved for string of right circle, needs to be adjusted manually until the initial pair of circles has no overlap

