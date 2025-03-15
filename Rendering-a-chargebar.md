HudHelper provides a utility function that draws a chargebar on screen while taking care of its animations. The function is made with the game's default chargebar in mind, however it will also work with a custom one as long as its .anm2 is structured the same.

***

### HudHelper.RenderChargeBar(`Sprite` HUDSprite, `number` charge, `number` maxCharge, `Vector` position)

- `HUDSprite`: The chargebar sprite to render. You should load one and only one Sprite for every chargebar (i.e. do not use same Sprite object for different chargebars, and avoid creating a new Sprite object for a chargebar every frame).
- `charge`: The current charge level.
- `maxCharge`: The maximum possible charge level.
- `position`: Render position for the chargebar.

Below is a code example that implements a basic charging mechanic and chargebar rendering:

```lua
local MAX_CHARGE = 60 -- At 60 player updates per second, it takes 1 second to fully charge
local CHARGEBAR_POSITION_OFFSET = Vector(0, 10) -- Offset from player position

---@param player EntityPlayer
function MyMod:PostPlayerUpdate(player)
    local pData = player:GetData()
    local charge = pData.MyMod_Charge or 0
    if player:GetAimDirection():Length() > 0.01 then
        charge = math.min(charge + 1, MAX_CHARGE)
    else
        -- Do something when fully charged
        if charge >= MAX_CHARGE then
            player:SetColor(Color(1, 0, 0), 15, 100, true, false)
        end
        charge = 0
    end
    pData.MyMod_Charge = charge
end
MyMod:AddCallback(ModCallbacks.MC_POST_PLAYER_UPDATE, MyMod.PostPlayerUpdate)

---@param player EntityPlayer
---@param offset Vector
function MyMod:PostPlayerRender(player, offset)
    local pData = player:GetData()
    local charge = pData.MyMod_Charge
        
        -- don't want to render chargebar if not charging
    if not charge or charge == 0 then
        return
    end

        -- initialize a chargebar sprite if we haven't yet
    if not pData.MyMod_ChargeBar then
        pData.MyMod_ChargeBar = Sprite()
        pData.MyMod_ChargeBar:Load("gfx/chargebar.anm2", true)
    end

    local renderPos = Isaac.WorldToRenderPosition(player.Position) + offset + CHARGEBAR_POSITION_OFFSET
    HudHelper.RenderChargeBar(pData.MyMod_ChargeBar, charge, MAX_CHARGE, renderPos)
end
MyMod:AddCallback(ModCallbacks.MC_POST_PLAYER_RENDER, MyMod.PostPlayerRender)
```