As described in the [API documentation](https://github.com/geoffreycastillo/ios-js/wiki/API-Documentation), `ios.js` offers an option for 'extended' IOS scales. 

'Extended' means that there are intermediate pairs of circles in-between the normal pairs of circles.
As we suggest [in our paper](https://geoffreycastillo.com/pdf/Beranek,Castillo-Continuous-Inclusion-of-Other-in-the-Self.pdf), this option is useful when one expects IOS scores to be concentrated at the lower-end of the scale (or at both ends in the case of IOS11).

We offer two methods of extension:
- `extended: 'unbalanced'` adds intermediate circles in the first half of the scale
- `extended: 'ios11'` adds intermediate circles in the first and last third of scale, an option inspired by the [IOS11 of Malte Baader, Chris Starmer, Fabio Tufano and Simon Gächter](https://www.nottingham.ac.uk/cedex/news/papers/2023-10.aspx).

## Implementation

Both methods start by doubling the number of circles to add intermediate circles.
Starting from `numberCircles: n`, the resulting number of circles will be `n * 2 - 1`.
(`-1` because we need to remove the last intermediate circle as well.)
For example, an IOS scale with 7 circles effectively becomes an IOS scale with 13 circles when extended.

Then, the extension methods have different requirements on the number of pairs of circles to start from:
- for `extended: 'unbalanced'`, the result of `(n - 1) / 2` should be an integer
- for `extended: 'ios11'`, the result of `(n - 1) / 3` should be an integer

(`(n - 1)` is the maximum number of intermediate circles one can add to an IOS scale with `n` circles)

Finally, we generate the extended IOS scales by removing some intermediate circles.
The extensions differ in which intermediate circles are removed.
The table below shows which circles are removed depending on the number of circles chosen and of the extension method.

|`numberCirles`|becomes IOS with ... pairs of circles| Pairs of circles removed if `extended: 'unbalanced'`| Pairs of circles removed if `extended: 'ios11'`|
|--|--|--|--|
| 3 | 5 | 4 | - |
| 4 | 7 | - | 4 |
| 5 | 9 | 6, 8 | - |
| 6 | - | - | - |
| 7 | 13 | 8, 10, 12 | 6, 8 |
| 8 | - | - | - |
| 9 | 17 | 10, 12, 14, 16 | - |
| 10 | 19 | - | 8, 10, 12 |
| 11 | 21 | 12, 14, 16, 18, 20 | - |
| 12 | - | - | - |
| 13 | 25 | 14, 16, 18, 20, 22, 24 | 10, 12, 14, 16 |

## Values recorded

When using either method, the property `currentCircle` will be between 1 and `2 * numberCircles - 1`.
For example, with `numberCirles: 7`, `currentCircle` will range between 1 and 13.

For convenience, the property `currentCircleRecoded` is also reported.
This value ranges between 1 and `numberCircles`.
The intermediate circles are reported as half circles (1.5, 2.5, ...), and the original circles are reported as integers (1, 2, ...).

## IOS design features and IOS11

Our two methods of extension, `extended: 'unbalanced'` and `extended: 'ios11'`, result in an IOS scale that still satisfies the original design features of the IOS scale

By contrast, IOS11 uses pairs of circles whose diameter do not increase as the overlap increases.
To replicate the circles used in the [IOS11 paper](https://www.nottingham.ac.uk/cedex/news/papers/2023-10.aspx), we offer the option `extended: 'ios11-fixed-diameter'`.
This option relies on the exact distances specified in that paper.
For this reason, it only works if the number if circles is 7. 


