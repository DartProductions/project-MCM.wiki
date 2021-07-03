## Before you begin

This style guide describes the preferred/required options for coding, but it also servers as a how-to guide. The sections are arranged in a hierarchical manner, starting from larger elements (packages, files) and then covers the smaller elements (variables, indents). I'm not going to lie to you, this style guide is _highly based on_ my personal preferences. The main principles are:

- Reliability: code should not rely on features of a particular editor / compiler / os / java version. (The `java version` refers to the use of any existing but deprecated API or experimental feature.)
- Readability: code should be easy to interpret based on the documentation and comments provided. The formatting of the code should be consistent.
- Risk mitigation: the risk of not finding the issues in the code should be minimalized. Whether or not this is achieved is hard to decide, but just keep this in mind as a general rule.

## General rules 

- Naming: only a-Z
- <detail><summary>Line endings (any text file): Unix-style. If you are on Windows, make sure to change your settings!</summary>Unix-style line endings consist of a single line feed character (LF, \n, \u000A). This is not the standard on Windows, which uses CRLF (\r\n).</detail>

## Packages

In general, packages are used for separating groups of related classes. This means:
- Classes in a package have something in common.
- No classes in the default package. This both means that all packages must be subpackages of the project's base package (`dartproductions.mcleodmassacre`), and that no classes should be placed directly in that base package. Currently there are only 2 classes in the base package, and one of them is being reconsidered.
- There are multiple classes in a package. This rule isn't really enforced, because it is better to have two packages with a single class than having two unrelated classes in the same package. In general, making loads of subpackages with a single class is bad practice, unless you are planning on expanding on them. However, single-class packages should be used to avoid leaving classes in the default package, if there is no better option.
- Short, meaningful names. Don't use underscores - the package's name should be a single word.
- No empty packages. If a package contains no classes or only a single subpackage, there is generally a simple way to move that subpackage to the upper level instead.

## Java files

### Encoding

Source files are encoded in UTF-8, but they should consist of ASCII characters only, unless using other characters is absolutely necessary.

### Classes per file

All files must have exactly one top-level class. You can use anonymous local classes and static member classes in your classes, but avoid using non-static member classes because they can [cause memory leaks](https://stackoverflow.com/a/10968689) if not used properly.

In general, try to use inner classes only when they are not visible / not used by other classes. If you have more than 1-2 inner classes it is better to create a separate package and use them as top-level classes.

### Copyright header

All source files must have the standard copyright header. If set up properly, your IDE can attach these headers automatically.

The project is licensed under GNU GPL 3.

### Imports

Imports should be placed right after the package definition. Use single imports only, for both normal and static imports. The IDE will hide them anyway.

The layout of imports:

```
<general imports> 
blank line
<imports from javax.*>
<imports from java.*>
blank line
<static imports>
```

Each section is ordered alphabetically.

### Classes

#### Naming

Class names are written in PascalCase (upper CamelCase): each word starts with a capital letter, with no underscores between them.

Try to keep class names relatively short.

#### Order of declarations

0. logger
1. static final fields
2. static fields
3. final instance fields
4. instance fields
5. static initializer
6. instance initializer
7. constructor
8. static method
9. instance method
10. inner enum
11. inner interface
12. static inner class
13. non-static inner class

Each of these is ordered by visibility and they are also ordered alphabetically within groups of same visibility. You can keep simple getters and setters together if you want to.

#### Interfaces, records, sealed classes

You can use records, sealed classes or hidden classes freely, but make sure their use actually makes sense.

You can use both interfaces and abstract classes depending on the situation. In general, the use of interfaces is encouraged, especially if you need multiple different implementations.

If you are using private inner classes, make them final whenever possible. In general, if you instantiate a class but there is no reason it would be subclassed in the future, make it final.

#### Constructors

Only declare constructors if you actually instantiate the class, but in that case _always_ declare the appropriate constructor. Even if it is just the default constructor.

### Fields

For constant fields, use uppercase letters separated by underscores. Use the same format for fields that you only assign to once, but cannot make it final due to code restrictions.

Use lower camelCase for names of regular fields. 

Use volatile or atomic fields only when there is no other reliable way. The excessive use of volatile can slow down execution.

### Methods & Functions

For methods, use lower camelCase. Making the method parameters `final` is up to you.

### Variables

Always declare variables close to their first use. You don't need to spam unnecessary finals, but if the variable actually resembles a local constant then make it final.

Variables are named just like fields, but final variables are not required to be capitalized, especially if they have a relatively small scope.

### Comments

Comments are useful, but don't spam them. No need to comment on every single getter function - we understand those anyway. Comments are meant to provide additional information, not just a reiteration of the code.

You do need comments when you are writing a complex function. You can use comments to describe each step of the algorithm.

Please don't replace JavaDoc with comments. They wouldn't be compiled properly in the javadoc jars, and the IDE wouldn't show them properly. Use comments for describing certain parts on the inside of the method that are not included in the javadoc.

### JavaDoc

All methods, fiels and classes must have javadoc attached, except logger fields. The javadoc must contain:
- all @param entries
- the @return entry (unless void)
- all @throws tags for exceptions generated inside the game. This doesn't necessarily include every exception, you can leave IOExceptions thrown by a standard I/O method undocumented, _unless you can provide useful information about *when* or *how* it can be thrown_.

The first sentence/paragraph should be a short summary that describes the purpose of the field / method / class.

Then, you can elaborate on the details if necessary. Make sure to cover the valid values for method parameters and the return values. You can do these via annotations as well.

Don't be afraid to `@link` other methods or add `@see` tags. They help a lot.

Do NOT use `@author`. Git blame covers the author of the problematic section, anything else just adds confusion.


### Annotations

We are using the jetbrains annotation package in the project.

Please annotate _everything_ with `@NotNull` or `@Nullable`, even if it is a constant field. If the annotation is used in a non-final field which is only assigned once, feel free to use `@NotNull` even if the IDE complains. In every valid use, these fields will not be null.

You can use other annotations as well (like `@Range`), but their use is not required.

### Formatting

- Use 4-wide tab characters for formatting. 

- Don't randomly wrap lines, but feel free to multiline method parameters if they are really long.

- Use an empty comment (`//`) to separate two minor parts of your method. This will prevent your IDE from removing that line (but you should configure it so it doesn't remove a single empty line anyway).

- Indent blank lines.

- Don't put multiline expressions on a single line.

- Don't put spaces before/after parentheses for method calls. Method declarations and control statements have a space after their closing parenthesis.

- Always add braces to loops and ifs.

- Put a space after commas

- Don't put opening braces on a new line, and always place closing braces on a new line.

In general, follow the style of the code already made. Do NOT reformat any existing code as that would make it harder to review the actual changes on version control.


### Libraries

Feel free to use any already included library, but do NOT add a dependency without discussing it first. Also keep in mind that the project should be kept platform-independent.