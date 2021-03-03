# Storyboarder

## Goal

The main goal of this project is to learn C-Sharp and create a working interface for storyboarding a single map.

# Project Structure

This project revolves around the usage of a few things

- Events
- Modifiers
- Sprite
- Storyboard

## Event

An Event is a set of attributes that describe the sprite at a specific moment in time

It has the attributes:
- X: X-Axis
- Y: Y-Axis
- S: Size
- A: Alpha
- R: Rotation (in radians, CCW)
- T: Time

## Workflow

Here is a simple example on how to manipulate the Event.

```
var constructor = new SpriteEventConstructor();
var samples = constructor.SampleEvents(_pts);
samples.Modify
    .Rotate(0.5f * (float) Math.PI)
    .Rotate(0.5f * (float) Math.PI);
```

Here, we construct the event and sample it 101 times (including the end points).

Then, we get the Modifier class to Rotate it by half pi radians twice.

## Alternative Workflow

It might be annoying to copy paste method calling so alternatively, you can construct the modifiers 
as separate instances.

```
var constructor = new SpriteEventConstructor();
var samples = constructor.SampleEvents(_pts);
var rotate = new EventRotate(0.5f * (float) Math.PI);
samples.Modify.WithModifiers(new List<EventModifier>() {rotate, rotate});
```

### Fence Post Error

I felt that it's more intuitive to have the samples be actually samples + 1 as to make the division of 
timing more intuitive

### Sampling

Sampling (in this case) is where you slice the range into equal parts.

E.g.
0 -> 1. 11 Samples is 0, 0.1, 0.2, ... 0.9, 1.0 
0 -> 1. 101 Samples is 0, 0.01, 0.02, ... 0.99, 1.0

## Modifiers

There are a few modifiers available to adjust the Event.

- Alpha
- Rotate
- ScaleX / ScaleY
- Size
- TimeRange

### Time-Dependent Modifier

If applicable, the modifier can be dependent on time if a lambda is passed.

For example, if you wanted the rotation change with respect to time, you can specify

```
samples.Modify
    .Rotate(t => t * 0.5f);
```

A very important thing to note is the range of the time.

In the Constructor creation, we can specify a begin and end.
This will determine how time will affect the variable.

```
public SpriteEventConstructor(float begin = -1f, float end = 0f)
```

Hence, by default,

```
samples.Modify
.Rotate(t => t * 0.5f);
```

Would rotate from -0.5 to 0.

It is recommended to change the begin and end at the end of the workflow for consistency.

```
samples.Modify
    .Rotate(0.5f * (float) Math.PI)
    .Rotate(0.5f * (float) Math.PI)
    .TimeRange(1000, 2000);
```

WIP