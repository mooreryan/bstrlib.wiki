The standard C string library has serious problems:

1. Its use of `'\0'` to denote the end of the string means knowing a string's length is `O(n)` when it could be `O(1)`.
2. It imposes an interpretation for the character value `'\0'`.
3. `gets()` always exposes the application to a buffer overflow.
4. `strtok()` modifies the string its parsing and thus may not be usable in programs which are re-entrant or multithreaded.
5. fgets has the unusual semantic of ignoring `'\0'`s that occur before `'\n'`s are consumed.
6. There is no memory management, and actions performed such as `strcpy`, `strcat` and `sprintf` are common places for buffer overflows.
7. `strncpy()` doesn't `'\0'` terminate the destination in some cases.
8. Passing `NULL` to C library string functions causes an undefined `NULL` pointer access.
9. Parameter aliasing (overlapping, or self-referencing parameters) within most C library functions has undefined behavior.
10. Many C library string function calls take integer parameters with restricted legal ranges.  Parameters passed outside these ranges are not typically detected and cause undefined behavior.

So the desire is to create an alternative string library that does not suffer
from the above problems and adds in the following functionality:

1. Incorporate string functionality seen from other languages.
   - `MID$()` - from BASIC
   - `split()`/`join()` - from Python
   - `string`/`char x n` - from Perl
2. Implement analogs to functions that combine stream IO and char buffers without creating a dependency on stream IO functionality.
3. Implement the basic text editor-style functions insert, delete, find, and replace.
4. Implement reference based sub-string access (as a generalization of pointer arithmetic.)
5. Implement runtime write protection for strings.

There is also a desire to avoid "API-bloat".  So functionality that can be
implemented trivially in other functionality is omitted.  So there is no
`left$()` or `right$()` or `reverse()` or anything like that as part of the core
functionality.
