# Lab 3 — UVs & Textures

## Goal

Sample a texture and understand how UV coordinates tell a shader where to read that texture.

## 1. Prepare a texture

Use a simple image texture, such as a checkerboard like this (or go crazy with any image you want):



Import it by dragging a saved copy of the image into the project window. Select the texture in unity and confirm the import settings are suitable for your image. 

If you expect the image to have transparency, change your texture to be a sprite otherwise the default is fine:

![Unity Drop Down Menu](Images/Screenshot%202026-11-28%20162422.png)


## 2. Add a Texture2D property

1. Open your shader graph.
2. In the Blackboard, click **+** and add a **Texture2D** property.
3. Name it `MainTexture`.
4. Enable **Show In Inspector** if available. (Make sure to do this for every property you have for later)
5. Drag the property into the graph.

![Unity Drop Down Menu](Images/Screenshot%202026-11-30%20105412.png)


## 3. Sample the texture

1. Add a **Sample Texture 2D** node.
2. Connect `MainTexture` to the node's **Texture** input.
3. Add a **UV** node (use UV channel 0 / UV0).
4. Connect the UV node to the Sample Texture 2D node's **UV** input.
5. Connect the Sample Texture 2D node's **RGBA** output to **Fragment > Base Color**.
6. Save the graph.

This is how your graph should be connected:

```text
[MainTexture] ───────> [Sample Texture 2D: Texture]
[UV: UV0] ───────────> [Sample Texture 2D: UV]
[Sample Texture 2D: RGBA] ──> [Fragment: Base Color]
```

![Unity Drop Down Menu](Images/Screenshot%202026-11-30%20105956.png)

## 4. Assign the texture

Since the textures have not been assigned, your meshes will be solid white. Let's assign a texture and display it.

2. Select `MainTexture` in the Material Inspector.
3. Assign your imported image.
4. Look at the sphere.

Once you've done this and tried assigning a transparent texture, you may notice it will not display correctly. To fix this, change the graph settings:

![Unity Drop Down Menu](Images/Screenshot%202026-11-30%20110427.png)

Change **Surface Type** from `Opaque` to `Transparent`

You will also have to change the graph a slight bit in order to support transpareny, you are free to skip this step if you have a opaque texture or just want to move on.

Here's how your graph should look for transparency support:

![Unity Drop Down Menu](Images/Screenshot%202026-11-30%20112112.png)

To explain what happened here, the texture provides `RGBA` (Red, Green, Blue, Alpha) in order to display transpareny we need to feed the Alpha channel into the `Alpha` input in the fragment shader. In the way done here, the combine node is used to join the RGB back into one input as `Base Colour` will only take one Vector3 input. 

![Unity Drop Down Menu](Images/Screenshot%202026-11-30%20112112.png)

And Voila!

![Unity Drop Down Menu](Images/Screenshot%202026-11-30%20112525.png)

You may also notice that the texture may stretch or distort on curved surfaces. This is normal: the mesh's UV layout determines how the image wraps around it.


Now let's take a look into tilling and offset!

## 5. Change the tiling

1. Add a **Tiling And Offset** node.
2. Connect the UV node output to its **UV** input.
3. Set Tiling to `(2, 2)`.
4. Connect its output to the Sample Texture 2D node's **UV** input instead of connecting UV0 directly.
5. Save and compare the result.

```text
[UV: UV0] ──> [Tiling And Offset] ──> [Sample Texture 2D: UV]
```

Increase the tiling values to repeat the texture more often.

A look at the graph:

![Unity Drop Down Menu](Images/Screenshot%202026-11-30%20113214.png)


Before:

![Unity Drop Down Menu](Images/Screenshot%202026-11-30%20113310.png)

After:

![Unity Drop Down Menu](Images/Screenshot%202026-11-30%20113329.png)


## Understand: UVs

UV coordinates are usually two-dimensional values:

- **U** controls the horizontal texture coordinate.
- **V** controls the vertical texture coordinate.

UV0 is the mesh's first UV channel. Most standard meshes use it for their main texture mapping.

## Try it

- Set tiling to `(1, 1)`.
- Set tiling to `(4, 4)`.
- Apply the material to a Plane as well as a Sphere.
- Make tiling adjustable in the material inspector.

## Checkpoint

Your material should display the chosen texture, and changing the tiling should change how frequently it repeats.

## Key idea

A texture is an image. UV coordinates tell the shader which part of that image to read for each point on the surface.