#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib.md 'IdleOfTheAgesLib').[Result&lt;T&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')

## Result(T, string, Exception) Constructor

Instantiates a new Result object.

```csharp
public Result(T value, string? errorReason=null, System.Exception? exception=null);
```
#### Parameters

<a name='IdleOfTheAgesLib.Result_T_.Result(T,string,System.Exception).value'></a>

`value` [T](IdleOfTheAgesLib.Result_T_.md#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib.Result<T>.T')

The target object.

<a name='IdleOfTheAgesLib.Result_T_.Result(T,string,System.Exception).errorReason'></a>

`errorReason` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The reason the call failed.

<a name='IdleOfTheAgesLib.Result_T_.Result(T,string,System.Exception).exception'></a>

`exception` [System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception')

The exception that was thrown.