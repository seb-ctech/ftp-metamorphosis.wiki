# Final thoughts

### Goals and Expectations

I initially set out to build an Installation that uses the leap motion to generate GLSL 3D Graphics with a "marching ray" algorithm at the base. During the progress of my work however I had to tune down my ambitions and refocus my priorities. While it is not an installation it is still an interactive program, which behaves as expected and generates unique and interesting results. Something that I also highlighted in my paper was, that thanks to the choice of simple / almost elementary graphic algorithms, that the true potential of this system comes really to light! So even-tho I have not accomplished my initial goal, I am very happy where my progress led me to.

### Simple but unique 2D Fractal Aesthetic

The biggest challenge, was to build a graphical translator which arranged and scaled each generation in such a way, to fit it on the canvas. This resulted in a fractal structure, which however felt more organic and less self-similar as with normal recursive algorithms.  

### Inefficient rendering 

One big problem with my project is the render time once the system reaches GEN 3 and upwards. This is due to the translation which implements a head-call recursion within a tail-call recursive loop, which is build by the "(loop [] (recur))" form in clojure. This leads to a highly unefficent complexity time. Additionally even though this translation happens only once every generation, the long function list, that quil has to process each frame raises exponentially aswell, resulting in a huge frame-rate drop. This made it impossible to improve the user experience by adding transition or build-up animations between generations.

## What I learned

However through these challenges I learned a lot of things. The most important one, is what every project teaches you, that the end-result may not always be, what you had envisioned at the beginning, and by adjusting your focus you explore your real intentions. This may often lead to better results than initially planned!

### Clojure and Functional Programming

My biggest take-away was, that I learned the functional programming paradigm and clojure. I sincerely fell in love with functional programming, but particularly how clojure implements it thanks to the LISP influence. It feels natural to compose functions and data-structures and very coherent, which allows for a huge amount of expressiveness when coding. Thanks to quil, which is a processing implementation for clojure, I was able to use familiar concepts in a new context.

### Testing and Deploying

What slowed me down in the beginning, was the right approach how to test the behavior of the system. This showed me once again that a proper unit testing system is indispensable when working on a big project. I will definetly put more thoughts and invest some time in building such a setup with my next project. The same goes for deployment. However here clojure made it really easy with inline compiling thanks to the REPL. I could experiment with functions in the terminal and try out my functions directly without a problem. On the other side the development framework "Leiningen" makes it almost trivial to build and compile a ".jar" executable for a standalone application. 

### Top down vs Bottom up development

I've always been fascinated by different problem solving approaches such as Bottom Up and Top Down and what results either produce. While I consider my self a "Top-Down" thinker, who breaks down the problem in subsystem and so on. I also grew by implementing some features from the bottom up later on. This showed in [DAY 20](./day20), when I had to complement a whole library for handling my own invented data-structure. So reasoning about your concepts by building them from simpler elements is a very strong tool aswell.

### Experimenting and Fiddling with parameters

I've never considered my self someone big with experimental processes. I always try to lay out my ideas and plans as crystal clear as possible. However there were simply too many aspects that had to be fixed by iteratively adjusting and observing the behavior, as we could see on [DAY 16](./day16) and once more again on [DAY 21](./day21). This simply shows me that often trial and error is a more suitable solution to complex problems, than just to plan and analyze them. 

---
## Next Steps

Even though I am happy with my result I wont deny, that there is a lot of improvement to be found. 

### Implementation of more expressive input devices

One element that would enrich the whole experience would be a more abstract and intuitive input device than a "keyboard" like the initially proposed "leap motion". My abstract event listener and input interface however should make it pretty easy to implement future input devices.

### Improvement of the graphics rendering

One region that without a doubt needs optimization is the rendering system. Especially the recursive translation. By improving that I would open the doors to more advanced visual effects, such as animations. However I am also wondering, if this is simply the limitations of processing/quil (which run on the CPU) while switching to Shaders would lift the overhead and transfer it to the GPU. 

### Implementation of more advanced graphical and mutation algorithms

Also "Metamorphosis" can not be considered a real unique piece of "art" without a crystal clear aesthetic defining it. Right now it looks a bit generic, due to the simpler shapes used. One step would be to invent and develop more unique algorithms as a starting point. 

### Publishing as publicly available framework?

The biggest question is, if the further development of the system should aim for an artistic experience in form of an installation or as a real framework as a tool to build upon. For that I would need to refactor some components and create additional abstraction layers, so that people can implement their own system on top of it. I also would need to learn about public repositories such as [clojars](https://clojars.org/) and what requirements they have for a valid module. 

[<< Day 22](./day22) [Final Thoughts >>](./final)

[Back Home](./)