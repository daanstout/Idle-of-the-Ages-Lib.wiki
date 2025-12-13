#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.UI\.Services](IdleOfTheAgesLib.UI.Services 'IdleOfTheAgesLib\.UI\.Services').[ICssLibrary](ICssLibrary 'IdleOfTheAgesLib\.UI\.Services\.ICssLibrary')

## ICssLibrary\.LoadCSS\(\) Method

Loads all CSS files registered to the application\.

```csharp
IdleOfTheAgesLib.Result LoadCSS();
```

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
Whether the style sheets were succesfully loaded\.

### Remarks
Errors while loading specific files doesn't prevent the loading of other files\.