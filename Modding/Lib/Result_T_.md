#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib')

## Result\<T\> Class

A result object that can be returned with information\.

```csharp
public class Result<T>
```
#### Type parameters

<a name='IdleOfTheAgesLib.Result_T_.T'></a>

`T`

The type of the object that is encased in this object\.

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; Result\<T\>

Derived  
&#8627; [Result](Result 'IdleOfTheAgesLib\.Result')

### Remarks
Initializes a new instance of the [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') class\.

| Constructors | |
| :--- | :--- |
| [Result\(T\)](Result_T_.Result_T_#IdleOfTheAgesLib.Result_T_.Result(T) 'IdleOfTheAgesLib\.Result\<T\>\.Result\(T\)') | Initializes a new instance of the [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') class\. |
| [Result\(T, IEnumerable&lt;Error&gt;\)](Result_T_.Result_T_#IdleOfTheAgesLib.Result_T_.Result(T,System.Collections.Generic.IEnumerable_IdleOfTheAgesLib.Models.Error_) 'IdleOfTheAgesLib\.Result\<T\>\.Result\(T, System\.Collections\.Generic\.IEnumerable\<IdleOfTheAgesLib\.Models\.Error\>\)') | Initializes a new instance of the [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') class\. |

| Properties | |
| :--- | :--- |
| [Errors](Result_T_.Errors 'IdleOfTheAgesLib\.Result\<T\>\.Errors') | Gets the errors that occured \(if any\)\. |
| [Value](Result_T_.Value 'IdleOfTheAgesLib\.Result\<T\>\.Value') | Gets the target object\. |

| Methods | |
| :--- | :--- |
| [Cast&lt;TOther&gt;\(\)](Result_T_.Cast_TOther_() 'IdleOfTheAgesLib\.Result\<T\>\.Cast\<TOther\>\(\)') | Casts a result's value to a different type\. |
| [Print\(ILogger\)](Result_T_.Print(ILogger) 'IdleOfTheAgesLib\.Result\<T\>\.Print\(IdleOfTheAgesLib\.ILogger\)') | Prints the resulting object to a target\. |
| [ThrowIfInvalid\(\)](Result_T_.ThrowIfInvalid() 'IdleOfTheAgesLib\.Result\<T\>\.ThrowIfInvalid\(\)') | Throws an exception if the [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') object is in an invalid state\. |
| [To&lt;TOther&gt;\(TOther\)](Result_T_.To_TOther_(TOther) 'IdleOfTheAgesLib\.Result\<T\>\.To\<TOther\>\(TOther\)') | Casts a result to a result of a different type, while retaining any errors\. |
| [ToString\(\)](Result_T_.ToString() 'IdleOfTheAgesLib\.Result\<T\>\.ToString\(\)') | Returns a string that represents the current object\. |

| Operators | |
| :--- | :--- |
| [implicit operator bool\(Result&lt;T&gt;\)](Result_T_.implicitoperatorbool(Result_T_) 'IdleOfTheAgesLib\.Result\<T\>\.op\_Implicit bool\(IdleOfTheAgesLib\.Result\<T\>\)') | Implicitly casts a [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') object to a bool\.   This returns [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the call was successful, and [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if something went wrong. |
| [implicit operator Result&lt;T&gt;\(T\)](Result_T_.implicitoperatorResult_T_(T) 'IdleOfTheAgesLib\.Result\<T\>\.op\_Implicit IdleOfTheAgesLib\.Result\<T\>\(T\)') | Implicitly casts a [T](Result_T_#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib\.Result\<T\>\.T') value to a [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')\. |
| [implicit operator T\(Result&lt;T&gt;\)](Result_T_.implicitoperatorT(Result_T_) 'IdleOfTheAgesLib\.Result\<T\>\.op\_Implicit T\(IdleOfTheAgesLib\.Result\<T\>\)') | Implicitly casts a [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') object to a [T](Result_T_#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib\.Result\<T\>\.T')\. |
