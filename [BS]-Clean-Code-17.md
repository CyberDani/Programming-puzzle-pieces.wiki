## 17. Smells and Heuristics

### Comments
#### C1: Inappropriate Information

"_It is inappropriate for a comment to hold information better held in a different kind of system such as your source code control system, your issue tracking system, or any other record-keeping system._"

"_Comments should be reserved for technical notes about the code and design._"

#### C2: Obsolete Comment

"_A comment that has gotten old, irrelevant, and incorrect is obsolete. Comments get old quickly. It is best not to write a comment that will become obsolete._"

#### C3: Redundant Comment

"_A comment is redundant if it describes something that adequately describes itself._"

"_Comments should say things that the code cannot say for itself._"

#### C4: Poorly Written Comment

"_If you are going to write a comment, take the time to make sure it is the best comment you can write. [...] Don't ramble. Don't state the obvious. Be brief._"

#### C5: Commented-Out Code

"_Who knows how old it is? Who knows whether or not it's meaningful? Yet no one will delete it, because everyone assumes someone else needs it or has plans for it. That code sits there and rots, getting less and less relevant with every passing day._"

"_It pollutes the modules that contain it and distracts the people who try to read it. Commented-out code is an abomination. When you see commented-out code, delete it! Don't worry, the source code control system still remembers it._"

### Environment
#### E1: Building Requires More Than One Step

"_Building a project should be a single trivial operation._"

"_You should be able to check out the system with one simple command and then issue one other simple command to build it._"

#### E2: Tests Require More Than One Step

"_You should be able to run all the unit tests with just one command._"

"_Being able to run all the tests is so fundamental and so important that it should be quick, easy, and obvious to do._"

### Functions
#### F1: Too Many Arguments

"_No argument is best, followed by one, two, and three._"

#### F2: Output Arguments

"_Output arguments are counterintuitive. Readers expect arguments to be inputs, not outputs. If your function must change the state of something, have it change the state of the object it is called on._"

#### F3: Flag Arguments

"_Boolean arguments loudly declare that the function does more than one thing. They are confusing and should be eliminated._"

#### F4: Dead Function

"_Methods that are never called should be discarded. Keeping dead code around is wasteful. Don't be afraid to delete the function. Remember, your source code control system still remembers it._"

### General
#### G1: Multiple Languages in One Source File

"_For example, a Java source file might contain snippets of XML, HTML, YAML, JavaDoc, English, JavaScript, and so on. [...] This is confusing at best and carelessly sloppy at worst._"

"_The ideal is for a source file to contain one, and only one, language. [...] we should take pains to minimize both the number and extent of extra languages in our source files._"

#### G2: Obvious Behavior is Unimplemented

"_Following "The Principle of Least Surprise", any function or class should implement the behaviors that another programmer could reasonably expect._"

"_When an obvious behavior is not implemented, readers and users of the code can no longer depend on their intuition about function names. They lose their trust in the original author and must fall back on reading the details of the code._"

#### G3: Incorrect Behavior at the Boundaries

"_Don't rely on your intuition. Look for every boundary condition and write a test for it._"

#### G4: Overridden Safeties

"_Chernobyl melted down because the plant manager overrode each of the safety mechanisms one by one._"

"_Turning off certain compiler warnings (or all warnings!) may help you get the build to succeed, but at the risk of endless debugging sessions. Turning off failing tests and telling yourself you'll get them to pass later is as bad as pretending your credit cards are free money._"

#### G5: Duplication

"_Virtually every author who writes about software design mentions this rule. Dave Thomas and Andy Hunt called it the DRY principle (Don't Repeat Yourself). Kent Beck made it one of the core principles of Extreme Programming and called it: "Once, and only once". Ron Jeffries ranks this rule second, just below getting all the tests to pass._"

"_Every time you see a duplication in the code, it represents a missed opportunity for abstraction. [...] Find and eliminate duplication wherever you can._"

#### G6: Code at Wrong Level of Abstraction

"_We want all the lower level concepts to be in the derivatives and all the higher level concepts to be in the base class._"

"_This rule also pertains to source files, components, and modules. Good software design requires that we separate concepts at different levels and place them in different containers._"

"_The point is that you cannot lie or fake your way out of a misplaced abstraction. Isolating abstractions is one of the hardest things that software developers do, and there is no quick fix when you get it wrong._"

#### G7: Base Classes Depending on Their Derivatives

"_The most common reason for partitioning concepts into base and derivative classes is so that the higher level base class concepts can be independent of the lower level derivative class concepts. Therefore, when we see base classes mentioning the names of their derivatives, we suspect a problem. In general, base classes should know nothing about their derivatives._"

#### G8: Too Much Information

"_Well defined modules have very small interfaces that allow you to do a lot with a little. Poorly defined modules have wide and deep interfaces that force you too use many different gestures to get simple things done. A well-defined interface does not offer very many functions to depend upon, so coupling is low. A poorly defined interface provides lots of functions that you must call, so coupling is high._"

"_Hide your data. Hide your utility functions. Hide your constants and your temporaries. [...] Concentrate on keeping interfaces very tight and very small. Help keep coupling low by limiting information._"

#### G9: Dead Code

"_Dead code is code that isn't executed._"

"_The problem with dead code is that after awhile it starts to smell. The older it is, the stronger and sourer the odor becomes._"

"_When you find dead code, do the right thing. Give it a decent burial. Delete it from the system._"

#### G10: Vertical Separation

