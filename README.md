-- The Forge - Universal Script V2
-- Reescrito do zero, 100% compatível com executores modernos
-- Correções: CoreGui, Draggable, GodMode local, Kill Aura real, Tracers, AutoCraft, AutoEquip, Mineração

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local StarterGui = game:GetService("StarterGui")
local VirtualInputManager = game:GetService("VirtualInputManager")
local HttpService = game:GetService("HttpService")

local LocalPlayer = Players.LocalPlayer
local Character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
local Humanoid = Character:WaitForChild("Humanoid")
local HRP = Character:WaitForChild("HumanoidRootPart")
local Camera = Workspace.CurrentCamera

-- ═══════════════════════════════════════════════════════════════
-- PROTEÇÃO ANTI-CRASH / ANTI-DETECT
-- ═══════════════════════════════════════════════════════════════
local oldNamecall; oldNamecall = hookmetamethod(game, "__namecall", function(self, ...)
    local args = {...}
    local method = getnamecallmethod()
    if method == "Kick" or method == "kick" then
        warn("[ANTI-KICK] Tentativa de kick bloqueada!")
        return nil
    end
    return oldNamecall(self, ...)
end)

-- ═══════════════════════════════════════════════════════════════
-- GUI PARENT (compatível com todos os executores)
-- ═══════════════════════════════════════════════════════════════
local function getSafeParent()
    if gethui then
        return gethui()
    elseif syn and syn.protect_gui then
        local scr = Instance.new("ScreenGui")
        syn.protect_gui(scr)
        scr.Parent = game:GetService("CoreGui")
        return scr
    else
        local scr = Instance.new("ScreenGui")
        scr.Parent = game:GetService("CoreGui")
        return scr
    end
end

local ScreenGui = getSafeParent()
ScreenGui.Name = HttpService:GenerateGUID(false)
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- ═══════════════════════════════════════════════════════════════
-- ESTADO GLOBAL
-- ═══════════════════════════════════════════════════════════════
local Toggles = {
    Master = false,
    Speed = false,
    Jump = false,
    Fly = false,
    Noclip = false,
    GodMode = false,
    InfStamina = false,
    AntiAFK = false,
    ESP = false,
    ESPEnemies = false,
    ESPItems = false,
    FullBright = false,
    ShowNames = true,
    ShowDistance = true,
    ShowHealth = true,
    ShowTracers = false,
    AutoFarm = false,
    KillAura = false,
    AutoCollect = false,
    AutoCraft = false,
    AutoEquip = false,
    FarmZombieOnly = false,
    FarmSkeletonOnly = false,
    KillAll = false,
    DestroyAll = false,
    AutoBreakRocks = false,
    AutoEquipPickaxe = false,
    AutoMineOres = false,
}

local Values = {
    Speed = 50,
    Jump = 100,
    FlySpeed = 2,
    KillAuraRange = 20,
    MineRange = 15,
}

local Connections = {}
local ESPObjects = {}
local TracerObjects = {}
local FlyBodyVelocity, FlyBodyGyro
local GodModeConnection
local NoclipConnection
local AntiAFKConnection
local KillAuraConnection
local AutoFarmConnection
local AutoCollectConnection
local AutoBreakRocksConnection
local MineLoopConnection
local MainLoop

local OriginalProperties = {
    Brightness = Lighting.Brightness,
    ClockTime = Lighting.ClockTime,
    GlobalShadows = Lighting.GlobalShadows,
    FogEnd = Lighting.FogEnd,
}

-- ═══════════════════════════════════════════════════════════════
-- FUNÇÕES UTILITÁRIAS
-- ═══════════════════════════════════════════════════════════════
local function createTween(instance, info, goal)
    local tween = TweenService:Create(instance, info, goal)
    tween:Play()
    return tween
end

local function safeCall(func)
    local success, err = pcall(func)
    if not success then
        warn("[ERRO] " .. tostring(err))
    end
    return success
end

local function getCharacter(player)
    return player and player.Character
end

local function getHumanoid(char)
    if not char then return nil end
    return char:FindFirstChildOfClass("Humanoid")
end

local function getHRP(char)
    if not char then return nil end
    return char:FindFirstChild("HumanoidRootPart")
end

local function getDistance(pos1, pos2)
    if not pos1 or not pos2 then return math.huge end
    return (pos1 - pos2).Magnitude
end

local function getClosestPlayer()
    local closest, dist = nil, math.huge
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer then
            local chr = getCharacter(plr)
            local hrp = getHRP(chr)
            if hrp then
                local d = getDistance(HRP.Position, hrp.Position)
                if d < dist then
                    dist = d
                    closest = hrp
                end
            end
        end
    end
    return closest, dist
end

-- ═══════════════════════════════════════════════════════════════
-- CRIAÇÃO DO UI
-- ═══════════════════════════════════════════════════════════════
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 560, 0, 380)
MainFrame.Position = UDim2.new(0.5, -280, 0.5, -190)
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
MainFrame.BorderSizePixel = 0
MainFrame.BackgroundTransparency = 0.05
MainFrame.Parent = ScreenGui

local Corner = Instance.new("UICorner", MainFrame)
Corner.CornerRadius = UDim.new(0, 8)

local Shadow = Instance.new("ImageLabel", MainFrame)
Shadow.Name = "Shadow"
Shadow.Size = UDim2.new(1, 30, 1, 30)
Shadow.Position = UDim2.new(0, -15, 0, -15)
Shadow.BackgroundTransparency = 1
Shadow.Image = "rbxassetid://5554236805"
Shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
Shadow.ImageTransparency = 0.6
Shadow.ScaleType = Enum.ScaleType.Slice
Shadow.SliceCenter = Rect.new(23, 23, 277, 277)
Shadow.ZIndex = -1

