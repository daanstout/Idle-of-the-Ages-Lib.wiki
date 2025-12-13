#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.IO](IdleOfTheAgesLib.IO 'IdleOfTheAgesLib\.IO')

## IFileLoader Interface

Allows for registering and loading files\.

```csharp
public interface IFileLoader
```

| Methods | |
| :--- | :--- |
| [GetAllFilesInCategory\(string\)](IFileLoader.GetAllFilesInCategory(string) 'IdleOfTheAgesLib\.IO\.IFileLoader\.GetAllFilesInCategory\(string\)') | Gets the file identifiers for all files in the given category\. |
| [GetFileContents\(string, string, bool\)](IFileLoader.GetFileContents(string,string,bool) 'IdleOfTheAgesLib\.IO\.IFileLoader\.GetFileContents\(string, string, bool\)') | Reads the contents of a registered file\. |
| [ReadFile\(string\)](IFileLoader.ReadFile(string) 'IdleOfTheAgesLib\.IO\.IFileLoader\.ReadFile\(string\)') | Reads the contents of a file\. |
| [RegisterFile\(string, string, string, bool\)](IFileLoader.RegisterFile(string,string,string,bool) 'IdleOfTheAgesLib\.IO\.IFileLoader\.RegisterFile\(string, string, string, bool\)') | Registers a file to the file loader\. |
