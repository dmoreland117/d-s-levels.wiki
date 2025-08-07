# 📘 Description

The `Levels` class is a **static singleton utility** for managing level transitions within your Godot game. It handles unloading the current level and loading new levels defined by `LevelData` resources, including spawn points and optional arguments passed between levels.

Key features include:

- Seamless level switching with support for named spawn points.
- Integration with loading screens and transition effects.
- Access to level metadata through the level storage.
- A centralized `LevelLoader` node to handle asynchronous loading.
- Utility functions to query available levels and the currently loaded level.

> **Note:** To function properly, a `LevelContainer2D` or `LevelContainer3D` node must be present Somewhere in your Game to act as the container for levels and UI elements such as loading screens and transitions.

This class is designed to simplify common level management tasks and provide a clean API for game flow control.

# 🔧 Methods

> `*` = Optional argument

## `change_to_level(level, spawn_point*, args*)`

### 📘 Description

Unloads any current levels and changes to the provided `LevelData` at the given `spawn_point` with optional `args`.

> **Note:** A `LevelContainer2D` or `LevelContainer3D` must be present in the scene for this to work.

### 🧩 Arguments

| Name         | Type         | Default   | Description                                                                 |
| ------------ | ------------ | --------- | --------------------------------------------------------------------------- |
| level        | `LevelData`  | —         | The level resource to load.                                                 |
| spawn\_point | `String`     | "default" | *(Optional)* The name of the `SpawnPoint` in the level to place the player. |
| args         | `Dictionary` | `{}`      | *(Optional)* Arguments passed to the new level and its level changer.       |

### 💡 Example

```gdscript
var level_data = Levels.get_level_storage().get_data_by_label("lvl2")
Levels.change_to_level(level_data, "start_point", {"score": 500})
```

---

## `change_to_start_level(spawn_point*, args*)`

### 📘 Description

Loads the default start level defined in the LevelDataStorage with an optional spawn point and arguments.

> **Note:** A `LevelContainer2D` or `LevelContainer3D` must be present in the scene for this to work.

### 🧩 Arguments

| Name         | Type         | Default   | Description                                     |
| ------------ | ------------ | --------- | ----------------------------------------------- |
| spawn\_point | `String`     | "default" | *(Optional)* The name of the `SpawnPoint`.      |
| args         | `Dictionary` | `{}`      | *(Optional)* Arguments passed to the new level. |

### 💡 Example

```gdscript
Levels.change_to_start_level("spawn2", {"player_hp": 100})
```

---

## `change_to_level_name(label, spawn_point*, args*)`

### 📘 Description

Changes to a level by its label name as defined in LevelDataStorage.

> **Note:** A `LevelContainer2D` or `LevelContainer3D` must be present in the scene for this to work.

### 🧩 Arguments

| Name         | Type         | Default   | Description                                      |
| ------------ | ------------ | --------- | ------------------------------------------------ |
| label        | `String`     | —         | The label name of the level.                     |
| spawn\_point | `String`     | "default" | *(Optional)* The name of the `SpawnPoint`.       |
| args         | `Dictionary` | `{}`      | *(Optional)* Arguments to pass to the new level. |

### 💡 Example

```gdscript
Levels.change_to_level_name("lvl1", "door_exit", {"inventory": player_inventory})
```

---

## `get_levels(include_hidden*)`

### 📘 Description

Returns a list of all levels available in `LevelDataStorage`.

### 🧩 Arguments

| Name            | Type   | Default | Description                                    |
| --------------- | ------ | ------- | ---------------------------------------------- |
| include\_hidden | `bool` | `false` | *(Optional)* Whether to include hidden levels. |

### 💡 Example

```gdscript
var all_levels = Levels.get_levels()
```

---

## `get_current_level()`

### 📘 Description

Returns the currently loaded level node.

> **Note:** A `LevelContainer2D` or `LevelContainer3D` must be present in the scene for this to work.

### 💡 Example

```gdscript
var current = Levels.get_current_level()
```

---

## `get_loader()`

### 📘 Description

Returns the current instance of the `LevelLoader` node used to load levels.

> **Note:** A `LevelContainer2D` or `LevelContainer3D` must be present in the scene for this to work.

### 💡 Example

```gdscript
var loader = Levels.get_loader()
```

---

## `load_level_in_background()`

### 📘 Description

This method is a stub and currently not implemented.

### 💡 Example

```gdscript
Levels.load_level_in_background()  # Will assert with "Not implemented yet"
```

*This Page of the D's Levels Wiki was partly written by ChatGPT*
