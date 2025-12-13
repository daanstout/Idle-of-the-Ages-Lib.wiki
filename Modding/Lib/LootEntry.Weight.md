#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Models\.ModJsonData](IdleOfTheAgesLib.Models.ModJsonData 'IdleOfTheAgesLib\.Models\.ModJsonData').[LootEntry](LootEntry 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry')

## LootEntry\.Weight Property

Gets the weight for this entry\.

Only 1 entry within a [LootTable](LootTable 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootTable') that have weights can drop.

If this entry can drop regardless of other drops, use [Percentage](LootEntry.Percentage 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Percentage') instead.

```csharp
public System.Nullable<float> Weight { get; }
```

#### Property Value
[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Single](https://learn.microsoft.com/en-us/dotnet/api/system.single 'System\.Single')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')