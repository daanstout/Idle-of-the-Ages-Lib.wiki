#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.UI.Services](IdleOfTheAgesRuntime.UI.Services 'IdleOfTheAgesRuntime.UI.Services').[UIManager](UIManager 'IdleOfTheAgesRuntime.UI.Services.UIManager')

## UIManager.GetUI(string) Method

Gets a UI element based on its ID.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Models.IUIElement> GetUI(string id);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.UI.Services.UIManager.GetUI(string).id'></a>

`id` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The ID of the element to get.

Implements [GetUI(string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Services.IUIManager.GetUI#IdleOfTheAgesLib_UI_Services_IUIManager_GetUI_System_String_ 'IdleOfTheAgesLib.UI.Services.IUIManager.GetUI(System.String)')

#### Returns
[IdleOfTheAgesLib.Result&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')[IdleOfTheAgesLib.UI.Models.IUIElement](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Models.IUIElement 'IdleOfTheAgesLib.UI.Models.IUIElement')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')  
The requested UI element.