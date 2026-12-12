-- cosmic.fun | Fluent UI (Fixed Visuals R6/R15 + Fixed Vehicle Aimbot + RightControl)
local Fluent = loadstring(game:HttpGet("https://github.com/ActualMasterOogway/Fluent-Renewed/releases/latest/download/Fluent.luau"))()
local SaveManager = loadstring(game:HttpGet("https://raw.githubusercontent.com/ActualMasterOogway/Fluent-Renewed/master/Addons/SaveManager.luau"))()
local InterfaceManager = loadstring(game:HttpGet("https://raw.githubusercontent.com/ActualMasterOogway/Fluent-Renewed/master/Addons/InterfaceManager.luau"))()

local Players          = game:GetService("Players")
local LocalPlayer      = Players.LocalPlayer
local RunService       = game:GetService("RunService")
local Camera           = workspace.CurrentCamera
local UserInputService = game:GetService("UserInputService")
local CoreGui          = game:GetService("CoreGui")
local Lighting         = game:GetService("Lighting")

local GetUI = (gethui and gethui()) or CoreGui

pcall(function()
    if GetUI:FindFirstChild("CosmicFluentPreview") then
        GetUI:FindFirstChild("CosmicFluentPreview"):Destroy()
    end
end)

-- ══════════════════════════════
--  KONFIGURACJA
-- ══════════════════════════════
local Config = {
    Aimbot = {
        Enabled     = false,
        FOV         = 150,
        Smoothness  = 1,
        Prediction  = 0,
        TargetPart  = "Head",
        TeamCheck   = true,
        WallCheck   = false,
        StickyLock  = true,
        ShowFOV     = true
    },
    SilentAim = {
        Enabled     = false,
        FOV         = 150,
        TargetPart  = "Head",
        TeamCheck   = true,
        ShowFOV     = true
    },
    ESP = {
        Enabled     = false,
        Boxes       = true,
        Names       = true,
        Distance    = true,
        Skeletons   = false,
        Color       = Color3.fromRGB(0, 170, 255)
    },
    Menu = {
        ShowPreview = true,
        IsOpen      = true
    }
}

local IsInVisualsTab = false
local LockedTarget = nil
local espCache = {}

-- ══════════════════════════════
--  OKNO PODGLĄDU ESP (2D POSTAĆ)
-- ══════════════════════════════
local PreviewGui = Instance.new("ScreenGui")
PreviewGui.Name = "CosmicFluentPreview"
PreviewGui.ResetOnSpawn = false
PreviewGui.Parent = GetUI

local PreviewFrame = Instance.new("Frame")
PreviewFrame.Size = UDim2.new(0, 190, 0, 360)
PreviewFrame.Position = UDim2.new(0.5, 285, 0.5, -180)
PreviewFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 24)
PreviewFrame.BorderColor3 = Color3.fromRGB(45, 45, 55)
PreviewFrame.BorderSizePixel = 1
PreviewFrame.Active = true
PreviewFrame.Draggable = true
PreviewFrame.Visible = false
PreviewFrame.Parent = PreviewGui
Instance.new("UICorner", PreviewFrame).CornerRadius = UDim.new(0, 8)

local PStroke = Instance.new("UIStroke")
PStroke.Color = Color3.fromRGB(60, 60, 72)
PStroke.Thickness = 1
PStroke.Parent = PreviewFrame

local PTitle = Instance.new("TextLabel")
PTitle.Size = UDim2.new(1, 0, 0, 28)
PTitle.BackgroundTransparency = 1
PTitle.Text = "ESP PREVIEW (2D)"
PTitle.TextColor3 = Color3.fromRGB(220, 220, 230)
PTitle.Font = Enum.Font.GothamBold
PTitle.TextSize = 11
PTitle.Parent = PreviewFrame

