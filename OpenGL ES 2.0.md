
# OpenGL ES 2.0

In this guide you’ll learn how to apply a shader program within flixel. In order to create a shader program you'll need to learn a new language. However this guide won’t cover all the detail about OpenGL ES 2.0 and how to write OpenGL Shader Language. There are many resources that cover these points which you can find at the bottom of this page.

To create a shader program you need two types of shaders: vertex and fragment shader. A shader is a program designed to run on some stage of a graphics processor. Both shaders are written in OpenGL Shading Language. For more information about the shaders, read this: https://github.com/mattdesl/lwjgl-basics/wiki/Shaders.

By default flixel uses GLES10. You need to turn GLES20 on for the platform you want to run.

**Desktop**
```java
public static void main(String[] args)
{
	// The last parameter is to set OpenGL ES 2.0 support
	new FlxDesktopApplication(new YourGame(), 320, 240, true);
}
```

**Android**
```java
@Override
protected void onCreate(Bundle savedInstanceState)
{
	cfg.useGL20 = true;
	super.onCreate(savedInstanceState);
}
```

## Example Vertex shader

```glsl
// incoming Position attribute from our SpriteBatch
attribute vec4 a_position;
// the transformation matrix of our SpriteBatch
uniform mat4 u_projTrans;

void main()
{
	// transform our 2D screen space position into 3D world space
	gl_Position = u_projTrans * a_position;
}
```
[Source: https://github.com/mattdesl/lwjgl-basics/wiki/ShaderLesson1#the-shaders](https://github.com/mattdesl/lwjgl-basics/wiki/ShaderLesson1#the-shaders)

## Example Fragment shader

```glsl
// GL ES specific stuff
#ifdef GL_ES
	#define LOWP lowp
	precision mediump float;
#else
	#define LOWP
#endif

void main()
{
	// final color: return opaque red
	gl_FragColor = vec4(1.0, 0.0, 0.0, 1.0);
}
```
[Source: https://github.com/mattdesl/lwjgl-basics/wiki/ShaderLesson1#the-shaders](https://github.com/mattdesl/lwjgl-basics/wiki/ShaderLesson1#the-shaders)

## ShaderProgram

If you got vertex and fragment shaders you can then compile it into a `ShaderProgram`. This can be done via the class `FlxG`.
```java
final String VERTEX = "path/vertex.glsl";
final String FRAGMENT = "path/fragment.glsl";

...
// Add callback restore the uniforms when the context is lost.
FlxShaderProgram shader = FlxG.loadShader("name", VERTEX, FRAGMENT, new IFlxShaderProgram()
{
	@Override
	public void loadShaderSettings(ShaderProgram shader)
	{
		shader.begin();

		// Set the attributes, uniforms and vertex attributes here.

		shader.end();
	}
});
```
As you can see, the last parameter requires a callback. When the context is lost the callback will be fired `FlxGame.resume()`. This applies only to mobile devices.

The `ShaderProgram` is now done and it can set to classes that inherit `FlxSprite`.
```java
FlxSprite sprite = new FlxSprite(0, 0, ImgSprite);
sprite.shader = shader;
```
The above `ShaderProgram` will make the sprite completely red. If you want to control the texture and shader bindings for an individual sprite during the rendering, you can override `FlxSprite.renderShader()`.

**Apply ShaderProgram to SpriteBatch.**

```java
FlxG.batch.setShader(shader).
```
Every object that renders will use the shader that is set in the `SpriteBatch`. You can ignore the shader via `FlxSprite.ignoreShaderBatch = false`.

**Dispose**

A ShaderProgram must be disposed when it is no longer needed. This can be done via `FlxG`:
<table>
	<tr>
    	<td><code>FlxG.disposeShader(name)</code></td>
        <td>Free memory by disposing a <code>ShaderProgram</code> and removing it from the cache if there are no dependencies.</td>
    </tr>
    <tr>
    	<td><code>FlxG.destroyShaders()</code></td>
        <td>Destroys all shaders.</td>
    </tr>
</table>

**Optimization**

Set `ShaderProgram.pedantic` to `false`. Pedantic indicates whether attributes & uniforms must be present at all times.

**Tutorials**

The tutorials from [mattdesl](https://github.com/mattdesl/lwjgl-basics/wiki) are ported to flixel. You can follow his guide and compare the code with flixel's.

**Examples**
-	[Shader lessons](https://github.com/flixel-gdx/flixel-gdx-examples/tree/master/flixel-examples-core/src/org/flixel/examples/gles20)

**Sources**
-	[OpenGL & GLSL Tutorials by mattdesl](https://github.com/mattdesl/lwjgl-basics/wiki)
-	[GLSL 1.2 Tutorial by Lighthouse3d](http://www.lighthouse3d.com/tutorials/glsl-tutorial/)
-	[OpenGL ES 2.0 Reference Pages](http://www.khronos.org/opengles/sdk/docs/man/)
-	[OpenGL ES Shading Language Reference Pages](http://www.khronos.org/opengles/sdk/docs/manglsl/)
-	[Shadertoys, build and share shaders](https://www.shadertoy.com/)
-	[OpenGL ES 2.0 Programming Guide (book)](http://www.amazon.com/OpenGL-ES-2-0-Programming-Guide/dp/0321502795/ref=sr_1_1?ie=UTF8&qid=1383151673&sr=8-1&keywords=opengl+es+2.0+programming+guide)
-	[OpenGL ES 2 for Android: A Quick-Start Guide (book)](http://www.amazon.com/OpenGL-Android-Quick-Start-Pragmatic-Programmers/dp/1937785343/ref=sr_1_1?ie=UTF8&qid=1383151777&sr=8-1&keywords=opengl+es+2+for+android)
