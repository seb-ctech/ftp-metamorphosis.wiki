# DAY 17

I made some slight changes in my instruction set and changed a decisive function to wrap around the index instead of rounding to the next possible. This created some more variation while also giving the system more visual structure.

![picture 1](./resources/day17/result1.PNG)

![picture 2](./resources/day17/result2.PNG)

![picture 3](./resources/day17/result3.PNG)

![picture 4](./resources/day17/result4.PNG)

![picture 5](./resources/day17/result5.PNG)

![picture 6](./resources/day17/result6.PNG)

![picture 7](./resources/day17/result7.PNG)

![picture 8](./resources/day17/result8.PNG)

![picture 9](./resources/day17/result9.PNG)

![picture 10](./resources/day17/result10.PNG)


I developed a print system that transforms my nested formal system into a readable console format for debugging purposes. Thanks to that, I was able to analyze problematic behavior in my system. I divided my analysis process into crucial moments during the algorithms. For every moment I first generated some results and then listed common patterns and rated them with (+) or (-)

## First Generation?

~~~

PROP-0 (0) -> UNIT-1 (0) -> TRANS-0 (0) -> PROP-1 (0) -> UNIT-2 (0) -> TRANS-2 (0) -> TRANS-0 (0) -> UNIT-1 (0) -> PROP-2 (0) -> PROP-1 (0) -> UNIT-2 (0)

TRANS-1 (0) -> UNIT-2 (0) -> PROP-0 (0) -> UNIT-0 (0) -> PROP-1 (0) -> PROP-2 (0) -> UNIT-2 (0)

PROP-1 (0) -> UNIT-2 (1) -> PROP-0 (0) -> PROP-1 (0) -> UNIT-2 (1) -> PROP-0 (0) -> PROP-1 (0) -> UNIT-2 (0) -> PROP-0 (0) -> TRANS-0 (0) -> UNIT-1 (0) -> PROP-2 (0) -> TRANS-0 (0) -> UNIT-1 (0)

PROP-0 (1) -> UNIT-1 (0) -> UNIT-2 (0)

PROP-1 (0) -> UNIT-1 (1) -> PROP-0 (1) -> PROP-1 (0) -> UNIT-2 (0) -> TRANS-1 (0) -> PROP-1 (0) -> UNIT-1 (0)

~~~

- Variation in sequence length! ( + )
- Last entry is a unit! ( + )
- Command index only between 0 and 2 ( - )
- Amount index only between 0 and 1 ( - )
- Units do not translate well to input ( - )

## Evolution?

~~~
Generation 0
------------------------------------------------------------

PROP-0 (0) -> UNIT-1 (1) -> PROP-0 (0) -> UNIT-1 (0) -> PROP-2 (0) -> PROP-0 (0) -> UNIT-1 (0) -> PROP-2 (0) -> PROP-2 (0) -> UNIT-2 (0)

---- VVV EVOLUTION VVV ----

Generation 1 (O-XXXXXXX)
------------------------------------------------------------

O | Original (GEN-0)
        [PROP-0 (0) -> UNIT-1 (1) -> PROP-0 (0) -> UNIT-1 (0) -> PROP-2 (0) -> PROP-0 (0) -> UNIT-1 (0) -> PROP-2 (0) -> PROP-2 (0) -> UNIT-2 (0)]
        -----
        X | Mutation-1 (GEN-0)
        UNIT-4 (0) -> [PROP-0 (0) -> PROP-0 (0) -> UNIT--5 (1) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-2 (0) -> UNIT--4 (0)]
        -----
        X | Mutation-2 (GEN-0)
        AMOUNT-2 (0) -> [PROP-0 (0) -> PROP-0 (0) -> UNIT--5 (1) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-2 (0) -> UNIT--4 (0)]
        -----
        X | Mutation-3 (GEN-0)
        UNIT-2 (2) -> [PROP-0 (0) -> PROP-0 (0) -> UNIT--5 (1) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-2 (0) -> UNIT--4 (0)]
        -----
        X | Mutation-4 (GEN-0)
        AMOUNT-2 (1) -> [PROP-0 (0) -> PROP-0 (0) -> UNIT--5 (1) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-2 (0) -> UNIT--4 (0)]
        -----
        X | Mutation-5 (GEN-0)
        PROP-1 (2) -> [PROP-0 (0) -> PROP-0 (0) -> UNIT--5 (1) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-2 (0) -> UNIT--4 (0)]
        -----
        X | Mutation-6 (GEN-0)
        PROP-2 (4) -> [PROP-0 (0) -> PROP-0 (0) -> UNIT--5 (1) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-2 (0) -> UNIT--4 (0)]
        -----
        X | Mutation-7 (GEN-0)
        AMOUNT-4 (2) -> [PROP-0 (0) -> PROP-0 (0) -> UNIT--5 (1) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-0 (0) -> UNIT--5 (0) -> PROP-2 (0) -> PROP-2 (0) -> UNIT--4 (0)]
        -----
