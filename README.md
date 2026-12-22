-- language: Lua, file: robrush_smith.lua, target: Roblox (ROB Rush)
-- complete single file. paste into executor as-is, or host raw and:
--   loadstring(game:HttpGet("https://your.host/robrush_smith.lua"))()
-- no CoreGui, no bit32, no task-only APIs. compatible with Synapse/Delta/Fluxus/Solara/AWP.

local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace        = game:GetService("Workspace")
local Lighting         = game:GetService("Lighting")
local TweenService     = game:GetService("TweenService")
local Debris           = game:GetService("Debris")

local LocalPlayer = Players.LocalPlayer
local Camera      = Workspace.CurrentCamera
local PlayerGui   = LocalPlayer:WaitForChild("PlayerGui")

----------------------------------------------------------------------
-- KEY  —  change this line to whatever key you want
----------------------------------------------------------------------
local YOUR_KEY = "smith"

----------------------------------------------------------------------
-- CONFIG
----------------------------------------------------------------------
local cfg = {
    aimbot       = false,
    aim_key      = Enum.KeyCode.E,
    aim_fov      = 120,
    aim_smooth   = 0.25,
    aim_part     = "Head",
    aim_team     = false,
    aim_wall     = false,
    aim_prediction = 0.15,

    esp          = false,
    esp_name     = true,
    esp_health   = true,
    esp_dist     = true,
    esp_team_color = true,

    loot_esp     = false,
    loot_dist    = 250,
    loot_names   = { "Safe", "Cash", "Loot", "Jewel", "Bag", "Register", "Crate", "Vault" },

    car_mods     = false,
    car_speed    = 300,
    car_torque   = 1200,
    car_float    = false,

    fov          = 90,
    aspect_x     = 1.0,
    aspect_y     = 1.0,

    no_clip      = false,
    spinbot      = false,
    spin_speed   = 30,
    speed_hack   = false,
    speed_val    = 60,
    jump_hack    = false,
    jump_val     = 80,
    inf_jump     = false,
    full_bright  = false,
}

----------------------------------------------------------------------
-- HELPERS
----------------------------------------------------------------------
local function alive(plr)
    local ch = plr.Character
    if not ch then return false end
    local hum = ch:FindFirstChildOfClass("Humanoid")
    return hum and hum.Health > 0
end

local function part_of(plr, name)
    local ch = plr.Character
    if not ch then return nil end
    return ch:FindFirstChild(name) or ch:FindFirstChild("HumanoidRootPart")
end

local function screen_pos(world)
    local sp, on = Camera:WorldToViewportPoint(world)
    if not on then return nil end
    return Vector2.new(sp.X, sp.Y), sp.Z
end

local function center()
    return Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
end

local function raycast_clear(from, to)
    local p = RaycastParams.new()
    p.FilterType = Enum.RaycastFilterType.Exclude
    p.FilterDescendantsInstances = { LocalPlayer.Character, Camera }
    return Workspace:Raycast(from, to - from, p) == nil
end

----------------------------------------------------------------------
-- UI STYLES
----------------------------------------------------------------------
local ACCENT     = Color3.fromRGB(120, 200, 255)
local ACCENT_DIM = Color3.fromRGB(60, 120, 160)
local BG         = Color3.fromRGB(18, 20, 24)
local BG_ALT     = Color3.fromRGB(26, 29, 34)
local FG         = Color3.fromRGB(235, 238, 242)
local FG_DIM     = Color3.fromRGB(150, 158, 170)
local GREEN      = Color3.fromRGB(90, 220, 130)

local FONT   = Enum.Font.Gotham
local FONT_M = Enum.Font.GothamMedium
local FONT_B = Enum.Font.GothamBold

----------------------------------------------------------------------
-- KEY SCREEN
----------------------------------------------------------------------
local keyScreen = Instance.new("ScreenGui")
keyScreen.Name = "smith_key"
keyScreen.ResetOnSpawn = false
keyScreen.IgnoreGuiInset = true
keyScreen.DisplayOrder = 1001
keyScreen.Parent = PlayerGui

