# Lab 2 — Nodes & Properties

## Goal

Create an exposed Color property so that a material can have its own colour without changing the Shader Graph asset.

## 1. Open your graph

Open the graph asset you've created for the last lab.

## 2. Create an exposed Color property

1. Open the Blackboard (the properties panel in Shader Graph).
![Unity Drop Down Menu](Images/Screenshot%202026-11-28%20145701.png)
2. Click the **+** button.
3. Choose **Color**.
4. Name the property `MainColor`.
5. Enable **Show In Inspector** if that option is shown in the Graph Inspector.
![Unity Drop Down Menu](Images/Screenshot%202026-11-28%20150013.png)
6. Set a default colour of your choice.

The blackboard is used to store properties that can be exposed to materials to change on a shader varient to varient without having to recreate the graph and materials assets.

## 3. Connect the property

1. Drag `MainColor` from the Blackboard into the graph.
3. Remove or disconnect the original Color node.
2. Connect its output to **Fragment > Base Color**.
4. Save the graph.

```text
[MainColor: Color Property] ──> [Fragment: Base Color]
```

It should appear as such:
![Unity Drop Down Menu](Images/Screenshot%202026-11-28%20150650.png)


## 4. Test the property

1. Select `MAT_LitColor` in the Project window.
2. Find `MainColor` in the Material Inspector.
![Unity Drop Down Menu](Images/Screenshot%202026-11-28%20151710.png)
3. Change it to a different colour.
4. Create a second material using the same shader (Quick and easy duplicate the material asset).
5. Give the second material a different `MainColor`.
6. Apply the two materials to different objects.

This is how it should look:

![Unity Drop Down Menu](Images/Screenshot%202026-11-28%20151924.png)

Both materials use the same shader, but each material can store its own property value.

## Node vs Property

- A **node** performs an operation or provides a value.
- A **property** exposes a value so it can be changed on a material.


## Try something yourself now

Add a **Float** property named `SurfaceSmoothness`.

1. Set its default to `0.5`.
2. Drag it into the graph.
3. Connect it to **Fragment > Smoothness**.
4. Save and adjust the value on the material.

Try values close to `0` and `1` and compare the highlights.

## Checkpoint

You should now have a material with editable colour and smoothness controls.

If you find that your two separate objects don't change their colour or smoothness separatly, check that you are using a different material or a shader varient on your other object.