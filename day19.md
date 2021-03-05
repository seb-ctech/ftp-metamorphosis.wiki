# DAY 19

## Refactored higher-order composition to be deterministic but chaotic

I refactored the function that creates the prefix between mutations to arrange the lower-scoped composition into a new shape on a higher-order. 
The algorithm puts a sequence that can vary based on the following sub-sequence. It prioritizes TRANSFORM instruction and adds occasional PROPERTY and UNIT instructions. Some possible prefixes:

~~~
TRANS -> [...]
TRANS -> TRANS -> [...]
TRANS -> TRANS -> PROP -> [...]
TRANS -> UNIT -> TRANS -> [...]
~~~

### Some results

![picture 1](./resources/day19/result1.PNG)

![picture 2](./resources/day19/result5.PNG)

![picture 3](./resources/day19/result7.PNG)

![picture 4](./resources/day19/result8.PNG)

![picture 5](./resources/day19/result9.PNG)

I also noticed, that the system generates a shape even-though it does not receive any input. This was an insightful experience. However not an intended effect

![picture 6](./resources/day19/on_break.PNG)

The following structures makes clear, what is going on. (Pay attention to the empty [] sequences)

~~~
Generation 3 (O-XXX)
------------------------------------------------------------

O | Original (GEN-2, o-xx)
	O | Original (GEN-1, o-x)
	O | Original (GEN-0)
		[]
		-----
		X | Mutation-1 (GEN-0)
		TRANS--1 (2) -> TRANS-1 (-5) -> PROP-0 (2) -> UNIT-4 (2) -> TRANS--1 (3) -> []
		-----

	-----
	X | Mutation-1 (GEN-1)
	TRANS-4 (4) -> PROP-0 (2) -> UNIT-4 (6) -> TRANS-0 (3) -> O | Original (GEN-0)
		[]
		-----
		X | Mutation-1 (GEN-0)
		TRANS--1 (2) -> TRANS-1 (-5) -> PROP-0 (2) -> UNIT-4 (2) -> TRANS--1 (3) -> []
		-----

	-----
	X | Mutation-2 (GEN-1)
	TRANS-4 (3) -> PROP-0 (2) -> UNIT-4 (6) -> TRANS-0 (3) -> O | Original (GEN-0)
		[]
		-----
		X | Mutation-1 (GEN-0)
		TRANS--1 (2) -> TRANS-1 (-5) -> PROP-0 (2) -> UNIT-4 (2) -> TRANS--1 (3) -> []
		-----

	-----

	-----
	X | Mutation-1 (GEN-2)
	TRANS-4 (8) -> PROP-0 (2) -> UNIT-4 (6) -> TRANS-1 (3) -> O | Original (GEN-1, o-x)
	O | Original (GEN-0)
		[]
		-----
		X | Mutation-1 (GEN-0)
		TRANS--1 (2) -> TRANS-1 (-5) -> PROP-0 (2) -> UNIT-4 (2) -> TRANS--1 (3) -> []
		-----

	-----
	X | Mutation-1 (GEN-1)
	TRANS-4 (4) -> PROP-0 (2) -> UNIT-4 (6) -> TRANS-0 (3) -> O | Original (GEN-0)
		[]
		-----
		X | Mutation-1 (GEN-0)
		TRANS--1 (2) -> TRANS-1 (-5) -> PROP-0 (2) -> UNIT-4 (2) -> TRANS--1 (3) -> []
		-----

	-----
	X | Mutation-2 (GEN-1)
	TRANS-4 (3) -> PROP-0 (2) -> UNIT-4 (6) -> TRANS-0 (3) -> O | Original (GEN-0)
		[]
		-----
		X | Mutation-1 (GEN-0)
		TRANS--1 (2) -> TRANS-1 (-5) -> PROP-0 (2) -> UNIT-4 (2) -> TRANS--1 (3) -> []
		-----

	-----

	-----
	X | Mutation-2 (GEN-2)
	TRANS-4 (8) -> PROP-0 (2) -> UNIT-4 (6) -> TRANS-1 (3) -> O | Original (GEN-1, o-x)
	O | Original (GEN-0)
		[]
		-----
		X | Mutation-1 (GEN-0)
		TRANS--1 (2) -> TRANS-1 (-5) -> PROP-0 (2) -> UNIT-4 (2) -> TRANS--1 (3) -> []
		-----

	-----
	X | Mutation-1 (GEN-1)
	TRANS-4 (4) -> PROP-0 (2) -> UNIT-4 (6) -> TRANS-0 (3) -> O | Original (GEN-0)
		[]
		-----
		X | Mutation-1 (GEN-0)
		TRANS--1 (2) -> TRANS-1 (-5) -> PROP-0 (2) -> UNIT-4 (2) -> TRANS--1 (3) -> []
		-----

	-----
	X | Mutation-2 (GEN-1)
	TRANS-4 (3) -> PROP-0 (2) -> UNIT-4 (6) -> TRANS-0 (3) -> O | Original (GEN-0)
		[]
		-----
		X | Mutation-1 (GEN-0)
		TRANS--1 (2) -> TRANS-1 (-5) -> PROP-0 (2) -> UNIT-4 (2) -> TRANS--1 (3) -> []
		-----

	-----

	-----
	X | Mutation-3 (GEN-2)
	TRANS-4 (7) -> PROP-0 (2) -> UNIT-4 (6) -> TRANS-1 (3) -> O | Original (GEN-1, o-x)
	O | Original (GEN-0)
		[]
		-----
		X | Mutation-1 (GEN-0)
		TRANS--1 (2) -> TRANS-1 (-5) -> PROP-0 (2) -> UNIT-4 (2) -> TRANS--1 (3) -> []
		-----

	-----
	X | Mutation-1 (GEN-1)
	TRANS-4 (4) -> PROP-0 (2) -> UNIT-4 (6) -> TRANS-0 (3) -> O | Original (GEN-0)
		[]
		-----
		X | Mutation-1 (GEN-0)
		TRANS--1 (2) -> TRANS-1 (-5) -> PROP-0 (2) -> UNIT-4 (2) -> TRANS--1 (3) -> []
		-----

	-----
	X | Mutation-2 (GEN-1)
	TRANS-4 (3) -> PROP-0 (2) -> UNIT-4 (6) -> TRANS-0 (3) -> O | Original (GEN-0)
		[]
		-----
		X | Mutation-1 (GEN-0)
		TRANS--1 (2) -> TRANS-1 (-5) -> PROP-0 (2) -> UNIT-4 (2) -> TRANS--1 (3) -> []
		-----

	-----

	-----

