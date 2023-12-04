#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Translation](IdleOfTheAgesLib.Translation 'IdleOfTheAgesLib.Translation').[ITranslationService](ITranslationService 'IdleOfTheAgesLib.Translation.ITranslationService')

## ITranslationService.LoadLanguagePath(Language, string) Method

Loads the path of the memory file for the language into memory so it can be read if the language is needed.

```csharp
IdleOfTheAgesLib.Result LoadLanguagePath(IdleOfTheAgesLib.Translation.Language language, string path);
```
#### Parameters

<a name='IdleOfTheAgesLib.Translation.ITranslationService.LoadLanguagePath(IdleOfTheAgesLib.Translation.Language,string).language'></a>

`language` [Language](Language 'IdleOfTheAgesLib.Translation.Language')

The language the file is for.

<a name='IdleOfTheAgesLib.Translation.ITranslationService.LoadLanguagePath(IdleOfTheAgesLib.Translation.Language,string).path'></a>

`path` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The path to the file.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
A [Result](Result 'IdleOfTheAgesLib.Result') object to check if the call was successful.