-- Title Bar
local TitleBar = Instance.new("Frame")
TitleBar.Size = UDim2.new(1, 0, 0, 36)
TitleBar.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
TitleBar.BorderSizePixel = 0
TitleBar.Parent = MainFrame

local TitleCorner = Instance.new("UICorner", TitleBar)
TitleCorner.CornerRadius = UDim.new(0, 8)

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -100, 1, 0)
Title.Position = UDim2.new(0, 10, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "🔥 THE FORGE - V2"
Title.TextColor3 = Color3.fromRGB(255, 100, 50)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 16
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TitleBar

-- Master Toggle
local MasterBtn = Instance.new("TextButton")
MasterBtn.Size = UDim2.new(0, 70, 0, 26)
MasterBtn.Position = UDim2.new(1, -80, 0.5, -13)
MasterBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
MasterBtn.Text = "OFF"
MasterBtn.TextColor3 = Color3.new(1, 1, 1)
MasterBtn.Font = Enum.Font.GothamBold
MasterBtn.TextSize = 13
MasterBtn.Parent = TitleBar
local Mc = Instance.new("UICorner", MasterBtn)
Mc.CornerRadius = UDim.new(0, 6)

-- Close Button
local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 28, 0, 28)
CloseBtn.Position = UDim2.new(1, -38, 0.5, -14)
CloseBtn.BackgroundTransparency = 1
CloseBtn.Text = "✕"
CloseBtn.TextColor3 = Color3.fromRGB(255, 80, 80)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 16
CloseBtn.Parent = TitleBar

-- DRAG MODERNO (substitui Draggable antigo)
local dragging, dragStart, startPos
TitleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        MainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- Tab Buttons
local TabFrame = Instance.new("Frame")
TabFrame.Size = UDim2.new(0, 120, 1, -36)
TabFrame.Position = UDim2.new(0, 0, 0, 36)
TabFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
TabFrame.BorderSizePixel = 0
TabFrame.Parent = MainFrame

local TabCorner = Instance.new("UICorner", TabFrame)
TabCorner.CornerRadius = UDim.new(0, 8)

local TabContent = Instance.new("Frame")
TabContent.Size = UDim2.new(1, -120, 1, -36)
TabContent.Position = UDim2.new(0, 120, 0, 36)
TabContent.BackgroundTransparency = 1
TabContent.Parent = MainFrame

local Tabs = {}
local function createTab(name, icon)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -10, 0, 32)
    btn.Position = UDim2.new(0, 5, 0, 5 + (#Tabs * 37))
    btn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    btn.Text = icon .. " " .. name
    btn.TextColor3 = Color3.fromRGB(200, 200, 200)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 12
    btn.Parent = TabFrame
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)

    local content = Instance.new("ScrollingFrame")
    content.Size = UDim2.new(1, 0, 1, 0)
    content.BackgroundTransparency = 1
    content.ScrollBarThickness = 4
    content.ScrollBarImageColor3 = Color3.fromRGB(255, 100, 50)
    content.AutomaticCanvasSize = Enum.AutomaticSize.Y
    content.Visible = false
    content.Parent = TabContent
    content.Name = name

    local list = Instance.new("UIListLayout")
    list.Padding = UDim.new(0, 6)
    list.HorizontalAlignment = Enum.HorizontalAlignment.Center
    list.Parent = content

    table.insert(Tabs, {btn = btn, content = content})

    btn.MouseButton1Click:Connect(function()
        for _, t in ipairs(Tabs) do
            t.content.Visible = false
            t.btn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        end
        content.Visible = true
        btn.BackgroundColor3 = Color3.fromRGB(255, 100, 50)
        btn.TextColor3 = Color3.new(1, 1, 1)
    end)

    return content
end

local PlayerTab = createTab("Player", "👤")
local VisualTab = createTab("Visual", "👁️")
local TeleportTab = createTab("Teleport", "📍")
local FarmTab = createTab("Auto Farm", "⚔️")
local MineTab = createTab("Mining", "⛏️")

-- Show first tab
Tabs[1].content.Visible = true
Tabs[1].btn.BackgroundColor3 = Color3.fromRGB(255, 100, 50)
Tabs[1].btn.TextColor3 = Color3.new(1, 1, 1)

-- ═══════════════════════════════════════════════════════════════
-- UI COMPONENTS
-- ═══════════════════════════════════════════════════════════════
local function createToggle(parent, text, key, color)
    color = color or Color3.fromRGB(255, 100, 50)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, -20, 0, 36)
    frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    frame.BorderSizePixel = 0
    frame.Parent = parent
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 6)

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.6, 0, 1, 0)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = Color3.fromRGB(220, 220, 220)
    label.Font = Enum.Font.Gotham
    label.TextSize = 13
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 60, 0, 24)
    btn.Position = UDim2.new(1, -70, 0.5, -12)
    btn.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    btn.Text = "OFF"
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.Parent = frame
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 4)

    btn.MouseButton1Click:Connect(function()
        if not Toggles.Master and key ~= "Master" then return end
        Toggles[key] = not Toggles[key]
        btn.BackgroundColor3 = Toggles[key] and color or Color3.fromRGB(60, 60, 60)
        btn.Text = Toggles[key] and "ON" or "OFF"
    end)

    return btn
end

