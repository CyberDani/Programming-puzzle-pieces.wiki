## 1. Highlighted quotes from the first pages

"_Making your code readable is as important as making it executable._"

"_Neither architecture nor clean code insist on perfection, only honesty and doing the best we can. To err is human; to forgive, divine._"

"_Learning to write clean code is hard work. It requires more than just the knowledge of principles and patterns. You must swear over it. You must practice it yourself, and watch yourself fail. You must watch others practice it and fail._"

"_Most managers want good code, even when they are obsessing about the schedule. They may defend the schedule and requirements with passion; but that's their job. It's your job to defend the code with equal passion._"

"_The only way to make the deadline - the only way to go fast - is to keep the code as clean as possible at all times._"

"_The bad news is that writing clean code is a lot like painting a picture. Most of us know when a picture is painted well or badly. But being able to recognize good art from bad does not mean that we know how to paint. So too being able to recognize clean code from dirty does not mean that we know how to write clean code!_"

"_Bad code tempts the mess to grow!_"

"_Clean code is focused. Each function, each class, each module exposes a single-minded attitude that remains entirely undistracted, and unpolluted, by the surrounding details._"

"_Like a good novel, clean code should clearly expose the tensions in the problem to be solved. It should build those tensions to a climax and then give the reader that "Aha! Of course!" as the issues and tensions are resolved in the revelation of an obvious solution._"

"_Code, without tests, is not clean. No matter how elegant it is, no matter how readable and accessible, if it hath not tests, it be unclean._"

"_Clean code is code that has been taken care of. Someone has taken the time to keep it simple and orderly. They have paid appropriate attention to details. They have cared._"

"_Reduced duplication, high expressiveness, and early building of simple abstractions. That's what makes clean code for me._"

"_It is not the language that makes programs appear simple. It is the programmer that make the language appear simple!_"

"_Indeed, the ratio of time spent reading vs. writing is well over 10:1. We are constantly reading old code as part of the effort to write new code._"

___

## 2. Meaningful Names
### Use Intention-Revealing Names

"_Choosing good names takes time but saves more than it takes._"

"_The name of a variable, function, or class, should answer all the big questions. It should tell you why it exists, what it does, and how it is used. If a name requires a comment, then the name does not reveal its intent._"

### Avoid Disinformation

"_Programmers must avoid leaving false clues that obscure the meaning of code._"

"_Even if you are encoding a hypotenuse and hp looks like a good abbreviation, it could be disinformative._"

"_Beware of using names which vary in small ways._"

### Make Meaningful Distinctions

"_If name must be different, then they should also mean something different._"

"_Number-series naming (a1, a2, .. aN) [...] are not disinformative - they are noninformtive; they provide no clue to the author's intention._"

"_Noise words are another meaningless distinction._" (e.g. ProductInfo and ProductData are noise words)

### Use Pronounceable Names

"_It would be a shame not to take advantage of that huge portion of our brains that has evolved to deal with spoken language._"

"_If you can't pronounce it, you can't discuss it without sounding like an idiot._"

### Use Searchable Names

"_Single-letter names and numeric constants have a particular problem in that they are not easy to locate across a body of text. One might easily grep for MAX\_CLASSES\_PER\_STUDENT, but the number 7 could be more troublesome._"

"My personal preference is that single-letter names can ONLY be used as local variables inside short methods. The length of a name should correspond to the size of its scope."

### Avoid Encodings

"_Encoding type or scope information into names simply adds an extra burden of deciphering._"

"_It is an unnecessary mental burden when trying to solve a problem._"

### Member Prefixes

"_You also don't need to prefix member variables with m&#95; anymore. Your classes and functions should be small enough that you don't need them. And you should be using an editing environment that highlights or colorizes members to make them distinct._"

"_The more we read the code, the less we see the prefixes. Eventually the prefixes become unseen clutter and a marker of older code._"

### Interfaces and Implementations

"_The preceding I, so common in today's legacy wads, is a distraction. Calling it ShapeFactoryImp, or even the hideous CShapeFactory, is preferable to encoding the interface._"

### Avoid Mental Mapping

"_Readers shouldn't have to mentally translate your names into other names they already know._"

"_Certainly a loop counter may be named i or j or k (though never l) if its scope is very small and no other names can conflict with it. This is because those single-letter names for loop counters are traditional._"

"_[...] the professional understands that clarity is king._"

### Class Names

"_Classes and objects should have noun or noun phrase names [...]_"

"_A class name should not be a verb._"

### Method Names

"_Methods should have verb or verb phrase names [...]_"

"_Accessors, mutators and predicates should be named for their value and prefixed with get, set, and is [...]_"

"_When constructors are overloaded, use static factory methods with names that describe the arguments._"

### Don't Be Cute

"_Choose clarity over entertainment value._"

"_Say what you mean. Mean what you say._"

### Pick One Word per Concept

"_Pick one word for one abstract concept and stick with it._"

"_[...] it's confusing to have a controller and a manager and a driver in the same code base._"

"_A consistent lexicon is a great boon to the programmers who must use your code._"

### Don't Pun

"_Avoid using the same word for two purposes._"

"_We want our code to be a quick skim, not an intense study._"

### Use Solution Domain Names

"_Remember that the people who read your code will be programmers. So go ahead and use computer science terms, algorithm names, pattern names, math terms, and so forth._"

"_There are lots of very technical things that programmers have to do. Choosing technical names for those things is usually the most appropriate course._"

### Use Problem Domain Names

"_When there is no "programmer-eese" for what you're doing, use the name from the problem domain._"

### Add Meaningful Context

"_There are a few names which are meaningful in and of themselves - most are not. Instead, you need to place names in context for your reader by enclosing them in well-named classes, functions, or namespaces._"

### Don't Add Gratuitous Context

"_Shorter names are generally better than longer ones, so long as they are clear. Add no more context to a name than is necessary._"

___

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