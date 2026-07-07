All the utility functions that you can optionally use for some additional rendering assistance

***

### HudHelper.GetHUDPosition(`integer` playerHUDIndex): Vector

Returns the base position of the HUD, automatically scaling with screen size and your game's HUDOffset option. This does not necessarily mean the corner of each screen, but the top left corner of each HUD. 

- `playerHUDIndex`: Must be an integer 1-4 to determine which corner of the HUD it should offset for. In numerical order, it's top left, top right, bottom left, bottom right

### HudHelper.GetResourcesOffset(`string` specificResource): Vector

Returns the offset created by the HUD's resources. You will need to position your elements manually, but this will return an additional offset created by by Tainted ???, Bethany, Tainted Bethany, Jacob & Esau, and the mere existence of Repentance plus.

- `specificResource`: Can be either "Coins", "Bombs" or "Keys". Using "Bombs", it will only return a microscopic offset that stays above all the other HUD elements. Using "Keys", it will not be affected by Bethany and Tainted Bethany's resources.

### HudHelper.GetExtraHUDOffset(`integer` playerHUDIndex): Vector

Returns the offset where extra HUD elements should start relative to HudHelper.GetHUDPosition

- `playerHUDIndex`: Must be an integer 1-4 to determine which corner of the HUD it should offset for. In numerical order, it's top left, top right, bottom left, bottom right.

### HudHelper.GetItemSpecificOffset(`CollectibleType` itemID): Vector

Returns an offset specific to certain items. Otherwise, returns Vector(0, 0)

- `itemID`: The numberical collectible ID of the item.

### HudHelper.ShouldActiveBeDisplayed(`EntityPlayer` player, `CollectibleType` itemID, `ActiveSlot` slot): boolean

Returns whether or not the active item should be displayed under normal circumstances. This function is not forced onto active item rendering for the library, but is recommended to use for rendering any active item elements.

- `player`: The EntityPlayer to check against.
- `itemID`: The numerical collectible ID to check against.
- `slot`: The ActiveSlot that the `itemID` should belong in. Will have an additional check if you provide a pocket slot.

### HudHelper.GetActiveHUDOffset(`EntityPlayer` player, `integer` playerHUDIndex, `ActiveSlot` slot): Vector

Returns the offset where active items should start relative to HudHelper.GetHUDPosition

- `player`: The EntityPlayer to check against.
- `playerHUDIndex`: Must be an integer 1-4 to determine which corner of the HUD it should offset for. In numerical order, it's top left, top right, bottom left, bottom right.
- `slot`: The ActiveSlot to get the position for.

### HudHelper.GetExtraHUDPadding(`EntityPlayer` player, `string` | `HUDInfo` nameOrHUD): Vector

Returns the amount of X and Y coordinate padding that affects other HUD elements that render after it.

- `player`: The EntityPlayer to reference for determining adjustments to the Y padding
- `nameOrHUD`: Can be a string for the name of the HUD or the table that contains the HUD element's information to extract its padding variables

### HudHelper.GetHealthHUDOffset(`integer` playerHUDIndex): Vector

Returns the offset where health should start relative to HudHelper.GetHUDPosition

- `playerHUDIndex`: Must be an integer 1-4 to determine which corner of the HUD it should offset for. In numerical order, it's top left, top right, bottom left, bottom right.

### HudHelper.GetStrawmanHealthHUDOffset(`EntityPlayer` player): Vector

Returns the offset where health should start relative to the player's position. Meant for use with Strawmen-like players

- `player`: The EntityPlayer to reference for determining heart position.

### HudHelper.GetPocketHUDOffset(`EntityPlayer` player): Vector

Returns the offset where health should start relative to HudHelper.GetHUDPosition

- `player`: The EntityPlayer to determine pocket position. Used instead of playerHUDIndex as position can be offset differently if its a normal active or a regular pocket item, as well as in Repentance Plus to be offset by additional trinkets.

