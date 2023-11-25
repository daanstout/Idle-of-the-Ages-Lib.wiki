#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib.md 'IdleOfTheAgesLib').[IMod](IdleOfTheAgesLib.IMod.md 'IdleOfTheAgesLib.IMod')

## IMod.RegisterServices(IServiceRegistry) Method

This function can be used to register the services used by the mod.  
  
The services registered are registered within the mod's namespace.

```csharp
void RegisterServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry serviceRegistry);
```
#### Parameters

<a name='IdleOfTheAgesLib.IMod.RegisterServices(IdleOfTheAgesLib.DependencyInjection.IServiceRegistry).serviceRegistry'></a>

`serviceRegistry` [IServiceRegistry](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.md 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry')

The service registry to register services to.