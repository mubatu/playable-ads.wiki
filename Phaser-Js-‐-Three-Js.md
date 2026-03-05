[Phaser documentation](https://docs.phaser.io/) clearly states Phaser js is a library designed mainly for 2D games. Nonetheless, it can be used to render simple 3D objects. There is also [enable3D](https://enable3d.io/) which can be used to support 3D.

## So why not use phaser and enable3D for playable ads?

- **Asset Limitations:** Phaser uses `.obj` format, which is not the best practice. Using `.glb/.gltf` would support features that `.obj` doesn't. For example: multiple meshes, materials, animations, hierarchy.
- **Enable3D:** Although Enable3D can be used for the games that file size is not a big concern, it massively increases project size. It has a main disadvantage: we not only import the modules we need but also the part we don't actually need like physics for 3D.

## Why use Phaser and Three together?

- **`.glb` file usage:** Three supports `.glb`files, see [here](https://private-user-images.githubusercontent.com/92534371/558741259-daf67a03-b5e0-4d9b-b570-ee0a9a732fdc.mp4?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzI3MTk2MTMsIm5iZiI6MTc3MjcxOTMxMywicGF0aCI6Ii85MjUzNDM3MS81NTg3NDEyNTktZGFmNjdhMDMtYjVlMC00ZDliLWI1NzAtZWUwYTlhNzMyZmRjLm1wND9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjAzMDUlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwMzA1VDE0MDE1M1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWY1NDg0YTk4YTgxNzIxMjY5ZDVmNTY4NTczZGMzZGZlMDdmNGY4OTZmY2Y3NWQxMTM4MjY0ZTFiNDQ0OWRmNmMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.Dc_Ud7g3boKlIqPVPbcd1gYkD8Zcw7Slb-LrECY_j2o)
- **Efficient import:** We are able to include only the parts we need like rendering or rotating an object.

## Suggested Structure:

A working structure including both phaser and three will quicken and enhance the development process.

So as a part of today's work, I set up a structure that mainly relies on Phaser for basic input handling and 2D renders like 2D objects or buttons. I integrated Three such that we are able to render 3D objects too.

Phaser listens to UI events and publishes events  like `pointerdown` and `pointermove` throws events that Three listens to.

This structure makes sure the two libraries work on the same DOM together without blocking the main thread or interfering with each other's execution context.

## Proof of Concept & Pipeline Metrics:

Our main purpose is creating playable ads with size lower than 5MBs. What I did was to download [this model](https://sketchfab.com/3d-models/old-bmw-i8-a2e9409ef7614448b8e11bc474c2c842#download) as a 7MB `.glb` file. At first, the build was around 12MBs and it contained many files in it (as opposed to what we aim as a single `.html` file). 

Searching a bit through Three docs, I found [DracoLoader](https://threejs.org/docs/#DRACOLoader) which is used to compress the geometry part of the shape. With this tool, I was able to decrease the model size down to 4.3MB and the build size decreased respectively, to about 9 MBs.

The problem was the texture size that was also pretty high. So I resized and compressed the texture too using a tool called `sharp`. This decreased the model size to around 5MBs. 

Finally I used both of them to see the final result and saw Draco performed even better after Sharp and the model size decreased to 2MBs. The final build I got 4.4MB as a single html file. I tried to compress the html further but couldn't make it work. Considering some platforms expect the build as a zip, I zipped the build and it was only 2.3 MB.

I also developed a process in which we can simply type `npm run generate-ad` and the whole process works in the background resulting in the final single html build inside a zip.

## What to do next in my part?

- Phaser itself is open source. However, Phaser also offers [paid tooling](https://phaser.io/pricing) such as Phaser Editor. Depending on the needs of the project, we may decide whether to use these tools or build internal tooling.
- I haven't tried an animation with `.glb` files. There are [animation examples](https://threejs.org/examples/) in the docs. Hopefully we can make one work for the next week too.
- Now that we can see a `.glb` work properly, we can try exporting a model directly from Unity.