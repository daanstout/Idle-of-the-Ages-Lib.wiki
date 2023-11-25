# Types of skill actions:

## Generating Actions

Generating actions are actions that generate resources out of nothing. These skills take no mandatory inputs, but inputs can be provided to augment and enhance the skill in one way or another.

General info per skill:
- Skill Loot Table
- Conditional Skill Loot Tables

### UI for Generating Skills

The UI for generating skills falls in 2 categories. You have large buttons and area views.

#### Large Buttons

Large buttons make each action appear as a large button on the screen that can be clicked on. Clicking on it starts that action.

Info required per action:
- Action Type Name
- Action Name
- XP per action
- Exportise per action
- Time per action
- Thumbnail for the action
- Action Loot Table

Optional information
- Action HP
- Action Refresh Time

#### Area Views

The Area View can be useful for actions that want to section different actions in groups. This can be used for combining similar actions to the same area, or for a more flavour way to combine actions together.  
To give an example, imagine a foraging skill. It would use the area views, allowing you to choose where to forage in different areas:
- Forest
    - Forest Proper
    - Forest River
    - Forest Cave
- Beach
    - Beach Proper
    - River Mouth
    - Rock Formation

An area can be collapsed. When collapsed, only the area's name is visible. When open, each action within that area is visible.

Info required per area:
- Area Name
- Thumbnail for the area (optional)
- Actions