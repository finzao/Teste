-- Raul otm - otimização + bola (base: Abençoado777)
repeat task.wait() until game:IsLoaded()

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local Workspace = game:GetService("Workspace")
local UserInputService = game:GetService("UserInputService")
local Lighting = game:GetService("Lighting")
local lp = Players.LocalPlayer

-- [ VARIÁVEIS DE CONTROLE ]
local CorSelecionada = nil
local ModoRGB = false
local GhostModeAtivo = false
local AntiAtravessarForte = false
local AntiPuloAtivo = false
local AntiLagAtivo = false
local LowTextureAtivo = false
local ReachAtivo = false
local ReachSize = 5
local CurrentBall = nil

local DISTANCIA_POSSE = 5

-- [ ÍCONE AZUL COM NOTA DE 100 ]  <<< COLE O LINK DA IMAGEM AQUI
local ICONE_ID = "rbxassetid://0000000000"

-- [ COMPATIBILIDADE DE UI ]
local function GetUIFolder()
    local ok, folder = pcall(function()
        return gethui and gethui() or CoreGui:FindFirstChild("RobloxGui") or CoreGui
    end)
    return ok and folder or lp:WaitForChild("PlayerGui")
end

if GetUIFolder():FindFirstChild("Raul_otm") then GetUIFolder().Raul_otm:Destroy() end

local ScreenGui = Instance.new("ScreenGui", GetUIFolder())
ScreenGui.Name = "Raul_otm"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- [ NOTIFICAÇÃO ]
local function Notify(text, color)
    local n = Instance.new("Frame", ScreenGui)
    n.Size = UDim2.new(0, 200, 0, 40)
    n.Position = UDim2.new(1, 10, 0.9, -10)
    n.BackgroundColor3 = Color3.fromRGB(12, 20, 32)
    n.BorderSizePixel = 0

    local line = Instance.new("Frame", n)
    line.Size = UDim2.new(0, 3, 1, 0)
    line.BackgroundColor3 = color or Color3.fromRGB(0, 150, 255)
    line.BorderSizePixel = 0

    local label = Instance.new("TextLabel", n)
    label.Size = UDim2.new(1, -10, 1, 0)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = Color3.new(1, 1, 1)
    label.Font = "Gotham"
    label.TextSize = 12
    label.TextXAlignment = Enum.TextXAlignment.Left

    n:TweenPosition(UDim2.new(1, -210, 0.9, -10), "Out", "Quart", 0.5, true)
    task.delay(3, function()
        pcall(function()
            n:TweenPosition(UDim2.new(1, 10, 0.9, -10), "In", "Quart", 0.5, true, function() n:Destroy() end)
        end)
    end)
end

-- [ ARRASTAR ]
local function MakeDraggable(gui)
    local dragging, dragInput, dragStart, startPos
    gui.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true; dragStart = input.Position; startPos = gui.Position
            input.Changed:Connect(function() if input.UserInputState == Enum.UserInputState.End then dragging = false end end)
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            gui.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
end

-- [ LÓGICA DA BOLA ]
local function IsBall(obj)
    return obj:IsA("BasePart") and (obj.Name:lower():find("ball") or obj.Name:lower():find("bola") or (obj:IsA("Part") and obj.Shape == Enum.PartType.Ball))
end

local function ApplyBallMods(obj)
    if not obj or not IsBall(obj) then return end
    if ModoRGB then obj.Color = Color3.fromHSV(tick() % 5 / 5, 1, 1)
    elseif CorSelecionada then obj.Color = CorSelecionada end

    if obj.Size.X > 5 then
        obj.Size = Vector3.new(2.8, 2.8, 2.8)
        obj.CanCollide = true
    end

    obj.Material = Enum.Material.SmoothPlastic
    if obj:IsA("MeshPart") then obj.TextureID = "" end
    for _, child in ipairs(obj:GetChildren()) do
        if child:IsA("Texture") or child:IsA("Decal") or child:IsA("SurfaceAppearance") then
            child:Destroy()
        elseif child:IsA("SpecialMesh") then
            child.TextureId = ""
        end
    end
    CurrentBall = obj
end

Workspace.DescendantAdded:Connect(function(d) task.wait(0.1); if IsBall(d) then ApplyBallMods(d) end end)

