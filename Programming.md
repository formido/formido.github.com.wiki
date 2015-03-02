##### Principles

0. When creating a tabular interface, start with the view. Find the best data representation that can be immediately transformed by the API of the presentation layer. Next craft a query that gets data from the storage back-end that comes as close as possible to matching what the presentation layer wants. Leave as little necessary to the controller as possible.