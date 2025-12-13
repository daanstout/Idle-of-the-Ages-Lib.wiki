#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib').[Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')

## Result\<T\> Constructors

| Overloads | |
| :--- | :--- |
| [Result\(T\)](Result_T_.Result_T_#IdleOfTheAgesLib.Result_T_.Result(T) 'IdleOfTheAgesLib\.Result\<T\>\.Result\(T\)') | Initializes a new instance of the [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') class\. |
| [Result\(T, IEnumerable&lt;Error&gt;\)](Result_T_.Result_T_#IdleOfTheAgesLib.Result_T_.Result(T,System.Collections.Generic.IEnumerable_IdleOfTheAgesLib.Models.Error_) 'IdleOfTheAgesLib\.Result\<T\>\.Result\(T, System\.Collections\.Generic\.IEnumerable\<IdleOfTheAgesLib\.Models\.Error\>\)') | Initializes a new instance of the [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') class\. |

<a name='IdleOfTheAgesLib.Result_T_.Result(T)'></a>

## Result\(T\) Constructor

Initializes a new instance of the [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') class\.

```csharp
public Result(T? value);
```
#### Parameters

<a name='IdleOfTheAgesLib.Result_T_.Result(T).value'></a>

`value` [T](Result_T_#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib\.Result\<T\>\.T')

The target object\.

<a name='IdleOfTheAgesLib.Result_T_.Result(T,System.Collections.Generic.IEnumerable_IdleOfTheAgesLib.Models.Error_)'></a>

## Result\(T, IEnumerable\<Error\>\) Constructor

Initializes a new instance of the [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') class\.

```csharp
public Result(T? value, System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Models.Error> errors);
```
#### Parameters

<a name='IdleOfTheAgesLib.Result_T_.Result(T,System.Collections.Generic.IEnumerable_IdleOfTheAgesLib.Models.Error_).value'></a>

`value` [T](Result_T_#IdleOfTheAgesLib.Result_T_.T 'IdleOfTheAgesLib\.Result\<T\>\.T')

The target object\.

<a name='IdleOfTheAgesLib.Result_T_.Result(T,System.Collections.Generic.IEnumerable_IdleOfTheAgesLib.Models.Error_).errors'></a>

`errors` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[Error](Error 'IdleOfTheAgesLib\.Models\.Error')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The errors that occured\.