~~~

~~~
Generation 0
------------------------------------------------------------

PROP-0 (0) -> UNIT-1 (0) -> UNIT-0 (0) -> PROP-1 (0) -> PROP-2 (0) -> UNIT-2 (0) -> PROP-0 (0) -> TRANS-1 (0) -> UNIT-2 (0) -> PROP-0 (0) -> TRANS-1 (0) -> UNIT-2 (5)

---- VVV EVOLUTION VVV ----

Generation 1 (O-XXXXXXX)
------------------------------------------------------------

O | Original (GEN-0)
        [PROP-0 (0) -> UNIT-1 (0) -> UNIT-0 (0) -> PROP-1 (0) -> PROP-2 (0) -> UNIT-2 (0) -> PROP-0 (0) -> TRANS-1 (0) -> UNIT-2 (0) -> PROP-0 (0) -> TRANS-1 (0) -> UNIT-2 (5)]
        -----
        X | Mutation-1 (GEN-0)
        AMOUNT-2 (1) -> [AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (2) -> AMOUNT-0 (-1) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (-1) -> AMOUNT-0 (0)]
        -----
        X | Mutation-2 (GEN-0)
        UNIT-4 (0) -> [AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (2) -> AMOUNT-0 (-1) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (-1) -> AMOUNT-0 (0)]
        -----
        X | Mutation-3 (GEN-0)
        AMOUNT-4 (3) -> [AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (2) -> AMOUNT-0 (-1) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (-1) -> AMOUNT-0 (0)]
        -----
        X | Mutation-4 (GEN-0)
        TRANS-3 (0) -> [AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (2) -> AMOUNT-0 (-1) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (-1) -> AMOUNT-0 (0)]
        -----
        X | Mutation-5 (GEN-0)
        TRANS-0 (1) -> [AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (2) -> AMOUNT-0 (-1) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (-1) -> AMOUNT-0 (0)]
        -----
        X | Mutation-6 (GEN-0)
        TRANS-1 (4) -> [AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (2) -> AMOUNT-0 (-1) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (-1) -> AMOUNT-0 (0)]
        -----
        X | Mutation-7 (GEN-0)
        UNIT-2 (3) -> [AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (2) -> AMOUNT-0 (-1) -> AMOUNT-0 (0) -> AMOUNT-0 (1) -> AMOUNT-0 (-1) -> AMOUNT-0 (0)]
        -----
~~~

~~~
Generation 0
------------------------------------------------------------

TRANS-1 (1) -> UNIT-2 (5) -> UNIT-0 (0) -> TRANS-0 (0) -> PROP-2 (0) -> UNIT-0 (0) -> TRANS-2 (0) -> PROP-1 (0) -> UNIT-0 (0)

---- VVV EVOLUTION VVV ----

Generation 1 (O-XXXXXXX)
------------------------------------------------------------

