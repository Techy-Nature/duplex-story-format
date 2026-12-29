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

## Build with Tweego on Android

You can write Duplex stories as plain-text Twee and build them on your phone with Tweego in Termux. See the step-by-step [Tweego on Termux guide](Duplex-1/duplex-format/TWEEGO-TERMUX.md).

## Package a story as an Android app

GitHub can turn your story repo into an installable Android app on every push, with your story's name and icon. Add one short workflow file to your story repo; see the [app guide](android-app/APP-GUIDE.md).

## Included syntax

- Links: `[[Passage]]`, `[[Label->Passage]]`, `[[Label|Passage]]`
- Button links: `{{Label|Passage}}` works like `[[Label|Passage]]` but shows a button. `{{Label->Passage}}` and `{{Passage<-Label}}` work too, and `{{Passage}}` makes a button when a passage with that name exists. Other `{{...}}` text is shown as written. (The older `{{button Label|Passage}}` form was removed in 1.10.0; drop the word `button`.) In Twine 2.6 and newer, the story map draws these, and `<<button "Label" "Passage">>` / `<<link "Label" "Passage">>` targets, as dashed connector lines.
- Variables: `$name`
- Set: `<<set $name = "Nest">>` or `<<set $name to "Nest">>`
- Print: `<<print $name>>` or `<<= $name>>`
- Conditions: `<<if condition>>...<<elseif condition>>...<<else>>...<</if>>`
- Switches: `<<switch expression>><<case value>>...<<default>>...<</switch>>`
- Scripting: `<<run>>`, `<<script>>`, and `<<unset>>`
- Comments: `//` to the end of a line, `/* ... */` across lines, and `<<comment>>...<</comment>>`
- No line breaks: `<<nobr>>...<</nobr>>` turns every line break inside it into a single space and trims the ends, so a block written over several lines reads as one line
- Inline macros: `<<if>>` branches, widgets, container widgets and `<<include>>` stay inline mid-sentence. Only content with its own blank line starts new paragraphs.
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

## Settings passages

Anything you put in a settings passage appears at the top of the **Settings** dialog, above the shortcut rows. There are two ways to make one:

- **Tag it `settings` (works everywhere, needed for Tweego).** Give any passage the `settings` tag, for example `:: AdultSettings [settings]`. You can have more than one; they show in story order.
- **Name it `StorySettings` (Twine 2 editor only).** Tweego reads a passage with this name as an old Twine 1 settings list, prints `Malformed "StorySettings" entry` for every line, and leaves the passage out of the story. If you build with Tweego, use the tag instead.

When a story has both, `StorySettings` comes first, then the tagged passages. Settings passages are UI, so content skipping never skips them, and mods cannot add to them.

## Saves and portable backups

Duplex keeps one browser save per story and can export or import portable JSON backups. Open **Saves** in the left UI bar to use **Save**, **Load**, **Export**, **Import**, or **Delete**. Exported files include the story identity and are validated before import, so a save from another story or a damaged file will not replace the current progress.

Loaded saves are cleaned before they are shown: their HTML is kept, but anything that would run JavaScript (script tags, `on…` attributes, `javascript:` links) is removed, and buttons or links in a save only work if their code comes from this story's own passages. A save file someone shares with you cannot run its own code.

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

## Nested Bag Inventory

Duplex 1.5.0 represents inventory as a JSON-serializable hierarchy of stable bag instances. Each populated bag has its own ID, definition/name, properties, item stacks, and child bags. Only compatible empty bags stack (up to 1000); a bag is automatically split from an empty stack before it receives contents.

```text
Travel pack (bag-1)
└── Medicine pouch (bag-2)
    └── Lockbox (bag-3)
        └── vial
```

Moving the medicine pouch into another bag moves that whole branch without merging or redistributing stacks. Opening shows its immediate rows. **Take Everything** (also available by double-click) unpacks only the pouch's immediate items and child bags, so the vial remains inside the lockbox. Duplex validates capacity, room, and ancestry rules before changing anything, making unpacking atomic. Rooms stay top-level: safe-room trees persist when the player leaves, and danger-room cleanup recursively removes only the abandoned room tree. Inventory is included in Back history and save/export/import JSON.

