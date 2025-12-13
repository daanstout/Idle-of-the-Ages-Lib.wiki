#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.Translation](IdleOfTheAgesLib.Translation 'IdleOfTheAgesLib\.Translation').[ITranslationService](ITranslationService 'IdleOfTheAgesLib\.Translation\.ITranslationService')

## ITranslationService\.LoadLanguagePath\(string, string\) Method

Loads the path of the memory file for the language into memory so it can be read if the language is needed\.

```csharp
IdleOfTheAgesLib.Result LoadLanguagePath(string language, string path);
```
#### Parameters

<a name='IdleOfTheAgesLib.Translation.ITranslationService.LoadLanguagePath(string,string).language'></a>

`language` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The language the file is for\.

<a name='IdleOfTheAgesLib.Translation.ITranslationService.LoadLanguagePath(string,string).path'></a>

`path` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The path to the file\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
A [Result](Result 'IdleOfTheAgesLib\.Result') object to check if the call was successful\.