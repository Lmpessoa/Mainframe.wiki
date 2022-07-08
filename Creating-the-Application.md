Terminal applications are really easy to develop and even though you can build one using .NET command line tools it is a lot easier using Visual Studio or any other IDE of your choice.

All classes shown in the sections below belong to the `Lmpessoa.Terminal` namespace. You might want to import it globally.

The first step in making a Terminal application is to instantiate the <code>Application</code> class. That's as simple as this:

```cs
Application.Run(new TestMap());
```

That's it. No complicated parameters but also no interpreting any arguments that may be passed by when calling the application. I recommend doing it on the `Program.cs` file because it allows for a cleaner code. The only argument passed to the `Run()` method is the initial map to be displayed for the application 

Note that being this simples does not mean that the application cannot be customised, but there are currently very few options if you need them. It will also require that you slightly change how the application is initialised but it is really simple after that:

```cs
Application app = new(new TestMap());
// call your customisation methods here
app.Run();
```

Most customisation of the application is related to its appearance (although some relate to behaviour) and the reason for . To customise the application just call the instance methods provided by the Application class. The following lists the application configuration methods and their behaviour. Notice these methods can only be called on an application that is not running and will change the behaviour for any maps shown in it, it is not possible to change these settings to affect specific maps only.


* `PreserveGivenFieldValues()`<br/>
By default, when leaving an input field, mainframe applications convert the value set in the field to uppercase letters. This option will preserve the visual aspect of this behaviour but will retain the values as they were input by the user (password fields always retain input as entered).


* `SetConsoleSize(int, int)`*<br/>
Specifies a fixed console size for the application. By default, the current size of the window of the console will set the limit size of the application.  Calling this method sets a fixed size no matter the size of the console window.


* `SetDefaultWindowPosition(int, int)`<br/>
Any maps shown using `ShowWindow()` will be displayed centered on the console window. By setting this option you specify that maps shown in windows must be places in a specific position on the console screen.


* `SetMaxIdleTime(uint)`*<br/>
Applications can run for an indefinite amount of time. However, for applications hosted on a server (e.g. SSH) it might not be a good idea. By setting this option, the application itself will monitor usage of the application (via user interactions with it) and immediately close the application should the user exceeds the given amount of minutes idle.


* `UseActiveFieldBackground()`<br/>
Input fields are only distinguished for having a slightly different colour from regular map text. By setting this option applications will show also a slightly different background colour on the currently focused field, allowing for it to be easily distinguished by the user.

* `UseActiveFieldColors(ConsoleColor, ConsoleColor)`<br/>
Input fields are only distinguished for having a slightly different colour from regular map text. By setting this option applications will show the currently focused field using distinctive colours as specified, allowing for the field to be easily distinguished by the user.

* `UseBulletsInPasswordFields()`<br/>
Text input fields that use a mask starting with a `*` will mask any input character using the same character. By setting this option password fields will use the black circle Unicode character `&#9679;` to mask its contents.
</td></tr>

* `UseCommandColorInBackground(ConsoleColor)`<br/>
Command highlights use the very same colouring as regular fields. By setting this option applications will render command highlights using the specified colour as background and the default background color as text colour. It is not possible to define both foreground and background colour for command highlights simultaneously.

* `UseCommandColorInForeground(ConsoleColor)`<br/>
Command highlights use the very same colouring as regular fields. By setting this option applications will render command highlights using the specified colour as the text colour using the default color ar background. It is not possible to define both foreground and background colour for command highlights simultaneously.

* `UseWindowBorder(WindowBorder)`<br/>
Any maps shown using `ShowWindow()` will be displayed with a border made using regular ASCII characters like `+`, `-` and `|` around it. By setting this option you can specify windows to be drawn with different borders, even with no border at all (maybe you want to create your own).