local Dummy = Instance.new("Frame")
Dummy.Size = UDim2.new(0, 110, 0, 210)
Dummy.Position = UDim2.new(0.5, -55, 0.5, -95)
Dummy.BackgroundTransparency = 1
Dummy.Parent = PreviewFrame

local function MakePart(size, pos)
    local p = Instance.new("Frame")
    p.Size = size
    p.Position = pos
    p.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
    p.BorderSizePixel = 0
    p.Parent = Dummy
    Instance.new("UICorner", p).CornerRadius = UDim.new(0, 4)
    return p
end

MakePart(UDim2.new(0, 34, 0, 34), UDim2.new(0.5, -17, 0, 10))
MakePart(UDim2.new(0, 52, 0, 76), UDim2.new(0.5, -26, 0, 48))
MakePart(UDim2.new(0, 18, 0, 72), UDim2.new(0.5, -48, 0, 48))
MakePart(UDim2.new(0, 18, 0, 72), UDim2.new(0.5, 30, 0, 48))
MakePart(UDim2.new(0, 22, 0, 76), UDim2.new(0.5, -25, 0, 128))
MakePart(UDim2.new(0, 22, 0, 76), UDim2.new(0.5, 3, 0, 128))

local PreviewBox = Instance.new("Frame")
PreviewBox.Size = UDim2.new(0, 104, 0, 202)
PreviewBox.Position = UDim2.new(0.5, -52, 0, 6)
PreviewBox.BackgroundTransparency = 1
PreviewBox.Parent = Dummy

local BoxStroke = Instance.new("UIStroke")
BoxStroke.Color = Config.ESP.Color
BoxStroke.Thickness = 1.5
BoxStroke.Parent = PreviewBox

local PreviewName = Instance.new("TextLabel")
PreviewName.Size = UDim2.new(1, 0, 0, 16)
PreviewName.Position = UDim2.new(0, 0, 0, -16)
PreviewName.BackgroundTransparency = 1
PreviewName.Text = "Target_Player"
PreviewName.TextColor3 = Color3.new(1, 1, 1)
PreviewName.Font = Enum.Font.Code
PreviewName.TextSize = 11
PreviewName.Parent = Dummy

local PreviewDist = Instance.new("TextLabel")
PreviewDist.Size = UDim2.new(1, 0, 0, 16)
PreviewDist.Position = UDim2.new(0, 0, 1, 4)
PreviewDist.BackgroundTransparency = 1
PreviewDist.Text = "[35m]"
PreviewDist.TextColor3 = Color3.fromRGB(185, 185, 200)
PreviewDist.Font = Enum.Font.Code
PreviewDist.TextSize = 11
PreviewDist.Parent = Dummy

local SkelFolder = Instance.new("Folder", Dummy)
local function MakeBone(size, pos)
    local l = Instance.new("Frame")
    l.Size = size
    l.Position = pos
    l.BackgroundColor3 = Config.ESP.Color
    l.BorderSizePixel = 0
    l.Visible = false
    l.Parent = SkelFolder
end

MakeBone(UDim2.new(0, 2, 0, 95), UDim2.new(0.5, -1, 0, 27))
MakeBone(UDim2.new(0, 78, 0, 2), UDim2.new(0.5, -39, 0, 56))
MakeBone(UDim2.new(0, 2, 0, 65), UDim2.new(0.5, -39, 0, 56))
MakeBone(UDim2.new(0, 2, 0, 65), UDim2.new(0.5, 37, 0, 56))
MakeBone(UDim2.new(0, 28, 0, 2), UDim2.new(0.5, -14, 0, 122))
MakeBone(UDim2.new(0, 2, 0, 72), UDim2.new(0.5, -14, 0, 122))
MakeBone(UDim2.new(0, 2, 0, 72), UDim2.new(0.5, 12, 0, 122))

local function RefreshVisibility()
    PreviewFrame.Visible = Config.Menu.IsOpen and IsInVisualsTab and Config.Menu.ShowPreview
    if not Config.Menu.IsOpen then
        for _, effect in ipairs(Lighting:GetChildren()) do
            if effect:IsA("BlurEffect") then
                effect.Enabled = false
            end
        end
    end
