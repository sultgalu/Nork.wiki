# What are assets?
First off, what data do we need to launch an actual game? We can define the following concepts
Scene - basically holds all the data needed for a game session. A game can contain multiple scenes, but only one is loaded at once.
A scene contains entities, which represent the scene nodes. A scene can also contain the scene graph, rendering / physics settings etc. .
An entity contains components, they add functionality to the entity.

But what do these components actually contain? They contain attributes for the entity, and as single responsibility from SOLID principles apply to them too, they should be made as small as possible.
We can have components that hold primitive data, such as Transform holding position, scale and rotation as vectores/quaternions (which just contain float values). Other examples are Kinematics, Tag, and custom components such as Strength, Health. These components are unique to an entity and are easily saved / loaded: We just need to read/write the actual data in binary form, or use some serialization (Nork uses Json).
There is also data that is harder to deal with, such as meshes and textures. They tend to be large in size and are not even stored on CPU accessible memory, which makes them expensive to load. For this reason they are shared between entities if possible (multiple cube objects, multiple objects with the same wood material).

An asset is something you can add to your game, share it between projects and reuse. It can be a whole scene node with multpiple subnodes, with thousands of components altogether. Or it can be a single component, or even just a texture you created in blender (these are called external assets, and first they need to be imported by the engine, which copies the asset to a compatible form).

Loading / storing assets such as textures and meshes requires an asset manager. Its work is to load, share and free these large assets. We usually refer to them via UIDs, by which we can locate their data on the file system, and also in the managers cache for sharing.