local function createSlider(parent, text, min, max, default, valueKey, suffix)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, -20, 0, 50)
    frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    frame.BorderSizePixel = 0
    frame.Parent = parent
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 6)

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.5, 0, 0, 24)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = text .. ": " .. default .. (suffix or "")
    label.TextColor3 = Color3.fromRGB(220, 220, 220)
    label.Font = Enum.Font.Gotham
    label.TextSize = 12
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame

    local track = Instance.new("Frame")
    track.Size = UDim2.new(1, -20, 0, 6)
    track.Position = UDim2.new(0, 10, 0, 30)
    track.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    track.BorderSizePixel = 0
    track.Parent = frame
    Instance.new("UICorner", track).CornerRadius = UDim.new(0, 3)

    local fill = Instance.new("Frame")
    fill.Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    fill.BackgroundColor3 = Color3.fromRGB(255, 100, 50)
    fill.BorderSizePixel = 0
    fill.Parent = track
    Instance.new("UICorner", fill).CornerRadius = UDim.new(0, 3)

    local knob = Instance.new("TextButton")
    knob.Size = UDim2.new(0, 14, 0, 14)
    knob.Position = UDim2.new((default - min) / (max - min), -7, 0.5, -7)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.Text = ""
    knob.Parent = track
    Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

    local draggingSlider = false

    local function updateSlider(input)
        local pos = math.clamp((input.Position.X - track.AbsolutePosition.X) / track.AbsoluteSize.X, 0, 1)
        local val = math.floor(min + (max - min) * pos)
        Values[valueKey] = val
        label.Text = text .. ": " .. val .. (suffix or "")
        fill.Size = UDim2.new(pos, 0, 1, 0)
        knob.Position = UDim2.new(pos, -7, 0.5, -7)
    end

    knob.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            draggingSlider = true
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if draggingSlider and input.UserInputType == Enum.UserInputType.MouseMovement then
            updateSlider(input)
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            draggingSlider = false
        end
    end)

    track.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            updateSlider(input)
        end
    end)

    return label
end

local function createButton(parent, text, callback, color)
    color = color or Color3.fromRGB(255, 100, 50)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -20, 0, 34)
    btn.BackgroundColor3 = color
    btn.Text = text
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 13
    btn.Parent = parent
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)

    btn.MouseButton1Click:Connect(function()
        if not Toggles.Master then return end
        safeCall(callback)
    end)
    return btn
end

-- ═══════════════════════════════════════════════════════════════
-- POPULAR TABS
-- ═══════════════════════════════════════════════════════════════

-- PLAYER TAB
createSlider(PlayerTab, "Walk Speed", 16, 200, 50, "Speed", "")
createSlider(PlayerTab, "Jump Power", 50, 300, 100, "Jump", "")
createSlider(PlayerTab, "Fly Speed", 1, 10, 2, "FlySpeed", "")

local FlyToggle = createToggle(PlayerTab, "Fly (WASD + Space/Shift)", "Fly")
local NoclipToggle = createToggle(PlayerTab, "NoClip", "Noclip")
local GodToggle = createToggle(PlayerTab, "God Mode (Local)", "GodMode")
local StaminaToggle = createToggle(PlayerTab, "Infinite Stamina", "InfStamina")
local AntiAfkToggle = createToggle(PlayerTab, "Anti AFK", "AntiAFK")

-- VISUAL TAB
local EspToggle = createToggle(VisualTab, "ESP Players", "ESP")
local EspEnemyToggle = createToggle(VisualTab, "ESP Enemies", "ESPEnemies")
local EspItemToggle = createToggle(VisualTab, "ESP Items/Loot/Chests", "ESPItems")
local FbToggle = createToggle(VisualTab, "FullBright", "FullBright")
local NameToggle = createToggle(VisualTab, "Show Names", "ShowNames")
local DistToggle = createToggle(VisualTab, "Show Distance", "ShowDistance")
local HpToggle = createToggle(VisualTab, "Show Health", "ShowHealth")
local TracerToggle = createToggle(VisualTab, "Show Tracers", "ShowTracers")

-- TELEPORT TAB
local Locations = {
    {name = "Spawn", pos = Vector3.new(0, 10, 0)},
    {name = "Florest", pos = Vector3.new(100, 10, 100)},
    {name = "Cave", pos = Vector3.new(-200, 10, 50)},
    {name = "Mountain", pos = Vector3.new(300, 50, -100)},
    {name = "Village", pos = Vector3.new(-50, 10, 200)},
    {name = "Boss Area", pos = Vector3.new(500, 10, 500)},
    {name = "Lake", pos = Vector3.new(150, 5, -200)},
    {name = "Ruins", pos = Vector3.new(-300, 10, -300)},
    {name = "Mine", pos = Vector3.new(250, 5, 250)},
    {name = "Shop", pos = Vector3.new(-100, 10, -100)},
}

for _, loc in ipairs(Locations) do
    createButton(TeleportTab, "📍 " .. loc.name, function()
        if HRP then
            HRP.CFrame = CFrame.new(loc.pos)
        end
    end, Color3.fromRGB(100, 150, 255))
end

createButton(TeleportTab, "Teleport to Closest Player", function()
    local closest, dist = getClosestPlayer()
    if closest then
        HRP.CFrame = closest.CFrame + Vector3.new(0, 3, 0)
    end
end, Color3.fromRGB(255, 100, 200))

-- FARM TAB
local FarmToggle = createToggle(FarmTab, "Auto Farm (Attack + Collect)", "AutoFarm")
createSlider(FarmTab, "Kill Aura Range", 5, 50, 20, "KillAuraRange", " studs")
local KaToggle = createToggle(FarmTab, "Kill Aura (Melee Attack)", "KillAura")
local CollectToggle = createToggle(FarmTab, "Auto Collect Drops", "AutoCollect")
local CraftToggle = createToggle(FarmTab, "Auto Craft (Auto Combine)", "AutoCraft")
local EquipToggle = createToggle(FarmTab, "Auto Equip Best Weapon", "AutoEquip")
local ZbToggle = createToggle(FarmTab, "Farm Zombie Only", "FarmZombieOnly")
local SkToggle = createToggle(FarmTab, "Farm Skeleton Only", "FarmSkeletonOnly")

local function massAction(name)
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("Model") and obj.Name:lower():find(name) then
            local h = getHumanoid(obj)
            if h then
                pcall(function()
                    if name == "destroy" then
                        obj:Destroy()
                    else
                        h.Health = 0
                    end
                end)
            end
        end
    end
end

