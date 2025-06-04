#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime](IdleOfTheAgesRuntime 'IdleOfTheAgesRuntime').[DataLoader](DataLoader 'IdleOfTheAgesRuntime.DataLoader')

## DataLoader(ISkillService, ITranslationService, IActionLibrary, IFileLoader, ICssLibrary) Constructor

Initializes a new instance of the [DataLoader](DataLoader 'IdleOfTheAgesRuntime.DataLoader') class.

```csharp
public DataLoader(IdleOfTheAgesLib.Skills.ISkillService skillService, IdleOfTheAgesLib.Translation.ITranslationService translationService, IdleOfTheAgesLib.Skills.IActionLibrary actionLibrary, IdleOfTheAgesLib.IO.IFileLoader fileLoader, IdleOfTheAgesLib.UI.Services.ICssLibrary cssLibrary);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DataLoader.DataLoader(IdleOfTheAgesLib.Skills.ISkillService,IdleOfTheAgesLib.Translation.ITranslationService,IdleOfTheAgesLib.Skills.IActionLibrary,IdleOfTheAgesLib.IO.IFileLoader,IdleOfTheAgesLib.UI.Services.ICssLibrary).skillService'></a>

`skillService` [IdleOfTheAgesLib.Skills.ISkillService](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Skills.ISkillService 'IdleOfTheAgesLib.Skills.ISkillService')

The skill service to load skills into.

<a name='IdleOfTheAgesRuntime.DataLoader.DataLoader(IdleOfTheAgesLib.Skills.ISkillService,IdleOfTheAgesLib.Translation.ITranslationService,IdleOfTheAgesLib.Skills.IActionLibrary,IdleOfTheAgesLib.IO.IFileLoader,IdleOfTheAgesLib.UI.Services.ICssLibrary).translationService'></a>

`translationService` [IdleOfTheAgesLib.Translation.ITranslationService](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Translation.ITranslationService 'IdleOfTheAgesLib.Translation.ITranslationService')

The translation service to load translation files into.

<a name='IdleOfTheAgesRuntime.DataLoader.DataLoader(IdleOfTheAgesLib.Skills.ISkillService,IdleOfTheAgesLib.Translation.ITranslationService,IdleOfTheAgesLib.Skills.IActionLibrary,IdleOfTheAgesLib.IO.IFileLoader,IdleOfTheAgesLib.UI.Services.ICssLibrary).actionLibrary'></a>

`actionLibrary` [IdleOfTheAgesLib.Skills.IActionLibrary](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Skills.IActionLibrary 'IdleOfTheAgesLib.Skills.IActionLibrary')

The action library to load actions into.

<a name='IdleOfTheAgesRuntime.DataLoader.DataLoader(IdleOfTheAgesLib.Skills.ISkillService,IdleOfTheAgesLib.Translation.ITranslationService,IdleOfTheAgesLib.Skills.IActionLibrary,IdleOfTheAgesLib.IO.IFileLoader,IdleOfTheAgesLib.UI.Services.ICssLibrary).fileLoader'></a>

`fileLoader` [IdleOfTheAgesLib.IO.IFileLoader](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.IO.IFileLoader 'IdleOfTheAgesLib.IO.IFileLoader')

The file loader to register files into.

<a name='IdleOfTheAgesRuntime.DataLoader.DataLoader(IdleOfTheAgesLib.Skills.ISkillService,IdleOfTheAgesLib.Translation.ITranslationService,IdleOfTheAgesLib.Skills.IActionLibrary,IdleOfTheAgesLib.IO.IFileLoader,IdleOfTheAgesLib.UI.Services.ICssLibrary).cssLibrary'></a>

`cssLibrary` [IdleOfTheAgesLib.UI.Services.ICssLibrary](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Services.ICssLibrary 'IdleOfTheAgesLib.UI.Services.ICssLibrary')

The css library to register css files into.