~~~

The generated result is therefor a byproduct of the higher-order function operating on an initially empty sequence.
I adjusted the algorithm to remove this behavior.

## Gen 3 to Gen 4 observations

To increase the complexity of the composition I increased the max. generation to 4.

### Some results 

![picture 7](./resources/day19/result24.PNG)

![picture 8](./resources/day19/result25.PNG)

![picture 9](./resources/day19/result26.PNG)

However the most interesting results occured on generation 3, where enough negative space balanced the composition well.

![picture 10](./resources/day19/result30.PNG)

![picture 11](./resources/day19/result31.PNG)

![picture 12](./resources/day19/result32.PNG)

While the evolution to generation 4 often resulted in cluttering

![picture 12](./resources/day19/result33_gen5.PNG)

![picture 12](./resources/day19/result34.PNG)

![picture 12](./resources/day19/result37_gen5bad.PNG)

![picture 12](./resources/day19/result22.PNG)


### Conclusion

I am very happy so far with the behavior of the overall system. The results show some points that need improvement.
Keep in mind that the variation through a mutation rate has not been implemented yet! Now I have to rework the basic aesthetics, make some adjustments to the composition behavior to balance the visual impact on a higher generations and add variations that propagate down to the lower scopes. 




[<< Day 18](./day18) [Day 20 >>](./day20)

[Back Home](./)