O | Original (GEN-0)
        [TRANS-1 (1) -> UNIT-2 (5) -> UNIT-0 (0) -> TRANS-0 (0) -> PROP-2 (0) -> UNIT-0 (0) -> TRANS-2 (0) -> PROP-1 (0) -> UNIT-0 (0)]
        -----
        X | Mutation-1 (GEN-0)
        UNIT-4 (4) -> [TRANS-0 (0) -> TRANS-1 (0) -> PROP-2 (0) -> UNIT-0 (0) -> TRANS-2 (0) -> PROP-1 (0)]
        -----
        X | Mutation-2 (GEN-0)
        PROP-0 (3) -> [TRANS-0 (0) -> TRANS-1 (0) -> PROP-2 (0) -> UNIT-0 (0) -> TRANS-2 (0) -> PROP-1 (0)]
        -----
        X | Mutation-3 (GEN-0)
        PROP-4 (1) -> [TRANS-0 (0) -> TRANS-1 (0) -> PROP-2 (0) -> UNIT-0 (0) -> TRANS-2 (0) -> PROP-1 (0)]
        -----
        X | Mutation-4 (GEN-0)
        UNIT-0 (2) -> [TRANS-0 (0) -> TRANS-1 (0) -> PROP-2 (0) -> UNIT-0 (0) -> TRANS-2 (0) -> PROP-1 (0)]
        -----
        X | Mutation-5 (GEN-0)
        PROP-2 (4) -> [TRANS-0 (0) -> TRANS-1 (0) -> PROP-2 (0) -> UNIT-0 (0) -> TRANS-2 (0) -> PROP-1 (0)]
        -----
        X | Mutation-6 (GEN-0)
        TRANS-1 (0) -> [TRANS-0 (0) -> TRANS-1 (0) -> PROP-2 (0) -> UNIT-0 (0) -> TRANS-2 (0) -> PROP-1 (0)]
        -----
        X | Mutation-7 (GEN-0)
        AMOUNT-0 (1) -> [TRANS-0 (0) -> TRANS-1 (0) -> PROP-2 (0) -> UNIT-0 (0) -> TRANS-2 (0) -> PROP-1 (0)]
        -----

~~~

- mutation prefixes need to be longer (-) 
- mutation prefixes are too random. The most decisive command class is a "transform", then a "property", then a "unit". (-)
- number of variations is too big and is the same in all cases (-)
- mutation is the same for all 7 variations (-)


## Nested Evolution?

~~~

eneration 1 (O-XXXXXXX)
------------------------------------------------------------

O | Original (GEN-0)
        [PROP-0 (0) -> UNIT-1 (0) -> PROP-2 (0) -> PROP-0 (0) -> UNIT-1 (0) -> TRANS-2 (1) -> PROP-0 (0) -> UNIT-1 (0)]
        -----
        X | Mutation-1 (GEN-0)
        PROP-2 (2) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----
        X | Mutation-2 (GEN-0)
        AMOUNT-3 (3) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----
        X | Mutation-3 (GEN-0)
        AMOUNT-3 (0) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----
        X | Mutation-4 (GEN-0)
        UNIT-4 (1) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----
        X | Mutation-5 (GEN-0)
        PROP-3 (3) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----
        X | Mutation-6 (GEN-0)
        PROP-0 (3) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----
        X | Mutation-7 (GEN-0)
        UNIT-1 (0) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----

---- VVV EVOLUTION VVV ----

Generation 2 (O-XXXXXXX)
------------------------------------------------------------

