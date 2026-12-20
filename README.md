--[[
    ============================================================
    MOVEMENT CONTROL PANEL - Premium Edition
    ------------------------------------------------------------
    Localização: StarterPlayer > StarterPlayerScripts > LocalScript
    Funcionalidades: Fly (PC/Mobile), Speed Slider, Noclip
    Design: Dark Mode + Neon Roxo/Azul, Draggable, Animado
    Compatível com: PC (Teclado) e Mobile (Touch)
    ============================================================
]]

-- ============================================================
-- SERVIÇOS
-- ============================================================
local Players           = game:GetService("Players")
local UserInputService  = game:GetService("UserInputService")
local RunService        = game:GetService("RunService")
local TweenService      = game:GetService("TweenService")
local GuiService        = game:GetService("GuiService")
local ContextActionService = game:GetService("ContextActionService")
local StarterGui        = game:GetService("StarterGui")

local LocalPlayer = Players.LocalPlayer
local PlayerGui   = LocalPlayer:WaitForChild("PlayerGui")

-- ============================================================
-- TEMA / PALETA DE CORES
-- ============================================================
local Theme = {
    Background      = Color3.fromRGB(18, 18, 24),
    BackgroundAlt   = Color3.fromRGB(28, 28, 38),
    Card            = Color3.fromRGB(34, 34, 46),
    Stroke          = Color3.fromRGB(60, 60, 80),
    Text            = Color3.fromRGB(240, 240, 255),
    TextDim         = Color3.fromRGB(150, 150, 170),
    NeonPurple      = Color3.fromRGB(155, 89, 255),
    NeonBlue        = Color3.fromRGB(80, 160, 255),
    NeonCyan        = Color3.fromRGB(80, 220, 255),
    Success         = Color3.fromRGB(80, 220, 150),
    Danger          = Color3.fromRGB(255, 90, 90),
}

-- ============================================================
-- ESTADO GLOBAL
-- ============================================================
local State = {
    Flying         = false,
    Noclip         = false,
    Speed          = 16,
    DefaultSpeed   = 16,
    MaxSpeed       = 500,
    MinSpeed       = 8,
    ShowMobileKeys = true,
    SoundEnabled   = true,
    PanelOpen      = false,
    FlyVelocity    = Vector3.zero,
    FlyControls    = {},   -- mobile buttons press states
    FlySpeed       = 80,
}

-- Conexões ativas
local ActiveConnections = {}

-- ============================================================
-- UTILITÁRIOS
-- ============================================================
local function AddConnection(conn)
    table.insert(ActiveConnections, conn)
end

local function DisconnectAll()
    for _, c in ipairs(ActiveConnections) do
        pcall(function() c:Disconnect() end)
    end
    table.clear(ActiveConnections)
end

local function Create(className, props, children)
    local obj = Instance.new(className)
    for k, v in pairs(props or {}) do
        if k ~= "Parent" then obj[k] = v end
    end
    for _, child in ipairs(children or {}) do
        child.Parent = obj
    end
    if props and props.Parent then obj.Parent = props.Parent end
    return obj
end

local function Corner(parent, radius)
    return Create("UICorner", { CornerRadius = UDim.new(0, radius or 8), Parent = parent })
end

local function Stroke(parent, color, thickness, transparency)
    return Create("UIStroke", {
        Color = color or Theme.Stroke,
        Thickness = thickness or 1,
        Transparency = transparency or 0,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
        Parent = parent,
    })
end

local function Padding(parent, all)
    return Create("UIPadding", {
        PaddingTop    = UDim.new(0, all),
        PaddingBottom = UDim.new(0, all),
        PaddingLeft   = UDim.new(0, all),
        PaddingRight  = UDim.new(0, all),
        Parent = parent,
    })
end

local function Gradient(parent, color1, color2, rotation)
    return Create("UIGradient", {
        Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, color1),
            ColorSequenceKeypoint.new(1, color2),
        }),
        Rotation = rotation or 45,
        Parent = parent,
    })
end

local function Tween(obj, time, props, style, dir)
    local info = TweenInfo.new(
        time or 0.2,
        style or Enum.EasingStyle.Quad,
        dir or Enum.EasingDirection.Out
    )
    local t = TweenService:Create(obj, info, props)
    t:Play()
    return t
end

-- ============================================================
-- PERSONAGEM / HUMANOID
-- ============================================================
local function GetCharacter()
    return LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
end

local function GetHumanoid()
    local char = LocalPlayer.Character
    if not char then return nil end
    return char:FindFirstChildOfClass("Humanoid")
end

local function GetRoot()
    local char = LocalPlayer.Character
    if not char then return nil end
    return char:FindFirstChild("HumanoidRootPart")
end

-- Aplica velocidade (funciona em qualquer estado)
local function ApplySpeed()
    local hum = GetHumanoid()
    if hum then
        hum.WalkSpeed = State.Speed
    end
end

-- ============================================================
-- FLY - LÓGICA
-- ============================================================
local flyBodyVelocity
local flyBodyGyro

local function StopFlyBodyMovers()
    if flyBodyVelocity then flyBodyVelocity:Destroy(); flyBodyVelocity = nil end
    if flyBodyGyro then flyBodyGyro:Destroy(); flyBodyGyro = nil end
end

