#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Services](IdleOfTheAgesLib.Services 'IdleOfTheAgesLib.Services').[IPageGroupService](IPageGroupService 'IdleOfTheAgesLib.Services.IPageGroupService')

## IPageGroupService.GetPagesInPageGroup(string) Method

Gets all registered [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData') within a [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData').

```csharp
System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Models.ModJsonData.PageData> GetPagesInPageGroup(string pageGroupID);
```
#### Parameters

<a name='IdleOfTheAgesLib.Services.IPageGroupService.GetPagesInPageGroup(string).pageGroupID'></a>

`pageGroupID` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The ID of the page group to get the pages in.

#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with all [PageData](PageData 'IdleOfTheAgesLib.Models.ModJsonData.PageData') in the [PageGroupData](PageGroupData 'IdleOfTheAgesLib.Models.ModJsonData.PageGroupData').