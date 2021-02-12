# Day 5

## Added GLSL-Parser

Today I coded a GLSL Parser that takes as input a clojure data structure which is a "vector" or sequence of statements that make up a function. Then I have a "compose-statement" function that checks for the statement type and converts it to the correct syntax for "GLSL-ES". It does this step for the main function and each function I defined and then writes it to a ".frag" file.

!["clojure source code for GLSL Parser](./resources/glsl-parser-clojure.PNG)


[<< Day 4](./day04) [Day 6 >>](./day06) 

[Back Home](./)