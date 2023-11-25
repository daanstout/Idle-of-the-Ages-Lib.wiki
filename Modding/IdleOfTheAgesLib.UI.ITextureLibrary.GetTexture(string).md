#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.UI](IdleOfTheAgesLib.UI.md 'IdleOfTheAgesLib.UI').[ITextureLibrary](IdleOfTheAgesLib.UI.ITextureLibrary.md 'IdleOfTheAgesLib.UI.ITextureLibrary')

## ITextureLibrary.GetTexture(string) Method

Gets a registered texture, loading it in if it's the first time it is requested.

```csharp
IdleOfTheAgesLib.Result<UnityEngine.Texture2D?> GetTexture(string textureID);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.ITextureLibrary.GetTexture(string).textureID'></a>

`textureID` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The texture to obtain.

#### Returns
[IdleOfTheAgesLib.Result&lt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')[UnityEngine.Texture2D](https://docs.microsoft.com/en-us/dotnet/api/UnityEngine.Texture2D 'UnityEngine.Texture2D')[&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')  
The requested texture.