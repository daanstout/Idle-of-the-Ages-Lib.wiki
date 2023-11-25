#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.Translation](IdleOfTheAgesLib.Translation.md 'IdleOfTheAgesLib.Translation').[ITranslationService](IdleOfTheAgesLib.Translation.ITranslationService.md 'IdleOfTheAgesLib.Translation.ITranslationService')

## ITranslationService.LoadLanguagePath(Language, string) Method

Loads the path of the memory file for the language into memory so it can be read if the language is needed.

```csharp
IdleOfTheAgesLib.Result LoadLanguagePath(IdleOfTheAgesLib.Translation.Language language, string path);
```
#### Parameters

<a name='IdleOfTheAgesLib.Translation.ITranslationService.LoadLanguagePath(IdleOfTheAgesLib.Translation.Language,string).language'></a>

`language` [Language](IdleOfTheAgesLib.Translation.Language.md 'IdleOfTheAgesLib.Translation.Language')

The language the file is for.

<a name='IdleOfTheAgesLib.Translation.ITranslationService.LoadLanguagePath(IdleOfTheAgesLib.Translation.Language,string).path'></a>

`path` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The path to the file.

#### Returns
[Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result')