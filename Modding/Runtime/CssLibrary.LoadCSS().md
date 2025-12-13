#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.UI\.Services](IdleOfTheAgesRuntime.UI.Services 'IdleOfTheAgesRuntime\.UI\.Services').[CssLibrary](CssLibrary 'IdleOfTheAgesRuntime\.UI\.Services\.CssLibrary')

## CssLibrary\.LoadCSS\(\) Method

Loads all CSS files registered to the application\.

```csharp
public IdleOfTheAgesLib.Result LoadCSS();
```

Implements [LoadCSS\(\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.ui.services.icsslibrary.loadcss 'IdleOfTheAgesLib\.UI\.Services\.ICssLibrary\.LoadCSS')

#### Returns
[IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result')  
Whether the style sheets were succesfully loaded\.

### Remarks
Errors while loading specific files doesn't prevent the loading of other files\.