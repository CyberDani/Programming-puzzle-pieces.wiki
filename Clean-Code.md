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

## 2. Functions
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