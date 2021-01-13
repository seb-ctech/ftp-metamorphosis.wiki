# Day 6

## Implemented High-Level Architecture

Today I implemented the High-Level architecture from [Day 3](./day3).
I devided the program in three modules. 

`(defn -main [& args]
  (let [setup (if (nil? args) 
                gsys/setup-sketch
                #(assoc (gsys/setup-sketch) :mode (first args)))]
    (gsys/start-visualization resolution setup metamorph-loop)))`

### Main Loop

The Main loop "metamorph-loop" handles the overall flow each frame. It speaks to the input module and if no new input is passed it developes the visualization by passing the program state to the l-system module.

`(defn metamorph-loop
  [state]
    (let [event (listen-for-event)
          restart? (:new-input? event)
          new-input (:input event)]
      (if restart?
        (assoc state :theorem (first-generation new-input))
        (if (contains? state :theorem)
          (do
            (println (:theorem state))
            (assoc state :theorem (evolve-next-generation (:theorem state))))
          state))))`

### Graphics Module 

We have the graphics module, which is also the main application framework. It starts a quil (processing applet) and binds a setup and update function ("metamorph-loop") from the higher level to it. It takes the abstract data-structure for the meta-algorithm and either builds and executes quil-instructions or if set by the command line arguments uses the glsl-parser to produce a .frag file and rendering it with a quil-shader.

`;renders the state that was updated
(defn draw-sketch [state]
    (if (= (:mode state) :glsl)
        (render-shader (:shader state))
        (if (contains? state :theorem)
            (render-generation (:theorem state))
            (q/background 0))))

; Programmatic creation of a quil sketch
(defn start-visualization 
    [size setup update-loop]
        (q/sketch 
            :size size 
            :display 2
            :features [:keep-on-top]
            :renderer :p2d
            :setup setup
            :update update-loop
            :draw draw-test-motif
            :middleware [m/fun-mode]))`

### L-System Module

This is the system that implements the meta-algorithmic evolution process. For now it implements a basic Dictionary and a random "axiom" builder for testing purposes

## Event Listener

This will implement an event-listening and input processing system that serves as abstract interface between whatever input-system I later implement and the rest of the program. Currently it contains a random input builder and record input functions that uses threading for a timer functionality.

[<< Day 5](./day5) [Day 7 >>](./day7) 

[Back Home](./)