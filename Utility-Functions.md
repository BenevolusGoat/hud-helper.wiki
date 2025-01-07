All the utility functions that you can optionally use for some additional rendering assistance

***

### HudHelper.GetHUDPosition(`integer` playerHUDIndex): Vector

Returns the base position of the HUD, automatically scaling with screen size and your game's HUDOffset option. This does not necessarily mean the corner of each screen, but the top left corner of each HUD. 

- `playerHUDIndex`: Must be an integer 1-4 to determine which corner of the HUD it should offset for. In numerical order, it's top left, top right, bottom left, bottom right

### HudHelper.GetResourcesOffset(`string` specificResource): Vector

Returns the offset created by the HUD's resources. You will need to position your elements manually, but this will return an additional offset created by by Tainted ???, Bethany, Tainted Bethany, Jacob & Esau, and the mere existence of Repentance plus.

- `specificResource`: Can be either "Bombs" or "Keys" (in retrospect it could just be a "useKeys" boolean but whatever). Using "Bombs", it will only return a microscopic offset that stays above all the other HUD elements. Using "Keys", it will not be affected by Bethany and Tainted Bethany's resources.

### HudHelper.GetExtraHUDOffset(`integer` playerHUDIndex): Vector

Returns the offset where extra HUD elements should start relative to HudHelper.GetHUDPosition

- `playerHUDIndex`: Must be an integer 1-4 to determine which corner of the HUD it should offset for. In numerical order, it's top left, top right, bottom left, bottom right.

### HudHelper.GetItemSpecificOffset(`CollectibleType` itemID): Vector

Returns an offset specific to certain items. As of right now, this only accounts for Jar of Flies. Otherwise, returns Vector(0, 0)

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

Used for rendering chargebars with ease, automatically handling animations exactly as a normal chargebar

- `HUDSprite`: The chargebar sprite to render. Must follow the exact same anm2 as a typical chargebar, or at least share the same animations, in order to work properly.
- `charge`: Determines which frame in the chargeup animation to set to relative to `maxCharge`.
- `maxCharge`: The maximum charge number to be used as reference for `charge`.
- `position`: Render position for the chargebar.