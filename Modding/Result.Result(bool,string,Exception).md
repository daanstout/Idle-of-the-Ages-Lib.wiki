#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib').[Result](Result 'IdleOfTheAgesLib.Result')

## Result(bool, string, Exception) Constructor

Initializes a new instance of the [Result](Result 'IdleOfTheAgesLib.Result') class.

```csharp
public Result(bool value=true, string? errorReason=null, System.Exception? exception=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.Result.Result(bool,string,System.Exception).value'></a>

`value` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Whether or not the call was a success.

<a name='IdleOfTheAgesLib.Result.Result(bool,string,System.Exception).errorReason'></a>

`errorReason` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The reason the call failed.

<a name='IdleOfTheAgesLib.Result.Result(bool,string,System.Exception).exception'></a>

`exception` [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception')

The exception that was thrown.