Collections contain multiple child expressions in a list. All collection expressions implement the interface `IEnumerableExpression`. The collections provided in this library are `Vector` and `Set`. There is also a `TerminalCollection` wrapper to treat a collection expression as a terminal expression.

## Vector
A vector is an ordered list of expressions, allowing for duplicated values.

### Syntax
The syntax for a vector is a comma separated list of expressions wrapped in open and closing square brackets.

**Examples**: `[1,2,3]` or `[3 + 4, -7, pi, pi]`

### Evaluation
When evaluating a vector, each element within the vector is evaluated from left to right. When evaluating just one step, only the leftmost non-terminal element is evaluated. If all elements within the vector are terminals, then a TerminalCollection containing the resulting vector is returned.

## Set
A set is an unordered list of unique expressions. Expressions are sorted by their hash code.

### Syntax
The syntax for a set is a comma separated list of expressions wrapped in open and closing curly braces.

**Examples**: `{1,2,3}` or `{3 + 4, -7, pi, pi}`

### Evaluation
When evaluating a set, each element within the set is evaluated from left to right. When evaluating just one step, only the leftmost non-terminal element is evaluated. If all elements within the set are terminals, then a TerminalCollection containing the resulting set is returned.