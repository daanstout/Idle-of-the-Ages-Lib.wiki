#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib').[ILogger](ILogger 'IdleOfTheAgesLib\.ILogger')

## ILogger\.LogResult Method

| Overloads | |
| :--- | :--- |
| [LogResult\(Result\)](ILogger.LogResult#IdleOfTheAgesLib.ILogger.LogResult(IdleOfTheAgesLib.Result) 'IdleOfTheAgesLib\.ILogger\.LogResult\(IdleOfTheAgesLib\.Result\)') | Logs a [Result](Result 'IdleOfTheAgesLib\.Result') object to the logger\. |
| [LogResult&lt;T&gt;\(Result&lt;T&gt;\)](ILogger.LogResult#IdleOfTheAgesLib.ILogger.LogResult_T_(IdleOfTheAgesLib.Result_T_) 'IdleOfTheAgesLib\.ILogger\.LogResult\<T\>\(IdleOfTheAgesLib\.Result\<T\>\)') | Logs a [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') object to the logger\. |

<a name='IdleOfTheAgesLib.ILogger.LogResult(IdleOfTheAgesLib.Result)'></a>

## ILogger\.LogResult\(Result\) Method

Logs a [Result](Result 'IdleOfTheAgesLib\.Result') object to the logger\.

```csharp
void LogResult(IdleOfTheAgesLib.Result result);
```
#### Parameters

<a name='IdleOfTheAgesLib.ILogger.LogResult(IdleOfTheAgesLib.Result).result'></a>

`result` [Result](Result 'IdleOfTheAgesLib\.Result')

The [Result](Result 'IdleOfTheAgesLib\.Result') object to log\.

<a name='IdleOfTheAgesLib.ILogger.LogResult_T_(IdleOfTheAgesLib.Result_T_)'></a>

## ILogger\.LogResult\<T\>\(Result\<T\>\) Method

Logs a [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') object to the logger\.

```csharp
void LogResult<T>(IdleOfTheAgesLib.Result<T> result);
```
#### Type parameters

<a name='IdleOfTheAgesLib.ILogger.LogResult_T_(IdleOfTheAgesLib.Result_T_).T'></a>

`T`

The type of the object that the [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') contains\.
#### Parameters

<a name='IdleOfTheAgesLib.ILogger.LogResult_T_(IdleOfTheAgesLib.Result_T_).result'></a>

`result` [IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[T](ILogger#IdleOfTheAgesLib.ILogger.LogResult_T_(IdleOfTheAgesLib.Result_T_).T 'IdleOfTheAgesLib\.ILogger\.LogResult\<T\>\(IdleOfTheAgesLib\.Result\<T\>\)\.T')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')

The [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') object to log\.