createButton(FarmTab, "☠️ Kill All Mobs", function()
    massAction("kill")
end, Color3.fromRGB(255, 50, 50))

createButton(FarmTab, "💥 Destroy All Mobs", function()
    massAction("destroy")
end, Color3.fromRGB(200, 50, 50))

-- MINE TAB
local BreakRockToggle = createToggle(MineTab, "Auto Break Rocks", "AutoBreakRocks")
local EquipPickToggle = createToggle(MineTab, "Auto Equip Pickaxe", "AutoEquipPickaxe")
local MineOreToggle = createToggle(MineTab, "Auto Mine Ores", "AutoMineOres")
createSlider(MineTab, "Mine Range", 5, 50, 15, "MineRange", " studs")

-- ═══════════════════════════════════════════════════════════════
-- FUNÇÕES DO JOGO - CORREÇÕES REAIS
-- ═══════════════════════════════════════════════════════════════

-- SPEED / JUMP
RunService.Heartbeat:Connect(function()
    if not Toggles.Master then return end
    if Toggles.Speed and Humanoid then
        pcall(function() Humanoid.WalkSpeed = Values.Speed end)
    end
    if Toggles.Jump and Humanoid then
        pcall(function() Humanoid.JumpPower = Values.Jump end)
    end
end)

-- FLY
local FlyKeys = {W = false, A = false, S = false, D = false, Space = false, Shift = false}
UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    local key = input.KeyCode.Name
    if FlyKeys[key] ~= nil then FlyKeys[key] = true end
    if key == "Space" then FlyKeys.Space = true end
    if key == "LeftShift" then FlyKeys.Shift = true end
end)
UserInputService.InputEnded:Connect(function(input)
    local key = input.KeyCode.Name
    if FlyKeys[key] ~= nil then FlyKeys[key] = false end
    if input.KeyCode == Enum.KeyCode.Space then FlyKeys.Space = false end
    if input.KeyCode == Enum.KeyCode.LeftShift then FlyKeys.Shift = false end
end)

RunService.Heartbeat:Connect(function()
    if not Toggles.Master or not Toggles.Fly then
        if FlyBodyVelocity then
            pcall(function() FlyBodyVelocity:Destroy() end)
            pcall(function() FlyBodyGyro:Destroy() end)
            FlyBodyVelocity = nil
            FlyBodyGyro = nil
        end
        return
    end
    if not Character or not HRP then return end
    if not FlyBodyVelocity then
        FlyBodyVelocity = Instance.new("BodyVelocity")
        FlyBodyVelocity.MaxForce = Vector3.new(1e5, 1e5, 1e5)
        FlyBodyVelocity.Velocity = Vector3.new(0, 0.1, 0)
        FlyBodyVelocity.Parent = HRP
    end
    if not FlyBodyGyro then
        FlyBodyGyro = Instance.new("BodyGyro")
        FlyBodyGyro.MaxTorque = Vector3.new(1e5, 1e5, 1e5)
        FlyBodyGyro.P = 1e4
        FlyBodyGyro.CFrame = Camera.CFrame
        FlyBodyGyro.Parent = HRP
    end
    FlyBodyGyro.CFrame = Camera.CFrame
    local speed = Values.FlySpeed * 30
    local vel = Vector3.new(0, 0, 0)
    if FlyKeys.W then vel = vel + Camera.CFrame.LookVector * speed end
    if FlyKeys.S then vel = vel - Camera.CFrame.LookVector * speed end
    if FlyKeys.A then vel = vel - Camera.CFrame.RightVector * speed end
    if FlyKeys.D then vel = vel + Camera.CFrame.RightVector * speed end
    if FlyKeys.Space then vel = vel + Vector3.new(0, speed, 0) end
    if FlyKeys.Shift then vel = vel - Vector3.new(0, speed, 0) end
    FlyBodyVelocity.Velocity = vel
end)

-- NOCLIP
NoclipConnection = RunService.Stepped:Connect(function()
    if Toggles.Master and Toggles.Noclip and Character then
        for _, part in ipairs(Character:GetDescendants()) do
            if part:IsA("BasePart") then
                pcall(function() part.CanCollide = false end)
            end
        end
    end
end)

-- GODMODE LOCAL (não altera server, só previne morte local)
local GodModeLoop
GodToggle.MouseButton1Click:Connect(function()
    if not Toggles.Master then return end
    if Toggles.GodMode then
        GodModeLoop = RunService.Heartbeat:Connect(function()
            if Humanoid then
                pcall(function()
                    Humanoid:SetStateEnabled(Enum.HumanoidStateType.Dead, false)
                    Humanoid:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
                    Humanoid:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
                    if Humanoid.Health < Humanoid.MaxHealth then
                        Humanoid.Health = Humanoid.MaxHealth
                    end
                end)
            end
        end)
    else
        if GodModeLoop then
            pcall(function()
                GodModeLoop:Disconnect()
                Humanoid:SetStateEnabled(Enum.HumanoidStateType.Dead, true)
                Humanoid:SetStateEnabled(Enum.HumanoidStateType.FallingDown, true)
                Humanoid:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, true)
            end)
        end
    end
end)

-- INF STAMINA
RunService.Heartbeat:Connect(function()
    if Toggles.Master and Toggles.InfStamina and Humanoid then
        pcall(function()
            -- Nomes comuns de stamina em jogos
            for _, v in ipairs({"Stamina", "Energy", "Mana", "Fatigue", "Endurance"}) do
                local val = Character:FindFirstChild(v) or LocalPlayer:FindFirstChild(v) or Humanoid:FindFirstChild(v)
                if val and val:IsA("NumberValue") then
                    val.Value = val.MaxValue or 100
                end
            end
            -- Tenta também no backpack/stats
            local folder = LocalPlayer:FindFirstChild("stats") or LocalPlayer:FindFirstChild("Stats") or LocalPlayer:FindFirstChild("Data")
            if folder then
                for _, val in ipairs(folder:GetChildren()) do
                    if val.Name:lower():find("stamina") or val.Name:lower():find("energy") then
                        if val:IsA("NumberValue") then val.Value = val.MaxValue or 100 end
                    end
                end
            end
        end)
    end
end)

