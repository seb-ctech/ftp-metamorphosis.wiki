
# DAY 14

## meta-mutation algorithm

Today I implemented the remaining translation to achieve the meta-transformation.
This is accomplished by translating the formal system to a set of mutation instructions, then pass itself as arguments to the resulting function list, and generate the new generation as a result. 

### problem with mutation algorithm

The problem with the second step: "passing itself in as arguments" is that both will result in a highly complex and nested structure.
For example if we are in "generation 2", we will have 2 to 4 "generation 1" which will itself contain 2 to 4 "generation 0" (motif).
Both the formal system aswell as its translation as functions will have the same structure, but the next resulting generation must contain 1 to 3 additional mutations. A "1 to 1" translation is therefore impossible. The most important thing, is that it has to be deterministic!

To sum up the challenges:

1. Highly nested structure in the formal system and as a result in the mutation algorithm
2. Not a 1 to 1 Translation possible
3. Everything has to be deterministic

## Formal System --> Mutation Algorithm for Next Generation

1. Repeat unmutated
2. When repeating, mutate.
3. On mutation
* unit: creates a new entry by some rules, with recursive behavior (behavior on normal sequence, behavior on next scope)
* transformation: transforms a given input sequence, by a mutation degree. Eliminating, varying values, inverting, replacing, splicing (behavior on normal sequence, behavior on next scope)
* property: is an overall change of a sequence, like flipping, transposing. (behavior on normal sequence, behavior on the next scope)

When implementing, the main challenge was that the input data-structure is nested and branched and therefore also the function list, which does not work as well. So instead I opted for a selective approach that works on a per "scope" basis. Scope here referes to one layer of complexity within the structure, or one sequence. 

~~~~
(defn meta-mutate-sequence
    "Function that makes a composed function out of a partial sequence and that takes the same sequence as input" 
    [rate part-sequence]
    (let [linear-list (meta-t/fs-sequence->instructions part-sequence fs->mutation)]
        ((apply comp (map 
                        #(partial (if (seq? %) 
                            (apply partial %) 
                            %) rate) 
                        linear-list)) part-sequence)))
~~~~


First however we check recursively within a sequence, if there are lower scopes and pass down the related sequence. So the scope itself is responsible for its own mutation. 

~~~~
(defn recursive-system-mutation 
    "Function that takes a structure of :gen and :sequence and recursively applies meta-mutate on lower-scope sequences"
    [structure]
    (let [sequence (:sequence structure)
          gen (:gen structure)]
    {:gen gen 
     :sequence (into (vector) (meta-mutate-sequence 0.3 (map #(if (has-lower-level? %)
                                        (recursive-sequence-mutation %)
                                        %)
        sequence)))}))
~~~~

The function dictionary that the system gets translated to is a collection of anonymous function, which have not been implemented yet. But they all follow the same principle.
* they take as input a sequence
* they output a sequence
* they can have additional discrete arguments (similar to the graphics dictionary)
* they also take a mutation rate which affects the amount of change from input to output sequence

~~~~
(def fs->mutation {
    :unit [
        (list (fn [n rate sequence] (identity sequence)) ['(0.1)])
    ]

    :transform [
        (list (fn [n rate sequence] (identity sequence)) ['(0.1)])
    ]

    :property [
        (list (fn [n rate sequence] (identity sequence)) ['(0.1)])
    ]
})
~~~~

And finally tied it together where we combine the original version with the mutated versions to create the next generation.
This however still uses randomness.

~~~~
(defn meta-mutate [structure]
    (let [times (inc (rand-int 3))]
        (loop [remaining times composition []]
            (if (> remaining 0)
                (recur 
                    (dec remaining)
                    (conj 
                        (reduce conj composition (higher-order->)) 
                        (recursive-system-mutation structure)))
                composition))))`
~~~~

These functions build an abstract framework. The decisive components are the anonymous dictionary functions. 
The same is to be said of the graphics translation dictionary, especially the parameters.
This will be the next focus.

[<< Day 13](./day13) [Day 15 >>](./day15)

[Back Home](./)