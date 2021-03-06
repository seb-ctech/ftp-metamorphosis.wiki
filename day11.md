# Day 11

Today I designed the two abstract data-structure that hold the syntax for the previously defined steps. 
## Input Language

The first step was to conceive the data structure that implements a syntax to abstract the implementation of the specific input device. 

This structure needs to carry three informations, some distinctive form or shape (called signal), a duration and an intensity.

This would be one entry: `{:signal :A :duration 2/10 :intensity 0.6}`

This would be a visual representation of such a sequence over time:

![input sequence](./resources/input-sequence.png)

~~~~
    {:signal :A :duration 1/20 :intensity 0.2}
    {:signal :B :duration 3/20 :intensity 0.5}
    {:signal :A :duration 2/20 :intensity 0.8}
    {:signal :B :duration 4/20 :intensity 0.6}
    {:signal :B :duration 2/20 :intensity 0.2}
    {:signal :C :duration 1/20 :intensity 0.3}
    {:signal :break :duration 3/20}
    {:signal :C :duration 2/20 :intensity 0.9}
    {:signal :A :duration 1/20 :intensity 0.3}
    {:signal :B :duration 2/20 :intensity 0.2}
    {:signal :C :duration 1/20 :intensity 0.1}
~~~~

## Formal System

A Formal system is composed of a descrete set of entries as alphabet. However I realised, that these entries, be it "Alphabet Letters" or "General Symbols", are arbitrary. More important is how these entries get translated to instructions in the later step. So to facilitate the next step I decided to use a "semantic" approach and give each entry a class of commands that assume a different meaning based on their context ("mutation", "render").

A "unit" command is a class of commands that create something, that is perceptible. In the case of graphics, these can be a primitive, like a circle. In case of mutation it creates or removes an entry or a unit or a whole sub-sequence.

A "transform" command is a class of commands that somehow transforms the relationship between two units. In terms of graphics this can be rotation, translation and scalation.
In case of mutation it can swap the order and relation of entries to each-other.

A "property" command is a class of commands that gives the next unit some special property. In the case of graphics, this can be "stroke color", "fill color", "stroke weight", etc...
In case of mutation it is an overall change that is applied to all units and sub-sequences within a sequence.

An "amount" command is a class of commands that do not translate directly to a command. They represent a set or list of descrete parameters that the other three commands can have. This establishes some form of rhythm or metric, to create cohesion and remove randomness. An amount class always precedes one of the other three.

Resulting in the [following structure](https://github.com/seb-ctech/ftp-metamorphosis/blob/main/src/metamorphosis/meta_ruleset/formal-system-example-structure.clj) as an example.



[<< Day 10](./day10) [Day 12 >>](./day12)

[Back Home](./)