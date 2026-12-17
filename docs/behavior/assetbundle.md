The AssetBundle behavior is present on Objects that were created from a
[custom AssetBundle](https://kb.tabletopsimulator.com/custom-content/custom-assetbundle/).
Its effect functions are also available through [Effects](effects.md), the shared behavior for AssetBundles and Custom Objects.

## Function Summary

Function Name | Description | Return | &nbsp;
-- | -- | -- | --
getLoopingEffectIndex() {: #getloopingeffectindex data-toc-label="" data-toc-child-of="function-details" } | Index of the currently looping effect. Indices start at 0; -1 means Off. | [<span class="ret int"></span>](../types.md)
getLoopingEffects() | Returns a Table with the keys "index" and "name" for each looping effect. | [<span class="ret tab"></span>](../types.md) | [:i:](#getloopingeffects)
getTriggerEffects() | Returns a Table with the keys "index" and "name" for each trigger effect. | [<span class="ret tab"></span>](../types.md) | [:i:](#gettriggereffects)
playLoopingEffect([<span class="tag int"></span>](../types.md) index) {: #playloopingeffect data-toc-label="playLoopingEffect(...)" data-toc-child-of="function-details" } | Starts playing a looping effect. Indices start at 0; -1 selects Off. | [<span class="ret boo"></span>](../types.md)
playTriggerEffect([<span class="tag int"></span>](../types.md) index) {: #playtriggereffect data-toc-label="playTriggerEffect(...)" data-toc-child-of="function-details" } | Starts playing a trigger effect. Indexes starts at 0. | [<span class="ret boo"></span>](../types.md)
stopLoopingEffect() | Selects Off and cancels the current trigger. | [<span class="ret boo"></span>](../types.md)
stopTriggerEffect() | Stops the current trigger and restores the selected looping effect. | [<span class="ret boo"></span>](../types.md)

---

## Function Details {: data-toc-sort }

### getLoopingEffects()

[<span class="ret tab"></span>](../types.md) Returns a Table with the keys "index" and "name" for each looping effect.

``` Lua
-- Example usage
effectTable = self.AssetBundle.getLoopingEffects()
```
``` Lua
-- Example returned table
{
	{index=0, name="Effect Name 1"},
	{index=1, name="Effect Name 2"},
}
```

---

### getTriggerEffects()

[<span class="ret tab"></span>](../types.md) Returns a Table with the keys "index" and "name" for each trigger effect.

``` Lua
-- Example usage
effectTable = self.AssetBundle.getTriggerEffects()
```
``` Lua
-- Example returned table
{
	{index=0, name="Effect Name 1"},
	{index=1, name="Effect Name 2"},
}
```
