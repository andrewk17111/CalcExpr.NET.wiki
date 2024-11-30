Functions are used to provide predetermined calculations under an alias. This library supports functions defined in C# and .NET along with functions assigned in an expression. All functions extend the `Function` abstract class.

## Properties
- `Parameters`: An array of parameters from the function
- `IsElementwise`: True if the function is supposed to apply to each element of a collection instead of the entire collection

### Evaluation
Functions as an expression do not evaluate to another expression. When called the function is used to perform its predefined calculation using the arguments provided in the function call.

## NativeFunction
A native function is used to call a function defined in C# from an expression. Native functions have to have a `NativeFunctionAttribute`, have all parameters be a type that implements `IExpression`, is a compatible type (such as ints, doubles, bools, etc), or is `ExpressionContext`, and return an `IExpression` or compatible type. Additional attributes can be used to provide transformations or conditions to native function parameters.

### Properties
- `Body`: The C# function used
- `RequiresContext`: True if one or more of the parameters

### Syntax
Native functions cannot be parsed.

## LambdaFunction
A lambda function is a function assigned as an expression. A lambda function consists of parameters and a body. Variables in the body of a lambda function are pulled from the arguments for any variable name that matches a parameter, and then from the outer expression context for any variables that do not match a parameter.

### Properties
- `Body`: The expression used to perform the calculation

### Syntax
The syntax for a lambda function is a list of comma separated parameters surrounded by parentheses (parentheses optional with a single parameter) followed by an equal sign and greater than sign (`=>`) followed by an expression.

**Examples**: `x => x + 1`, `() => 4`, `[IsNumber] num => num * 3`, or `([IsNumber]x, [NotUndefined] y) => (((x - 0)^2)+((y)^2)) ^ (1/2)`

## FunctionCall
A function call is used to apply a function to a list of parameters.

### Properties
- `Name`: The name of the function being called
- `Arguments`: An array of provided arguments

### Syntax
The syntax for a function call is the name of the function, followed by an open parenthesis and then a comma separated list of expressions, followed by a closing parenthesis.

**Examples**: `dist(1, 3, 5, 8)`, `f(x)`, `max([1, 2, 3, 4, pi, 0, e])`