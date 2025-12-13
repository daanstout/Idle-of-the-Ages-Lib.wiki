#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib](IdleOfTheAgesLib 'IdleOfTheAgesLib')

## ServiceAttribute\<TInterface\> Class

An attribute that can be put on services to indicate they are a service\.

Using this attribute makes it so you don't have to register services in a [IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry').

```csharp
public class ServiceAttribute<TInterface> : System.Attribute
```
#### Type parameters

<a name='IdleOfTheAgesLib.ServiceAttribute_TInterface_.TInterface'></a>

`TInterface`

The type of the interface that the service is implementing\.

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; [System\.Attribute](https://learn.microsoft.com/en-us/dotnet/api/system.attribute 'System\.Attribute') &#129106; ServiceAttribute\<TInterface\>

| Constructors | |
| :--- | :--- |
| [ServiceAttribute\(\)](ServiceAttribute_TInterface_.ServiceAttribute() 'IdleOfTheAgesLib\.ServiceAttribute\<TInterface\>\.ServiceAttribute\(\)') | An attribute that can be put on services to indicate they are a service\.   Using this attribute makes it so you don't have to register services in a [IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry'). |

| Properties | |
| :--- | :--- |
| [InterfaceType](ServiceAttribute_TInterface_.InterfaceType 'IdleOfTheAgesLib\.ServiceAttribute\<TInterface\>\.InterfaceType') | Gets the type of the interface this service is implementing\. |
| [Key](ServiceAttribute_TInterface_.Key 'IdleOfTheAgesLib\.ServiceAttribute\<TInterface\>\.Key') | Gets the key for identifying this service\.   Default = [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/keywords/null'). |
| [ServiceLevel](ServiceAttribute_TInterface_.ServiceLevel 'IdleOfTheAgesLib\.ServiceAttribute\<TInterface\>\.ServiceLevel') | Gets whether this service should be public or private\.   Default = [Public](ServiceLevelEnum#IdleOfTheAgesLib.ServiceLevelEnum.Public 'IdleOfTheAgesLib\.ServiceLevelEnum\.Public'). |
