#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Services](IdleOfTheAgesLib.Services 'IdleOfTheAgesLib\.Services').[IPageService](IPageService 'IdleOfTheAgesLib\.Services\.IPageService')

## IPageService\.AddPageGroup\(PageGroupData\) Method

Adds a page group\.

```csharp
IdleOfTheAgesLib.Result AddPageGroup(IdleOfTheAgesLib.Models.ModJsonData.PageGroupData pageGroup);
```
#### Parameters

<a name='IdleOfTheAgesLib.Services.IPageService.AddPageGroup(IdleOfTheAgesLib.Models.ModJsonData.PageGroupData).pageGroup'></a>

`pageGroup` [PageGroupData](PageGroupData 'IdleOfTheAgesLib\.Models\.ModJsonData\.PageGroupData')

The page group to add\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the page group was succesfully added\. [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if not\.