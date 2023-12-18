#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Models.ModJsonData](IdleOfTheAgesLib.Models.ModJsonData 'IdleOfTheAgesLib.Models.ModJsonData')

## ItemData Class

An item that can be obtained in the game.

```csharp
public class ItemData : IdleOfTheAgesLib.Models.ModJsonData.ThumbnailDataElement
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [BaseDataElement](BaseDataElement 'IdleOfTheAgesLib.Models.ModJsonData.BaseDataElement') &#129106; [VisisbleDataElement](VisisbleDataElement 'IdleOfTheAgesLib.Models.ModJsonData.VisisbleDataElement') &#129106; [ThumbnailDataElement](ThumbnailDataElement 'IdleOfTheAgesLib.Models.ModJsonData.ThumbnailDataElement') &#129106; ItemData

| Constructors | |
| :--- | :--- |
| [ItemData()](ItemData.ItemData() 'IdleOfTheAgesLib.Models.ModJsonData.ItemData.ItemData()') | Initializes a new instance of the [ItemData](ItemData 'IdleOfTheAgesLib.Models.ModJsonData.ItemData') class. |
| [ItemData(string, string, string, string, SortingOrderData, string, string, int, Dictionary&lt;string,object&gt;, string, string, bool, string)](ItemData.ItemData(string,string,string,string,SortingOrderData,string,string,int,Dictionary_string,object_,string,string,bool,string) 'IdleOfTheAgesLib.Models.ModJsonData.ItemData.ItemData(string, string, string, string, IdleOfTheAgesLib.Models.ModJsonData.SortingOrderData, string, string, int, System.Collections.Generic.Dictionary<string,object>, string, string, bool, string)') | Initializes a new instance of the [ItemData](ItemData 'IdleOfTheAgesLib.Models.ModJsonData.ItemData') class. |

| Properties | |
| :--- | :--- |
| [Category](ItemData.Category 'IdleOfTheAgesLib.Models.ModJsonData.ItemData.Category') | Gets the category of this item.<br/><br/><br/>This is used for searching. |
| [DescriptionKey](ItemData.DescriptionKey 'IdleOfTheAgesLib.Models.ModJsonData.ItemData.DescriptionKey') | Gets the key to the description of the item. |
| [Metadata](ItemData.Metadata 'IdleOfTheAgesLib.Models.ModJsonData.ItemData.Metadata') | Gets metadata for this item. |
| [RequiredForCompletion](ItemData.RequiredForCompletion 'IdleOfTheAgesLib.Models.ModJsonData.ItemData.RequiredForCompletion') | Gets a value indicating whether whether this item is required for completing the game. |
| [SellPrice](ItemData.SellPrice 'IdleOfTheAgesLib.Models.ModJsonData.ItemData.SellPrice') | Gets the sell price of this item. |
| [Tag](ItemData.Tag 'IdleOfTheAgesLib.Models.ModJsonData.ItemData.Tag') | Gets the item's tag. This indicates what type of item it is and is used for things such as storage and equipping. |
| [Type](ItemData.Type 'IdleOfTheAgesLib.Models.ModJsonData.ItemData.Type') | Gets the type of item this is.<br/><br/><br/>This is used for searching. |
