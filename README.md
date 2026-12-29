# String Reverse and Palindrome Checker

A small C# console application demonstrating string traversal, loops and a case-sensitive palindrome comparison.

## Run

Install the .NET 8 SDK and run from the repository root:

```sh
dotnet run --project Stringreverse
```

Enter a string. The program prints its reverse and whether it is an exact palindrome. It asks whether to repeat; type `yes` to continue.

For example, `level` reverses to `level` and is a palindrome; `hello` reverses to `olleh` and is not. Spaces and letter case are significant.

The implementation and `IsPalindrome` method are in [Program.cs](Stringreverse/Program.cs).