local function StartFly()
    local char = GetCharacter()
    local root = GetRoot()
    local hum  = GetHumanoid()
    if not root or not hum then return end

    -- Desativa física padrão
    hum.PlatformStand = true

    -- Cria BodyVelocity + BodyGyro
    flyBodyVelocity = Instance.new("BodyVelocity")
    flyBodyVelocity.MaxForce = Vector3.new(1e5, 1e5, 1e5)
    flyBodyVelocity.Velocity = Vector3.zero
    flyBodyVelocity.Parent   = root

    flyBodyGyro = Instance.new("BodyGyro")
    flyBodyGyro.MaxTorque = Vector3.new(1e5, 1e5, 1e5)
    flyBodyGyro.P = 1e4
    flyBodyGyro.D = 500
    flyBodyGyro.CFrame = root.CFrame
    flyBodyGyro.Parent = root

    -- Loop de movimento
    local conn
    conn = RunService.Heartbeat:Connect(function()
        if not State.Flying then
            conn:Disconnect()
            return
        end
        local r = GetRoot()
        local h = GetHumanoid()
        if not r or not h then return end

        local camera = workspace.CurrentCamera
        if not camera then return end

        local moveDir = Vector3.zero

        -- ============ CONTROLES PC ============
        if UserInputService:GetFocusedTextBox() == nil then
            if UserInputService:IsKeyDown(Enum.KeyCode.W) then moveDir += camera.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then moveDir -= camera.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then moveDir -= camera.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then moveDir += camera.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then moveDir += Vector3.new(0, 1, 0) end
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then moveDir -= Vector3.new(0, 1, 0) end
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then
                moveDir *= 2.5  -- Boost ao correr
            end
        end

        -- ============ CONTROLES MOBILE ============
        for key, pressed in pairs(State.FlyControls) do
            if pressed then
                if key == "Up"    then moveDir += camera.CFrame.LookVector end
                if key == "Down"  then moveDir -= camera.CFrame.LookVector end
                if key == "Left"  then moveDir -= camera.CFrame.RightVector end
                if key == "Right" then moveDir += camera.CFrame.RightVector end
                if key == "Jump"  then moveDir += Vector3.new(0, 1, 0) end
                if key == "Crouch" then moveDir -= Vector3.new(0, 1, 0) end
            end
        end

        if moveDir.Magnitude > 0 then
            moveDir = moveDir.Unit * State.FlySpeed
        end

        State.FlyVelocity = State.FlyVelocity:Lerp(moveDir, 0.25)
        flyBodyVelocity.Velocity = State.FlyVelocity
        flyBodyGyro.CFrame = CFrame.new(r.Position) * (camera.CFrame - camera.CFrame.Position)
    end)
    AddConnection(conn)
end

local function StopFly()
    StopFlyBodyMovers()
    local hum = GetHumanoid()
    if hum then
        hum.PlatformStand = false
    end
    State.FlyVelocity = Vector3.zero
    State.FlyControls = {}
end

-- ============================================================
-- NOCLIP - LÓGICA
-- ============================================================
local noclipConn

local function StartNoclip()
    if noclipConn then return end
    noclipConn = RunService.Stepped:Connect(function()
        if not State.Noclip then return end
        local char = LocalPlayer.Character
        if not char then return end
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end)
    AddConnection(noclipConn)
end

local function StopNoclip()
    if noclipConn then
        noclipConn:Disconnect()
        noclipConn = nil
    end
    local char = LocalPlayer.Character
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            part.CanCollide = true
        end
    end
end

-- ============================================================
-- APLICAÇÃO DE SPEED (real-time)
-- ============================================================
local function SetSpeed(value)
    value = math.clamp(math.floor(value + 0.5), State.MinSpeed, State.MaxSpeed)
    State.Speed = value
    ApplySpeed()
end

-- ============================================================
-- LIMPEZA NO RESPAWN
-- ============================================================
local function ResetEverything()
    State.Flying = false
    State.Noclip = false
    State.FlyVelocity = Vector3.zero
    State.FlyControls = {}
    StopFlyBodyMovers()
    if noclipConn then noclipConn:Disconnect(); noclipConn = nil end
    -- Não resetamos o Speed escolhido pelo usuário.
    task.wait(0.2)
    ApplySpeed()
end

LocalPlayer.CharacterAdded:Connect(function(char)
    ResetEverything()
    char:WaitForChild("Humanoid", 5)
    task.wait(0.3)
    ApplySpeed()
end)

-- ============================================================
-- CONSTRUÇÃO DA GUI
-- ============================================================
local ScreenGui = Create("ScreenGui", {
    Name = "MovementPanelGui",
    ResetOnSpawn = false,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    IgnoreGuiInset = true,
    DisplayOrder = 10,
    Parent = PlayerGui,
})

-- ============================================================
-- BOTÃO FLUTUANTE (toggle do painel)
-- ============================================================
local ToggleButton = Create("TextButton", {
    Name = "ToggleButton",
    Parent = ScreenGui,
    Size = UDim2.new(0, 58, 0, 58),
    Position = UDim2.new(0, 20, 0.5, -29),
    BackgroundColor3 = Theme.Background,
    Text = "☰",
    TextColor3 = Theme.NeonPurple,
    TextSize = 26,
    Font = Enum.Font.GothamBold,
    AutoButtonColor = false,
    BorderSizePixel = 0,
    ZIndex = 5,
})
Corner(ToggleButton, 16)
Stroke(ToggleButton, Theme.NeonPurple, 2)
Gradient(ToggleButton, Theme.Background, Theme.BackgroundAlt, 135)

