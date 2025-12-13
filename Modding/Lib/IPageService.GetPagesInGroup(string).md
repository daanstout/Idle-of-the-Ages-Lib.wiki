#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Services](IdleOfTheAgesLib.Services 'IdleOfTheAgesLib\.Services').[IPageService](IPageService 'IdleOfTheAgesLib\.Services\.IPageService')

## IPageService\.GetPagesInGroup\(string\) Method

Gets all pages that have been registered in a page group\.

```csharp
System.Collections.Generic.IEnumerable<IdleOfTheAgesLib.Models.ModJsonData.PageData> GetPagesInGroup(string pageGroup);
```
#### Parameters

<a name='IdleOfTheAgesLib.Services.IPageService.GetPagesInGroup(string).pageGroup'></a>

`pageGroup` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The page group to get the pages for\.

#### Returns
[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[PageData](PageData 'IdleOfTheAgesLib\.Models\.ModJsonData\.PageData')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')  
An [System\.Collections\.Generic\.IEnumerable&lt;&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1') with all pages in the page group\.