-- [ INTERFACE PRINCIPAL ]
local Main = Instance.new("Frame", ScreenGui)
Main.Size = UDim2.new(0, 300, 0, 380)
Main.Position = UDim2.new(0.5, -150, 0.5, -190)
Main.BackgroundColor3 = Color3.fromRGB(10, 14, 22)
Main.BorderSizePixel = 1; Main.BorderColor3 = Color3.fromRGB(25, 90, 160)
Main.Visible = false
MakeDraggable(Main)

local Credits = Instance.new("TextLabel", Main)
Credits.Size = UDim2.new(1, 0, 0, 20)
Credits.Position = UDim2.new(0, 0, 1, -20)
Credits.BackgroundTransparency = 1
Credits.Text = "Raul otm"
Credits.TextColor3 = Color3.fromRGB(80, 140, 200)
Credits.Font = "GothamBold"
Credits.TextSize = 10

-- [ BOTÃO ÍCONE AZUL ]
local Shortcut = Instance.new("ImageButton", ScreenGui)
Shortcut.Size = UDim2.new(0, 50, 0, 50); Shortcut.Position = UDim2.new(0.02, 0, 0.1, 0)
Shortcut.BackgroundColor3 = Color3.fromRGB(0, 110, 220)
Shortcut.BorderSizePixel = 0
Shortcut.Image = ICONE_ID
Shortcut.ScaleType = Enum.ScaleType.Crop
Shortcut.Visible = true
Instance.new("UICorner", Shortcut).CornerRadius = UDim.new(1, 0)
local IconStroke = Instance.new("UIStroke", Shortcut)
IconStroke.Color = Color3.fromRGB(90, 190, 255); IconStroke.Thickness = 1.5
MakeDraggable(Shortcut)

-- [ ANIMAÇÃO DE ABERTURA ]
local function PlayIntro()
    local introFrame = Instance.new("Frame", ScreenGui)
    introFrame.Size = UDim2.new(0, 0, 0, 2)
    introFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
    introFrame.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
    introFrame.BorderSizePixel = 0

    local introText = Instance.new("TextLabel", ScreenGui)
    introText.Size = UDim2.new(0, 300, 0, 50)
    introText.Position = UDim2.new(0.5, -150, 0.5, -25)
    introText.BackgroundTransparency = 1
    introText.Text = "Raul otm"
    introText.TextColor3 = Color3.new(1, 1, 1)
    introText.Font = "GothamBold"
    introText.TextSize = 30
    introText.TextTransparency = 1

    introFrame:TweenSizeAndPosition(UDim2.new(0, 300, 0, 2), UDim2.new(0.5, -150, 0.5, 30), "Out", "Quart", 0.5)
    task.wait(0.2)
    for i = 1, 0, -0.1 do introText.TextTransparency = i; task.wait(0.05) end
    task.wait(1)
    for i = 0, 1, 0.1 do
        introText.TextTransparency = i
        introFrame.BackgroundTransparency = i
        task.wait(0.05)
    end
    introFrame:Destroy(); introText:Destroy()
    Main.Visible = true
end

local hasOpened = false
Shortcut.MouseButton1Click:Connect(function()
    Shortcut.Visible = false
    if not hasOpened then hasOpened = true; PlayIntro() else Main.Visible = true end
end)

local TopBar = Instance.new("Frame", Main)
TopBar.Size = UDim2.new(1, 0, 0, 30); TopBar.BackgroundColor3 = Color3.fromRGB(14, 22, 36); TopBar.BorderSizePixel = 0

local Title = Instance.new("TextLabel", TopBar)
Title.Size = UDim2.new(1, -60, 1, 0); Title.BackgroundTransparency = 1
Title.Text = "RAUL OTM"; Title.TextColor3 = Color3.fromRGB(120, 200, 255)
Title.Font = "GothamBold"; Title.TextSize = 13; Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Position = UDim2.new(0, 10, 0, 0)

local CloseBtn = Instance.new("TextButton", TopBar)
CloseBtn.Size = UDim2.new(0, 30, 1, 0); CloseBtn.Position = UDim2.new(1, -30, 0, 0)
CloseBtn.Text = "X"; CloseBtn.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
CloseBtn.TextColor3 = Color3.new(1,1,1); CloseBtn.Font = "GothamBold"; CloseBtn.BorderSizePixel = 0

