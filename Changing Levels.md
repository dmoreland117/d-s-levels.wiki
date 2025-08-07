The [[Levels Singleton]] class provides methods to change between levels using different strategies. This guide demonstrates how to use each method and the supported arguments.

> Note: The `Levels` class requires a `LevelContainer2D` or `LevelContainer3D` node to function properly. This node acts as the container for levels and UI elements such as loading screens and transitions To learn how to set up a basic project see the [[2D Minimal Tutorial]].

---

## Method: `change_to_level`

```gdscript
Levels.change_to_level(level_data, "spawn_point", args)
```

### Description

Unloads any current levels and changes to the provided `LevelData` at the specified spawn point with optional arguments.

### Example

```gdscript
Levels.change_to_level(
    level_data,
    "start",
    {
        ARG_TRANSITION_NAME: "fade",
        ARG_TRANSITION_SPEED: 1.0,
        ARG_LOADING_SCREEN_NAME: "BasicLoader",
        ARG_SHOW_LOADING_SCREEN: true
    }
)
```

---

## Method: `change_to_level_name`

```gdscript
Levels.change_to_level_name("level_label", "spawn_point", args)
```

### Description

Looks up the `LevelData` by its label name from `LevelDataStorage` and calls `change_to_level`.

### Example

```gdscript
Levels.change_to_level_name(
    "Level_1",
    "player_spawn",
    {
        ARG_TRANSITION_NAME: "slide",
        ARG_TRANSITION_SPEED: 1.2
    }
)
```

---

## Method: `change_to_start_level`

```gdscript
Levels.change_to_start_level("spawn_point", args)
```

### Description

Loads the start level defined in `LevelDataStorage` with optional spawn point and arguments.

### Example

```gdscript
Levels.change_to_start_level("default", { ARG_SHOW_LOADING_SCREEN: true })
```

---

## Supported `args` Keys

These arguments can be passed in the `args` dictionary to customize transitions and loading screen behavior when changing levels.

| Key Constant              | Type     | Default  | Description                                                             |
| ------------------------- | -------- | -------- | ----------------------------------------------------------------------- |
| `ARG_TRANSITION_NAME`     | `String` | `"fade"` | Name of the transition effect (e.g. `fade`, `slide`).                   |
| `ARG_TRANSITION_SPEED`    | `float`  | `1.0`    | Speed multiplier for the transition effect.                             |
| `ARG_LOADING_SCREEN_NAME` | `String` | `""`     | Name of the loading screen to show.                                     |
| `ARG_SHOW_LOADING_SCREEN` | `bool`   | `false`  | Forces the loading screen to show even if the level doesn't require it. |

---

For more advanced usage, you can combine these methods and arguments to create seamless transitions with loading screens and control how levels are changed at runtime.