-- Sombra fake (imagem)
Create("ImageLabel", {
    Parent = ToggleButton,
    Size = UDim2.new(1, 20, 1, 20),
    Position = UDim2.new(0, -10, 0, -10),
    BackgroundTransparency = 1,
    Image = "rbxassetid://5028857084",
    ImageColor3 = Color3.new(0, 0, 0),
    ImageTransparency = 0.6,
    ScaleType = Enum.ScaleType.Slice,
    SliceCenter = Rect.new(24, 24, 276, 276),
    ZIndex = 0,
})

-- ============================================================
-- PAINEL PRINCIPAL
-- ============================================================
local Panel = Create("Frame", {
    Name = "MainPanel",
    Parent = ScreenGui,
    Size = UDim2.new(0, 380, 0, 480),
    Position = UDim2.new(0.5, -190, 0.5, -240),
    BackgroundColor3 = Theme.Background,
    BorderSizePixel = 0,
    ClipsDescendants = true,
    Visible = false,
    ZIndex = 3,
})
Corner(Panel, 18)
Stroke(Panel, Theme.NeonPurple, 2)
Gradient(Panel, Theme.Background, Theme.BackgroundAlt, 145)

-- Sombra do painel
Create("ImageLabel", {
    Parent = Panel,
    Size = UDim2.new(1, 30, 1, 30),
    Position = UDim2.new(0, -15, 0, -15),
    BackgroundTransparency = 1,
    Image = "rbxassetid://5028857084",
    ImageColor3 = Color3.new(0, 0, 0),
    ImageTransparency = 0.4,
    ScaleType = Enum.ScaleType.Slice,
    SliceCenter = Rect.new(24, 24, 276, 276),
    ZIndex = 1,
})

-- ============================================================
-- HEADER
-- ============================================================
local Header = Create("Frame", {
    Name = "Header",
    Parent = Panel,
    Size = UDim2.new(1, 0, 0, 56),
    BackgroundTransparency = 1,
    ZIndex = 4,
})
Padding(Header, 0)

local TitleDot = Create("Frame", {
    Parent = Header,
    Size = UDim2.new(0, 10, 0, 10),
    Position = UDim2.new(0, 20, 0.5, -5),
    BackgroundColor3 = Theme.NeonPurple,
    BorderSizePixel = 0,
    ZIndex = 5,
})
Corner(TitleDot, 5)
Gradient(TitleDot, Theme.NeonPurple, Theme.NeonBlue, 45)
Create("UIStroke", { Color = Theme.NeonPurple, Thickness = 1, Transparency = 0.6, Parent = TitleDot })

local Title = Create("TextLabel", {
    Parent = Header,
    Size = UDim2.new(1, -80, 1, 0),
    Position = UDim2.new(0, 42, 0, 0),
    BackgroundTransparency = 1,
    Text = "MOVEMENT PANEL",
    TextColor3 = Theme.Text,
    TextSize = 16,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 5,
})

local CloseButton = Create("TextButton", {
    Parent = Header,
    Size = UDim2.new(0, 32, 0, 32),
    Position = UDim2.new(1, -44, 0.5, -16),
    BackgroundColor3 = Theme.Card,
    Text = "✕",
    TextColor3 = Theme.Danger,
    TextSize = 18,
    Font = Enum.Font.GothamBold,
    AutoButtonColor = false,
    BorderSizePixel = 0,
    ZIndex = 5,
})
Corner(CloseButton, 8)
Stroke(CloseButton, Theme.Danger, 1, 0.6)

-- ============================================================
-- LINHA SEPARADORA
-- ============================================================
Create("Frame", {
    Parent = Panel,
    Size = UDim2.new(1, -32, 0, 1),
    Position = UDim2.new(0, 16, 0, 56),
    BackgroundColor3 = Theme.Stroke,
    BorderSizePixel = 0,
    ZIndex = 4,
})

-- ============================================================
-- TABS
-- ============================================================
local TabBar = Create("Frame", {
    Name = "TabBar",
    Parent = Panel,
    Size = UDim2.new(1, -32, 0, 42),
    Position = UDim2.new(0, 16, 0, 68),
    BackgroundColor3 = Theme.BackgroundAlt,
    BorderSizePixel = 0,
    ZIndex = 4,
})
Corner(TabBar, 10)

local tabButtons = {}
local tabPages   = {}

local function CreateTab(name, order, icon)
    local btn = Create("TextButton", {
        Parent = TabBar,
        Size = UDim2.new(1/3, -4, 1, 0),
        Position = UDim2.new((order-1)/3, 2, 0, 0),
        BackgroundColor3 = Theme.BackgroundAlt,
        BackgroundTransparency = 1,
        Text = "  " .. icon .. "  " .. name,
        TextColor3 = Theme.TextDim,
        TextSize = 14,
        Font = Enum.Font.GothamMedium,
        AutoButtonColor = false,
        BorderSizePixel = 0,
        ZIndex = 5,
    })
    Corner(btn, 8)
    tabButtons[name] = btn
    return btn
end

CreateTab("Movement", 1, "🚀")
CreateTab("Speed",    2, "⚡")
CreateTab("Settings", 3, "⚙")