local kFrame = Instance.new("Frame")
kFrame.Size = UDim2.new(0, 360, 0, 220)
kFrame.Position = UDim2.new(0.5, -180, 0.5, -110)
kFrame.BackgroundColor3 = BG
kFrame.BorderSizePixel = 0
kFrame.Parent = keyScreen
Instance.new("UICorner", kFrame).CornerRadius = UDim.new(0, 10)
local kStroke = Instance.new("UIStroke", kFrame)
kStroke.Color = ACCENT_DIM
kStroke.Thickness = 1

local kTitle = Instance.new("TextLabel")
kTitle.Size = UDim2.new(1, 0, 0, 40)
kTitle.Position = UDim2.new(0, 0, 0, 14)
kTitle.BackgroundTransparency = 1
kTitle.Text = "SMITH"
kTitle.Font = FONT_B
kTitle.TextSize = 22
kTitle.TextColor3 = FG
kTitle.Parent = kFrame

local kSub = Instance.new("TextLabel")
kSub.Size = UDim2.new(1, 0, 0, 18)
kSub.Position = UDim2.new(0, 0, 0, 46)
kSub.BackgroundTransparency = 1
kSub.Text = "key"
kSub.Font = FONT
kSub.TextSize = 12
kSub.TextColor3 = FG_DIM
kSub.Parent = kFrame

local kBox = Instance.new("TextBox")
kBox.Size = UDim2.new(1, -48, 0, 40)
kBox.Position = UDim2.new(0, 24, 0, 76)
kBox.BackgroundColor3 = BG_ALT
kBox.BorderSizePixel = 0
kBox.Font = FONT_M
kBox.TextSize = 14
kBox.TextColor3 = FG
kBox.PlaceholderText = "enter key"
kBox.PlaceholderColor3 = FG_DIM
kBox.Text = ""
kBox.ClearTextOnFocus = false
kBox.Parent = kFrame
Instance.new("UICorner", kBox).CornerRadius = UDim.new(0, 6)

local kBtn = Instance.new("TextButton")
kBtn.Size = UDim2.new(1, -48, 0, 40)
kBtn.Position = UDim2.new(0, 24, 0, 128)
kBtn.BackgroundColor3 = ACCENT_DIM
kBtn.BorderSizePixel = 0
kBtn.Font = FONT_B
kBtn.TextSize = 14
kBtn.TextColor3 = FG
kBtn.Text = "UNLOCK"
kBtn.Parent = kFrame
Instance.new("UICorner", kBtn).CornerRadius = UDim.new(0, 6)

local kStatus = Instance.new("TextLabel")
kStatus.Size = UDim2.new(1, 0, 0, 18)
kStatus.Position = UDim2.new(0, 0, 0, 180)
kStatus.BackgroundTransparency = 1
kStatus.Text = ""
kStatus.Font = FONT
kStatus.TextSize = 12
kStatus.TextColor3 = FG_DIM
kStatus.Parent = kFrame