### Safe and unsafe places

Tag a passage `safe-room` or `unsafe-room` (`danger-room` also works) to give that place its own room in the inventory.

1. When the reader enters the place, Duplex opens its room bag (ID `room:<passage name>`) **before** the passage runs.
2. Put things there with `Duplex.rooms.current()`:

   ```twine
   <<run Inventory.addItem(Duplex.rooms.current(), {name: "Cloak"})>>
   ```
3. When the reader leaves, a **safe** room keeps everything in it for next time. An **unsafe** room is cleared, along with any bags left inside. Back restores it, like any inventory change.

Use your own tag names in Story JavaScript:

```javascript
Config.rooms.safeTags.push("camp", "home");
Config.rooms.unsafeTags.push("battlefield");
```

Hooks for your own code:

```javascript
Duplex.rooms.current();          // Room bag ID for the current place, or null.
Duplex.rooms.isSafe("Inn");      // Also isUnsafe(), isRoom(), kind() → "safe" | "unsafe" | null.
Duplex.rooms.get("Inn");         // The room bag, if it exists.
document.addEventListener(":roomenter", e => console.log(e.detail)); // {passage, name, room, safe}
document.addEventListener(":roomleave", e => console.log(e.detail));
```

Mod places can be rooms too, with `"room": "safe"` or `"room": "unsafe"` (see MODS.md).

