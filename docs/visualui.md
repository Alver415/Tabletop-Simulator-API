# VisualUI

Use `VisualUI` for the Global document and `self.VisualUI` for an object document. [UI](ui.md) / `self.UI` operates on Legacy XML.

Define event callbacks in the script that owns the document. For example, when Global calls `piece.VisualUI.setDocument(document)`, the callback belongs in the script on `piece`. A missing callback produces a warning in the host's Unity log naming the control, callback and owner.

These functions own a custom screen or object document. They do not replace built-in menus or change legacy XML. The document comes from the visual UI editor. Colors and styles for built-in menus are separate local preferences.

Every document control can declare `pointer-enter`, `pointer-exit`, `pointer-down` and `pointer-up` in its `events` map with a named Lua `callback` (in a Lua table: `events = {["pointer-down"] = {callback = "pressed"}}`). The function receives `(player, event)`. The event table contains `kind="event"`, `id`, `event`, `items` and optional `value`: enter/exit leave `event.value` nil, and down/up pass button 0 (primary/left), 1 (secondary/right) or 2 (middle). Down/up observers run on declared ancestors as well as the target before native handling, preserving normal activation and editing. Pointer callbacks require a visible, enabled control and a current item/publication. Hiding or removing a control stops callbacks without synthesizing exit/up; use `activate` for completed clicks. Preview never executes the owning Lua script.

Read `VisualUI.loading` or `self.VisualUI.loading` to check whether the local view is loading. For example, `if self.VisualUI.loading then return end` reads the boolean on an object.

