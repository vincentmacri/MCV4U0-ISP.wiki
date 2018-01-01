# Overview
This page details the response format from the API, which is JSON.

# Format

## Indefinite integral
Returned with the key `integral`.

The value is formatted as a LaTeX string.

## Sum
Returned with the key `sum`.

The value is formatted as a LaTeX string.

## Graph
Returned with the key `graph`.

The value is a string containing the code for an SVG of the graph.
The string contains the necessary HTML tags, so this value can be directly inserted into the page's HTML.

## Steps
Return with the key `steps`.

This portion of the API is still under development and is thus subject to change.

Currently, this is returned as a list of tuples, each of which is of the form `(rule name, rule text)`.

More documentation for this will be added as it is implemented.
