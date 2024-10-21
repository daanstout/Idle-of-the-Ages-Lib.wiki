#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements 'IdleOfTheAgesLib.UI.Elements').[UIContext](UIContext 'IdleOfTheAgesLib.UI.Elements.UIContext')

## UIContext.SetUIModel(object, bool) Method

Sets the UI model to use.

```csharp
public IdleOfTheAgesLib.Result SetUIModel(object model, bool overwriteIfExists=false);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Elements.UIContext.SetUIModel(object,bool).model'></a>

`model` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')

The ui model to use.

<a name='IdleOfTheAgesLib.UI.Elements.UIContext.SetUIModel(object,bool).overwriteIfExists'></a>

`overwriteIfExists` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Whether or not to overwrite an existing ui model if one is already present.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the model has been updated, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if not.