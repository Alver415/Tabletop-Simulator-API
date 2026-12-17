# Editor Actions

Every editor action, as a global on the active editor (`move_down()`) and as a method of each editor (`editors[2]:move_down()`). Run with no values, each does what its key does; those that ask for something (a line, a search's text, a new name) take it instead.

## Functions

A function marked *writes* changes text or files: only an `Action: Edit` can call one, and not while the code can't be edited (the mod running, say).

| Function | Description |
| -- | -- |
| file_open([name: string]) {: #file_open } | Opens a file (named as the file tree has it: "global.lua", "utils/cards.lua", an object's by its GUID first, "a1b2c3/Deck.lua", a developer file "developer/recorded_macro.lua"); with no name, the file picker. |
| go_to_line([line: int]) → bool {: #go_to_line } | The cursor goes to the start of a line, and whether it's one of the file's (outside them: to the nearest, and false); with none, Go to Line asks. |
| go_to_character([character: int]) → bool {: #go_to_character } | The cursor goes to a character of the file (from 0), and whether it's in the file (outside it: to its start or end, and false); with none, Go to Character asks. |
| find_in_file([text: string]) {: #find_in_file } | Finds text in the file (the search's settings as they are), the cursor going to the first match; with none, the search opens. |
| find_in_files([text: string]) {: #find_in_files } | Finds text in every file; with none, the search opens. |
| replace_in_file([text: string, replacement: string]) {: #replace_in_file } | Replaces every match in the file; with none, the search opens to replace. *Writes.* |
| replace_in_files([text: string, replacement: string]) {: #replace_in_files } | Replaces every match in every file; with none, the search opens to replace. *Writes.* |
| rename_reference([name: string]) {: #rename_reference } | Renames the name at the cursor everywhere it's referenced; with none, Rename asks. *Writes.* |
| move_up([extend: bool] [, count: int]) {: #move_up } | Runs `Move Up`, as its key does (extend: true, extending the selection, as with Shift held). With a count, it runs that many times, up to 10000 (`move_up(5)`, `move_up(true, 5)`). |
| move_down([extend: bool] [, count: int]) {: #move_down } | Runs `Move Down`, as its key does (extend: true, extending the selection, as with Shift held). With a count, it runs that many times, up to 10000 (`move_down(5)`, `move_down(true, 5)`). |
| move_left([extend: bool] [, count: int]) {: #move_left } | Runs `Move Left`, as its key does (extend: true, extending the selection, as with Shift held). With a count, it runs that many times, up to 10000 (`move_left(5)`, `move_left(true, 5)`). |
| move_right([extend: bool] [, count: int]) {: #move_right } | Runs `Move Right`, as its key does (extend: true, extending the selection, as with Shift held). With a count, it runs that many times, up to 10000 (`move_right(5)`, `move_right(true, 5)`). |
| move_to_line_start([extend: bool]) {: #move_to_line_start } | Runs `Move To Line Start`, as its key does (extend: true, extending the selection, as with Shift held). |
| move_to_line_end([extend: bool]) {: #move_to_line_end } | Runs `Move To Line End`, as its key does (extend: true, extending the selection, as with Shift held). |
| move_to_line_start_absolute([extend: bool]) {: #move_to_line_start_absolute } | Runs `Move To Absolute Line Start`, as its key does (extend: true, extending the selection, as with Shift held). |
| move_to_line_end_absolute([extend: bool]) {: #move_to_line_end_absolute } | Runs `Move To Absolute Line End`, as its key does (extend: true, extending the selection, as with Shift held). |
| move_to_file_start([extend: bool]) {: #move_to_file_start } | Runs `Move To File Start`, as its key does (extend: true, extending the selection, as with Shift held). |
| move_to_file_end([extend: bool]) {: #move_to_file_end } | Runs `Move To File End`, as its key does (extend: true, extending the selection, as with Shift held). |
| move_right_by_word([extend: bool] [, count: int]) {: #move_right_by_word } | Runs `Move Right By Word`, as its key does (extend: true, extending the selection, as with Shift held). With a count, it runs that many times, up to 10000 (`move_right_by_word(5)`, `move_right_by_word(true, 5)`). |
| move_right_by_word_part([extend: bool] [, count: int]) {: #move_right_by_word_part } | Runs `Move Right By Word Part`, as its key does (extend: true, extending the selection, as with Shift held). With a count, it runs that many times, up to 10000 (`move_right_by_word_part(5)`, `move_right_by_word_part(true, 5)`). |
| move_left_by_word([extend: bool] [, count: int]) {: #move_left_by_word } | Runs `Move Left By Word`, as its key does (extend: true, extending the selection, as with Shift held). With a count, it runs that many times, up to 10000 (`move_left_by_word(5)`, `move_left_by_word(true, 5)`). |
| move_left_by_word_part([extend: bool] [, count: int]) {: #move_left_by_word_part } | Runs `Move Left By Word Part`, as its key does (extend: true, extending the selection, as with Shift held). With a count, it runs that many times, up to 10000 (`move_left_by_word_part(5)`, `move_left_by_word_part(true, 5)`). |
| move_up_by_block([extend: bool] [, count: int]) {: #move_up_by_block } | Runs `Move Up By Block`, as its key does (extend: true, extending the selection, as with Shift held). With a count, it runs that many times, up to 10000 (`move_up_by_block(5)`, `move_up_by_block(true, 5)`). |
| move_up_by_page([extend: bool] [, count: int]) {: #move_up_by_page } | Runs `Move Up By Page`, as its key does (extend: true, extending the selection, as with Shift held). With a count, it runs that many times, up to 10000 (`move_up_by_page(5)`, `move_up_by_page(true, 5)`). |
| move_down_by_block([extend: bool] [, count: int]) {: #move_down_by_block } | Runs `Move Down By Block`, as its key does (extend: true, extending the selection, as with Shift held). With a count, it runs that many times, up to 10000 (`move_down_by_block(5)`, `move_down_by_block(true, 5)`). |
| move_down_by_page([extend: bool] [, count: int]) {: #move_down_by_page } | Runs `Move Down By Page`, as its key does (extend: true, extending the selection, as with Shift held). With a count, it runs that many times, up to 10000 (`move_down_by_page(5)`, `move_down_by_page(true, 5)`). |
| move_to_center_of_view([extend: bool]) {: #move_to_center_of_view } | Runs `Move To Center Of View`, as its key does (extend: true, extending the selection, as with Shift held). |
| move_to_matching_symbol([extend: bool]) {: #move_to_matching_symbol } | Runs `Move To Matching Symbol`, as its key does (extend: true, extending the selection, as with Shift held). |
| view_center_on_cursor() {: #view_center_on_cursor } | Runs `View Center On Cursor`, as its key does. |
| view_up([count: int]) {: #view_up } | Runs `View Up`, as its key does. With a count, it runs that many times, up to 10000 (`view_up(5)`). |
| view_down([count: int]) {: #view_down } | Runs `View Down`, as its key does. With a count, it runs that many times, up to 10000 (`view_down(5)`). |
| view_left([count: int]) {: #view_left } | Runs `View Left`, as its key does. With a count, it runs that many times, up to 10000 (`view_left(5)`). |
| view_right([count: int]) {: #view_right } | Runs `View Right`, as its key does. With a count, it runs that many times, up to 10000 (`view_right(5)`). |
| delete_line([count: int]) {: #delete_line } | Runs `Delete Line`, as its key does. With a count, it runs that many times, up to 10000 (`delete_line(5)`). *Writes.* |
| delete_left([count: int]) {: #delete_left } | Runs `Delete Left`, as its key does. With a count, it runs that many times, up to 10000 (`delete_left(5)`). *Writes.* |
| delete_right([count: int]) {: #delete_right } | Runs `Delete Right`, as its key does. With a count, it runs that many times, up to 10000 (`delete_right(5)`). *Writes.* |
| delete_to_line_end() {: #delete_to_line_end } | Runs `Delete To Line End`, as its key does. *Writes.* |
| delete_to_line_start() {: #delete_to_line_start } | Runs `Delete To Line Start`, as its key does. *Writes.* |
| delete_left_by_word([count: int]) {: #delete_left_by_word } | Runs `Delete Left By Word`, as its key does. With a count, it runs that many times, up to 10000 (`delete_left_by_word(5)`). *Writes.* |
| delete_left_by_word_part([count: int]) {: #delete_left_by_word_part } | Runs `Delete Left By Word Part`, as its key does. With a count, it runs that many times, up to 10000 (`delete_left_by_word_part(5)`). *Writes.* |
| delete_right_by_word([count: int]) {: #delete_right_by_word } | Runs `Delete Right By Word`, as its key does. With a count, it runs that many times, up to 10000 (`delete_right_by_word(5)`). *Writes.* |
| delete_right_by_word_part([count: int]) {: #delete_right_by_word_part } | Runs `Delete Right By Word Part`, as its key does. With a count, it runs that many times, up to 10000 (`delete_right_by_word_part(5)`). *Writes.* |
| add_cursor_up([count: int]) {: #add_cursor_up } | Runs `Add Cursor Up`, as its key does. With a count, it runs that many times, up to 10000 (`add_cursor_up(5)`). |
| add_cursor_down([count: int]) {: #add_cursor_down } | Runs `Add Cursor Down`, as its key does. With a count, it runs that many times, up to 10000 (`add_cursor_down(5)`). |
| add_cursor_right([count: int]) {: #add_cursor_right } | Runs `Add Cursor Right`, as its key does. With a count, it runs that many times, up to 10000 (`add_cursor_right(5)`). |
| add_cursor_left([count: int]) {: #add_cursor_left } | Runs `Add Cursor Left`, as its key does. With a count, it runs that many times, up to 10000 (`add_cursor_left(5)`). |
| add_cursors_to_matches() {: #add_cursors_to_matches } | Runs `Add Cursors To Matches`, as its key does. |
| add_cursors_to_surrounding() {: #add_cursors_to_surrounding } | Runs `Add Cursors To Surrounding`, as its key does. |
| move_line_up([count: int]) {: #move_line_up } | Runs `Move Line Up`, as its key does. With a count, it runs that many times, up to 10000 (`move_line_up(5)`). *Writes.* |
| move_line_down([count: int]) {: #move_line_down } | Runs `Move Line Down`, as its key does. With a count, it runs that many times, up to 10000 (`move_line_down(5)`). *Writes.* |
| cancel() {: #cancel } | Runs `Cancel`, as its key does. |
| toggle_search_location() {: #toggle_search_location } | Runs `Toggle Search Location`, as its key does. |
| result_log_next([count: int]) {: #result_log_next } | Runs `Next Search Result`, as its key does. With a count, it runs that many times, up to 10000 (`result_log_next(5)`). |
| result_log_prev([count: int]) {: #result_log_prev } | Runs `Previous Search Result`, as its key does. With a count, it runs that many times, up to 10000 (`result_log_prev(5)`). |
| show_results_log() {: #show_results_log } | Runs `Show Results Log`, as its key does. |
| result_log_send_to_search() {: #result_log_send_to_search } | Runs `Send To Search`, as its key does. |
| copy() {: #copy } | Runs `Copy`, as its key does. |
| cut() {: #cut } | Runs `Cut`, as its key does. *Writes.* |
| paste() {: #paste } | Runs `Paste`, as its key does. *Writes.* |
| undo() {: #undo } | Runs `Undo`, as its key does. *Writes.* |
| redo() {: #redo } | Runs `Redo`, as its key does. *Writes.* |
| select_all() {: #select_all } | Runs `Select All`, as its key does. |
| select_word() {: #select_word } | Runs `Select Word`, as its key does. |
| back([count: int]) {: #back } | Runs `Back`, as its key does. With a count, it runs that many times, up to 10000 (`back(5)`). |
| forward([count: int]) {: #forward } | Runs `Forward`, as its key does. With a count, it runs that many times, up to 10000 (`forward(5)`). |
| font_size_increase([count: int]) {: #font_size_increase } | Runs `Font Size Increase`, as its key does. With a count, it runs that many times, up to 10000 (`font_size_increase(5)`). |
| font_size_decrease([count: int]) {: #font_size_decrease } | Runs `Font Size Decrease`, as its key does. With a count, it runs that many times, up to 10000 (`font_size_decrease(5)`). |
| font_size_reset() {: #font_size_reset } | Runs `Font Size Reset`, as its key does. |
| show_settings() {: #show_settings } | Runs `Show Settings`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| show_keymap() {: #show_keymap } | Runs `Show Keymap`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| show_theme() {: #show_theme } | Runs `Show Theme`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| show_backups() {: #show_backups } | Runs `Show Backups`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| show_file_tree() {: #show_file_tree } | Runs `Show File Tree`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| show_in_file_tree() {: #show_in_file_tree } | Runs `Show in File Tree`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| case_cycle() {: #case_cycle } | Runs `Case: Cycle`, as its key does. *Writes.* |
| case_to_upper() {: #case_to_upper } | Runs `Case: To Upper`, as its key does. *Writes.* |
| case_to_lower() {: #case_to_lower } | Runs `Case: To Lower`, as its key does. *Writes.* |
| case_to_capitalized() {: #case_to_capitalized } | Runs `Case: To Capitalized`, as its key does. *Writes.* |
| case_to_camel() {: #case_to_camel } | Runs `Case: To Camel`, as its key does. *Writes.* |
| case_to_snake() {: #case_to_snake } | Runs `Case: To Snake`, as its key does. *Writes.* |
| toggle_comment() {: #toggle_comment } | Runs `Toggle Comment`, as its key does. *Writes.* |
| toggle_block_comment() {: #toggle_block_comment } | Runs `Toggle Block Comment`, as its key does. *Writes.* |
| cycle_string_format() {: #cycle_string_format } | Runs `Cycle String Format`, as its key does. *Writes.* |
| copy_line_up([count: int]) {: #copy_line_up } | Runs `Copy Line Up`, as its key does. With a count, it runs that many times, up to 10000 (`copy_line_up(5)`). *Writes.* |
| copy_line_down([count: int]) {: #copy_line_down } | Runs `Copy Line Down`, as its key does. With a count, it runs that many times, up to 10000 (`copy_line_down(5)`). *Writes.* |
| insert_line_below([count: int]) {: #insert_line_below } | Runs `Insert Line Below`, as its key does. With a count, it runs that many times, up to 10000 (`insert_line_below(5)`). *Writes.* |
| insert_line_above([count: int]) {: #insert_line_above } | Runs `Insert Line Above`, as its key does. With a count, it runs that many times, up to 10000 (`insert_line_above(5)`). *Writes.* |
| close_scope([count: int]) {: #close_scope } | Runs `Close Scope`, as its key does. With a count, it runs that many times, up to 10000 (`close_scope(5)`). *Writes.* |
| indent([count: int]) {: #indent } | Runs `Indent`, as its key does. With a count, it runs that many times, up to 10000 (`indent(5)`). *Writes.* |
| outdent([count: int]) {: #outdent } | Runs `Outdent`, as its key does. With a count, it runs that many times, up to 10000 (`outdent(5)`). *Writes.* |
| expand_selection([count: int]) {: #expand_selection } | Runs `Expand Selection`, as its key does. With a count, it runs that many times, up to 10000 (`expand_selection(5)`). |
| shrink_selection([count: int]) {: #shrink_selection } | Runs `Shrink Selection`, as its key does. With a count, it runs that many times, up to 10000 (`shrink_selection(5)`). |
| select_line() {: #select_line } | Runs `Select Line`, as its key does. |
| find_references() {: #find_references } | Runs `Find References`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| find_next([count: int]) {: #find_next } | Runs `Find Next`, as its key does. With a count, it runs that many times, up to 10000 (`find_next(5)`). It's the window's: on an editor, that editor's made the active one first. |
| find_prev([count: int]) {: #find_prev } | Runs `Find Previous`, as its key does. With a count, it runs that many times, up to 10000 (`find_prev(5)`). It's the window's: on an editor, that editor's made the active one first. |
| go_to_symbol() {: #go_to_symbol } | Runs `Go To Symbol`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| show_command_palette() {: #show_command_palette } | Runs `Show Command Palette`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| show_status_bar() {: #show_status_bar } | Runs `Show Status Bar`, as its key does. |
| show_position_in_status_bar() {: #show_position_in_status_bar } | Runs `Show Position In Status Bar`, as its key does. |
| show_cursor_syntax_type() {: #show_cursor_syntax_type } | Runs `Show Cursor Syntax Type`, as its key does. |
| show_gutter() {: #show_gutter } | Runs `Show Gutter`, as its key does. |
| show_file_extensions() {: #show_file_extensions } | Runs `Show File Extensions`, as its key does. |
| toggle_word_wrap() {: #toggle_word_wrap } | Runs `Toggle Word Wrap`, as its key does. |
| file_close() {: #file_close } | Runs `File Close`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| file_close_others() {: #file_close_others } | Runs `File Close Others`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| file_back([count: int]) {: #file_back } | Runs `File Back`, as its key does. With a count, it runs that many times, up to 10000 (`file_back(5)`). |
| file_forward([count: int]) {: #file_forward } | Runs `File Forward`, as its key does. With a count, it runs that many times, up to 10000 (`file_forward(5)`). |
| file_new_lua() {: #file_new_lua } | Runs `File New Lua`, as its key does. It's the window's: on an editor, that editor's made the active one first. *Writes.* |
| file_new_folder() {: #file_new_folder } | Runs `File New Folder`, as its key does. It's the window's: on an editor, that editor's made the active one first. *Writes.* |
| suggest() {: #suggest } | Runs `Suggest`, as its key does. |
| editor_split() {: #editor_split } | Runs `Editor Split`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| editor_switch() {: #editor_switch } | Runs `Editor Switch`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| editor_switch_or_split() {: #editor_switch_or_split } | Runs `Editor Switch Or Split`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| editor_first() {: #editor_first } | Runs `Editor First`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| editor_second() {: #editor_second } | Runs `Editor Second`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| editor_close() {: #editor_close } | Runs `Editor Close`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| editor_close_others() {: #editor_close_others } | Runs `Editor Close Others`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| restart() {: #restart } | Runs `Restart`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| stop() {: #stop } | Runs `Stop`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| start() {: #start } | Runs `Start`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| suspend() {: #suspend } | Runs `Suspend`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| start_stop() {: #start_stop } | Runs `Start Stop`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| restart_stop() {: #restart_stop } | Runs `Restart Stop`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| start_restart_stop() {: #start_restart_stop } | Runs `Start Restart Stop`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| reset_table() {: #reset_table } | Runs `Reset Table`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| toggle_autoplay() {: #toggle_autoplay } | Runs `Toggle Autoplay`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| save_project() {: #save_project } | Runs `Save Project`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| project_folder() {: #project_folder } | Runs `Project Folder`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| error_goto_next([count: int]) {: #error_goto_next } | Runs `Error Goto Next`, as its key does. With a count, it runs that many times, up to 10000 (`error_goto_next(5)`). It's the window's: on an editor, that editor's made the active one first. |
| error_goto_prev([count: int]) {: #error_goto_prev } | Runs `Error Goto Prev`, as its key does. With a count, it runs that many times, up to 10000 (`error_goto_prev(5)`). It's the window's: on an editor, that editor's made the active one first. |
| warning_goto_next([count: int]) {: #warning_goto_next } | Runs `Warning Goto Next`, as its key does. With a count, it runs that many times, up to 10000 (`warning_goto_next(5)`). It's the window's: on an editor, that editor's made the active one first. |
| warning_goto_prev([count: int]) {: #warning_goto_prev } | Runs `Warning Goto Prev`, as its key does. With a count, it runs that many times, up to 10000 (`warning_goto_prev(5)`). It's the window's: on an editor, that editor's made the active one first. |
| error_clear() {: #error_clear } | Runs `Error Clear`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| error_clear_all() {: #error_clear_all } | Runs `Error Clear All`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| toggle_breakpoint() {: #toggle_breakpoint } | Runs `Toggle Breakpoint`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| add_breakpoint() {: #add_breakpoint } | Runs `Add Breakpoint`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| remove_breakpoint() {: #remove_breakpoint } | Runs `Remove Breakpoint`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| show_debug() {: #show_debug } | Runs `Show Debug`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| show_analysis() {: #show_analysis } | Runs `Show Problems`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| suspend_here() {: #suspend_here } | Runs `Suspend Here`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| step_over() {: #step_over } | Runs `Step Over`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| step_into() {: #step_into } | Runs `Step Into`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| step_out() {: #step_out } | Runs `Step Out`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| run_to_cursor() {: #run_to_cursor } | Runs `Run To Cursor`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| add_watch() {: #add_watch } | Runs `Add Watch`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| remove_watch() {: #remove_watch } | Runs `Remove Watch`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| toggle_watch() {: #toggle_watch } | Runs `Toggle Watch`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| new_watch() {: #new_watch } | Runs `New Watch`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| continue() {: #continue } | Runs `Continue`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| frame_up([count: int]) {: #frame_up } | Runs `Frame Up`, as its key does. With a count, it runs that many times, up to 10000 (`frame_up(5)`). It's the window's: on an editor, that editor's made the active one first. |
| frame_down([count: int]) {: #frame_down } | Runs `Frame Down`, as its key does. With a count, it runs that many times, up to 10000 (`frame_down(5)`). It's the window's: on an editor, that editor's made the active one first. |
| frame_home() {: #frame_home } | Runs `Frame Home`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| frame_end() {: #frame_end } | Runs `Frame End`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| show_help() {: #show_help } | Runs `Show Help`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| show_help_for_word() {: #show_help_for_word } | Runs `Show Help for Word`, as its key does. It's the window's: on an editor, that editor's made the active one first. |
| show_type() {: #show_type } | Runs `Show Type`, as its key does. |
| macro_record() {: #macro_record } | Runs `Record Macro`, as its key does. It's the window's: on an editor, that editor's made the active one first. *Writes.* |
| macro_play() {: #macro_play } | Runs `Play Macro`, as its key does. It's the window's: on an editor, that editor's made the active one first. *Writes.* |
| macro_play_until_end() {: #macro_play_until_end } | Runs `Play Macro Until End`, as its key does. It's the window's: on an editor, that editor's made the active one first. *Writes.* |
| go_to_definition() {: #go_to_definition } | Runs `Go To Definition`, as its key does. |
| insert_newline([count: int]) {: #insert_newline } | Runs `Insert Newline`, as its key does. With a count, it runs that many times, up to 10000 (`insert_newline(5)`). *Writes.* |
| insert_tab([count: int]) {: #insert_tab } | Runs `Insert Tab`, as its key does. With a count, it runs that many times, up to 10000 (`insert_tab(5)`). *Writes.* |
| hover_value_edit() {: #hover_value_edit } | Runs `Hover Value Edit`, as its key does. |
| hover_value_toggle() {: #hover_value_toggle } | Runs `Hover Value Toggle`, as its key does. |
| hover_value_add_pin() {: #hover_value_add_pin } | Runs `Hover Value Add Pin`, as its key does. |
| hover_value_remove_pin() {: #hover_value_remove_pin } | Runs `Hover Value Remove Pin`, as its key does. |
| hover_value_toggle_pin() {: #hover_value_toggle_pin } | Runs `Hover Value Toggle Pin`, as its key does. |
| hover_value_next_pin() {: #hover_value_next_pin } | Runs `Hover Value Next Pin`, as its key does. |
| hover_value_prev_pin() {: #hover_value_prev_pin } | Runs `Hover Value Prev Pin`, as its key does. |
