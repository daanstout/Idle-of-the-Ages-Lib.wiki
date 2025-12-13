#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime](IdleOfTheAgesRuntime 'IdleOfTheAgesRuntime')

## DataLoader Class

Allows for loading in data into the game\.

```csharp
public class DataLoader : IdleOfTheAgesLib.IDataLoader
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; DataLoader

Implements [IdleOfTheAgesLib\.IDataLoader](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.idataloader 'IdleOfTheAgesLib\.IDataLoader')

| Constructors | |
| :--- | :--- |
| [DataLoader\(ISkillService, ITranslationService, IActionLibrary, IFileLoader, ICssLibrary\)](DataLoader.DataLoader(ISkillService,ITranslationService,IActionLibrary,IFileLoader,ICssLibrary) 'IdleOfTheAgesRuntime\.DataLoader\.DataLoader\(IdleOfTheAgesLib\.Skills\.ISkillService, IdleOfTheAgesLib\.Translation\.ITranslationService, IdleOfTheAgesLib\.Skills\.IActionLibrary, IdleOfTheAgesLib\.IO\.IFileLoader, IdleOfTheAgesLib\.UI\.Services\.ICssLibrary\)') | Initializes a new instance of the [DataLoader](DataLoader 'IdleOfTheAgesRuntime\.DataLoader') class\. |

| Fields | |
| :--- | :--- |
| [EXPLICITLY\_IGNORED\_EXTENSIONS](DataLoader.EXPLICITLY_IGNORED_EXTENSIONS 'IdleOfTheAgesRuntime\.DataLoader\.EXPLICITLY\_IGNORED\_EXTENSIONS') | Extensions we explicitly ignore during the loading of data and don't log errors for\. |

| Methods | |
| :--- | :--- |
| [LoadData\(IModObject\)](DataLoader.LoadData(IModObject) 'IdleOfTheAgesRuntime\.DataLoader\.LoadData\(IdleOfTheAgesLib\.IModObject\)') | Loads in the files in the mod's 'data' folder\. |