end

local function UpdatePreview()
    PreviewBox.Visible = Config.ESP.Boxes
    BoxStroke.Color = Config.ESP.Color
    PreviewName.Visible = Config.ESP.Names
    PreviewDist.Visible = Config.ESP.Distance
    for _, bone in ipairs(SkelFolder:GetChildren()) do
        bone.Visible = Config.ESP.Skeletons
        bone.BackgroundColor3 = Config.ESP.Color
    end
end

-- ══════════════════════════════
--  TWORZENIE OKNA FLUENT UI
-- ══════════════════════════════
local Window = Fluent:CreateWindow({
    Title = "cosmic.fun",
    SubTitle = "by AIwolfie | RightCtrl",
    TabWidth = 140,
    Size = UDim2.fromOffset(550, 410),
    Acrylic = false,
    Theme = "Dark",
    MinimizeKey = Enum.KeyCode.RightControl
})

local Tabs = {
    Aimbot    = Window:AddTab({ Title = "Aimbot",     Icon = "crosshair" }),
    SilentAim = Window:AddTab({ Title = "Silent Aim", Icon = "target" }),
    Visuals   = Window:AddTab({ Title = "Visuals",    Icon = "eye" }),
    Settings  = Window:AddTab({ Title = "Settings",   Icon = "settings" })
}

UserInputService.InputBegan:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.RightControl then
        Config.Menu.IsOpen = not Config.Menu.IsOpen
        RefreshVisibility()
    end
end)

-- Obiekty FOV (Drawing API)
local AimFOVCircle, SAFOVCircle
local hasDrawing = pcall(function()
    AimFOVCircle = Drawing.new("Circle")
    AimFOVCircle.Thickness = 1.5
    AimFOVCircle.Color = Config.ESP.Color
    AimFOVCircle.Filled = false
    AimFOVCircle.Visible = false
    AimFOVCircle.NumSides = 64

    SAFOVCircle = Drawing.new("Circle")
    SAFOVCircle.Thickness = 1.5
    SAFOVCircle.Color = Color3.fromRGB(255, 255, 255)
    SAFOVCircle.Filled = false
    SAFOVCircle.Visible = false
    SAFOVCircle.NumSides = 64
end)

-- ══════════════════════════════
--  ZAKŁADKA: AIMBOT
-- ══════════════════════════════
local AimMain = Tabs.Aimbot:AddSection("Główne (Trzymaj PPM)")

AimMain:AddToggle("AimEnabled", {
    Title = "Włącz Aimbot",
    Default = false,
    Callback = function(Value)
        IsInVisualsTab = false
        RefreshVisibility()
        Config.Aimbot.Enabled = Value
        if not Value then LockedTarget = nil end
    end
})

AimMain:AddDropdown("AimTarget", {
    Title = "Cel Aimbota",
    Values = {"Głowa (Head)", "Ciało (Torso)"},
    Multi = false,
    Default = 1,
    Callback = function(Value)
        Config.Aimbot.TargetPart = (Value == "Ciało (Torso)") and "HumanoidRootPart" or "Head"
    end
})

AimMain:AddToggle("AimSticky", {
    Title = "Sticky Lock (Nie gubi celu)",
    Default = true,
    Callback = function(Value) Config.Aimbot.StickyLock = Value end
})

AimMain:AddToggle("AimWall", {
    Title = "Wall Check (Ignoruje pojazdy)",
    Default = false,
    Callback = function(Value) Config.Aimbot.WallCheck = Value end
})

AimMain:AddToggle("AimTeam", {
    Title = "Team Check",
    Default = true,
    Callback = function(Value) Config.Aimbot.TeamCheck = Value end
})

local AimTuning = Tabs.Aimbot:AddSection("FOV i Czułość")

