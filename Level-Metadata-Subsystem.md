# Overview
The Level Metadata Subsystem provides a data-driven layer between level assets and gameplay logic. 

Instead of embedding gameplay behavior directly into models, textures or engine code, levels provide a separate metadata file taht describes what elements in the environments represent. 

The visual level and gameplay information are stored separately.
```
levels/
└── test_level/
    ├── level_model.glb
    └── level_metadata.json
```

`level_model.glb` contains the visual scene created in Blender.
`level_metadata.json` contains gameplay-related information such as 
1. collision configuration
1. spawn settings
1. surface types
1. object properties
1. environmental zones

This subsystem allow the gameplay system to understand the environment without needing to inspect visual assets.

The subsystem follows common DX concepts.
1. Separation of Concern
> Visual assets and gameplay data should be independent. A Blender model should describe how something looks, while metadata describes what it does.

2. Data-drive Gameplay
> Gameplay systems should retrieve information from leve data rather than replying on hardcoded object names or assumptions. 

(Not)
```python
if floor == "Road":
    play_stone_sound()
```

(Yes)  
```
COL_Road -> metadata.json -> surface = stone
```

3. Level design friendly
> Level designs can be easily modify for their level behavior by editing metadata rather than changing engine code.
---
# Architecture Overview

<img width="846" height="1030" alt="Level Metadata Subsystem Workflow" src="https://github.com/user-attachments/assets/c7efd236-4861-4fed-9754-4853a60bc0a2" />

## LeveManager
`LevelManager` is responsible for loading, managing, and preparing a playable level inside the engine. It acts as the bridge between external level resources (3D models, metadata files, and collision meshes) and the gameplay systems that need access to them.

The main design goal of LevelManager is to keep visual assets separated from gameplay logic.

Instead of hardcoding level behavior inside game code, the level itself provides information through:

```
levels/
└── test_level/
    ├── level_model.glb
    └── level_metadata.json
```
The 3D model contains the visual representation of the world, while the metadata describes gameplay-related properties such as spawn points, collision settings, surfaces, objects, and environmental information.

The `LevelManager` loads both resources and prepares them for other systems such as the player controller, physics system, audio system, and interaction system.

---

The constructor initializes the references required for managing a level.

```python
def __init__(self, base):
    self.base = base

    self.metadata = MetadataManager()

    self.current_level = None
    self.current_level_path = None

    self.spawn_point = None
    self.collision_root = None
```
`base` is the Panda3D application instance. It provides access to important engine systems such as:

* model loading
* scene graph (render)
* collision system
* window management

The manager also creates a MetadataManager instance. This allows the level loader to access gameplay information stored inside level_metadata.json.

Variable | Purpose
-- | --
current_level | Reference to the loaded 3D model
current_level_path | Folder containing the level resources
spawn_point | Location where the player starts
collision_root | Parent node containing generated collision objects

### Loading Level

The main entry point is `load_level(level_folder)`. This function performs the complete level initialization process.

The loading sequence is as follows:

1. Unload previous level
2. Load Metadata
3. Find level model
4. Load 3D environment
5. Find spawn point
6. Generate collision
7. Level Ready

## Clearing Previous Level

Before loading a new level, the manager removes existing resources. This prevents old collision objects, models, and metadata from remaining active when switching between levels.
```python
self.unload_level()
self.metadata.unload()
```
### Loading Level Metadata

The metadata file is loaded before the model. The metadata file defines gameplay information that does not belong inside the visual model.
```python
metadata_file = level_folder / "level_metadata.json"

if not self.metadata.load(metadata_file):
    return False
```
```json
{
    "collision": {
        "mask": 1,
        "node_prefix": "COL_"
    },

    "spawn": {
        "offset": [0,0,1]
    }
}
```
As stated above, this allows the engine to understand the level without inspecting visual materials or textures.

### Finding and Loading the Level Model

The manager supports multiple model formats and the first existing file is selected. 
```python
supported_models = [
    "level_model.glb",
    "level_model.gltf",
    "level_model.bam"
]
```
```python
for filename in supported_models:

    path = level_folder / filename

    if path.exists():
        return path
```
This allows the pipeline to change formats without modifying the engine.