----------------------------------------------------------------------
-- BOOT FUNCTION (defined before key connect uses it)
----------------------------------------------------------------------
local function boot()
    ------------------------------------------------------------------
    -- ESP
    ------------------------------------------------------------------
    local espGui = Instance.new("ScreenGui")
    espGui.Name = "smith_esp"
    espGui.ResetOnSpawn = false
    espGui.IgnoreGuiInset = true
    espGui.DisplayOrder = 999
    espGui.Parent = PlayerGui

    local boxes = {}

    local function make_box()
        local f = Instance.new("Frame")
        f.BackgroundTransparency = 1
        f.BorderSizePixel = 0
        f.Visible = false
        f.Parent = espGui

        local function corner(pos)
            local c = Instance.new("Frame")
            c.BackgroundColor3 = ACCENT
            c.BorderSizePixel = 0
            c.Size = UDim2.new(0, 1, 0, 1)
            c.Position = pos
            c.Parent = f
            c.Name = "c"
            return c
        end
        corner(UDim2.new(0, 0, 0, 0))
        corner(UDim2.new(1, -1, 0, 0))
        corner(UDim2.new(0, 0, 1, -1))
        corner(UDim2.new(1, -1, 1, -1))

        local name = Instance.new("TextLabel")
        name.BackgroundTransparency = 1
        name.TextColor3 = FG
        name.Font = FONT_M
        name.TextSize = 13
        name.TextStrokeTransparency = 0.4
        name.Size = UDim2.new(1, 0, 0, 16)
        name.Position = UDim2.new(0, 0, -1, 2)
        name.Text = ""
        name.Parent = f

        local hpbg = Instance.new("Frame")
        hpbg.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
        hpbg.BorderSizePixel = 0
        hpbg.Size = UDim2.new(0, 4, 1, 0)
        hpbg.Position = UDim2.new(-1, -6, 0, 0)
        hpbg.Parent = f

        local hp = Instance.new("Frame")
        hp.BackgroundColor3 = GREEN
        hp.BorderSizePixel = 0
        hp.Size = UDim2.new(1, 0, 1, 0)
        hp.Position = UDim2.new(0, 0, 1, 0)
        hp.AnchorPoint = Vector2.new(0, 1)
        hp.Parent = hpbg

        local dist = Instance.new("TextLabel")
        dist.BackgroundTransparency = 1
        dist.TextColor3 = ACCENT
        dist.Font = FONT
        dist.TextSize = 11
        dist.TextStrokeTransparency = 0.4
        dist.Size = UDim2.new(1, 0, 0, 14)
        dist.Position = UDim2.new(0, 0, 1, 3)
        dist.Text = ""
        dist.Parent = f

        return { frame = f, name = name, hp = hp, dist = dist }
    end

    local function update_esp()
        if not cfg.esp then
            for _, b in pairs(boxes) do b.frame.Visible = false end
            return
        end
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr == LocalPlayer or not alive(plr) then
                if boxes[plr] then boxes[plr].frame.Visible = false end
            else
                local hrp = part_of(plr, "HumanoidRootPart")
                local head = part_of(plr, "Head")
                local top_w = head and (head.Position + Vector3.new(0, 0.6, 0)) or (hrp and hrp.Position + Vector3.new(0, 2.5, 0))
                local bot_w = hrp and hrp.Position - Vector3.new(0, 3, 0)
                local top_s = top_w and screen_pos(top_w)
                local bot_s = bot_w and screen_pos(bot_w)
                if hrp and top_s and bot_s then
                    local h = math.abs(bot_s.Y - top_s.Y)
                    if h >= 4 then
                        local w = h * 0.62
                        boxes[plr] = boxes[plr] or make_box()
                        local b = boxes[plr]
                        b.frame.Visible = true
                        b.frame.Size = UDim2.new(0, w, 0, h)
                        b.frame.Position = UDim2.new(0, top_s.X - w / 2, 0, top_s.Y)
                        if cfg.esp_team_color then
                            local col = (plr.Team == LocalPlayer.Team) and Color3.fromRGB(120, 200, 255) or Color3.fromRGB(255, 120, 120)
                            for _, c in ipairs(b.frame:GetChildren()) do
                                if c.Name == "c" then c.BackgroundColor3 = col end
                            end
                        end
                        b.name.Text = cfg.esp_name and plr.DisplayName or ""
                        b.dist.Text = cfg.esp_dist and string.format("%d m", math.floor((hrp.Position - Camera.CFrame.Position).Magnitude)) or ""
                        local hum = plr.Character:FindFirstChildOfClass("Humanoid")
                        if hum and cfg.esp_health then
                            local ratio = math.clamp(hum.Health / hum.MaxHealth, 0, 1)
                            b.hp.Size = UDim2.new(1, 0, ratio, 0)
                            b.hp.BackgroundColor3 = Color3.fromRGB(255 * (1 - ratio), 200 * ratio, 60)
                        end
                    else
                        if boxes[plr] then boxes[plr].frame.Visible = false end
                    end
                else
                    if boxes[plr] then boxes[plr].frame.Visible = false end
                end
            end
        end
    end

    ------------------------------------------------------------------
    -- LOOT ESP
    ------------------------------------------------------------------
    local lootGui = Instance.new("ScreenGui")
    lootGui.Name = "smith_loot"
    lootGui.ResetOnSpawn = false
    lootGui.DisplayOrder = 998
    lootGui.Parent = PlayerGui

    local loot_labels = {}

    local function is_loot(n)
        local low = n:lower()
        for _, k in ipairs(cfg.loot_names) do
            if low:find(k:lower()) then return true end
        end
        return false
    end

    local function update_loot()
        if not cfg.loot_esp then
            for _, l in pairs(loot_labels) do l.Visible = false end
            return
        end
        local cam_pos = Camera.CFrame.Position
        local seen = {}
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj:IsA("BasePart") and is_loot(obj.Name) then
                local d = (obj.Position - cam_pos).Magnitude
                if d <= cfg.loot_dist then
                    local sp, on = screen_pos(obj.Position)
                    if on and sp then
                        local lbl = loot_labels[obj]
                        if not lbl then
                            lbl = Instance.new("TextLabel")
                            lbl.BackgroundTransparency = 1
                            lbl.TextColor3 = Color3.fromRGB(255, 200, 90)
                            lbl.Font = FONT
                            lbl.TextSize = 12
                            lbl.TextStrokeTransparency = 0.3
                            lbl.Size = UDim2.new(0, 220, 0, 14)
                            lbl.TextXAlignment = Enum.TextXAlignment.Center
                            lbl.Parent = lootGui
                            loot_labels[obj] = lbl
                        end
                        lbl.Visible = true
                        lbl.Position = UDim2.new(0, sp.X - 110, 0, sp.Y - 7)
                        lbl.Text = string.format("%s  ·  %dm", obj.Name, math.floor(d))
                        seen[obj] = true
                    end
                end
            end
        end
        for obj, lbl in pairs(loot_labels) do
            if not seen[obj] or not obj.Parent then
                lbl.Visible = false
                if not obj.Parent then lbl:Destroy(); loot_labels[obj] = nil end
            end
        end
    end

    ------------------------------------------------------------------
    -- AIMBOT
    ------------------------------------------------------------------
    local function target_for_aim()
        local c = center()
        local best, best_d = nil, math.huge
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer and alive(plr) then
                if not (cfg.aim_team and plr.Team == LocalPlayer.Team) then
                    local part = part_of(plr, cfg.aim_part)
                    if part then
                        local pred = part.Position
                        if cfg.aim_prediction > 0 and part.AssemblyLinearVelocity then
                            pred = pred + part.AssemblyLinearVelocity * cfg.aim_prediction
                        end
                        local sp = screen_pos(pred)
                        if sp then
                            local px = (sp - c).Magnitude
                            if px <= cfg.aim_fov then
                                if not cfg.aim_wall or raycast_clear(Camera.CFrame.Position, part.Position) then
                                    if px < best_d then
                                        best_d = px
                                        best = { aim_at = pred }
                                    end
                                end
                            end
                        end
                    end
                end
            end
        end
        return best
    end

    local function run_aim()
        if not cfg.aimbot then return end
        if not UserInputService:IsKeyDown(cfg.aim_key) then return end
        local t = target_for_aim()
        if not t then return end
        local goal = CFrame.new(Camera.CFrame.Position, t.aim_at)
        Camera.CFrame = Camera.CFrame:Lerp(goal, cfg.aim_smooth)
    end

    ------------------------------------------------------------------
    -- SPINBOT
    ------------------------------------------------------------------
    local function run_spin()
        if not cfg.spinbot then return end
        local ch = LocalPlayer.Character
        local hrp = ch and ch:FindFirstChild("HumanoidRootPart")
        if not hrp then return end
        local ang = (tick() * cfg.spin_speed) % (math.pi * 2)
        local look = Vector3.new(math.cos(ang), 0, math.sin(ang))
        hrp.CFrame = CFrame.new(hrp.Position, hrp.Position + look)
    end

    ------------------------------------------------------------------
    -- CAR / CHAR
    ------------------------------------------------------------------
    local function apply_car()
        local ch = LocalPlayer.Character
        local hum = ch and ch:FindFirstChildOfClass("Humanoid")
        local seat = hum and hum.SeatPart
        local car = seat and seat.Parent
        if not car then return end
        if cfg.car_mods then
            for _, d in ipairs(car:GetDescendants()) do
                if d:IsA("VehicleSeat") then
                    pcall(function()
                        d.MaxSpeed = cfg.car_speed
                        d.MaxTorque = cfg.car_torque
                    end)
                end
            end
        end
        if cfg.car_float and car.PrimaryPart then
            car.PrimaryPart.CustomPhysicalProperties = PhysicalProperties.new(0.01, 0.01, 0.01, 0, 0)
        end
    end

    local function apply_char()
        local ch = LocalPlayer.Character
        local hum = ch and ch:FindFirstChildOfClass("Humanoid")
        if not hum then return end
        if cfg.speed_hack then hum.WalkSpeed = cfg.speed_val end
        if cfg.jump_hack then
            hum.UseJumpPower = true
            hum.JumpPower = cfg.jump_val
        end
        if cfg.inf_jump then
            local st = hum:GetState()
            if st == Enum.HumanoidStateType.Freefall or st == Enum.HumanoidStateType.Landed then
                hum:ChangeState(Enum.HumanoidStateType.Jumping)
            end
        end
        if cfg.no_clip then
            for _, p in ipairs(ch:GetDescendants()) do
                if p:IsA("BasePart") then p.CanCollide = false end
            end
        end
    end

    ------------------------------------------------------------------
    -- CAMERA  (fixed aspect stretch)
    ------------------------------------------------------------------
    local function apply_camera()
        Camera.FieldOfView = cfg.fov
        if cfg.aspect_x ~= 1 or cfg.aspect_y ~= 1 then
            local cf = Camera.CFrame
            local pos = cf.Position
            local look = cf.LookVector
            local right = cf.RightVector
            local up = cf.UpVector
            -- scale the right/up axes to fake a stretched render
            local scaled_right = right * cfg.aspect_x
            local scaled_up    = up * cfg.aspect_y
            -- re-orthonormalize the look vector against the scaled axes
            local new_look = scaled_right:Cross(scaled_up).Unit
            Camera.CFrame = CFrame.fromMatrix(pos, scaled_right.Unit, scaled_up.Unit, new_look)
        end
    end

    local function apply_fullbright()
        if not cfg.full_bright then return end
        Lighting.Brightness = 2
        Lighting.ClockTime = 14
        Lighting.FogEnd = 100000
        Lighting.GlobalShadows = false
    end

    ------------------------------------------------------------------
    -- LOOP
    ------------------------------------------------------------------
    RunService.RenderStepped:Connect(function()
        pcall(apply_camera)
        pcall(apply_fullbright)
        pcall(update_esp)
        pcall(update_loot)
        pcall(run_aim)
        pcall(run_spin)
        pcall(apply_car)
        pcall(apply_char)
    end)

    LocalPlayer.CharacterAdded:Connect(function()
        wait(0.8)
        pcall(apply_char)
    end)

    ------------------------------------------------------------------
    -- MAIN UI
    ------------------------------------------------------------------
    local ui = Instance.new("ScreenGui")
    ui.Name = "smith_ui"
    ui.ResetOnSpawn = false
    ui.IgnoreGuiInset = true
    ui.DisplayOrder = 1000
    ui.Parent = PlayerGui

    local main = Instance.new("Frame")
    main.Size = UDim2.new(0, 300, 0, 480)
    main.Position = UDim2.new(0, 40, 0, 60)
    main.BackgroundColor3 = BG
    main.BorderSizePixel = 0
    main.Active = true
    main.Parent = ui
    Instance.new("UICorner", main).CornerRadius = UDim.new(0, 12)
    local ms = Instance.new("UIStroke", main)
    ms.Color = ACCENT_DIM
    ms.Thickness = 1

    local header = Instance.new("Frame")
    header.Size = UDim2.new(1, 0, 0, 44)
    header.BackgroundTransparency = 1
    header.Parent = main

    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, -40, 1, 0)
    title.Position = UDim2.new(0, 16, 0, 0)
    title.BackgroundTransparency = 1
    title.Text = "SMITH  ·  ROB Rush"
    title.Font = FONT_B
    title.TextSize = 15
    title.TextColor3 = FG
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Parent = header

    local minBtn = Instance.new("TextButton")
    minBtn.Size = UDim2.new(0, 26, 0, 26)
    minBtn.Position = UDim2.new(1, -34, 0, 9)
    minBtn.BackgroundColor3 = BG_ALT
    minBtn.BorderSizePixel = 0
    minBtn.Text = "-"
    minBtn.Font = FONT_M
    minBtn.TextSize = 14
    minBtn.TextColor3 = FG_DIM
    minBtn.Parent = header
    Instance.new("UICorner", minBtn).CornerRadius = UDim.new(0, 6)
    local minimized = false
    minBtn.MouseButton1Click:Connect(function()
        minimized = not minimized
        main.Size = minimized and UDim2.new(0, 300, 0, 44) or UDim2.new(0, 300, 0, 480)
        minBtn.Text = minimized and "+" or "-"
    end)

    local body = Instance.new("ScrollingFrame")
    body.Size = UDim2.new(1, 0, 1, -52)
    body.Position = UDim2.new(0, 0, 0, 48)
    body.BackgroundTransparency = 1
    body.BorderSizePixel = 0
    body.ScrollBarThickness = 0
    body.CanvasSize = UDim2.new(0, 0, 0, 0)
    body.AutomaticCanvasSize = Enum.AutomaticSize.Y
    body.Parent = main

    local layout = Instance.new("UIListLayout")
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Padding = UDim.new(0, 6)
    layout.Parent = body

    local pad = Instance.new("UIPadding")
    pad.PaddingLeft = UDim.new(0, 14)
    pad.PaddingRight = UDim.new(0, 14)
    pad.PaddingTop = UDim.new(0, 4)
    pad.PaddingBottom = UDim.new(0, 10)
    pad.Parent = body

    local function section(text)
        local s = Instance.new("TextLabel")
        s.Size = UDim2.new(1, 0, 0, 18)
        s.BackgroundTransparency = 1
        s.Text = string.upper(text)
        s.Font = FONT_M
        s.TextSize = 11
        s.TextColor3 = ACCENT
        s.TextXAlignment = Enum.TextXAlignment.Left
        s.Parent = body
    end

    local function toggle_row(text, key)
        local row = Instance.new("Frame")
        row.Size = UDim2.new(1, 0, 0, 30)
        row.BackgroundColor3 = BG_ALT
        row.BorderSizePixel = 0
        row.Parent = body
        Instance.new("UICorner", row).CornerRadius = UDim.new(0, 6)

        local l = Instance.new("TextLabel")
        l.Size = UDim2.new(1, -60, 1, 0)
        l.Position = UDim2.new(0, 12, 0, 0)
        l.BackgroundTransparency = 1
        l.Text = text
        l.Font = FONT_M
        l.TextSize = 13
        l.TextColor3 = FG
        l.TextXAlignment = Enum.TextXAlignment.Left
        l.Parent = row

        local pill = Instance.new("Frame")
        pill.Size = UDim2.new(0, 34, 0, 16)
        pill.Position = UDim2.new(1, -46, 0.5, -8)
        pill.BackgroundColor3 = Color3.fromRGB(45, 48, 54)
        pill.BorderSizePixel = 0
        pill.Parent = row
        Instance.new("UICorner", pill).CornerRadius = UDim.new(1, 0)

        local knob = Instance.new("Frame")
        knob.Size = UDim2.new(0, 12, 0, 12)
        knob.Position = UDim2.new(0, 2, 0.5, -6)
        knob.BackgroundColor3 = FG
        knob.BorderSizePixel = 0
        knob.Parent = pill
        Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

        local function reflect()
            local on = cfg[key]
            TweenService:Create(pill, TweenInfo.new(0.12), {
                BackgroundColor3 = on and ACCENT_DIM or Color3.fromRGB(45, 48, 54)
            }):Play()
            TweenService:Create(knob, TweenInfo.new(0.12), {
                Position = on and UDim2.new(1, -14, 0.5, -6) or UDim2.new(0, 2, 0.5, -6)
            }):Play()
        end
        reflect()

        row.InputBegan:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
                cfg[key] = not cfg[key]
                reflect()
            end
        end)
    end

    local function slider_row(text, key, min, max, fmt)
        fmt = fmt or "%.0f"
        local row = Instance.new("Frame")
        row.Size = UDim2.new(1, 0, 0, 40)
        row.BackgroundColor3 = BG_ALT
        row.BorderSizePixel = 0
        row.Parent = body
        Instance.new("UICorner", row).CornerRadius = UDim.new(0, 6)

        local l = Instance.new("TextLabel")
        l.Size = UDim2.new(1, -80, 0, 16)
        l.Position = UDim2.new(0, 12, 0, 4)
        l.BackgroundTransparency = 1
        l.Text = text
        l.Font = FONT_M
        l.TextSize = 13
        l.TextColor3 = FG
        l.TextXAlignment = Enum.TextXAlignment.Left
        l.Parent = row

        local val = Instance.new("TextLabel")
        val.Size = UDim2.new(0, 70, 0, 16)
        val.Position = UDim2.new(1, -82, 0, 4)
        val.BackgroundTransparency = 1
        val.Text = string.format(fmt, cfg[key])
        val.Font = FONT_M
        val.TextSize = 12
        val.TextColor3 = ACCENT
        val.TextXAlignment = Enum.TextXAlignment.Right
        val.Parent = row

        local bar = Instance.new("Frame")
        bar.Size = UDim2.new(1, -24, 0, 6)
        bar.Position = UDim2.new(0, 12, 0, 26)
        bar.BackgroundColor3 = Color3.fromRGB(45, 48, 54)
        bar.BorderSizePixel = 0
        bar.Parent = row
        Instance.new("UICorner", bar).CornerRadius = UDim.new(1, 0)

        local fill = Instance.new("Frame")
        fill.Size = UDim2.new((cfg[key] - min) / (max - min), 0, 1, 0)
        fill.BackgroundColor3 = ACCENT
        fill.BorderSizePixel = 0
        fill.Parent = bar
        Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)

        local dragging = false
        bar.InputBegan:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
                dragging = true
            end
        end)
        UserInputService.InputEnded:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
                dragging = false
            end
        end)
        UserInputService.InputChanged:Connect(function(i)
            if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
                local mouse = UserInputService:GetMouseLocation()
                local rel = math.clamp((mouse.X - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
                fill.Size = UDim2.new(rel, 0, 1, 0)
                local v = min + (max - min) * rel
                cfg[key] = v
                val.Text = string.format(fmt, v)
            end
        end)
    end

    section("aim")
    toggle_row("aimbot", "aimbot")
    slider_row("fov radius", "aim_fov", 10, 400)
    slider_row("smooth", "aim_smooth", 0.01, 1, "%.2f")
    toggle_row("team check", "aim_team")
    toggle_row("wall check", "aim_wall")
    slider_row("prediction", "aim_prediction", 0, 0.5, "%.2f")

    section("visuals")
    toggle_row("esp", "esp")
    toggle_row("esp name", "esp_name")
    toggle_row("esp health", "esp_health")
    toggle_row("esp distance", "esp_dist")
    toggle_row("team color", "esp_team_color")
    toggle_row("loot esp", "loot_esp")
    slider_row("loot range", "loot_dist", 50, 800)

    section("camera")
    slider_row("fov", "fov", 60, 130)
    slider_row("aspect x", "aspect_x", 0.5, 2.0, "%.2f")
    slider_row("aspect y", "aspect_y", 0.5, 2.0, "%.2f")
    toggle_row("full bright", "full_bright")

    section("movement")
    toggle_row("speed hack", "speed_hack")
    slider_row("speed", "speed_val", 16, 200)
    toggle_row("jump hack", "jump_hack")
    slider_row("jump power", "jump_val", 50, 300)
    toggle_row("infinite jump", "inf_jump")
    toggle_row("no clip", "no_clip")
    toggle_row("spinbot", "spinbot")
    slider_row("spin speed", "spin_speed", 1, 100)

    section("vehicle")
    toggle_row("car mods", "car_mods")
    slider_row("car speed", "car_speed", 50, 800)
    slider_row("car torque", "car_torque", 100, 5000)
    toggle_row("car float", "car_float")

    _G.__smith_booted = true
end

----------------------------------------------------------------------
-- KEY BUTTON WIRING
----------------------------------------------------------------------
kBtn.MouseButton1Click:Connect(function()
    if kBox.Text == YOUR_KEY then
        kStatus.Text = "unlocked"
        kStatus.TextColor3 = GREEN
        wait(0.3)
        keyScreen:Destroy()
        boot()
    else
        kStatus.Text = "wrong key"
        kStatus.TextColor3 = Color3.fromRGB(240, 100, 100)
    end
end)

kBox.FocusLost:Connect(function(enter)
    if enter then kBtn.MouseButton1Click:Fire() end
end)
