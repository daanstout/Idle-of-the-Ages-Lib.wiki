#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Inventory](IdleOfTheAgesLib.Inventory 'IdleOfTheAgesLib\.Inventory').[IStorageService](IStorageService 'IdleOfTheAgesLib\.Inventory\.IStorageService')

## IStorageService\.AddItem\<TGroup\>\(string, int\) Method

Adds an item to the player's storage\.

```csharp
IdleOfTheAgesLib.Result AddItem<TGroup>(string itemID, int count=1)
    where TGroup : IdleOfTheAgesLib.Inventory.IStorageGroup;
```
#### Type parameters

<a name='IdleOfTheAgesLib.Inventory.IStorageService.AddItem_TGroup_(string,int).TGroup'></a>

`TGroup`

The storage group to add the item to\.
#### Parameters

<a name='IdleOfTheAgesLib.Inventory.IStorageService.AddItem_TGroup_(string,int).itemID'></a>

`itemID` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The item to add to the player's storage\.

<a name='IdleOfTheAgesLib.Inventory.IStorageService.AddItem_TGroup_(string,int).count'></a>

`count` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

How many items to add\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
A [Result](Result 'IdleOfTheAgesLib\.Result') object to check if the call was successful\.