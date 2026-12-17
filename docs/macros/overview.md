# User Actions

User Actions are Lua that drives the Script window: they move the cursor, edit the text, open files and run Editor Actions (the editor's own commands), as you would from the keyboard. They're in the file tree's **developer** folder (kept in Mods/Scripting/Developer, never in a mod's save), and run on a Lua thread of their own, apart from the mod: the mod never sees them, and they don't see the mod's scripts.

## User Actions and their files

An Action is one of a developer file's top-level functions declared `function name()`, taking no parameters (an `Action: Move` takes one), below its preamble: a line `-- Action: Edit`, `-- Action: Move` or `-- Action`, then a comment or more saying what it does (its description in the command palette and the keymap), with no blank lines between them and the function:

```lua
-- Action: Edit
-- Indents the line.
function indent_line()
    move_to_line_start()
    insert_text("    ")
end
```

An `Action: Move` takes one parameter, `function name(extend_selection)` (any name will do): true when it's played with Shift held, for its moves to extend the selection, as `move_down(extend_selection)`. Its keys play it with Shift held too.

Only an `Action: Edit` changes text or files: any other Action runs read-only, and a function marked *writes* stops it with an error (as does one it runs, through `play`, from an Action that isn't an `Action: Edit`). Other functions are for Actions to call. The files at the top of the developer folder share their globals: an Action calls a function another of them defines as its own (they all run before an Action plays), and a global two of them define is an error, neither file loading until one is renamed or made local. A file in a folder runs in globals of its own; `require "name"` runs another developer file (from the developer folder, "tools.indent" being tools/indent.lua) and gives what it returns, and `play` runs another file's Action.

## Recording

`Record Macro` starts recording an action of what you do in the code editors: typing, actions, the mouse's cursors and selections, files opened, what you answer when an action asks (`Go To Line`'s line, a search's text, a new name). `Record Macro` again puts it in recorded_macro.lua as its one Action, `recorded_macro` (an `Action: Edit` if it changed anything; an `Action: Move` if every call is a move that can extend the selection, each one recorded without Shift passing its `extend_selection` on; else a plain `Action`), in place of the last. recorded_macro.lua is the recorder's, and can't be edited: to keep a recording, copy it into a file of your own and give it a name. `Cancel`, while recording, stops and forgets it.

## Running

Every Action is in the command palette (`Show Command Palette`) by its name, as the other commands are: Enter runs it, Ctrl+Enter runs it until its end. `Play Macro` plays the recorded action, and `Play Macro Until End` plays it again while it leaves as many cursors as it found, all moved the same way (up, or down), until they move otherwise or one reaches the file's first or last line. The keymap page's Actions section lists them too, to give each its own keys. Everything an Action changes in a file is one step of the file's undo. `Cancel` stops an Action running.

An `Action: Edit` that changes text or files can't run while the code can't be edited (the mod running, or its scripts someone else's): one that only moves, selects, finds or opens can. An Action stops at its breakpoints; the Debug page's Call Stack has a tab for the mod and one for the developer folder.

## Naming files

Functions that take a file name it as the file tree does: a Global script's file by its path ("global.lua", "utils/cards.lua"), an object's by its GUID first ("a1b2c3/Deck.lua", "a1b2c3/utils/cards.lua"), a developer file by its path in the developer folder ("developer/recorded_macro.lua").