Member Name | Description | Return | &nbsp;
-- | -- | -- | --
setDocument([<span class="tag str"></span>](types.md) [<span class="tag tab"></span>](types.md) source, [<span class="tag tab"></span>](types.md) options) | Sets a visual-editor custom document on this Global or object UI owner. An empty source removes it; legacy XML is unchanged. Placement is optional; image sources are direct HTTP(S) URLs in the document. Lists start empty. Define callback(player, event) in the script that owns the document, even when a different script calls setDocument. | [<span class="ret boo"></span>](types.md)
getDocument([<span class="tag tab"></span>](types.md) options) | Returns document JSON and placement/options as two values. By default returns the saved design; options.runtime=true includes current control/style/placement edits. List rows stay separate. Returns an empty string and empty table when detached. | string, table
setItems([<span class="tag str"></span>](types.md) list, [<span class="tag tab"></span>](types.md) rows, [<span class="tag tab"></span>](types.md) options) | Sets the rows of a list control, named by its collection property. Each row is a table with a unique key and the values its item controls read (bindings name them); a nested list's rows go under that list's name. Controls inside a row call their callbacks with event.key set to the row's key. Rows are not saved: set them again in onLoad. | [<span class="ret boo"></span>](types.md)
getItems([<span class="tag str"></span>](types.md) list, [<span class="tag tab"></span>](types.md) options) | Returns a copy of a list's rows as plain tables: {key=..., name=value, ...}, with nested lists under their names. | [<span class="ret tab"></span>](types.md)
scrollTo([<span class="tag str"></span>](types.md) id, [<span class="tag flo"></span>](types.md) x, [<span class="tag flo"></span>](types.md) y, [<span class="tag tab"></span>](types.md) options) | Scrolls a document-level tts.scroll for the current viewers of a player color. Offsets are measured in panel units from the top left and clamp to the content. Returns true if dispatched to any viewer. An empty seat returns false, and later occupants start at the usual position. | [<span class="ret boo"></span>](types.md)
getProperty([<span class="tag str"></span>](types.md) id, [<span class="tag str"></span>](types.md) name, [<span class="tag tab"></span>](types.md) options) | Reads a typed Visual UI control property. Inside a list, a property bound to a row value reads that row; items names the row. Does not target Legacy XML. | any
setProperty([<span class="tag str"></span>](types.md) id, [<span class="tag str"></span>](types.md) name, any value, [<span class="tag tab"></span>](types.md) options) | Sets or removes one unbound Visual UI property at runtime. Only the change is sent to players. Nil removes the local literal, revealing the component default; it does not restore the saved value. Rejects properties bound to a row value. Preserves list rows and the saved design; call save() to keep runtime changes. | [<span class="ret boo"></span>](types.md)
show([<span class="tag str"></span>](types.md) id, [<span class="tag tab"></span>](types.md) options) | Shows a control: sets its visible property to true. With options.player_color, for that color only, whoever sits there. | [<span class="ret boo"></span>](types.md)
hide([<span class="tag str"></span>](types.md) id, [<span class="tag tab"></span>](types.md) options) | Hides a control: sets its visible property to false. A hidden control and its children accept no input. With options.player_color, for that color only, whoever sits there. | [<span class="ret boo"></span>](types.md)
add([<span class="tag str"></span>](types.md) parent, [<span class="tag str"></span>](types.md) id, [<span class="tag tab"></span>](types.md) control, [<span class="tag int"></span>](types.md) index) | Adds one control to the runtime document as a child of parent. Add its own children with further calls, or several controls at once with edit. The saved design is unchanged; reset() removes it again. | [<span class="ret boo"></span>](types.md)
remove([<span class="tag str"></span>](types.md) id) | Removes a control and everything inside it from the runtime document. The root cannot be removed. | [<span class="ret boo"></span>](types.md)
move([<span class="tag str"></span>](types.md) id, [<span class="tag str"></span>](types.md) parent, [<span class="tag int"></span>](types.md) index) | Moves a control, with everything inside it, to another container or position in the runtime document. | [<span class="ret boo"></span>](types.md)
getProperties([<span class="tag str"></span>](types.md) id, [<span class="tag tab"></span>](types.md) options) | Reads all typed properties of a control, including defaults, row values and authored text. Returns an independent table; a control inside a list needs its row in items. | [<span class="ret tab"></span>](types.md)
setProperties([<span class="tag str"></span>](types.md) id, [<span class="tag tab"></span>](types.md) properties, [<span class="tag tab"></span>](types.md) options) | Atomically sets a table of unbound typed properties. An invalid member rejects the whole update. Use edit for explicit nil/removal entries. | [<span class="ret boo"></span>](types.md)
getStyle([<span class="tag str"></span>](types.md) id, [<span class="tag str"></span>](types.md) name, [<span class="tag tab"></span>](types.md) options) | Reads one style from the portable document cascade, including classes and defaults at the attachment width. It does not query a player's local theme or actual pointer state. Theme/color tokens remain strings; linked values remain {base,offset} tables, not computed numbers. | any
getStyles([<span class="tag str"></span>](types.md) id, [<span class="tag tab"></span>](types.md) options) | Reads all styles using the same portable cascade as getStyle. Returns authored numbers/strings or linked {base,offset} values; theme tokens remain strings. No client geometry or local player theme is resolved. Returns an independent table. | [<span class="ret tab"></span>](types.md)
setStyle([<span class="tag str"></span>](types.md) id, [<span class="tag str"></span>](types.md) name, any value, [<span class="tag tab"></span>](types.md) options) | Sets one runtime style, optionally for a state or part. Nil removes that local override. Preserves list rows and the saved design. | [<span class="ret boo"></span>](types.md)
setStyles([<span class="tag str"></span>](types.md) id, [<span class="tag tab"></span>](types.md) styles, [<span class="tag tab"></span>](types.md) options) | Atomically sets a map of typed styles, optionally for a state or part. Use edit for explicit nil/removal entries. | [<span class="ret boo"></span>](types.md)
getClasses([<span class="tag str"></span>](types.md) id, [<span class="tag tab"></span>](types.md) options) | Returns a copy of a control's ordered named-style list. | [<span class="ret tab"></span>](types.md)
setClasses([<span class="tag str"></span>](types.md) id, [<span class="tag tab"></span>](types.md) classes, [<span class="tag tab"></span>](types.md) options) | Replaces a control's named-style list at runtime. Styles must exist and match its component. Empty or nil clears the list; local styles still take precedence. | [<span class="ret boo"></span>](types.md)
getAssets() | Returns a copy of the runtime document's declared image library: asset IDs map to name/url tables. Declarations do not preload images. | [<span class="ret tab"></span>](types.md)
setAssets([<span class="tag tab"></span>](types.md) assets) | Replaces the runtime document's declared image library with up to 128 name/url entries. Nil clears it. Controls still use direct URLs; use setProperty or a row value to select an asset URL. Saved design and list rows are preserved. | [<span class="ret boo"></span>](types.md)
getAppearance() | Returns a copy of the runtime document's local appearance map. Inherited embedded/player theme values are not injected. | [<span class="ret tab"></span>](types.md)
setAppearance([<span class="tag tab"></span>](types.md) appearance) | Replaces this Visual UI document's local appearance map: controls, palette, blur, styles, rules and responsive. Nil removes it, revealing inherited appearance. Preserves the saved design and list rows. Does not edit the player's menu theme. | [<span class="ret boo"></span>](types.md)
edit([<span class="tag tab"></span>](types.md) edits, [<span class="tag tab"></span>](types.md) options) | Atomically applies one to 128 Visual UI runtime edits (up to 64 KiB) and sends players only those edits. Ops: property, style, binding, event, placement, classes, assets, appearance, add, remove, move and restore. add takes id, parent, optional index and a control table as value; remove takes id and removes everything inside it; move takes id, parent and optional index. Restore uses target plus ordinary selectors and no value to restore a saved field/map. Placement names use the setDocument option keys (units_per_pixel). Appearance replaces the complete local map. Style accepts optional state/part. Classes omit name; assets omit id/name. Nil removes an override. Remove a binding before writing a literal to that property. List rows and the saved design are preserved. | [<span class="ret boo"></span>](types.md)
reset() | Restores the attached Visual UI design and placement, clearing runtime control edits and every player's own values while keeping list rows. Legacy XML is unchanged. | [<span class="ret boo"></span>](types.md)
save() | Makes the current runtime design and placement the saved design: it is stored with the game save, getDocument() returns it and reset() returns to it. Runtime edits are otherwise not saved. A player's own values and list rows are never saved; set those again in onLoad. | [<span class="ret boo"></span>](types.md)
loading | Whether this owner's local Visual UI view is building or visible images/backgrounds are loading. False after completion, failure, cancellation or detachment. Hidden/offscreen/unused assets are not preloaded. This does not report remote players' loading state or Legacy XML loading. | [<span class="ret boo"></span>](types.md)

