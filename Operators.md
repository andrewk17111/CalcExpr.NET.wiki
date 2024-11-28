An operator uses a symbol to apply an operation on one or more operands. Assignment and binary operators take two operands while prefix and postfix operators take only a single operand.

### Evaluation
The operator applies an operation to the operand(s) based on the operator.

## PrefixOperator
A prefix operator is a symbol before an expression. The standard prefix operators are positive (`+`), negative (`-`), not (`~` or `¬`), subfactorial (`!`), pre-decrement (`--`), and pre-increment (`++`). An expression can define its behavior with a prefix operator by implementing `IPrefixOperable`.

### Properties
- `Identifier`: The symbol for the operator
- `Inside`: The expression to operate on

### Syntax
The syntax for a prefix operator is the symbol of the operator followed by an expression.

**Examples**: `-3`, `~true`, or `--x`

## PostfixOperable
A postfix operator is a symbol after an expression. The standard postfix operators are factorial (`!`), percent (`%`), double factorial (`!!`), primorial (`#`), post-decrement (`--`), and post-increment (`++`). An expression can define its behavior with a postfix operator by implementing `IPostfixOperable`.

### Properties
- `Identifier`: The symbol for the operator
- `Inside`: The expression to operate on

### Syntax
The syntax for a postfix operator is an expression followed by the symbol of the operator.

**Examples**: `5%`, `(6-3)!!`, or `num++`

## BinaryOperator
A binary operator is a symbol between two expressions. The standard binary operators are addition (`+`), subtraction (`-`), multiplication (`*` or `×`), division (`/` or `÷`), exponent (`^`), Euclidean modulus (`%`), truncated modulus (`%%`), integer division (`//`), and (`&&` or `∧`), or (`||` or `∨`), xor (`⊕`), is equal (`=`), not equal (`!=`, `≠`, or `<>`), less than (`<`), less than or equal (`<=` or `≤`), greater than (`>`), and greater than or equal (`>=` or `≥`). An expression can define its behavior with a binary operator by implementing `IBinaryOperator`.

### Properties
- `Identifier`: The symbol for the operator
- `Left`: The expression to the left of the operator
- `Right`: The expression to the right of the operator

### Syntax
The syntax for a binary operator is an expression followed by the symbol of the operator followed by another expression.

**Examples**: `3+4`, `4 % 7`, `5 < 7`, `4 - 83 * -2`, or `4 <> 5⊕3 // 32`

## AssignmentOperator
An assignment operator is a special type of binary operator whose left operand has to be a variable. It assigns the value of the right operand to the variable on the left.

### Properties
- `AssignedVariable`: The variable being assigned to
- `Value`: The value to assign to the variable

### Syntax
The syntax for an assignment operator is a variable name followed by an equal sign followed by an expression.

**Examples**: `x=3` or `sum = 3 + 4`