`*.glb` can be replaced by `*.bam` without changing gameplay code. Though `*.bam` converted by `blend2bam` library does not work reliably and will not be used.

Once the model is found, Panda3D loads it and the loaded model becomes part of the main scene graph.

```python
self.current_level = self.base.loader.loadModel(
    model_file.as_posix()
)

self.current_level.reparentTo(
    self.base.render
)
```

### Spawn Point Detection

Spawn points are created inside Blender using an Empty object named `SpawnPoint`.

After exporting to `.glb`, Panda3D can search the scene graph. 
```python
spawn = self.current_level.find(
    "**/SpawnPoint"
)
```
If found, the reference is stored and the player system can later request it. This avoids hardcoding player location. 
```python
self.spawn_point = spawn
```
```python
spawn = level_manager.get_spawn_point()
```

### Missing Model Handling

If no unsupported model exists, instead of crashing, the engine creates a simple text object.
```python
self.current_level = self.create_placeholder()
```
```python
text.setText(
    "Missing level model"
)
```
This provides a visible debugging indicator during development.

### Collision System

One of the main responsibilities of LevelManager is converting Blender collision meshes into Panda3D collision objects. 

The level uses specially named meshes to achieve this.
```
COL_Terrain
COL_Road
COL_Wall
```

These meshes are not visible gameplay objects. They are simplied geometry created specifically for physics.

The metadata defines the naming convention.

```json
{
    "collision":{
        "node_prefix":"COL_"
    }
}
```

The collision pipeline begins and the manager reads collision settings. The collision mask controls which object interact with the physics system.
```python
self.load_collision(level_folder)
```
```python
settings = self.metadata.get_collision()

mask = BitMask32.bit(
    settings.get("mask",1)
)
```

The manager searches the loaded model and any object beginning with `COL_` is treated as collision geometry.

```python
collision_meshes = (
    self.current_level.findAllMatches(
        "**/COL_*"
    )
)
```

### Converting Mesh Geometry into Collision

Panda3D cannot directly use Blender meshes as physics objects so the manager extracts the mesh vertices and the geometry is converted into triangles. Each triangle becomes a collision surface.

```python
reader = GeomVertexReader(
    geom.getVertexData(),
    "vertex"
)
```
```python
collision_node.addSolid(
    CollisionPolygon(*points)
)
```

### Debug Collision Mode

During development, collision meshes can be visualized:

```python
if debug_collision:

    collision_mesh.show()

    collision_mesh.setColor(
        1,0,0,1
    )

    collision_mesh.setRenderModeWireframe()
```
This allow developers to inspect collision geometry. 

This setting is controlled from metadata with a flag.
```json
{
    "collision":{
        "debug":true
    }
}
```

### Collision Fallback

If no collision meshes exist, the system can optionally create primitive collision.

```python
fallback = settings.get("fallback")

if fallback:
    self._load_box_collision(
        fallback,
        mask
    )
```
```json
{
    "collision":{
        "fallback":{
            "type":"box",
            "center":[0,0,0],
            "half_extents":[10,10,1]
        }
    }
}
```
## MetadataManager 

`MetadataManager` is a lightweight subsystem responsible for handling level metadata independently from the actual 3D assets. `LevelManager` handles loading the physical level, collision geometry, and locating objects inside the scene graph, and `MetadataManager` provides a centralized way for other gameplay systems to query additional information about the level.

```
Player walks on COL_GrassFloor
        |
        v
Ground detector finds collision object
        |
        v
MetadataManager checks:
collision_surfaces:
    COL_GrassFloor -> grass
        |
        v
Audio system plays grass footsteps
```

When created, the manager starts with an empty directory. The `_metadata` variables stores the entire contents of the current level's `level_metadata.json`.

```python
def __init__(self):
    self._metadata = {}
```

The structure is then stored directly. Other engine systems do not directly access this directory. Instead they use query functions provided by `MetadataManager`.

```python
self._metadata = {
    "level": {...},
    "collision": {...},
    "surface_types": {...}
}
```