A script works with controls directly. Give a control an event with a named `callback`, and change controls by ID. A change reaches players as that one change, so update a label or a score whenever the game changes.

```lua
function onLoad()
    VisualUI.setDocument({format = "tts-ui", version = 1, id = "score", root = "root", nodes = {
        root = {component = "tts.stack", children = {"points", "add"}},
        points = {component = "tts.text", props = {text = "0"}, style = {transition = 0.2}},
        add = {component = "tts.button", props = {label = "Add Point"}, events = {activate = {callback = "addPoint"}}}
    }})
end

local points = 0
function addPoint(player, event)
    points = points + 1
    VisualUI.setProperty("points", "text", tostring(points))
end
```

Add `{player_color = "Red"}` to `setProperty`, `setProperties`, `setStyle`, `setStyles`, `setClasses`, `show`, `hide` or `edit` to change a control for that color only. Whoever sits at that color receives the value, even if the seat was empty when it was set; it stays with the color over the shared value until it is set to nil or `reset` runs. To simply show a control to some colors, set its `visibleTo` property (Visible To in the UI Builder) to names such as `"Red, Blue"`; no script is needed. `add`, `remove` and `move` change the control tree for everyone. A `transition` style (seconds) makes later style changes of that control ease instead of jump.

Checkboxes, text fields, numbers, sliders and dropdowns keep their value by default (the `keepValue` property, **Keep Value** in the UI Builder). When a player changes one, every player sees the new value and the game save keeps it, with no script; a slider reports while it is dragged (at most 30 times a second) and where it is released, and other players see the control glow in the changing player's color. A `change` callback, if any, runs after each report and can still set another value with `setProperty`. The change stays the player's color's own value (not shared, not saved) when the script gave that color its own value or dropdown options, or when the control is hidden from some colors with `visibleTo` or `hide`. Set `keepValue = false` when the script decides the value itself. Controls inside a list never keep their value; their rows belong to the script. Other runtime changes are not saved unless the script calls `save()`.

Use `VisualUI.scrollTo("details", 0, 0, {player_color = player.color})` after updating a details pane to scroll the callback player's color to the top. Grey targets every current spectator who can see the document. The offset is local to each view. An empty seat returns false.

A list is a `tts.collection` control named by its `collection` property. The controls in its `item` slot read row values with bindings such as `bindings = {text = {field = "name"}}`, and `setItems("stock", {{key = "sword", name = "Sword"}})` fills it. No data model is declared. A callback from a control inside a row receives the row in `event.key`. A button's `activate` event may name a game action instead of a callback: `events = {activate = {gameAction = "object.flip"}}` (object-owned documents).

Use `self.VisualUI` for an object's document. `setItems(name, rows, {player_color="Red"})` gives one seat its own rows, and `getItems` reads them back; each row needs a unique string `key`. Row values are script state: keep them in your script and use `onSave`/`onLoad` to persist them. The game saves the document and placement separately. Use `{player_color="Red"}` as the optional context table on property and style reads to see that seat's view. A color's own values and rows stay with the color when players change seats or leave. The document source and asset URLs are public mod content; put secrets only in seat-specific values or rows.

## Screen placement

Global documents default to `space = "screen"`. An object's document can also use screen placement. The attachment's `width`, `height`, `x` and `y` use logical HUD pixels. On desktop the HUD uses a 1200 × 800 reference, scales to fit the display, and follows each player's Interface Scale. At 1920 × 1080 and Interface Scale 1, a 1200 × 850 panel draws at approximately 1620 × 1148 screen pixels. Global Legacy XML uses a 1920 × 1080 reference matched to screen height.

Choose **Fit to Screen** in UI Builder or use the following placement to keep the entire attachment rectangle visible on each player's screen. It shrinks the panel and its controls together when necessary and keeps their authored proportions. Smaller panels keep their usual HUD size.

```lua
VisualUI.setDocument(document, {space = "screen-fit", width = 1200, height = 850})
```

