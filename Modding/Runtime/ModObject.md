#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.Data](IdleOfTheAgesRuntime.Data 'IdleOfTheAgesRuntime.Data')

## ModObject Class

Contains all relevant mod data.

```csharp
public class ModObject :
IdleOfTheAgesLib.IModObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ModObject

Implements [IdleOfTheAgesLib.IModObject](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.IModObject 'IdleOfTheAgesLib.IModObject')

| Properties | |
| :--- | :--- |
| [Logger](ModObject.Logger 'IdleOfTheAgesRuntime.Data.ModObject.Logger') | Gets a logger to log data to. |
| [Mod](ModObject.Mod 'IdleOfTheAgesRuntime.Data.ModObject.Mod') | Gets the instance of the mod's initializer class. |
| [ModAssembly](ModObject.ModAssembly 'IdleOfTheAgesRuntime.Data.ModObject.ModAssembly') | Gets the mod's assembly. |
| [Namespace](ModObject.Namespace 'IdleOfTheAgesRuntime.Data.ModObject.Namespace') | Gets the namespace of the mod. |
| [ServiceLibrary](ModObject.ServiceLibrary 'IdleOfTheAgesRuntime.Data.ModObject.ServiceLibrary') | Gets the mod's private service library. |
| [ServiceRegistry](ModObject.ServiceRegistry 'IdleOfTheAgesRuntime.Data.ModObject.ServiceRegistry') | Gets the service registry from this mod to register services to. |

| Methods | |
| :--- | :--- |
| [Init()](ModObject.Init() 'IdleOfTheAgesRuntime.Data.ModObject.Init()') | Initializes the Mod Object. |
