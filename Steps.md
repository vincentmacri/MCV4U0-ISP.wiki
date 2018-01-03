# Overview

The integrate API returns steps as a list of steps.

Each step is represented as a tuple containing another tuple and a list of substeps. Substeps are of the same format as steps.

Steps take the following format:

``( ("rule name", "rule text"), [list of substeps] )``

The rule name is simply the name of the rule. The front end should use this to display the steps deriving the rule, since that is static and never changes.

The rule text is the application of the rule specific to the given function, and is the text that should be displayed for the step.

The list of substeps is another list of steps of the same format. There are no restrictions on the size of this list. Steps with no substeps will have this list be empty, while steps with lots of substeps (such as the add rule) can have hundreds of elements in this list.

Substeps can themselves have more substeps. Because of this, I imagine that the best way to parse the steps would be a recursive depth-first-search algorithm.
