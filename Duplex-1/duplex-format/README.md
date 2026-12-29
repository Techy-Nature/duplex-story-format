# [Duplex 1.12.0](https://techy-nature.github.io/duplex-story-format/)

Duplex is a small, installable, [modifiable](https://github.com/Techy-Nature/duplex-story-format/blob/main/Duplex-1/duplex-format/MODS.md) Twine 2 story format with two navigation modes and one SugarCube-like passage syntax.

## Choose the mode in `StoryInit`

Append each new passage beneath the previous passage:

```twine
<<set $passageMode = "append">>
```

Replace the old passage with the new one:

```twine
<<set $passageMode = "replace">>
```

The value may be conditional:

```twine
<<set $useScrolling = true>>
<<set $passageMode = $useScrolling ? "append" : "replace">>
```

For JavaScript-based setup, Story JavaScript may set `Config.displayMode` to `"append"` or `"replace"`. That setting takes priority.

### Keep the choice for authors (1.10.1)

By default, readers can switch between append and replace in **Settings**. Authors decide whether that choice shows with `UI.settings.storymodeshow()` in JavaScript or the `$storymodeshow` story variable.

In Story JavaScript:

```js
UI.settings.storymodeshow(false); // author-only: Settings hides Append/Replace
Config.displayMode = "append";    // optional: fix the mode for the whole story
```

Or in `StoryInit`, with a story variable:

```twine
<<set $storymodeshow = false>>
<<set $passageMode = "append">>
```

- `UI.settings.storymodeshow(false)` or `$storymodeshow = false`: the mode is author-only. **Settings** no longer shows **Append passages** and **Replace passages**.
- `UI.settings.storymodeshow(true)` or `$storymodeshow = true`: readers get the choice (the default).
- `UI.settings.storymodeshow()` with nothing inside returns `true` or `false`, so `<<if UI.settings.storymodeshow()>>` works.
- While `$storymodeshow` is set, it wins over the JavaScript call, so a story can change it partway through. `<<unset $storymodeshow>>` goes back to what the call chose.

With the choice hidden, the story sets the mode with `$passageMode` or `Config.displayMode`. Mods can still change it with `<<set $passageMode = "append">>` or `"replace"` in their own places or passage additions, unless the story set `Config.displayMode`, which always wins. Stories that use neither behave as before.

### Which setting wins

Duplex picks the display mode from the first of these that is set, every time a passage opens:

1. `Config.displayMode` in Story JavaScript (`"append"` or `"replace"`). Nothing overrides it, not readers, not mods, not `$passageMode`.
2. `$passageMode`. The story, a mod's `<<set $passageMode>>`, and the reader's **Append passages** and **Replace passages** buttons all write this same variable, so whichever changed it last is in charge. Hiding the buttons with `$storymodeshow = false` or `UI.settings.storymodeshow(false)` leaves only the story and mods.
3. `$displayMode`, the older name, still read for stories written before `$passageMode`.
4. Replace mode, when none of these is set.

`$passageMode` is saved with the game, so a reader's earlier choice comes back when they load an older save. Set it again in a passage if the story needs a particular mode at that point.

## Install in Twine 2 Desktop

1. Extract this folder somewhere permanent.
2. In Twine, open **Story Formats**, then **Add a New Format**.
3. Enter the full file URL to `format.js`, such as `file:///home/you/Twine/Duplex/format.js`.
4. Select **Duplex 1.12.0** for your story.

Browser-based Twine generally cannot install a local `file://` URL. Host the folder on a web server or use Twine Desktop.

## Included syntax

- Links: `[[Passage]]`, `[[Label->Passage]]`, `[[Label|Passage]]`
- Variables: `$name`
- Set: `<<set $name = "Nest">>` or `<<set $name to "Nest">>`
- Print: `<<print $name>>` or `<<= $name>>`
- Conditions: `<<if condition>>...<<elseif condition>>...<<else>>...<</if>>`
- Switches: `<<switch expression>><<case value>>...<<default>>...<</switch>>`
- Scripting: `<<run>>`, `<<script>>`, and `<<unset>>`
- Comments: `//` to the end of a line, `/* ... */` across lines, and `<<comment>>...<</comment>>`
- Markdown: `[markdown]`-tagged passages and `<<markdown>>...<</markdown>>` macro supports headings, emphasis, inline code, links, images, block quotes, and ordered or unordered lists
- Interactive controls: `<<button>>`, `<<link>>`, `<<linkappend>>`, `<<linkprepend>>`, `<<linkreplace>>`, `<<checkbox>>`, `<<radiobutton>>`, `<<cycle>>`, `<<dropdown>>`, `<<listbox>>`, `<<numberbox>>`, `<<textbox>>`, and `<<textarea>>`

Dropdowns write the selected value to a story variable or object property. Add individual choices with `<<option>>`, or populate choices from an array or object with `<<options>>` (the optional `[]` suffix makes the collection intent explicit):

```twine
<<dropdown $target.variable>>
  <<option "deer">>
  <<option "dog">>
  <<options $targetlist[]>>
  <<option "hunted">>
<</dropdown>>
```
- Audio: `<<cacheaudio>>`, `<<audio>>`, `<<createaudiogroup>>`, `<<createplaylist>>`, `<<masteraudio>>`, `<<playlist>>`, `<<removeaudiogroup>>`, `<<removeplaylist>>`, and `<<waitforaudio>>`
- Operators: `is`, `is not`, `isnot`, `and`, `or`, `not`, plus ordinary JavaScript operators
- Story JavaScript and Story Stylesheet
- Back and Restart controls
- JavaScript API: `Duplex.go("Passage")`, `Duplex.back()`, `Duplex.restart()`, and `Duplex.mode()`

### Comments and Markdown

Comments are removed without rendering or running any macros inside them. A `//` comment begins at the start of a line or after whitespace; this means URLs such as `https://example.com` are left intact.

```twine
// A single-line comment
The nest is empty. // This is also a comment
/* A comment may
span multiple lines. */
<<comment>>Nothing here is displayed or evaluated.<</comment>>
```

Wrap Markdown in the `<<markdown>>` container. Duplex processes macros and variables within the rendered Markdown.

```twine
<<markdown>>
# Field notes

**Species:** $birdName

- Seen at dusk
- [Read more](https://example.com/birds)
<</markdown>>
```

## Left and right UI bars

Duplex displays a bar on each side by default. They automatically stow to narrow tabs on smaller screens.

- `StoryCaption` and `StoryMenu` populate the left bar.
- `StoryLeftBar` adds custom left-bar content.
- `StoryRightBar` adds custom right-bar content.
- The right bar also shows the current passage and display mode.

`UIBarL` controls the left bar. `UIBarR` controls the right bar. Both provide `destroy()`, `hide()`, `show()`, `isHidden()`, `isStowed()`, `stow()`, `unstow()`, and `update()`.

```javascript
UIBarL.stow();
UIBarR.unstow();
```

The older `UIBar`, `UIBarRight`, `UIBars.left`, and `UIBars.right` names remain as compatibility aliases.

The `UI` object provides `alert()`, `restart()`, `saves()`, `settings()`, `update()`, `jumpto()`, and `share()`.

## Keyboard shortcuts and settings passages

Duplex includes keyboard shortcuts for **Inventory** (`Shift+I`), **Story settings** (`Shift+Alt`), **Reset story** (`Shift+Backspace`), and **Select** (`Enter`). Number keys follow the familiar keyboard layout for visible story links: `1` selects the first link, `2` the second, and so on, while `0` selects the last link. Shortcuts do not fire while the player is typing in an input.

If a `StorySettings` passage exists, or any passage is tagged `settings`, their compiled contents appear at the top of the Settings dialog (`StorySettings` first, then tagged passages in story order). Tweego drops a passage named `StorySettings` and warns `Malformed "StorySettings" entry` for each line, so Tweego users should tag the passage instead, for example `:: AdultSettings [settings]`. The built-in shortcut rows keep the action label separate from the shortcut button. A player selects that button and presses a one- or two-key shortcut; the new value is saved immediately for that story and the button displays the actual value. No additional save or apply button is needed.

Authors can register additional actions from story JavaScript with `Duplex.shortcuts.add()`. Players can change registered bindings in Settings, but cannot add actions themselves:

```js
Duplex.shortcuts.add('journal', {
  label: 'Open journal',
  defaultShortcut: 'Shift+J',
  selector: '#open-journal'
});

Duplex.shortcuts.add('map', {
  label: 'Open map',
  defaultShortcut: 'M',
  action: () => setup.openMap()
});
```

IDs must be unique. Each definition needs a label, a default shortcut of no more than two keys, and either an `action` function or a CSS `selector` for the button to activate. The read-only `Duplex.shortcuts.get(id)` and `Duplex.shortcuts.list()` methods expose effective player bindings; `set(id, shortcut)` is also available for author tooling.

## Pictures and other media files

A picture written as `<img src="banner.png">` is loaded from next to the story file. Browsers often can't do that when the story is opened from a Files app or a `content://` link, so only the picture's description shows. To pack the picture into the story, put it beside your `.twee` files and build with Tweego: Tweego stores it as a passage tagged `Twine.image`, and Duplex 1.9.1+ uses that passage for any `src` that names it (with or without extension or folders). `Twine.audio` and `Twine.video` passages work the same way, including in `<<cacheaudio>>`. In Twine 2, host the picture online and use its full `https://` address instead.

## Saves and portable backups

Duplex keeps one browser save per story and can export or import portable JSON backups. Open **Saves** in the left UI bar to use **Save**, **Load**, **Export**, **Import**, or **Delete**. Exported files include the story identity and are validated before import, so a save from another story or a damaged file will not replace the current progress.

The JavaScript `Save` API is also available:

```javascript
Save.save();                 // Store progress in this browser.
Save.load();                 // Restore the browser save.
Save.delete();               // Remove the browser save.
Save.export();               // Download <story-name>-save.json.
Save.import(jsonOrFile);     // Import JSON text, an object, or a File.
Save.serialize();            // Return the current save as JSON text.
Save.parse(jsonText);        // Validate and return save state.
```

`Save.import(file)` returns a promise when passed a browser `File`. The API is available as both `Save` and `Duplex.Save`. Duplex still provides one browser slot rather than SugarCube's full multi-slot Save API.

## Data-only JSON mods

Duplex 1.5.0 supports validated item-definition and passageExtended JSON mods through `Duplex.mods`, stored per story in IndexedDB. See the [mod authoring and player guide](Duplex-1/duplex-format/MODS.md) and its [complete example manifest](Duplex-1/duplex-format/examples/more-birds.json).

## Nested Bag Inventory

Duplex 1.5.0 represents inventory as a JSON-serializable hierarchy of stable bag instances. Each populated bag has its own ID, definition/name, properties, item stacks, and child bags. Only compatible empty bags stack (up to 1000); a bag is automatically split from an empty stack before it receives contents.

```text
Travel pack (bag-1)
└── Medicine pouch (bag-2)
    └── Lockbox (bag-3)
        └── vial
```

Moving the medicine pouch into another bag moves that whole branch without merging or redistributing stacks. Opening shows its immediate rows. **Take Everything** (also available by double-click) unpacks only the pouch's immediate items and child bags, so the vial remains inside the lockbox. Duplex validates capacity, room, and ancestry rules before changing anything, making unpacking atomic. Rooms stay top-level: safe-room trees persist when the player leaves, and danger-room cleanup recursively removes only the abandoned room tree. Inventory is included in Back history and save/export/import JSON.

See [`Duplex-1/duplex-format/README.md`](Duplex-1/duplex-format/README.md#Nested-Bag-Inventory) and the documentation website linked at the top of this file for API and interaction details.

## Widgets

Create one or more passages with the `widget` tag. Duplex processes their `<<widget>>` definitions during startup.

```twine
<<widget "birdname">>
  The bird is <<= _args[0]>>.
<</widget>>
```

Use it in a normal passage:

```twine
<<birdname "Common nighthawk">>
```

Container widgets are also supported with the `container` keyword and `_contents`:

```twine
<<widget "birdnote" container>>
  <aside class="bird-note"><<= _contents>></aside>
<</widget>>
```

## Passage tags

Use `tags()` to obtain a passage's tags and `hasTag()` to test one tag. In `StoryInit`, name the passage explicitly:

```twine
<<if tags("Start").includes("scrolling")>>
  <<set $passageMode = "append">>
<<elseif hasTag("Start", "pages")>>
  <<set $passageMode = "replace">>
<<else>>
  <<set $passageMode = "replace">>
<</if>>
```

Within an ordinary passage while it is rendering, the title may be omitted:

```twine
<<if hasTag("forest")>>You are beneath the trees.<</if>>
```

Unknown passage names return an empty tag array. The helpers are also available as `Duplex.tags()` and `Duplex.hasTag()`.

## Visited passages

`visited()` counts how many times the reader has gone to a passage. Add a number to ask whether they have been there at least that many times:

| Call | Returns |
| --- | --- |
| `visited()` | Visits to the current passage, as a number |
| `visited("Hall")` | Visits to `Hall`, as a number (`0` if never) |
| `visited("Hall", 2)` | `true` once `Hall` has been visited at least 2 times |
| `visited(2)` | `true` once the current passage has been visited at least 2 times |

```twine
<<if visited() is 1>>
  The hall is quiet the first time you walk through it.
<<elseif visited("Hall", 3)>>
  You know every creaky board by now.
<</if>>
<<if not visited("Library")>>A door to the east stands closed.<</if>>
```

The visit to the passage that is showing already counts while it renders, so `visited()` is `1` the first time through. `StoryInit` runs before any visit, so there it needs a title and returns `0`. Counts come from the story's history, so they are the same in append and replace mode, **Back** takes away the visit it undoes, saves keep their counts, and **Restart** starts from zero. Including a passage with `<<include>>` is not a visit. The helper is also `Duplex.visited()` in JavaScript, and mod passages can use it too.

## Important compatibility note

Duplex is not Harlowe or SugarCube 2 and does not implement every macro from either format. It deliberately uses one SugarCube-like syntax in both display modes. Existing projects may need conversion for unsupported macros. Interactive and audio macros follow SugarCube's common syntax, but Duplex uses the browser's native audio engine and does not reproduce SugarCube's complete save system or every edge case.

## Rebuild after editing

Requires Node.js 18 or newer:

```sh
node build.mjs
```

The generated `format.js` is the file Twine installs.

## License

MIT.
