# Day 10

## Implemented basic Input System and Counter

Today I created a prototyping function that allows me to pass a simple input string as arguments to set the initial motif. Then I implemented a counter as a simple form of timer. Now I have a working loop that behaves like the end-result I have in mind, to start prototyping the meta-ruleset and the graphical translation.

## Requirements for the Translation Steps

After reviewing my old TODOs I realized that I had three central "interfaces" that represented translation steps from one system into another. An abstract data-structure for the "user input", one for the "formal system" that gets translated into two different systems: 

1. the mutation rules (for the next generation) 
2. the graphical instructions (for a nested composition).

![Image of interactions](./resources/data-interface.jpeg)

These two abstract data-structures and two translation rules have different requirements for the information that they represent.

The "input-data" needs to carry information about:
    - expressiveness (to make it "fun" and relevant to interact with the system with different approaches)
    - "timing"/"duration" 
    - "speed"/"intensity"
    - be able to represent a sequence of distinct qualities (similar to different notes in music)
    - pauses or breaks

The "formal-system" needs to: 
    - be sequential and nested (as we have already seen on [Day 9](./day9) )
    - contain information about it's "generation scope"
    - needs to contain information about different command "classes" (as we have already seen on [Day 9](./day9), for bridges, glues and mutated structures).
    - some way to parametrize or quantize these commands (to remove randomness out of the equation)

The "meta-ruleset" translation needs to:
    
    * mutate recursively from the current generation down to the first
    
    * the mutation must consider single entries (as we have seen on [Day 9](./day9) )
    
    * the mutation must consider collective mutations (like reversing, shuffling, partial shuffling or other intricate swapping and order-changing algorithms)

The "graphical-ruleset" translation needs to:
    
    * be composable into layers
    
    * produce visually balanced graphics that fit to the screen
    
    * translate the "command classes" to geometry commands, visual property commands and transformation 
    commands respectively.
    
    * produce visual recognizable and appealing motifs

## Next Steps

Next I need to consult with Pierre about these thoughts, because the development of these "abstract languages" is crucial. Until then I will try to facilitate the implementation of them, so I can focus my remaining time to developing and refining the translation rules between each step and use the gained experience and insights to write about in my research paper.


[<< Day 9](./day9)

[Back Home](./)