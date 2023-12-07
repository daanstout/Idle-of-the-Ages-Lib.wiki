#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI 'IdleOfTheAgesLib.UI')

## IPageGroupService Interface

A service to keep track of the [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData')s and [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData')s in the sidebar.

```csharp
public interface IPageGroupService
```

| Methods | |
| :--- | :--- |
| [GetAllPageGroups()](IPageGroupService.GetAllPageGroups() 'IdleOfTheAgesLib.UI.IPageGroupService.GetAllPageGroups()') | Gets all registered [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData'). |
| [GetPage(string)](IPageGroupService.GetPage(string) 'IdleOfTheAgesLib.UI.IPageGroupService.GetPage(string)') | Gets a [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData'). |
| [GetPageGroup(string)](IPageGroupService.GetPageGroup(string) 'IdleOfTheAgesLib.UI.IPageGroupService.GetPageGroup(string)') | Gets a [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData'). |
| [GetPagesInPageGroup(string)](IPageGroupService.GetPagesInPageGroup(string) 'IdleOfTheAgesLib.UI.IPageGroupService.GetPagesInPageGroup(string)') | Gets all registered [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData') within a [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData'). |
| [RegisterPage(PageData)](IPageGroupService.RegisterPage(PageData) 'IdleOfTheAgesLib.UI.IPageGroupService.RegisterPage(IdleOfTheAgesLib.Models.ModJsonData.PageData)') | Registers a [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData'). |
| [RegisterPageGroup(PageGroupData)](IPageGroupService.RegisterPageGroup(PageGroupData) 'IdleOfTheAgesLib.UI.IPageGroupService.RegisterPageGroup(IdleOfTheAgesLib.Models.ModJsonData.PageGroupData)') | Registers a [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData'). |
