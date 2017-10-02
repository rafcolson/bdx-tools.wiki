# BDX-Tools

BDX-Tools is a collection of secondary tools for [BDX](https://github.com/GoranM/bdx), in particular, tools for the Dynamic Spacebar Menu, which can be accessed by pressing the space bar in the 3D view in [Blender](http://www.blender.org/). Searching for "tools" should be fastest.

![dynamic spacebar menu](https://user-images.githubusercontent.com/10002909/31049555-c49781e4-a635-11e7-8dad-5eab8fd94616.png)

### Java Package Synchronizer

Because Java texts and other resources, such as images, can be stored internally in a Blend file, a single Blend file could be all you need to store a small BDX project.

Over time a BDX game developer may have created and collected several of those small BDX projects or templates, which can be used in new projects later on. Importing a project would be as easy as putting the Blend file of that project in the new project's `blender` folder and renaming the `package` name of all the internal Java texts.

This tool will detect if the package names of the internal Java texts are not in sync with the BDX project, and will sync those if wanted.

![java package synchronizer](https://cloud.githubusercontent.com/assets/10002909/17989745/e6cc1168-6b2f-11e6-9ef8-8a90104c274d.png)

### Android Project Manager

After having created a BDX project for Android development a developer may have to utilize mobile sensors such as *Vibrator*, *Accelerometer*, *Gyroscope* or *Compass*. By default only *Accelerometer* and *Compass* are set to active.

BDX is built to leverage LibGDX. It's up to the game developer to manage LibGDX projects for Desktop, Android, Html or iOs. So, in order to use some of the mobile sensors, or to configure other properties, such as *Screen Orientation* and *Resolution Strategy*, relevant files within the project would have to be modified, which is explained in [this tutorial on mobile sensors](https://github.com/GoranM/bdx/wiki/Advanced-Tutorials%3A-Mobile-Sensors).

This tool will check properties related to mobile sensors in a BDX Android project and will modify those if wanted.

![android project manager](https://cloud.githubusercontent.com/assets/10002909/18071496/977f46e6-6e56-11e6-8018-84a23503c268.png)

### Plane Sectionalizer

A BDX project may contain large objects such as landscapes and cities. Such static objects may be too large for BDX to be able to export (exceeding the maximum of *4095 vertices* or *1365 triangles*). Or a game developer may use dynamic loading of sections.

This tool will multi-sect a plane into sections of a particular size. The normals will be customized automatically. Optionally a map of sections of materials of vertices is exported as a json file, to be able to manually create meshes in BDX. If more than one valid object is selected, sections of the joined object will be created and will be named after the active selected object. Applying modifiers includes converting Particle Systems.

![plane sectionalizer](https://user-images.githubusercontent.com/10002909/31050233-e2671298-a644-11e7-945d-e4ffbd3fa2ce.png)