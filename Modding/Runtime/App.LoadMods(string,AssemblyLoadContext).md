#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime](IdleOfTheAgesRuntime 'IdleOfTheAgesRuntime').[App](App 'IdleOfTheAgesRuntime.App')

## App.LoadMods(string, AssemblyLoadContext) Method

Loads all the mods in the provided folder.

```csharp
public IdleOfTheAgesLib.Result LoadMods(string rootPath, System.Runtime.Loader.AssemblyLoadContext assemblyLoadContext);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.App.LoadMods(string,System.Runtime.Loader.AssemblyLoadContext).rootPath'></a>

`rootPath` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The folder the mods are all in.

<a name='IdleOfTheAgesRuntime.App.LoadMods(string,System.Runtime.Loader.AssemblyLoadContext).assemblyLoadContext'></a>

`assemblyLoadContext` [System.Runtime.Loader.AssemblyLoadContext](https://docs.microsoft.com/en-us/dotnet/api/System.Runtime.Loader.AssemblyLoadContext 'System.Runtime.Loader.AssemblyLoadContext')

The load context to load the mod assemblies with.

#### Returns
[IdleOfTheAgesLib.Result](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result 'IdleOfTheAgesLib.Result')  
Whether the loading of the mods contained any errors.