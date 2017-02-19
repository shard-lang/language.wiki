The first step in processing Shard language source file is lexical analysis. It splits source code to a set of various tokens.

# Source code

The Shard supports only 7bit ASCII or UTF-8 encoded source file without BOM (Byte Order Marks). Other encodings are not supported.

# End of File
Lexer ends processing source code when one of following condition is met:
 1. Physical end of source file.
 2. `0x00` character is found.

# End of Line
End of line can be a sequence of one or two characters in order to support EOL marks from different platforms (Linux, Windows and Mac).
 1. `0x0A` (Linux)
 2. `0x0D` (Mac)
 3. `0x0D 0x0A` (Windows)

# Whitespace
Whitespace is a sequence of characters used for other tokens separation (not necessary). They are not important for higher layers so they don't generate a token.

Any sequence of following characters is a whitespace:
 1. `0x20` (space)
 2. `0x09` (horizontal tab)

# Comment
There are two types of comments: line and block. They are same as in C++ and don't generate a token.

## Line comment
Line comment starts with `//` sequence and anything following this sequence is ignored until [End of Line](#end-of-line) is found.

## Block comment
Comment starts with `/*` and ends with `*/`. Anything between is taken as a comment. Any `/*` inside block is ignored and comment ends when first `*/` is found.

```
/* block /* block */ end */
                    ^
                    not a comment
```

## Documentation comment
SUPPORT???

# Identifier
Any sequence of characters which match following rules is an identifier.
 1. Starts with alpha character (`a` - `z`, `A` - `Z`) or `_`.
 2. Contains alphanumeric character (`a` - `z`, `A` - `Z`, `0` - `9`) or `_`.

# Literal
Literals are special tokens which represents a immutable value.

## Integer literal


## Floating point literal


## Character literal


## String literal

# Punctuator
Sequence of characters with special meaning. Any character not mentioned here means invalid source code. The lexer always try to extract character if is possible to create a token. So for `&&` it create a `&&` token instead of two `&` tokens.

* `[`
* `]`
* `(`
* `)`
* `{`
* `}`
* `.`
* `&`
* `&=`
* `&&`
* `&&=`
* `*`
* `*=`
* `+`
* `++`
* `+=`
* `-`
* `--`
* `-=`
* `~`
* `!`
* `!=`
* `/`
* `/=`
* `%`
* `%=`
* `<`
* `<<`
* `<=`
* `<<=`
* `>`
* `>>`
* `>=`
* `>==`
* `^`
* `^=`
* `|`
* `||`
* `|=`
* `||=`
* `?`
* `:`
* `;`
* `=`
* `==`
* `,`

# Keyword
Keywords are identifiers with special meaning. They cannot be used as user symbol name.
* `class`
* `public`
* `protected`
* `private`
* `var`
* `auto`
* `int`
* `char`
* `bool`
* `float`
* `string`
* `null`
* `true`
* `false`
* `if`
* `else`
* `do`
* `while`
* `for`
* `try`
* `catch`
* `throw`
* `array`
* `map`
* `tuple`