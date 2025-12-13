#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Models](IdleOfTheAgesLib.Models 'IdleOfTheAgesLib\.Models').[ResultBuilder](ResultBuilder 'IdleOfTheAgesLib\.Models\.ResultBuilder')

## ResultBuilder\.AddResult Method

| Overloads | |
| :--- | :--- |
| [AddResult\(Result\)](ResultBuilder.AddResult#IdleOfTheAgesLib.Models.ResultBuilder.AddResult(IdleOfTheAgesLib.Result) 'IdleOfTheAgesLib\.Models\.ResultBuilder\.AddResult\(IdleOfTheAgesLib\.Result\)') | Adds the errors of a [Result](Result 'IdleOfTheAgesLib\.Result') object to this result\. |
| [AddResult&lt;T&gt;\(Result&lt;T&gt;\)](ResultBuilder.AddResult#IdleOfTheAgesLib.Models.ResultBuilder.AddResult_T_(IdleOfTheAgesLib.Result_T_) 'IdleOfTheAgesLib\.Models\.ResultBuilder\.AddResult\<T\>\(IdleOfTheAgesLib\.Result\<T\>\)') | Adds the errors of a [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') object to this result\. |

<a name='IdleOfTheAgesLib.Models.ResultBuilder.AddResult(IdleOfTheAgesLib.Result)'></a>

## ResultBuilder\.AddResult\(Result\) Method

Adds the errors of a [Result](Result 'IdleOfTheAgesLib\.Result') object to this result\.

```csharp
public void AddResult(IdleOfTheAgesLib.Result result);
```
#### Parameters

<a name='IdleOfTheAgesLib.Models.ResultBuilder.AddResult(IdleOfTheAgesLib.Result).result'></a>

`result` [Result](Result 'IdleOfTheAgesLib\.Result')

The result to incorporate\.

<a name='IdleOfTheAgesLib.Models.ResultBuilder.AddResult_T_(IdleOfTheAgesLib.Result_T_)'></a>

## ResultBuilder\.AddResult\<T\>\(Result\<T\>\) Method

Adds the errors of a [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') object to this result\.

```csharp
public void AddResult<T>(IdleOfTheAgesLib.Result<T> result);
```
#### Type parameters

<a name='IdleOfTheAgesLib.Models.ResultBuilder.AddResult_T_(IdleOfTheAgesLib.Result_T_).T'></a>

`T`

The type the result object stores\.
#### Parameters

<a name='IdleOfTheAgesLib.Models.ResultBuilder.AddResult_T_(IdleOfTheAgesLib.Result_T_).result'></a>

`result` [IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[T](ResultBuilder#IdleOfTheAgesLib.Models.ResultBuilder.AddResult_T_(IdleOfTheAgesLib.Result_T_).T 'IdleOfTheAgesLib\.Models\.ResultBuilder\.AddResult\<T\>\(IdleOfTheAgesLib\.Result\<T\>\)\.T')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')

The [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') to incorporate\.