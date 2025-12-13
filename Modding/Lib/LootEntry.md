#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Models\.ModJsonData](IdleOfTheAgesLib.Models.ModJsonData 'IdleOfTheAgesLib\.Models\.ModJsonData')

## LootEntry Class

Represents a loot entry within a loot table\.

```csharp
public class LootEntry
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; LootEntry

| Constructors | |
| :--- | :--- |
| [LootEntry\(string, bool, int, Nullable&lt;float&gt;, Nullable&lt;float&gt;, string\)](LootEntry.LootEntry(string,bool,int,Nullable_float_,Nullable_float_,string) 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.LootEntry\(string, bool, int, System\.Nullable\<float\>, System\.Nullable\<float\>, string\)') | Initializes a new instance of the [LootEntry](LootEntry 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry') class\. |

| Properties | |
| :--- | :--- |
| [Action](LootEntry.Action 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Action') | Gets the action that should be performed on the loot entry\. This value defaults to "add"\. \.\.\. |
| [BaseAmount](LootEntry.BaseAmount 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.BaseAmount') | Gets the base amount of items to drop when rolling this entry\. |
| [Guaranteed](LootEntry.Guaranteed 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Guaranteed') | Gets a value indicating whether this entry is a guaranteed drop when checking this loot table\.   If this is [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool'), [Weight](LootEntry.Weight 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Weight') and [Percentage](LootEntry.Percentage 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Percentage') are ignored and this entry doesn't impact the other entries. |
| [ItemID](LootEntry.ItemID 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.ItemID') | Gets the item this entry is representing\. |
| [Percentage](LootEntry.Percentage 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Percentage') | Gets the percentage chance for this entry to drop\.   All entries with a set percentage within a [LootTable](LootTable 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootTable') can potentially drop independently from eachother and entries that have a [Weight](LootEntry.Weight 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Weight').  If this entry is part of a set of which only 1 can drop, use [Weight](LootEntry.Weight 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Weight') instead. |
| [Weight](LootEntry.Weight 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Weight') | Gets the weight for this entry\.   Only 1 entry within a [LootTable](LootTable 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootTable') that have weights can drop.  If this entry can drop regardless of other drops, use [Percentage](LootEntry.Percentage 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootEntry\.Percentage') instead. |