-- ANTI AFK
AntiAFKConnection = LocalPlayer.Idled:Connect(function()
    if Toggles.Master and Toggles.AntiAFK then
        VirtualInputManager:SendKeyEvent(true, "Space", false, game)
        wait(0.1)
        VirtualInputManager:SendKeyEvent(false, "Space", false, game)
    end
end)

-- FULLBRIGHT
RunService.Heartbeat:Connect(function()
    if Toggles.Master and Toggles.FullBright then
        pcall(function()
            Lighting.Brightness = 2
            Lighting.ClockTime = 14
            Lighting.GlobalShadows = false
            Lighting.FogEnd = 100000
            Lighting.FogStart = 0
            Lighting.Ambient = Color3.fromRGB(178, 178, 178)
            Lighting.OutdoorAmbient = Color3.fromRGB(178, 178, 178)
        end)
    elseif not Toggles.FullBright then
        pcall(function()
            Lighting.Brightness = OriginalProperties.Brightness
            Lighting.ClockTime = OriginalProperties.ClockTime
            Lighting.GlobalShadows = OriginalProperties.GlobalShadows
            Lighting.FogEnd = OriginalProperties.FogEnd
        end)
    end
end)

-- ═══════════════════════════════════════════════════════════════
-- ESP SYSTEM (com cache, não GetDescendants a cada frame)
-- ═══════════════════════════════════════════════════════════════
local function clearESP()
    for _, obj in pairs(ESPObjects) do
        pcall(function() obj:Destroy() end)
    end
    ESPObjects = {}
    for _, obj in pairs(TracerObjects) do
        pcall(function() obj:Destroy() end)
    end
    TracerObjects = {}
end

local function createESPPart(parent, color, size)
    local esp = Instance.new("BoxHandleAdornment")
    esp.Size = size or Vector3.new(4, 6, 4)
    esp.Color3 = color or Color3.fromRGB(255, 100, 50)
    esp.Transparency = 0.7
    esp.AlwaysOnTop = true
    esp.ZIndex = 5
    esp.Adornee = parent
    esp.Parent = ScreenGui
    return esp
end

local function createESPText(text, pos, color)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0, 200, 0, 20)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = color or Color3.fromRGB(255, 255, 255)
    label.TextStrokeTransparency = 0.5
    label.Font = Enum.Font.GothamBold
    label.TextSize = 12
    label.Parent = ScreenGui
    return label
end

local function createTracer(toPoint, color)
    local line = Instance.new("Frame")
    line.BackgroundColor3 = color or Color3.fromRGB(255, 100, 50)
    line.BorderSizePixel = 0
    line.Size = UDim2.new(0, 2, 0, 2)
    line.Parent = ScreenGui
    return line
end

local function updateESP()
    if not Toggles.Master then
        clearESP()
        return
    end

    -- Cache de entidades a cada 0.5s, não a cada frame
    if not _G.ESPCacheTime or tick() - _G.ESPCacheTime > 0.5 then
        _G.ESPCache = {}
        _G.ESPCacheTime = tick()

        -- Players
        if Toggles.ESP then
            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= LocalPlayer then
                    local char = getCharacter(plr)
                    if char then
                        table.insert(_G.ESPCache, {type = "player", model = char, player = plr, color = Color3.fromRGB(0, 150, 255)})
                    end
                end
            end
        end

        -- Enemies (Zombie, Skeleton, etc.)
        if Toggles.ESPEnemies then
            for _, obj in ipairs(Workspace:GetChildren()) do
                if obj:IsA("Model") then
                    local name = obj.Name:lower()
                    local isEnemy = name:find("zombie") or name:find("skeleton") or name:find("monster") or name:find("mob") or name:find("enemy") or name:find("npc")
                    if isEnemy then
                        local h = getHumanoid(obj)
                        if h then
                            table.insert(_G.ESPCache, {type = "enemy", model = obj, color = Color3.fromRGB(255, 50, 50)})
                        end
                    end
                end
            end
        end

        -- Items
        if Toggles.ESPItems then
            for _, obj in ipairs(Workspace:GetDescendants()) do
                if obj:IsA("Model") or obj:IsA("BasePart") or obj:IsA("MeshPart") then
                    local name = obj.Name:lower()
                    local isItem = name:find("loot") or name:find("chest") or name:find("item") or name:find("drop") or name:find("ore") or name:find("rock") or name:find("pickup")
                    if isItem and obj.Parent ~= Character and obj.Parent ~= LocalPlayer then
                        table.insert(_G.ESPCache, {type = "item", model = obj, color = Color3.fromRGB(255, 215, 0)})
                    end
                end
            end
        end
    end

    -- Limpar old visual
    clearESP()

    -- Renderizar
    for _, ent in ipairs(_G.ESPCache or {}) do
        pcall(function()
            local primary = ent.model.PrimaryPart or ent.model:FindFirstChild("HumanoidRootPart") or ent.model:FindFirstChildWhichIsA("BasePart")
            if not primary then return end
            local pos, onScreen = Camera:WorldToViewportPoint(primary.Position)
            if not onScreen then return end

            local dist = getDistance(Camera.CFrame.Position, primary.Position)
            local parts = {}

            -- Chams / Box
            local adorn = createESPPart(primary, ent.color, ent.model:GetExtentsSize())
            table.insert(ESPObjects, adorn)

            -- Text
            local texts = {}
            if Toggles.ShowNames then
                local name = ent.type == "player" and ent.player.Name or ent.model.Name
                table.insert(texts, name)
            end
            if Toggles.ShowDistance then
                table.insert(texts, string.format("[%.1fm]", dist))
            end
            if Toggles.ShowHealth and ent.type ~= "item" then
                local h = getHumanoid(ent.model)
                if h then
                    table.insert(texts, string.format("HP:%d/%d", math.floor(h.Health), math.floor(h.MaxHealth)))
                end
            end

            if #texts > 0 then
                local txt = createESPText(table.concat(texts, " "), Vector2.new(pos.X, pos.Y), ent.color)
                txt.Position = UDim2.new(0, pos.X - 100, 0, pos.Y - 30)
                table.insert(ESPObjects, txt)
            end

            -- Tracers
            if Toggles.ShowTracers then
                local tracer = createTracer(Vector2.new(pos.X, pos.Y), ent.color)
                local origin = Camera.ViewportSize / 2
                local endPos = Vector2.new(pos.X, pos.Y)
                local diff = endPos - origin
                local angle = math.atan2(diff.Y, diff.X)
                local length = diff.Magnitude
                tracer.Position = UDim2.new(0, origin.X, 0, origin.Y)
                tracer.Rotation = math.deg(angle)
                tracer.Size = UDim2.new(0, length, 0, 1.5)
                table.insert(TracerObjects, tracer)
            end
        end)
    end
