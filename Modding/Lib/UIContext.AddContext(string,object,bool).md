#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements 'IdleOfTheAgesLib.UI.Elements').[UIContext](UIContext 'IdleOfTheAgesLib.UI.Elements.UIContext')

## UIContext.AddContext(string, object, bool) Method

Adds a context.

```csharp
public IdleOfTheAgesLib.Result AddContext(string key, object context, bool overwriteIfExists=true);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Elements.UIContext.AddContext(string,object,bool).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key of the context.

<a name='IdleOfTheAgesLib.UI.Elements.UIContext.AddContext(string,object,bool).context'></a>

`context` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')

The context to add.

<a name='IdleOfTheAgesLib.UI.Elements.UIContext.AddContext(string,object,bool).overwriteIfExists'></a>

`overwriteIfExists` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

If [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool'), overwrites existing contexts with the same key.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
Whether the context was succesfully added.