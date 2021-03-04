# DAY 20


## Refactored formal-system CORE to function as abstraction layer

To get on with the final step I realized, that I could facilitate the interaction with the formal system by creating some function that serve as abstraction layer to better transform and work with sequences. Now I can group, remove glue classes, read amount-command pairs, etc...

## Made some changes to the color palette

I realized that my darkest color was to saturated and didn't fit with the remaining palette. Also I did not like the effect of the papay-ish color as highlight. So I desaturated the darkest tone and made the highlight color a nice cool cyan-green and added a slightly desaturated orange as a new contrast color. 

## Outline is more interesting than without

I also noticed that the composition is more readable and therefor more interesting, when an outline is applied instead of none.

![picture 1](./resources/day19/result5.PNG)

![picture 2](./resources/day19/result3.PNG)

## Refactored mutation process and commands

Instead of refactoring every mutation command to implement a rate of mutation, I decided to mutate the sequence and then fuse it with the original one by the mutation rate. This way the mutation commands stay unaffected and can make use of the amount-command pattern similar to the graphics system.