#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Statistics](IdleOfTheAgesLib.Statistics 'IdleOfTheAgesLib\.Statistics').[IStatisticsService](IStatisticsService 'IdleOfTheAgesLib\.Statistics\.IStatisticsService')

## IStatisticsService\.Add\(string, int, bool\) Method

Adds a numeric value of a statistic\. If a negative value is given, it is decremented\.

```csharp
IdleOfTheAgesLib.Result Add(string statistic, int value, bool createIfMissing=true);
```
#### Parameters

<a name='IdleOfTheAgesLib.Statistics.IStatisticsService.Add(string,int,bool).statistic'></a>

`statistic` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The statistic to add the value to\.

<a name='IdleOfTheAgesLib.Statistics.IStatisticsService.Add(string,int,bool).value'></a>

`value` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The value to add\.

<a name='IdleOfTheAgesLib.Statistics.IStatisticsService.Add(string,int,bool).createIfMissing'></a>

`createIfMissing` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

If [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool'), creates an entry for the statistic if it hasn't been added yet\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the statistic was succesfully adjusted\.