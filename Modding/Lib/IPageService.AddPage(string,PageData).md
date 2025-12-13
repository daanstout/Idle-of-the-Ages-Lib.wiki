#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Services](IdleOfTheAgesLib.Services 'IdleOfTheAgesLib\.Services').[IPageService](IPageService 'IdleOfTheAgesLib\.Services\.IPageService')

## IPageService\.AddPage\(string, PageData\) Method

Adds a page to a page group\.

```csharp
IdleOfTheAgesLib.Result AddPage(string pageGroup, IdleOfTheAgesLib.Models.ModJsonData.PageData page);
```
#### Parameters

<a name='IdleOfTheAgesLib.Services.IPageService.AddPage(string,IdleOfTheAgesLib.Models.ModJsonData.PageData).pageGroup'></a>

`pageGroup` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The page group to add the page to\.

<a name='IdleOfTheAgesLib.Services.IPageService.AddPage(string,IdleOfTheAgesLib.Models.ModJsonData.PageData).page'></a>

`page` [PageData](PageData 'IdleOfTheAgesLib\.Models\.ModJsonData\.PageData')

The page to add\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the page group was succesfully added\. [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if not\.