### HudHelper.RenderChargeBar(`Sprite` HUDSprite, `number` charge, `number` maxCharge, `Vector` position)

Render chargebars with ease, automatically handling animations exactly as a normal chargebar

- `HUDSprite`: The chargebar sprite to render. Must follow the exact same anm2 as a typical chargebar, or at least share the same animations, in order to work properly.
- `charge`: Determines which frame in the chargeup animation to set to relative to `maxCharge`.
- `maxCharge`: The maximum charge number to be used as reference for `charge`.
- `position`: Render position for the chargebar.

### HudHelper.RenderHUDElements(`HUDType` hudType, `boolean` isPreCallback, `EntityPlayer` player, `integer` playerHUDIndex, `HUDLayout` hudLayout, `Vector` position, `any` ...)

For other mods to manually trigger HUDHelper HUD elements of any HUDType

- `hudType`: The group type of HUD elements to trigger
- `isPreCallback`: Will check against each HUD element's PreRenderCallback variable to determine if the element should render (default to false)
- `player`: The EntityPlayer involved with the HUD Element
- `playerHUDIndex`: An integer 1-4 to determine which corner of the HUD it should offset for. In numerical order, it's top left, top right, bottom left, bottom right. -1 is also accepted for the specific case of Strawmen health. Use `HudHelper.Utils.GetHUDPlayerNumberIndex(player)` to automatically grab this number
- `hudLayout`: The unique layout of the player's HUD that's typically used to determine positioning beforehand. Use `HudHelper.Utils.GetHUDLayout(playerHUDIndex)` to automatically grab the correct HUDLayout
- `position`: Base render position for each HUD element
- `...`: Depending on the HUDType, you may need to pass additional arguments that correspond to that HUDType's `OnRender` function. For example, using `HUDType.ACTIVE` will require you follow `position` with `alpha, scale, slot)`

### HudHelper.RenderHUDIcon(`Sprite` sprite, `HUDIconType` iconType)

Render a sprite in the exact position of specific icons that are seen on the left-hand side of the screen

- `sprite`: The sprite to render. It's recommended to reference the anm2 of the icon you're rendering over 
- `iconType`: Uses the IconType enum, displayed below:
```
HudHelper.IconType = {
	COINS = 1,			--Coins counter
	BOMBS = 2,			--Bombs counter
	KEYS = 3,			--Keys counter
	DIFFICULTY_ICON = 5,		--Hard Mode, Greed, Greedier icons
	NO_ACHIEVEMENT_ICON = 6,	--Disabled achievements icon
	DESTINATION_ICON = 7,		--Challenge destination icon
	MISC_ICON = 8,			--Icon that awkwardly renders to the right of the previous icons
	STAT = 9			--Bottom of the stats, if the FoundHUD option is enabled
}
```

### HudHelper.RenderHUDItem(`string` spritePath, `Vector` pos, `number` scale, `number` alpha, `boolean?` isGolden, `boolean?` renderShadow, `boolean?` renderOutline)

A straight forward method of rendering an active item or trinket. A single sprite is used that constantly swaps its sprite if this function is used more than once. Used in tandem with the provided `hudhelper_hud_item.anm2` file. Without REPENTOGON, if using the `isGolden` boolean, will also require the `hudhelper_hud_golden_item.anm2` file

- `spritePath`: The full file path of the sprite to render. Must be 32x32. Remember all sprite paths start from the `resources` folder
- `pos`: Render position for the sprite
- `scale`: Scale of the sprite. 1 is full scale, 0.5 is half scale
- `alpha`: Alpha of the sprite. 1 is fully opaque, 0 is fully invisible
- `isGolden`: Optional. Puts a golden shine on the sprite
- `renderShadow`: Optional. Renders a 50% transparent, slightly offset shadow behind the original sprite
- `renderOutline`: Optional. Renders a white outline around the HUD sprite, intended for active items that have enough charge to be used.