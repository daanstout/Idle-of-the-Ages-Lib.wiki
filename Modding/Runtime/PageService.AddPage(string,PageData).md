#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Services](IdleOfTheAgesRuntime.Services 'IdleOfTheAgesRuntime\.Services').[PageService](PageService 'IdleOfTheAgesRuntime\.Services\.PageService')

## PageService\.AddPage\(string, PageData\) Method

Adds a page to a page group\.

```csharp
public IdleOfTheAgesLib.Result AddPage(string pageGroup, IdleOfTheAgesLib.Models.ModJsonData.PageData page);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.Services.PageService.AddPage(string,IdleOfTheAgesLib.Models.ModJsonData.PageData).pageGroup'></a>

`pageGroup` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The page group to add the page to\.

<a name='IdleOfTheAgesRuntime.Services.PageService.AddPage(string,IdleOfTheAgesLib.Models.ModJsonData.PageData).page'></a>

`page` [IdleOfTheAgesLib\.Models\.ModJsonData\.PageData](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.models.modjsondata.pagedata 'IdleOfTheAgesLib\.Models\.ModJsonData\.PageData')

The page to add\.

Implements [AddPage\(string, PageData\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.services.ipageservice.addpage#idleoftheageslib-services-ipageservice-addpage(system-string-idleoftheageslib-models-modjsondata-pagedata) 'IdleOfTheAgesLib\.Services\.IPageService\.AddPage\(System\.String,IdleOfTheAgesLib\.Models\.ModJsonData\.PageData\)')

#### Returns
[IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the page group was succesfully added\. [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if not\.