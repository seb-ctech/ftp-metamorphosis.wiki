# Day 4

## *Q: Come up with a clear ruleset for my own formal system*

After watching some videos on fractals and L-System I found a spark of inspiration and decided to layout a first draft for my formal system.
Before presenting it however I want to say something about formal systems in general. 

## Formal Systems

Formal systems are formed by a limited alphabet that follows a clear syntax. A formal system has several basic forms called "Axioms". By the means of so called "rules of inference" one can produce derivates called "Theorems". 

## Music as formal system

If you think this way about music it follows a similar process.
The **alphabet** in music are notes, which are usually restricted and/or follow a scale. The **syntax** of music is the staff notation, where notes can have different length. In this analysis I am merely refering to melodic development, so musical forms that overlay many notes at the same time are ignored, the so called "harmony" and "accompaniment". (*I certainly don't want to say, that they are not important for music. The contrary is true! I focus on melody alone, because I think that it is what makes us recognize or read a song; it is it's DNA!*)
The melodic development normally starts with a motif, a simple succession of notes in a certain rhythm and contour shaped by the intervals. It is therefore the **axiom** of a piece. By repeating and modifying the motif we create bigger structures that become more elaborate but remain cohesive. The resulting structures can be understood as the **theorems** in this metaphor. The simple process of varying and repeating the current form (be it a motif, phrase, sentence or section) without deviating to far from the original is the single most important **rule of inference**. 

What is interesting however, is the fact that we perceive the change from a structure only within it's smallest piece, the motif. The variation is therefor recursive, because to change higher level structures we need to change all lower level structure up until the motif. 

This is exactly the phenomena I want to capture with my visual formal system. It is not the music that I am interested in, but rather the construction process and the rules involved.

## My Formal System

If we take the above mentioned process, we still have a human component. The composer decides in what form the motif, phrase or sections get's evolved. If we think about another self-replicating engine: the DNA, this is not the case. Every decodation and every decision is derived by the code within the DNA itself. There is no outer force, deciding how to modify or mutate the new dna string. I want to transfer this notion onto my system. The human only gives the initial impulse, the system does the remaining work. 
The code does not only produce the result it also is responsible for the decisions involved to repeat and modify it into more complex structures.


![formal system](resources/formal-system-breakdown.png)

1. The most important component is the algorithm which reads the input code and composes some form of program or another code that produces some form of graphic. This can be understood as the rendering stage.

2. The initial code is the backbone of the whole system.
Similar to how L-Systems work the code is some form of string that gets parsed in different stages during the algorithm. 

3. On every iteration the code from (2) is applied to a new algorithm that parses the code to create a modified duplicate. This is development stage

4. The amount of repetitions can vary in number, as in music, it can be 1 to 3 repetitions resulting in a double up to a quadruple repetition. Also there most be some sort of value that increases and decreses the degree of modification. 

5. The development stage from (3) must be passed down to the lower structures resulting in a recursive algorithm. 

6. It is not enough to create duplicates. The duplicates themselves need to be composed together to a more complex structure by some rule. This is called the composition stage. 

I am aware of the complexity and the scale of the here proposed algorithm. This is why it was important to concieve this as soon as possible and initiate first experiments to check, if this is feasable.

The next steps will be: 

- some experiments in clojure, to get familiar with the language and the algorithms
- a basic implementation of my proposed algorithm by simplifying the input and output
- experimenting with l-systems and recursion

[<< Day 3](./day03) [Day 5 >>](./day05)

[Back Home](./)