Terminals are expressions that do not evaluate to another expression. All terminals implement the `Terminal` abstract class. The terminals provided in this library are `Infinity`, `Logical`, `Number`, `Undefined`.

### Conversions
Numeric values such as `long`, `int`, `short`, `sbyte`, `ulong`, `uint`, `ushort`, and `byte` can be cast to a `Terminal`. If the value is a number, the result with be a `Number`. If the value is `NaN`, then `Undefined` will be returned. If the value is positive infinity or negative infinity, then an 'Infinity' will be returned.

## Infinity
Infinity represents non-finite values. Infinity supports both positive infinity and negative infinity.

### Properties
- `Identifier`: The string value of the infinity
- `IsPositive`: True if the infinity is positive
- `IsNegative`: True if the infinity is negative

### Syntax
The syntax for infinity is the word 'infinity', 'inf', or the infinity symbol ('∞'). Negative infinity cannot be parsed and is instead calculated by evaluating the negative operator with positive infinity.

## Logical
Logical represents a true or false value.

### Properties
- `Value`: The value of the logical

### Syntax
The syntax for logical are the words 'true' or 'false'.

### Conversions
A `bool` or an `int` can be cast to a logical. For an int, a `0` converts to `false` while any other number converts to `true`. A logical can also be cast to a bool.

## Number
Numbers represent standard numeric literal values. Positive and negative floating point values are supported. The value of the number is stored as a `double`.

### Properties
- `Value`: The `double` value of the number
- `IsInteger`: True if the value is an integer
- `IsEven`: True if the value is even
- `IsOdd`: True if the value is odd
- `IsPositive`: True if the value is greater than 0
- `IsNegative`: True if the value is less than 0

### Syntax
The syntax for a number is one or more numeric digits optionally followed by a decimal point and more numeric digits. A number can start or end with a decimal point.

**Examples**: `1`, `1.23`, `.043`, or `456.`

## Undefined
Undefined represents unknown values. If the behavior of a calculation is not provided, it will usually produce an undefined value.

### Properties
- `Identifier`: The string value of the undefined

### Syntax
The syntax for undefined are the words 'undefined' or 'dne'.