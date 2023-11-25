#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib.md 'IdleOfTheAgesLib')

## Result<T> Class

A result object that can be returned with information.

```csharp
public class Result<T>
```
#### Type parameters

<a name='IdleOfTheAgesLib.Result_T_.T'></a>

`T`

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Result<T>

Derived  
&#8627; [Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result')

| Constructors | |
| :--- | :--- |
| [Result(T, string, Exception)](IdleOfTheAgesLib.Result_T_.Result(T,string,System.Exception).md 'IdleOfTheAgesLib.Result<T>.Result(T, string, System.Exception)') | Instantiates a new Result object. |

| Properties | |
| :--- | :--- |
| [ErrorReason](IdleOfTheAgesLib.Result_T_.ErrorReason.md 'IdleOfTheAgesLib.Result<T>.ErrorReason') | The reason a function call failed. |
| [Exception](IdleOfTheAgesLib.Result_T_.Exception.md 'IdleOfTheAgesLib.Result<T>.Exception') | The Exception that was thrown. |
| [Value](IdleOfTheAgesLib.Result_T_.Value.md 'IdleOfTheAgesLib.Result<T>.Value') | The target object. |

| Operators | |
| :--- | :--- |
| [implicit operator Result&lt;T&gt;(T)](IdleOfTheAgesLib.Result_T_.op_ImplicitIdleOfTheAgesLib.Result_T_(T).md 'IdleOfTheAgesLib.Result<T>.op_Implicit IdleOfTheAgesLib.Result<T>(T)') | Implicitly casts a [T](IdleOfTheAgesLib.Result_T_.md#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib.Result<T>.T') value to a [Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result'). |
| [implicit operator T(Result&lt;T&gt;)](IdleOfTheAgesLib.Result_T_.op_ImplicitT(IdleOfTheAgesLib.Result_T_).md 'IdleOfTheAgesLib.Result<T>.op_Implicit T(IdleOfTheAgesLib.Result<T>)') | Implicitly casts a [Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result') object to a [T](IdleOfTheAgesLib.Result_T_.md#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib.Result<T>.T'). |
