# Lab 5 - Shader Animation

## Goal

Animate a material's colour using Time and Sine nodes.

## 1. Create a new graph

1. Create a URP Lit Shader Graph named `LitPulseShader`.
2. Create a material to house this shader.

## 2. Add two colour properties

In the Blackboard, create:

| Property | Type | Possible Colour |
|---|---|---|
| `ColourA` | Color | Dark blue |
| `ColourB` | Color | Bright cyan |

You can change the default value of properties by selecting the property in the blackboard:

![alt text](Images/Screenshot%202026-11-30%20130526.png)

Enable **Show In Inspector** for both properties and drag the properties into the graph area.

## 3. Create a repeating value

Add these nodes:

- **Time**
- **Sine**
- **Multiply**
- **Add**
- **Lerp**



Connect them as follows:

```text
[Time: Time] ──> [Multiply: A]
[Speed: Float property] ──> [Multiply: B]
[Multiply] ──> [Sine]
[Sine] ──> [Multiply: A]
[0.5] ─────> [Multiply: B]
[Multiply] ──> [Add: A]
[0.5] ─────> [Add: B]
[Add] ──────> [Lerp: T]
[ColorA] ───> [Lerp: A]
[ColorB] ───> [Lerp: B]
[Lerp] ─────> [Fragment: Base Color]
```
The second Multiply and Add convert the Sine output from approximately `-1..1` into `0..1`, which is suitable for the Lerp's T input.


Create a Float property called `Speed`, set its default to `1`, and connect it to the first Multiply node.

Now you can control how quickly the colour pulses from the material Inspector.


Or a screenshot lol:

![alt text](Images/Screenshot%202026-11-30%20131310.png)


## 4. Test the animation

1. Apply the material to a mesh and watch. 
2. Adjust the colours and speed properties.

A small gif to show how it should appear:

![alt text](Images/Recording%202026-11-30%20131921.gif)

## Checkpoint

You should have a mesh that continuously pulses between two colours.

The key takeaway is that a shader can used to animate its output using time, sine and even noise.