### Loading Metadata

The `load()` function is responsible for reading a level metadata file.

```python
def load(self, metadata_path):

    metadata_path = Path(metadata_path)
```

The provided path is converted into a Path object, allowing safer cross-platform file handling.

Before loading, the system checks whether the file exists:

```python
if not metadata_path.exists():

    print("[MetadataManager] ERROR:")
    print(f"Missing file: {metadata_path}")

    return False
```

If the file does not exist, loading fails and the level manager can decide how to handle the error.

The actual JSON loading happens here:

```python
with metadata_path.open("r", encoding="utf-8") as file:

    self._metadata = json.load(file)
```

The JSON file is converted into a Python dictionary and stored internally. After successfully loading, the manager returns `True`.

---
### Unloading Metadata

When changing levels, old metadata should not remain in memory.
The unload() function clears the current metadata to ensure that loading a new level starts with a clean state. 

The `LevelManager` calls this whenever a level is replaced.

```python
def unload(self):

    self._metadata = {}
```
---
### Metadata Query Functions
Istead of allowing other systems to access `_metadata` directly, the manager provides specific query functions.

This keeps the rest of the engine independent from the exact JSON structure.

---

#### Level Information

```python
def get_level(self):

    return self._metadata.get("level", {})
```
This returns general level information.

Metadata:
```json
"level": {
    "name": "Forest",
    "version": 1
}
```

Usage:
```python
level = metadata.get_level()

print(level["name"])
```

#### Collision Configuration

```python
def get_collision(self):

    return self._metadata.get("collision", {})
```
This provides collision-related settings.

Metadata:
```json
"collision": {
    "mask": 1,
    "node_prefix": "COL_",
    "debug": true
}
```
`LevelManager` uses this information when creating collision geometry. This allows collision behavior to be changed without modifying Python code.

#### Spawn Configuration

```python
def get_spawn(self):

    return self._metadata.get("spawn", {})
```

Metadata:
```json
"spawn": {
    "offset": [0,0,1]
}
```
The player system can use this offset to adjust the final spawn position.

#### Surface Data

Surface information is stored separately from geometry.

```json
"surface_types": {

    "grass": {

        "footstep_sound": "grass",
        "footstep_volume": 0.6

    }

}
```

The manager exposes this through this function call.

```python
def get_surface(self, surface_name):

    return self._metadata.get(
        "surface_types",
        {}
    ).get(surface_name)
```

Usage:
```python
surface = metadata.get_surface("grass")
```

Returned metadata:
```json
{
    "footstep_sound": "grass",
    "footstep_volume": 0.6
}
```

#### Collision Surface Mapping

Collision meshes themselves should not contain gameplay logic. Instead, the collision object name can be mapped to a surface type.

```json
"collision_surfaces": {

    "COL_Grass":

    {
        "surface": "grass"
    }

}
```

The manager exposes this with this function call. This allows Blender object names to act as identifiers without storing gameplay logic inside the model.
```python
def get_collision_surface(self, collision_name):

    return (
        self._metadata
        .get("collision_surfaces", {})
        .get(collision_name, {})
        .get("surface")
    )
```

Usage:
```python
surface = metadata.get_collision_surface(
    "COL_Grass"
)
```

Returned Value:
```
grass
```
---

### Node Metadata Lookup

This function connects Panda3D scene objects with metadata. 

```python
def get_node_metadata(self, node):
```

It checks whether a node has metadata tag and if the tag exists, the ID is used to retrieve object information. 

```python
def get_node_metadata(self, node):
        """
        Resolve a Panda3D node using its metadata tag.
        """

        if not node.hasTag("metadata"):
            return None

        object_id = node.getTag("metadata")

        return self.get_object(object_id)
```

### Accessing Raw Metadata

```python
@property
def data(self):

    return self._metadata
```

This property provides direct access when needed. This should be used carefully because it bypasses the abstraction layer.

Most engine systems should use the dedicated getter functions instead.



### Incomplete

> Object Metadata
> Object Type definitions
> Zone metadata 

are incomplete.