Both screen modes accept `anchor` values `center` (default), `top-left`, `top-right`, `bottom-left` and `bottom-right`. The default offsets are zero at the center and 72 inward at a corner. With a center anchor, positive `x` moves right and positive `y` moves down. Fit to Screen limits offsets at the viewport edges.

## Moving an object panel from Legacy XML

An object's Visual UI defaults to `space = "object"`. Its attachment is centered on `position` in object-local inches, with `rotation` in local degrees. The default `units_per_pixel` is 0.01 inches per design pixel (saved as `unitsPerPixel`). The object supplies its own world rotation and scale.

For a centered, top-level XML panel with `position="x y z"`, use `position = {0.01*x, -0.01*z, 0.01*y}`. For a positive uniform XML scale `s`, keep the XML width and height and use `units_per_pixel = 0.01*s` when the values fit the Visual UI ranges. Each dimension accepts 32–4096 design pixels, and `units_per_pixel` accepts 0.0001–1. For example, this XML panel is one inch above the object origin.

```xml
<Panel width="760" height="112" position="0 0 -100" rotation="0 0 180" scale="0.5 0.5 0.5" />
```

The following placement gives the same 3.8 × 0.56 inch face, center and reading direction before the object's own scale.

```lua
self.VisualUI.setDocument(document, {
    space = "object", width = 760, height = 112,
    position = {0, 1, 0}, rotation = {90, 0, 180}, units_per_pixel = 0.005
})
```

With zero XML rotation, use Visual UI rotation `{90, 0, 0}`. For a general XML rotation, compose the XML host's 90° X rotation with the panel rotation in Unity order (`Quaternion.Euler(90,0,0) * Quaternion.Euler(xmlX,xmlY,xmlZ)`), then use the result's Euler angles. Nested XML transforms, offsets and non-centered pivots must first be resolved into the panel's center and orientation.

If a dimension exceeds the limit, choose a design size and pixel scale that preserve the physical dimensions. For example, 5000 × 200 XML pixels at scale 1 occupy 50 × 2 inches. A 2500 × 100 Visual UI design at 0.02 inches per pixel has that footprint. Halve child positions, sizes and font sizes as well to preserve the layout. For unequal or mirrored XML axes, reproduce the stretch or reflection in the artwork and child layout.

To resize the centered attachment, change its width or height and keep its position. To keep a child centered inside it, use a column stack with `style = {align = "center", justify = "center"}`. An absolutely positioned child uses its top-left corner, so recalculate `left = (parentWidth - childWidth) / 2` for horizontal centering in an unpadded parent.

## Document data and edits

An object's `getData()` includes its Visual UI. You can edit the table and pass it to `spawnObjectData()`, or use `JSON.encode()` and `spawnObjectJSON()`. Saved numbers become ordinary Lua numbers. Store long IDs as strings when every digit matters.

Images use direct HTTP(S) URLs in document image properties or row values. Documents may declare a portable `assets` image library. Named UI Assets belong to Legacy XML.

`setDocument` also accepts an ordinary Lua document table; like JSON it needs `format = "tts-ui"` and `version = 1` and keeps JSON spellings (for example `$theme.text`). `getDocument({runtime=true})` returns runtime edits; omit options for the saved design. Use `JSON.decode` to inspect either JSON result as a table.

`getProperties`/`setProperties` provide atomic bulk property workflows. Styles use `getStyle`/`setStyle` or their plural forms and an optional `{state="hovered",part="label"}` table. Style reads return authored strings/numbers or linked `{base,offset}` tables, with no client geometry or player-theme resolution. `getClasses`/`setClasses` switch ordered named styles. `getAssets`/`setAssets` manage the runtime image library; declarations do not preload or rewrite direct image URLs. `loading` reports this owner's local view and visible image work, not remote clients.

`getProperty` reads typed control properties. For player-facing text, pass an ordinary string or inline variants such as `{en}Draw{fr}Piocher`. Each player sees their language. A dropdown option such as `scout{en}Scout ahead{fr}Explorer` passes `scout` to Lua in every language. Object names, descriptions, scripted world labels and broadcasts accept the same text tags.

`setProperty` changes an unbound literal; `edit` applies an atomic batch of property, style, binding, event, placement, add, remove or move edits. Nil removes a local property/style and reveals the default/inherited value; it does not restore saved text. `edit({{op="restore",target="property",id="button",name="label"}})` restores one saved field. Restore takes no value, and can also target styles (with state/part), classes, events, bindings, assets, appearance or placement. `getAppearance`/`setAppearance` read/replace the document's complete local appearance map; nil removes it, and `{op="restore",target="appearance"}` restores it. `reset` restores the attached design and clears every seat's own values; list rows stay. Runtime edits preserve the saved document until `save()` makes the current design the saved one.
