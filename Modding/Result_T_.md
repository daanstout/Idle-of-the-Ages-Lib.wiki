#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib')

## Result<T> Class

A result object that can be returned with information.

```csharp
public class Result<T>
```
#### Type parameters

<a name='IdleOfTheAgesLib.Result_T_.T'></a>

`T`

The type of the object that is encased in this object.

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Result<T>

Derived  
&#8627; [Result](Result 'IdleOfTheAgesLib.Result')

| Constructors | |
| :--- | :--- |
| [Result(T, string, Exception)](Result_T_.Result(T,string,Exception) 'IdleOfTheAgesLib.Result<T>.Result(T, string, System.Exception)') | Initializes a new instance of the [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>') class. |

| Properties | |
| :--- | :--- |
| [ErrorReason](Result_T_.ErrorReason 'IdleOfTheAgesLib.Result<T>.ErrorReason') | Gets the reason a function call failed. |
| [Exception](Result_T_.Exception 'IdleOfTheAgesLib.Result<T>.Exception') | Gets the Exception that was thrown. |
| [Value](Result_T_.Value 'IdleOfTheAgesLib.Result<T>.Value') | Gets the target object. |

| Methods | |
| :--- | :--- |
| [ThrowIfInvalid()](Result_T_.ThrowIfInvalid() 'IdleOfTheAgesLib.Result<T>.ThrowIfInvalid()') | Throws an exception if the [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>') object is in an invalid state. |

| Operators | |
| :--- | :--- |
| [implicit operator bool(Result&lt;T&gt;)](Result_T_.implicitoperatorbool(Result_T_) 'IdleOfTheAgesLib.Result<T>.op_Implicit bool(IdleOfTheAgesLib.Result<T>)') | Implicitly casts a [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>') object to a bool.<br/><br/><br/>This returns [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the call was successful, and [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if something went wrong. |
| [implicit operator Result&lt;T&gt;(T)](Result_T_.implicitoperatorResult_T_(T) 'IdleOfTheAgesLib.Result<T>.op_Implicit IdleOfTheAgesLib.Result<T>(T)') | Implicitly casts a [T](Result_T_#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib.Result<T>.T') value to a [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>'). |
| [implicit operator T(Result&lt;T&gt;)](Result_T_.implicitoperatorT(Result_T_) 'IdleOfTheAgesLib.Result<T>.op_Implicit T(IdleOfTheAgesLib.Result<T>)') | Implicitly casts a [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>') object to a [T](Result_T_#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib.Result<T>.T'). |