local MiniBtn = Instance.new("TextButton", TopBar)
MiniBtn.Size = UDim2.new(0, 30, 1, 0); MiniBtn.Position = UDim2.new(1, -60, 0, 0)
MiniBtn.Text = "_"; MiniBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MiniBtn.TextColor3 = Color3.new(1,1,1); MiniBtn.Font = "GothamBold"; MiniBtn.BorderSizePixel = 0

CloseBtn.MouseButton1Click:Connect(function() ScreenGui:Destroy() end)
MiniBtn.MouseButton1Click:Connect(function() Main.Visible = false; Shortcut.Visible = true; Notify("Minimizado", Color3.new(1,1,1)) end)

-- [ ABAS ]
local SideBar = Instance.new("Frame", Main)
SideBar.Size = UDim2.new(0, 70, 1, -50); SideBar.Position = UDim2.new(0, 0, 0, 30)
SideBar.BackgroundColor3 = Color3.fromRGB(14, 22, 36); SideBar.BorderSizePixel = 0

local bBall = Instance.new("TextButton", SideBar); bBall.Size = UDim2.new(1, 0, 0, 50); bBall.Text = "BOLA"; bBall.TextColor3 = Color3.new(1, 1, 1); bBall.BackgroundTransparency = 1; bBall.Font = "GothamBold"
local bOpt = Instance.new("TextButton", SideBar); bOpt.Size = UDim2.new(1, 0, 0, 50); bOpt.Position = UDim2.new(0, 0, 0, 50); bOpt.Text = "MENU"; bOpt.TextColor3 = Color3.fromRGB(150, 150, 150); bOpt.BackgroundTransparency = 1; bOpt.Font = "GothamBold"
local bUtil = Instance.new("TextButton", SideBar); bUtil.Size = UDim2.new(1, 0, 0, 50); bUtil.Position = UDim2.new(0, 0, 0, 100); bUtil.Text = "ÚTIL"; bUtil.TextColor3 = Color3.fromRGB(150, 150, 150); bUtil.BackgroundTransparency = 1; bUtil.Font = "GothamBold"

local Container = Instance.new("Frame", Main); Container.Size = UDim2.new(1, -80, 1, -60); Container.Position = UDim2.new(0, 75, 0, 35); Container.BackgroundTransparency = 1

local BallPage = Instance.new("ScrollingFrame", Container); BallPage.Size = UDim2.new(1, 0, 1, 0); BallPage.BackgroundTransparency = 1; BallPage.ScrollBarThickness = 2
local OptPage = Instance.new("ScrollingFrame", Container); OptPage.Size = UDim2.new(1, 0, 1, 0); OptPage.BackgroundTransparency = 1; OptPage.Visible = false; OptPage.ScrollBarThickness = 2
local UtilPage = Instance.new("ScrollingFrame", Container); UtilPage.Size = UDim2.new(1, 0, 1, 0); UtilPage.BackgroundTransparency = 1; UtilPage.Visible = false; UtilPage.ScrollBarThickness = 2

local function Layout(p) local l = Instance.new("UIListLayout", p); l.Padding = UDim.new(0, 8); l.HorizontalAlignment = Enum.HorizontalAlignment.Center end
Layout(BallPage); Layout(OptPage); Layout(UtilPage)

local function OpenPage(page, btn)
    BallPage.Visible = false; OptPage.Visible = false; UtilPage.Visible = false
    bBall.TextColor3 = Color3.fromRGB(150,150,150); bOpt.TextColor3 = Color3.fromRGB(150,150,150); bUtil.TextColor3 = Color3.fromRGB(150,150,150)
    page.Visible = true; btn.TextColor3 = Color3.new(1,1,1)
end

bBall.MouseButton1Click:Connect(function() OpenPage(BallPage, bBall) end)
bOpt.MouseButton1Click:Connect(function() OpenPage(OptPage, bOpt) end)
bUtil.MouseButton1Click:Connect(function() OpenPage(UtilPage, bUtil) end)