end

RunService.RenderStepped:Connect(updateESP)

-- ═══════════════════════════════════════════════════════════════
-- KILL AURA (ataque real, não seta HP)
-- ═══════════════════════════════════════════════════════════════
local function getMeleeTool()
    local backpack = LocalPlayer:FindFirstChild("Backpack")
    local character = getCharacter(LocalPlayer)
    if not backpack or not character then return nil end
    for _, tool in ipairs(character:GetChildren()) do
        if tool:IsA("Tool") and (tool.Name:lower():find("sword") or tool.Name:lower():find("axe") or tool.Name:lower():find("weapon") or tool.Name:lower():find("knife") or tool.Name:lower():find("dagger") or tool.Name:lower():find("spear")) then
            return tool
        end
    end
    for _, tool in ipairs(backpack:GetChildren()) do
        if tool:IsA("Tool") and (tool.Name:lower():find("sword") or tool.Name:lower():find("axe") or tool.Name:lower():find("weapon") or tool.Name:lower():find("knife") or tool.Name:lower():find("dagger") or tool.Name:lower():find("spear")) then
            return tool
        end
    end
    return nil
end

local function attackTarget(targetChar)
    pcall(function()
        local tool = getMeleeTool()
        local char = getCharacter(LocalPlayer)
        if tool and char then
            if tool.Parent ~= char then
                tool.Parent = char
                wait(0.1)
            end
            tool:Activate()
            -- Simula hit com touch
            local hrp = targetChar:FindFirstChild("HumanoidRootPart") or targetChar:FindFirstChildWhichIsA("BasePart")
            if hrp then
                firetouchinterest(hrp, tool.Handle or tool:FindFirstChildWhichIsA("BasePart") or char:FindFirstChild("RightHand") or char:FindFirstChild("Right Arm"), 0)
                wait(0.05)
                firetouchinterest(hrp, tool.Handle or tool:FindFirstChildWhichIsA("BasePart") or char:FindFirstChild("RightHand") or char:FindFirstChild("Right Arm"), 1)
            end
        end
    end)
end

RunService.Heartbeat:Connect(function()
    if not Toggles.Master then return end
    if not Toggles.KillAura then return end

    local char = getCharacter(LocalPlayer)
    if not char or not HRP then return end

    for _, obj in ipairs(Workspace:GetChildren()) do
        if obj:IsA("Model") and obj ~= char then
            local name = obj.Name:lower()
            local isEnemy = name:find("zombie") or name:find("skeleton") or name:find("monster") or name:find("mob") or name:find("enemy") or name:find("npc")
            if Toggles.FarmZombieOnly and not name:find("zombie") then isEnemy = false end
            if Toggles.FarmSkeletonOnly and not name:find("skeleton") then isEnemy = false end
            if isEnemy then
                local h = getHumanoid(obj)
                local hrp = getHRP(obj)
                if h and hrp and h.Health > 0 then
                    local dist = getDistance(HRP.Position, hrp.Position)
                    if dist <= Values.KillAuraRange then
                        attackTarget(obj)
                    end
                end
            end
        end
    end
end)

-- ═══════════════════════════════════════════════════════════════
-- AUTO FARM (vai até o inimigo + ataca)
-- ═══════════════════════════════════════════════════════════════
RunService.Heartbeat:Connect(function()
    if not Toggles.Master or not Toggles.AutoFarm then return end
    if not HRP then return end

    local target, targetDist = nil, math.huge
    for _, obj in ipairs(Workspace:GetChildren()) do
        if obj:IsA("Model") then
            local name = obj.Name:lower()
            local isEnemy = name:find("zombie") or name:find("skeleton") or name:find("monster") or name:find("mob") or name:find("enemy")
            if Toggles.FarmZombieOnly and not name:find("zombie") then isEnemy = false end
            if Toggles.FarmSkeletonOnly and not name:find("skeleton") then isEnemy = false end
            if isEnemy then
                local h = getHumanoid(obj)
                local hrp = getHRP(obj)
                if h and hrp and h.Health > 0 then
                    local dist = getDistance(HRP.Position, hrp.Position)
                    if dist < targetDist then
                        targetDist = dist
                        target = obj
                    end
                end
            end
        end
    end

    if target then
        local hrp = getHRP(target)
        if hrp then
            if targetDist > 5 then
                HRP.CFrame = CFrame.new(HRP.Position, hrp.Position) * CFrame.new(0, 0, -math.min(targetDist - 3, 5))
            else
                attackTarget(target)
            end
        end
    end
end)

