

## Guidelines

Coding conventions serve the following purposes:

* They create a consistent look to the code, so that readers can focus on content, not layout.
* They enable readers to understand the code more quickly by making assumptions based on previous experience.
* They facilitate copying, changing, and maintaining the code.
* They demonstrate C# best practices.

[C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)

### Identifier names

An identifier is the name you assign to a type (class, interface, struct, delegate, or enum), member, variable, or namespace. Valid identifiers must follow these rules:

* Identifiers must start with a letter, or _.
* Identifiers may contain Unicode letter characters.

### Naming conventions

Use the identifier naming conventions:

* Interface names start with a capital I.
* Attribute types end with the word Attribute.
* Enum types use a singular noun for non-flags, and a plural noun for flags.
* Identifiers shouldn't contain two consecutive _ characters. Those names are reserved for compiler-generated identifiers.

more støff on pascal/camel case


### Layout conventions

Good layout uses formatting to emphasize the structure of your code and to make the code easier to read. Follow these conventions:

* Use the default Code Editor settings (smart indenting, four-character indents, tabs saved as spaces). For more information, see [Options, Text Editor, C#, Formatting](https://docs.microsoft.com/en-us/visualstudio/ide/reference/options-text-editor-csharp-formatting?view=vs-2019).
* Write only one statement per line.
* Write only one declaration per line.
* If continuation lines are not indented automatically, indent them one tab stop (four spaces).
* Add at least one blank line between method definitions and property definitions.
* Use parentheses to make clauses in an expression apparent.

### Commenting conventions

* Place the comment on a separate line, not at the end of a line of code.
* Begin comment text with an uppercase letter.
* End comment text with a period.
* Insert one space between the comment delimiter (//) and the comment text.
* Don't create formatted blocks of asterisks around comments.
* Ensure all public members have the necessary XML comments providing appropriate descriptions about their behaviour.

### Coding conventions

* Use string interpolation to concatenate short strings, as shown in the following code.

  ```csharp
  string displayName = $"{LastName}, {FirstName}";
  ```

* Use implicit typing for local variables when the type of the variable is obvious from the right side of the assignment, or when the precise type is not important. Don't use var when the type is not apparent from the right side of the assignment. Don't assume the type is clear from a method name. A variable type is considered clear if it's a new operator or an explicit ca

* Use implicit typing to determine the type of the loop variable in for loops.

* Don't use implicit typing to determine the type of the loop variable in foreach loops.

* In general, use int rather than unsigned types. The use of int is common throughout C#, and it is easier to interact with other libraries when you use int.

* Use [Func<> and Action<>](Delegates and lambdas) instead of defining delegate types.




STøff fra https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions#language-guidelines

## Quality measures

## Robustness