AimTuning:AddToggle("AimShowFOV", {
    Title = "Pokaż Kółko FOV",
    Default = true,
    Callback = function(Value)
        Config.Aimbot.ShowFOV = Value
        if not Value and AimFOVCircle then AimFOVCircle.Visible = false end
    end
})

AimTuning:AddSlider("AimFOV", {
    Title = "Promień FOV",
    Default = 150,
    Min = 10,
    Max = 600,
    Rounding = 0,
    Callback = function(Value)
        Config.Aimbot.FOV = Value
        if AimFOVCircle then AimFOVCircle.Radius = Value end
    end
})

AimTuning:AddSlider("AimSmooth", {
    Title = "Płynność (1 = Twardy Lock na głowę, 20 = Wolny)",
    Default = 1,
    Min = 1,
    Max = 20,
    Rounding = 0,
    Callback = function(Value) Config.Aimbot.Smoothness = Value end
})

AimTuning:AddSlider("AimPred", {
    Title = "Predykcja ruchu (0 = Dokładnie w głowę)",
    Default = 0,
    Min = 0,
    Max = 30,
    Rounding = 0,
    Callback = function(Value) Config.Aimbot.Prediction = Value / 100 end
})

-- ══════════════════════════════
--  ZAKŁADKA: SILENT AIM
-- ══════════════════════════════
local SilentMain = Tabs.SilentAim:AddSection("Silent Aim (Trafianie w zasięgu FOV)")

SilentMain:AddToggle("SilentEnabled", {
    Title = "Włącz Silent Aim",
    Default = false,
    Callback = function(Value)
        IsInVisualsTab = false
        RefreshVisibility()
        Config.SilentAim.Enabled = Value
    end
})

SilentMain:AddDropdown("SilentTarget", {
    Title = "Cel Silent Aima",
    Values = {"Głowa (Head)", "Ciało (Torso)"},
    Multi = false,
    Default = 1,
    Callback = function(Value)
        Config.SilentAim.TargetPart = (Value == "Ciało (Torso)") and "HumanoidRootPart" or "Head"
    end
})

SilentMain:AddToggle("SilentShowFOV", {
    Title = "Pokaż Kółko FOV (Silent)",
    Default = true,
    Callback = function(Value)
        Config.SilentAim.ShowFOV = Value
        if not Value and SAFOVCircle then SAFOVCircle.Visible = false end
    end
})

SilentMain:AddToggle("SilentTeam", {
    Title = "Team Check (Silent)",
    Default = true,
    Callback = function(Value) Config.SilentAim.TeamCheck = Value end
})

SilentMain:AddSlider("SilentFOV", {
    Title = "Promień FOV Silent Aim",
    Default = 150,
    Min = 10,
    Max = 600,
    Rounding = 0,
    Callback = function(Value)
        Config.SilentAim.FOV = Value
        if SAFOVCircle then SAFOVCircle.Radius = Value end
    end
})

-- ══════════════════════════════
--  ZAKŁADKA: VISUALS
-- ══════════════════════════════
local ESPSection = Tabs.Visuals:AddSection("Player ESP (Obsługa R6 i R15)")

ESPSection:AddToggle("ESPEnabled", {
    Title = "Włącz ESP",
    Default = false,
    Callback = function(Value)
        IsInVisualsTab = true
        RefreshVisibility()
        Config.ESP.Enabled = Value
    end
})

ESPSection:AddToggle("ESPBoxes", {
    Title = "2D Boxy",
    Default = true,
    Callback = function(Value)
        IsInVisualsTab = true
        RefreshVisibility()
        Config.ESP.Boxes = Value
        UpdatePreview()
    end
})

ESPSection:AddToggle("ESPSkeletons", {
    Title = "Szkielet (Skeletons)",
    Default = false,
    Callback = function(Value)
        IsInVisualsTab = true
        RefreshVisibility()
        Config.ESP.Skeletons = Value
        UpdatePreview()
    end
})

