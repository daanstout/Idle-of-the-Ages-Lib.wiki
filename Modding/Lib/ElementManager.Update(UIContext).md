#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements 'IdleOfTheAgesLib.UI.Elements').[ElementManager](ElementManager 'IdleOfTheAgesLib.UI.Elements.ElementManager')

## ElementManager.Update(UIContext) Method

Updates the element to ensure the view changes when the state of the game changes.

```csharp
public virtual IdleOfTheAgesLib.Result Update(IdleOfTheAgesLib.UI.Elements.UIContext context);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Elements.ElementManager.Update(IdleOfTheAgesLib.UI.Elements.UIContext).context'></a>

`context` [UIContext](UIContext 'IdleOfTheAgesLib.UI.Elements.UIContext')

The ui context to use while updating the element.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the object was succesfully updated, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if something went wrong.