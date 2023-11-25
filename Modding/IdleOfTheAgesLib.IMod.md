#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib.md 'IdleOfTheAgesLib')

## IMod Interface

The entry class for a Mod.  
  
Mod initialization happens in steps:  
              
1. The [IModObject](IdleOfTheAgesLib.IModObject.md 'IdleOfTheAgesLib.IModObject') is created with the relevant objects for the mod.  
2. Services with a [ServiceAttribute](IdleOfTheAgesLib.ServiceAttribute.md 'IdleOfTheAgesLib.ServiceAttribute') are registered with the [IServiceRegistry](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.md 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry').  
3. [RegisterPublicServices(IServiceRegistry)](IdleOfTheAgesLib.IMod.RegisterPublicServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry).md 'IdleOfTheAgesLib.IMod.RegisterPublicServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry)') is called, allowing for public services to be registered.  
4. [RegisterServices(IServiceRegistry)](IdleOfTheAgesLib.IMod.RegisterServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry).md 'IdleOfTheAgesLib.IMod.RegisterServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry)') is called, allowing for private services to be registered.  
5. [ModLoaded(IServiceLibrary)](IdleOfTheAgesLib.IMod.ModLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).md 'IdleOfTheAgesLib.IMod.ModLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary)') is called. Other mods are still to be loaded, so only do things that need to happen early.  
6. [AppLoaded(IServiceLibrary)](IdleOfTheAgesLib.IMod.AppLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).md 'IdleOfTheAgesLib.IMod.AppLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary)') is called once the game and all mods have been loaded, but before the main menu is shown. This is where menu modifications and game modes should be loaded.  
7. [GameLoaded(IServiceLibrary)](IdleOfTheAgesLib.IMod.GameLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).md 'IdleOfTheAgesLib.IMod.GameLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary)') is called once the player has selected a game. This is where most game modifications should go.

```csharp
public interface IMod
```

| Methods | |
| :--- | :--- |
| [AppLoaded(IServiceLibrary)](IdleOfTheAgesLib.IMod.AppLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).md 'IdleOfTheAgesLib.IMod.AppLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary)') | This function is called when the app has loaded, before the main menu is shown. |
| [GameLoaded(IServiceLibrary)](IdleOfTheAgesLib.IMod.GameLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).md 'IdleOfTheAgesLib.IMod.GameLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary)') | This function is called when the game has loaded, when the player has selected a save. |
| [ModLoaded(IServiceLibrary)](IdleOfTheAgesLib.IMod.ModLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary).md 'IdleOfTheAgesLib.IMod.ModLoaded(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary)') | This function is called directly after the mod has been loaded.<br/><br/><br/>Keep in mind that mod loading in general is still in progress. |
| [RegisterPublicServices(IServiceRegistry)](IdleOfTheAgesLib.IMod.RegisterPublicServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry).md 'IdleOfTheAgesLib.IMod.RegisterPublicServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry)') | This function can be used to register services from this mod that should be accessible to other mods.<br/><br/><br/>Keep in mind that services registered here can only use other public services, or services provided by the base game.<br/>            services registered with [RegisterServices(IServiceRegistry)](IdleOfTheAgesLib.IMod.RegisterServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry).md 'IdleOfTheAgesLib.IMod.RegisterServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry)') can not be used within public services. |
| [RegisterServices(IServiceRegistry)](IdleOfTheAgesLib.IMod.RegisterServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry).md 'IdleOfTheAgesLib.IMod.RegisterServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry)') | This function can be used to register the services used by the mod.<br/><br/><br/>The services registered are registered within the mod's namespace. |
