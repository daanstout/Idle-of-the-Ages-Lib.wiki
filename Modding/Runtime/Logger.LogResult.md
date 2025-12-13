#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Services](IdleOfTheAgesRuntime.Services 'IdleOfTheAgesRuntime\.Services').[Logger](Logger 'IdleOfTheAgesRuntime\.Services\.Logger')

## Logger\.LogResult Method

| Overloads | |
| :--- | :--- |
| [LogResult\(Result\)](Logger.LogResult#IdleOfTheAgesRuntime.Services.Logger.LogResult(IdleOfTheAgesLib.Result) 'IdleOfTheAgesRuntime\.Services\.Logger\.LogResult\(IdleOfTheAgesLib\.Result\)') | Logs a [IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result') object to the logger\. |
| [LogResult&lt;T&gt;\(Result&lt;T&gt;\)](Logger.LogResult#IdleOfTheAgesRuntime.Services.Logger.LogResult_T_(IdleOfTheAgesLib.Result_T_) 'IdleOfTheAgesRuntime\.Services\.Logger\.LogResult\<T\>\(IdleOfTheAgesLib\.Result\<T\>\)') | Logs a [IdleOfTheAgesLib\.Result&lt;&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1') object to the logger\. |

<a name='IdleOfTheAgesRuntime.Services.Logger.LogResult(IdleOfTheAgesLib.Result)'></a>

## Logger\.LogResult\(Result\) Method

Logs a [IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result') object to the logger\.

```csharp
public void LogResult(IdleOfTheAgesLib.Result result);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.Services.Logger.LogResult(IdleOfTheAgesLib.Result).result'></a>

`result` [IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result')

The [IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result') object to log\.

Implements [LogResult\(Result\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.ilogger.logresult#idleoftheageslib-ilogger-logresult(idleoftheageslib-result) 'IdleOfTheAgesLib\.ILogger\.LogResult\(IdleOfTheAgesLib\.Result\)')

<a name='IdleOfTheAgesRuntime.Services.Logger.LogResult_T_(IdleOfTheAgesLib.Result_T_)'></a>

## Logger\.LogResult\<T\>\(Result\<T\>\) Method

Logs a [IdleOfTheAgesLib\.Result&lt;&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1') object to the logger\.

```csharp
public void LogResult<T>(IdleOfTheAgesLib.Result<T> result);
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.Services.Logger.LogResult_T_(IdleOfTheAgesLib.Result_T_).T'></a>

`T`

The type of the object that the [IdleOfTheAgesLib\.Result&lt;&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1') contains\.
#### Parameters

<a name='IdleOfTheAgesRuntime.Services.Logger.LogResult_T_(IdleOfTheAgesLib.Result_T_).result'></a>

`result` [IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[T](Logger#IdleOfTheAgesRuntime.Services.Logger.LogResult_T_(IdleOfTheAgesLib.Result_T_).T 'IdleOfTheAgesRuntime\.Services\.Logger\.LogResult\<T\>\(IdleOfTheAgesLib\.Result\<T\>\)\.T')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')

The [IdleOfTheAgesLib\.Result&lt;&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1') object to log\.

Implements [LogResult&lt;T&gt;\(Result&lt;T&gt;\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.ilogger.logresult--1#idleoftheageslib-ilogger-logresult--1(idleoftheageslib-result{--0}) 'IdleOfTheAgesLib\.ILogger\.LogResult\`\`1\(IdleOfTheAgesLib\.Result\{\`\`0\}\)')