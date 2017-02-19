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