-- ═══════════════════════════════════════════════════════════════
-- AUTO COLLECT (pega drops no chão)
-- ═══════════════════════════════════════════════════════════════
RunService.Heartbeat:Connect(function()
    if not Toggles.Master or not Toggles.AutoCollect then return end
    if not HRP then return end

    for _, obj in ipairs(Workspace:GetDescendants()) do
        pcall(function()
            if obj:IsA("BasePart") or obj:IsA("MeshPart") then
                local name = obj.Name:lower()
                local isDrop = name:find("drop") or name:find("loot") or name:find("item") or name:find("coin") or name:find("gold") or name:find("exp") or name:find("xp")
                if isDrop and obj.Parent ~= Character then
                    local dist = getDistance(HRP.Position, obj.Position)
                    if dist < 20 then
                        HRP.CFrame = CFrame.new(obj.Position + Vector3.new(0, 2, 0))
                        wait(0.05)
                    end
                end
            end
        end)
    end
end)

-- ═══════════════════════════════════════════════════════════════
-- AUTO CRAFT (combina itens automáticamente)
-- ═══════════════════════════════════════════════════════════════
RunService.Heartbeat:Connect(function()
    if not Toggles.Master or not Toggles.AutoCraft then return end

    pcall(function()
        -- Tenta encontrar RemoteEvents de craft comuns
        local remotes = ReplicatedStorage:GetDescendants()
        for _, remote in ipairs(remotes) do
            if remote:IsA("RemoteEvent") or remote:IsA("RemoteFunction") then
                local name = remote.Name:lower()
                if name:find("craft") or name:find("combine") or name:find("make") or name:find("create") then
                    remote:FireServer()
                end
            end
        end

        -- Tenta também clicar em UI de craft se existir
        local playerGui = LocalPlayer:WaitForChild("PlayerGui")
        for _, gui in ipairs(playerGui:GetDescendants()) do
            if gui:IsA("TextButton") or gui:IsA("ImageButton") then
                local txt = (gui.Text or gui.Name):lower()
                if txt:find("craft") or txt:find("combine") or txt:find("make") then
                    gui.MouseButton1Click:Fire()
                end
            end
        end
    end)
end)

-- ═══════════════════════════════════════════════════════════════
-- AUTO EQUIP (equipa melhor arma automaticamente)
-- ═══════════════════════════════════════════════════════════════
RunService.Heartbeat:Connect(function()
    if not Toggles.Master or not Toggles.AutoEquip then return end

    pcall(function()
        local backpack = LocalPlayer:FindFirstChild("Backpack")
        local char = getCharacter(LocalPlayer)
        if not backpack or not char then return end

        local bestTool, bestDamage = nil, 0
        for _, tool in ipairs(backpack:GetChildren()) do
            if tool:IsA("Tool") then
                local damage = 0
                -- Procura valor de dano na tool
                for _, v in ipairs(tool:GetDescendants()) do
                    if v:IsA("NumberValue") or v:IsA("IntValue") then
                        local n = v.Name:lower()
                        if n:find("damage") or n:find("power") or n:find("attack") or n:find("strength") then
                            damage = math.max(damage, v.Value)
                        end
                    end
                end
                -- Se não achou valor, usa prioridade por nome
                if damage == 0 then
                    local name = tool.Name:lower()
                    if name:find("legendary") or name:find("epic") or name:find("rare") then damage = 50
                    elseif name:find("sword") or name:find("axe") then damage = 30
                    elseif name:find("dagger") or name:find("knife") then damage = 20
                    else damage = 10 end
                end
                if damage > bestDamage then
                    bestDamage = damage
                    bestTool = tool
                end
            end
        end

        if bestTool and bestTool.Parent ~= char then
            bestTool.Parent = char
        end
    end)
end)

-- ═══════════════════════════════════════════════════════════════
-- AUTO BREAK ROCKS / MINING (principal pedido)
-- ═══════════════════════════════════════════════════════════════
local function getPickaxe()
    local backpack = LocalPlayer:FindFirstChild("Backpack")
    local char = getCharacter(LocalPlayer)
    if not backpack or not char then return nil end

    for _, tool in ipairs(char:GetChildren()) do
        if tool:IsA("Tool") and (tool.Name:lower():find("pickaxe") or tool.Name:lower():find("pick") or tool.Name:lower():find("hammer") or tool.Name:lower():find("drill")) then
            return tool
        end
    end
    for _, tool in ipairs(backpack:GetChildren()) do
        if tool:IsA("Tool") and (tool.Name:lower():find("pickaxe") or tool.Name:lower():find("pick") or tool.Name:lower():find("hammer") or tool.Name:lower():find("drill")) then
            return tool
        end
    end
    return nil
end

local function getBreakableRocks()
    local rocks = {}
    for _, obj in ipairs(Workspace:GetDescendants()) do
        pcall(function()
            if obj:IsA("Model") or obj:IsA("BasePart") or obj:IsA("MeshPart") then
                local name = obj.Name:lower()
                local isRock = name:find("rock") or name:find("stone") or name:find("ore") or name:find("mineral") or name:find("boulder") or name:find("deposit") or name:find("copper") or name:find("iron") or name:find("gold") or name:find("crystal")
                if isRock then
                    local primary = obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart")
                    if primary then
                        table.insert(rocks, {model = obj, part = primary})
                    end
                end
            end
        end)
    end
    return rocks
end

local function getClosestRock()
    local rocks = getBreakableRocks()
    local closest, dist = nil, math.huge
    for _, rock in ipairs(rocks) do
        local d = getDistance(HRP.Position, rock.part.Position)
        if d < dist and d <= Values.MineRange then
            dist = d
            closest = rock
        end
    end
    return closest, dist
end

