#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Translation](IdleOfTheAgesLib.Translation 'IdleOfTheAgesLib\.Translation')

## ITranslationService Interface

Allows for translation of text\.

```csharp
public interface ITranslationService
```

| Properties | |
| :--- | :--- |
| [CurrentLanguage](ITranslationService.CurrentLanguage 'IdleOfTheAgesLib\.Translation\.ITranslationService\.CurrentLanguage') | Gets the currently selected language\. |

| Methods | |
| :--- | :--- |
| [ChangeLanguage\(string\)](ITranslationService.ChangeLanguage(string) 'IdleOfTheAgesLib\.Translation\.ITranslationService\.ChangeLanguage\(string\)') | Changes the language of the game\. |
| [GetLanguageString\(string\)](ITranslationService.GetLanguageString(string) 'IdleOfTheAgesLib\.Translation\.ITranslationService\.GetLanguageString\(string\)') | Gets the language string for the given key\. |
| [LoadLanguagePath\(string, string\)](ITranslationService.LoadLanguagePath(string,string) 'IdleOfTheAgesLib\.Translation\.ITranslationService\.LoadLanguagePath\(string, string\)') | Loads the path of the memory file for the language into memory so it can be read if the language is needed\. |

| Events | |
| :--- | :--- |
| [LanguageChangedEvent](ITranslationService.LanguageChangedEvent 'IdleOfTheAgesLib\.Translation\.ITranslationService\.LanguageChangedEvent') | An event that gets fired when the language is changed\. |
