#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.Translation](IdleOfTheAgesLib.Translation.md 'IdleOfTheAgesLib.Translation').[ITranslationService](IdleOfTheAgesLib.Translation.ITranslationService.md 'IdleOfTheAgesLib.Translation.ITranslationService')

## ITranslationService.GetLanguageString(string) Method

Gets the language string for the given key.

```csharp
IdleOfTheAgesLib.Result<string> GetLanguageString(string key);
```
#### Parameters

<a name='IdleOfTheAgesLib.Translation.ITranslationService.GetLanguageString(string).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key to translate.

#### Returns
[IdleOfTheAgesLib.Result&lt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>')  
The requested language string.