-- Indicador deslizante da tab ativa
local TabIndicator = Create("Frame", {
    Parent = TabBar,
    Size = UDim2.new(1/3, -8, 1, -8),
    Position = UDim2.new(0, 4, 0, 4),
    BackgroundColor3 = Theme.NeonPurple,
    BorderSizePixel = 0,
    ZIndex = 4,
})
Corner(TabIndicator, 8)
Gradient(TabIndicator, Theme.NeonPurple, Theme.NeonBlue, 45)
Create("UIStroke", { Color = Theme.NeonPurple, Thickness = 1, Transparency = 0.5, Parent = TabIndicator })

-- ============================================================
-- CONTEÚDO DAS TABS
-- ============================================================
local ContentArea = Create("Frame", {
    Parent = Panel,
    Size = UDim2.new(1, -32, 1, -132),
    Position = UDim2.new(0, 16, 0, 122),
    BackgroundTransparency = 1,
    ZIndex = 4,
})

local function CreatePage(name)
    local page = Create("Frame", {
        Name = "Page_" .. name,
        Parent = ContentArea,
        Size = UDim2.new(1, 0, 1, 0),
        BackgroundTransparency = 1,
        Visible = false,
        ZIndex = 5,
    })
    tabPages[name] = page
    return page
end

local PageMovement = CreatePage("Movement")
local PageSpeed    = CreatePage("Speed")
local PageSettings = CreatePage("Settings")

-- ============================================================
-- COMPONENTES REUTILIZÁVEIS
-- ============================================================

-- Cartão de função (com botão toggle)
local function CreateFeatureCard(parent, title, desc, y, callback)
    local card = Create("Frame", {
        Parent = parent,
        Size = UDim2.new(1, 0, 0, 76),
        Position = UDim2.new(0, 0, 0, y),
        BackgroundColor3 = Theme.Card,
        BorderSizePixel = 0,
        ZIndex = 5,
    })
    Corner(card, 12)
    Stroke(card, Theme.Stroke, 1, 0.4)
    Create("UIGradient", {
        Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, Theme.Card),
            ColorSequenceKeypoint.new(1, Theme.BackgroundAlt),
        }),
        Rotation = 135,
        Parent = card,
    })

    local tLbl = Create("TextLabel", {
        Parent = card,
        Size = UDim2.new(1, -100, 0, 24),
        Position = UDim2.new(0, 16, 0, 14),
        BackgroundTransparency = 1,
        Text = title,
        TextColor3 = Theme.Text,
        TextSize = 15,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left,
        ZIndex = 6,
    })
    local dLbl = Create("TextLabel", {
        Parent = card,
        Size = UDim2.new(1, -100, 0, 18),
        Position = UDim2.new(0, 16, 0, 42),
        BackgroundTransparency = 1,
        Text = desc,
        TextColor3 = Theme.TextDim,
        TextSize = 12,
        Font = Enum.Font.Gotham,
        TextXAlignment = Enum.TextXAlignment.Left,
        ZIndex = 6,
    })

    -- Toggle pill
    local switchBg = Create("Frame", {
        Parent = card,
        Size = UDim2.new(0, 56, 0, 30),
        Position = UDim2.new(1, -70, 0.5, -15),
        BackgroundColor3 = Theme.BackgroundAlt,
        BorderSizePixel = 0,
        ZIndex = 6,
    })
    Corner(switchBg, 15)
    local switchStroke = Stroke(switchBg, Theme.Stroke, 1, 0.3)

    local switchKnob = Create("Frame", {
        Parent = switchBg,
        Size = UDim2.new(0, 24, 0, 24),
        Position = UDim2.new(0, 3, 0.5, -12),
        BackgroundColor3 = Theme.TextDim,
        BorderSizePixel = 0,
        ZIndex = 7,
    })
    Corner(switchKnob, 12)

    -- Indicator de estado (barra lateral neon)
    local indicator = Create("Frame", {
        Parent = card,
        Size = UDim2.new(0, 4, 1, -16),
        Position = UDim2.new(0, 0, 0, 8),
        BackgroundColor3 = Theme.NeonPurple,
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ZIndex = 6,
    })
    Corner(indicator, 2)

    -- Botão clicável (área toda)
    local clickArea = Create("TextButton", {
        Parent = card,
        Size = UDim2.new(1, 0, 1, 0),
        BackgroundTransparency = 1,
        Text = "",
        ZIndex = 8,
    })

    local isOn = false

    local function UpdateVisual()
        if isOn then
            Tween(switchBg, 0.2, { BackgroundColor3 = Theme.NeonPurple })
            Tween(switchKnob, 0.2, { Position = UDim2.new(0, 29, 0.5, -12), BackgroundColor3 = Theme.Text })
            Tween(indicator, 0.2, { BackgroundTransparency = 0 })
            Tween(switchStroke, 0.2, { Color = Theme.NeonPurple, Transparency = 0 })
        else
            Tween(switchBg, 0.2, { BackgroundColor3 = Theme.BackgroundAlt })
            Tween(switchKnob, 0.2, { Position = UDim2.new(0, 3, 0.5, -12), BackgroundColor3 = Theme.TextDim })
            Tween(indicator, 0.2, { BackgroundTransparency = 1 })
            Tween(switchStroke, 0.2, { Color = Theme.Stroke, Transparency = 0.3 })
        end
    end

    clickArea.Activated:Connect(function()
        isOn = not isOn
        UpdateVisual()
        if callback then callback(isOn) end
    end)

    return card, function(v) isOn = v; UpdateVisual() end, function() return isOn end
