#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib')

## ServiceAttribute Class

An attribute that can be put on services to indicate they are a service.  
  
Using this attribute makes it so you don't have to register services in a [IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib.DependencyInjection.IServiceRegistry').

```csharp
public class ServiceAttribute : System.Attribute
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [System.Attribute](https://docs.microsoft.com/en-us/dotnet/api/System.Attribute 'System.Attribute') &#129106; ServiceAttribute

| Constructors | |
| :--- | :--- |
| [ServiceAttribute(Type, string, ServiceLevelEnum)](ServiceAttribute.ServiceAttribute(Type,string,ServiceLevelEnum) 'IdleOfTheAgesLib.ServiceAttribute.ServiceAttribute(System.Type, string, IdleOfTheAgesLib.ServiceAttribute.ServiceLevelEnum)') | Initializes a new instance of the [ServiceAttribute](ServiceAttribute 'IdleOfTheAgesLib.ServiceAttribute') class. |

| Properties | |
| :--- | :--- |
| [InterfaceType](ServiceAttribute.InterfaceType 'IdleOfTheAgesLib.ServiceAttribute.InterfaceType') | Gets the type of the interface this service is implementing. |
| [Key](ServiceAttribute.Key 'IdleOfTheAgesLib.ServiceAttribute.Key') | Gets the key for identifying this service. |
| [ServiceLevel](ServiceAttribute.ServiceLevel 'IdleOfTheAgesLib.ServiceAttribute.ServiceLevel') | Gets indicates whether this service should be public or private. |
