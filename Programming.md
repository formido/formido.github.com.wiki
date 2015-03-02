##### Principles

* Always economize the feedback loop at the beginning of writing a new feature.
* When creating a tabular interface, start with the view. Find the best data representation that can be immediately transformed by the API of the presentation layer. Next craft a query that gets data from the storage back-end that comes as close as possible to matching what the presentation layer wants. Leave as little necessary to the controller as possible.
* Design the UI to self-verify the correctness of data processing code, or at least provide hints that a bug may be lurking.
* Provide clear UI feedback so the user does not wonder if something has gone wrong. Even if you can't tell how long a process will run, provide fragments of interim calculations at least.
* When exploring data, save the original data and each data transformation step.
* Remember the 80/20 rule. Design the core abstractions of the program and interface in a way that doesn't require a combinatorial explosion of model and UI interactions down the line. Or at least a smaller combinatorial explosion.
* DRY is something you can also prematurely and overly optimize. Often perfectly dry code is a maze of complex and nested logic, or abstractions strewn across many files, making it unnecessarily harder to grok the essence. Are you sure you need that abstraction?