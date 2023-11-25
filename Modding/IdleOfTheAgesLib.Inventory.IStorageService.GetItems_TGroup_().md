#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.Inventory](IdleOfTheAgesLib.Inventory.md 'IdleOfTheAgesLib.Inventory').[IStorageService](IdleOfTheAgesLib.Inventory.IStorageService.md 'IdleOfTheAgesLib.Inventory.IStorageService')

## IStorageService.GetItems<TGroup>() Method

Gets all the items in the player's storage that are stored in the given storage group.

```csharp
System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Inventory.IItemStack> GetItems<TGroup>()
    where TGroup : IdleOfTheAgesLib.Inventory.IStorageGroup;
```
#### Type parameters

<a name='IdleOfTheAgesLib.Inventory.IStorageService.GetItems_TGroup_().TGroup'></a>

`TGroup`

The storage group to get the items from.

#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[IItemStack](IdleOfTheAgesLib.Inventory.IItemStack.md 'IdleOfTheAgesLib.Inventory.IItemStack')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An enumerable with all the items.