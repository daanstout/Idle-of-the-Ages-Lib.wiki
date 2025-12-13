#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Inventory](IdleOfTheAgesLib.Inventory 'IdleOfTheAgesLib\.Inventory')

## IStorageService Interface

Keeps track of all the items in the storage\.

```csharp
public interface IStorageService
```

| Methods | |
| :--- | :--- |
| [AddItem&lt;TGroup&gt;\(string, int\)](IStorageService.AddItem_TGroup_(string,int) 'IdleOfTheAgesLib\.Inventory\.IStorageService\.AddItem\<TGroup\>\(string, int\)') | Adds an item to the player's storage\. |
| [ContainsItem&lt;TGroup&gt;\(string\)](IStorageService.ContainsItem_TGroup_(string) 'IdleOfTheAgesLib\.Inventory\.IStorageService\.ContainsItem\<TGroup\>\(string\)') | Checks to see if an item with the provided ID exists within the storage\. |
| [GetItem&lt;TGroup&gt;\(string\)](IStorageService.GetItem_TGroup_(string) 'IdleOfTheAgesLib\.Inventory\.IStorageService\.GetItem\<TGroup\>\(string\)') | Gets an item from the storage\. |
| [GetItems\(\)](IStorageService.GetItems#IdleOfTheAgesLib.Inventory.IStorageService.GetItems() 'IdleOfTheAgesLib\.Inventory\.IStorageService\.GetItems\(\)') | Gets all the items in the player's storage\. |
| [GetItems&lt;TGroup&gt;\(\)](IStorageService.GetItems#IdleOfTheAgesLib.Inventory.IStorageService.GetItems_TGroup_() 'IdleOfTheAgesLib\.Inventory\.IStorageService\.GetItems\<TGroup\>\(\)') | Gets all the items in the player's storage that are stored in the given storage group\. |
