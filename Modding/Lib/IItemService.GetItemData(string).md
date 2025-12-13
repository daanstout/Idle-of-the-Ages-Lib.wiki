#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Inventory](IdleOfTheAgesLib.Inventory 'IdleOfTheAgesLib\.Inventory').[IItemService](IItemService 'IdleOfTheAgesLib\.Inventory\.IItemService')

## IItemService\.GetItemData\(string\) Method

Obtains the item data for an item\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.Models.ModJsonData.ItemData> GetItemData(string itemID);
```
#### Parameters

<a name='IdleOfTheAgesLib.Inventory.IItemService.GetItemData(string).itemID'></a>

`itemID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The item ID to obtain the item data for\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[ItemData](ItemData 'IdleOfTheAgesLib\.Models\.ModJsonData\.ItemData')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The item data for the item\.