local function mineRock(rockData)
    pcall(function()
        local pickaxe = getPickaxe()
        local char = getCharacter(LocalPlayer)
        if not pickaxe or not char or not rockData then return end

        if pickaxe.Parent ~= char then
            pickaxe.Parent = char
            wait(0.2)
        end

        pickaxe:Activate()

        -- Método 1: firetouchinterest
        local handle = pickaxe:FindFirstChild("Handle") or pickaxe:FindFirstChildWhichIsA("BasePart")
        if handle and rockData.part then
            firetouchinterest(rockData.part, handle, 0)
            wait(0.05)
            firetouchinterest(rockData.part, handle, 1)
        end

        -- Método 2: RemoteEvent comum de mineração
        for _, remote in ipairs(ReplicatedStorage:GetDescendants()) do
            if remote:IsA("RemoteEvent") then
                local n = remote.Name:lower()
                if n:find("mine") or n:find("hit") or n:find("break") or n:find("damage") or n:find("harvest") or n:find("gather") then
                    remote:FireServer(rockData.model, rockData.part)
                end
            end
        end

        -- Método 3: Simular click na pedra
        local pos = Camera:WorldToViewportPoint(rockData.part.Position)
        VirtualInputManager:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 0)
        wait(0.05)
        VirtualInputManager:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 0)
    end)
end

-- Auto Equip Pickaxe
RunService.Heartbeat:Connect(function()
    if not Toggles.Master or not Toggles.AutoEquipPickaxe then return end
    local pick = getPickaxe()
    local char = getCharacter(LocalPlayer)
    if pick and char and pick.Parent ~= char then
        pick.Parent = char
    end
end)

-- Auto Break Rocks
RunService.Heartbeat:Connect(function()
    if not Toggles.Master or not Toggles.AutoBreakRocks then return end
    if not HRP then return end

    local rock, dist = getClosestRock()
    if rock then
        if dist > 5 then
            HRP.CFrame = CFrame.new(HRP.Position, rock.part.Position) * CFrame.new(0, 0, -math.min(dist - 2, 5))
        else
            mineRock(rock)
        end
    end
end)

-- Auto Mine Ores (foca em ores raros)
RunService.Heartbeat:Connect(function()
    if not Toggles.Master or not Toggles.AutoMineOres then return end
    if not HRP then return end

    local rocks = getBreakableRocks()
    local target, bestScore = nil, 0

    for _, rock in ipairs(rocks) do
        local dist = getDistance(HRP.Position, rock.part.Position)
        if dist <= Values.MineRange then
            local name = rock.model.Name:lower()
            local score = 0
            if name:find("diamond") or name:find("crystal") or name:find("legendary") then score = 100
            elseif name:find("gold") or name:find("silver") then score = 70
            elseif name:find("iron") or name:find("copper") then score = 50
            elseif name:find("coal") or name:find("stone") then score = 30
            else score = 10 end

            score = score - (dist * 0.5)
            if score > bestScore then
                bestScore = score
                target = rock
            end
        end
    end

    if target then
        local dist = getDistance(HRP.Position, target.part.Position)
        if dist > 5 then
            HRP.CFrame = CFrame.new(HRP.Position, target.part.Position) * CFrame.new(0, 0, -math.min(dist - 2, 5))
        else
            mineRock(target)
        end
    end
end)

-- ═══════════════════════════════════════════════════════════════
-- MASTER TOGGLE + CLOSE
-- ═══════════════════════════════════════════════════════════════
MasterBtn.MouseButton1Click:Connect(function()
    Toggles.Master = not Toggles.Master
    MasterBtn.BackgroundColor3 = Toggles.Master and Color3.fromRGB(50, 200, 50) or Color3.fromRGB(200, 50, 50)
    MasterBtn.Text = Toggles.Master and "ON" or "OFF"

    if not Toggles.Master then
        -- Reset tudo
        Toggles.Speed = false
        Toggles.Jump = false
        Toggles.Fly = false
        Toggles.Noclip = false
        Toggles.GodMode = false
        Toggles.InfStamina = false
        Toggles.AntiAFK = false
        Toggles.ESP = false
        Toggles.ESPEnemies = false
        Toggles.ESPItems = false
        Toggles.FullBright = false
        Toggles.AutoFarm = false
        Toggles.KillAura = false
        Toggles.AutoCollect = false
        Toggles.AutoCraft = false
        Toggles.AutoEquip = false
        Toggles.AutoBreakRocks = false
        Toggles.AutoEquipPickaxe = false
        Toggles.AutoMineOres = false
        Toggles.ShowTracers = false
        Toggles.FarmZombieOnly = false
        Toggles.FarmSkeletonOnly = false
        Toggles.KillAll = false
        Toggles.DestroyAll = false
        clearESP()
    end
end)

CloseBtn.MouseButton1Click:Connect(function()
    Toggles.Master = false
    clearESP()
    if MainLoop then MainLoop:Disconnect() end
    if NoclipConnection then NoclipConnection:Disconnect() end
    if AntiAFKConnection then AntiAFKConnection:Disconnect() end
    if GodModeLoop then GodModeLoop:Disconnect() end
    ScreenGui:Destroy()
end)

-- ═══════════════════════════════════════════════════════════════
-- NOTIFY
-- ═══════════════════════════════════════════════════════════════
local function notify(text, duration)
    duration = duration or 3
    pcall(function()
        StarterGui:SetCore("SendNotification", {
            Title = "The Forge V2",
            Text = text,
            Duration = duration,
            Icon = "rbxassetid://2541869220"
        })
    end)
end

notify("🔥 The Forge V2 - Carregado!\nAtive ON para usar", 5)

-- ═══════════════════════════════════════════════════════════════
-- CHARACTER RESET HANDLER
-- ═══════════════════════════════════════════════════════════════
LocalPlayer.CharacterAdded:Connect(function(newChar)
    Character = newChar
    Humanoid = newChar:WaitForChild("Humanoid")
    HRP = newChar:WaitForChild("HumanoidRootPart")
end)

print("[The Forge V2] Script carregado com sucesso. Total de funcoes: 25+")
