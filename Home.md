Alien.js is a [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) design pattern for building [single-page applications](https://en.wikipedia.org/wiki/Single-page_application) with ES modules and [three.js](https://threejs.org/), intended for developers who are interested in creating their own shaders.

The post-processing workflow takes a more linear approach, so instead of abstracting with an effect composer, you work directly with the render targets, making it easier to build custom effects.

*Note this design pattern intentionally does not use underscores or private fields, in favour of cleaner code.*

### Roadmap

#### Pending Safari support

* ~[Static class fields](https://caniuse.com/mdn-javascript_classes_static_class_fields) (remove Babel, no more transpiling needed!)~
* ~[WebGL 2](https://caniuse.com/webgl2)~
* [Import maps](https://caniuse.com/import-maps) (remove Rollup, no build step needed!)

#### r19

* ~Examples~
* ~[UIL](https://github.com/lo-th/uil)~

#### r20

* ~Implement pointer events~
* ~Implement binary websockets~
* ~Improved reflections~
* ~[CubeCamera](https://threejs.org/docs/#api/en/cameras/CubeCamera) example~
* ~Baked occlusion example~
* ~Subsurface scattering example~
* ~Fresnel example~
* ~Page transition example~

#### v1.0

* ~Improved reflections~
* ~Volumetric lighting example~
* ~Lens flare example~
* ~Revert to library~
* ~Semantic versioning~

#### v1.1

* Improved reflections
* Improved soft shadows
* ~Readd transmission material~
* ~HDR bloom example~
* ~SMAA~
* Kawase blur material
* 3DLUT material
* Terrain examples
* Texture projection example
* WebXR examples

#### v1.2

* Global illumination
* TRAA
* Improved motion blur
* [OGL](https://github.com/oframe/ogl) version
* Documentation

### Changelog

* [Releases](https://github.com/pschroen/alien.js/releases)
