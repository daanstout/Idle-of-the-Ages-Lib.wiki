#### [IdleOfTheAgesLib](index 'index')

## IdleOfTheAgesLib Namespace

| Classes | |
| :--- | :--- |
| [DependencyIdentifierAttribute](IdleOfTheAgesLib.DependencyIdentifierAttribute 'IdleOfTheAgesLib.DependencyIdentifierAttribute') | An attribute that can be applied to parameters to provide a key to the required dependency. |
| [Result](IdleOfTheAgesLib.Result 'IdleOfTheAgesLib.Result') | A result object that can be returned with information. |
| [Result&lt;T&gt;](IdleOfTheAgesLib.Result_T_ 'IdleOfTheAgesLib.Result<T>') | A result object that can be returned with information. |
| [ServiceAttribute](IdleOfTheAgesLib.ServiceAttribute 'IdleOfTheAgesLib.ServiceAttribute') | An attribute that can be put on services to indicate they are a service.<br/><br/><br/>Using this attribute makes it so you don't have to register services in a [IServiceRegistry](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry'). |
| [UIManagerAttribute](IdleOfTheAgesLib.UIManagerAttribute 'IdleOfTheAgesLib.UIManagerAttribute') | Indicates that a class is an UI [Element](IdleOfTheAgesLib.UI.Element 'IdleOfTheAgesLib.UI.Element'). |

| Interfaces | |
| :--- | :--- |
| [IDataLoader](IdleOfTheAgesLib.IDataLoader 'IdleOfTheAgesLib.IDataLoader') | Allows for loading in [ModData](IdleOfTheAgesLib.Models.ModJsonData.ModData 'IdleOfTheAgesLib.Models.ModJsonData.ModData') objects. |
| [ILogger](IdleOfTheAgesLib.ILogger 'IdleOfTheAgesLib.ILogger') | A logger to log information to. |
| [IMod](IdleOfTheAgesLib.IMod 'IdleOfTheAgesLib.IMod') | The entry class for a Mod.<br/><br/><br/>Mod initialization happens in steps: |
| [IModLibrary](IdleOfTheAgesLib.IModLibrary 'IdleOfTheAgesLib.IModLibrary') | Contains all mods that have been loaded. |
| [IModObject](IdleOfTheAgesLib.IModObject 'IdleOfTheAgesLib.IModObject') | Contains all relevant mod data. |

| Enums | |
| :--- | :--- |
| [ServiceAttribute.ServiceLevelEnum](IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum 'IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum') | Can be used to indicate whether the service is only for private use, or also for public use. |
