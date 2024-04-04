```js
renderer.compile(mesh, camera);

const program = renderer.properties.get(mesh.material).currentProgram;

console.log(renderer.getContext().getShaderSource(program.vertexShader));
console.log(renderer.getContext().getShaderSource(program.fragmentShader));
```
