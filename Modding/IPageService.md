#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI')

## IPageService Interface

A service to keep track of the [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData')s and [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData')s in the sidebar.

```csharp
public interface IPageService
```

| Properties | |
| :--- | :--- |
| [ActivePage](IPageService.ActivePage 'IdleOfTheAgesLib.UI.IPageService.ActivePage') | Gets the ID of the page that is currently active. |

| Methods | |
| :--- | :--- |
| [ChangeActivePage(string)](IPageService.ChangeActivePage(string) 'IdleOfTheAgesLib.UI.IPageService.ChangeActivePage(string)') | Changes the active page that the user is viewing. |
| [GetAllPageGroups()](IPageService.GetAllPageGroups() 'IdleOfTheAgesLib.UI.IPageService.GetAllPageGroups()') | Gets all registered [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData'). |
| [GetPage(string)](IPageService.GetPage(string) 'IdleOfTheAgesLib.UI.IPageService.GetPage(string)') | Gets a [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData'). |
| [GetPageGroup(string)](IPageService.GetPageGroup(string) 'IdleOfTheAgesLib.UI.IPageService.GetPageGroup(string)') | Gets a [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData'). |
| [GetPagesInPageGroup(string)](IPageService.GetPagesInPageGroup(string) 'IdleOfTheAgesLib.UI.IPageService.GetPagesInPageGroup(string)') | Gets all registered [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData') within a [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData'). |
| [RegisterPage(PageData)](IPageService.RegisterPage(PageData) 'IdleOfTheAgesLib.UI.IPageService.RegisterPage(IdleOfTheAgesLib.Models.ModJsonData.PageData)') | Registers a [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData'). |
| [RegisterPageGroup(PageGroupData)](IPageService.RegisterPageGroup(PageGroupData) 'IdleOfTheAgesLib.UI.IPageService.RegisterPageGroup(IdleOfTheAgesLib.Models.ModJsonData.PageGroupData)') | Registers a [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData'). |

| Events | |
| :--- | :--- |
| [OnPageChangedEvent](IPageService.OnPageChangedEvent 'IdleOfTheAgesLib.UI.IPageService.OnPageChangedEvent') | An even that gets fired when the [ActivePage](IPageService.ActivePage 'IdleOfTheAgesLib.UI.IPageService.ActivePage') is changed. |
