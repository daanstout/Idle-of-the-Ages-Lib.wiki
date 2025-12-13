#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib')

## Result Class

A result object that can be returned with information\.

```csharp
public class Result : IdleOfTheAgesLib.Result<bool>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') &#129106; Result

| Constructors | |
| :--- | :--- |
| [Result\(bool\)](Result.Result#IdleOfTheAgesLib.Result.Result(bool) 'IdleOfTheAgesLib\.Result\.Result\(bool\)') | Initializes a new instance of the [Result](Result 'IdleOfTheAgesLib\.Result') class\. |
| [Result\(bool, IEnumerable&lt;Error&gt;\)](Result.Result#IdleOfTheAgesLib.Result.Result(bool,System.Collections.Generic.IEnumerable_IdleOfTheAgesLib.Models.Error_) 'IdleOfTheAgesLib\.Result\.Result\(bool, System\.Collections\.Generic\.IEnumerable\<IdleOfTheAgesLib\.Models\.Error\>\)') | Initializes a new instance of the [Result](Result 'IdleOfTheAgesLib\.Result') class\. |

| Operators | |
| :--- | :--- |
| [implicit operator bool\(Result\)](Result.implicitoperatorbool(Result) 'IdleOfTheAgesLib\.Result\.op\_Implicit bool\(IdleOfTheAgesLib\.Result\)') | Implicitly casts a [Result](Result 'IdleOfTheAgesLib\.Result') object to a [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')\. |
| [implicit operator Result\(bool\)](Result.implicitoperatorResult(bool) 'IdleOfTheAgesLib\.Result\.op\_Implicit IdleOfTheAgesLib\.Result\(bool\)') | Implicitly casts a [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean') value to a [Result](Result 'IdleOfTheAgesLib\.Result')\. |
