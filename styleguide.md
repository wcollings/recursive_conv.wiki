# C Module Style Guide

This is by no means complete, but it looks nicer when we all agree on some standards. See the associated template file if something’s not clear

# Functions
- If the function takes no parameters, specify that. For example, `void do_stuff(void)`
- If it takes more than 4 parameters, consider passing a struct instead
- Function names should be in `snake_case`
- Any function that relates to a struct needs to have the struct shortname on the front
	- shortname: Polynomial-> poly, matrix->mat, etc. Use your best judgement, just makes it easier to type
	- if we had OO, these would be member functions
- Don’t use the keyword `inline`. If it’s only one line, put it in a macro
- If you’re passing a struct, always pass by reference. Never pass a struct by value
- The opening curly brace of the function should be on the same line as the function name

# Variables
- No global variables! (as possible)
- variables inside a struct that are for internal use only should be prepended by an underscore
- Inside of a function, do as you like

# Structs
- struct names should be in `PascalCase`, followed by an “\_t”
- internal members of structs not used outside of that struct should start with an underscore
- don’t `typedef` unless you really have to
- the opening curly brace of the struct should be on the same line as the declaration
- any function that relates to this struct, or operates on it, should begin with `shortname_fnName`

# `#define`s
- `#define`s should be in `SCREAMING_SNAKE_CASE`
- `#define`s should only exist in Header files

# Header files

## Declaration order
1. include guards 
2. `#include`s 
3. `#define`s
4. enums
5. structs, with associated functions directly afterwards
6. all other functions
- Put a line break or two between sections of the header file (include guards, includes, defines, structs, and functions)
- If your implementation file doesn’t use some variable defined in the header, don’t put that variable in that header. **Don’t forward-declare variables!**
## Include guards
- the format should be "\_\_SHORTNAME\_H\_\_"
- Name the include guards the same as the file they’re contained in

# Implementation Files
- Functions defined in the implementation file must be in the same order as they were declared in the header file
- All includes needed for implementation need to go in the header, the only include this should have is its own header file
# Comments
- At the top of each header file should be a comment field saying who wrote it, what this module’s purpose is, and what else relies on it. Edit the comment if you make a new module that `#includes` it. This is what will tell you what could possibly break if you change something
 - In the header, each function needs a comment string above it for documentation. At least one line with a short summary of what it does. If there are multiple parameters, or non-obvious parameters, they need to be described in detail as well