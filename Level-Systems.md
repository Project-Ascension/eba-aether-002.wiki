Introduction
------------
This page discusses all of the scripts required in a new scene. Each scene must have one each of the following unless otherwise stated:

* Bastet
* StatsBot
* MobBoss

Placing The Required Scripts
----------------------------
Each of these scripts should be placed on their own empty GameObject in the scene. The script's GameObject should have the same name as the script as other scripts will attempt to access them via their GameObject's name. (Capitalization counts.)

There should already be prefabs of each of these scripts under the project's `Assets/Prefabs` folder. Using these prefabs is preferable to creating a new empty GameObject for each scene as changes made in these prefabs will propagate through the system.

Creating Spawn Points
---------------------
The easiest way to create a spawn point is to place a SpawnPoint prefab in the scene's hierarchy and move it around in the 3D editor to the desired location. 

**A MobBoss object must be present in the scene for the SpawnPoints to work!**

Creating Enemy Mobs
-------------------
To create a type of Mob to be spawned in waves, first create a prefab of that Mob. Then, on the root of the prefab, place either a GenericMob script or a script that inherits from the GenericMob script.

To create a Mob that will live in the scene hierarchy and be spawned at the beginning of the level, simply place either a GenericMob script or a script that inherits from the GenericMob script on the root of the object.

**A MobBoss object must be present in the scene for the Mobs to work!**

**If you're spawning mobs from waves, at least one SpawnPoint must be present for the mobs to spawn!**