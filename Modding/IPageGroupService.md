#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Services](IdleOfTheAgesLib.Services 'IdleOfTheAgesLib.Services')

## IPageGroupService Interface

A service to keep track of the [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData')s and [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData')s in the sidebar.

```csharp
public interface IPageGroupService
```

| Methods | |
| :--- | :--- |
| [GetAllPageGroups()](IPageGroupService.GetAllPageGroups() 'IdleOfTheAgesLib.Services.IPageGroupService.GetAllPageGroups()') | Gets all registered [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData'). |
| [GetPage(string)](IPageGroupService.GetPage(string) 'IdleOfTheAgesLib.Services.IPageGroupService.GetPage(string)') | Gets a [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData'). |
| [GetPageGroup(string)](IPageGroupService.GetPageGroup(string) 'IdleOfTheAgesLib.Services.IPageGroupService.GetPageGroup(string)') | Gets a [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData'). |
| [GetPagesInPageGroup(string)](IPageGroupService.GetPagesInPageGroup(string) 'IdleOfTheAgesLib.Services.IPageGroupService.GetPagesInPageGroup(string)') | Gets all registered [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData') within a [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData'). |
| [RegisterPage(PageData)](IPageGroupService.RegisterPage(PageData) 'IdleOfTheAgesLib.Services.IPageGroupService.RegisterPage(IdleOfTheAgesLib.Models.ModJsonData.PageData)') | Registers a [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData'). |
| [RegisterPageGroup(PageGroupData)](IPageGroupService.RegisterPageGroup(PageGroupData) 'IdleOfTheAgesLib.Services.IPageGroupService.RegisterPageGroup(IdleOfTheAgesLib.Models.ModJsonData.PageGroupData)') | Registers a [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData'). |
