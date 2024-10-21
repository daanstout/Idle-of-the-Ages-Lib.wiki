#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Models.ModJsonData](IdleOfTheAgesLib.Models.ModJsonData 'IdleOfTheAgesLib.Models.ModJsonData').[LootEntry](LootEntry 'IdleOfTheAgesLib.Models.ModJsonData.LootEntry')

## LootEntry(string, bool, int, Nullable<float>, Nullable<float>, string) Constructor

Initializes a new instance of the [LootEntry](LootEntry 'IdleOfTheAgesLib.Models.ModJsonData.LootEntry') class.

```csharp
public LootEntry(string itemID, bool guaranteed, int baseAmount, System.Nullable<float> weight, System.Nullable<float> percentage, string action);
```
#### Parameters

<a name='IdleOfTheAgesLib.Models.ModJsonData.LootEntry.LootEntry(string,bool,int,System.Nullable_float_,System.Nullable_float_,string).itemID'></a>

`itemID` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The ID of the item this entry should drop.

<a name='IdleOfTheAgesLib.Models.ModJsonData.LootEntry.LootEntry(string,bool,int,System.Nullable_float_,System.Nullable_float_,string).guaranteed'></a>

`guaranteed` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Whether the item is a guaranteed drop.

<a name='IdleOfTheAgesLib.Models.ModJsonData.LootEntry.LootEntry(string,bool,int,System.Nullable_float_,System.Nullable_float_,string).baseAmount'></a>

`baseAmount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The base amount of the item to drop.

<a name='IdleOfTheAgesLib.Models.ModJsonData.LootEntry.LootEntry(string,bool,int,System.Nullable_float_,System.Nullable_float_,string).weight'></a>

`weight` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')

The weigth of the drop.

<a name='IdleOfTheAgesLib.Models.ModJsonData.LootEntry.LootEntry(string,bool,int,System.Nullable_float_,System.Nullable_float_,string).percentage'></a>

`percentage` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')

The percentage chance this item drops.

<a name='IdleOfTheAgesLib.Models.ModJsonData.LootEntry.LootEntry(string,bool,int,System.Nullable_float_,System.Nullable_float_,string).action'></a>

`action` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The action that should be applied.