#### [IdleOfTheAgesLib](index.md 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib.md 'IdleOfTheAgesLib')

## ServiceAttribute Class

An attribute that can be put on services to indicate they are a service.  
  
Using this attribute makes it so you don't have to register services in a [IServiceRegistry](IdleOfTheAgesLib.DependencyInjection.IServiceRegistry.md 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry').

```csharp
public class ServiceAttribute : System.Attribute
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [System.Attribute](https://docs.microsoft.com/en-us/dotnet/api/System.Attribute 'System.Attribute') &#129106; ServiceAttribute

| Constructors | |
| :--- | :--- |
| [ServiceAttribute(Type, string, ServiceLevelEnum)](IdleOfTheAgesLib.ServiceAttribute.ServiceAttribute(System.Type,string,IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum).md 'IdleOfTheAgesLib.ServiceAttribute.ServiceAttribute(System.Type, string, IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum)') | Instantiates a new Service Attribute. |

| Properties | |
| :--- | :--- |
| [InterfaceType](IdleOfTheAgesLib.ServiceAttribute.InterfaceType.md 'IdleOfTheAgesLib.ServiceAttribute.InterfaceType') | The type of the interface this service is implementing. |
| [Key](IdleOfTheAgesLib.ServiceAttribute.Key.md 'IdleOfTheAgesLib.ServiceAttribute.Key') | The key for identifying this service. |
| [ServiceLevel](IdleOfTheAgesLib.ServiceAttribute.ServiceLevel.md 'IdleOfTheAgesLib.ServiceAttribute.ServiceLevel') | Indicates whether this service should be public or private. |
