#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Translation](IdleOfTheAgesRuntime.Translation 'IdleOfTheAgesRuntime\.Translation')

## TranslationService Class

Allows for translation of text\.

```csharp
public class TranslationService : IdleOfTheAgesLib.Translation.ITranslationService
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; TranslationService

Implements [IdleOfTheAgesLib\.Translation\.ITranslationService](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.translation.itranslationservice 'IdleOfTheAgesLib\.Translation\.ITranslationService')

| Properties | |
| :--- | :--- |
| [CurrentLanguage](TranslationService.CurrentLanguage 'IdleOfTheAgesRuntime\.Translation\.TranslationService\.CurrentLanguage') | Gets the currently selected language\. |

| Methods | |
| :--- | :--- |
| [ChangeLanguage\(string\)](TranslationService.ChangeLanguage(string) 'IdleOfTheAgesRuntime\.Translation\.TranslationService\.ChangeLanguage\(string\)') | Changes the language of the game\. |
| [GetLanguageString\(string\)](TranslationService.GetLanguageString(string) 'IdleOfTheAgesRuntime\.Translation\.TranslationService\.GetLanguageString\(string\)') | Gets the language string for the given key\. |
| [LoadLanguagePath\(string, string\)](TranslationService.LoadLanguagePath(string,string) 'IdleOfTheAgesRuntime\.Translation\.TranslationService\.LoadLanguagePath\(string, string\)') | Loads the path of the memory file for the language into memory so it can be read if the language is needed\. |

| Events | |
| :--- | :--- |
| [LanguageChangedEvent](TranslationService.LanguageChangedEvent 'IdleOfTheAgesRuntime\.Translation\.TranslationService\.LanguageChangedEvent') | An event that gets fired when the language is changed\. |
