# Welcome to the Whispers tutorial!

This tutorial is written for the latest version of Whispers: version 3. However, as each successive version is (more or less) backwards compatible (i.e. programs that work in versions 1 or 2 should work in version 3), there should be no major differences across versions. The single major feature that was removed from v2 in the update to v3 was the usage of *predicate lines* (expanded on later).

## How Whispers executes a program

A program in Whispers consists of a series of lines, each of which consisting of exactly 1 instruction (bar a few exceptions). The interpreter will only ever run the last valid line in the program. Every other line is only run when it is referenced by a line that has already been run.