end

-- ============================================================
-- PÁGINA MOVEMENT
-- ============================================================
local _, setFlyVisual, getFlyState = CreateFeatureCard(
    PageMovement,
    "FLY",
    "Voe livremente pelo mapa",
    0,
    function(on)
        State.Flying = on
        if on then StartFly() else StopFly() end
    end
)

local _, setNoclipVisual, getNoclipState = CreateFeatureCard(
    PageMovement,
    "NOCLIP",
    "Atravesse paredes e objetos",
    92,
    function(on)
        State.Noclip = on
        if on then StartNoclip() else StopNoclip() end
    end
)

-- Info Card
local InfoCard = Create("Frame", {
    Parent = PageMovement,
    Size = UDim2.new(1, 0, 0, 94),
    Position = UDim2.new(0, 0, 0, 184),
    BackgroundColor3 = Theme.Card,
    BorderSizePixel = 0,
    ZIndex = 5,
})
Corner(InfoCard, 12)
Stroke(InfoCard, Theme.Stroke, 1, 0.4)

Create("TextLabel", {
    Parent = InfoCard,
    Size = UDim2.new(1, -24, 0, 20),
    Position = UDim2.new(0, 12, 0, 10),
    BackgroundTransparency = 1,
    Text = "💡 CONTROLES DE VOO",
    TextColor3 = Theme.NeonCyan,
    TextSize = 12,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 6,
})

Create("TextLabel", {
    Parent = InfoCard,
    Size = UDim2.new(1, -24, 0, 58),
    Position = UDim2.new(0, 12, 0, 30),
    BackgroundTransparency = 1,
    Text = "PC: W A S D  •  Space = Subir  •  Ctrl = Descer  •  Shift = Boost\nMobile: use os botões na tela (aparecem ao ativar o Fly)",
    TextColor3 = Theme.TextDim,
    TextSize = 11,
    Font = Enum.Font.Gotham,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Top,
    TextWrapped = true,
    ZIndex = 6,
})

-- ============================================================
-- PÁGINA SPEED
-- ============================================================
local SpeedCard = Create("Frame", {
    Parent = PageSpeed,
    Size = UDim2.new(1, 0, 0, 160),
    Position = UDim2.new(0, 0, 0, 0),
    BackgroundColor3 = Theme.Card,
    BorderSizePixel = 0,
    ZIndex = 5,
})
Corner(SpeedCard, 12)
Stroke(SpeedCard, Theme.Stroke, 1, 0.4)
Create("UIGradient", {
    Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Theme.Card),
        ColorSequenceKeypoint.new(1, Theme.BackgroundAlt),
    }),
    Rotation = 135,
    Parent = SpeedCard,
})

Create("TextLabel", {
    Parent = SpeedCard,
    Size = UDim2.new(1, -24, 0, 20),
    Position = UDim2.new(0, 12, 0, 12),
    BackgroundTransparency = 1,
    Text = "VELOCIDADE ATUAL",
    TextColor3 = Theme.TextDim,
    TextSize = 11,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 6,
})

local SpeedValueLabel = Create("TextLabel", {
    Parent = SpeedCard,
    Size = UDim2.new(0, 120, 0, 40),
    Position = UDim2.new(0, 12, 0, 32),
    BackgroundTransparency = 1,
    Text = tostring(State.Speed),
    TextColor3 = Theme.NeonPurple,
    TextSize = 32,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 6,
})

Create("TextLabel", {
    Parent = SpeedCard,
    Size = UDim2.new(0, 60, 0, 20),
    Position = UDim2.new(0, 118, 0, 44),
    BackgroundTransparency = 1,
    Text = "studs/s",
    TextColor3 = Theme.TextDim,
    TextSize = 12,
    Font = Enum.Font.Gotham,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 6,
})

-- ===== SLIDER =====
local SliderBg = Create("Frame", {
    Parent = SpeedCard,
    Size = UDim2.new(1, -24, 0, 10),
    Position = UDim2.new(0, 12, 0, 92),
    BackgroundColor3 = Theme.BackgroundAlt,
    BorderSizePixel = 0,
    ZIndex = 6,
})
Corner(SliderBg, 5)
Stroke(SliderBg, Theme.Stroke, 1, 0.5)

local SliderFill = Create("Frame", {
    Parent = SliderBg,
    Size = UDim2.new(0, 0, 1, 0),
    BackgroundColor3 = Theme.NeonPurple,
    BorderSizePixel = 0,
    ZIndex = 7,
})
Corner(SliderFill, 5)
Gradient(SliderFill, Theme.NeonPurple, Theme.NeonBlue, 0)

local SliderKnob = Create("Frame", {
    Parent = SliderBg,
    Size = UDim2.new(0, 22, 0, 22),
    Position = UDim2.new(0, 0, 0.5, -11),
    BackgroundColor3 = Theme.Text,
    BorderSizePixel = 0,
    ZIndex = 8,
})
Corner(SliderKnob, 11)
Create("UIStroke", { Color = Theme.NeonPurple, Thickness = 2, Parent = SliderKnob })

