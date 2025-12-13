#### [IdleOfTheAgesLib](index 'index')

## IdleOfTheAgesLib\.DependencyInjection Namespace

| Classes | |
| :--- | :--- |
| [CyclicalDependencyException](CyclicalDependencyException 'IdleOfTheAgesLib\.DependencyInjection\.CyclicalDependencyException') | An exception that is thrown when 2 dependencies have a cyclical dependency on each other\. |

| Interfaces | |
| :--- | :--- |
| [IDependencyInjector](IDependencyInjector 'IdleOfTheAgesLib\.DependencyInjection\.IDependencyInjector') | A service that can inject objects with dependencies\. |
| [IResolver](IResolver 'IdleOfTheAgesLib\.DependencyInjection\.IResolver') | A resolver to resolve a dependency to an instance\. |
| [IResolver&lt;TType&gt;](IResolver_TType_ 'IdleOfTheAgesLib\.DependencyInjection\.IResolver\<TType\>') | A resolver to resolve a dependency to an instance\. |
| [IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary') | A library where services that are registered through a [IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry') can be obtained from\. |
| [IServiceRegistry](IServiceRegistry 'IdleOfTheAgesLib\.DependencyInjection\.IServiceRegistry') | A registry where services can be registered to, which can then be obtained through the [IServiceLibrary](IServiceLibrary 'IdleOfTheAgesLib\.DependencyInjection\.IServiceLibrary')\. |
