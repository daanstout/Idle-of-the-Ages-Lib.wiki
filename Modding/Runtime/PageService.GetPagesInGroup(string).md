#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.Services](IdleOfTheAgesRuntime.Services 'IdleOfTheAgesRuntime.Services').[PageService](PageService 'IdleOfTheAgesRuntime.Services.PageService')

## PageService.GetPagesInGroup(string) Method

Gets all pages that have been registered in a page group.

```csharp
public System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Models.ModJsonData.PageData> GetPagesInGroup(string pageGroup);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.Services.PageService.GetPagesInGroup(string).pageGroup'></a>

`pageGroup` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The page group to get the pages for.

Implements [GetPagesInGroup(string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Services.IPageService.GetPagesInGroup#IdleOfTheAgesLib_Services_IPageService_GetPagesInGroup_System_String_ 'IdleOfTheAgesLib.Services.IPageService.GetPagesInGroup(System.String)')

#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[IdleOfTheAgesLib.Models.ModJsonData.PageData](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Models.ModJsonData.PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with all pages in the page group.