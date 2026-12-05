# Overview
The stat system is designed to be versatile for use of storing key stats like jump height, movement speed, etc. You can use int, float, UpgradableStat [class].

All the stats (scriptable objects) are stored in the stats manager on the main menu scene on the prefab P_GameManager, the prefab is located at `Assets > Prefabs > GameManagers > P_GameManager` *(May be wrong if prefabs are reorganized)*. The file for the stat manager located in `Assets > Scripts > Manager > RunBased > RunStatsM`.

> [!NOTE]
> All of the stats are located at `Assets > Scripts > Data > Stats`. 
> Both the script files for the scriptable objects and the stats scriptable objects themselves.



# Creating a new stat class 
Create a new folder in `Assets > Scripts > Data > Stats`.

Create a new script file.

Copy one of the existing stat classes and change the names accordingly.

# UpgradableStat [class]
> [!NOTE]
> Located at `Assets > Scripts > Data > Stats > Base > UpgradableStat`.

This allows storing a float value that can be upgraded. This is used for the player but you may find a use for it somewhere else.

The values are shown in the inspector of the scriptable object for any designer to tweak.

All fields and functions are public.