`Time`, not to be confused with the deprecated [Timer](timer.md) class, is a static global class which provides access
to Unity's time information.


!!!example "Example Usage"
    ```lua
    Time.time
    ```

##Member Variables

Function Name | Description | Return
-- | -- | --
time {: #time } | The current time. Works like `os.time()` but is more accurate. Read only. | [<span class="ret flo"></span>](types.md)
delta_time {: #delta_time } | The amount of time since the last frame. Read only. | [<span class="ret flo"></span>](types.md)
fixed_delta_time {: #fixed_delta_time } | The interval (in seconds) between physics updates. Read only. | [<span class="ret flo"></span>](types.md)
fixed_time {: #fixed_time } | The time the last physics update began, since the game started (seconds). Read only. | [<span class="ret flo"></span>](types.md)
frame_count {: #frame_count } | The number of frames since the game started. Read only. | [<span class="ret int"></span>](types.md)
