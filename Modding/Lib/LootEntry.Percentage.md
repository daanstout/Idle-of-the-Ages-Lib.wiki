#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Models\.ModJsonData](IdleOfTheAgesLib.Models.ModJsonData 'IdleOfTheAgesLib\.Models\.ModJsonData').[LootEntry](LootEntry 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry')

## LootEntry\.Percentage Property

Gets the percentage chance for this entry to drop\.

All entries with a set percentage within a [LootTable](LootTable 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootTable') can potentially drop independently from eachother and entries that have a [Weight](LootEntry.Weight 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Weight').

If this entry is part of a set of which only 1 can drop, use [Weight](LootEntry.Weight 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Weight') instead.

```csharp
public System.Nullable<float> Percentage { get; }
```

#### Property Value
[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Single](https://learn.microsoft.com/en-us/dotnet/api/system.single 'System\.Single')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')