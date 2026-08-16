WGSL hello world

<details>
<summary>Thinking</summary>

We need to provide a "WGSL hello world" – likely meaning a simple WGSL (WebGPU Shading Language) shader example that outputs something, maybe a color, perhaps a compute shader that writes to a buffer, or a fragment shader that renders a triangle. The user likely wants a minimal example of WGSL code. The prompt is short: "WGSL hello world". We should provide a concise explanation and code. Usually hello world in shading languages is a fragment shader that outputs a color, or a compute shader that writes "Hello World" to a buffer.

We can give both maybe? But keep it simple. Provide a vertex shader and fragment shader that draws a triangle covering the screen and outputs a color like red or something. Or a compute shader that writes data.

I'll assume they want a basic WebGPU pipeline example: vertex + fragment shader in WGSL that renders a triangle or a full-screen quad. I'll include code with comments.

I'll also mention that WGSL is used with WebGPU, and you need to set up a WebGPU context, but the focus is on the shader code itself.

So: Provide a vertex shader that passes position and maybe a full-screen triangle (no vertex buffer) using vertex_index. Fragment shader outputs a constant color. Or use a simple triangle with 3 vertices.

Option: Use a full-screen triangle with three hardcoded positions based on vertex_index.

I'll present that as "hello world" in WGSL: a shader pair that renders a solid color triangle.

Also could mention compute shader alternative.

Let's write answer.

</details>

Here’s a minimal “Hello World” example in **WGSL** (WebGPU Shading Language). It consists of a vertex shader and a fragment shader that together render a full-screen triangle filled with a solid color.

### Vertex shader

```wgsl
// fullscreen-triangle.vert.wgsl
@vertex
fn main(@builtin(vertex_index) vertexIndex : u32) -> @builtin(position) vec4<f32> {
    // 3 vertices of a triangle covering the entire screen
    var positions = array<vec2<f32>, 3>(
        vec2<f32>(-1.0, -1.0), // bottom-left
        vec2<f32>( 3.0, -1.0), // bottom-right (extends beyond screen)
        vec2<f32>(-1.0,  3.0)  // top-left (extends beyond screen)
    );

    let pos = positions[vertexIndex];
    return vec4<f32>(pos, 0.0, 1.0);
}
```

### Fragment shader

```wgsl
// solid-color.frag.wgsl
@fragment
fn main() -> @location(0) vec4<f32> {
    // Hello world: output a bright orange color
    return vec4<f32>(1.0, 0.5, 0.0, 1.0);
}
```

### How to use (JavaScript / WebGPU)

You’ll need a WebGPU device, a render pipeline, and a canvas context. Here’s a condensed setup:

```js
const adapter = await navigator.gpu.requestAdapter();
const device = await adapter.requestDevice();

const context = canvas.getContext('webgpu');
const format = navigator.gpu.getPreferredCanvasFormat();

context.configure({
    device,
    format
});

const pipeline = device.createRenderPipeline({
    layout: 'auto',

    vertex: {
        module: device.createShaderModule({
            code: vertexWGSL
        }),
        entryPoint: 'main'
    },

    fragment: {
        module: device.createShaderModule({
            code: fragmentWGSL
        }),
        entryPoint: 'main',
        targets: [{ format }]
    },

    primitive: {
        topology: 'triangle-list'
    }
});

const commandEncoder = device.createCommandEncoder();

const pass = commandEncoder.beginRenderPass({
    colorAttachments: [{
        view: context.getCurrentTexture().createView(),
        loadOp: 'clear',
        storeOp: 'store',
        clearValue: {
            r: 0,
            g: 0,
            b: 0,
            a: 1
        }
    }]
});

pass.setPipeline(pipeline);
pass.draw(3); // 3 vertices, no vertex buffer
pass.end();

device.queue.submit([
    commandEncoder.finish()
]);
```

This draws a single triangle that covers the whole canvas, and the fragment shader fills it with orange — a “Hello World” for WGSL.

---

### Alternative: Compute shader “Hello World”

If you want to see WGSL in a compute context, here’s a shader that writes a string into a storage buffer:

```wgsl
@group(0) @binding(0)
var<storage, read_write> output : array<u32>;

@compute @workgroup_size(1)
fn main() {
    // Write "Hello" as ASCII codes
    output[0] = 72;  // 'H'
    output[1] = 101; // 'e'
    output[2] = 108; // 'l'
    output[3] = 108; // 'l'
    output[4] = 111; // 'o'
    output[5] = 0;   // null terminator
}
```

You would then map the buffer back to JavaScript and decode the numbers.
