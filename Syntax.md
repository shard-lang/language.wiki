
# Literals
Literals are special immutable values. Any operation which might change the literal value means an error (e.g. `5++`).

## Null literal
Null literal is represented by `null` keyword. It's used to specify the variable have not specified value. Cannot be used in typeless context (type deduction fails).

## Boolean literal
Two keywords `true` and `false` is used to specify boolean variable value. Implicitly convertible to `Bool` type and type deduction yields `Bool` type (e.g. `auto value = true; // Bool`).

## Integer literal

Literal represented by integer literal lexical element. Implicitly convertible to `Int` type and type deduction yields `Int` type.

## Float literal

Literal represented by float literal lexical element. Implicitly convertible to `Float` type and type deduction yields `Float` type.

## Character literal

Literal represented by char literal lexical element. Implicitly convertible to `Char` type and type deduction yields `Char` type.

## String literal

Literal represented by string literal lexical element. Implicitly convertible to `String` type and type deduction yields `String` type.

## (WIP) Array literal

A sequence of literals of the same type separated by comma `,` (`U+002C`) character and surrounded by square brace characters `[`, `]`. Type deduction yields type `Array<T>` where `T` is literals type.

```c++
      var auto arr1 = [1, 2, 3, 4, 5]; // Array<int>
```

## (WIP) Map literal

## (WIP) Tuple literal

# Specifiers

## Access specifiers

The access specified allows to restrict access to defined symbol. Specifier `public` allows to anyone access the symbol. The `private` restricts access to the symbol only to scope and subscopes where the symbol is declared.

The access specifiers cannot be used within function body.

```
access_specifiers:
  'public'
  'private'
```

# Expressions

The language support following types of expressions. Expression evaluation can yield a value of specified type, a reference to value or nothing. Some expression types might require sub-expressions which yields specific types.

TODO: evaluation priority

## Binary

Expression which consists 2 other expressions and operator which will be applied to the expressions. Required types of expression are dependent on operator itself.

```
binary_expression:
  expression binary_operator expression
```

### (WIP) Operators

TODO

## Unary

Expression which consists an expression and operator which will be applied to the expression.

```
unary_expression:
  unary_operator expression
```

### (WIP) Operators

 - Plus operator `+`.
 - Minus operator `-`.
 - Not operator `!`.

## Ternary

Ternary operator yields value from one of given expression according to the given boolean expression.

```
ternary_expression:
  expression '?' expression ':' expression
```

## Paren

Expression for priority evaluation. Yields the same type of the inner expression.

```
paren_expression:
  '(' expression ')'
```

## FunctionCall

Performs a function call. The first expression must yield an identifier which can be used to select a function to call. The argument expressions must yield types according to the type expected by the called function.

```
function_call_expression:
  expression '(' ')'
  expression '(' expression_list ')'

expression_list:
  expression
  expression ',' expression_list
```

## (WIP) MemberAccess

```
member_access_expression:
  expression '.' identifier
```

## (WIP) Subscript

```
subscript_expression:
  expression '[' expression_list ']'

expression_list:
  expression
  expression_list ',' expression
```

# Statements

## Expr statement

Expression statements consists an expression.

```
expression_statement:
  expression ';'
```

## Declaration statement

Declaration statements consists a declaration.

```
declaration_statement:
  declaration
```

## Compound statement

This kind of statement creates a new scope for statements.

```
compound_statement:
  '{' '}'
  '{' statement_list '}'

statement_list:
  statement
  statement_list statement
```

## If statement

Statement for branching. It consists condition expression (boolean), statement which is evaluated in case when condition expression is evaluated to `true` and optional else statement evaluated in case of `false` condition.

```
if_statement:
  'if' '(' expression ')' statement [ 'else' statement ]
```

## For loop

```
for_statement:
  'for' '(' variable_declaration expression ';' expression ')' statement
```

## While loop

```
while_statement:
  'while' '(' expression ')' statement
```

## Do-while loop

```
do_while_statement:
  'do' statement 'while' '(' expression ')' ';'
```

## Switch statement

A selection statement which perform a value matching against multiple values. It's equivalent to multiple if statements. Single `case` is equivalent to single `if` and `default` is the last else branch.

TODO: fallthrough

```
switch_statement:
  'switch' '(' expression ')' '{' case_statement_list '}'

case_statement_list:
  case_statement
  case_statement_list case_statement

case_statement:
    'case' expression ':'
    'case' expression ':' statement_list
    'default' ':'
    'default' ':' statement_list
```

## Return statement

Statement which allows to leave function and return optional result. The result value is result of the evaluated expression. The return value type must match the evaluated expression type.
When no expression is provided there is no return value and return type is `Void`.

```
return_statement:
  'return' [ expression ] ';'
```

## Break statement

Statement usable in loops (for, while, do-while) or switch-case statement. It can be used to leave current scope so in case of loops it leave the loop (no more iterations) and in case of switch-case it leaves whole switch statement.

```
break_statement:
  'break' ';'
```

## Continue statement

The continue statement is only usable inside a loop (for, while, do-while). It starts a new loop iteration.

```
continue_statement:
  'continue' ';'
```

# Declarations

All declarations have common structure where it begins with identifier (keyword). This identifier specifies type of the following declaration.

```
[ access_specifiers ] identifier ...
```

## Variable declaration

Declare a variable with given name for current scope. Symbol name (identifier) must be unique within declaration scope. It can be same as another symbol in parent scope but it hides the parent symbol.

The variable must have specified type and optionally initial value. Type name can be replaced by `auto` keyword but it requires initializer and variable type is deduced from result of the initializer expression.

```
variable_declaration:
  [ access_specifiers ] 'variable' variable_type identifier [ '=' expression ] ';'
  [ access_specifiers ] 'var' variable_type identifier [ '=' expression ] ';'

variable_type:
  typename
  'auto'
```

## Constant declaration

Declare a constant with given name for current scope. Symbol name (identifier) must be unique within declaration scope. It can be same as another symbol in parent scope but it hides the parent symbol.

The constant must have specified type. Type name can be replaced by `auto` keyword when the type is deduced from result of the initializer expression.

Constant value is immutable so there is no way to change it's value.

```
constant_declaration:
  [ access_specifiers ] 'constant' constant_type identifier '=' expression ';'
  [ access_specifiers ] 'const' constant_type identifier '=' expression ';'

constant_type:
  typename
  'auto'
```

## (WIP) Reference declaration

```
reference_declaration:
  [ access_specifiers ] 'reference' reference_type identifier '=' expression ';'
  [ access_specifiers ] 'ref' reference_type identifier '=' expression ';'

reference_type:
  typename
  'auto'
```

## Function declaration

Declares a function available under given symbol name (identifier). It's possible to declare another function with same name but it must have different list of parameter types (function overloading).

Function must always return some value according to the return type using return statement. Only exception is special return type `void` in which case the function doesn't return anything - the return statement still can be used without expression to left the function execution. The `auto` return type represents automatic return type deduction when the return type is deduced from return statements within function body - all return statements must return same type otherwise it means an error.

It's possible to leave function body execution early using return statement.

```
function_declaration:
  [ access_specifiers ] 'function' return_type identifier parameters function_body
  [ access_specifiers ] 'func' return_type identifier parameters function_body

return_type:
  typename
  'void'
  'auto'

parameters:
  '(' ')'
  '(' parameter_list ')'

parameter_list:
  parameter
  parameter_list ',' parameter

parameter:
  typename identifier

function_body:
  compound_statement
```
