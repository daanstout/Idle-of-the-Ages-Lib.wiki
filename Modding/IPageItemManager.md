#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Managers](IdleOfTheAgesLib.UI.Managers 'IdleOfTheAgesLib.UI.Managers')

## IPageItemManager Interface

Manages the [IPageItemElement](IPageItemElement 'IdleOfTheAgesLib.UI.Elements.IPageItemElement').

```csharp
public interface IPageItemManager :
IdleOfTheAgesLib.UI.Managers.IUIManager<IdleOfTheAgesLib.UI.Elements.IPageItemElement>,
IdleOfTheAgesLib.UI.Managers.IUIManager
```

Implements [IdleOfTheAgesLib.UI.Managers.IUIManager&lt;](IUIManager_TElement_ 'IdleOfTheAgesLib.UI.Managers.IUIManager<TElement>')[IPageItemElement](IPageItemElement 'IdleOfTheAgesLib.UI.Elements.IPageItemElement')[&gt;](IUIManager_TElement_ 'IdleOfTheAgesLib.UI.Managers.IUIManager<TElement>'), [IUIManager](IUIManager 'IdleOfTheAgesLib.UI.Managers.IUIManager')

| Methods | |
| :--- | :--- |
| [InjectPageData(PageData)](IPageItemManager.InjectPageData(PageData) 'IdleOfTheAgesLib.UI.Managers.IPageItemManager.InjectPageData(IdleOfTheAgesLib.Models.ModJsonData.PageData)') | Injects Page Data into the manager. |

| Events | |
| :--- | :--- |
| [PageItemClickedEvent](IPageItemManager.PageItemClickedEvent 'IdleOfTheAgesLib.UI.Managers.IPageItemManager.PageItemClickedEvent') | An event that gets fired when the item gets clicked on. |
