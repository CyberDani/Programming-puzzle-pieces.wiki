## 4. Comments
"_Indeed, comments are, at best, a necessary evil. If our programming languages were expressive enough, or if we had the talent to subtly wield those languages to express our intent, we would not need comments very much - perhaps not at all._"

"_The proper use of comments is to compensate for our failure to express ourselves in code._"

"_The older a comment is, and the farther away it is from the code it describes, the more likely it is to be just plain wrong. The reason is simple. Programmers can't realistically maintain them._"

"_Inaccurate comments are far worse than no comments at all. They delude and mislead._"

### Comments Do Not Make Up for Bad Code

"_We know it's a mess. So we say to ourselves, "Ooh, I'd better comment that!" No! You'd better clean it!_"

"_Rather than spend your time writing the comments that explain the mess you've made, spend it cleaning that mess._"

### Explain Yourself in Code

"_In many cases it's simply a matter of creating a function that says the same thing as the comment you want to write._"

### Good comments

"_the only truly good comment is the comment you found a way not to write._"

### Legal comments

"_Comments like this should not be contracts or legal tomes. Where possible, refer to a standard license or other external document rather than putting all the terms and conditions into the comment._"

### Informative Comments

"_A comment like this can sometimes be useful, but it is better to use the name of the function to convey the information where possible._"

### Explanation of Intent

"_Sometimes a comment goes beyond just useful information about the implementation and provides the intent behind a decision._"

### Clarification

"_In general it is better to find a way to make that argument or return value clear in its own right; but when its part of the standard library, or in code that you cannot alter, then a helpful clarifying comment can be useful._"

"_So before writing comments like this, take care that there is no better way, and then take even more care that they are accurate._"

### Warning of Consequences

"_Sometimes it is useful to warn other programmers about certain consequences._"

"_It will prevent some overly eager programmer [...]_"

### TODO Comments

"_Whatever else a TODO might be, it is not an excuse to leave bad code in the system._"

"_you don't want your code to be littered with TODOs. So scan through them regularly and eliminate the ones you can._"

### Amplification

"_A comment may be used to amplify the importance of something that may otherwise seem inconsequential._"

### Javadocs in Public APIs

"_If you are writing a public API, then you should certainly write good javadocs for it. But keep in mind the rest of the advice in this chapter. Javadocs can be just as misleading, nonlocal, and dishonest as any other kind of comment._"

### Bad Comments

"_Usually they are crutches or excuses for poor code or justification for insufficient decisions, amounting to little more than the programmer talking to himself._"

### Mumbling

"_If you decide to write a comment, then spend the time necessary to make sure it is the best comment you can write._"

"_Any comment that forces you to look in another module for the meaning of that comment has failed to communicate to you and is not worth  the bits it consumes._"

### Redundant Comments

"_Indeed it is less precise than the code and entices the reader to accept that lack of precision in lieu of true understanding._"

### Misleading Comments

[Will cause misunderstandings for programmers when call a function and resulting different behavior than its comment states it would.]

### Mandated Comments

"_It is just plain silly to have a rule that says that every function must have a javadoc [or any other documentation], or every variable must have a comment. Comments like this just clutter up the code, propagate lies, and lend to general confusion and disorganization._"

### Journal Comments

"_Sometimes people add a comment to the start of a module every time they edit it. These comments accumulate as a kind of journal, or log, of every change that has ever been made._"

"_We didn't have source code control systems that did it for us. Nowadays, however, these long journals are just more clutter to obfuscate the module. They should be completely removed._"

### Noise Comments

"_They restate the obvious and provide no new information._"

"_Replace the temptation to create noise with the determination to clean your code. You'll find it makes you a better and happier programmer._"

### Scary Noise

"_Javadocs [and any kind of comments written for a documentation tool] can also be noisy._"

"_They are just redundant noisy comments written out of some misplaced desire to provide documentation. [e.g. copy-paste-edit error]_"

### Don't Use a Comment When You Can Use a Function or a Variable

[Personal recommendation: use comments to explain why that function is in use, when should it be used: answer WHY? instead of WHAT?]

### Position Markers

"_There are rare times when it makes sense to gather certain function together beneath a banner like this. But in general they are clutter that should be eliminated_"

"_use them very sparingly, and only when the benefit is significant. If you overuse banners, they'll fall into the background noise and be ignored._"

### Closing Brace Comments

"_Although this might make sense for long functions with deeply nested structures, it serves only to clutter the kind of small and encapsulated functions that we prefer. So if you find yourself wanting to mark your closing braces, try to shorten your functions instead._"

### Attributions and Bylines

"_Source code control systems are very good at remembering who added what, when. There is no need to pollute the code with little bylines._"

### Commented-Out Code

"_Few practices are as odious as commenting-out code. Don't do this!_"

"_Others who see that commented-out code won't have the courage to delete it._"

### HTML Comments

"_It makes the comments hard to read in the one place where they should be easy to read- the editor/IDE. If comments are going to be extracted by some tool (like Javadoc) to appear in a Web page, then it should be the responsibility of that tool, and not the programmer, to adorn the comments with appropriate HTML._"

### Nonlocal Information

"_If you must write a comment, then make sure it describes the code it appears near. Don't offer systemwide information in the context of a local comment._"

### Too Much Information

"_Don't put interesting historical discussions or irrelevant descriptions of details into your comments._"

### Inobvious Connection

"_The connection between a comment and the code it describes should be obvious._"

"_The purpose of a comment is to explain code that does not explain itself. It is a pity when a comment needs its own explanation._"

### Function Headers

"_Short functions don't need much description. A well-chosen name for a small function that does one thing is usually better than a comment header._"

### Javadocs in Nonpublic Code

"_As useful as javadocs are for public APIs, they are anathema to code that is not intended for public consumption._"