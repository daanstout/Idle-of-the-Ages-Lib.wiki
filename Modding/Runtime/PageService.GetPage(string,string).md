#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Services](IdleOfTheAgesRuntime.Services 'IdleOfTheAgesRuntime\.Services').[PageService](PageService 'IdleOfTheAgesRuntime\.Services\.PageService')

## PageService\.GetPage\(string, string\) Method

Gets the data for a page\.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.Models.ModJsonData.PageData> GetPage(string pageGroup, string page);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.Services.PageService.GetPage(string,string).pageGroup'></a>

`pageGroup` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The page group the page is in\.

<a name='IdleOfTheAgesRuntime.Services.PageService.GetPage(string,string).page'></a>

`page` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The page to get the data for\.

Implements [GetPage\(string, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.services.ipageservice.getpage#idleoftheageslib-services-ipageservice-getpage(system-string-system-string) 'IdleOfTheAgesLib\.Services\.IPageService\.GetPage\(System\.String,System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[IdleOfTheAgesLib\.Models\.ModJsonData\.PageData](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.models.modjsondata.pagedata 'IdleOfTheAgesLib\.Models\.ModJsonData\.PageData')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')  
The page data\.