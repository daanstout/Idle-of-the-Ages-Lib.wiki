#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Services](IdleOfTheAgesRuntime.Services 'IdleOfTheAgesRuntime\.Services').[PageService](PageService 'IdleOfTheAgesRuntime\.Services\.PageService')

## PageService\.GetPagesInGroup\(string\) Method

Gets all pages that have been registered in a page group\.

```csharp
public System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Models.ModJsonData.PageData> GetPagesInGroup(string pageGroup);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.Services.PageService.GetPagesInGroup(string).pageGroup'></a>

`pageGroup` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The page group to get the pages for\.

Implements [GetPagesInGroup\(string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.services.ipageservice.getpagesingroup#idleoftheageslib-services-ipageservice-getpagesingroup(system-string) 'IdleOfTheAgesLib\.Services\.IPageService\.GetPagesInGroup\(System\.String\)')

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IdleOfTheAgesLib\.Models\.ModJsonData\.PageData](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.models.modjsondata.pagedata 'IdleOfTheAgesLib\.Models\.ModJsonData\.PageData')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
An [System\.Collections\.Generic\.IEnumerable&lt;&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1') with all pages in the page group\.