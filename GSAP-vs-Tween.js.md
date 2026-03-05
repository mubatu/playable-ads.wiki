## Import
#### Example 1: ES Module imports

```js
// GSAP
import { gsap } from "gsap";

// Tween.js
import * as TWEEN from "@tweenjs/tween.js";
```
#### Example 2: CDN imports

```html
<script type="module">
  // GSAP
  import { gsap } from "https://cdn.jsdelivr.net/npm/gsap@3.14.2/index.js";

  // Tween.js
  import * as TWEEN from "https://unpkg.com/@tweenjs/tween.js@23.1.3/dist/tween.esm.js";

  console.log(gsap, TWEEN);
</script>
```

## Comparison
Category | GSAP | Tween.js
-- | -- | --
What it is | Full-featured animation platform | Lightweight tweening library
Size / footprint | Typically larger | Typically smaller
Works with Pixi / Three | Yes (tweens numeric props you apply to sprites/meshes) | Yes (same idea; you call update per frame)
Plays walk/run clips by itself | No (you still use Three AnimationMixer / Pixi runtime) | No (same)