#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.Inventory](IdleOfTheAgesLib.Inventory.md 'IdleOfTheAgesLib.Inventory').[IStorageService](IdleOfTheAgesLib.Inventory.IStorageService.md 'IdleOfTheAgesLib.Inventory.IStorageService')

## IStorageService.ContainsItem<TGroup>(string) Method

Checks to see if an item with the provided ID exists within the storage.

```csharp
IdleOfTheAgesLib.Result ContainsItem<TGroup>(string itemID)
    where TGroup : IdleOfTheAgesLib.Inventory.IStorageGroup;
```
#### Type parameters

<a name='IdleOfTheAgesLib.Inventory.IStorageService.ContainsItem_TGroup_(string).TGroup'></a>

`TGroup`

The storage group to look in.
#### Parameters

<a name='IdleOfTheAgesLib.Inventory.IStorageService.ContainsItem_TGroup_(string).itemID'></a>

`itemID` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The ID of the item to obtain.

#### Returns
[Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the item exists, and [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if not.