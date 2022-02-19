The [Windows UI Library (WinUI) 3](https://microsoft.github.io/microsoft-ui-xaml/) is the latest and recommended [user interface (UI) framework for Windows desktop apps](https://docs.microsoft.com/en-gb/windows/apps/develop/user-interface?tabs=winui-3). By incorporating the [Fluent Design System](https://www.microsoft.com/design/fluent/#/) into all experiences, controls, and styles, WinUI provides consistent, intuitive, and accessible experiences using the latest UI patterns.

Going forward you'll se the concept of Packaged and Unpackaged apps, in this course we'll be developing `C# Packaged` apps. Follow this [tutorial](https://docs.microsoft.com/en-us/windows/apps/winui/winui3/create-your-first-winui3-app?pivots=winui3-packaged-csharp) to create your first WinUI 3 app.

WinUI 3 is the native UI platform component that ships with the Windows App SDK (completely decoupled from Windows 10 and later SDKs). The Windows App SDK provides a unified set of APIs and tools that can be used to create production desktop apps that target Windows 10 and later. The figure below illustrates how the WInUI 3 platform allows developers to uniformly target any Windows device.

[[.images/WinUI-3-platform.png| width=789px |WinUI 3 platform]]

## Generated classes

In the following we'll assume that you've completed the tutorial above, and refer to files generated when you ran the tutorial.

### The application class

The **App.xaml** file and **App.xaml.cs** code-behind file define an [`Application`](https://docs.microsoft.com/en-us/windows/winui/api/microsoft.ui.xaml.application?view=winui-3.0) class that represents your app instance.

### UI classes

The **MainWindow.xaml** file and **MainWindow.xaml.cs** code-behind file define a `MainWindow` class that represents the main window displayed by your app, the `MainWindow` class inherits the [`Window`](https://docs.microsoft.com/en-us/windows/winui/api/microsoft.ui.xaml.window?view=winui-3.0) class. The `Application` and `MainWindow` classes derive from types in the [`Microsoft.UI.Xaml`](https://docs.microsoft.com/en-us/windows/winui/api/microsoft.ui.xaml?view=winui-3.0) namespace provided by WinUI.

## Defining the UI

Each window is defined with a pair of files, i.e. **MainWindow.xaml** file and **MainWindow.xaml.cs** code-behind file.

### Declaring the UI

The file ending with the .xaml extension declares the user interface using [XAML](https://docs.microsoft.com/en-us/visualstudio/xaml-tools/xaml-overview) (Extensible Application Markup Language).

The sample below shows a minimum implementation of a window, with just a simple Hello message.

```xml
<Window
    x:Class="MovieHunter.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <TextBlock>Hello</TextBlock>
</Window>
```

See section on [[XAML]] for information on how to use XAML to define the user interface of your app.

### Code behind

Code-behind is a term used to describe the code that is joined with markup-defined objects, when a XAML page is markup-compiled. You express the visuals of your window in XAML and the logic in C# in your code-behind and other classes. There are several approaches to creating clean apps, this course teaches the [[MVVM]] pattern.

## Binding

[[Data binding]] is the process that establishes a connection between the app UI and the data it displays. If the binding has the correct settings and the data provides the proper notifications, when the data changes its value, the elements that are bound to the data reflect changes automatically. Data binding can also mean that if an outer representation of the data in an element changes, then the underlying data can be automatically updated to reflect the change. For example, if the user edits the value in a `TextBox` element, the underlying data value is automatically updated to reflect that change.

See the section on [[Data binding]] for more information.

## Windows Template Studio

[Windows Template Studio](https://github.com/microsoft/WindowsTemplateStudio) (WinTS) is a [Visual Studio 2019 Extension](https://marketplace.visualstudio.com/items?itemName=WASTeamAccount.WindowsTemplateStudio) that accelerates the creation of new Desktop apps using a wizard-based experience.

Support for .NET 6 and Visual Studio 2022 is on [WTS' roadmap](https://github.com/microsoft/TemplateStudio/blob/dev/docs/roadmap.md).

WTS uses the [[MVVM]] pattern to structure your code in a very maintainable fashion.

Follow [this guide](https://github.com/microsoft/WindowsTemplateStudio/blob/dev/docs/getting-started-extension.md#prerequisites-for-winui-3) to install required components, use the latest version of Visual Studio 2019. Download the extension as described [here](https://github.com/microsoft/WindowsTemplateStudio/blob/dev/docs/getting-started-extension.md#download-the-extension).

Follow this [tutorial](https://github.com/microsoft/WindowsTemplateStudio/blob/dev/docs/getting-started-extension.md#public-release-instructions) to create your first Windows Template Studio project, create a WinUI 3 app, select the project type `Navigation Pane`.

This will set up a a lot of boilerplate code, accelerating the creation of your desktop app. Open the `README.md` file to get an introduction to the projects created for you.

The template supports [four different app styles](https://github.com/microsoft/WindowsTemplateStudio/blob/dev/docs/WinUI/readme.md#project-types); Blank, Blank Advanced, Navigation Pane and MenuBar. It also supports [a number of page styles](https://github.com/microsoft/WindowsTemplateStudio/blob/dev/docs/WinUI/readme.md#pages); Blank, Content Grid, Data Grid, List Details, Settings and WebView.

See the [Windows Template Studio documentation](https://github.com/microsoft/WindowsTemplateStudio/blob/dev/docs/WinUI/readme.md) for more information.

## Localizing the app

The following article offers guidelines if you'd like to [Localize your WinUI 3 app](https://docs.microsoft.com/en-us/windows/apps/winui/winui3/localize-winui3-app).
