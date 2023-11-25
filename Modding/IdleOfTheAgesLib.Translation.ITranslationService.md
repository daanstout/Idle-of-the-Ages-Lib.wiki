#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib.Translation](IdleOfTheAgesLib.Translation.md 'IdleOfTheAgesLib.Translation')

## ITranslationService Interface

Allows for translation of text.

```csharp
public interface ITranslationService
```

| Properties | |
| :--- | :--- |
| [CurrentLanguage](IdleOfTheAgesLib.Translation.ITranslationService.CurrentLanguage.md 'IdleOfTheAgesLib.Translation.ITranslationService.CurrentLanguage') | The currently selected language. |

| Methods | |
| :--- | :--- |
| [ChangeLanguage(Language)](IdleOfTheAgesLib.Translation.ITranslationService.ChangeLanguage(IdleOfTheAgesLib.Translation.Language).md 'IdleOfTheAgesLib.Translation.ITranslationService.ChangeLanguage(IdleOfTheAgesLib.Translation.Language)') | Changes the language of the game. |
| [GetLanguageString(string)](IdleOfTheAgesLib.Translation.ITranslationService.GetLanguageString(string).md 'IdleOfTheAgesLib.Translation.ITranslationService.GetLanguageString(string)') | Gets the language string for the given key. |
| [LoadLanguagePath(Language, string)](IdleOfTheAgesLib.Translation.ITranslationService.LoadLanguagePath(IdleOfTheAgesLib.Translation.Language,string).md 'IdleOfTheAgesLib.Translation.ITranslationService.LoadLanguagePath(IdleOfTheAgesLib.Translation.Language, string)') | Loads the path of the memory file for the language into memory so it can be read if the language is needed. |
