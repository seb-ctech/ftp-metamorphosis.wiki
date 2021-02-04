# Day 12

Today I developed the first part of the translation process.
From input to formal system.

## input --> formal system

### Requirement for the translation

The next step was to define the minimal requirements for a working formal system axiom:

- It needs to have a unit
- between units there should be transforms and property instructions
- and each entry needs to be preceded by an "amount"

The translation also should give the user the feeling of control and to comprehend his own impact. So the strongest or most prominent input entry needs to be defining the main unit in the motif or axiom. This can either stand on its own or be preceded by a "transform" or "property" entry. The remaining instructions can then be assembled chronologically, but need to end on a unit, because any instruction after a unit would be without an effect. 

### Resulting Algorithmn

1. First we need to find the strongest signal, and check if it has another signal before itself

2. Then we need two separate these two from the rest

3. We need to inverse the order of the remaining sequence, to start with a unit

4. then we translate each element by transforming an input entry to a "unit" with an index based on the "signal" preceded by an "amount" with the index determined by the instensity * duration

5. Then every third entry gets transformed to a unit or to either a transform or property based on it's intensity.

[<< Day 11](./day11) [Day 13 >>](./day13)

[Back Home](./)
