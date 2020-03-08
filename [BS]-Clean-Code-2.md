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