#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib')

## IMod Interface

The entry class for a Mod\.

Mod initialization happens in steps:
            
1. The [IModObject](IModObject 'IdleOfTheAgesLib\.IModObject') is created with the relevant objects for the mod.
2. Services with a [ServiceAttribute&lt;TInterface&gt;](ServiceAttribute_TInterface_ 'IdleOfTheAgesLib\.ServiceAttribute\<TInterface\>') are registered with the [IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry').
3. [RegisterPublicServices\(IServiceRegistry\)](IMod.RegisterPublicServices(IServiceRegistry) 'IdleOfTheAgesLib\.IMod\.RegisterPublicServices\(IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\)') is called, allowing for public services to be registered manually.
4. [RegisterServices\(IServiceRegistry\)](IMod.RegisterServices(IServiceRegistry) 'IdleOfTheAgesLib\.IMod\.RegisterServices\(IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\)') is called, allowing for private services to be registered manually.
5. [ModLoaded\(IServiceLibrary\)](IMod.ModLoaded(IServiceLibrary) 'IdleOfTheAgesLib\.IMod\.ModLoaded\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)') is called. Other mods are still to be loaded, so only do things that need to happen early.
6. [AppLoaded\(IServiceLibrary\)](IMod.AppLoaded(IServiceLibrary) 'IdleOfTheAgesLib\.IMod\.AppLoaded\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)') is called once the game and all mods have been loaded, but before the main menu is shown. This is where menu modifications and game modes should be loaded.
7. [GameLoaded\(IServiceLibrary\)](IMod.GameLoaded(IServiceLibrary) 'IdleOfTheAgesLib\.IMod\.GameLoaded\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)') is called once the player has selected a game. This is where most game modifications should go.

```csharp
public interface IMod
```

| Methods | |
| :--- | :--- |
| [AppLoaded\(IServiceLibrary\)](IMod.AppLoaded(IServiceLibrary) 'IdleOfTheAgesLib\.IMod\.AppLoaded\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)') | This function is called when the app has loaded, before the main menu is shown\. |
| [GameLoaded\(IServiceLibrary\)](IMod.GameLoaded(IServiceLibrary) 'IdleOfTheAgesLib\.IMod\.GameLoaded\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)') | This function is called when the game has loaded, when the player has selected a save\. |
| [LoadData\(IServiceLibrary\)](IMod.LoadData(IServiceLibrary) 'IdleOfTheAgesLib\.IMod\.LoadData\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)') | Loads data into the game\. |
| [ModLoaded\(IServiceLibrary\)](IMod.ModLoaded(IServiceLibrary) 'IdleOfTheAgesLib\.IMod\.ModLoaded\(IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary\)') | This function is called directly after the mod has been loaded\.   Keep in mind that mod loading in general is still in progress. |
| [RegisterPublicServices\(IServiceRegistry\)](IMod.RegisterPublicServices(IServiceRegistry) 'IdleOfTheAgesLib\.IMod\.RegisterPublicServices\(IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\)') | This function can be used to register services from this mod that should be accessible to other mods\.   Keep in mind that services registered here can only use other public services, or services provided by the base game.             services registered with [RegisterServices\(IServiceRegistry\)](IMod.RegisterServices(IServiceRegistry) 'IdleOfTheAgesLib\.IMod\.RegisterServices\(IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\)') can not be used within public services. |
| [RegisterServices\(IServiceRegistry\)](IMod.RegisterServices(IServiceRegistry) 'IdleOfTheAgesLib\.IMod\.RegisterServices\(IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry\)') | This function can be used to register the services used by the mod\.   The services registered are registered within the mod's namespace. |
