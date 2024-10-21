#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Statistics](IdleOfTheAgesLib.Statistics 'IdleOfTheAgesLib.Statistics').[IStatisticsService](IStatisticsService 'IdleOfTheAgesLib.Statistics.IStatisticsService')

## IStatisticsService.Increment(string, bool) Method

Increments the numeric value behind the statistic.

```csharp
IdleOfTheAgesLib.Result Increment(string statistic, bool createIfMissing=true);
```
#### Parameters

<a name='IdleOfTheAgesLib.Statistics.IStatisticsService.Increment(string,bool).statistic'></a>

`statistic` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The statistic to increment.

<a name='IdleOfTheAgesLib.Statistics.IStatisticsService.Increment(string,bool).createIfMissing'></a>

`createIfMissing` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

If [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool'), creates an entry for the statistic if it hasn't been added yet.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the statistic was succesfully incremented.