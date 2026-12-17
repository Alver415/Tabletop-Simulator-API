The Effects behavior is available as `object.Effects` on Custom AssetBundles and Custom Objects.
It uses the same named effects as the object's context menu. Indices start at 0; -1 selects Off.
A selected loop survives saves and late joins. Trigger effects are temporary and are not replayed for late joiners.
Custom Object authors configure groups in the Custom Object editor; AssetBundle authors configure TTSAssetBundleEffects in Unity.
Playback uses contextual-action permissions. Authoring a Custom Object definition still requires administrator authority.
The legacy `object.AssetBundle` behavior remains supported for AssetBundles and uses the same controls.

## Function Summary

Function Name | Description | Return | &nbsp;
-- | -- | -- | --
getLoopingEffectIndex() | Returns the selected looping effect's zero-based index, or -1 for Off. Trigger playback does not change this selection. | [<span class="ret int"></span>](../types.md)
getLoopingEffects() | Returns the looping effects as a list of tables containing zero-based index and name. Returns nil when empty. | [<span class="ret tab"></span>](../types.md) | [:i:](#getloopingeffects)
getTriggerEffects() | Returns the trigger effects as a list of tables containing zero-based index and name. Returns nil when empty. | [<span class="ret tab"></span>](../types.md) | [:i:](#gettriggereffects)
playLoopingEffect([<span class="tag int"></span>](../types.md) index) | Starts a looping effect. Indices start at 0; -1 selects Off. Available on AssetBundles and Assemblies. An AssetBundle that is still loading keeps the selection and applies it once loaded. | [<span class="ret boo"></span>](../types.md)
playTriggerEffect([<span class="tag int"></span>](../types.md) index) | Starts a trigger effect. Indices start at 0. A new trigger replaces the previous trigger. | [<span class="ret boo"></span>](../types.md)
stopLoopingEffect() | Selects Off and cancels the current trigger. | [<span class="ret boo"></span>](../types.md)
stopTriggerEffect() | Stops the current trigger and restores the selected looping effect. | [<span class="ret boo"></span>](../types.md)

## Function Details

### getLoopingEffects()
[<span class="ret tab"></span>](../types.md) Returns the looping effects as a list of tables containing zero-based index and name. Returns nil when empty.

```lua
local effects = self.Effects.getLoopingEffects()
-- Example: { {index = 0, name = 'Idle'}, {index = 1, name = 'Burning'} }
```
### getTriggerEffects()
[<span class="ret tab"></span>](../types.md) Returns the trigger effects as a list of tables containing zero-based index and name. Returns nil when empty.

```lua
local effects = self.Effects.getTriggerEffects()
-- Example: { {index = 0, name = 'Attack'} }
```