## SWTOR Objects Tools:

### Quickscaler.
![](images/zg_swtor_tools_170.png)

**Requirements: a selection of objects.**

Scales all selected objects up or down by a factor, preserving their relative distances if their origins don't match. The idea behind the tool is to be able to quickly upscale all objects of a character or a scene to real life-like sizes (1 Blender unit = 1 m. or equivalent), as Blender requires such sizes to successfully calculate things like automatic weightmaps, physics simulations, etc.

**Cameras, lights and armatures are correctly scaled, and it acts only on non-parented and parent objects**, to avoid double-scaling children objects (typically, objects parented to a skeleton). **Objects set as insensitive to selection operations in the Outliner aren't affected by this tool**.

Any number between 1 and 100 can be manually entered. Recommended factors are:
* 10, for simplicity. It results in rather superheroically-sized characters.
* Around 7-8 for more realistic human heights.

<br>

### Merge Double Vertices.
![](images/zg_swtor_tools_180.png)

**Requirements: a selection of objects.**

Merges "duplicate" vertices (applies a "Merge By Distance" with a tolerance of 0.000001 m.), which usually solves many issues when fusing body parts or applying Subdivision or Multiresolution Modifiers to any SWTOR object, such as the appearance of seams in joined limbs or distorted holes when subdivided.
* Requires a selection of one or several game objects.
* When selecting multiple objects, the tool acts on each of them separately so as not to merge vertices of different objects by accident.
* To correct any possible normals problems derived from the operation, it performs a face area normals' averaging operation, too.
* Also, it sets each object's Auto Smooth to On (it's typically on by default, but, just in case…).
If we intend to subdivide objects such as weapons or some bits of armor that happen to be very simplistic, I suggest to test that subdividing immediately after merging doubles to check that there won't be problems that require additional massaging. That, or keeping non-merged duplicates of the objects, just in case we have to backtrack. 

<br>

### Merge Selected Double Vertices.
![](images/zg_swtor_tools_182.png)

**Requirements:**
* **A single object in Edit Mode.**
* **A selection of vertices (or edges or faces).**

The problem with merging duplicate vertices is that the tolerance that would guarantee no seams between joined limbs is lax enough to accidentally produce fused lips or teeth. So, the above mentioned Merge Double Vertices tool uses a 0.00001 tolerance that guarantees avoiding such accidents, but sometimes it fails to solve the appearance of seams, specially in the base of the neck where head objects join torso ones.

![](images/zg_swtor_tools_184.png)

What this tool allows us is to coarsely select the involved vertices (or edges and faces: it'll convert the selection to vertices anyway), no need to be overly precise, and apply a "Merge By Distance" with a tolerance high enough to solve the issue. The only requisite is to avoid the densest areas of the object such as the face, mouth, eyes, etc.

<br>

### Modifiers Tools.
![](images/zg_swtor_tools_190.png)

**Requirements: a selection of objects.**

They add to all selected objects Modifiers like Subdivision or Multires (for hiding SWTOR's models' low poly nature) and Displace and Solidify (to facilitate gear-over-full body workflows), with sensible settings as an easy starting point. There is a Modifiers removal button that only affects those Modifier types, preserving any other, such as the Armature modifier that results from parenting a skeleton. Also, there are buttons for moving such Armature modifiers to the top or the bottom of the Modifier Stack, and for ticking their "Preserve Volume" checkboxes, for both usefulness and experimentation.

* Requires a selection of one or several game objects.
* The Armature Modifier re-ordering buttons don't work by selecting Armature objects yet: only by selecting objects that have received Armature Modifiers. The former functionality will be considered for an update.

<br>