O | Original (GEN-1, o-xxxxxxx)
        O | Original (GEN-0)
        [PROP-0 (0) -> UNIT-1 (0) -> PROP-2 (0) -> PROP-0 (0) -> UNIT-1 (0) -> TRANS-2 (1) -> PROP-0 (0) -> UNIT-1 (0)]
        -----
        X | Mutation-1 (GEN-0)
        PROP-2 (2) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----
        X | Mutation-2 (GEN-0)
        AMOUNT-3 (3) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----
        X | Mutation-3 (GEN-0)
        AMOUNT-3 (0) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----
        X | Mutation-4 (GEN-0)
        UNIT-4 (1) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----
        X | Mutation-5 (GEN-0)
        PROP-3 (3) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----
        X | Mutation-6 (GEN-0)
        PROP-0 (3) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----
        X | Mutation-7 (GEN-0)
        UNIT-1 (0) -> [PROP-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (0) -> AMOUNT-0 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0) -> AMOUNT-1 (-3) -> AMOUNT-0 (2) -> AMOUNT-0 (0)]
        -----

        -----
        X | Mutation-1 (GEN-1)
        UNIT-1 (1) -> O | Original (GEN-0)
        [PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-1 (GEN-0)
        PROP-2 (2) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-2 (GEN-0)
         -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-3 (GEN-0)
        AMOUNT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-4 (GEN-0)
        UNIT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-5 (GEN-0)
        PROP-3 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-6 (GEN-0)
        PROP-0 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-7 (GEN-0)
        UNIT-0 (-1) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----

        -----
        X | Mutation-2 (GEN-1)
        UNIT-0 (0) -> O | Original (GEN-0)
        [PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-1 (GEN-0)
        PROP-2 (2) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-2 (GEN-0)
         -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-3 (GEN-0)
        AMOUNT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-4 (GEN-0)
        UNIT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-5 (GEN-0)
        PROP-3 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-6 (GEN-0)
        PROP-0 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-7 (GEN-0)
        UNIT-0 (-1) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----

        -----
        X | Mutation-3 (GEN-1)
        AMOUNT-2 (4) -> O | Original (GEN-0)
        [PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-1 (GEN-0)
        PROP-2 (2) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-2 (GEN-0)
         -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-3 (GEN-0)
        AMOUNT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-4 (GEN-0)
        UNIT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-5 (GEN-0)
        PROP-3 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-6 (GEN-0)
        PROP-0 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-7 (GEN-0)
        UNIT-0 (-1) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----

        -----
        X | Mutation-4 (GEN-1)
        TRANS-2 (4) -> O | Original (GEN-0)
        [PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-1 (GEN-0)
        PROP-2 (2) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-2 (GEN-0)
         -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-3 (GEN-0)
        AMOUNT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-4 (GEN-0)
        UNIT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-5 (GEN-0)
        PROP-3 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-6 (GEN-0)
        PROP-0 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-7 (GEN-0)
        UNIT-0 (-1) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----

        -----
        X | Mutation-5 (GEN-1)
        AMOUNT-3 (2) -> O | Original (GEN-0)
        [PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-1 (GEN-0)
        PROP-2 (2) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-2 (GEN-0)
         -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-3 (GEN-0)
        AMOUNT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-4 (GEN-0)
        UNIT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-5 (GEN-0)
        PROP-3 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-6 (GEN-0)
        PROP-0 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-7 (GEN-0)
        UNIT-0 (-1) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----

        -----
        X | Mutation-6 (GEN-1)
        PROP-1 (0) -> O | Original (GEN-0)
        [PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-1 (GEN-0)
        PROP-2 (2) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-2 (GEN-0)
         -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-3 (GEN-0)
        AMOUNT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-4 (GEN-0)
        UNIT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-5 (GEN-0)
        PROP-3 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-6 (GEN-0)
        PROP-0 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-7 (GEN-0)
        UNIT-0 (-1) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----

        -----
        X | Mutation-7 (GEN-1)
        AMOUNT-4 (1) -> O | Original (GEN-0)
        [PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-4) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-1 (GEN-0)
        PROP-2 (2) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-2 (GEN-0)
         -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-3 (GEN-0)
        AMOUNT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-4 (GEN-0)
        UNIT-3 (0) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-5 (GEN-0)
        PROP-3 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-6 (GEN-0)
        PROP-0 (3) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----
        X | Mutation-7 (GEN-0)
        UNIT-0 (-1) -> [PROP--1 (-1) -> AMOUNT--1 (-1) -> PROP--1 (-1) -> AMOUNT--1 (-1) -> AMOUNT--1 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1) -> AMOUNT-0 (-10) -> AMOUNT--1 (1) -> AMOUNT--1 (-1)]
        -----

        -----

~~~

- Change does not propagate down to the lower levels ( - )
- Change is the same for every branch and sub-branch ( - )


### Conclusions

In general I noticed that the main big problems are a lack of initial variation and a lack of differentiation between branches and subbranches, which is caused by the fact, that every variation is the product of applying the original to itself. I need to introduce some rule to create more variations while still preserving a deterministic behavior. I also have to revisit my input-parsing algorithm to create results that are closer to what the user expects and can comprehend.

[<< Day 16](./day16) [Day 18 >>](./day18)

[Back Home](./)