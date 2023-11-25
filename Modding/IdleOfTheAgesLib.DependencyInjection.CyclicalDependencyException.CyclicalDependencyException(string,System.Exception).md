#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.DependencyInjection](IdleOfTheAgesLib.DependencyInjection.md 'IdleOfTheAgesLib.DependencyInjection').[CyclicalDependencyException](IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.md 'IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException')

## CyclicalDependencyException(string, Exception) Constructor

Initializes a new instance of the [CyclicalDependencyException](IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.md 'IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException') class with a specified error   
message and a reference to the inner exception that is the cause of this exception.

```csharp
public CyclicalDependencyException(string message, System.Exception innerException);
```
#### Parameters

<a name='IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException(string,System.Exception).message'></a>

`message` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The error message that explains the reason for the exception.

<a name='IdleOfTheAgesLib.DependencyInjection.CyclicalDependencyException.CyclicalDependencyException(string,System.Exception).innerException'></a>

`innerException` [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception')

The exception that is the cause of the current exception, or a null reference  
            (Nothing in Visual Basic) if no inner exception is specified.