ESPSection:AddToggle("ESPNames", {
    Title = "Nicki Graczy",
    Default = true,
    Callback = function(Value)
        IsInVisualsTab = true
        RefreshVisibility()
        Config.ESP.Names = Value
        UpdatePreview()
    end
})

ESPSection:AddToggle("ESPDistance", {
    Title = "Dystans [m]",
    Default = true,
    Callback = function(Value)
        IsInVisualsTab = true
        RefreshVisibility()
        Config.ESP.Distance = Value
        UpdatePreview()
    end
})

ESPSection:AddColorpicker("ESPColor", {
    Title = "Kolor ESP i FOV",
    Default = Config.ESP.Color,
    Callback = function(Value)
        IsInVisualsTab = true
        RefreshVisibility()
        Config.ESP.Color = Value
        UpdatePreview()
        if AimFOVCircle then AimFOVCircle.Color = Value end
    end
})

-- ══════════════════════════════
--  ZAKŁADKA: SETTINGS (CONFIGS)
-- ══════════════════════════════
local PreviewToggleSection = Tabs.Settings:AddSection("Podgląd 2D")
PreviewToggleSection:AddToggle("ShowPreview", {
    Title = "Pokaż podgląd 2D w zakładce Visuals",
    Default = true,
    Callback = function(Value)
        Config.Menu.ShowPreview = Value
        RefreshVisibility()
    end
})

SaveManager:SetLibrary(Fluent)
InterfaceManager:SetLibrary(Fluent)
SaveManager:IgnoreThemeSettings()
SaveManager:SetIgnoreIndexes({})
InterfaceManager:SetFolder("cosmic.fun")
SaveManager:SetFolder("cosmic.fun/configs")
InterfaceManager:BuildInterfaceSection(Tabs.Settings)
SaveManager:BuildConfigSection(Tabs.Settings)

Window:SelectTab(1)

-- ══════════════════════════════
--  LOGIKA: WALLCHECK, AIMBOT, SILENT AIM
-- ══════════════════════════════
local function GetCenter()
    return Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
end

local function IsVisible(targetPart, targetCharacter)
    if not Config.Aimbot.WallCheck then return true end
    local origin = Camera.CFrame.Position
    local direction = targetPart.Position - origin
    local ignoreList = {LocalPlayer.Character, targetCharacter}

    local hum = targetCharacter:FindFirstChildOfClass("Humanoid")
    if hum and hum.SeatPart then
        local vehicleModel = hum.SeatPart:FindFirstAncestorOfClass("Model")
        if vehicleModel then
            table.insert(ignoreList, vehicleModel)
        else
            table.insert(ignoreList, hum.SeatPart)
        end
    end

    local rayParams = RaycastParams.new()
    rayParams.FilterDescendantsInstances = ignoreList
    rayParams.FilterType = Enum.RaycastFilterType.Exclude
    local result = workspace:Raycast(origin, direction, rayParams)
    return result == nil
end

local function IsPlayerValid(player, teamCheck, partName)
    if not player or player == LocalPlayer then return false, nil end
    if teamCheck and player.Team ~= nil and player.Team == LocalPlayer.Team then return false, nil end
    local c = player.Character
    if not c then return false, nil end
    local hum = c:FindFirstChildOfClass("Humanoid")
    local part = c:FindFirstChild(partName) or c:FindFirstChild("Head") or c:FindFirstChild("HumanoidRootPart")
    if not hum or hum.Health <= 0 or not part then return false, nil end
    return true, part
end

local function GetClosestInFOV(fov, teamCheck, targetPartName, checkWalls)
    local bestPart = nil
    local bestPlayer = nil
    local bestD = fov
    local center = GetCenter()
    local partName = targetPartName or "Head"

    for _, player in ipairs(Players:GetPlayers()) do
        local valid, targetPart = IsPlayerValid(player, teamCheck, partName)
        if not valid then continue end
        if checkWalls and not IsVisible(targetPart, player.Character) then continue end

        local sp, on = Camera:WorldToViewportPoint(targetPart.Position)
        if not on then continue end
        local d = (Vector2.new(sp.X, sp.Y) - center).Magnitude
        if d < bestD then
            bestD = d
            bestPart = targetPart
            bestPlayer = player
        end
    end
    return bestPart, bestPlayer
