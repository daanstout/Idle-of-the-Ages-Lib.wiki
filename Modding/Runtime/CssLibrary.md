#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.UI\.Services](IdleOfTheAgesRuntime.UI.Services 'IdleOfTheAgesRuntime\.UI\.Services')

## CssLibrary Class

Holds all loaded css rules\.

```csharp
public class CssLibrary : IdleOfTheAgesLib.UI.Services.ICssLibrary
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; CssLibrary

Implements [IdleOfTheAgesLib\.UI\.Services\.ICssLibrary](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.ui.services.icsslibrary 'IdleOfTheAgesLib\.UI\.Services\.ICssLibrary')

| Constructors | |
| :--- | :--- |
| [CssLibrary\(IFileLoader\)](CssLibrary.CssLibrary(IFileLoader) 'IdleOfTheAgesRuntime\.UI\.Services\.CssLibrary\.CssLibrary\(IdleOfTheAgesLib\.IO\.IFileLoader\)') | Initializes a new instance of the [CssLibrary](CssLibrary 'IdleOfTheAgesRuntime\.UI\.Services\.CssLibrary') class\. |

| Methods | |
| :--- | :--- |
| [GetStyleSheets\(string\)](CssLibrary.GetStyleSheets(string) 'IdleOfTheAgesRuntime\.UI\.Services\.CssLibrary\.GetStyleSheets\(string\)') | Gets all style sheets for a specific selector\. |
| [LoadCSS\(\)](CssLibrary.LoadCSS() 'IdleOfTheAgesRuntime\.UI\.Services\.CssLibrary\.LoadCSS\(\)') | Loads all CSS files registered to the application\. |
| [RegisterCSS\(string\)](CssLibrary.RegisterCSS(string) 'IdleOfTheAgesRuntime\.UI\.Services\.CssLibrary\.RegisterCSS\(string\)') | Registers a CSS file to the library\. |
