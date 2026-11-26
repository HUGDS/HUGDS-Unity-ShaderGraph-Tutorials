# Lab 1 - Your First Shader Graph

## Goal

Create a basic Lit Shader Graph, apply it to a sphere and change the sphere's colour.

## 1. Create your folders

In the Project window, create:

```text
Assets/
└── ShaderGraphWorkshop/
    ├── Scenes/
    ├── Shaders/
    └── Materials/
```

Save your scene in `Scenes` as `ShaderGraphWorkshop`.

## 2. Create a Lit Shader Graph

In the `Shaders` folder, right-click an empty section in the project window and choose **Create > Shader Graph > URP > Lit Shader Graph**

![Unity Drop Down Menu](Images/Screenshot%202026-11-26%20124736.png)

Name the asset `LitColorShader` and then double click the asset.

This is what you should see:

![Unity Shader Graph Window](Images/Screenshot%202026-11-26%20125506.png)


## 3. Understanding the graph

Let's take a look at the output node:

![Output Node](Images/Screenshot%202026-11-26%20130418.png)

For this lab, we'll focus on just the **Fragment** context with its **Base Colour** property controlling the main surface colour.

You can add nodes in the window by right-clicking:

![Output Node](Images/Screenshot%202026-11-26%20133303.png)

## 3. Add a colour

Add a color node by performing the right-click and selecting `Create Node`

![Output Node](Images/Screenshot%202026-11-26%20133603.png)

Search for `Color` in the search bar under `Input/Basic` and add it.

![Output Node](Images/Screenshot%202026-11-26%20134130.png)

This is how the node should look, pick any colour you want by clicking on the black bar which opens a colour wheel

![Output Node](Images/Screenshot%202026-11-26%20134753.png)

Then drag the circle icon which is the node output from color to **Fragment > Base Color**

![Output Node](Images/Screenshot%202026-11-26%20134956.png)

Make sure to save the graph by pressing the save icon in top left corner of the window:

![Output Node](Images/Screenshot%202026-11-26%20135153.png)


## 4. Apply the shader


Return back to the scene and right click in your `Materials` folder.

Choose **Create > Material** and name it `MAT_LitColor`.

![Output Node](Images/Screenshot%202026-11-26%20140558.png)

In the inspector Window (on the right side of the screen), select your shader:

![Output Node](Images/Screenshot%202026-11-26%20141132.png)

This is how the inspector should appear once you've selected the shader (of course with the colour of your choice):

![Output Node](Images/Screenshot%202026-11-26%20141233.png)

Now, create a sphere in the game scene and drag the material on to it:

![alt text](Images/image.png)


## Checkpoint

Your sphere should display the colour you've selected in the Color node.

In the case, it appears pink/magenta, there may be a shader compliation error or a render-pipeline mismatch. Just make sure that the project uses URP.

## Little Extras

Change the colour in the color node and save the shader graph, observe what happens to the sphere's colour.