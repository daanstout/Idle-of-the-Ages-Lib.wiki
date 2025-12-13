#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib').[Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')

## Result\<T\>\.implicit operator bool\(Result\<T\>\) Operator

Implicitly casts a [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') object to a bool\.

This returns [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the call was successful, and [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if something went wrong.

```csharp
public static bool implicit operator bool(IdleOfTheAgesLib.Result<T>? result);
```
#### Parameters

<a name='IdleOfTheAgesLib.Result_T_.op_Implicitbool(IdleOfTheAgesLib.Result_T_).result'></a>

`result` [IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[T](Result_T_#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib\.Result\<T\>\.T')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')

The result object to cast\.

#### Returns
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

#### Exceptions

[System\.InvalidOperationException](https://learn.microsoft.com/en-us/dotnet/api/system.invalidoperationexception 'System\.InvalidOperationException')  
Thrown if the [result](Result_T_.implicitoperatorbool(Result_T_)#IdleOfTheAgesLib.Result_T_.op_Implicitbool(IdleOfTheAgesLib.Result_T_).result 'IdleOfTheAgesLib\.Result\<T\>\.op\_Implicit bool\(IdleOfTheAgesLib\.Result\<T\>\)\.result') object is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.