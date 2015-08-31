# Programming

## How do I ____?

### ...move something or change the graphics?

- To translate, change `mc_object.x` and `mc_object.y`.
- To rotate, change `mc_object.rotation`.
- To scale, change `mc_object.scaleX` and `mc_object.scaleY'.
- To affect transparency, change `mc_object.alpha`.

### ...do stuff with the `Player`?

- When in a `ABST_Obstacle`, use `cg.player`.
- When in `ContainerGame`, just use `player`.
- To get the `Player` position, use `new Point(player.mc_object.x, player.mc_object.y)`. If trying to do a collision check, add `400` to `player.mc_object.x` and `300` to `player.mc_object.y`.
- To check if alive, use `player.alive`, a `public Boolean`.
- To kill, call `player.kill()`.

### ...detect collisions?

- For a 'simple and fast' bounding box check between 2 `MovieClip`, use `movieClipA.hitTestObject(movieClipB)`.
- For a 'precise but slow' pixel-perfect check between a `MovieClip` and a `Point`, use `movieClipA.hitTestPoint(pointB.x, pointB.y, true)`.

### ...do stuff with slowing down time?

- To access the current time scale, use `TimeScale.s_scale`, a `public static Number` that is normally `1`. Multiply it with stuff, such as `dX`.

## Class Summaries

### `ABST_Prop`
An abstract class containing useful functions for all game objects.

It is updated every frame (30/sec) by calling `step()`, and the object is removed if `completed` is set to `true`. The actual `MovieClip` graphic object associated with this `ABST_Prop` is `mc_object`.

### `ABST_Obstacle extends ABST_Prop`
An abstract class implementing the core functionalities for an obstacle.

It is given a `JSON` object in its constructor (`_params`) that it will use with `setParam()` to set itself up. It is managed by `ObstacleManager` and queued up to be spawned in `ObstacleTimeline`.


### `Player extends ABST_Prop`
The class that handles the player, including listening for `W A S D Shift` keyboard presses.