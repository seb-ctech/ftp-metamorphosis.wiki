# Day 13

## Formal System --> Quil (Graphics)

Today I finally implemented the first big translation pipeline.
I managed to translate the arbitrary formal system to valid instructions for the quil framework.

For that I had to write several algorithms and adjust the architecture.

---

## 1.
### Translate a single non-nested sequence

~~~~
(defn fs-sequence->instructions
    "This is a function that transforms a sequence of the formal system to valid provided instruction-set"
    [sequence instruction-set]
    (loop [remaining sequence
            amount {:class :amount :index 0}
            instructions []]
        (if (> (count remaining) 0)
            (let [next (first remaining)]
                (if (= (:class next) :amount)
                    (recur (rest remaining) next instructions)
                    (recur (rest remaining) amount (conj instructions (formal-system->form next instruction-set amount)))))
            instructions)))
~~~~

~~~~
(defn formal-system->form 
    [entry translation-unit amount]
    (let [class (:class entry)
          index (:index entry)
          amount (:index amount)
          instruction (next-possible-entry (translation-unit class) index)
          params (when (second instruction) (next-possible-entry (second instruction) amount))]
          (if params
            (cons (first instruction) params)
            (first instruction))))
~~~~

With this function I walk through the formal system and apply an instruction set as a form of "dictionary".
Here the "amount" class get's also applied as quantitative parameters for the other instruction classes.
This function is situated with the meta-system, because it serves as an abstraction to both the mutation and the graphics system, by passing in a target "dictionary". 

---

## 2.
### The Quil Translation Unit

Next I made an arbitrary testing data-structure as prototype for a possible graphics "dictionary".

~~~~
(def fs->quil {
    :unit [
        '(quil.core/ellipse [
            (0 0 10 10)
            (0 0 10 20)
            (0 0 20 10)
            (0 0 20 5)
            (0 0 5 20)
        ])
        '(quil.core/rect [
            (0 0 10 10)
            (0 0 10 20)
            (0 0 20 10)
            (0 0 20 5)
            (0 0 5 20)
        ])
        '(quil.core/triangle [
            (-20 -20 0 0 30 30)
            (5 5 20 20 -20 -20)
            (1 5 2 3 3 4)
            (10 20 30 40 50 60)
        ])
    ]
    :transform [
        '(quil.core/translate [
            (20 20)
            (40 10)
            (10 40)
        ])
        '(quil.core/rotate [
            (10)
            (20)
            (30)
        ])
        '(quil.core/scale [
            (0.5)
            (1.0)
            (1.2)
            (1.5)
            (2.0)
        ])
    ]
    :property [
        '(quil.core/fill [
            (0 200 30)
            (10 120 200)
            (0 10 0)
            (230 10 140)
        ])
        '(quil.core/stroke [
            (0 200 30)
            (10 120 200)
            (0 10 0)
            (230 10 140)
        ])
        '(quil.core/no-stroke)
        '(quil.core/no-fill)
        '(quil.core/stroke-weight [
            (0.2)
            (0.6)
            (1.0)
            (2.0)
        ])
    ]
})
~~~~

The Data-structure contains keys for the classes "unit", "transform" and "property". These are lists of instructions that fall into those categories. Each instruction also has a list of possible arguments. This way I can make sure, that every function get's passed the right amount and type of arguments while also having a deterministic set of values, to create a coherent metric.

---

## 3. 
### Recursive translation of formal system to Quil-Instruction List

~~~~
(defn split-scopes [sequence]
    (loop [prefix []
           remaining sequence]
        (if (> (count remaining) 0) 
           (if (contains? (first remaining) :gen)
                {:pre prefix :scope (first remaining) :rest (rest remaining)}
                (recur (conj prefix (first remaining)) (rest remaining)))
            {:pre prefix})))
~~~~

Key to the recursive behavior is a step, which I called "split-scope". 
The picture below illustrates the general idea.

![image of split scope](./resources/split-scope.jpeg)

Here the dots refere to the instructions of the same level or scope. The Brackets are the scope below. 
The algorithm separates the instructions before the lower scope, the lower scope and the rest. 
This is needed for the next step.

~~~~
(defn recursive-translation [sequence]
    (let [{prefix :pre
           lower-scope :scope
           remaining :rest} (split-scopes sequence)]
        (let [prefix-translated (meta-t/fs-sequence->instructions prefix fs->quil)]
            (if lower-scope 
                (let [variation (conj (into (into ['(quil.core/push-matrix)] prefix-translated)
                                                (recursive-translation (:sequence lower-scope)) ) 
                                    '(quil.core/pop-matrix))]
                (if (> (count remaining) 0)
                    (let [temp (into variation (recursive-translation remaining))]
                        temp)
                    variation))
            prefix-translated))))
~~~~

In the next step the function simply applies the "split scope" and translation process to the separated list.
When it finds a lower scope it wraps it between a "push" and "pop" to reset the transformation matrix.
One big problem is the head recursion which is a very unefficient way to do recursion in clojure.
Unfortunately I couldn't implement the algorithm with "tail recursion".

---

## 4.
### Evaluating the instruction list

The previously mentioned steps produce a linear non-nested list, which thanks to Clojure's "programs are data" can be evaluated as function calls.

~~~~
(defn make-quil
    "This is a function that transforms the formal system to valid quil instructions"
    [theorem]
    (let [instructions (recursive-translation (:sequence theorem))]
        (cons 'do instructions)))
~~~~

Normally clojure would use macros for this functionality, however macros do not evaluate their arguments before passing it in.
But since I needed to resolve my "variable" symbol  to it's actual value before passing it as argument, I had to implement it as function!

---

## Results

The results are far from being useful yet, however the translation system is working as planned within the whole architecture. 
To get better results I need to adjust the graphics dictionary (which will require a lot of experimentation) and also adjust the translation process in Step #3 a bit better, to arrange the generations on screen.

But as we have seen on [DAY 8](./day8.md) it is possible to achieve nice results with the correct parameters and arrangements.

![picture of translation result](./resources/first-translation-attempt.PNG)

[<< Day 12](./day12) [Day 14 >>](./day14)

[Back Home](./)