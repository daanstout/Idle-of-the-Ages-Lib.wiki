#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Services](IdleOfTheAgesRuntime.Services 'IdleOfTheAgesRuntime\.Services')

## PageService Class

A service for containing all the pages the game can show\.

```csharp
public class PageService : IdleOfTheAgesLib.Services.IPageService
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; PageService

Implements [IdleOfTheAgesLib\.Services\.IPageService](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.services.ipageservice 'IdleOfTheAgesLib\.Services\.IPageService')

| Methods | |
| :--- | :--- |
| [AddPage\(string, PageData\)](PageService.AddPage(string,PageData) 'IdleOfTheAgesRuntime\.Services\.PageService\.AddPage\(string, IdleOfTheAgesLib\.Models\.ModJsonData\.PageData\)') | Adds a page to a page group\. |
| [AddPageGroup\(PageGroupData\)](PageService.AddPageGroup(PageGroupData) 'IdleOfTheAgesRuntime\.Services\.PageService\.AddPageGroup\(IdleOfTheAgesLib\.Models\.ModJsonData\.PageGroupData\)') | Adds a page group\. |
| [GetAllPageGroups\(\)](PageService.GetAllPageGroups() 'IdleOfTheAgesRuntime\.Services\.PageService\.GetAllPageGroups\(\)') | Gets all page groups that have been registered\. |
| [GetPage\(string, string\)](PageService.GetPage(string,string) 'IdleOfTheAgesRuntime\.Services\.PageService\.GetPage\(string, string\)') | Gets the data for a page\. |
| [GetPageGroup\(string\)](PageService.GetPageGroup(string) 'IdleOfTheAgesRuntime\.Services\.PageService\.GetPageGroup\(string\)') | Gets the data for a page group\. |
| [GetPagesInGroup\(string\)](PageService.GetPagesInGroup(string) 'IdleOfTheAgesRuntime\.Services\.PageService\.GetPagesInGroup\(string\)') | Gets all pages that have been registered in a page group\. |
