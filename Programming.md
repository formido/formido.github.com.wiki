##### Principles

* Ignore principles and write code. Perfection is the enemy of the good is not just a trite homily.
* Always economize the feedback loop at the beginning of writing a new feature.
* When creating a tabular interface, start with the view. Find the best data representation that can be immediately transformed by the API of the presentation layer. Next craft a query that gets data from the storage back-end that comes as close as possible to matching what the presentation layer wants. Leave as little necessary to the controller as possible.
* Design the UI to self-verify the correctness of data processing code, or at least provide hints that a bug may be lurking.
* Provide clear UI feedback so the user does not wonder if something has gone wrong. Even if you can't tell how long a process will run, provide fragments of interim calculations at least.
* When exploring data, save the original data and each data transformation step.
* Remember the 80/20 rule. Design the core abstractions of the program and interface in a way that doesn't require a combinatorial explosion of model and UI interactions down the line. Or at least a smaller combinatorial explosion.
* DRY is something you can also prematurely and overly optimize. Often perfectly DRY code is a maze of complex and nested logic, or abstractions strewn across many files, making it unnecessarily harder to grok the essence. Are you sure you need that abstraction? Yes, you might have to change a color code multiple places sometimes...that's OK. There's a lot of different dimensions needing optimization, don't fetishize the wrong ones.
* Get a draft of the final product done as soon as possible: It motivates and clarifies.
* Do test driven development if possible, but be efficient. When prototyping use a handful of high level functional tests. Only move to full coverage if it makes sense given resources and purpose. You don't need full coverage for low ROI projects, short term projects, or testing-the-waters projects. Figure out ways to bake in reliability without full unit testing, like simplicity of code and features and using run time assertions.
* Write the developer docs as you go, this lets you collect reference links for example.
* Write the user docs as you go.
* If changing a bunch of UI or structures in parallel, do it to one part and get good feedback before implementing the remainder. One way to do this is to roll out the feature piecemeal.
* Sometimes, when you think you want to rewrite a system because you don't understand it anymore, just creating good dev docs can help.
* Sometimes, when you think you want to rewrite a system because you don't understand it anymore, starting a new system side-by-side can be illuminating and therapeutic. In some cases, you can write a new API within the older system, borrowing parts that are still useful, and eventually migrate clients to the new API and whittle off the old version.
* When approaching a new problem, be very comfortable exploring the domain from many angles with tons of throw-away code.
* Re-read these principles before starting a tricky problem or if you get stuck.
* Don't worry too much about all the features you're missing. Be happy that the one thing you're doing is done well and can stand on its own. Be happy that the next feature will fit well with the last.
* When doing major design refactors, do an aspirational prototype ala Calypso at WordPress: https://developer.wordpress.com/2015/11/23/the-story-behind-the-new-wordpress-com/
* It's ok to do lots of studies around a feature or project. Don't try to fit everything in your head before the trial and error phase.