# Programming

## How do I ____?

### ...detect collisions?

- For a 'simple and fast' bounding box check between 2 `MovieClip`, use `movieClipA.hitTestObject(movieClipB)`.
- For a 'precise but slow' pixel-perfect check between a `MovieClip` and a `Point`, use `movieClipA.hitTestPoint(pointB.x, pointB.y, true)`.

### ...access the `Player`?

- When in a `ABST_Obstacle`, use `cg.player`.
- When in `ContainerGame`, use `player`.

### ...move something or change the graphics?

- To translate, change `mc_object.x` and `mc_object.y`.
- To rotate, change `mc_object.rotation`.
- To scale, change `mc_object.scaleX` and `mc_object.scaleY'.
- To affect transparency, change `mc_object.alpha`.

## Class Summaries

### `ABST_Prop`
An abstract class containing useful functions for all game objects.

It is updated every frame (30/sec) by calling `step()`, and the object is removed if `completed` is set to `true`. The actual `MovieClip` graphic object associated with this `ABST_Prop` is `mc_object`.

### `ABST_Obstacle extends ABST_Prop`
An abstract class implementing the core functionalities for an obstacle.

It is given a `JSON` object in its constructor (`_params`) that it will use with `setParam()` to set itself up. It is managed by `ObstacleManager` and queued up to be spawned in `ObstacleTimeline`.