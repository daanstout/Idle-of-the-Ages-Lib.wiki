#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Inventory](IdleOfTheAgesLib.Inventory 'IdleOfTheAgesLib\.Inventory').[IStorageService](IStorageService 'IdleOfTheAgesLib\.Inventory\.IStorageService')

## IStorageService\.GetItem\<TGroup\>\(string\) Method

Gets an item from the storage\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.Inventory.IItemStack> GetItem<TGroup>(string itemID)
    where TGroup : IdleOfTheAgesLib.Inventory.IStorageGroup;
```
#### Type parameters

<a name='IdleOfTheAgesLib.Inventory.IStorageService.GetItem_TGroup_(string).TGroup'></a>

`TGroup`

The storage group to look in\.
#### Parameters

<a name='IdleOfTheAgesLib.Inventory.IStorageService.GetItem_TGroup_(string).itemID'></a>

`itemID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the item to obtain\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IItemStack](IItemStack 'IdleOfTheAgesLib\.Inventory\.IItemStack')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The requested items\.