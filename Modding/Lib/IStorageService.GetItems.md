#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Inventory](IdleOfTheAgesLib.Inventory 'IdleOfTheAgesLib\.Inventory').[IStorageService](IStorageService 'IdleOfTheAgesLib\.Inventory\.IStorageService')

## IStorageService\.GetItems Method

| Overloads | |
| :--- | :--- |
| [GetItems\(\)](IStorageService.GetItems#IdleOfTheAgesLib.Inventory.IStorageService.GetItems() 'IdleOfTheAgesLib\.Inventory\.IStorageService\.GetItems\(\)') | Gets all the items in the player's storage\. |
| [GetItems&lt;TGroup&gt;\(\)](IStorageService.GetItems#IdleOfTheAgesLib.Inventory.IStorageService.GetItems_TGroup_() 'IdleOfTheAgesLib\.Inventory\.IStorageService\.GetItems\<TGroup\>\(\)') | Gets all the items in the player's storage that are stored in the given storage group\. |

<a name='IdleOfTheAgesLib.Inventory.IStorageService.GetItems()'></a>

## IStorageService\.GetItems\(\) Method

Gets all the items in the player's storage\.

```csharp
System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Inventory.IItemStack> GetItems();
```

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IItemStack](IItemStack 'IdleOfTheAgesLib\.Inventory\.IItemStack')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
An enumerable with all the items\.

<a name='IdleOfTheAgesLib.Inventory.IStorageService.GetItems_TGroup_()'></a>

## IStorageService\.GetItems\<TGroup\>\(\) Method

Gets all the items in the player's storage that are stored in the given storage group\.

```csharp
System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Inventory.IItemStack> GetItems<TGroup>()
    where TGroup : IdleOfTheAgesLib.Inventory.IStorageGroup;
```
#### Type parameters

<a name='IdleOfTheAgesLib.Inventory.IStorageService.GetItems_TGroup_().TGroup'></a>

`TGroup`

The storage group to get the items from\.

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IItemStack](IItemStack 'IdleOfTheAgesLib\.Inventory\.IItemStack')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
An enumerable with all the items\.