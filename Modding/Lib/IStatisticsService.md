#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Statistics](IdleOfTheAgesLib.Statistics 'IdleOfTheAgesLib\.Statistics')

## IStatisticsService Interface

A service to record statistics to\.

```csharp
public interface IStatisticsService
```

| Methods | |
| :--- | :--- |
| [Add\(string, int, bool\)](IStatisticsService.Add(string,int,bool) 'IdleOfTheAgesLib\.Statistics\.IStatisticsService\.Add\(string, int, bool\)') | Adds a numeric value of a statistic\. If a negative value is given, it is decremented\. |
| [Decrement\(string, bool\)](IStatisticsService.Decrement(string,bool) 'IdleOfTheAgesLib\.Statistics\.IStatisticsService\.Decrement\(string, bool\)') | Decrements the numeric value behind the statistic\. |
| [Increment\(string, bool\)](IStatisticsService.Increment(string,bool) 'IdleOfTheAgesLib\.Statistics\.IStatisticsService\.Increment\(string, bool\)') | Increments the numeric value behind the statistic\. |
