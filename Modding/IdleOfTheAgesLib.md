#### [IdleOfTheAgesLib](index.md 'index')

## IdleOfTheAgesLib Namespace

| Classes | |
| :--- | :--- |
| [DependencyIdentifierAttribute](IdleOfTheAgesLib.DependencyIdentifierAttribute.md 'IdleOfTheAgesLib.DependencyIdentifierAttribute') | An attribute that can be applied to parameters to provide a key to the required dependency. |
| [Result](IdleOfTheAgesLib.Result.md 'IdleOfTheAgesLib.Result') | A result object that can be returned with information. |
| [Result&lt;T&gt;](IdleOfTheAgesLib.Result_T_.md 'IdleOfTheAgesLib.Result<T>') | A result object that can be returned with information. |
| [ServiceAttribute](IdleOfTheAgesLib.ServiceAttribute.md 'IdleOfTheAgesLib.ServiceAttribute') | An attribute that can be put on services to indicate they are a service.<br/><br/><br/>Using this attribute makes it so you don't have to register services in a [IServiceRegistry](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.md 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry'). |
| [UIManagerAttribute](IdleOfTheAgesLib.UIManagerAttribute.md 'IdleOfTheAgesLib.UIManagerAttribute') | Indicates that a class is an UI [Element](IdleOfTheAgesLib.UI.Element.md 'IdleOfTheAgesLib.UI.Element'). |

| Interfaces | |
| :--- | :--- |
| [IDataLoader](IdleOfTheAgesLib.IDataLoader.md 'IdleOfTheAgesLib.IDataLoader') | Allows for loading in [ModData](IdleOfTheAgesLib.Models.ModJsonData.ModData.md 'IdleOfTheAgesLib.Models.ModJsonData.ModData') objects. |
| [ILogger](IdleOfTheAgesLib.ILogger.md 'IdleOfTheAgesLib.ILogger') | A logger to log information to. |
| [IMod](IdleOfTheAgesLib.IMod.md 'IdleOfTheAgesLib.IMod') | The entry class for a Mod.<br/><br/><br/>Mod initialization happens in steps: |
| [IModLibrary](IdleOfTheAgesLib.IModLibrary.md 'IdleOfTheAgesLib.IModLibrary') | Contains all mods that have been loaded. |
| [IModObject](IdleOfTheAgesLib.IModObject.md 'IdleOfTheAgesLib.IModObject') | Contains all relevant mod data. |

| Enums | |
| :--- | :--- |
| [ServiceAttribute.ServiceLevelEnum](IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum.md 'IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum') | Can be used to indicate whether the service is only for private use, or also for public use. |
