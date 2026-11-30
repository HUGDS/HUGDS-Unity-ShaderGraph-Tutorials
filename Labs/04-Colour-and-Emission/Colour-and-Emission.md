# Lab 4 - Colour & Emission

## Goal

Create a stylized sci-fi rim effect using the Fresnel Effect node and Emission.

## 1. Create a new graph

1. Within your shaders folder, create a **URP Lit Shader Graph**
2. Name it `LitHologramShader` and open it.
3. Create a material and assign it the shader when ready.

## 2. Add the Fresnel Effect node

1. Right-click in the graph and add the `Fresnel Effect`.
3. Add a **Color** node and choose a bright cyan or blue.
4. Add a **Multiply** node.
5. Connect the Fresnel Effect output to the Multiply node's A input.
6. Connect the Color output to the Multiply node's B input.
7. Connect the Multiply output to **Fragment > Emission**.


```text
[Fresnel Effect] ──> [Multiply: A]
[Color] ────> [Multiply: B]
[Multiply] ────────> [Fragment: Emission]
```

![Unity Drop Down Menu](Images/Screenshot%202026-11-30%20123309.png)

How it should look:

![alt text](Images/image.png)

You can also connect the bright Color node to **Base Color**, using a darker colour there if you prefer.

## 3. Adjust the Fresnel effect

The Fresnel Effect node has an **Power** input.

- Lower values make the rim effect broader.
- Higher values make the rim effect tighter.
- Negative values make the rim effect halo outside of the mesh. (although it's the wrong way to go about it (Your values should never be negative!))

Try an power value around `3` as a starting point. Adjust it while watching the sphere.

This is where you can create an adjustable value to change it from the material, as shown in the last lab.

So it appears like this:

![alt text](Images/image1.png)

## Checkpoint

The Fresnel effect is a very cool effect that has a wide range of usage for any type of material and mesh that you can use to really elevate the details of your materials.

It is often used for:
- Holograms
- Force fields
- Energy shields
- Stylised rim lighting (Think of objects you can pick up in VR titles)
- Magical or sci-fi materials

## Try it

Play around more with the effect, perhpas add texturing/colour to the shader.