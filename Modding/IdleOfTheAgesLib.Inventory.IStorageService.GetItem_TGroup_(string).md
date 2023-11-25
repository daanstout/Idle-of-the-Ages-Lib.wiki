#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.Inventory](IdleOfTheAgesLib.Inventory.md 'IdleOfTheAgesLib.Inventory').[IStorageService](IdleOfTheAgesLib.Inventory.IStorageService.md 'IdleOfTheAgesLib.Inventory.IStorageService')

## IStorageService.GetItem<TGroup>(string) Method

Gets an item from the storage.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.Inventory.IItemStack> GetItem<TGroup>(string itemID)
    where TGroup : IdleOfTheAgesLib.Inventory.IStorageGroup;
```
#### Type parameters

<a name='IdleOfTheAgesLib.Inventory.IStorageService.GetItem_TGroup_(string).TGroup'></a>

`TGroup`

The storage group to look in.
#### Parameters

<a name='IdleOfTheAgesLib.Inventory.IStorageService.GetItem_TGroup_(string).itemID'></a>

`itemID` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The ID of the item to obtain.

#### Returns
[IdleOfTheAgesLib.Result&lt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')[IItemStack](IdleOfTheAgesLib.Inventory.IItemStack.md 'IdleOfTheAgesLib.Inventory.IItemStack')[&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')  
The requested items.