end

pcall(function()
    if hookmetamethod and newcclosure then
        local OldNC
        OldNC = hookmetamethod(game, "__namecall", newcclosure(function(self, ...)
            local ok, method = pcall(getnamecallmethod)
            if not ok or not Config.SilentAim.Enabled then
                return OldNC(self, ...)
            end

            if self == workspace and method == "Raycast" then
                local args = {...}
                local origin = args[1]
                local direction = args[2]
                if typeof(origin) == "Vector3" and typeof(direction) == "Vector3" then
                    local targetPart = GetClosestInFOV(Config.SilentAim.FOV, Config.SilentAim.TeamCheck, Config.SilentAim.TargetPart, false)
                    if targetPart then
                        args[2] = (targetPart.Position - origin).Unit * direction.Magnitude
                        return OldNC(self, table.unpack(args))
                    end
                end
            end

            if self == workspace and (method == "FindPartOnRay" or method == "FindPartOnRayWithIgnoreList" or method == "FindPartOnRayWithWhitelist") then
                local args = {...}
                local ray = args[1]
                if typeof(ray) == "Ray" then
                    local targetPart = GetClosestInFOV(Config.SilentAim.FOV, Config.SilentAim.TeamCheck, Config.SilentAim.TargetPart, false)
                    if targetPart then
                        local newDir = (targetPart.Position - ray.Origin).Unit * ray.Direction.Magnitude
                        args[1] = Ray.new(ray.Origin, newDir)
                        return OldNC(self, table.unpack(args))
                    end
                end
            end

            if method == "FireServer" then
                local targetPart, targetPlayer = GetClosestInFOV(Config.SilentAim.FOV, Config.SilentAim.TeamCheck, Config.SilentAim.TargetPart, false)
                if targetPart and targetPlayer then
                    local args = {...}
                    local changed = false
                    for i, a in ipairs(args) do
                        if typeof(a) == "Vector3" then
                            args[i] = targetPart.Position
                            changed = true
                        elseif typeof(a) == "CFrame" then
                            args[i] = CFrame.new(a.Position, targetPart.Position)
                            changed = true
                        elseif typeof(a) == "Ray" then
                            args[i] = Ray.new(a.Origin, (targetPart.Position - a.Origin).Unit * a.Direction.Magnitude)
                            changed = true
                        elseif typeof(a) == "Instance" then
                            if a:IsA("BasePart") then args[i] = targetPart changed = true
                            elseif a:IsA("Model") then args[i] = targetPlayer.Character changed = true
                            elseif a:IsA("Player") then args[i] = targetPlayer changed = true end
                        end
                    end
                    if changed then
                        return OldNC(self, table.unpack(args))
                    end
                end
            end

            return OldNC(self, ...)
        end))
    end
end)

-- ══════════════════════════════
--  ESP CACHE & GŁÓWNA PĘTLA RENDEROWANIA (R6 + R15)
-- ══════════════════════════════
local SKELETON_R15 = {
    {"Head","UpperTorso"}, {"UpperTorso","LowerTorso"},
    {"UpperTorso","LeftUpperArm"}, {"LeftUpperArm","LeftLowerArm"}, {"LeftLowerArm","LeftHand"},
    {"UpperTorso","RightUpperArm"}, {"RightUpperArm","RightLowerArm"}, {"RightLowerArm","RightHand"},
    {"LowerTorso","LeftUpperLeg"}, {"LeftUpperLeg","LeftLowerLeg"}, {"LeftLowerLeg","LeftFoot"},
    {"LowerTorso","RightUpperLeg"}, {"RightUpperLeg","RightLowerLeg"}, {"RightLowerLeg","RightFoot"},
}

