
# Audio

In this guide you learn how to use the Audio API. Flixel provides methods to playback small sound effects as well as stream larger music files directly disk.

## Audio Formats

<table>
	<tr>
    	<th>Platform</th>
        <th>.wav</th>
        <th>.mp3</th>
        <th>.ogg</th>
    </tr>
	<tr>
    	<td>Android</td>
        <td>&radic;</td>
        <td>&radic;</td>
        <td>&radic;</td>
    </tr>
    <tr>
    	<td>Desktop (LWJGL)</td>
        <td>&radic;</td>
        <td>&radic;</td>
        <td>&radic;</td>
    </tr>
    <tr>
    	<td>iOS</td>
        <td>&radic;</td>
        <td>&radic;</td>
        <td></td>
    </tr>
    <tr>
    	<td>HTML5*</td>
        <td>&radic;</td>
        <td>&radic;</td>
        <td>&radic;</td>
    </tr>
</table>

*Note: supported file formats depend on the browser used.  
*Note 2: libgdx uses SoundManager made in Flash to play audio.

## Sound vs. Stream

The audio system offers two functions for loading: `FlxG.loadSound()` and `FlxG.playMusic()`. The difference between these two:
* `FlxG.loadSound()` loads an entire sound into memory. It should be used for small audio samples that may be used repeatedly such as a character shooting a gun.
* `FlxG.playMusic()`, sounds that are longer than few seconds is recommended to stream it from disk instead loading it into RAM.

## Audio usage

All audio functions go via `FlxG`, the Global helper class. If you want more control over an individual sound object, you need to create an `FlxSound` object.

### Sound

There are several ways to play sound.
This method will create a sound object (`FlxSound`), cached it and play it.
```java
// path, volume on 1, looped, auto destroy, auto play.
FlxG.play(SndShoot, 1, false, false, true);
```
You may want to load the sounds before the game starts instead creating sound object on runtime.
```java
String SndShoot = "path/sound.ogg";
// path, volume on 1, looped, auto destroy, auto play.
FlxSound soundShoot = FlxG.loadSound(SndShoot, 1, false, false, false);
soundShoot.play();
```

### Music

Playing music is done with one method.
```java
// path, volume, looped, auto destroy.
FlxG.playMusic(Music, 1f, true, true);
```

### Controlling Audio

<table>
	<tr>
    	<td><code>FlxG.resumeSounds()</code></td>
        <td>Resume playing existing sounds.</td>
    </tr>
    <tr>
    	<td><code>FlxG.pauseSounds()</code></td>
        <td>Pause all sounds currently playing.</td>
    </tr>
    <tr>
    	<td><code>FlxG.mute = true</code></td>
        <td>Mute the sound if set to true.</td>
    </tr>
    <tr>
    	<td><code>FlxSound.resume()</code></td>
        <td>Unpause a sound.</td>
    </tr>
    <tr>
    	<td><code>FlxSound.pause()</code></td>
        <td>Pause a sound.</td>
    </tr>
    <tr>
    	<td><code>FlxSound.stop()</code></td>
    	<td>Stop a sound.</td>
    </tr>
	<tr>
    	<td><code>FlxSound.fadeOut()</code></td>
        <td>Make the sound fade out over a certain time interval.</td>
    </tr>
    <tr>
    	<td><code>FlxSound.fadeIn()</code></td>
        <td>Make the sound fade in over a certain time interval.</td>
    </tr>
    <tr>
    	<td><code>FlxSound.setVolume()</code></td>
        <td>Set the volume of the sound.</td>
    </tr>
</table>

### Disposing Audio

If the argument auto destroy is set to false, you need to dispose the sound manually.
```java
soundShoot.destroy();
```
Or via path of the sound.
```java
FlxG.disposeSound("path/sound.ogg");
```
Destroy all sounds, even if they are flagged to survive.
```java
FlxG.destroySounds(true);
```

**Examples**:
-	[Audio Demo](https://github.com/flixel-gdx/flixel-gdx-examples/blob/master/flixel-examples-core/src/org/flixel/examples/audio/PlayState.java 'Audio Demo')