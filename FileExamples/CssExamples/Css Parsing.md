CSS parsing:

1. Start
    - Parse the first alphanumerical word (including periods and pounds)
2. Identifier parsing
    - Letter -> We are parsing a tag
    - `.` -> We are parsing a class
    - `#` -> We are parsing an id



CSS data structure we parse into:
``` csharp
public class StylePropertyData {
    // Contains all the properties with their data
}

public enum StyleTargetType {
    Tag,
    Class,
    Id
}

public class StyleIdentifier {
    // The type the style is for
    public StyleTargetType StyleTargetType { get; init; }
    // The name of the style (either the tag, class, or id)
    public string targetName { get; init; }
}

public class StyleData {
    // The target of the style
    public StyleIdentifier StyleTarget { get; init; }
    // The styles that apply to other stuff inside the object this style is for
    public List<StyleData> Children { get; init; }
}

private Dictionary<StyleIdentifier, StyleData> styles;
```