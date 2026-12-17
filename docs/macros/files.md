# Files and User Actions

The window's own: making files and folders, listing them, playing User Actions, and showing a menu.

## Tables

| Name | Description |
| -- | -- |
| mdi {: #mdi } | Every Material Design icon by its name, for an entry's icon in `popup`: `mdi.FORMAT_INDENT_INCREASE`, `mdi.PENCIL`. A name it hasn't is an error, not nil (`mdi.PENCL`: mdi has no icon named PENCL), so a misspelling is told where it's made; `pcall` tells whether it has one. |
| translate {: #translate } | Every one of the game's texts by its name, for an entry's label in `popup` that's shown in the player's language: `translate.UI_COMMON_ADD_BUTTON`. A name it hasn't is an error, not nil, as `mdi`'s is. |

## Types

| Name | Type | Description |
| -- | -- | -- |
| Storage_Entry {: #Storage_Entry } | `<number|string|boolean|Storage_Entry>{}` | A storage table (`storage_table`), and each table in it: numbers, strings, booleans and tables of them, by key. |

## Functions

A function marked *writes* changes text or files: only an `Action: Edit` can call one, and not while the code can't be edited (the mod running, say).

| Function | Description |
| -- | -- |
| file_new(name: string) {: #file_new } | Makes a Lua file (in a script's folder, named as `file_open` names files, or the developer folder: "developer/tools/indent.lua"). *Writes.* |
| folder_new(name: string) {: #folder_new } | Makes a folder, as `file_new` makes a file. *Writes.* |
| files() → table {: #files } | Every file's name, as `file_open` takes it: the scripts' (as the file tree lists them), then the developer folder's. |
| file_exists(name: string) → bool {: #file_exists } | Whether there's a file of that name. |
| play(name \| file, name [, extend]) {: #play } | Runs an Action: one of this file's by its name, or another file's ("tools/indent.lua", "fix"); what it returns. An `Action: Move` is given extend (true: as played with Shift held), or else the one playing's. |
| play_until_end(name \| file, name [, extend] \| function) {: #play_until_end } | Plays an action (or a function) as `Play Macro Until End` does: again while it leaves as many cursors as it found, all moved the same way (up, or down) each time, until they move otherwise or one reaches the file's first or last line. |
| require(name: string) {: #require } | Runs another developer file (once a run; "tools.indent" or "tools/indent" is tools/indent.lua in the developer folder), giving what it returns. |
| print(...) {: #print } | Writes to the system console. |
| translation_for_action(action: function\|string) → int, int {: #translation_for_action } | An editor action's title and description as `translate`'s keys, for an entry's label in `popup` (shown in the player's language): `local title, description = translation_for_action(move_down)`, the action itself or its name ("move_down"). An error for a User Action's: theirs aren't translated. |
| storage_table() → Storage_Entry {: #storage_table } | A table whose fields keep their values from one play to the next, and from one session to the next: `wrap_options = storage_table()`. The global it declares names it, the same table wherever a developer file declares it so: it's assigned on its own, at a file's top level, to a global it declares there (never a local, nor a table's field, nor a global the file has given something already), and takes nothing: called only so, never passed on (pcall(storage_table)), through another name, or in brackets; nor can a developer file declare or assign `storage_table` itself. Only an Action has storage tables: not the Debug page's terminal. What it holds is a `Storage_Entry`: numbers, strings, booleans and tables of them, by key; anything else isn't kept (the type check says so where it's put in). Kept as each Action ends, and in the game's settings from one session to the next. |
| popup(menu: table) {: #popup } | Shows a menu at the active editor's cursor, as its right-click menus are, and waits for it to close: menu is a list of entries, each `{ label = "Indent", key = "i", icon = mdi.FORMAT_INDENT_INCREASE, action = function() ... end }`, or the same in order, `{ "Indent", "i", mdi.FORMAT_INDENT_INCREASE, indent }`. A label is its text, or one of `translate`'s (shown in the player's language); key (as VS Code names keys: "i", "ctrl+i", "f2") and icon (one of `mdi`'s) may be left out, in order too (`{ "Indent", indent }`). An entry with checked, true or false (`checked = true`, or last in order: `{ "Wrap", "w", set_wrap, is_wrapping() }`), is a checkbox (at the entry's right), ticked or not: its action is given what it's to be, `action(not checked)`. Each play starts afresh, a file's variables with it, so what's ticked is read as the menu's made from what the action changes, not kept in a variable of the file's. The next key pressed closes the menu, running the entry it's the key of (none, for any other key); clicking an entry runs it. It gives what the entry's action gives (nothing, none run). |
