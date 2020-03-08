## 3. Functions
### Small

"_The first rule of functions is that they should be small. The second rule of functions is that they should be smaller than that._"

"_In the eighties we used to say that a function should be no bigger than a screen-full. [...] when VT100 screens were 24 lines by 80 columns [..]_"

"_Functions should hardly ever be 20 lines long._"

### Blocks and Indenting

"_[..] blocks within if statements, else statements, while statements, and so on should be one line long. Probably that line should be a function call. Not only does this keep the enclosing function small, but it also adds documentary value because the function called within the block can have a nicely descriptive name._"

"_Therefore, the indent level of a function should not be greater than on or two._"

### Do One Thing

"_FUNCTIONS SHOULD DO ONE THING. THEY SHOULD DO IT WELL. THEY SHOULD DO IT ONLY._"

"_[...] steps of the function are one level of abstraction below the stated name of the function._"

"_After all, the reason we write functions is to decompose a larger concept (in other words, the name of the function) into a set of steps at the next level of abstraction._"

"_So, another way to know that a function is doing more than \"one thing\" is if you can extract another function from it with a name that is not merely a restatement of its implementation._"

### Sections within Functions

"_Functions that do one thing cannot be reasonably divided into sections._"

### One Level of Abstraction per Function

"_In order to make sure our functions are doing \"one thing\", we need to make sure that the statements within our functions are all at the same level of abstraction._"

### Reading Code from Top to Bottom: The Stepdown Rule

"_We want the code to read like a top-down narrative. We want every function to be followed by those at the next level of abstraction so that we can read the program, descending one level of abstraction at a time as we read down the list of functions. I call this The Stepdown Rule._"

"_Making the code read like a top-down set of TO paragraphs is an effective technique for keeping the abstraction level consistent._"

### Switch Statements

"_By their nature, switch statements always do N things. [And, of course, if/else chains as well]_"

"_[...] we can make sure that each switch statement is buried in a low-level class and is never repeated._"

"_There are several problems [...] First, it's large [...], it will grow. Second, it very clearly does more than one thing. Third, it violates the Single Responsibility Principle (SRP) [...] But most the worst problem with this function is that that there are an unlimited number of other functions that will have the same structure._"

### Use Descriptive Names

"_The smaller and more focused a function is, the easier it is to choose a descriptive name._"

"_Don't be afraid to make a name long. A long descriptive name is better than a short enigmatic name. A long descriptive name is better than a long descriptive comment._"

"_Choosing descriptive names will clarify the design of the module in your mind and help you to improve it. It is not at all uncommon that hunting for a good name results in a favorable restructuring of the code._"

"_Be consistent in your names. Use the same phrases, nouns, and verbs in the function names you choose for your modules._"

### Function Arguments

"_The ideal number of arguments for a function is zero (niladic). [...] More than three (polyadic) requires very special justification - and then shouldn't be used anyway._"

"_Arguments are even harder from a testing point of view._"

### Common Monadic Forms

"_There are two very common reasons to pass a single argument into a function. You may asking a question about that argument [...] Or You may be operating on that argument, transforming it into something else and returning it._"

"_These two uses are what readers expect when they see a function. You should choose names that make the distinction clear, and always use the two forms in a consistent context._"

### Flag Arguments

"_Flag arguments are ugly. Passing a boolean into a function is a truly terrible practice._"

"_[...] this function does more than one thing. It does one thing if the flag is true and another if the flag is false._"

### Dyadic Functions

"_The parts we ignore are where the bugs will hide._" :green_heart:

"_There are times, of course, where two arguments are appropriate. [...] [for example] ordered components of a single value!_"

"_Dyads aren't evil, and you will certainly have to write them. However, you should be aware that they come at a cost and should take advantage of what mechanisms may be available to you to convert them into monads._"

### Triads

"_The issues of ordering, pausing, and ignoring are more than doubled. I suggest you think very carefully before creating a triad._"

### Argument Objects

"_When a function seems to need more than two or three arguments, it is likely that some of those arguments ought to be wrapped into a class of their own. [Data Transfer Object Design Pattern]_"

### Argument Lists

"_If the variable arguments [in a variable number of arguments] are all treated identically, [...] then they are equivalent to a single argument [...]_"

"_Functions that take variable arguments can be monads, dyads, or even triads. But it would be a mistake to give them more arguments than that._"

### Verbs and Keywords

"_In the case of a monad, the function and argument should form a very nice verb/noun pair. For example, write(name) is very evocative. An even better name might be writeField(name) [...]_"

"_Using this form we encode the names of the arguments into the function name. [...] This strongly mitigates the problem of having to remember the ordering of the arguments._"

### Have No Side Effects

"_Side effects are lies. Your function promises to do one thing, but it also does other hidden things._"

"_Temporal couplings are confusing, especially when hidden as a side effect. If you must have a temporal coupling, you should make it clear in the name of the function._"

### Output Arguments

"_Anything that forces you to check the function signature is equivalent to a double-take. It's a cognitive break and should be avoided._"

"_In general output arguments should be avoided. If your function must change the state of something, have it change of its owning object._"

### Command Query Separation

"_Functions should either do something or answer something, but not both. [...] Doing both often leads to confusion._"

"_The real solution is to separate the command from the query so that the ambiguity cannot occur._"

### Prefer Exceptions to Returning Error Codes

"_[...] [error codes] does lead to deeply nested structures. When you return an error code, you create the problem that the caller must deal with the error immediately._"

"_On the other hand, if you use exceptions instead of returned error codes, then the error processing code can be separated from the happy path code and can be simplified._"

### Extract Try/Catch Blocks

"_They confuse the structure of the code and mix error processing with normal processing. So it is better to extract the bodies of the try and catch blocks out into functions of their own._"

### Error Handling is One Thing

"_Functions should do one thing. Error handling is one thing. Thus, a function that handles errors should do nothing else._"

### The Error.java Dependency Magnet

"_Returning error codes usually implies that there is some class or enum in which all the error codes are defined. [...] Classes like this are a dependency magnet; many other classes must import and use them. Thus, when the Error enum changes, all those classes need to be recompiled and redeployed._"

"_When you use exceptions rather than error codes, then new exceptions are derivatives of the exception class. They can be added without forcing any recompilation or redeployment._"

### Don't Repeat Yourself

"_Duplication may be the root of all evil in software._"

"_It would appear that since the invention of the subroutine, innovations in software development have been an ongoing attempt to eliminate duplication from our source code._"

### Structured Programming

"_Dijkstra said that every function, and every block within a function, should have one entry and one exit. [...] those rules serve little [not significant] benefit when functions are very small._"

"_[...] occasional multiple return, break, or continue statements does no harm and can sometimes even be more expressive than the single-entry, single-exit rule._"

"_[...] goto [...] should be avoided._"

### How Do You Write Functions Like This?

"_The first draft might be clumsy and disorganized, so you wordsmith it and restructure it and refine it until it reads the way you want it to read._"

"_So then I massage and refine that code, splitting out functions, changing names, eliminating duplication. I shrink the methods and reorder them. Sometimes I break out whole classes, all the while keeping the tests passing._"