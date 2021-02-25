# DAY 15

## Event-Listener

I implemented an asynchronous Event-Listener.
For that I had to learn some asynchronous mechanisms in clojure. I opted for a "future" which is a separate Thread that can be stored into a variable and used a timeout as a timer. The main challenge was to design my own event-listener while using quil input-events to process the event, all-the-while keeping it general and abstract. 

~~~
(defn listen-for-event [state]
    (let [state (if (:done? state) 
                    (assoc state :done? false) 
                    state)]
        (if (:triggered? state)
            (let [state (assoc state :triggered? false :recording? true)]
                (println "Triggered!")
                (assoc state :event-recorder (in/record-input) :input-sequence []))
            (if (:event-recorder state)
                (if (realized? (:event-recorder state))
                    (dissoc 
                        (assoc state 
                            :done? true 
                            :recording? false 
                            :input-sequence (process-input-sequence (:input-sequence state))) 
                        :event-recorder)
                    (in/basic-keyboard state))
                state))))
~~~

The listener waits until it gets triggered. When it gets triggered it starts a new event-recorder.
While the recorder is running input is detected and added up over time to a sequence. When finished a single "done" gets set to true to signal the exact point in time, when a new input can be processed and the system restarted.

The only input-specific function that gets called is "basic-keyboard".

## Keyboard Input Processing

Yet another Problem that had to be solved, was the fact, that the currently pressed key would only be detected when pressed, but not released.
So instead I used two variables "key-pressed" and "key-released". When a key was pressed the duration of that signal get's added up until the same key was released. Then the sequence would continue with a "break". 

~~~
(defn basic-keyboard [state]
    (let [pressed (get-in state [:key-pressed :key])
          released (get-in state [:key-released :key])
          signal (key/process-key pressed released)
          old-sequence (:input-sequence state)
          length (count old-sequence)
          sequence (if (= (count old-sequence) 0)
                       (conj old-sequence {:signal signal :duration 1})
                       (if (= (:signal (last old-sequence)) signal)
                           (update-in old-sequence [(dec length) :duration] inc)
                           (conj old-sequence {:signal signal :duration 1})))]
        (assoc state 
               :input-sequence sequence
               :key-pressed (if (= signal :break) nil (:key-pressed state))
               :key-released nil
               )))
~~~

~~~
(defn process-key [pressed released]
    (if (or (= pressed released) (nil? pressed))
        :break
        (case pressed
            :q :A
            :w :B
            :e :C
            :r :D
            :t :E
            :break)))
~~~
~~~
(defn key-pressed [state key]
    (assoc state 
        :triggered? (not (:recording? state)) 
        :key-pressed key))
~~~
~~~
(defn key-released [state key]
    (if (:recording? state)
        (assoc state :key-released key)
        state))
~~~

## Metamorphosis 1.0.0

With these changes in place I now finished the whole architecture. A very early 1.0.0. 
The algorithm are still very simple and relatively arbitrary and the translation units have the bare minimum instructions for a simple use case.

### Next Steps

In the next steps I will tweak and improve algorithms and instructions to improve the aesthetic quality and user experience

[<< Day 14](./day14) [Day 16 >>](./day16)

[Back Home](./)