#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Models\.ModJsonData](IdleOfTheAgesLib.Models.ModJsonData 'IdleOfTheAgesLib\.Models\.ModJsonData').[LootEntry](LootEntry 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry')

## LootEntry\.Guaranteed Property

Gets a value indicating whether this entry is a guaranteed drop when checking this loot table\.

If this is [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool'), [Weight](LootEntry.Weight 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Weight') and [Percentage](LootEntry.Percentage 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Percentage') are ignored and this entry doesn't impact the other entries.

```csharp
public bool Guaranteed { get; }
```

#### Property Value
[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')