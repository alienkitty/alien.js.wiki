Alien.js is a [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) design pattern for building [single-page applications](https://en.wikipedia.org/wiki/Single-page_application) with ES modules and [three.js](https://threejs.org/), intended for developers who are interested in creating their own shaders.

The post-processing workflow takes a more linear approach, so instead of abstracting with an effect composer, you work directly with the render targets, making it easier to build custom effects and your own render pipeline.

*Note this design pattern does not use underscores or private fields, in favour of cleaner code.*

### Class structure

```js
class Template {
    constructor() {
        // Property initializers

        this.addListeners();
        this.onResize();
    }

    addListeners() {
        window.addEventListener('resize', this.onResize);
        // gsap.ticker.add(this.onUpdate);
        ticker.add(this.onUpdate);
        ticker.start();
    }

    removeListeners() {
        window.removeEventListener('resize', this.onResize);
        // gsap.ticker.remove(this.onUpdate);
        ticker.remove(this.onUpdate);
    }

    // Event handlers

    onResize = () => {
        const width = window.innerWidth;
        const height = window.innerHeight;
        const dpr = window.devicePixelRatio;
    };

    onUpdate = (time, delta, frame) => {
    };

    // Public methods

    animateIn = () => {
    };

    animateOut = () => {
    };

    ready = async () => {
    };

    destroy = () => {
        this.removeListeners();

        // Dispose properties

        // Render targets

        // Materials

        // Geometries

        // Empty arrays
    };
}
```

### Roadmap

#### Pending Safari support

* [x] [class fields](https://caniuse.com/mdn-javascript_classes_static_class_fields) (remove Babel, no more transpiling needed!)
* [x] [WebGL 2](https://caniuse.com/webgl2)
* [x] [Import maps](https://caniuse.com/import-maps)
* [ ] [WebGPU](https://caniuse.com/webgpu)

#### r19

* [x] Add Wobble
* [x] Add Flowmap
* [x] Add Reflector
* [x] Add Text
* [x] Examples
* [x] [UIL](https://github.com/lo-th/uil)

#### r20

* [x] Implement pointer events
* [x] Implement binary WebSockets
* [x] Improved reflections
* [x] [CubeCamera](https://threejs.org/docs/#api/en/cameras/CubeCamera) example
* [x] Baked occlusion example
* [x] Subsurface scattering example
* [x] Fresnel example
* [x] Page transition example
* [x] Add SoftShadows and example

#### v1.0

* [x] Improved reflections
* [x] Volumetric lighting example
* [x] Lens flare example
* [x] Revert to library
* [x] Semantic versioning

#### v1.1

* [x] Readd transmission material
* [x] HDR bloom example
* [x] SMAA

#### v1.2

* [x] Removed transmission material
* [x] Start [OGL](https://github.com/oframe/ogl) examples
* [x] Improved motion blur
* [x] Per-object motion blur material
* [x] Add Fluid and examples

#### v1.3

* [x] Draw buffers material
* [x] Unreal bloom upstream updates
* [x] Improved reflections
* [x] Simplified InputManager example
* [x] Add Wobble example
* [x] Start JSDoc documentation

#### v1.4

* [ ] Improved reflections
* [ ] Improved soft shadows
* [ ] Kawase blur material
* [ ] Transitioning between scenes example
* [ ] Enter portals example

#### v1.5

* [ ] Global illumination
* [ ] 3DLUT material
* [ ] GPU picking
* [ ] Terrain examples
* [ ] Texture projection example

#### v1.6

* [ ] WebXR examples

#### v1.7

* [ ] Documentation

### Changelog

* [Releases](https://github.com/alienkitty/alien.js/releases)
