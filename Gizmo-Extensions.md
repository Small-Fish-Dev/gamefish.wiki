We have some convenient methods for quickly drawing depth-indicating gizmos using any instance of a `Component`.

## Recommended Usage

From a `Component`, in `OnUpdate` or `DrawGizmos` just type `this.DrawBox(..)`(for example).

You can specify only the shape's properties and color and it will(by default) render the shape using the position/scale/rotation of the `Component` you called the method from(the `GameObject` it's on to be more accurate). You can however override where it's at by typing `tWorld: ..` as an argument in the method.

If you're calling it in `OnUpdate` and don't want it to show ingame then you can check the `this.InGame()` method. Triggers have a bool for this(`DebugGizmos`).

If your render code is in `OnUpdate` and want it to show in the editor too then have your component inherit `Component.ExecuteInEditor`, but you want to make sure code meant only for play mode is prevented in the editor with `if ( !this.InGame() ) return;`.

## Depth Indication
Depth is indicated in these methods by rendering a shape with the specified color very transparently without depth testing(through walls), then again with depth testing using the full color.

This simple technique lets you know something's there even through walls and how much of it is stuck through the floor or whatever.

## `Component` Extension Methods
- `this.DrawArrow( Vector3 from, Vector3 to, Color c, float? len = null, float? w = null, Transform? tWorld = null )`
- `this.DrawArrow( in BBox box, Color c, Transform? tWorld = null )`
- `this.DrawSphere( in float radius, in Vector3 center, Color c, Transform? tWorld = null )`