-- Labels min/max
Create("TextLabel", {
    Parent = SpeedCard,
    Size = UDim2.new(0, 50, 0, 16),
    Position = UDim2.new(0, 12, 0, 110),
    BackgroundTransparency = 1,
    Text = "MIN " .. State.MinSpeed,
    TextColor3 = Theme.TextDim,
    TextSize = 10,
    Font = Enum.Font.Gotham,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 6,
})
Create("TextLabel", {
    Parent = SpeedCard,
    Size = UDim2.new(0, 80, 0, 16),
    Position = UDim2.new(1, -92, 0, 110),
    BackgroundTransparency = 1,
    Text = "MAX " .. State.MaxSpeed,
    TextColor3 = Theme.TextDim,
    TextSize = 10,
    Font = Enum.Font.Gotham,
    TextXAlignment = Enum.TextXAlignment.Right,
    ZIndex = 6,
})

-- Botão Reset
local ResetSpeedBtn = Create("TextButton", {
    Parent = SpeedCard,
    Size = UDim2.new(0, 130, 0, 30),
    Position = UDim2.new(0.5, -65, 0, 128),
    BackgroundColor3 = Theme.BackgroundAlt,
    Text = "↺  Resetar (" .. State.DefaultSpeed .. ")",
    TextColor3 = Theme.Text,
    TextSize = 12,
    Font = Enum.Font.GothamMedium,
    AutoButtonColor = false,
    BorderSizePixel = 0,
    ZIndex = 6,
})
Corner(ResetSpeedBtn, 8)
Stroke(ResetSpeedBtn, Theme.NeonPurple, 1, 0.4)

-- ===== PRESETS =====
Create("TextLabel", {
    Parent = PageSpeed,
    Size = UDim2.new(1, 0, 0, 18),
    Position = UDim2.new(0, 4, 0, 176),
    BackgroundTransparency = 1,
    Text = "PRESETS RÁPIDOS",
    TextColor3 = Theme.TextDim,
    TextSize = 11,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 5,
})

local presetValues = {
    { name = "Lento",  value = 16,  color = Theme.NeonCyan },
    { name = "Médio",  value = 60,  color = Theme.NeonBlue },
    { name = "Rápido", value = 150, color = Theme.NeonPurple },
    { name = "Turbo",  value = 300, color = Theme.Danger },
}

local function UpdateSliderVisual()
    local ratio = (State.Speed - State.MinSpeed) / (State.MaxSpeed - State.MinSpeed)
    ratio = math.clamp(ratio, 0, 1)
    SliderFill.Size = UDim2.new(ratio, 0, 1, 0)
    SliderKnob.Position = UDim2.new(ratio, -11, 0.5, -11)
    SpeedValueLabel.Text = tostring(State.Speed)
end

for i, preset in ipairs(presetValues) do
    local btn = Create("TextButton", {
        Parent = PageSpeed,
        Size = UDim2.new(0.25, -6, 0, 52),
        Position = UDim2.new((i-1)*0.25, (i-1)*6 + 3, 0, 200),
        BackgroundColor3 = Theme.Card,
        Text = "",
        AutoButtonColor = false,
        BorderSizePixel = 0,
        ZIndex = 5,
    })
    Corner(btn, 10)
    Stroke(btn, preset.color, 1, 0.5)

    Create("TextLabel", {
        Parent = btn,
        Size = UDim2.new(1, 0, 0.55, 0),
        Position = UDim2.new(0, 0, 0, 0),
        BackgroundTransparency = 1,
        Text = preset.name,
        TextColor3 = preset.color,
        TextSize = 13,
        Font = Enum.Font.GothamBold,
        ZIndex = 6,
    })
    Create("TextLabel", {
        Parent = btn,
        Size = UDim2.new(1, 0, 0.35, 0),
        Position = UDim2.new(0, 0, 0.55, 0),
        BackgroundTransparency = 1,
        Text = tostring(preset.value),
        TextColor3 = Theme.TextDim,
        TextSize = 11,
        Font = Enum.Font.Gotham,
        ZIndex = 6,
    })

    btn.Activated:Connect(function()
        SetSpeed(preset.value)
        UpdateSliderVisual()
    end)
end

-- Interação com slider (PC + Mobile)
local function HandleSliderInput(input)
    local posX = input.Position.X
    local absPos = SliderBg.AbsolutePosition.X
    local absSize = SliderBg.AbsoluteSize.X
    local ratio = math.clamp((posX - absPos) / absSize, 0, 1)
    local value = State.MinSpeed + (State.MaxSpeed - State.MinSpeed) * ratio
    SetSpeed(value)
    UpdateSliderVisual()
end

SliderBg.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        HandleSliderInput(input)
        local moveConn
        moveConn = UserInputService.InputChanged:Connect(function(inp)
            if inp == input or inp.UserInputType == Enum.UserInputType.MouseMovement
            or inp.UserInputType == Enum.UserInputType.Touch then
                HandleSliderInput(inp)
            end
        end)
        local endConn
        endConn = UserInputService.InputEnded:Connect(function(inp)
            if inp == input then
                moveConn:Disconnect()
                endConn:Disconnect()
            end
        end)
    end
end)

ResetSpeedBtn.Activated:Connect(function()
    SetSpeed(State.DefaultSpeed)
    UpdateSliderVisual()
end)

