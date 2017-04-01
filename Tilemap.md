
# Tilemap

`FlxTilemap` is a traditional tilemap display and collision class. It takes a String of comma-separated numbers and then associates those values with tiles from the sheet you pass in. It also includes some handy static parsers that can convert arrays or PNG files into Strings that can be successfully loaded.

## Convert and Load file

<table>
	<tr>
    	<td><code>arrayToCSV()</code></td>
        <td>Converts a one-dimensional array of tile data to a comma-separated String.</td>
    </tr>
    <tr>
    	<td><code>bitmapToCSV()</code></td>
        <td>Converts a TextureRegion object to a comma separated String.</td>
    </tr>
    <tr>
    	<td><code>imageToCSV()</code></td>
        <td>Converts a resource image file to a comma-separated String.</td>
    </tr>
    <tr>
    	<td><code>pixmapToCSV()</code></td>
        <td>Converts a Pixmap object to a comma-separated String.</td>
    </tr>
    <tr>
    	<td><code>tiledmapToCSV()</code></td>
        <td>Converts a TileMap object to a comma-separated String.</td>
    </tr>
    <tr>
    	<td><code>loadMap()</code></td>
        <td>Load the tilemap with String data and a tile graphic.</td>
    </tr>
</table>

Basically what `FlxTilemap` does, is convert a source to a String that is valid. The String need to be passed to `loadMap()` along with a tile graphic and the dimension of it. Once this is done the `FlxTilemap` object contains an array filled with indices. You can then add the object to the state.

```java
int[] data = {1,1,1, etc};
FlxTilemap level = new FlxTilemap();
level.loadMap(FlxTilemap.arrayToCSV(new IntArray(data), 40), FlxTilemap.ImgAuto, 0, 0, FlxTilemap.AUTO);
add(level);
```
**Examples**:
-	[Array example](https://github.com/flixel-gdx/flixel-gdx-examples/blob/master/flixel-examples-core/src/org/flixel/examples/ezplatformer/PlayState.java 'EZPlatformer')
-	[PNG example](https://github.com/flixel-gdx/flixel-gdx-examples/blob/master/flixel-examples-core/src/org/flixel/examples/flxcollisions/PlayState.java 'FlxCollision state 1')
-	[TMX example](https://github.com/flixel-gdx/flixel-gdx-examples/blob/master/flixel-examples-core/src/org/flixel/examples/tiledmap2/PlayState.java 'Tiledmap2')

## Map Editors

Map editors generate a file that contains the map data. Depending on the file format or the encoding, the file can be loaded by libgdx’s `GraphicsTileMaps` API.
Software that are tested and work with flixel:
-	Tiled (http://www.mapeditor.org)

## Tileblock

You can also build a level via `FlxTileblock`. It’s a basic “environment object” class, used to create simple walls and floors. It can be filled with a random selection of tiles to quickly add detail.
<table>
	<tr>
    	<td><code>loadTiles()</code></td>
        <td>Fills the block with a randomly arranged selection of graphics from the image provided.</td>
    </tr>
</table>

**Examples**:
-	[Tiled](https://github.com/flixel-gdx/flixel-gdx-examples/blob/master/flixel-examples-core/src/org/flixel/examples/tile/PlayState.java 'Tiled')