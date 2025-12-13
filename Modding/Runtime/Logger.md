#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Services](IdleOfTheAgesRuntime.Services 'IdleOfTheAgesRuntime\.Services')

## Logger Class

A logger that logs to all loggers that have been registered\.

```csharp
public class Logger : IdleOfTheAgesLib.ILogger
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; Logger

Implements [IdleOfTheAgesLib\.ILogger](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.ilogger 'IdleOfTheAgesLib\.ILogger')

| Constructors | |
| :--- | :--- |
| [Logger\(IServiceLibrary\)](Logger.Logger(IServiceLibrary) 'IdleOfTheAgesRuntime\.Services\.Logger\.Logger\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)') | Initializes a new instance of the [Logger](Logger 'IdleOfTheAgesRuntime\.Services\.Logger') class\. |

| Properties | |
| :--- | :--- |
| [Namespace](Logger.Namespace 'IdleOfTheAgesRuntime\.Services\.Logger\.Namespace') | Gets the namespace the logger logs to\. |

| Methods | |
| :--- | :--- |
| [Error\(string, object\[\]\)](Logger.Error(string,object[]) 'IdleOfTheAgesRuntime\.Services\.Logger\.Error\(string, object\[\]\)') | Logs an error to the logger\. |
| [Info\(string, object\[\]\)](Logger.Info(string,object[]) 'IdleOfTheAgesRuntime\.Services\.Logger\.Info\(string, object\[\]\)') | Logs a message to the logger\. |
| [LogResult\(Result\)](Logger.LogResult#IdleOfTheAgesRuntime.Services.Logger.LogResult(IdleOfTheAgesLib.Result) 'IdleOfTheAgesRuntime\.Services\.Logger\.LogResult\(IdleOfTheAgesLib\.Result\)') | Logs a [IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result') object to the logger\. |
| [LogResult&lt;T&gt;\(Result&lt;T&gt;\)](Logger.LogResult#IdleOfTheAgesRuntime.Services.Logger.LogResult_T_(IdleOfTheAgesLib.Result_T_) 'IdleOfTheAgesRuntime\.Services\.Logger\.LogResult\<T\>\(IdleOfTheAgesLib\.Result\<T\>\)') | Logs a [IdleOfTheAgesLib\.Result&lt;&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1') object to the logger\. |
| [Warning\(string, object\[\]\)](Logger.Warning(string,object[]) 'IdleOfTheAgesRuntime\.Services\.Logger\.Warning\(string, object\[\]\)') | Logs a warning to the logger\. |
