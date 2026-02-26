This page is based on [this website.](https://threejs.org/manual/#en/fundamentals)

- WebGL is a low-level system to draw points, lines and triangles.
- Three js uses WebGL to draw shapes.
- Three js handles stuff like scenes, lights, shadows, materials, textures, 3d math...

## Basic Structure Of A Three JS App

![threejs-structure](https://github.com/user-attachments/assets/c9ab1225-9a6e-4076-bd3d-2d6cc22dd7e3)

There are 3 principle components of three js:

1. Renderer
2. Scene/Scenegraph
3. Camera

Other than those, there are components we are familiar with via various game engines:

- Mesh
- Geometry
- Material
- Texture
- Light
- Etc.

## Physics:

Newton mechanics are not built-in with Three js. However, there are some implementations that work with it:

- [Rapier](https://github.com/dimforge/rapier.js) (The one I used)
- [Jolt](https://github.com/jrouwe/JoltPhysics.js)
- [Ammo](https://github.com/kripken/ammo.js)

## Concrete Examples:

- [Geometry objects](https://threejs.org/manual/#en/primitives)
- [Materials](https://threejs.org/manual/#en/materials)
- [Physics](https://threejs.org/manual/#en/physics)

## Additional Notes:

- We have created 5 sample projects this week.
- There is a method to import geometries from apps like blender directly to Three js [explained here.](https://threejs.org/manual/#en/load-gltf) Batuhan will try it with a car geometry.
- I found [this](https://assetstore.unity.com/packages/tools/export-to-three-js-92192?srsltid=AfmBOoqFNxnao6wweLTv9F7-VJWaGfB0EjW4vLufdlIrBD3i1e1hibNm) product on asset store for exporting assets directly from unity. But it is too expensive. Maybe we can try [this one](https://needle.tools/)
- I have tried to get a build with vite, which was about 600 kbs only.
- There are some excellent projects [here](https://threejs.org/).


