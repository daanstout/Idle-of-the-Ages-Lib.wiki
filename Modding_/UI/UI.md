# UI
UI is an important aspect of 2D Idle games, which is why Idle of the Ages puts a lot of focus on making a strong UI system.

Idle of the Ages uses Unity's Visual Elements system to build up the UI. This system works similar to HTML, except that we build it up manually through code, since we don't have access to the inspector.

In order to be able to create the UI in a controlled and reusable way, it is split in 2 parts, `UIManagers` and `UIElements`.

## UI Managers
UI Managers inherit from the `IUIManager<>` or `IUIManager` interface. This class is in charge of collecting the data required to build the UI, as well as responding to user actions. This means that UI Managers are the layer between the game logic and the UI.

## UI Elements
UI Elements extend the `Element<,>` class, passing in the type of `Visual Element` as the first type parameter, and the type of the data model as the second type parameter. This data model is where all the data required to build the UI will come from.