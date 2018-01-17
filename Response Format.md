# Overview
This page details the response format from the API, which is JSON.

# Format

## Function
Returned with the key `function`.

The value is formatted as a LaTeX string.

This is the function that was processed by the back end.
This may differ slightly from what was entered, as SymPy will combine like terms.
As such, this should be displayed to the user as part of the output.

Only valid for `/integrate` requests.

## Indefinite integral
Returned with the key `integral`.

The value is formatted as a LaTeX string.

Only valid for `/integrate` requests.

## Sum
Returned with the key `sum`.

Only valid for `/graph` requests.

This is the value of the definite integral. It is a LaTeX string.

## Definite integral
Returned with the key `definiteIntegral`.

This is the value of the definite integral. It is a LaTeX string.

## Approximate definite integral
Returned with the key `approxDefiniteIntegral`.

This is the approximate value of the definite integral. It is a LaTeX string.

## Steps
Return with the key `steps`.

For a description of the steps, see the [steps](steps) page.

Only valid for `/integrate` requests.

## Graph
Returned with the key `graph`.

The value is a string containing the code for an SVG of the graph.
The string contains the necessary HTML tags, so this value can be directly inserted into the page's HTML.

Only valid for `/graph` requests.

## Note
Returned with the key `note`.

The value is a string of arbitrary text do be displayed alongside the graph.
This contains information such as any substitutions that were made to aid in graphing.

Only valid for `/graph` requests.
