# Welcome to the Tungsten Documentation!

**Tungsten is an Interpreted Programming Language Created Using C#.** It offers both strongly typed and loosely typed variables and has a similar structure to C# or C++. Tungsten is lightweight and easy to use due to its interpretive nature. 

Here you can view documentation for all of Tungsten's features. The documentation has been split into 'namespaces' or 'activate' sections. All components under each page will be activated when the such namespace is activated.

# Making Custom Keywords
**NOTE: The following documentation is likely to change.**

To make a custom keyword for Tungsten, intermediate knowledge of C# and familiarity with interfaces and Regular Expressions is recommended. An IDE such as Visual Studio or Jetbrains Rider is also recommended.

## Process

1. Create a new C# Class in ```../Utilities/Parser/UserMethods/[your namespace or id]/```
2. Read the following and edit accordingly

### Lineless Methods
Lineless method **DO NOT** interact with line positions
```csharp
using System.Text.RegularExpressions;
using Tungsten_Interpreter.Utilities.Parser.Methods;

namespace Tungsten_Interpreter.Utilities.Parser.UserMethods
{
    // Print example
    public class Print : IMethod, IUsing, ILexer
    {
        // Defines the name used by the Lexer (must be unique, recommended all caps)
        public string Name { get; set; } = "PRINT";
        // Defines the namespace for this method
        public string Path { get; set; } = "System";
        // Defines how the keyword is written
        public Regex RegexCode { get; set; } = new Regex(@"^print$|^print:$|WSprint");
        
        // Defines what C# Code should be run when 'print' is encountered.
        public void Execute(string[] para)
        {
            // TextMethods is one of the built-in methods
            Console.WriteLine(TextMethods.ParseText(para, 1, '[', ']'));
        }
    }
}
```

### Lined Methods 
Lined methods allow for the redirection of code.
```csharp
using System.Text.RegularExpressions;
using Tungsten_Interpreter.Utilities.Parser.Methods;
using Tungsten_Interpreter.Utilities.Variables;

namespace Tungsten_Interpreter.Utilities.Parser.UserMethods.System
{
    // If statement example | NOTE the ILineInteractable - Do not include the IMethod interface
    public class IfStatement : ILineInteractable, IUsing, ILexer
    {
        // Defines the name used by the Lexer (must be unique, recommended all caps)
        public string Name { get; set; } = "IF";
        // Defines the namespace for this method
        public string Path { get; set; } = "System";
        // Defines how the keyword is written
        public Regex RegexCode { get; set; } = new Regex(@"^if$|WSif");

        // Defines what C# Code should be run when 'if' is encountered. Returns the redirected line. 
        public int lineExecute(string[] para, int startLine)
        {
            // Basic Formatting
            string[] ifStr = TextMethods.CalcString(String.Join(" ", para, 1, para.Length - 1), '<', '>').Split(" ");
            List<string> modifier = VariableSetup.Convert(ifStr, 0).ToList();

            // Running If Statement | Check Operation is a built-in method
            if (!Check.Operation(modifier[0], modifier[1], modifier[2]))
            {
                for(int i = startLine; i < VariableSetup.lines.Count; i++)
                {
                    string[] wordsInLine = VariableSetup.lines[i];
                    for(int j = 0; j < wordsInLine.Length; j++)
                    {
                        // EB refers to '}' and notes nesting levels.
                        if(wordsInLine[j] == "EB" || wordsInLine[j] == "IEF")
                        {
                            wordsInLine[j] = "IEF";
                            return i;
                        }
                    }
                }
            }
            return startLine;
        }
    }
}
```