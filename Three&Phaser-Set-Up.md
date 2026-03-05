## 🛠️ Complete Step-by-Step Setup Guide

Follow these steps to recreate the entire framework from scratch.

### Step 1: Project Initialization

First, ensure you have [Node.js](https://nodejs.org/) installed. Open your terminal and create a new vanilla Vite project:

```bash
# 1. Create a Vite Vanilla JS project
npm create vite@latest playable-ad-framework -- --template vanilla

# 2. Navigate into the project directory
cd playable-ad-framework

# 3. Install core game engines
npm install three phaser

# 4. Install build and optimization tools (devDependencies)
npm install --save-dev vite-plugin-singlefile adm-zip sharp @gltf-transform/cli gltf-pipeline
```

### Step 2: Project Configuration

Create a `vite.config.js` file in the root directory (next to `package.json`) to configure the single-file build process:

**`vite.config.js`**
```javascript
import { defineConfig } from 'vite';
import { viteSingleFile } from 'vite-plugin-singlefile';

export default defineConfig({
    plugins: [viteSingleFile()],
    build: {
        chunkSizeWarningLimit: 5120, // 5MB limit warning
        cssCodeSplit: false,
        rollupOptions: {
            output: { manualChunks: undefined },
        },
    },
});
```

Update the `"scripts"` section in your **`package.json`**:
```json
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "generate-ad": "node build-ad.js"
  }
```

### Step 3: Architecture & UI Setup

Replace the contents of `index.html` and `style.css` to set up the Layered Canvas.

**`index.html`**
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <title>Playable Ad</title>
  </head>
  <body>
    <div id="app">
      <canvas id="three-canvas"></canvas>
      <div id="phaser-container"></div>
    </div>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

**`style.css`**
```css
body, html { margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden; background-color: #222; }
#app { position: relative; width: 100vw; height: 100vh; }
#three-canvas { position: absolute; top: 0; left: 0; z-index: 1; width: 100%; height: 100%; }
#phaser-container { position: absolute; top: 0; left: 0; z-index: 2; width: 100%; height: 100%; pointer-events: none; }
#phaser-container canvas { pointer-events: auto; }
```

### Step 4: The Core Logic (JavaScript)

Create the following three files inside the **`src/`** folder.

**1. `src/main.js`** (The Entry Point)
```javascript
import './style.css';
import { initThreeJS } from './ThreeScene.js';
import { initPhaser } from './PhaserUI.js';

initThreeJS();
initPhaser();
```

**2. `src/PhaserUI.js`** (2D Interface & Event Publisher)
```javascript
import Phaser from 'phaser';

class UIScene extends Phaser.Scene {
    constructor() { super('UIScene'); }

    create() {
        const { width, height } = this.scale;
        const btnBg = this.add.rectangle(width / 2, height - 100, 250, 60, 0xffcc00, 1)
            .setInteractive({ useHandCursor: true }).setOrigin(0.5);
        const btnText = this.add.text(width / 2, height - 100, 'PLAY NOW', {
            fontFamily: 'Arial Black', fontSize: 24, color: '#000000'
        }).setOrigin(0.5);

        this.tweens.add({ targets: [btnBg, btnText], scaleX: 1.1, scaleY: 1.1, yoyo: true, repeat: -1, duration: 800 });

        btnBg.on('pointerdown', () => { alert("Redirecting to App Store..."); });

        // Event Bridge: Send swipe data to Three.js
        this.input.on('pointermove', (pointer) => {
            if (pointer.isDown) {
                const deltaX = pointer.x - pointer.prevPosition.x;
                const deltaY = pointer.y - pointer.prevPosition.y;
                window.dispatchEvent(new CustomEvent('rotate3DModel', { detail: { x: deltaX, y: deltaY } }));
            }
        });
    }
}

export function initPhaser() {
    return new Phaser.Game({
        type: Phaser.CANVAS, width: window.innerWidth, height: window.innerHeight,
        parent: 'phaser-container', transparent: true,
        scale: { mode: Phaser.Scale.RESIZE, autoCenter: Phaser.Scale.CENTER_BOTH },
        scene: [UIScene]
    });
}
```

**3. `src/ThreeScene.js`** (3D Renderer & Event Subscriber)
```javascript
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';
import { DRACOLoader } from 'three/examples/jsm/loaders/DRACOLoader.js';

// Import the dynamically generated compressed model
import myModelUrl from './assets/model_draco.glb?url';

export function initThreeJS() {
    const canvas = document.querySelector('#three-canvas');
    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(window.devicePixelRatio);

    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.z = 5;

    scene.add(new THREE.AmbientLight(0xffffff, 1.5));
    const dirLight = new THREE.DirectionalLight(0xffffff, 2);
    dirLight.position.set(5, 10, 7);
    scene.add(dirLight);

    let loadedModel;

    const loader = new GLTFLoader();
    const dracoLoader = new DRACOLoader();
    dracoLoader.setDecoderPath('https://www.gstatic.com/draco/versioned/decoders/1.5.6/');
    loader.setDRACOLoader(dracoLoader);

    loader.load(myModelUrl, (gltf) => {
        loadedModel = gltf.scene;
        loadedModel.position.y = -1;
        scene.add(loadedModel);
    });

    function animate() {
        requestAnimationFrame(animate);
        if (loadedModel) loadedModel.rotation.y += 0.005;
        renderer.render(scene, camera);
    }
    animate();

    window.addEventListener('resize', () => {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
    });

    // Event Bridge: Receive swipe data from Phaser
    window.addEventListener('rotate3DModel', (event) => {
        if (loadedModel) {
            loadedModel.rotation.y += event.detail.x * 0.01;
            loadedModel.rotation.x += event.detail.y * 0.01;
        }
    });
}
```

### Step 5: The Automation Pipeline

Create `build-ad.js` in the **root directory**. This script shrinks textures, compresses the mesh, builds the inline HTML, and zips the final product.

**`build-ad.js`**
```javascript
import { execSync } from 'child_process';
import fs from 'fs';
import path from 'path';
import AdmZip from 'adm-zip';

console.log('🚀 Starting Playable Ad Pipeline...\n');

const assetsDir = path.join(process.cwd(), 'src', 'assets');
const rawModelPath = path.join(assetsDir, 'raw_model.glb');
const tinyModelPath = path.join(assetsDir, 'model_tiny.glb');
const finalModelPath = path.join(assetsDir, 'model_draco.glb');
const distPath = path.join(process.cwd(), 'dist');

try {
    if (!fs.existsSync(rawModelPath)) {
        console.error(`❌ Error: "raw_model.glb" not found in src/assets/`);
        process.exit(1);
    }

    console.log('📦 STEP 1: Resizing textures to 512x512...');
    execSync(`npx @gltf-transform/cli resize "${rawModelPath}" "${tinyModelPath}" --width 512 --height 512`, { stdio: 'inherit' });

    console.log('\n🗜️ STEP 2: Applying Draco compression...');
    execSync(`npx gltf-pipeline -i "${tinyModelPath}" -o "${finalModelPath}" -d`, { stdio: 'inherit' });

    if (fs.existsSync(tinyModelPath)) fs.unlinkSync(tinyModelPath);

    console.log('\n🏗️ STEP 3: Building Single-File MRAID HTML...');
    execSync('npm run build', { stdio: 'inherit' });

    console.log('\n🤐 STEP 4: Zipping the final output...');
    const htmlFile = path.join(distPath, 'index.html');
    const zipFile = path.join(distPath, 'playable-ad.zip');

    if (fs.existsSync(htmlFile)) {
        const zip = new AdmZip();
        zip.addLocalFile(htmlFile);
        zip.writeZip(zipFile);
    } else {
        throw new Error("dist/index.html not found!");
    }

    console.log('\n🎉 DONE! "dist/playable-ad.zip" is ready for ad networks (Under 5MB).');
} catch (error) {
    console.error('\n❌ Pipeline failed:', error.message);
    process.exit(1);
}
```

---

## 🎯 How to Use

1. Export your 3D game scene from Unity as a `.glb` file.
2. Rename the file to **`raw_model.glb`**.
3. Create an `assets` folder inside `src/` (`src/assets/`) and place the model there.
4. Open your terminal and run:
   ```bash
   npm run generate-ad
   ```
5. Grab your deployable, network-ready ad from `dist/playable-ad.zip`!