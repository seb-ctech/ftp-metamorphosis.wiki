# DAY 18

## Fixed the constant repetitions problem

After revisiting my algorithm for the repetitions I noticed that I had flipped the arguments to the "mod" function. 
Now the results vary between 1 and 7.

## Fixed input translation

- Unit is the most relevant entry
- Unit Needs to be prefixed by transform and property
- property and transform can appear multiple times in different indexes
- input string must end on a unit, for efficiency
- start unit does not need a transform
- break needs to be involved

Ideas:

- group entries by breaks
- filter out small breaks
- remove intensity (cannot be determined with my current input device)
- A counter keeps track of the index and based on "oddity" it sets a property or transform