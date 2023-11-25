#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.Inventory](IdleOfTheAgesLib.Inventory.md 'IdleOfTheAgesLib.Inventory').[IItemService](IdleOfTheAgesLib.Inventory.IItemService.md 'IdleOfTheAgesLib.Inventory.IItemService')

## IItemService.GetItemData(string) Method

Obtains the item data for an item.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.Models.ModJsonData.ItemData> GetItemData(string itemID);
```
#### Parameters

<a name='IdleOfTheAgesLib.Inventory.IItemService.GetItemData(string).itemID'></a>

`itemID` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The item ID to obtain the item data for.

#### Returns
[IdleOfTheAgesLib.Result&lt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')[ItemData](IdleOfTheAgesLib.Models.ModJsonData.ItemData.md 'IdleOfTheAgesLib.Models.ModJsonData.ItemData')[&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')  
The item data for the item.