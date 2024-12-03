# **This wiki is under construction. All information is subject to change.**

## Overview
CalcExpr.NET is a flexible .NET 8 ``library for parsing and evaluating mathematical expressions. It is designed to be simple to integrate and use in any .NET application.

### Key Features:
- **Easy Integration**: Quickly add mathematical expression parsing capabilities to your .NET project.
- **Flexibility**: Supports a wide range of mathematical functions and operations.
- **Performance**: Optimized for high performance, ensuring fast evaluation of expressions.
- **Extensibility**: Easily extend the library to include custom functions and operators.

## Getting Started
### Prerequisites
To use CalcExpr.NET, you need to have:
- .NET Core 8 or higher
- Visual Studio, Visual Studio Code, or another code editor

### Installation
#### From NuGet Using Visual Studio
1. Create or Open your solution/project
1. In the Solution Explorer, find the "Dependencies" item in your project
1. Right click "Dependencies" and select "Manage NuGet packages..."
1. In the "Browse" tab, search for "CalcExpr.NET"
1. Install the "CalcExpr.NET" package

#### From NuGet Using dotnet CLI
1. Launch the terminal of your choice
1. Navigate to where your csproj file is located
1. Enter `dotnet add package CalcExpr.NET`

#### From GitHub Releases
1. Go to the Releases section of this repo
1. Find the version you want
1. Download the CalcExpr.dll file from that release
1. Add the file as a reference to your project

### Basic Usage
Once you have installed CalcExpr.NET, you can start using it to parse and evaluate expressions. Here's a simple example:

```
csharp
using CalcExpr.Parsing;

public class Program
{
    public static void Main()
    {
        // Create a new math parser instance with default options.
        Parser parser = new Parser();

        // Parse and Evaluate an expression.
        IExpression result = parser.Parse("2 * -10 + 3").Evaluate();

        Console.WriteLine("Result: " + result);
        // Displays Result: -17
    }
}
```
This code snippet demonstrates how to parse and evaluate a mathematical expression using CalcExpr.NET.

## Contributing
We welcome contributions to CalcExpr.NET! Whether it's bug fixes, new features, or improvements to the documentation, your help is greatly appreciated.

### How to Contribute
1. **Fork the Repository**: Create a fork of this repository.
1. **Create a Branch**: Make a new branch for your changes based on the `dev` branch.
1. **Make Your Changes**: Implement your changes and commit them with clear and descriptive commit messages.
1. **Submit a Pull Request**: Open a pull request to the `dev` branch of the main repository, detailing the changes you made and why.

### Code of Conduct
We adhere to a Code of Conduct to ensure a welcoming and inclusive environment for everyone. Please read and follow our Code of Conduct before contributing.

### Reporting Issues
If you encounter any issues or have suggestions for improvements, please open an issue on our GitHub repository.