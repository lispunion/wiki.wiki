The goal of this page is to define a portable S-expression-based syntax by taking features that are in most Lisps and whose semantics are not thorny. Eventually libraries would be written to read and write it in every Lisp.

While designing, we should compare and contrast with [EDN (Extensible Data Notation) from Clojure](https://github.com/edn-format/edn) continually.

See also https://en.wikipedia.org/wiki/Canonical_S-expressions

## Name

Portable S-expressions is good but a bit of a mouthful.

## File name extension

## MIME type

text/plain for now. Register a new MIME type with IANA?

## Character set and encoding

We should probably dictate that Unicode and UTF-8 be used for all portable S-exp files.

## Pairs (cons cells)

For simplicity, the syntax doesn't talk about individual pairs, it just talks about lists. The dotted list syntax for expressing improper lists is not supported.

## Syntax

### Lists, booleans, and nil values

    ()
    (a)
    (a b)
    (a b (c d))

`#t` and `#f` for true and false as in Scheme?

`nil` should probably not exist.

Using the empty list `()` for nil values is neat at first, but breaks down when we add other data structures. If `()` is nil but an empty vector `[]` or an empty hash `{}` are not nil then that is confusing. If all of those are nil then there are too many different ways to write the same thing and it causes confusion.

### Integer

    123      -123
    #b101  #b-101
    #o123  #o-123
    #x123  #x-123

Should leading zeros be permitted in base-10 integers? In C a leading zero infamously means octal (as `#o` does here) which confuses everyone except Unix diehards.

Leading zeros are not a problem in the variants with the base prefixes (`#b #o #x`) since the base is obvious. So we can freely allow them.

Many languages don't have binary literals but they are very useful -- arguably more useful than octal nowadays, and tons of languages have octal. I would rather leave out octal than binary. But we can have both.

### Fraction / floating point number

### Date and time

I would **not** have a standard date and time notation in the format. The reason is simple: time is such a complicated topic that if we have a standard notation with a precise definition, people will simply stuff invalid data into it. Many programmers will simple take "a time value" from the programming language and put "a time value" into the format, without caring about specifics like UTC vs TAI, or even time zones, or precision (a day? a second (rounded up or down)? two seconds? what about leap seconds?). And time stuff is so subtle that even conscientious people will probably make mistakes. So if the reality will be "garbage in, garbage out" a lot of the time it's better not to pretend that we have anything more precise.

People can use ISO 8601 strings, Julian dates, or seconds since Unix epoch to encode time.

### Symbol

    Valid characters

    Symbols should probably be case sensitive. It's simpler and Unicode case rules are complex.

### Text string

Syntax:

    "..."
    "abc\"def\""

Multi-line strings should probably be supported. But if we do, then we should remove all whitespace from the end of each line when parsing. And convert all newlines to Unix newlines. Otherwise parsing results are unpredictable if text editors bungle the file.

Escapes:

* `\\` ASCII backslash
* `\"` ASCII double quote
* `\n` ASCII line feed
* `\t` ASCII tab
* `\s` ASCII space -- maybe we should have this as well since in some situations it's good to have visible spaces?
* `\u{H}` Unicode codepoint with the hex value H (mandate uppercase for the hex like the Unicode standard uses?)

Other escapes should probably be a syntax error, to allow extensibility and catch errors.

Several programming languages have Unicode escapes with a fixed number of hex digits like `\uHHHH` or `\Uhhhhhhhh`. I would like to avoid those because it's not obvious how many hex digits there should be.

We should not have an escape for raw byte values (e.g. `\xHH`). Many languages treat a string as a series of codepoints instead of a series of bytes, so it's not straightforward to guarantee we can encode arbitrary bytes reliably. On the other hand, we can trust at this point in time that our target languages will accept Unicode, so for a target language where text strings are just byte strings, we can encode the `\u{H}` escapes using UTF-8 or whatever the encoding the language uses.

### Byte string

We should have a raw byte string type separate from the text string type.

### Comment

    ; until end of line

## Binary format

There should probably be an equivalent binary serialization format supporting exactly the same data types as the text-based one. It should use varints (variable length integers) to encode all numbers (including string and list lengths) so there are no arbitrary limits.