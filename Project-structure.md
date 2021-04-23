Example hierarchies and structures.

### Class hierarchy

```
Preloader
    \
     '--- PreloaderView
      \
       '- App
              \
               '----- World ---.
                \               \
                 '--- Views -----.
                  \               \
                   '- Controllers -.
```

### Project structure

```
public
│
├── assets
│   │
│   ├── css
│   │   │
│   │   └── style.css
│   │
│   ├── data
│   │   │
│   │   └── data.json
│   │
│   ├── images
│   │
│   ├── js
│   │   │
│   │   ├── loader.js
│   │   ├── main.js
│   │   └── uil.js
│   │
│   ├── meta
│   │   │
│   │   └── share.png
│   │
│   └── textures
│
├── favicon.ico
└── index.html

src
│
├── config
│   │
│   ├── Config.js
│   ├── Device.js
│   ├── Events.js
│   └── Global.js
│
├── controllers
│   │
│   ├── audio
│   │   │
│   │   └── AudioController.js
│   │
│   ├── world
│   │   │
│   │   ├── CameraController.js
│   │   ├── InputManager.js
│   │   ├── RenderManager.js
│   │   ├── SceneController.js
│   │   └── WorldController.js
│   │
│   ├── App.js
│   ├── Preloader.js
│   └── Stage.js
│
├── data
│   │
│   ├── Data.js
│   ├── Geo.js
│   └── Socket.js
│
├── gui
│   │
│   ├── CameraUIL.js
│   ├── RenderUIL.js
│   └── WorldUIL.js
│
├── lib
│   │
│   ├── CustomEase.js
│   └── uil.module.js
│
├── partials
│   │
│   ├── icons
│   │   │
│   │   ├── arrow.svg.js
│   │   └── close.svg.js
│   │
│   └── Icons.js
│
├── loaders
│   │
│   ├── world
│   │   │
│   │   ├── BufferGeometryLoader.js
│   │   ├── BufferGeometryLoaderThread.js
│   │   ├── EnvironmentTextureLoader.js
│   │   ├── SphericalCubeTextureLoader.js
│   │   ├── SpherizeTextureLoader.js
│   │   ├── TextGeometryLoader.js
│   │   ├── TextGeometryLoaderThread.js
│   │   └── TextureLoader.js
│   │
│   ├── AssetLoader.js
│   ├── Assets.js
│   ├── FontLoader.js
│   ├── ImageBitmapLoader.js
│   ├── ImageBitmapLoaderThread.js
│   ├── Loader.js
│   └── MultiLoader.js
│
├── materials
│   │
│   ├── BasicMaterial.js
│   └── FXAAMaterial.js
│
├── shaders
│   │
│   ├── modules
│   │   │
│   │   └── noise
│   │      │
│   │      └── simplex2d.glsl.js
│   │
│   ├── BasicMaterial.frag.js
│   ├── BasicMaterial.vert.js
│   ├── FXAAPass.frag.js
│   └── FXAAPass.vert.js
│
├── utils
│   │
│   ├── audio
│   │   │
│   │   ├── Sound.js
│   │   ├── Sound3D.js
│   │   ├── WebAudio.js
│   │   ├── WebAudio3D.js
│   │   └── WebAudioParam.js
│   │
│   ├── world
│   │   │
│   │   ├── Flowmap.js
│   │   ├── Reflector.js
│   │   ├── SpherizeImage.js
│   │   ├── TextGeometry.js
│   │   ├── Utils3D.js
│   │   └── Wobble.js
│   │
│   ├── Cluster.js
│   ├── Component.js
│   ├── EventEmitter.js
│   ├── Interface.js
│   ├── LinkedList.js
│   ├── ObjectPool.js
│   ├── Thread.js
│   ├── Tween.js
│   └── Utils.js
│
├── views
│   │
│   ├── LandingView.js
│   ├── PreloaderView.js
│   └── SceneView.js
│
└── main.js
```

### Code-splitting

```
public
│
└── assets
    │
    └── js
        │
        ├── loader.js (~90kb with GSAP)
        └── main.js (~700kb with three.js)
```

### Multithreading

```
App (main thread)
│
└── Thread (instance thread)
    │
    ├── shared (navigator.hardwareConcurrency)
    │
    └── events
        │
        ├── on
        ├── off
        └── send
```
