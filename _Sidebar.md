- [Home](https://github.com/andrewk17111/CalcExpr.NET/wiki)
- [Expressions](https://github.com/andrewk17111/CalcExpr.NET/wiki/Expressions)
  - [Collections](https://github.com/andrewk17111/CalcExpr.NET/wiki/Collections)
  - [Terminals](https://github.com/andrewk17111/CalcExpr.NET/wiki/Terminals)
  - [Functions](https://github.com/andrewk17111/CalcExpr.NET/wiki/Functions)
  - [Operators](https://github.com/andrewk17111/CalcExpr.NET/wiki/Operators)
  - [Constant](https://github.com/andrewk17111/CalcExpr.NET/wiki/Constant)
  - [Parentheses](https://github.com/andrewk17111/CalcExpr.NET/wiki/Parentheses)
  - [Variable](https://github.com/andrewk17111/CalcExpr.NET/wiki/Variable)

### API Reference
Attributes
- BuiltInFunctionAttribute
- ElementwiseAttribute

Context
- ExpressionContext
- ExpressionContextFunctions

Exceptions
- ArgumentValueException
- InvalidAssignmentException
- UnbalancedParenthesesException

Expressions

Extensions
- EnumerableExtensions
- FunctionExtensions
- TokenEnumerableExtensions

FunctionAttributes
- FunctionAttribute
- ConditionalAttributes
  - AreNumbersAttribute
  - ConditionAttribute
  - GapAttribute
  - IsExpressionTypeAttribute
  - IsIntegerAttribute
  - IsNumberAttribute
  - MaximumAttribute
  - NotUndefinedAttribute
  - RangeAttribute
- PreprocessAttributes
  - AsBooleanAttribute
  - AsNumberAttribute
  - PreprocessAttribute

NativeFunctions
- CollectionFunctions
- FactorialFunctions
- LogicalFunctions
- StatisticalFunctions
- TrigonometricFunctions

Parsing
- Defaults
  - MatchFunctions
  - ParseFunctions
  - ParseMatchFunctions
  - ParserDefaults
- Rules
  - IParserRule
  - OptionRule
  - ParserRule
  - RegexRule
  - TypeRule
- Tokens
  - CondensedToken
- Enums
- Parser
- ParserCache
- TokenMatch

Tokenization
- Rules
  - CharSetRule
  - ITokenizerRule
  - OptionRule
  - RegexRule
  - TokenizerRule
- Tokens
  - Defaults
    - TokenizeFunctions
    - TokenizerDefaults
  - BracketToken
  - IToken
  - NumberToken
  - SymbolToken
  - Token
  - WordToken
- Tokenizer

TypeConverters
- BooleanTypeConverter
- DecimalTypeConverter
- FloatTypeConverter
- ITypeConverter
- IntegerTypeConverter