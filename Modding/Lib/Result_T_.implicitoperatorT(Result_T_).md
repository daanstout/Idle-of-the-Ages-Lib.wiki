#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib').[Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')

## Result\<T\>\.implicit operator T\(Result\<T\>\) Operator

Implicitly casts a [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') object to a [T](Result_T_#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib\.Result\<T\>\.T')\.

```csharp
public static T implicit operator T(IdleOfTheAgesLib.Result<T>? result);
```
#### Parameters

<a name='IdleOfTheAgesLib.Result_T_.op_ImplicitT(IdleOfTheAgesLib.Result_T_).result'></a>

`result` [IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[T](Result_T_#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib\.Result\<T\>\.T')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')

The result object to cast\.

#### Returns
[T](Result_T_#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib\.Result\<T\>\.T')

#### Exceptions

[System\.InvalidOperationException](https://learn.microsoft.com/en-us/dotnet/api/system.invalidoperationexception 'System\.InvalidOperationException')  
Thrown if the [result](Result_T_.implicitoperatorT(Result_T_)#IdleOfTheAgesLib.Result_T_.op_ImplicitT(IdleOfTheAgesLib.Result_T_).result 'IdleOfTheAgesLib\.Result\<T\>\.op\_Implicit T\(IdleOfTheAgesLib\.Result\<T\>\)\.result') object is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.

[System\.Exception](https://learn.microsoft.com/en-us/dotnet/api/system.exception 'System\.Exception')  
Thrown if the [System\.Exception](https://learn.microsoft.com/en-us/dotnet/api/system.exception 'System\.Exception') is not [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null')\.