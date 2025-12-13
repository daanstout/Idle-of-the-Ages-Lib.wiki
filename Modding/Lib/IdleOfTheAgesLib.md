#### [IdleOfTheAgesLib](index 'index')

## IdleOfTheAgesLib Namespace

| Classes | |
| :--- | :--- |
| [DependencyIdentifierAttribute](DependencyIdentifierAttribute 'IdleOfTheAgesLib\.DependencyIdentifierAttribute') | An attribute that can be applied to parameters to provide a key to the required dependency\. |
| [Result](Result 'IdleOfTheAgesLib\.Result') | A result object that can be returned with information\. |
| [Result&lt;T&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>') | A result object that can be returned with information\. |
| [ServiceAttribute&lt;TInterface&gt;](ServiceAttribute_TInterface_ 'IdleOfTheAgesLib\.ServiceAttribute\<TInterface\>') | An attribute that can be put on services to indicate they are a service\.   Using this attribute makes it so you don't have to register services in a [IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry'). |

| Interfaces | |
| :--- | :--- |
| [IDataLoader](IDataLoader 'IdleOfTheAgesLib\.IDataLoader') | Allows for loading in [ModData](ModData 'IdleOfTheAgesLib\.Models\.ModData') objects\. |
| [ILogger](ILogger 'IdleOfTheAgesLib\.ILogger') | A logger to log information to\. |
| [ILootLibrary](ILootLibrary 'IdleOfTheAgesLib\.ILootLibrary') | A library containing all [LootTable](LootTable 'IdleOfTheAgesLib\.Models\.ModJsonData\.LootTable')s\. |
| [IMod](IMod 'IdleOfTheAgesLib\.IMod') | The entry class for a Mod\.   Mod initialization happens in steps:             ... |
| [IModLibrary](IModLibrary 'IdleOfTheAgesLib\.IModLibrary') | Contains all mods that have been loaded\. |
| [IModObject](IModObject 'IdleOfTheAgesLib\.IModObject') | Contains all relevant mod data\. |

| Enums | |
| :--- | :--- |
| [ServiceLevelEnum](ServiceLevelEnum 'IdleOfTheAgesLib\.ServiceLevelEnum') | Can be used to indicate whether the service is only for private use, or also for public use\. |
