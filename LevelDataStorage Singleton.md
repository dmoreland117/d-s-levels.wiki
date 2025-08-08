# 📘 Description

The `LevelDataStorage` class is a **static singleton** used by the D's Levels plugin to manage and persist level metadata. It stores and retrieves `LevelData` objects, stores the default player scene path, and defines the default start level.

Key features include:

* Managing a list of all available `LevelData` entries.
* Assigning a default starting level.
* Retrieving level data by label, index, or file path.
* Handling the player scene reference used during level loading.
* Saving and loading level metadata to and from JSON files.

> **Note:** `LevelDataStorage` is automatically used by the `Levels` class and its editor plugin UI to populate and save level information.
---

# 🔧 Methods

> `*` = Optional argument

## `add_data(data)`

### 📘 Description

Adds a `LevelData` to the storage and saves the updated list to a JSON file.

### 🧹 Arguments

| Name | Type        | Description            |
| ---- | ----------- | ---------------------- |
| data | `LevelData` | The level data to add. |

### 💡 Example

```gdscript
LevelDataStorage.add_data(my_level_data)
```

---

## `edit_data(index, data)`

### 📘 Description

Replaces an existing `LevelData` at the given index and saves the storage.

### 🧹 Arguments

| Name  | Type        | Description                    |
| ----- | ----------- | ------------------------------ |
| index | `int`       | Index of the level to replace. |
| data  | `LevelData` | New level data to use.         |

### 💡 Example

```gdscript
LevelDataStorage.edit_data(0, updated_data)
```

---

## `remove_data(index)`

### 📘 Description

Removes a `LevelData` entry at the given index.

### 🧹 Arguments

| Name  | Type  | Description                   |
| ----- | ----- | ----------------------------- |
| index | `int` | Index of the level to remove. |

### 💡 Example

```gdscript
LevelDataStorage.remove_data(2)
```

---

## `set_start_level(index)`

### 📘 Description

Sets the index of the level that should load by default on game start.

### 🧹 Arguments

| Name  | Type  | Description                |
| ----- | ----- | -------------------------- |
| index | `int` | Index of the level to set. |

### 💡 Example

```gdscript
LevelDataStorage.set_start_level(1)
```

---

## `get_start_level()`

### 📘 Description

Returns the `LevelData` defined as the start level.

### 💡 Example

```gdscript
var start_level = LevelDataStorage.get_start_level()
```

---

## `get_data_list(include_hidden*)`

### 📘 Description

Returns a list of `LevelData` entries, optionally including hidden levels.

### 🧹 Arguments

| Name            | Type   | Default | Description                         |
| --------------- | ------ | ------- | ----------------------------------- |
| include\_hidden | `bool` | `false` | *(Optional)* Include hidden levels. |

### 💡 Example

```gdscript
var levels = LevelDataStorage.get_data_list(true)
```

---

## `get_data_by_label(label)`

### 📘 Description

Returns a `LevelData` entry with the matching label.

### 🧹 Arguments

| Name  | Type     | Description              |
| ----- | -------- | ------------------------ |
| label | `String` | The label to search for. |

### 💡 Example

```gdscript
var data = LevelDataStorage.get_data_by_label("level_1")
```

---

## `get_data_by_path(path)`

### 📘 Description

Returns a `LevelData` whose scene path matches the provided path.

### 🧹 Arguments

| Name | Type     | Description              |
| ---- | -------- | ------------------------ |
| path | `String` | Path of the level scene. |

### 💡 Example

```gdscript
var level = LevelDataStorage.get_data_by_path("res://scenes/level_1.tscn")
```

---

## `get_data_by_index(index)`

### 📘 Description

Returns the `LevelData` at the given index.

### 🧹 Arguments

| Name  | Type  | Description            |
| ----- | ----- | ---------------------- |
| index | `int` | The index to retrieve. |

### 💡 Example

```gdscript
var level = LevelDataStorage.get_data_by_index(0)
```

---

## `get_index_by_label(label)`

### 📘 Description

Returns the index of the `LevelData` with the specified label.

### 🧹 Arguments

| Name  | Type     | Description         |
| ----- | -------- | ------------------- |
| label | `String` | Label of the level. |

### 💡 Example

```gdscript
var index = LevelDataStorage.get_index_by_label("boss_room")
```

---

## `has_data(label)`

### 📘 Description

Returns whether a `LevelData` with the given label exists.

### 🧹 Arguments

| Name  | Type     | Description         |
| ----- | -------- | ------------------- |
| label | `String` | The label to check. |

### 💡 Example

```gdscript
if LevelDataStorage.has_data("intro"):
    print("Intro level exists.")
```

---

## `get_player_scene_path()`

### 📘 Description

Returns the default player scene path used by the level system.

### 💡 Example

```gdscript
var player_path = LevelDataStorage.get_player_scene_path()
```

---

## `set_player_scene_path(path)`

### 📘 Description

Sets the default player scene path to be used when spawning the player.

### 🧹 Arguments

| Name | Type     | Description               |
| ---- | -------- | ------------------------- |
| path | `String` | Path to the player scene. |

### 💡 Example

```gdscript
LevelDataStorage.set_player_scene_path("res://actors/player.tscn")
```

---

## `is_start_level(data)`

### 📘 Description

Checks whether the given `LevelData` is the start level.

### 🧹 Arguments

| Name | Type        | Description                |
| ---- | ----------- | -------------------------- |
| data | `LevelData` | The level data to compare. |

### 💡 Example

```gdscript
if LevelDataStorage.is_start_level(my_data):
    print("This is the start level!")
```

---

## `save_at_settings_path()`

### 📘 Description

Saves the current storage to disk using the plugin’s configured storage path.

### 💡 Example

```gdscript
LevelDataStorage.save_at_settings_path()
```

---

## `load_from_settings_path()`

### 📘 Description

Loads the storage from a JSON file at the default path.

### 💡 Example

```gdscript
LevelDataStorage.load_from_settings_path()
```

---

## `is_storage_loaded()`

### 📘 Description

Returns `true` if the storage has already been loaded from disk.

### 💡 Example

```gdscript
if !LevelDataStorage.is_storage_loaded():
    LevelDataStorage.load_from_settings_path()
```

---

*This Page of the D's Levels Wiki was partly written by ChatGPT.*
