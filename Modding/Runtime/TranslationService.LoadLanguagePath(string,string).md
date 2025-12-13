#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.Translation](IdleOfTheAgesRuntime.Translation 'IdleOfTheAgesRuntime\.Translation').[TranslationService](TranslationService 'IdleOfTheAgesRuntime\.Translation\.TranslationService')

## TranslationService\.LoadLanguagePath\(string, string\) Method

Loads the path of the memory file for the language into memory so it can be read if the language is needed\.

```csharp
public IdleOfTheAgesLib.Result LoadLanguagePath(string language, string path);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.Translation.TranslationService.LoadLanguagePath(string,string).language'></a>

`language` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The language the file is for\.

<a name='IdleOfTheAgesRuntime.Translation.TranslationService.LoadLanguagePath(string,string).path'></a>

`path` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The path to the file\.

Implements [LoadLanguagePath\(string, string\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.translation.itranslationservice.loadlanguagepath#idleoftheageslib-translation-itranslationservice-loadlanguagepath(system-string-system-string) 'IdleOfTheAgesLib\.Translation\.ITranslationService\.LoadLanguagePath\(System\.String,System\.String\)')

#### Returns
[IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result')  
A [IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result') object to check if the call was successful\.