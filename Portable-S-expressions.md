The goal of this page is to define a portable subset of S-expressions. Eventually libraries would be written to read and write it in every Lisp.


## Pairs (cons cells)

For simplicity, the syntax doesn't talk about individual pairs, it just talks about lists. The dotted list syntax for expressing improper lists is not supported.

## Syntax

### List

    ()
    (a)
    (a b)
    (a b (c d))

### Integer

    123      -123
    #b101  #b-101
    #o123  #o-123
    #x123  #x-123

### Fraction / floating point number

### Symbol

    Valid characters

### String

    "..."
    "abc\"def\""
