#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Statistics](IdleOfTheAgesLib.Statistics 'IdleOfTheAgesLib\.Statistics').[IStatisticsService](IStatisticsService 'IdleOfTheAgesLib\.Statistics\.IStatisticsService')

## IStatisticsService\.Decrement\(string, bool\) Method

Decrements the numeric value behind the statistic\.

```csharp
IdleOfTheAgesLib.Result Decrement(string statistic, bool createIfMissing=true);
```
#### Parameters

<a name='IdleOfTheAgesLib.Statistics.IStatisticsService.Decrement(string,bool).statistic'></a>

`statistic` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The statistic to decrement\.

<a name='IdleOfTheAgesLib.Statistics.IStatisticsService.Decrement(string,bool).createIfMissing'></a>

`createIfMissing` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

If [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool'), creates an entry for the statistic if it hasn't been added yet\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the statistic was succesfully decremented\.