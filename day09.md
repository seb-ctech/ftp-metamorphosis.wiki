# Day 9

## Formal System Composition

Today I wanted to implement my vision of the formal system's "nested composition" feature inspired by
classical composition that is needed as instruction set for the meta-algorithm. 

---

## Ruleset

Beginning with a simple axiom each theorem repeats the previous axiom with some ruleset as prefix that makes it fit to the current screen. This part is called "glue". Then the previous axiom get's repeated unmodified. Afterwards some letters represent slight modifications that "bridge" the previous axiom together with other modified versions. After that comes a mutated version of the axiom. The mutation takes only place buy some measure of degree that controls the "intensity" of the change, to avoid disrupting the cohesion. When mutating a letter, it get's either replaced, doubled or removed. The "bridge" and the mutated axiom may repeat from one time up to three times.

The resulting theorem contains nested structures of the previous iterations. When mutating the mutation goes down each generation until finding the starting axiom and changing it. 

### Resulting Formula for the formal system

Axiom --> (Rule to fit to screen) + Previous Axiom + (1 to 3 times) { ("Bridge": *Some additional variation on the whole axiom*) + (Mutated Axiom by Some degree, *by going down the nested structure until there is none*) }

---

## Example Theorems

*Note: the following Strings are produced by the algorithm that I've implemented*

### 1. Generation

**["B" "C" "A" "A"]**

### 2. Generation

["A" "C" **["B" "C" "A" "A"]** "B" "B" ["B" "C" "A" "A" "A"]]

### 3. Generation

["B" "B" **["A" "C" ["B" "C" "A" "A"] "B" "B" ["B" "C" "A" "A" "A"]]** "C" "A" ["A" "C" ["B" "C" "A" "A"] "B" "B" "B" ["B" "C" "A" "A"]] "C" "A" ["A" "C" ["B" "B" "C" "A" "A"] "B" "B" ["B" "C" "A" "A" "A"]] "C" "A" ["A" "C" ["B" "C" "C" "A" "A"] "B" "B" ["B" "C" "B" "A" "A" "A" "A"]]]

### 4. Generation

["B" "B" **["B" "B" ["A" "C" ["B" "C" "A" "A"] "B" "B" ["B" "C" "A" "A" "A"]] "C" "A" ["A" "C" ["B" "C" "A" "A"] "B" "B" "B" ["B" "C" "A" "A"]] "C" "A" ["A" "C" ["B" "B" "C" "A" "A"] "B" "B" ["B" "C" "A" "A" "A"]] "C" "A" ["A" "C" ["B" "C" "C" "A" "A"] "B" "B" ["B" "C" "B" "A" "A" "A" "A"]]]** "B" "C" ["B" "B" ["A" "C" ["B" "A" "A" "A"] "B" ["B" "C" "A" "A" "A"]] "C" "A" ["A" "A" "B" ["B" "C" "C" "A" "A"] "B" "B" ["B" "C" "A" "A"]] "C" "A" ["A" ["B" "B" "C" "A" "A" "A"] ["B" "A" "A" "A" "A"]] "A" ["A" "C" ["B" "C" "C" "A" "A"] "B" "B" ["B" "B" "C" "A" "A" "A"]]]]

### 5. Generation

["A" "A" **["B" "B" ["B" "B" ["A" "C" ["B" "C" "A" "A"] "B" "B" ["B" "C" "A" "A" "A"]] "C" "A" ["A" "C" ["B" "C" "A" "A"] "B" "B" "B" ["B" "C" "A" "A"]] "C" "A" ["A" "C" ["B" "B" "C" "A" "A"] "B" "B" ["B" "C" "A" "A" "A"]] "C" "A" ["A" "C" ["B" "C" "C" "A" "A"] "B" "B" ["B" "C" "B" "A" "A" "A" "A"]]] "B" "C" ["B" "B" ["A" "C" ["B" "A" "A" "A"] "B" ["B" "C" "A" "A" "A"]] "C" "A" ["A"  "A" "B" ["B" "C" "C" "A" "A"] "B" "B" ["B" "C" "A" "A"]] "C" "A" ["A" ["B" "B" "C" "A" "A" "A"] ["B" "A" "A" "A" "A"]] "A" ["A" "C" ["B" "C" "C" "A" "A"] "B" "B" ["B" "B" "C" "A" "A" "A"]]]]** "A" "C" ["B" "B" ["B" "C" ["A" "C" ["B" "A" "A"] "B" "B" ["B" "C" "A" "A" "A" "A"]] "A" "A" ["A" "C" "C" ["C" "C" "A"] "B" "B" "B" ["B" "C" "C" "A"]] "A" ["A" "C" ["B" "B" "C" "C" "A"] "C" "B" ["B" "B" "B" "A" "A" "A"]] "C" "A" ["A" "A" "C" ["B" "C" "C" "C" "A" "A"] "B" ["B" "C" "B" "A" "A" "A" "A"]]] "C" ["B" "B" ["C" "C" ["B" "A" "A" "A" "A"] "B" "B" ["A" "C" "A" "A"]] "C" ["A" "A" "B" ["B" "B" "C" "C" "A" "A" "A"] "B" "B" ["B" "C" "A" "A"]] "C" "A" ["A" ["B" "B" "B" "C" "A" "A" "A"] ["C" "A" "A" "A"]] "A" ["A" "C" "C" ["B" "C" "C" "C" "A" "A"] "B" "B" "B" ["B" "B" "C" "A" "B" "A"]]]] "A" "C" ["B" "B" ["B" "B" ["A" "C" ["B" "C" "A" "A"] "B" "B" ["C" "C" "C" "A" "A"]] "C" "A" ["A" "C" ["B" "C" "A" "A"] "B" "B" "B" ["B" "C" "A" "A" "A"]] "C" "C" ["A" "C" ["B" "A" "A"] "B" "B" "B" ["B" "B" "C" "A" "A" "A"]] "C" "A" "A" ["A" "C" ["B" "C" "C" "A"] "B" "A" ["B" "C" "B" "B" "A"]]] "C" "C" "C" ["B" "B" ["A" "C" ["B" "B" "A" "A" "A"] "B" ["B" "C" "B" "A"]] "C" "A" ["A" "A" "B" ["C" "C" "A"] "B" "B" ["B" "C" "A" "A" "A"]] "C" "A" ["A" ["B" "C" "A" "A" "A"] ["B" "B" "A" "A" "A" "A" "A"]] "A" ["A" "C" ["B" "C" "C" "A" "A"] "B" "B" ["B" "B" "B" "C" "A" "A" "A" "A"]]]]]

[<< Day 8](./day08) [Day 10 >>](./day10) 

[Back Home](./)