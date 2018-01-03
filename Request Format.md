# Overview
## API Location
Make requests at to the API at `/api`.

An example request looks like: `/api?f=x&n=10&handed=center&lower=0&upper=10&sum=true&pos=red&neg=blue`
## Errors
Invalid input will cause the back end to return a `400` error code.

Input that should be valid but is failed to process will return a `501` error code.

All variables must be specified or else the back end will consider the entire input invalid and return a `400` error code.

Note: during testing phases, some errors may be disabled and return empty data to aid in debugging.
## Error correction
Error correction on the back end is limited to simple things such as ignoring capitalization.

If any input variable is invalid, a `400` error code will be returned.

---

# Options

## Function
### API option name
The API references this option as `f`.
### Valid values
Any math function in LaTeX format.

The function muse be in terms of `x`.
### Option description
The function to analyze.
### Status
Implemented.

## Samples
### API option name
The API references this option as `n`.
### Valid values
Any positive integer.

Higher values increase processing time. Any value up to 1000 is reasonable for most functions.
### Option description
The number of samples to take for the Riemann sum.
### Status
Implemented.

Only valid for `/graph` requests.

## Handedness
### API option name
The API references this option as `handed`.
### Valid values
Any of `left`, `center`, `centre`, or `right`.

Casing does not matter as the back end converts this to lower case.
### Option description
What kind of Riemann sum to perform.
### Status
Implemented.

Only valid for `/graph` requests.

## Lower interval
### API option name
The API references this option as `lower`.
### Valid values
Any real number.

`lower` must be less than or equal to `upper`.
### Option description
The lower end of the definite integral and Riemann sum.
### Status
Implemented.

## Upper interval
### API option name
The API references this option as `upper`.
### Valid values
Any real number.

`upper` must greater than or equal to `lower`.
### Option description
The upper end of the definite integral and Riemann sum.
### Status
Implemented.

## Running sum
### API option name
The API references this option as `sum`.
### Valid values
Either `true` or `false`.

Capitalization does not matter.
### Option description
Whether or not to plot a running sum of the function.
### Status
Implemented.

Only valid for `/graph` requests.

## Positive colour
### API option name
The API references this option as `pos`.
### Valid values
A colour.
### Option description
The positive colour to use in the graph.
### Status
Not implemented.

Only valid for `/graph` requests.

## Negative colour
### API option name
The API references this option as `neg`.
### Valid values
A colour.
### Option description
The negative colour to use in the graph.
### Status
Not implemented.

Only valid for `/graph` requests.
