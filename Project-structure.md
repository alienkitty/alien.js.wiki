Example hierarchies and structures.

### Class hierarchy

```
Preloader
│
└── App
    │
    ├── WorldController
    ├── CameraController
    ├── SceneController
    ├── InputManager
    └── RenderManager
```

### Kitchen sink structure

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
│   ├── fonts
│   │
│   ├── geometry
│   │
│   ├── images
│   │
│   ├── js
│   │   │
│   │   ├── app.js
│   │   └── loader.js
│   │
│   ├── meta
│   │   │
│   │   ├── favicon.svg
│   │   └── share.png
│   │
│   ├── sounds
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
│   ├── Global.js
│   ├── Layer.js
│   ├── Styles.js
│   └── Tests.js
│
├── controllers
│   │
│   ├── audio
│   │   │
│   │   └── AudioController.js
│   │
│   ├── display
│   │   │
│   │   └── DisplayController.js
│   │
│   ├── panel
│   │   │
│   │   └── PanelController.js
│   │
│   ├── scene
│   │   │
│   │   ├── SceneController.js
│   │   └── ScenePhysicsController.js
│   │
│   ├── world
│   │   │
│   │   ├── CameraController.js
│   │   ├── InputManager.js
│   │   ├── RenderManager.js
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
│   ├── Socket.js
│   └── SocketThread.js
│
├── lib
│
├── loaders
│   │
│   ├── world
│   │   │
│   │   ├── BufferGeometryLoader.js
│   │   ├── BufferGeometryLoaderThread.js
│   │   ├── EnvironmentTextureLoader.js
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
├── tween
│   │
│   ├── BezierEasing.js
│   ├── Easing.js
│   ├── Ticker.js
│   └── Tween.js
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
│   ├── physics
│   │   │
│   │   ├── OimoPhysics.js
│   │   ├── OimoPhysicsBuffer.js
│   │   └── OimoPhysicsController.js
│   │
│   ├── world
│   │   │
│   │   ├── Flowmap.js
│   │   ├── Reflector.js
│   │   ├── SoftShadows.js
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
        ├── app.js (~114 KB minzipped size with three.js)
        └── loader.js (~8.1 KB minzipped size)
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
