#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Services](IdleOfTheAgesLib.Services 'IdleOfTheAgesLib.Services').[IPageService](IPageService 'IdleOfTheAgesLib.Services.IPageService')

## IPageService.GetPagesInGroup(string) Method

Gets all pages that have been registered in a page group.

```csharp
System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Models.ModJsonData.PageData> GetPagesInGroup(string pageGroup);
```
#### Parameters

<a name='IdleOfTheAgesLib.Services.IPageService.GetPagesInGroup(string).pageGroup'></a>

`pageGroup` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The page group to get the pages for.

#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with all pages in the page group.