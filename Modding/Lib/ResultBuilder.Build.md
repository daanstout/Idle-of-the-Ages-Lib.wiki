#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Models](IdleOfTheAgesLib.Models 'IdleOfTheAgesLib\.Models').[ResultBuilder](ResultBuilder 'IdleOfTheAgesLib\.Models\.ResultBuilder')

## ResultBuilder\.Build Method

| Overloads | |
| :--- | :--- |
| [Build\(\)](ResultBuilder.Build#IdleOfTheAgesLib.Models.ResultBuilder.Build() 'IdleOfTheAgesLib\.Models\.ResultBuilder\.Build\(\)') | Builds the result object\. |
| [Build&lt;T&gt;\(T\)](ResultBuilder.Build#IdleOfTheAgesLib.Models.ResultBuilder.Build_T_(T) 'IdleOfTheAgesLib\.Models\.ResultBuilder\.Build\<T\>\(T\)') | Builds the result object\. |

<a name='IdleOfTheAgesLib.Models.ResultBuilder.Build()'></a>

## ResultBuilder\.Build\(\) Method

Builds the result object\.

```csharp
public IdleOfTheAgesLib.Result Build();
```

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
The created Result object\.

<a name='IdleOfTheAgesLib.Models.ResultBuilder.Build_T_(T)'></a>

## ResultBuilder\.Build\<T\>\(T\) Method

Builds the result object\.

```csharp
public IdleOfTheAgesLib.Result<T> Build<T>(T result);
```
#### Type parameters

<a name='IdleOfTheAgesLib.Models.ResultBuilder.Build_T_(T).T'></a>

`T`

The type of the object returned by the function\.
#### Parameters

<a name='IdleOfTheAgesLib.Models.ResultBuilder.Build_T_(T).result'></a>

`result` [T](ResultBuilder#IdleOfTheAgesLib.Models.ResultBuilder.Build_T_(T).T 'IdleOfTheAgesLib\.Models\.ResultBuilder\.Build\<T\>\(T\)\.T')

The result of the operation\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[T](ResultBuilder#IdleOfTheAgesLib.Models.ResultBuilder.Build_T_(T).T 'IdleOfTheAgesLib\.Models\.ResultBuilder\.Build\<T\>\(T\)\.T')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The created Result object\.