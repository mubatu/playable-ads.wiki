## PixiJS Examples
- [Examples v4](https://pixijs.io/examples-v4/#/demos-basic/container.js)
- [Examples v5+](https://pixijs.com/8.x/examples)

## Import
Both **Three.js** and **PixiJS** are typically imported the same way in modern JavaScript projects.

#### Example 1: ES Module imports

```js
// Three.js (ESM)
import * as THREE from "three";

// PixiJS (ESM)
import * as PIXI from "pixi.js";
```
#### Example 2: CDN imports

```html
<script type="module">
  // Three.js via CDN (ESM)
  import * as THREE from "https://cdn.jsdelivr.net/npm/three@0.161.0/build/three.module.js";

  // PixiJS via CDN (ESM)
  import * as PIXI from "https://cdn.jsdelivr.net/npm/pixi.js@8/dist/pixi.mjs";

  console.log(THREE, PIXI);
</script>
```

## Comparison
| Category                      | Three.js                                                                              | PixiJS                                                                             |
| ----------------------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Primary use                   | 3D rendering/engine                                                                   | 2D rendering/engine                                                                |
| Graphics API                  | WebGL | WebGL-focused 2D renderer  |
| Best for                      | 3D scenes, 3D games     | 2D games, sprite-heavy scenes               |
| Core scene model              | Scene + Camera + Meshes/Materials + Lights                                            | Stage/Containers + Sprites/Text/Graphics                                           |
| Camera & perspective          | Native, central concept (perspective/ortho cameras)                                   | Not a core concept (2D coordinates; camera-like behavior via container transforms) |
| Lighting & shadows            | Built-in lighting models, shadows                                     | No real 3D lighting/shadows (uses 2D filters/effects instead)                      |
| Asset pipeline                | Strong 3D asset support with glTF models                       | Strong 2D asset support                            |
| Animation                     | 3D animation; integrates with tween libs                    | Sprite/2D transforms; integrates with tween libs     |                    |        |                |                       |                           |
| Choose it when                | Need true 3D, realistic lighting, 3D models                             | Need fast, high-performance 2D rendering                  |
