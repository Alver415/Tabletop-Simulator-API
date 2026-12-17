# Editors

Each editor's functions, as its methods (`editors[2]:get_text()`) and as globals on the active editor (`get_text()`). A place in the file is a position: how many characters it is from the file's start, counting from 0, kept to the file. Lines count from 1, as the editor numbers them; `to_position` and `to_line_column` turn a line and column (from 1, as the status bar shows them) into a position and back.

## The editors

| Name | Description |
| -- | -- |
| editors {: #editors } | The editors open: `editors[1]` the first, `editors[2]` the second (nil while there's only one). |
| active_editor {: #active_editor } | The editor the keyboard's in (nil with none open). |
| active_editor_index {: #active_editor_index } | Which editor that is: 1 or 2 (nil with none open). |

## Functions

A function marked *writes* changes text or files: only an `Action: Edit` can call one, and not while the code can't be edited (the mod running, say).

| Function | Description |
| -- | -- |
| get_text() → string {: #get_text } | The file's text. |
| get_file() → string {: #get_file } | The file's name, as `file_open` takes it. |
| get_line(line: int) → string, bool {: #get_line } | A line's text, and whether it's one of the file's lines (outside them: an empty string, and false). |
| line_count() → int {: #line_count } | How many lines the file has. |
| line_start(line: int) → int, bool {: #line_start } | Where a line starts, as a position, and whether it's one of the file's lines (outside them: the file's start before its first line, its end past its last, and false). |
| line_end(line: int) → int, bool {: #line_end } | Where a line ends, just past its last character, as a position, and whether it's one of the file's lines (outside them: the file's start before its first line, its end past its last, and false). |
| to_position(line: int, column: int) → int, bool {: #to_position } | A line and column (from 1, as the status bar shows them) as a position, and whether they're in the file: a line outside it gives the file's start (before its first line) or end (past its last), a column outside its line the line's start or end, and false. |
| to_line_column(position: int) → int, int, bool {: #to_line_column } | A position's line and column (from 1, as the status bar shows them), and whether it's in the file: outside it, the file's start or end's, and false. |
| get_selection() → string {: #get_selection } | The text the first cursor has selected (empty for none). |
| get_cursor() → int {: #get_cursor } | Where the first cursor is, as a position. |
| get_selection_range() → int, int {: #get_selection_range } | The first cursor's selection: where it started (its anchor), then where the cursor is, as positions. |
| get_selections() → table {: #get_selections } | Every cursor's selection, in the file's order: a table of them, each `{ anchor, position }` as `get_selection_range` gives the first's. |
| cursor_count() → int {: #cursor_count } | How many cursors there are. |
| set_cursor(position: int) → bool {: #set_cursor } | The cursor goes there (the only one); whether it's in the file (outside it: to the file's start or end, and false). |
| add_cursor(position: int) → bool {: #add_cursor } | A cursor is added there; whether it's in the file (outside it: at the file's start or end, and false). |
| set_selection(anchor: int, position: int) → bool {: #set_selection } | Selects from one place to the other (the only cursor, at the second); whether both are in the file (one outside it: the file's start or end, and false). |
| add_selection(anchor: int, position: int) → bool {: #add_selection } | A cursor is added, selecting from one place to the other; whether both are in the file (one outside it: the file's start or end, and false). |
| insert_text(text: string) {: #insert_text } | Types text at every cursor (replacing what they select), as typing does. *Writes.* |
| insert(position: int, text: string) → bool {: #insert } | Puts text in at a place; whether it's in the file (outside it: at the file's start or end, and false). *Writes.* |
| delete(from: int, to: int) → bool {: #delete } | Deletes the text between two places; whether both are in the file (one outside it: the file's start or end, and false). *Writes.* |
| replace(from: int, to: int, text: string) → bool {: #replace } | Replaces the text between two places; whether both are in the file (one outside it: the file's start or end, and false). *Writes.* |
| set_text(text: string) {: #set_text } | Replaces the whole file's text. *Writes.* |
| complete(suggestion: string) {: #complete } | Puts a suggestion in at the cursor, as accepting it does: what's typed of the name there replaced (a function's brackets added). *Writes.* |
| replace_next(text: string, replacement: string) {: #replace_next } | Replaces the match the selection is on (or the next one found), as the search's Replace does. *Writes.* |
