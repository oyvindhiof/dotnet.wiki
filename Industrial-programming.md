
## Coding guidelines

Following a consistent set of naming conventions in developing code can be a major contribution to the code's usability. It allows the code to be used by many developers on widely separated projects. Beyond consistency of form, names of elements must be easily understood and must convey the function of each element.

[Coding conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) serve the following purposes:

* They create a consistent look to the code, so that readers can focus on content, not layout.
* They enable readers to understand the code more quickly by making assumptions based on previous experience.
* They facilitate copying, changing, and maintaining the code.
* They demonstrate C# best practices.

**All code must be in English!**

*Tip:* Use a [spellchecker](https://marketplace.visualstudio.com/items?itemName=EWoodruff.VisualStudioSpellCheckerVS2017andLater) to get the spelling right ✓

### Identifier names

An identifier is the name you assign to a type (class, interface, struct, delegate, or enum), member, variable, or namespace. Valid identifiers must follow these rules:

* Identifiers must start with a letter, or _.
* Identifiers may contain Unicode letter characters.

[Capitalize identifiers](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/capitalization-conventions) as follows:

* The *PascalCasing* convention, used for **all identifiers except parameter names**, capitalizes the first character of each word (including acronyms over two letters in length):
  ```csharp
  FileStream StringBuilder Days
  ```
* The *camelCasing* convention, used **only for parameter names, (private) fields and method variables**, capitalizes the first character of each word except the first word:
  ```csharp
  public User(DateTime dateOfBirth, string userName) : base(dateOfBirth) { UserName = userName; }
  ```

See the detailed [naming guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines) for more information on the subject.

### Naming conventions

Use the identifier naming conventions:

* Interface names start with a capital I.
* Attribute types end with the word Attribute.
* Enum types use a singular noun for non-flags, and a plural noun for flags.
* Identifiers shouldn't contain two consecutive _ characters. Those names are reserved for compiler-generated identifiers.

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

*Tip:* Use a documentation tool like [GhostDoc](https://submain.com/ghostdoc/) to generate XML comments.

### Coding conventions

* Use string interpolation to concatenate short strings, as shown in the following code.
  ```csharp
  string displayName = $"{LastName}, {FirstName}";
  ```
* Use implicit typing for local variables when the type of the variable is obvious from the right side of the assignment, or when the precise type is not important. Don't use var when the type is not apparent from the right side of the assignment. Don't assume the type is clear from a method name. A variable type is considered clear if it's a new operator or an explicit cast.
* Use implicit typing to determine the type of the loop variable in for loops.
* Don't use implicit typing to determine the type of the loop variable in foreach loops.
* In general, use int rather than unsigned types. The use of int is common throughout C#, and it is easier to interact with other libraries when you use int.
* Use [Func<> and Action<>](https://docs.microsoft.com/en-us/dotnet/standard/delegates-lambdas) instead of defining delegate types.
* Use a try-catch statement for most exception handling.
* Simplify your code by using the C# [using statement](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/using-statement).
  ```csharp
  using Font font3 = new Font("Arial", 10.0f);
  byte charset3 = font3.GdiCharSet;
  ```
* To avoid exceptions and increase performance by skipping unnecessary comparisons, use && instead of & and || instead of | when you perform comparisons.
* [LINQ queries](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions#linq-queries)
  * Use meaningful names for query variables.
  * Use aliases to make sure that property names of anonymous types are correctly capitalized, using Pascal casing.
  * Rename properties when the property names in the result would be ambiguous.
  * Use implicit typing in the declaration of query variables and range variables.
  * Align query clauses under the from clause.
  * Use where clauses before other query clauses to ensure that later query clauses operate on the reduced, filtered set of data.
  * Use multiple from clauses instead of a join clause to access inner collections.
  ```csharp
  var scoreQuery = from student in students
                   from score in student.Scores
                   where score > 90
                   select new { Last = student.LastName, score }  ;
    ```  

## UX guidelines

Part of the course is to build an App, a windows desktop app. Microsoft offers several technologies to create an app for Windows 11, see [Overview of app development options](https://docs.microsoft.com/en-us/windows/apps/get-started).

The Windows UI Library (WinUI) 3 is the latest and recommended user interface (UI) framework for Windows desktop apps.

The WinUI 3 technology incorporates the [Fluent Design System](https://www.microsoft.com/design/fluent/#/windows) into all experiences, controls, and styles, WinUI provides consistent, intuitive, and accessible experiences using the latest UI patterns.

Extensive UX guidelines can be found in the [Design and code Windows apps](https://docs.microsoft.com/en-gb/windows/apps/design/) documentation.

We recommend using the [WinUI 3 Controls Gallery app](https://www.microsoft.com/en-us/p/winui-3-controls-gallery/9p3jfpwwdzrc) and the [Microsoft To Do app](https://www.microsoft.com/en-us/p/microsoft-to-do-lists-tasks-reminders/9nblggh5r558) as inspiration for good UX design.

![WinUI 3 Controls Gallery app](.images/WinUi-3-Controls-Gallery.png)

We will also be using the [Windows Template Studio](https://marketplace.visualstudio.com/items?itemName=WASTeamAccount.WindowsTemplateStudio) extension for Visual Studio to create the WinUI 3 app, giving a well-formed starting point, with readable code that incorporates great development features while implementing proven patterns and best practices.
