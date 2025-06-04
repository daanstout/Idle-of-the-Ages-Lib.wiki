#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Services](IdleOfTheAgesLib.UI.Services 'IdleOfTheAgesLib.UI.Services').[ICssLibrary](ICssLibrary 'IdleOfTheAgesLib.UI.Services.ICssLibrary')

## ICssLibrary.GetStyleSheets(string) Method

Gets all style sheets for a specific selector.

```csharp
System.Collections.Generic.IReadOnlyList<ExCSS.StyleDeclaration> GetStyleSheets(string selector);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Services.ICssLibrary.GetStyleSheets(string).selector'></a>

`selector` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The selector to get the style sheets for.

#### Returns
[System.Collections.Generic.IReadOnlyList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyList-1 'System.Collections.Generic.IReadOnlyList`1')[ExCSS.StyleDeclaration](https://docs.microsoft.com/en-us/dotnet/api/ExCSS.StyleDeclaration 'ExCSS.StyleDeclaration')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyList-1 'System.Collections.Generic.IReadOnlyList`1')  
The requested style sheets.