# DAY 22

## I LIED!

I couldn't help my self and continue and improve the system. First of all it bugged me, that I had no feedback of what was going on. 
So...

## Implemented UI as User-Feedback

I Implemented a sequence viewer, to have a visual aid for the timing and overall composition for the input sequence.
Then I added a generation overview as small ticks at the bottom of the screen.

![Picture 1](./resources/day22/input-visualizer.jpg)

![Picture 1](./resources/day22/Indicator.jpg)


## Refactored graphical composition

The glue system simply didn't work. Because of the way they were arranged glues, were not having the effect I wanted, so I basically rewrote the double recursive graphical translation algorithm, which is more readable and more compact now, somehow... Who would have thought?

~~~
(defn compose-scope 
    "A function that recursively translates entries and moves level down when it encounters lower-level structures"
    [sequence]
    (if (fs/has-sub-seq? sequence)
        (let [copies (fs/count-copies sequence)
              scale (if (> copies 0)
                        (/ 1.0 (* copies 0.4))
                        1.0)]
            (loop [{prefix :pre
                    lower-scope :scope
                    remaining :rest} (fs/split-scopes sequence)
                    scoped-instructions [] ]
                    (let [prefixed-sub-seq (conj (into (conj scoped-instructions '(quil.core/push-matrix))
                                                (into (meta-t/fs-sequence->instructions prefix fs->quil) 
                                                        (conj (into ['(quil.core/push-matrix) (list 'quil.core/scale scale)] 
                                                                (compose-scope (:sequence lower-scope))) 
                                                            '(quil.core/pop-matrix))))
                                                '(quil.core/pop-matrix))]
                        (if remaining
                            (recur (fs/split-scopes remaining) prefixed-sub-seq)
                            (conj prefixed-sub-seq)))))
        (meta-t/fs-sequence->instructions sequence fs->quil)))
~~~

*(This algorithm is also ironically the doom of my existence. Since it applies a double nested recursion I have an algorithm complexity of (O)^O² Or O to the power of O squared, if I had to guess **Facepalm**)*

The Results behave more like the way that I envisioned at the beginning of my project. However they lose some aspects I loved about the previous versions. 

![Picture 1](./resources/day22/result8.PNG)

![Picture 2](./resources/day22/result10.PNG)

![Picture 3](./resources/day22/result23.PNG)

![Picture 4](./resources/day22/result21.PNG)

![Picture 4](./resources/day22/result30.PNG)

### Perfect results

![Picture 3](./resources/day22/result11_PERFECT.PNG)

![Picture 3](./resources/day22/result16_PERFECT.PNG)

![Picture 3](./resources/day22/result20_perfect.PNG)

![Picture 3](./resources/day22/result29.PNG)

## Made a step recorder

I improved the documentation capabilities and made some functions to keep track of the results, grouping them for every result and a picture for each generation step.

![Picture](./resources/day22/capturing-system.PNG)

### Gen 0 (Motif)

![Picture](./resources/day22/0032/gen-0.jpg)

### Gen 1

![Picture](./resources/day22/0032/gen-1.jpg)

### Gen 2

![Picture](./resources/day22/0032/gen-2.jpg)

### Gen 3

![Picture](./resources/day22/0032/gen-3.jpg)

### Gen 4

![Picture](./resources/day22/0032/gen-4.jpg)

### Gen 0 (Motif)

![Picture](./resources/day22/0042/gen-0.jpg)

### Gen 1

![Picture](./resources/day22/0042/gen-1.jpg)

### Gen 2

![Picture](./resources/day22/0042/gen-2.jpg)

### Gen 3

![Picture](./resources/day22/0042/gen-3.jpg)

### Gen 4

![Picture](./resources/day22/0042/gen-4.jpg)

## Made an executable and improved performance

Clojure makes it very easy to export the project as packaged excecutable in form of a ".jar". I had to add a "resources" folder to the executable file's location. Now it can run as a standalone executable. I also noticed, that the whole Sketch runs over the CPU which makes it very slow!
So I tried to change the renderer to OPENGL, but it caused some weird wireframe mode, that ruined the visual quality. So just to try I switched from :p2d back to the default :java2d which increased the performance by a lot. The program feels a lot more responsive and not so sluggish. 
I am not sure what might cause this...

![Picture](./resources/day22/exe.PNG)

## I CAN PROUDLY ANNOUNCE METAMORPHOSIS 2.0.0!!


[<< Day 21](./day21) [Final Thoughts >>](./final)

[Back Home](./)