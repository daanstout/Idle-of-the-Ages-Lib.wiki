#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime](IdleOfTheAgesRuntime 'IdleOfTheAgesRuntime').[DataLoader](DataLoader 'IdleOfTheAgesRuntime\.DataLoader')

## DataLoader\(ISkillService, ITranslationService, IActionLibrary, IFileLoader, ICssLibrary\) Constructor

Initializes a new instance of the [DataLoader](DataLoader 'IdleOfTheAgesRuntime\.DataLoader') class\.

```csharp
public DataLoader(IdleOfTheAgesLib.Skills.ISkillService skillService, IdleOfTheAgesLib.Translation.ITranslationService translationService, IdleOfTheAgesLib.Skills.IActionLibrary actionLibrary, IdleOfTheAgesLib.IO.IFileLoader fileLoader, IdleOfTheAgesLib.UI.Services.ICssLibrary cssLibrary);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.DataLoader.DataLoader(IdleOfTheAgesLib.Skills.ISkillService,IdleOfTheAgesLib.Translation.ITranslationService,IdleOfTheAgesLib.Skills.IActionLibrary,IdleOfTheAgesLib.IO.IFileLoader,IdleOfTheAgesLib.UI.Services.ICssLibrary).skillService'></a>

`skillService` [IdleOfTheAgesLib\.Skills\.ISkillService](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.skills.iskillservice 'IdleOfTheAgesLib\.Skills\.ISkillService')

The skill service to load skills into\.

<a name='IdleOfTheAgesRuntime.DataLoader.DataLoader(IdleOfTheAgesLib.Skills.ISkillService,IdleOfTheAgesLib.Translation.ITranslationService,IdleOfTheAgesLib.Skills.IActionLibrary,IdleOfTheAgesLib.IO.IFileLoader,IdleOfTheAgesLib.UI.Services.ICssLibrary).translationService'></a>

`translationService` [IdleOfTheAgesLib\.Translation\.ITranslationService](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.translation.itranslationservice 'IdleOfTheAgesLib\.Translation\.ITranslationService')

The translation service to load translation files into\.

<a name='IdleOfTheAgesRuntime.DataLoader.DataLoader(IdleOfTheAgesLib.Skills.ISkillService,IdleOfTheAgesLib.Translation.ITranslationService,IdleOfTheAgesLib.Skills.IActionLibrary,IdleOfTheAgesLib.IO.IFileLoader,IdleOfTheAgesLib.UI.Services.ICssLibrary).actionLibrary'></a>

`actionLibrary` [IdleOfTheAgesLib\.Skills\.IActionLibrary](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.skills.iactionlibrary 'IdleOfTheAgesLib\.Skills\.IActionLibrary')

The action library to load actions into\.

<a name='IdleOfTheAgesRuntime.DataLoader.DataLoader(IdleOfTheAgesLib.Skills.ISkillService,IdleOfTheAgesLib.Translation.ITranslationService,IdleOfTheAgesLib.Skills.IActionLibrary,IdleOfTheAgesLib.IO.IFileLoader,IdleOfTheAgesLib.UI.Services.ICssLibrary).fileLoader'></a>

`fileLoader` [IdleOfTheAgesLib\.IO\.IFileLoader](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.io.ifileloader 'IdleOfTheAgesLib\.IO\.IFileLoader')

The file loader to register files into\.

<a name='IdleOfTheAgesRuntime.DataLoader.DataLoader(IdleOfTheAgesLib.Skills.ISkillService,IdleOfTheAgesLib.Translation.ITranslationService,IdleOfTheAgesLib.Skills.IActionLibrary,IdleOfTheAgesLib.IO.IFileLoader,IdleOfTheAgesLib.UI.Services.ICssLibrary).cssLibrary'></a>

`cssLibrary` [IdleOfTheAgesLib\.UI\.Services\.ICssLibrary](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.ui.services.icsslibrary 'IdleOfTheAgesLib\.UI\.Services\.ICssLibrary')

The css library to register css files into\.