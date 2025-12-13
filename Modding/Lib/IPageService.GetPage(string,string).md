#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Services](IdleOfTheAgesLib.Services 'IdleOfTheAgesLib\.Services').[IPageService](IPageService 'IdleOfTheAgesLib\.Services\.IPageService')

## IPageService\.GetPage\(string, string\) Method

Gets the data for a page\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.Models.ModJsonData.PageData> GetPage(string pageGroup, string page);
```
#### Parameters

<a name='IdleOfTheAgesLib.Services.IPageService.GetPage(string,string).pageGroup'></a>

`pageGroup` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The page group the page is in\.

<a name='IdleOfTheAgesLib.Services.IPageService.GetPage(string,string).page'></a>

`page` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The page to get the data for\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[PageData](PageData 'IdleOfTheAgesLib\.Models\.ModJsonData\.PageData')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The page data\.