-- Hover feedback
ResetSpeedBtn.MouseEnter:Connect(function()
    Tween(ResetSpeedBtn, 0.15, { BackgroundColor3 = Theme.NeonPurple })
end)
ResetSpeedBtn.MouseLeave:Connect(function()
    Tween(ResetSpeedBtn, 0.15, { BackgroundColor3 = Theme.BackgroundAlt })
end)

-- ============================================================
-- PÁGINA SETTINGS
-- ============================================================

-- Toggle: mostrar botões mobile
local _, setMobileVisVisual = CreateFeatureCard(
    PageSettings,
    "BOTÕES MOBILE",
    "Mostrar controles na tela (mobile)",
    0,
    function(on)
        State.ShowMobileKeys = on
        if MobileControls then MobileControls.Visible = on and State.Flying end
    end
)

-- Toggle: som
local _, setSoundVisual = CreateFeatureCard(
    PageSettings,
    "EFEITOS SONOROS",
    "Feedback sonoro ao ativar funções",
    92,
    function(on)
        State.SoundEnabled = on
    end
)

-- Card: info/sobre
local AboutCard = Create("Frame", {
    Parent = PageSettings,
    Size = UDim2.new(1, 0, 0, 100),
    Position = UDim2.new(0, 0, 0, 184),
    BackgroundColor3 = Theme.Card,
    BorderSizePixel = 0,
    ZIndex = 5,
})
Corner(AboutCard, 12)
Stroke(AboutCard, Theme.Stroke, 1, 0.4)
Create("UIGradient", {
    Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Theme.NeonPurple),
        ColorSequenceKeypoint.new(1, Theme.NeonBlue),
    }),
    Rotation = 135,
    Transparency = NumberSequence.new(0.85),
    Parent = AboutCard,
})

Create("TextLabel", {
    Parent = AboutCard,
    Size = UDim2.new(1, -24, 0, 22),
    Position = UDim2.new(0, 12, 0, 12),
    BackgroundTransparency = 1,
    Text = "✨ MOVEMENT PANEL v1.0",
    TextColor3 = Theme.Text,
    TextSize = 13,
    Font = Enum.Font.GothamBold,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 6,
})

Create("TextLabel", {
    Parent = AboutCard,
    Size = UDim2.new(1, -24, 0, 60),
    Position = UDim2.new(0, 12, 0, 36),
    BackgroundTransparency = 1,
    Text = "Painel premium de movimentação.\nCompatível com PC e Mobile.\nArraste pelo Header para mover.",
    TextColor3 = Theme.TextDim,
    TextSize = 11,
    Font = Enum.Font.Gotham,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Top,
    TextWrapped = true,
    ZIndex = 6,
})

-- ============================================================
-- CONTROLES MOBILE DE VOO (na tela)
-- ============================================================
local MobileControls = Create("Frame", {
    Name = "MobileFlyControls",
    Parent = ScreenGui,
    Size = UDim2.new(0, 180, 0, 180),
    Position = UDim2.new(1, -200, 1, -200),
    BackgroundTransparency = 1,
    Visible = false,
    ZIndex = 15,
})

local function CreateFlyKey(name, pos, text, size)
    local btn = Create("TextButton", {
        Parent = MobileControls,
        Size = UDim2.new(0, size or 54, 0, size or 54),
        Position = pos,
        BackgroundColor3 = Theme.Background,
        BackgroundTransparency = 0.25,
        Text = text,
        TextColor3 = Theme.NeonPurple,
        TextSize = 22,
        Font = Enum.Font.GothamBold,
        AutoButtonColor = false,
        BorderSizePixel = 0,
        ZIndex = 16,
    })
    Corner(btn, 27)
    Stroke(btn, Theme.NeonPurple, 1.5, 0.3)
    Gradient(btn, Theme.Background, Theme.BackgroundAlt, 45)

    btn.MouseButton1Down:Connect(function()
        State.FlyControls[name] = true
        Tween(btn, 0.1, { BackgroundColor3 = Theme.NeonPurple, TextColor3 = Theme.Text })
    end)
    btn.MouseButton1Up:Connect(function()
        State.FlyControls[name] = false
        Tween(btn, 0.1, { BackgroundColor3 = Theme.Background, TextColor3 = Theme.NeonPurple })
    end)
    btn.MouseLeave:Connect(function()
        State.FlyControls[name] = false
        Tween(btn, 0.1, { BackgroundColor3 = Theme.Background, TextColor3 = Theme.NeonPurple })
    end)
    return btn
end

CreateFlyKey("Up",    UDim2.new(0, 63, 0, 0),   "▲")
CreateFlyKey("Down",  UDim2.new(0, 63, 0, 126), "▼")
CreateFlyKey("Left",  UDim2.new(0, 0,  0, 63),  "◀")
CreateFlyKey("Right", UDim2.new(0, 126, 0, 63),"▶")
CreateFlyKey("Jump",  UDim2.new(0, 63, 0, 63),  "↑", 60)
CreateFlyKey("Crouch",UDim2.new(1, 8, 1, 8),   "↓", 54)

