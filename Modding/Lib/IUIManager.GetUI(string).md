#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.UI\.Services](IdleOfTheAgesLib.UI.Services 'IdleOfTheAgesLib\.UI\.Services').[IUIManager](IUIManager 'IdleOfTheAgesLib\.UI\.Services\.IUIManager')

## IUIManager\.GetUI\(string\) Method

Gets a UI element based on its ID\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Models.IUIElement> GetUI(string id);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Services.IUIManager.GetUI(string).id'></a>

`id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the element to get\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IUIElement](IUIElement 'IdleOfTheAgesLib\.UI\.Models\.IUIElement')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The requested UI element\.