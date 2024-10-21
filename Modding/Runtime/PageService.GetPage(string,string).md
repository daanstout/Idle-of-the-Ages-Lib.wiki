#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.Services](IdleOfTheAgesRuntime.Services 'IdleOfTheAgesRuntime.Services').[PageService](PageService 'IdleOfTheAgesRuntime.Services.PageService')

## PageService.GetPage(string, string) Method

Gets the data for a page.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.Models.ModJsonData.PageData> GetPage(string pageGroup, string page);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.Services.PageService.GetPage(string,string).pageGroup'></a>

`pageGroup` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The page group the page is in.

<a name='IdleOfTheAgesRuntime.Services.PageService.GetPage(string,string).page'></a>

`page` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The page to get the data for.

Implements [GetPage(string, string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Services.IPageService.GetPage#IdleOfTheAgesLib_Services_IPageService_GetPage_System_String,System_String_ 'IdleOfTheAgesLib.Services.IPageService.GetPage(System.String,System.String)')

#### Returns
[IdleOfTheAgesLib.Result&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')[IdleOfTheAgesLib.Models.ModJsonData.PageData](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Models.ModJsonData.PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')  
The page data.