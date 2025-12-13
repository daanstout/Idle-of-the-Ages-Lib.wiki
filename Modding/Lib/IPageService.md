#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Services](IdleOfTheAgesLib.Services 'IdleOfTheAgesLib\.Services')

## IPageService Interface

A service for containing all the pages the game can show\.

```csharp
public interface IPageService
```

| Methods | |
| :--- | :--- |
| [AddPage\(string, PageData\)](IPageService.AddPage(string,PageData) 'IdleOfTheAgesLib\.Services\.IPageService\.AddPage\(string, IdleOfTheAgesLib\.Models\.ModJsonData\.PageData\)') | Adds a page to a page group\. |
| [AddPageGroup\(PageGroupData\)](IPageService.AddPageGroup(PageGroupData) 'IdleOfTheAgesLib\.Services\.IPageService\.AddPageGroup\(IdleOfTheAgesLib\.Models\.ModJsonData\.PageGroupData\)') | Adds a page group\. |
| [GetAllPageGroups\(\)](IPageService.GetAllPageGroups() 'IdleOfTheAgesLib\.Services\.IPageService\.GetAllPageGroups\(\)') | Gets all page groups that have been registered\. |
| [GetPage\(string, string\)](IPageService.GetPage(string,string) 'IdleOfTheAgesLib\.Services\.IPageService\.GetPage\(string, string\)') | Gets the data for a page\. |
| [GetPageGroup\(string\)](IPageService.GetPageGroup(string) 'IdleOfTheAgesLib\.Services\.IPageService\.GetPageGroup\(string\)') | Gets the data for a page group\. |
| [GetPagesInGroup\(string\)](IPageService.GetPagesInGroup(string) 'IdleOfTheAgesLib\.Services\.IPageService\.GetPagesInGroup\(string\)') | Gets all pages that have been registered in a page group\. |