See [`Duplex-1/duplex-format/README.md`](Duplex-1/duplex-format/README.md#Nested-Bag-Inventory) and the documentation website linked at the top of this file for API and interaction details.

## Speech bubbles

`<<speech>>` draws a comic-style speech bubble with a character portrait. Save each character once in `StoryInit`, then write dialogue anywhere:

```twee
:: StoryInit
<<speaker "Wynn" "img/wynn.png">>
<<speaker "Rook" "img/rook.png" circle right lavender>>

:: Attic Door
<<speech "Wynn">>You go first.<</speech>>
<<speech "Rook" shout>>Absolutely not!<</speech>>
```

Outlines: `solid`, `dashed`, `dotted`, `double`, `thought`, `shout`, `whisper`, `none`. Colors: `cyan`, `pink`, `lavender`, `mint`, `peach`, `gold`, `white`, `night`, or `fill`/`outline`/`text "color"`. Portraits: `square` or `circle`, `small`/`medium`/`large`, `left` or `right`. Use `player` in place of a picture to show the portrait the player built (`setup.playerPortrait` or `Duplex.speakers.setPlayerPortrait`). A story widget named `speech` still wins over the built-in. See the step-by-step [speech bubble guide](Duplex-1/duplex-format/SPEECH-BUBBLES.md).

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

A widget whose output is a single paragraph prints inline, so it can sit mid-sentence:

```twine
At dusk, <<birdname "Common nighthawk">> Then it was gone.
```

Output with blank-line paragraph breaks keeps its paragraphs.

Container widgets are also supported with the `container` keyword and `_contents`:

```twine
<<widget "birdnote" container>>
  <aside class="bird-note"><<= _contents>></aside>
<</widget>>
```

## Grammar

Tag a passage `grammar` to make a word list. Each non-blank line is one option; lines starting with `//` are skipped. Repeat a line to make it more likely.

```twine
:: wolf-like [grammar]
wolfish
wolfin
wolf-like
lupine
```

The passage name becomes a macro that prints a random option, inline:

```twine
Its <<wolf-like>> eyes caught the light.
```

| Use | Result |
| --- | --- |
| `<<wolf-like>>` | A random option, new every time. |
| `<<wolf-like keep>>` | Picks once, then repeats that pick. Stored in `$grammarKept`, so it is saved. |
| `<<wolf-like reroll>>` | Picks a new kept option. |
| `<<grammar "wolf-like">>` | Same as `<<wolf-like>>`; also works for names that clash with a macro. `keep` and `reroll` work here too. |

### Capital letters

Add a case style after the list name to change how the pick is printed. The option itself is not changed, only what is shown.

```twine
:: animal [grammar]
dog
cat
bird
```

| Use | Example result |
| --- | --- |
| `<<animal>>` | `bird`, exactly as written in the list. |
| `<<animal.upperFirst>>` | `Bird`: the first letter is capitalized and the rest is left as written. |
| `<<animal.upper>>` | `BIRD`: the whole option in capitals. |
| `<<animal.lower>>` | `bird`: the whole option in lowercase, which also fixes stray capitals in the list. |

- Case styles combine with `keep` and `reroll`: `<<animal.upperFirst keep>>` prints the kept pick capitalized, while `<<animal keep>>` prints the same pick as written.
- They work anywhere a grammar macro does, including inside widgets: `<<widget "sighting">>A <<animal.upperFirst>> crosses the path.<</widget>>`
- With the generic form, write `<<grammar "animal.upper">>` or `<<grammar "animal" upper>>`.
- Only visible text changes. Link targets, HTML attributes, and variable values inside an option are never altered.
- The JavaScript API takes the same suffixes: `Grammar.pick("animal.upperFirst")`, `Grammar.save("animal.upper", "$shout")`.
- An unknown style such as `<<animal.shout>>` prints nothing extra and logs a warning in the browser console.

Options are processed like passage text, so they can hold `$variables`, links, HTML, and other grammar macros, including the list's own name for recursive lists (nesting stops at 20 levels).

To store a pick in a variable that stays the same:

```twine
<<run Grammar.save("wolf-like", "$wolfWord")>>   /* always picks new */
<<run Grammar.keep("wolf-like", "$wolfWord")>>   /* only if $wolfWord is empty */
<<set $wolfWord to Grammar.pick("wolf-like")>>
```

Saved values are finished plain text: nested lists and variables are already filled in. The JavaScript API is `Grammar` (also `Duplex.grammar`): `pick`, `pickRaw`, `save`, `keep`, `kept`, `reroll`, `forget`, `has`, `list`, `names`, and `define(name, options)`. Set `Config.grammar.avoidRepeats = false` to allow the same option twice in a row.

Use hyphens rather than underscores in list names: Duplex reads `_word` as a temporary variable. Avoid dots in list names, since `.` starts a case style. A list name that starts with a built-in macro name, such as `runes` or `link-word`, works normally; a name that *is* a built-in macro, such as `link` or `print`, needs the `<<grammar "link">>` form.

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

## Content tags and skipping

Tag a passage with a content tag such as `skip`, `sex`, `violence`, `gore`, `abuse`, `self-harm`, `drugs`, or `death`. Readers then see a notice with a **Skip** button (or press **Shift+S**), and can tick tags in **Settings → Content** to skip them automatically. Skipped passages still run, so variables stay consistent.

```twine
:: The Ambush [violence]
<<skipto "Clearing">>
<<skipsummary>>You drive off the shades, but you are wounded.<</skipsummary>>
The shades tear at you. Steel flashes.

[[Run onward->Clearing]]
```

Without `<<skipto>>`, Skip follows the passage's first link. Authors can add tags, set default skips, and more through `Config.skip`. See the step-by-step [content skip guide](Duplex-1/duplex-format/CONTENT-SKIP.md).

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

## Mods

Since 1.9.0, quest and passage mods can be plain `.mod` text files that look like Twee: `:: after Forest1` followed by the text to add, `::` passages for new places, and the mod's name as its id. See the [step-by-step .mod guide](Duplex-1/duplex-format/MOD-PATCHES.md) and [`examples/haunted-house.mod`](Duplex-1/duplex-format/examples/haunted-house.mod).

Duplex also supports validated item-definition JSON mods through `Duplex.mods`, stored per story in IndexedDB. See the [mod authoring and player guide](Duplex-1/duplex-format/MODS.md) and its [complete example manifest](Duplex-1/duplex-format/examples/more-birds.json).
