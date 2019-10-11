# Moveset Object

The **`Moveset`** object for a given character is described as an ordered [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map), which uses the internal names for subactions (e.g. `"Attack11"`) as keys, and maps to objects each representing a [move](#move), each of which may contain several [hitboxes](#hitbox).

The constructor for `Moveset` delegates to the constructor for `Map`.  
It is currently assumed no arguments should be given; e.g. `let moveset = new Moveset();`

#### Methods

**`setHitboxColor(move, hitbox_id, color)`**  

Sets the value for the `_color` property of the given move's hitbox with given ID. Used for when the hitbox color displayed in the move's clip does not match the typical color map.

**`setHitboxNotes(move, hitbox_id, notes)`**  

Sets the value for the `_notes` property of the given move's hitbox with given ID. This will be displayed in a parameter column in the hitbox details table, so descriptions should be kept relatively short.

**`setMoveNotes(move, notes)`**  

Sets the value for the `_notes` property of the given move. These notes will be displayed in a box separate from hitbox details. Newline (`\n`) characters can be used.

**`stringify()`**  

Returns a JSON string representation of the `Moveset` that can later be parsed. These representations are what's saved to the `moveset.json` files.

**`addCurrentMove(niceName)`**  
For scraping use on Ruben's script viewer. Scrapes the currently visible move in the script viewer and adds to the `Moveset`.

### Move

Each move is an object that contains the following properties:

**`niceName`**  

A `String` denoting what the move is typically called. This property is what's displayed in the move selector, as well as what is assumed as the base filename of the corresponding clip's video file.

**`hitboxes`**  

An `Array` of objects each describing a single [hitbox](#hitbox).

**`autocancel`** (Optional)  

If present, denotes the first frame that an aerial autocancels. It is color-coded as blue in the timeline.  
Currently there is no method to automatically add this parameter to the move.

**`_notes`** (Optional)  

A `String` that carries any additional notes for the move.  
Use the `Moveset` method `setMoveNotes` to set this data.

### Hitbox

Each hitbox is an object with properties describing each of its source parameters. Besides this, there are the following extra properties:

**`frameStart`**  

Describes the first frame the hitbox is active. Active frames define when the hitbox details table is displayed, and are color-coded as red in the timeline.  
This property is automatically written by the scraper, but some scripts will not be recorded accurately if certain structures are used (e.g. loops, frame speed multiplier) and must be adjusted manually.

**`frameEnd`**  

Describes the first frame the hitbox is no longer active. Active frames define when the hitbox details table is displayed, and are color-coded as red in the timeline.  
This property is automatically written by the scraper, but some scripts will not be recorded accurately if certain structures are used (e.g. loops, frame speed multiplier) and must be adjusted manually.

**`_type`** (Optional)  

A `String` describing the type of command used for the hit. The type is displayed as an extra parameter. When not set, the hitbox is assumed to be an Attack and is not displayed. Currently the only other used type is Grab.

**`_color`** (Optional)  

A `String` that carries a full hex color (e.g. `"#FF0000"`) describing the color for the hitbox. Used for when the hitbox color displayed in the move's clip does not match the typical color map.  
Use the `Moveset` method `setHitboxColor` to set this data.

**`_notes`** (Optional)  

A `String` that carries any additional notes for the move.
Use the `Moveset` method `setHitboxNotes` to set this data.