local SKELETON_R6 = {
    {"Head", "Torso"},
    {"Torso", "Left Arm"},
    {"Torso", "Right Arm"},
    {"Torso", "Left Leg"},
    {"Torso", "Right Leg"},
}

local function GetESP(player)
    if espCache[player] then return espCache[player] end
    local boxOutline = Drawing.new("Square")
    boxOutline.Color = Color3.new(0, 0, 0)
    boxOutline.Thickness = 3
    boxOutline.Filled = false
    boxOutline.Visible = false

    local box = Drawing.new("Square")
    box.Color = Config.ESP.Color
    box.Thickness = 1
    box.Filled = false
    box.Visible = false
    
    local text = Drawing.new("Text")
    text.Size = 13
    text.Color = Color3.new(1, 1, 1)
    text.Center = true
    text.Outline = true
    text.Visible = false

    local skel = {}
    for _ = 1, #SKELETON_R15 do
        local l = Drawing.new("Line")
        l.Thickness = 1.5
        l.Color = Config.ESP.Color
        l.Visible = false
        table.insert(skel, l)
    end
    
    espCache[player] = { Outline = boxOutline, Box = box, Text = text, Skeleton = skel }
    return espCache[player]
end

local function HidePlayerESP(e)
    e.Outline.Visible = false
    e.Box.Visible = false
    e.Text.Visible = false
    for _, l in ipairs(e.Skeleton) do l.Visible = false end
end

Players.PlayerRemoving:Connect(function(p)
    if LockedTarget == p then LockedTarget = nil end
    if espCache[p] then
        pcall(function()
            espCache[p].Outline:Remove()
            espCache[p].Box:Remove()
            espCache[p].Text:Remove()
            for _, l in ipairs(espCache[p].Skeleton) do l:Remove() end
        end)
        espCache[p] = nil
    end
end)

