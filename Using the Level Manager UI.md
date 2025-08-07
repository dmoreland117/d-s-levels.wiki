This guide will walk you through using the Level Management UI in the Godot D’s Levels Plugin. It helps you organize, configure, and add, remove and edit levels.

---

# Accessing the Level Management UI

1. Open the Level Management UI via the Levels Button at the top of the Godot Editor.
2. Make shure that the Levels Tab is selected in the Level Manager Window.

![Level Management UI - Overview](images/level_1_added.png)
*Screenshot: The main Level Management UI panel.*

---

## Adding Levels
To add a new level:
1. Fill in the new level's label and scene path.
2. Click the **Add** button.
3. The new level will appear in the list.

---

## Editing Level Properties

Select the Pencil icon on a Level to edit its properties:

- **Label:** Unique identifier used for level switching in code.
- **Description:** Info about the level mostly for showing on the loading screen.
- **Path:** The scene resource to load.
- **Hidden:** If checked, the level won't appear when calling `Levels.get_all_levels()` unless explicitly requested.
- **Show Loading Screen:** Enable or disable loading screens for this level.
- **Loading Screen Name:** Name of the loading screen to use when switching to this level.
- **Loading Screen Background Path:** Path to a background image for the loading screen.


![Edit Level Properties Screenshot](images/level_manager_edit_level.png)

# Accessing the Loading Screen Management UI

1. Open the Loading Screen Management UI via the Levels Button at the top of the Godot Editor.
2. Make shure that the Loading Screens Tab is selected in the Level Manager Window.



---

## Adding Loading Screens
To add a new Loading Screen:
1. Fill in the new Loading Screebs's label and scene path.
2. Click the **Add** button.
3. The new Loading Screen will appear in the list.