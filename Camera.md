
# Camera

In this guide you’ll learn how to use the camera system in flixel. The camera is used to display the game’s visuals. By default one camera is setup, that’s the same size as the game window. You can add more cameras to support split screen for example. The default camera can be access via `FlxG.camera` and `FlxG.cameras` for all cameras that are used.

## Bounds, Follow and Style

The boundaries are the space which the camera is allowed to move and it can be set via `setBounds()`.
`FlxG.camera.setBounds(0, 0, 1024, 640, true);`
If your game is 320 x 640, it means the camera can scroll horizontal.

The camera comes with 4 follow style presets.
<table>
	<tr>
    	<td><code>STYLE_LOCKON</code> (default)</td>
        <td>Camera has no deadzone. Just tracks the focus object directly.</td>
    </tr>
    <tr>
    	<td><code>STYLE_PLATFORMER</code></td>
        <td>Camera deadzone is noarrow, but tall.</td>
    </tr>
    <tr>
    	<td><code>STYLE_TOPDOWN</code></td>
        <td>Camera deadzone is a medium-size square around the focus object.</td>
    </tr>
    <tr>
    	<td><code>STYLE_TOPDOWN_TIGHT</code></td>
        <td>Camera deadzone is a small square around the focus object.</td>
    </tr>
</table>

To follow an object with the camera you must call `follow()`.
```java
FlxG.camera.follow(player, FlxCamera.STYLE_PLATFORMER);
```
**Examples**:
-	[Splitscreen](https://github.com/flixel-gdx/flixel-gdx-examples/tree/master/flixel-examples-core/src/org/flixel/examples/splitscreen 'Splitscreen')
-	[Mode](https://github.com/flixel-gdx/flixel-gdx-examples/blob/master/flixel-examples-core/src/org/flixel/examples/mode/PlayState.java 'Mode')
-	[FlxCollision Playstate 2](https://github.com/flixel-gdx/flixel-gdx-examples/blob/master/flixel-examples-core/src/org/flixel/examples/flxcollisions/PlayState2.java 'FlxCollision Playstate 2')

## Effects

The FlxCamera class comes with three special effects. You can pass parameters like the duration and callback which will be fired when the effect is ended.
<table>
	<tr>
    	<td><code>fade()</code></td>
        <td>The screen is gradually filled with this color.</td>
    </tr>
    <tr>
    	<td><code>flash()</code></td>
        <td>The screen is filled with this color and gradually returns to normal.</td>
    </tr>
    <tr>
    	<td><code>shake()</code></td>
        <td>A simple screen-shake effect.</td>
    </tr>
</table>

This snippet shows how to use fade effect.
```java
FlxG.fade(0xFF000000, 2, new IFlxCamera()
{
	@Override
	public void callback()
	{
		FlxG.log("Fade ended");
	}
});
```

**Examples**:
-	[Camera Effects](https://github.com/flixel-gdx/flixel-gdx-examples/blob/master/flixel-examples-core/src/org/flixel/examples/cameraeffects/PlayState.java 'Camera effects')