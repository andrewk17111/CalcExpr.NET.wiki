# Overview
This section documents the various expression types available in the library. All expressions implement the `IExpression` interface, providing core functionality for evaluation and string representation.

# Common Interface Methods
All expression types implement these methods from `IExpression`:
- `Evaluate()`: Evaluates the expression using default context
- `Evaluate(ExpressionContext context)`: Evaluates the expression using provided context
- `StepEvaluate()`: Performs one step in the evaluation using default context
- `StepEvaluate(ExpressionContext context)`: Performs one step in the evaluation using provided context
- `ToString()`: Returns string representation using default format
- `ToString(string? format)`: Returns formatted string representation

# Expression Types
Expressions are grouped into the following categories based on similar functionality:
- Collections: Contain one or more child expressions
- Functions: Functions apply predefined calculations based on arguments inputted
- Terminals: Terminals don't evaluate into any other expression
- Operators: Operators apply calculations based on their operands
- Other: Some expression types do not fit into the previous categories