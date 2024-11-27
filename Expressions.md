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