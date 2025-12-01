#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Models](IdleOfTheAgesLib.Models 'IdleOfTheAgesLib.Models')

## Error Class

Represents an error that has occured.

```csharp
public class Error
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Error

| Constructors | |
| :--- | :--- |
| [Error(string, Exception)](Error.Error(string,Exception) 'IdleOfTheAgesLib.Models.Error.Error(string, System.Exception)') | Initializes a new instance of the [Error](Error 'IdleOfTheAgesLib.Models.Error') class. |

| Properties | |
| :--- | :--- |
| [Exception](Error.Exception 'IdleOfTheAgesLib.Models.Error.Exception') | Gets the exception that would be thrown. |
| [Message](Error.Message 'IdleOfTheAgesLib.Models.Error.Message') | Gets the error message that occured. |

| Operators | |
| :--- | :--- |
| [implicit operator Error(string)](Error.implicitoperatorError(string) 'IdleOfTheAgesLib.Models.Error.op_Implicit IdleOfTheAgesLib.Models.Error(string)') | Implicitly casts a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') to an [Error](Error 'IdleOfTheAgesLib.Models.Error'). |
| [implicit operator string(Error)](Error.implicitoperatorstring(Error) 'IdleOfTheAgesLib.Models.Error.op_Implicit string(IdleOfTheAgesLib.Models.Error)') | Implicitly casts an [Error](Error 'IdleOfTheAgesLib.Models.Error') to a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String'). |
