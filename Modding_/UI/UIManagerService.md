# The UIManagerService

The `IUIManagerService` interface handles all the managers. From here, UI Managers can be obtained to create UI parts. UI Managers aren't directly requested, instead you say what kind of element you want, optionally with a key to select which one you want, and the interface will return a manager that you can use for that. This means that you don't know which exact manager you want.  
It is currently not possible to pass data between managers, though this is something that will be added in the future.  
Registering managers can be done by either putting the `UIManagerAttribute` on the manager class, passing in the type of element it will manage, or by calling `RegisterManager`.

## Members

### RegisterManager
Registers an `IUIManager` to the manager.