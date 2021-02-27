# DAY 16 

## From this

![picture 1](./resources/first-translation-attempt.PNG)

![picture 2](./resources/day16/previous1.PNG)

I started with a more coherent color palette and also translated to the center before reading the instructions.

![picture 3](./resources/day16/result1.PNG)

![picture 4](./resources/day16/result1.PNG)

![picture 5](./resources/day16/result2.PNG)

![picture 6](./resources/day16/result3.PNG)

![picture 7](./resources/day16/result4.PNG)

![picture 8](./resources/day16/result5.PNG)

![picture 9](./resources/day16/result6.PNG)

![picture 10](./resources/day16/result7.PNG)

![picture 11](./resources/day16/result8.PNG)

I noticed some similarities in the results. The color had little to no variety, also the composition started only to evolve around one diagonal (from left top to right bottom) and there were strange lines, that I didn't have in my instruction set.
Also if we look at the smallest visual units they do not change over each repetition, which was the intended behavior. 

![picture 12](./resources/day16/result9.PNG)

![picture 13](./resources/day16/result10.PNG)

The lines were caused by arbitrary values for the triangle. So I created four different triangle shapes and implemented them as values. I also changed the "transform" commands and added three more translation instructions. Ending up with four translations; one for each direction (left-top, right-bottom,...). To solve my Mutation problem I also started to reduce the maximum generation to 1 to simply observe the behavior of the system at the beginning

![picture 14](./resources/day16/result11.PNG)

![picture 15](./resources/day16/result12.PNG)

![picture 16](./resources/day16/result13.PNG)

![picture 17](./resources/day16/result14.PNG)

![picture 18](./resources/day16/result15.PNG)

![picture 19](./resources/day16/result16.PNG)

## to this

### Problems

This showed some major problems with my algorithms. There is not enough change with the meta-mutation algorithm and the instructions there must be more directed towards certain design goals, or it will be nearly impossible to comprehend the behavior of the project. I will have to also rework the input system. While I chose an arbitrary rule-set for the input before, during my experimentation I noticed, that my actions didn't feel correctly transferred into the system. Yet another problem is the relatively random composition of "transform", "property" and "unit" commands. I noticed that property commands need a higher variety and transforms are very important to build higher-ordered visual units. In general the translation algorithm does not affect the index parameter enough, which results in only a few distinct changes, mainly the same color, a translation here and there, etc... While still being so limited I was impressed about the variety of the results that the system produced. 

[<< Day 15](./day15) [Day 17 >>](./day17)

[Back Home](./)