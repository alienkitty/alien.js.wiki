```js
renderer.compile(mesh, camera);

const programs = renderer.properties.get(material).programs;

for (const program of programs.values()) {
    console.log(renderer.getContext().getShaderSource(program.vertexShader));
    console.log(renderer.getContext().getShaderSource(program.fragmentShader));
}
```
