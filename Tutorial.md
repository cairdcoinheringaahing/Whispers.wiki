# Welcome to the Whispers tutorial!

This tutorial is written for the latest version of Whispers: version 3. However, as each successive version is (more or less) backwards compatible (i.e. programs that work in versions 1 or 2 should work in version 3), there should be no major differences across versions. The single major feature that was removed from v2 in the update to v3 was the usage of *predicate lines* (expanded on later).

## How Whispers executes a program

A program in Whispers consists of a series of lines, each of which consisting of exactly 1 instruction (bar a few exceptions). The interpreter will only ever run the last valid line in the program. Every other line is only run when it is referenced by a line that has already been run. For example, if we take the Hello, World! example:

    > "Hello, World!"
    >> Output 1

[Try it online!](https://tio.run/##K8/ILC5ILSo2@v/fTkHJIzUnJ19HITy/KCdFUYnLzk7Bv7SkoLREwfD/fwA "Whispers v2 – Try It Online")

The only line that is run is the final line i.e. `>> Output 1`. However, this calls line **1** and outputs the return value, which is just the string `"Hello, World!"`. It is this mechanism - other lines calling each other - that programs in Whispers can do anything.

Whispers is both strict and lenient when it comes to syntax. Lines used in a program must fit one of a number of patterns in order to be valid syntax. However, all lines that don't match any of these patterns are simply ignored from the program. Therefore, that means that the following program is, as far as Whispers is concerned, exactly the same as the Hello, World! program:

    Lines must start with >
    > "Hello, World!"
    > But that isn't the only requirement
    >> Output 1

[Try it online!](https://tio.run/##FcoxDoMwEETRnlNMaGjShAO4SJUCiTI1Eit5JWPD7lgop3eg@3r6Z1TfxXxsbdIsjq064VyMOJURoQvoP5JSeeJbLK2P/pJ3JRgXQj0PdwpKTj@YHFVNNsnsQsBcuV/nq7U/ "Whispers v2 – Try It Online")

As a result, Whispers is very good for [polyglots](https://en.wikipedia.org/wiki/Polyglot_(computing)) as it simply ignores most lines in such programs.

## Patterns of lines

As of version 3 there are 8 possible patterns a line can match. Version 2 has 6, 1 of which has been depreciated, and version 1 has 5 of the 6 available in version 2. These 9 patterns are:

### Functions

    >> sin(2)

Function lines begin with `>> `, followed by the name of a [mathematical function](https://github.com/cairdcoinheringaahing/Whispers/wiki/List-of-commands#functions), open brackets, the argument to that function and then a closing bracket. The argument is either a line reference (an integer, `LAST`, `FIRST`, `NEXT` or `PREVIOUS`) or `L` or `R` (the left or right arguments). Alternatively, some functions take multiple arguments, in one of two ways:

- By using subscript or superscript characters. For example, `Li₄(x)` implements the [polylogarithm](https://en.wikipedia.org/wiki/Polylogarithm) of order 4
- By using the [hypergeometric function](https://en.wikipedia.org/wiki/Hypergeometric_function) `₂F₁(a,b;c;z)`

Functions aren't available in version 1. In version 2, only a limited set of functions are available (noted in the list of functions page), none of which take multiple arguments.

### Operators

    >> 1+2

Operators are the standard lines in Whispers. They are either infix, such as the example above, prefix, postfix or surround and consist of a single command and its arguments.

- Infix operators are always in the format

    >> <arg><cmd><arg>

  For example,

      >> 1≠2

   These are very simple. They get the values referenced by the two arguments and run the command on these two values.

- Prefix and postfix operators have the formats

      >> <cmd><arg>
      >> <arg><cmd>

  respectively. Again, very simple, both command formats get the value referenced by the argument, then run the command on this value.

- Surround operators are usually some form of bracket and take the format

      >> <open><arg><close>

  For example, to get the [ceiling](https://en.wikipedia.org/wiki/Floor_and_ceiling_functions) of the argument, you would use

      >> ⌈1⌉

Functionally, there is no difference between posfix, prefix and surround operators, simply their format.

## Streams

Streams are the only method of output