-- [ SISTEMA DE CORES ]
local cores = {{"VERMELHO", Color3.new(1, 0, 0)}, {"VERDE", Color3.new(0, 1, 0)}, {"AZUL", Color3.new(0, 0.5, 1)}, {"AMARELO", Color3.new(1, 1, 0)}, {"BRANCO", Color3.new(1, 1, 1)}}
for _, d in ipairs(cores) do
    local b = Instance.new("TextButton", BallPage); b.Size = UDim2.new(0.9, 0, 0, 35); b.BackgroundColor3 = d[2]; b.Text = d[1]; b.Font = "GothamBold"; b.BorderSizePixel = 0
    b.MouseButton1Click:Connect(function() ModoRGB = false; CorSelecionada = d[2]; for _, v in ipairs(Workspace:GetDescendants()) do if IsBall(v) then ApplyBallMods(v) end end end)
end

local bRGB = Instance.new("TextButton", BallPage); bRGB.Size = UDim2.new(0.9, 0, 0, 40); bRGB.Text = "MODO RGB"; bRGB.BackgroundColor3 = Color3.fromRGB(30, 30, 30); bRGB.TextColor3 = Color3.new(0, 1, 1); bRGB.Font = "GothamBold"; bRGB.BorderSizePixel = 0
bRGB.MouseButton1Click:Connect(function() ModoRGB = not ModoRGB end)

local function CreateButton(txt, parent, color, cb)
    local b = Instance.new("TextButton", parent); b.Size = UDim2.new(0.95, 0, 0, 35); b.BackgroundColor3 = color; b.Text = txt; b.TextColor3 = Color3.new(1, 1, 1); b.Font = "GothamBold"; b.BorderSizePixel = 0
    b.MouseButton1Click:Connect(cb)
end

local function CreateToggle(txt, parent, cb)
    local b = Instance.new("TextButton", parent); b.Size = UDim2.new(0.95, 0, 0, 35); b.BackgroundColor3 = Color3.fromRGB(25, 30, 40); b.Text = txt; b.TextColor3 = Color3.new(1, 1, 1); b.Font = "GothamBold"; b.BorderSizePixel = 0
    local active = false
    b.MouseButton1Click:Connect(function()
        active = not active
        b.BackgroundColor3 = active and Color3.fromRGB(0, 100, 255) or Color3.fromRGB(25, 30, 40)
        cb(active); Notify(txt .. (active and " ON" or " OFF"), b.BackgroundColor3)
    end)
end

------------------------------------------------------------------
-- ABA MENU
------------------------------------------------------------------
-- ANTI LAG: filtra rede + desliga efeitos pesados, melhora ping/conexão
local function AplicarAntiLag(ligar)
    pcall(function()
        settings().Network.IncomingReplicationLag = ligar and 0 or 0
        settings().Network.ReplicationFocusRadius = ligar and 1200 or 9e9
        settings().Rendering.MeshPartDetailLevel = ligar and Enum.RenderDetailLevel.Low or Enum.RenderDetailLevel.High
        settings().Rendering.QualityLevel = ligar and 1 or 6
    end)
    for _, v in ipairs(Workspace:GetDescendants()) do
        if v:IsA("ParticleEmitter") or v:IsA("Smoke") or v:IsA("Fire") or v:IsA("Sparkles") then
            v.Enabled = not ligar
        elseif v:IsA("Trail") and ligar then
            v.Enabled = false
        end
    end
    if ligar then
        Lighting.GlobalShadows = false
        Lighting.FogEnd = 500
        Lighting.Brightness = 1
        for _, v in ipairs(Lighting:GetChildren()) do
            if v:IsA("PostEffect") then v.Enabled = false end
        end
    else
        Lighting.GlobalShadows = true
        Lighting.FogEnd = 9e9
        Lighting.Brightness = 2
    end
end

CreateToggle("Anti Lag", OptPage, function(v) AntiLagAtivo = v; AplicarAntiLag(v) end)

-- LOW TEXTURE: textura "de massinha" (lisa, tipo Minecraft)
local function AplicarLowTexture(ligar)
    for _, v in pairs(game:GetDescendants()) do
        if v:IsA("BasePart") then
            v.Material = ligar and Enum.Material.SmoothPlastic or Enum.Material.Plastic
            if ligar then v.Reflectance = 0 end
            if v:IsA("MeshPart") then
                if ligar then
                    v.TextureID = ""
                end
            end
        elseif ligar and (v:IsA("Decal") or v:IsA("Texture")) then
            v.Transparency = 1
        elseif not ligar and (v:IsA("Decal") or v:IsA("Texture")) then
            v.Transparency = 0
        end
    end
