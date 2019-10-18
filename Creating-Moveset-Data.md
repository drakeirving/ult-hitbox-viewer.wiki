# Creating Moveset Data

The goal of this section is to describe the provided scraping tool and the process of scraping a character's moveset.

## Initial Scraping

### Setting Up

The data to be scraped originates from [Ruben's script viewer](https://rubendal.github.io/ssbu/#/Character). Find the page for the relevant character.

[`scraper.js`](../blob/master/scraper.js) provides the code for setting up moveset data.

Figure out how to open and operate your browser's developer tools. [Chrome](https://developers.google.com/web/tools/chrome-devtools), [Firefox](https://developer.mozilla.org/en-US/docs/Tools), and [Edge](https://docs.microsoft.com/en-us/microsoft-edge/devtools-guide) all can use F12 to open it.

Opening up the character's page, there will be a `<select>` dropdown element available to choose the script to view. If you inspect that element using your browser's dev tools, you will see something like the following:

```html
<select>
  <option value="0">Dash</option>
  <option value="1">TurnDash</option>
  <option value="2">RunBrakeR</option>
  <option value="3">RunBrakeL</option>
  <option value="4">TurnRun</option>
  ...
</select>
```

This is the list of subactions and their index in the list. Make a list of all indices and move names you wish to scrape.

### Helper Functions

The following helper functions are provided to do the work for you:

**`createMoveset(scriptMap)`**  

Adds all scripts from the current character's page (and current Article) that are described in `scriptMap` to a new `Moveset`. Returns the new `Moveset` object.

The `scriptMap` object takes `<select>` element indices as keys, and the intended `niceName` for the new move as values. 

Example:
```
{
  15: "Jab 1",
  16: "Jab 2",
  17: "Dash Attack"
}
```

**`addAllScripts(moveset, scriptMap)`**  

Adds all scripts from the current character and article that are described in `scriptMap` to the given `Moveset`. Returns the modified `Moveset` object.

Might be useful for adding subactions from other Articles to a character's moveset.

**`addScript(moveset, index, niceName)`**  

Scrapes the script with the given `<select>` index and adds it to the given `Moveset` with the given `niceName`. Returns the modified `Moveset` object.

You should probably be using `createMoveset()` or `addAllScripts()` instead, particularly noting that `Moveset` objects have its moves ordered in insertion order.

**`saveMoveset(moveset, [filename])`**  

Brings up a prompt to save the given `Moveset` as a JSON file. The default filename is `moveset.json`.

**`parseMoveset(str)`**  

Parses the given string into a `Moveset` object. Expects a JSON string representation such as what is output by `saveMoveset()`.

### Example

To run the scraping functions you will use the console in your browser's dev tools.

The following code gives an example of creating a new `Moveset` object and scraping 2 scripts to add to it as moves (three for brevity; typically you'd add all relevant scripts at once). The character page used for this example is [Jigglypuff](https://rubendal.github.io/ssbu/#/Character/Jigglypuff).

```js
let scriptMap = {
  15: "Jab 1",
  16: "Jab 2",
  17: "Dash Attack"
};
let moveset = createMoveset(scriptMap);
```

After this you can then access the resulting `Moveset` object as the variable `moveset`.

## Making Changes

Once the moveset is returned, warnings may have been fired for certain moves. You may have to manually alter the `frameStart` and `frameEnd` properties of some hitboxes if they were not recorded correctly (see [Limitations](#limitations)).

Scripts should be looked over manually and the moveset object should be inspected to make sure things look correct. You may also want to add certain properties such as the FAF of moves, move transition windows, or additional notes for moves or specific hitboxes (see [Moveset]() for methods to do so). 

After completing the moveset, you will probably want to save the moveset using `saveMoveset()`.

## Limitations

- Move FAFs are not automatically gathered.
- Frame timings can be recorded inaccurately if any structures are present that modify regular script flow (e.g. frame speed multiplier, loops)
- Basically be wary of any script with timings not easily described with `Frame` and/or `Wait` commands
- If a necessary script command or parameter isn't considered in the scraper code it's gonna have to be implemented!