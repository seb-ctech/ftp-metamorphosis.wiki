# DAY 20


## Refactored formal-system CORE to function as abstraction layer

To get on with the final step I realized, that I could facilitate the interaction with the formal system by creating some function that serve as abstraction layer to better transform and work with sequences. Now I can group, remove glue classes, read amount-command pairs, etc...

## Made some changes to the color palette

I realized that my darkest color was to saturated and didn't fit with the remaining palette. Also I did not like the effect of the papay-ish color as highlight. So I desaturated the darkest tone and made the highlight color a nice cool cyan-green and added a slightly desaturated orange as a new contrast color. 

## Outline is more interesting than without

I also noticed that the composition is more readable and therefor more interesting, when an outline is applied instead of none.

![picture 1](./resources/day20/result5.PNG)

![picture 2](./resources/day20/result3.PNG)

## Refactored mutation process and commands

Instead of refactoring every mutation command to implement a rate of mutation, I decided to mutate the sequence and then fuse it with the original one by the mutation rate. This way the mutation commands stay unaffected and can make use of the amount-command pattern similar to the graphics system. This is where the system started to flourish!

![picture 1](./resources/day20/result6.PNG)

![picture 2](./resources/day20/result7.PNG)

![picture 3](./resources/day20/result15.PNG)

![picture 4](./resources/day20/result20.PNG)

![picture 5](./resources/day20/result27.PNG)

![picture 6](./resources/day20/result28.PNG)

![picture 7](./resources/day20/result31.PNG)

![picture 8](./resources/day20/result21.PNG)

![picture 9](./resources/day20/result36.PNG)

![picture 10](./resources/day20/result32.PNG)

![picture 11](./resources/day20/result29.PNG)

![picture 12](./resources/day20/result19.PNG)

![picture 13](./resources/day20/result12.PNG)

![picture 14](./resources/day20/result35.PNG)

![picture 15](./resources/day20/result36.PNG)

I also tried out, what the end composition would look like, if I only pressed one button for very long.

### Only Q (Signal :A)

![picture 16](./resources/day20/only-q.PNG)

### Only W (Signal :B)

![picture 17](./resources/day20/only-w.PNG)

### Only E (Signal :C)

![picture 18](./resources/day20/only-e.PNG)

### Only R (Signal :D)

![picture 19](./resources/day20/only-r.PNG)

### Only T (Signal :E)

![picture 20](./resources/day20/only-t.PNG)

## Conclusions

The Compositions are random but show focused areas, repeating patterns and a good visual rhythm, their complexity is incomprehensible but readable and pleasing. I still have the problem, that some compositions lose visual balance in Gen 4. This is due to too many repetitions and the scale does not get adapted well enough to the canvas size.


[<< Day 19](./day19) [Day 21 >>](./day21)

[Back Home](./)