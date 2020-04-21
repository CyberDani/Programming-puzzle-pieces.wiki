## 13. Concurrency

> Objects are abstractions of processing. Threads are abstractions of schedule.

-- James O. Coplien

### Why Concurrency

"_Concurrency is a decoupling strategy. It helps us decouple what gets done from when it gets done._"

"_From a structural point of view the application looks like many little collaborating computers rather than one big main loop. This can make the system easier to understand and offers some powerful ways to separate concerns._"

"_But structure is not the only motive for adopting concurrency. Some systems have time and throughput constraints that require hand-coded concurrent solutions._"

### Myths and Misconceptions

* "_Concurrency always improves performance._
* _Design does not change when writing concurrent programs._
* _Understanding concurrency issues is not important when working with a container such as Web or EJB container._"

"_Here are a few more balanced sound bites regarding writing concurrent software:_
* _Concurrency incurs som overhead, both in performance as well as writing additional code._
* _Correct concurrency is complex, even for simple problems._
* _Concurrency bugs aren't usually repeatable, so they are often ignored as one-offs instead of the true defects they are._
* _Concurrency often requires a fundamental change in design strategy._"

### Challenges

"_there are many possible paths that the two threads can take [...], and some of those paths generate incorrect results._"

"_Of course most of those paths generate valid results. The problem is that some of them don't._"

### Single Responsibility Principle

* "_Concurrency-related code has its own life cycle of development, change and tuning._
* _Concurrency-related code has its own challenges [...]_
* _The number of ways in which miswritten concurrency-based code can fail makes it challenging enough [...]_"

"_**Recommendation:** Keep your concurrency-related code separate from other code_"

### Corollary: Limit the Scope of Data

"_two threads modifying the same field of a shared object can interfere with each other, causing unexpected behavior._"

"_**Recommendation:** Take data encapsulation to heart; severely limit the access of any data that may be shared._"

### Corollary: Use Copies of Data

"_A good way to avoid shared data is to avoid sharing the data in the first place. In some situations it is possible to copy objects and treat them as read-only. In other cases it might be possible to copy objects, collect results from multiple threads in these copies and then merge the results in a single thread._"

### Corollary: Threads Should Be as Independent as Possible

"_Consider writing your threaded code such that each thread exists in its own world, sharing no data with any other thread._"

"_**Recommendation:** Attempt to partition data into independent subsets that can be operated on by independent threads, possibly in different processors._"