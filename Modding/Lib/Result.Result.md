#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib').[Result](Result 'IdleOfTheAgesLib\.Result')

## Result Constructors

| Overloads | |
| :--- | :--- |
| [Result\(bool\)](Result.Result#IdleOfTheAgesLib.Result.Result(bool) 'IdleOfTheAgesLib\.Result\.Result\(bool\)') | Initializes a new instance of the [Result](Result 'IdleOfTheAgesLib\.Result') class\. |
| [Result\(bool, IEnumerable&lt;Error&gt;\)](Result.Result#IdleOfTheAgesLib.Result.Result(bool,System.Collections.Generic.IEnumerable_IdleOfTheAgesLib.Models.Error_) 'IdleOfTheAgesLib\.Result\.Result\(bool, System\.Collections\.Generic\.IEnumerable\<IdleOfTheAgesLib\.Models\.Error\>\)') | Initializes a new instance of the [Result](Result 'IdleOfTheAgesLib\.Result') class\. |

<a name='IdleOfTheAgesLib.Result.Result(bool)'></a>

## Result\(bool\) Constructor

Initializes a new instance of the [Result](Result 'IdleOfTheAgesLib\.Result') class\.

```csharp
public Result(bool value);
```
#### Parameters

<a name='IdleOfTheAgesLib.Result.Result(bool).value'></a>

`value` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether or not the call was a success\.

<a name='IdleOfTheAgesLib.Result.Result(bool,System.Collections.Generic.IEnumerable_IdleOfTheAgesLib.Models.Error_)'></a>

## Result\(bool, IEnumerable\<Error\>\) Constructor

Initializes a new instance of the [Result](Result 'IdleOfTheAgesLib\.Result') class\.

```csharp
public Result(bool value, System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Models.Error> errors);
```
#### Parameters

<a name='IdleOfTheAgesLib.Result.Result(bool,System.Collections.Generic.IEnumerable_IdleOfTheAgesLib.Models.Error_).value'></a>

`value` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether or not the call was a success\.

<a name='IdleOfTheAgesLib.Result.Result(bool,System.Collections.Generic.IEnumerable_IdleOfTheAgesLib.Models.Error_).errors'></a>

`errors` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[Error](Error 'IdleOfTheAgesLib\.Models\.Error')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The errors that occured\.