RunService.RenderStepped:Connect(function()
    local center = GetCenter()
    if hasDrawing then
        AimFOVCircle.Position = center
        AimFOVCircle.Radius = Config.Aimbot.FOV
        AimFOVCircle.Color = Config.ESP.Color
        AimFOVCircle.Visible = Config.Aimbot.Enabled and Config.Aimbot.ShowFOV

        SAFOVCircle.Position = center
        SAFOVCircle.Radius = Config.SilentAim.FOV
        SAFOVCircle.Visible = Config.SilentAim.Enabled and Config.SilentAim.ShowFOV
    end

    -- Aimbot (Bezpośrednio w cel, bez wyprzedzania pojazdów)
    if Config.Aimbot.Enabled and UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
        local targetPart = nil

        if Config.Aimbot.StickyLock and LockedTarget then
            local valid, part = IsPlayerValid(LockedTarget, Config.Aimbot.TeamCheck, Config.Aimbot.TargetPart)
            if valid and IsVisible(part, LockedTarget.Character) then
                local sp, on = Camera:WorldToViewportPoint(part.Position)
                if on and (Vector2.new(sp.X, sp.Y) - center).Magnitude <= Config.Aimbot.FOV * 1.4 then
                    targetPart = part
                else
                    LockedTarget = nil
                end
            else
                LockedTarget = nil
            end
        end

        if not targetPart then
            local foundPart, foundPlayer = GetClosestInFOV(Config.Aimbot.FOV, Config.Aimbot.TeamCheck, Config.Aimbot.TargetPart, true)
            targetPart = foundPart
            LockedTarget = foundPlayer
        end

        if targetPart then
            local aimPos = targetPart.Position
            if Config.Aimbot.Prediction > 0 then
                local velocity = targetPart.AssemblyLinearVelocity or Vector3.zero
                aimPos = aimPos + (velocity * Config.Aimbot.Prediction)
            end

            local goalCFrame = CFrame.new(Camera.CFrame.Position, aimPos)
            if Config.Aimbot.Smoothness <= 1 then
                Camera.CFrame = goalCFrame
            else
                Camera.CFrame = Camera.CFrame:Lerp(goalCFrame, 1 / Config.Aimbot.Smoothness)
            end
        end
    else
        LockedTarget = nil
    end

    -- Renderowanie ESP
    if not hasDrawing then return end
    for _, player in ipairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end
        local e = GetESP(player)
        local char = player.Character
        if not Config.ESP.Enabled or not char then
            HidePlayerESP(e)
            continue
        end

        local hrp = char:FindFirstChild("HumanoidRootPart") or char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso")
        local hum = char:FindFirstChildOfClass("Humanoid")

        if not hrp or not hum or hum.Health <= 0 then
            HidePlayerESP(e)
            continue
        end

        local vec, onScreen = Camera:WorldToViewportPoint(hrp.Position)
        if not onScreen then
            HidePlayerESP(e)
            continue
        end

        local head = char:FindFirstChild("Head")
        local top = head and Camera:WorldToViewportPoint(head.Position + Vector3.new(0, 0.6, 0)) or Camera:WorldToViewportPoint(hrp.Position + Vector3.new(0, 2.5, 0))
        local bot = Camera:WorldToViewportPoint(hrp.Position - Vector3.new(0, 3, 0))
        local h = math.max(math.abs(top.Y - bot.Y), 12)
        local w = h * 0.55
        local boxPos = Vector2.new(vec.X - w / 2, top.Y)
        local boxSize = Vector2.new(w, h)

        if Config.ESP.Boxes then
            e.Outline.Size = boxSize
            e.Outline.Position = boxPos
            e.Outline.Visible = true

            e.Box.Size = boxSize
            e.Box.Position = boxPos
            e.Box.Color = Config.ESP.Color
            e.Box.Visible = true
        else
            e.Outline.Visible = false
            e.Box.Visible = false
        end

        local info = {}
        if Config.ESP.Names then table.insert(info, player.Name) end
        if Config.ESP.Distance and LocalPlayer.Character then
            local myRoot = LocalPlayer.Character:FindFirstChild("HumanoidRootPart") or LocalPlayer.Character:FindFirstChild("Torso")
            if myRoot then
                local dist = math.floor((myRoot.Position - hrp.Position).Magnitude * 0.28)
                table.insert(info, "[" .. dist .. "m]")
            end
        end

        if #info > 0 then
            e.Text.Text = table.concat(info, " ")
            e.Text.Position = Vector2.new(vec.X, top.Y - 16)
            e.Text.Visible = true
        else
            e.Text.Visible = false
        end

        if Config.ESP.Skeletons then
            local bones = char:FindFirstChild("UpperTorso") and SKELETON_R15 or SKELETON_R6
            for i = 1, #e.Skeleton do
                local pair = bones[i]
                local line = e.Skeleton[i]
                if pair then
                    local pA, pB = char:FindFirstChild(pair[1]), char:FindFirstChild(pair[2])
                    if pA and pB then
                        local sA, oA = Camera:WorldToViewportPoint(pA.Position)
                        local sB, oB = Camera:WorldToViewportPoint(pB.Position)
                        if oA and oB then
                            line.From = Vector2.new(sA.X, sA.Y)
                            line.To = Vector2.new(sB.X, sB.Y)
                            line.Color = Config.ESP.Color
                            line.Visible = true
                        else
                            line.Visible = false
                        end
                    else
                        line.Visible = false
                    end
                else
                    line.Visible = false
                end
            end
        else
            for _, l in ipairs(e.Skeleton) do l.Visible = false end
        end
    end
end)

Fluent:Notify({
    Title = "cosmic.fun",
    Content = "Załadowano Fluent UI! ESP (R6/R15) oraz Aimbot naprawione.",
    Duration = 4
})
