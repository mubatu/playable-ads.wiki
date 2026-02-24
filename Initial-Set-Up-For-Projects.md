# Initial Set Up For Projects

This page specifies the project structure for upcoming projects.

## Installing Three.js:

We will follow the installation process given in the [official three.js documents](https://threejs.org/manual/#en/installation).

The commands to execute are here in order:

```
npm init -y 
npm install --save three
npx vite 
npm install --save-dev vite
```
Example console output:

```console
PS C:\Users\MONSTER\Desktop\set-up> npm init -y
Wrote to C:\Users\MONSTER\Desktop\set-up\package.json:

{
  "name": "set-up",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}


PS C:\Users\MONSTER\Desktop\set-up> npm install --save three

added 1 package, and audited 2 packages in 7s

found 0 vulnerabilities
PS C:\Users\MONSTER\Desktop\set-up> npm install --save-dev vite
npm WARN EBADENGINE Unsupported engine {
npm WARN EBADENGINE   package: 'vite@7.3.1',
npm WARN EBADENGINE   required: { node: '^20.19.0 || >=22.12.0' },
npm WARN EBADENGINE   current: { node: 'v20.12.2', npm: '10.5.0' }
npm WARN EBADENGINE }

added 14 packages, and audited 16 packages in 6s

5 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
PS C:\Users\MONSTER\Desktop\set-up> npx vite 
You are using Node.js 20.12.2. Vite requires Node.js version 20.19+ or 22.12+. Please upgrade your Node.js version.

  VITE v7.3.1  ready in 764 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

## Initial code structure:

- index.html:
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>My first three.js app</title>
    <style>
      body { margin: 0; }
    </style>
  </head>
  <body>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

- src/main.js:
```
import * as THREE from "three";
import { OrbitControls } from "three/examples/jsm/controls/OrbitControls.js";

const scene = new THREE.Scene();

const camera = new THREE.PerspectiveCamera(
  75,
  window.innerWidth / window.innerHeight,
  0.1,
  1000
);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

camera.position.set(0, 2, 5);

const controls = new OrbitControls(camera, renderer.domElement);

const geometry = new THREE.BoxGeometry();
const material = new THREE.MeshNormalMaterial();
const cube = new THREE.Mesh(geometry, material);
scene.add(cube);

function animate() {
  cube.rotation.x += 0.01;
  cube.rotation.y += 0.01;

  controls.update();
  renderer.render(scene, camera);
}

renderer.setAnimationLoop(animate);
```