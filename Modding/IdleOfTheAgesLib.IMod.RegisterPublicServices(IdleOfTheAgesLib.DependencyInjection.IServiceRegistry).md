#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib.md 'IdleOfTheAgesLib').[IMod](IdleOfTheAgesLib.IMod.md 'IdleOfTheAgesLib.IMod')

## IMod.RegisterPublicServices(IServiceRegistry) Method

This function can be used to register services from this mod that should be accessible to other mods.  
  
Keep in mind that services registered here can only use other public services, or services provided by the base game.  
            services registered with [RegisterServices(IServiceRegistry)](IdleOfTheAgesLib.IMod.RegisterServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry).md 'IdleOfTheAgesLib.IMod.RegisterServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry)') can not be used within public services.

```csharp
void RegisterPublicServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry serviceRegistry);
```
#### Parameters

<a name='IdleOfTheAgesLib.IMod.RegisterPublicServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry).serviceRegistry'></a>

`serviceRegistry` [IServiceRegistry](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.md 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry')

The service registry to register services to.