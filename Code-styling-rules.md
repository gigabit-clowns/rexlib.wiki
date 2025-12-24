This rules are meant to maintain a cohesive styling pattern accross the whole project, to make any part of the codebase equally easily readable.
**WARNING: this list is a work in progress, some rules being applied might not show up here.**

# Base template
For the base rules, this project will be using [C++ Core Guidelines](https://github.com/isocpp/CppCoreGuidelines).

There are additional rules for the cases where the base rules are ambiguous, or even if we have decided to override any of them for any particular reason. Those rules are stated below:

## Indentation
- The project is indented with tabs, which allows each developer to set the desired tab size without affecting others.
- Only yaml files will be indented with spaces as it is required by the file format, using 2 spaces per indentation in that case.

## Line lenght
- By default, lines should not be longer than 80 characters, with a margin of error of around 5 characters, as this rule is not very strictly enforced right now. As of now, the use of this margin is left to the decision of the developer.

## Class structure
- Classes will always define first the public methods, and then the private ones.
- All classes must contain a class doxygen docstring.
- All non-override methods of a class must contain a method doxygen docstring.

## Line breaks
- All files must end with a single empty line.
- Methods must be separated by a single line break, except constructor/destructor methods in their definition only.
- Method/function parameters will either be separated into lines (one line per parameter) or all of them into the same line than the method definition, preferrably the latter one, if space allows for it.
- Classes will add a line break between their last public method and the private block, but not from the last private method and the closing bracket.
