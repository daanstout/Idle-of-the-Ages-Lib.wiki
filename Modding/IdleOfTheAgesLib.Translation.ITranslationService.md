#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.Translation](IdleOfTheAgesLib.Translation 'IdleOfTheAgesLib.Translation')

## ITranslationService Interface

Allows for translation of text.

```csharp
public interface ITranslationService
```

| Properties | |
| :--- | :--- |
| [CurrentLanguage](IdleOfTheAgesLib.Translation.ITranslationService.CurrentLanguage 'IdleOfTheAgesLib.Translation.ITranslationService.CurrentLanguage') | The currently selected language. |

| Methods | |
| :--- | :--- |
| [ChangeLanguage(Language)](IdleOfTheAgesLib.Translation.ITranslationService.ChangeLanguage(IdleOfTheAgesLib.Translation.Language) 'IdleOfTheAgesLib.Translation.ITranslationService.ChangeLanguage(IdleOfTheAgesLib.Translation.Language)') | Changes the language of the game. |
| [GetLanguageString(string)](IdleOfTheAgesLib.Translation.ITranslationService.GetLanguageString(string) 'IdleOfTheAgesLib.Translation.ITranslationService.GetLanguageString(string)') | Gets the language string for the given key. |
| [LoadLanguagePath(Language, string)](IdleOfTheAgesLib.Translation.ITranslationService.LoadLanguagePath(IdleOfTheAgesLib.Translation.Language,string) 'IdleOfTheAgesLib.Translation.ITranslationService.LoadLanguagePath(IdleOfTheAgesLib.Translation.Language, string)') | Loads the path of the memory file for the language into memory so it can be read if the language is needed. |
