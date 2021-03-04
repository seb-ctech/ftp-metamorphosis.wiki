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

## Fixed the higher-order composition sequence

The most important component that until now was still randomized is the sequence of transformations applied between each different copy of a previous generation to create a higher-ordered composition. What we can learn from [DAY 8](./day8) is that a transformation applied between two groups is essential to build the next generation. Properties, such as color or stroke variation are a nice to have for variation but not a necessity. This leads to the following decisions about the "higher-order->" function:

- needs to begin with a trans
- can be a sequence of one or more modifications
- In the graphical translation most higher-order properties are overwritten by lower-order properties because of how quil/processing works (last instruction before drawing a shape is the valid one).
- would benefit in compositional interest if it had a small chance of adding a new UNIT in the middle. However if a UNIT gets added it will require a small continuation of TRANS and PROP to separate it from the following sequence.
- this sequence should be dependent of the index of the copy and the sequence itself

### Deterministic sequence with circular composition

I first wanted to understand, what works and hard-coded a rotation which lead to a circular composition with random parameters.
Some results:

![picture 1](./resources/day18/experiment_with_transform_gen2_1.PNG)

![picture 2](./resources/day18/experiment_with_transform_gen3_1.PNG)

![picture 3](./resources/day18/experiment_with_transform3.PNG)

![picture 4](./resources/day18/random_transform_gen3_3.PNG)

![picture 5](./resources/day18/experiment_with_transform11.PNG)

## Fixed the the deterministic mutation-rate to infuse variation between mutations as well

In the current algorithm "meta-rate" gets called within the scope of "meta-mutate-sequence" so it is only aware of itself. This leads to no distinction between the different copies. The solution therefore would be to move the step that evaluates the rate for each copy on a higher scope that is also aware of information such as, the numbers of repetitions. Now the algorithm distributes the mutation rate based on the copy's index and propagates them down to the lower levels.

## Adapted a new color palette for a more directed aesthetic

The current color palette uses vibrant and complementary colors, which had a nice aesthetic at first, but showed no resemblence to the science-inspired topic. So I went for a cooler more desaturated palette with an accent color. 

![picture 6](./resources/day18/color-palette.PNG)

### Some additional interesting looking results

![picture 7](./resources/day18/color-change.PNG)

![picture 8](./resources/day18/random_transform_gen3_2.PNG)

![picture 9](./resources/day18/color-change3.PNG)

![picture 9](./resources/day18/color-change4.PNG)

### Conclusion

I now have to adapt all my mutation-instructions to work with the rate parameter. This will hopefully improve the variation of the overall composition. However with the changes in my algorithms I noticed a transfer of control towards the input listener. Which makes the visual quality very dependent of the user input.

[<< Day 17](./day17) [Day 19 >>](./day19)

[Back Home](./)