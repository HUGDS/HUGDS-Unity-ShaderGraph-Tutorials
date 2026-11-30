# Lab 6 - Dissolve Effects


## Goal

Create a material that gradually removes parts of a surface using procedual noise and alpha clipping.

## 1. Create the graph

1. Create a URP Lit Shader Graph named `LitDissolveShader`.
2. Create a material named `DissolveMat`.
3. Assign the graph to the material.

## 2. Enable Alpha Clipping

In graph settings, find and enable **Alpha Clipping** (if not already).

![alt text](Images/Screenshot%202026-11-30%20214351.png)

Check the Fragment context. It should now include an **Alpha Clip Threshold** block.

![alt text](Images/Screenshot%202026-11-30%20214411.png)

**Alpha Clipping** as suggested by the name, discards fragment whose alpha value are below the threshold, with a cut-out effect rather than smooth transparency.

## 3. Create properties

Add these Blackboard properties:

| Name | Type | Default value |
|---|---|---:|
| `DissolveAmount` | Float | 0 |
| `NoiseScale` | Float | 8 |
| `SurfaceColour` | Color | Orange |

For `DissolveAmount`, set a range with minimum of `0` and maximum of `1`. This can be done with the slider mode type.

![alt text](Images/Screenshot%202026-11-30%20214857.png)

Enable **Show In Inspector** for all.

## 4. Create procedural noise

1. Add a **UV** node and use UV0.
2. Add a **Tiling And Offset** node.
3. Connect UV0 to its UV input.
4. Add a **Simple Noise** node.
5. Connect the Tiling And Offset output to the Simple Noise UV input.
6. Connect `NoiseScale` to the Simple Noise Scale input.

It should look as such:

![alt text](Images/Screenshot%202026-11-30%20215402.png)

## 5. Connect the dissolve

1. Add a **Step** node.
2. Connect `DissolveAmount` to the Step node's **Edge** input.
3. Connect the Simple Noise output to the Step node's **In** input.
4. Connect the Step output to **Fragment > Alpha** and make sure the **Alpha Clip Threshold** is 0.5!
5. Connect `SurfaceColor` to **Fragment > Base Color**.
7. And Save!

```text
[UV0] ──> [Tiling And Offset] ──> [Simple Noise: UV]
[NoiseScale] ───────────────────> [Simple Noise: Scale]

[DissolveAmount] ───────────────> [Step: Edge]
[Simple Noise: Out] ────────────> [Step: In]
[Step: Out] ────────────────────> [Fragment: Alpha]

[SurfaceColor] ─────────────────> [Fragment: Base Color]
[0.5] ──────────────────────────> [Fragment: Alpha Clip Threshold]
```

And a screenshot for good measure:

![alt text](Images/Screenshot%202026-11-30%20215402.png)


## 6. Now test it out!

1. Make sure the material has the shader and apply the material to a mesh.
2. With the material in the inspector, increase `DissolveAmount` and watch what happens to the shape.

Here's how it should appear:

![alt text](Images/Recording%202026-11-30%20221141.gif)

## 7. The end?

Thanks for checking out these labs and *hopefully* you've learned something about shader graphs.

While these excerise were quite simple with their outputs, there is an infinite amount of shaders you can create with shader graph. So here's a small list of videos to check out to learn more and create some really cool effects!:

[3D Stylized Water with Refraction and Foam Shader Graph - Unity Tutorial](https://www.youtube.com/watch?v=MHdDUqJHJxM&pp=ygUSc2hhZGVyIGdyYXBoIHdhdGVy)

[How to Make a Toon Shader in 2 Minutes | Unity](https://www.youtube.com/watch?v=MXZ578OXOog&pp=ygUMc2hhZGVyIGdyYXBo)

[Unity | Making a Lit Toon Shader in Shader Graph](https://www.youtube.com/watch?v=FIP6I1x6lMA&pp=ygUMc2hhZGVyIGdyYXBo)