-- ============================================================
-- SISTEMA DE TABS
-- ============================================================
local function SwitchTab(name)
    for tabName, page in pairs(tabPages) do
        page.Visible = (tabName == name)
    end
    for tabName, btn in pairs(tabButtons) do
        if tabName == name then
            Tween(btn, 0.2, { TextColor3 = Theme.Text })
        else
            Tween(btn, 0.2, { TextColor3 = Theme.TextDim })
        end
    end
    local idx = ({Movement = 0, Speed = 1, Settings = 2})[name] or 0
    Tween(TabIndicator, 0.25, {
        Position = UDim2.new(idx/3, 4, 0, 4)
    }, Enum.EasingStyle.Quart, Enum.EasingDirection.Out)
end

for name, btn in pairs(tabButtons) do
    btn.Activated:Connect(function() SwitchTab(name) end)
end

SwitchTab("Movement")

-- ============================================================
-- DRAGGABLE (painel)
-- ============================================================
local function MakeDraggable(handle, target)
    local dragging = false
    local dragStart, startPos

    handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos  = target.Position
            local conn
            conn = UserInputService.InputChanged:Connect(function(inp)
                if inp.UserInputType == Enum.UserInputType.MouseMovement
                or inp.UserInputType == Enum.UserInputType.Touch then
                    local delta = inp.Position - dragStart
                    target.Position = UDim2.new(
                        startPos.X.Scale, startPos.X.Offset + delta.X,
                        startPos.Y.Scale, startPos.Y.Offset + delta.Y
                    )
                end
            end)
            local endConn
            endConn = UserInputService.InputEnded:Connect(function(inp)
                if inp == input or inp.UserInputType == Enum.UserInputType.MouseButton1
                or inp.UserInputType == Enum.UserInputType.Touch then
                    dragging = false
                    conn:Disconnect()
                    endConn:Disconnect()
                end
            end)
        end
    end)
end

MakeDraggable(Header, Panel)

-- ============================================================
-- ABRIR / FECHAR PAINEL (com animação)
-- ============================================================
local function OpenPanel()
    State.PanelOpen = true
    Panel.Visible = true
    Panel.Size = UDim2.new(0, 380, 0, 1)
    Panel.BackgroundTransparency = 1
    -- Calcula centro visual
    Tween(Panel, 0.28, {
        Size = UDim2.new(0, 380, 0, 480),
        BackgroundTransparency = 0,
    }, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
end

local function ClosePanel()
    State.PanelOpen = false
    Tween(Panel, 0.2, {
        Size = UDim2.new(0, 380, 0, 1),
        BackgroundTransparency = 1,
    }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
    task.delay(0.2, function()
        if not State.PanelOpen then Panel.Visible = false end
    end)
end

ToggleButton.Activated:Connect(function()
    if State.PanelOpen then ClosePanel() else OpenPanel() end
    -- efeito de "pulso"
    Tween(ToggleButton, 0.1, { Size = UDim2.new(0, 52, 0, 52) })
    task.wait(0.1)
    Tween(ToggleButton, 0.15, { Size = UDim2.new(0, 58, 0, 58) }, Enum.EasingStyle.Back)
end)

CloseButton.Activated:Connect(ClosePanel)

CloseButton.MouseEnter:Connect(function()
    Tween(CloseButton, 0.15, { BackgroundColor3 = Theme.Danger, TextColor3 = Theme.Text })
end)
CloseButton.MouseLeave:Connect(function()
    Tween(CloseButton, 0.15, { BackgroundColor3 = Theme.Card, TextColor3 = Theme.Danger })
end)

-- Hover no toggle button
ToggleButton.MouseEnter:Connect(function()
    Tween(ToggleButton, 0.15, { Size = UDim2.new(0, 62, 0, 62) })
end)
ToggleButton.MouseLeave:Connect(function()
    Tween(ToggleButton, 0.15, { Size = UDim2.new(0, 58, 0, 58) })
end)

-- ============================================================
-- MOSTRAR/OCULTAR CONTROLES MOBILE AO ATIVAR FLY
-- ============================================================
RunService.Heartbeat:Connect(function()
    local isMobile = UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled
    if MobileControls then
        MobileControls.Visible = State.Flying and State.ShowMobileKeys and isMobile
    end
end)

-- ============================================================
-- RESTAURAÇÃO DE ESTADOS VISUAIS AO RESPAWN
-- ============================================================
LocalPlayer.CharacterAdded:Connect(function()
    task.wait(0.3)
    -- Restaura o visual dos cards (Fly/Noclip devem estar off)
    if setFlyVisual then setFlyVisual(false) end
    if setNoclipVisual then setNoclipVisual(false) end
    -- Reaplica velocidade escolhida
    ApplySpeed()
end)

-- ============================================================
-- TECLA DE ATALHO (F): abre/fecha painel
-- ============================================================
UserInputService.InputBegan:Connect(function(input, processed)
    if processed then return end
    if input.KeyCode == Enum.KeyCode.F then
        if State.PanelOpen then ClosePanel() else OpenPanel() end
    end
end)

-- ============================================================
-- INICIALIZAÇÃO
-- ============================================================
UpdateSliderVisual()
if setMobileVisVisual then setMobileVisVisual(true) end
if setSoundVisual then setSoundVisual(true) end

-- Feedback inicial ao usuário
StarterGui:SetCore("SendNotification", {
    Title = "Movement Panel",
    Text = "Pressione F para abrir o painel ou clique no botão ☰",
    Duration = 5,
})

print("[Movement Panel] Carregado com sucesso ✅")