end

CreateToggle("Low Texture", OptPage, function(v) LowTextureAtivo = v; AplicarLowTexture(v) end)

CreateButton("Limpar Texturas", OptPage, Color3.fromRGB(40, 40, 40), function()
    for _, v in pairs(game:GetDescendants()) do
        if v:IsA("BasePart") then v.Material = Enum.Material.SmoothPlastic; v.Reflectance = 0
        elseif v:IsA("Decal") or v:IsA("Texture") then v:Destroy() end
    end
    Notify("Texturas Removidas!", Color3.new(1, 1, 1))
end)

CreateButton("Otimizar Iluminação", OptPage, Color3.fromRGB(60, 60, 60), function()
    Lighting.GlobalShadows = false; Lighting.FogEnd = 9e9; Lighting.Brightness = 1
    for _, v in pairs(Lighting:GetChildren()) do
        if v:IsA("PostEffect") then v.Enabled = false end
    end
    Notify("Luzes Otimizadas!", Color3.new(1, 0.8, 0))
end)

CreateButton("Remover Partículas", OptPage, Color3.fromRGB(80, 80, 80), function()
    for _, v in pairs(game:GetDescendants()) do
        if v:IsA("ParticleEmitter") or v:IsA("Smoke") or v:IsA("Fire") then v.Enabled = false end
    end
    Notify("Efeitos Desativados!", Color3.new(0.5, 1, 0.5))
end)

------------------------------------------------------------------
-- ABA ÚTIL
------------------------------------------------------------------
CreateToggle("Anti Pulo", UtilPage, function(v) AntiPuloAtivo = v end)

CreateToggle("Reach (5)", UtilPage, function(v)
    ReachAtivo = v
    Notify(v and "Reach 5 studs ON" or "Reach OFF", Color3.new(0, 0.6, 1))
end)

-- Reach: estende o alcance de toque/interação em 5 studs
local function AplicarReach(char)
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    for _, v in ipairs(char:GetDescendants()) do
        if v:IsA("BasePart") then
            if ReachAtivo then
                if not v:FindFirstChild("RaulReach") then
                    local at = Instance.new("Attachment")
                    at.Name = "RaulReach"
                    at.Parent = v
                    local sh = Instance.new("SphereHandleAdornment")
                    sh.Adornee = v; sh.Radius = 0.01; sh.Transparency = 1; sh.Parent = v
                end
            end
        end
    end
end

-- Aplica o reach via Size invisível do root (hitbox de alcance)
RunService.Heartbeat:Connect(function()
    local char = lp.Character
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then return end

    -- Reach real: aumenta o tamanho de colisão de consulta
    if ReachAtivo then
        hrp.Size = Vector3.new(2 + ReachSize, 2 + ReachSize, 1 + ReachSize)
    else
        hrp.Size = Vector3.new(2, 2, 1)
    end

    if hum then hum.JumpPower = AntiPuloAtivo and 0 or 50 end
    if AntiPuloAtivo and hum.JumpPower ~= 0 then hum.JumpPower = 0 end

    -- Colisão
    if not CurrentBall or not CurrentBall.Parent then
        for _, v in ipairs(Workspace:GetDescendants()) do if IsBall(v) then CurrentBall = v break end end
    end

    local estouComABola = false
    if CurrentBall then
        ApplyBallMods(CurrentBall)
        if (CurrentBall.Position - hrp.Position).Magnitude <= DISTANCIA_POSSE then estouComABola = true end
    end

    for _, other in ipairs(Players:GetPlayers()) do
        if other ~= lp and other.Character then
            for _, part in ipairs(other.Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    if GhostModeAtivo and estouComABola then part.CanCollide = false
                    elseif AntiAtravessarForte then part.CanCollide = true end
                end
            end
        end
    end
end)

lp.CharacterAdded:Connect(function(c) task.wait(1); AplicarReach(c) end)

Notify("Raul otm carregado", Color3.new(0, 0.6, 1))
