>This Guide will teach you how to use the `D's Levels` Plugin in a `2D` Project

## Set up the project
1. create a new Project called `level_manager_example` or what ever you want.
2. In the new Project go to the `AssetLib` tab at the top of the screen
3. in the search bar at the top of the AssetLib window search for the `D's Levels` Plugin
![](images/Ds_levels_addon.png)
4. Download and Install the Plugin
![](images/ds_levels_addon_install.png)
5. Go to `Project > Project Settings > Plugins` and enable the D's Levels Plugin.
![](images/enable_plugin.png)

## Main Scene Setup
1. In a new scene add a `Node2D` and name it `main`
2. To `main` add a `LevelContainer2D`
![](images/main_scene_2d.png)

## Level 1 Setup
1. Create a new Scene and add a `Level2D` as the root Node.
2. Add a `sprite2D` ![](images/2d_level_tree_1.png)
3. Select the new sprite and drag the `icon.svg` from the file dock to the texture of the sprite
4. Duplicate the sprite with `CTRL + D` and move it around a few times ![](images/2d_level_fin.png)
5. Save the Level scene as `level_1.tscn` and the main scene as `main.tscn`
![](images/save_level_1.png)

## Adding the Level
1. Navigate to the `Levels` tab at the top of the Editor
2. in the `New Level Label` box type level 1
3. in the `New Level Path` box click the folder button and select `level_1.tscn` ![](images/level_1_entered.png)
4. click the Add Button
![](images/level_1_added.png)

## Playing the Level
1. press the play button in the top right corner.
2. when the select start scene popup comes up press select and choose `main.tscn`
![](images/select_start_scene.png)
3. The game should start!!
![](images/2d_level_1_running.png)