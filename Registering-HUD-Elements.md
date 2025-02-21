All of this library's functionality surrounds a single function for simple and flexible HUD rendering.

***

## Registering a HUD Element

To start rendering a HUD Element, after following the initial setup steps, you just need the RegisterHUDElement function.

### HudHelper.RegisterHUDelement(`HUDInfo` hudInfo, `HUDType` hudType)

HUDInfo uses the following params:

- Name `string`: The name of the HUD element.
- Priority `integer`: The priority of the HUD element. The lower the number, the higher the priority. Preferably, use the `HudHelper.Priority` enum.
- Condition `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout): boolean`: A function that returns true if the HUD element should be drawn.
- OnRender `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout, position: Vector)`: Runs for each player, if the condition is true.
- BypassGhostBaby `boolean?`: Optional. Default: `false`. Set to `true` to ignore if your player is a co-op baby and continue rendering.
- PreRenderCallback `boolean?`: Optional. Default: `false`. Set to `true` to specify your callback should on the PRE version of a render callback rather than POST.

Explaining some of the parameters seen in Condition and OnRender:
- `player`: The EntityPlayer this HUD is rendering for.
- `playerHUDIndex`: An integer 1-4 to determine which corner of the HUD it should offset for. In numerical order, it's top left, top right, bottom left, bottom right. However, it can also be 5, which is used specifically for P1's "Other Twin", typically Esau. For positioning purposes, they're treated as index 4.
- `hudLayout`: Uses the `HudHelper.HUDLayout` enum. Different layouts come with different positioning for various HUD elements.
- `position`: The render position for your specified HUD element.

## HUDTypes

Finally, HUDType. This is an enum (`HudHelper.HUDType`) that determines the category your HUD Element is meant for. OnRender and Condition's parameters and when your element renders may be different depending on the type.

### BASE
No extra parameters.

### ACTIVE
Has additional parameters to Condition and OnRender.
  - Condition `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout, slot: ActiveSlot): boolean`
  - OnRender `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout, position: Vector, alpha: float, scale: float, slot: ActiveSlot, chargebarPosition: Vector)`

### HEALTH
Has additional parameters to OnRender. NOTE: playerHUDIndex can return -1 as this is the only type that can run for strawmen.
  - OnRender `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout, position: Vector, maxColumns: integer, alpha: float, mainPlayer: EntityPlayer?)` (If the The Forgotten's inactive form is being passed in the `player` argument, `mainPlayer` returns the active form. `nil` otherwise)
### POCKET
Has additional parameters to OnRender:
  - OnRender `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout, position: Vector, alpha: float, scale: float)`
### EXTRA
Has two additional variables.
  - YPadding `integer | fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout): integer`: The height of the HUD element. This is used to calculate the padding between HUD elements.
  - XPadding `integer | table<integer, integer>` @An X offset to your HUD element. Can be a single number or a specific offset for each offset, index by player HUD index (1-4).
### ACTIVE_ID
Has an additional variables, additional parameters to OnRender, and adjustments to Name, Priority, and Condition
  - Name `nil`
  - Priority `nil`
  - ItemID CollectibleType
  - Condition (Optional) `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout): boolean`
  - OnRender `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout, position: Vector, alpha: number, scale: number, itemID: CollectibleType, slot: ActiveSlot?)`
### TRINKET_ID
Has an additional variables, additional parameters to OnRender, and adjustments to Name, Priority, and Condition
  - Name `nil`
  - Priority `nil`
  - ItemID TrinketType
  - Condition (Optional) `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout): boolean`
  - OnRender `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout, position: Vector, alpha: number, scale: number, itemID: TrinketType, slot: integer?)`
### CARD_ID
Has an additional variables, additional parameters to OnRender, and adjustments to Name, Priority, and Condition
  - Name `nil`
  - Priority `nil`
  - ItemID Card
  - Condition (Optional) `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout): boolean`
  - OnRender `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout, position: Vector, alpha: number, scale: number, itemID: Card)`
### PILL_ID
Has an additional variables, additional parameters to OnRender, and adjustments to Name, Priority, and Condition
  - Name `nil`
  - Priority `nil`
  - ItemID PillColor
  - Condition (Optional) `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout): boolean`
  - OnRender `fun(player: EntityPlayer, playerHUDIndex: integer, hudLayout: HUDLayout, position: Vector, alpha: number, scale: number, itemID: PillColor)`
  
```lua
HudHelper.HUDType = {
	BASE = 0,   		--Top left corner of each HUD
	ACTIVE = 1, 		--Renders on every active item
	HEALTH = 2, 		--Location of the first heart of each HUD
	POCKET = 3, 		--Renders on the primary pocket item slot of each HUD
	TRINKET = 4,		--Renders on every trinket
	EXTRA = 5,  		--For any miscellaneous HUD elements per-player. Renders below/above the player's health
	ACTIVE_ID = 6, 		--Like ACTIVE, but for specific collectible IDs instead of slots
	TRINKET_ID = 7, 	--Like TRINKET, but for specific trinket IDs instead of slots
	CARD_ID = 8, 		--Like POCKET, but for specific card IDs instead of slots
	PILL_ID = 9, 		--Like POCKET, but for specific pill IDs instead of slots
	NUM_TYPES = 10
}

HudHelper.Priority = {
	VANILLA = -1,
	HIGHEST = 0,
	HIGH = 10,
	NORMAL = 20,
	LOW = 30,
	LOWEST = 40,
	EID = 1000,
}

HudHelper.HUDLayout = {
	P1 = 1,
	P1_MAIN_TWIN = 2,
	P1_OTHER_TWIN = 3,
	COOP = 4,
	STRAWMAN_HEARTS = 5,
	TWIN_COOP = 6 --Rep+ exclusive
}
```

## Removing a HUD element 

Unregistration is as easy as registration. Simply use the following function:

### HudHelper.UnregisterHUDElement(HudHelper.UnregisterHUDElement(name, hudType)

Removes the specified HUD element from the list of other elements in its category and it will no longer be rendered.

- `name`: Name of the HUD element
- `hudType`: Type of the HUD element. Uses the `HudHelper.HUDType` enum.