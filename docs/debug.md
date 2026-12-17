`Debug` is a static global class for debugging scripts in the Script window.

##Function Summary

Function Name | Description | Return | &nbsp;
-- | -- | -- | --
breakpoint() | Stops the scripts here, as a breakpoint would, while the Script window is open. | | [:i:](#breakpoint)

---

##Function Details

###breakpoint()

Stops the scripts at the call, as a breakpoint on its line would, so you can look around in the Script window's
Debug page and step on from there. It only stops them while the Script window is open, unless its **Debug.breakpoint()
behavior** setting says otherwise: Always also stops them while it's closed, opening it for the stop; Ignore never does. It does
nothing unless the **Execution mode** setting is Debug or Parity Check: in Default, the mode for normal play, it never stops them.

!!!example
    Stops when an object without a name is dropped, to see where it came from.
    ``` Lua
    function onObjectDrop(player_color, object)
        if object.getName() == "" then
            Debug.breakpoint()
        end
    end
    ```

---
