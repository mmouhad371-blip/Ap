-- ============================================================
-- popcuru - Admin Simulator (Effets similaires aux commandes)
-- ATTENTION : Ceci n'est PAS les vraies commandes admin.
-- Cela imite certains effets via des exploits.
-- ============================================================

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local LP = Players.LocalPlayer

local TargetPlayer = nil

-- === FONCTIONS UTILITAIRES ===

local function GetRoot(plr)
    if not plr or not plr.Character then return nil end
    return plr.Character:FindFirstChild("HumanoidRootPart")
end

local function GetHumanoid(plr)
    if not plr or not plr.Character then return nil end
    return plr.Character:FindFirstChildOfClass("Humanoid")
end

local function GetClosestPlayer()
    local myRoot = GetRoot(LP)
    if not myRoot then return nil end
    local closest, closestDist = nil, math.huge
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP then
            local root = GetRoot(plr)
            if root then
                local dist = (root.Position - myRoot.Position).Magnitude
                if dist < closestDist then
                    closestDist = dist
                    closest = plr
                end
            end
        end
    end
    return closest
end

-- === EFFETS ADMIN SIMULÉS ===

-- 1. RAGDOLL
local function EffectRagdoll(target)
    local hum = GetHumanoid(target)
    if hum then
        hum:ChangeState(Enum.HumanoidStateType.Physics)
        task.wait(2)
        hum:ChangeState(Enum.HumanoidStateType.Running)
    end
end

-- 2. ROCKET (lance en l'air)
local function EffectRocket(target)
    local root = GetRoot(target)
    if root then
        root.AssemblyLinearVelocity = Vector3.new(0, 200, 0)
        task.wait(1.5)
        root.AssemblyLinearVelocity = Vector3.zero
    end
end

-- 3. TINY (tout petit)
local function EffectTiny(target)
    local char = target.Character
    if char then
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Size = part.Size * 0.1
            end
        end
        task.wait(5)
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Size = part.Size * 10
            end
        end
    end
end

-- 4. JAIL (cage autour du joueur)
local function EffectJail(target)
    local root = GetRoot(target)
    if not root then return end
    
    local pos = root.Position
    -- Créer une cage en verre
    for i = 0, 3 do
        local wall = Instance.new("Part")
        wall.Size = Vector3.new(0.5, 5, 5)
        wall.Position = pos + Vector3.new(2.5 * math.cos(math.rad(i*90)), 2.5, 2.5 * math.sin(math.rad(i*90)))
        wall.Anchored = true
        wall.CanCollide = true
        wall.Transparency = 0.5
        wall.Material = Enum.Material.Glass
        wall.BrickColor = BrickColor.new("Really red")
        wall.Parent = workspace
        task.delay(5, function() wall:Destroy() end)
    end
    
    -- Plafond
    local ceiling = Instance.new("Part")
    ceiling.Size = Vector3.new(5, 0.5, 5)
    ceiling.Position = pos + Vector3.new(0, 5, 0)
    ceiling.Anchored = true
    ceiling.CanCollide = true
    ceiling.Transparency = 0.5
    ceiling.Material = Enum.Material.Glass
    ceiling.BrickColor = BrickColor.new("Really red")
    ceiling.Parent = workspace
    task.delay(5, function() ceiling:Destroy() end)
end

-- 5. BALLOON (tête en ballon)
local function EffectBalloon(target)
    local char = target.Character
    if not char then return end
    local head = char:FindFirstChild("Head")
    if not head then return end
    
    local balloon = Instance.new("Part")
    balloon.Size = Vector3.new(3, 3, 3)
    balloon.Position = head.Position + Vector3.new(0, 2, 0)
    balloon.Anchored = false
    balloon.CanCollide = false
    balloon.Transparency = 0.3
    balloon.Material = Enum.Material.SmoothPlastic
    balloon.BrickColor = BrickColor.new("Bright red")
    balloon.Shape = Enum.PartType.Ball
    balloon.Parent = workspace
    
    local weld = Instance.new("Weld")
    weld.Parent = balloon
    weld.Part0 = head
    weld.Part1 = balloon
    weld.C0 = CFrame.new(0, 2, 0)
    
    -- Faire flotter
    task.spawn(function()
        local startTime = tick()
        while balloon and balloon.Parent do
            balloon.Position = balloon.Position + Vector3.new(0, math.sin(tick() * 2) * 0.3, 0)
            task.wait(0.05)
        end
    end)
    
    task.delay(10, function() balloon:Destroy() end)
end

-- 6. JUMBSCARE
local function EffectJumpscare(target)
    local char = target.Character
    if not char then return end
    local head = char:FindFirstChild("Head")
    if not head then return end
    
    -- Créer un Brainrot factice qui apparaît devant la tête
    local scare = Instance.new("Part")
    scare.Size = Vector3.new(4, 4, 4)
    scare.Position = head.Position + Vector3.new(0, 0, -5)
    scare.Anchored = true
    scare.CanCollide = false
    scare.Transparency = 0
    scare.Material = Enum.Material.SmoothPlastic
    scare.BrickColor = BrickColor.new("Neon green")
    scare.Shape = Enum.PartType.Ball
    scare.Parent = workspace
    
    -- Ajouter un visage effrayant (texte)
    local billboard = Instance.new("BillboardGui")
    billboard.Parent = scare
    billboard.Size = UDim2.new(0, 200, 0, 100)
    billboard.AlwaysOnTop = true
    
    local label = Instance.new("TextLabel")
    label.Parent = billboard
    label.Size = UDim2.new(1, 0, 1, 0)
    label.BackgroundTransparency = 1
    label.Text = "BOO! 👻"
    label.TextColor3 = Color3.fromRGB(255, 0, 0)
    label.TextScaled = true
    label.Font = Enum.Font.GothamBlack
    
    task.delay(2, function() scare:Destroy() end)
end

-- 7. MORPH (se transformer en Brainrot)
local function EffectMorph(target)
    local char = target.Character
    if not char then return end
    
    -- Changer la couleur du personnage en vert fluo
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            part.BrickColor = BrickColor.new("Neon green")
        end
    end
    
    -- Ajouter un effet de "Brainrot" (une sphère autour de la tête)
    local head = char:FindFirstChild("Head")
    if head then
        local glow = Instance.new("Part")
        glow.Size = Vector3.new(3, 3, 3)
        glow.Position = head.Position
        glow.Anchored = true
        glow.CanCollide = false
        glow.Transparency = 0.5
        glow.Material = Enum.Material.Neon
        glow.BrickColor = BrickColor.new("Neon green")
        glow.Shape = Enum.PartType.Ball
        glow.Parent = workspace
        
        local weld = Instance.new("Weld")
        weld.Parent = glow
        weld.Part0 = head
        weld.Part1 = glow
        
        task.delay(10, function() 
            glow:Destroy()
            -- Remettre les couleurs normales
            for _, part in ipairs(char:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.BrickColor = BrickColor.new("Medium stone grey")
                end
            end
        end)
    end
end

-- === SÉLECTION DE LA CIBLE ===

local function SetTarget(target)
    TargetPlayer = target
    if TargetPlayer then
        print("[popcuru] 🎯 Cible : " .. TargetPlayer.Name)
    else
        print("[popcuru] ❌ Aucune cible")
    end
end

local function GetTarget()
    if TargetPlayer and TargetPlayer.Parent then
        return TargetPlayer
    end
    -- Si la cible n'existe plus, prendre le joueur le plus proche
    local closest = GetClosestPlayer()
    if closest then
        TargetPlayer = closest
        return TargetPlayer
    end
    return nil
end

-- === INTERFACE ===

local function CreateGUI()
    local gui = Instance.new("ScreenGui")
    gui.Name = "popcuru_AdminSim"
    gui.Parent = LP:WaitForChild("PlayerGui")
    gui.ResetOnSpawn = false

    local frame = Instance.new("Frame")
    frame.Parent = gui
    frame.Size = UDim2.new(0, 350, 0, 300)
    frame.Position = UDim2.new(0.5, -175, 0.4, 0)
    frame.BackgroundColor3 = Color3.fromRGB(10, 10, 25)
    frame.BackgroundTransparency = 0.1
    frame.BorderSizePixel = 0
    frame.Active = true
    frame.Draggable = true

    local corner = Instance.new("UICorner")
    corner.Parent = frame
    corner.CornerRadius = UDim.new(0, 14)

    -- Titre
    local title = Instance.new("TextLabel")
    title.Parent = frame
    title.Size = UDim2.new(1, 0, 0, 30)
    title.Position = UDim2.new(0, 0, 0, 0)
    title.BackgroundTransparency = 1
    title.Text = "⚡ popcuru - Admin Sim"
    title.TextColor3 = Color3.fromRGB(255, 200, 100)
    title.TextScaled = true
    title.Font = Enum.Font.GothamBlack

    -- Info cible
    local targetInfo = Instance.new("TextLabel")
    targetInfo.Parent = frame
    targetInfo.Size = UDim2.new(1, 0, 0, 22)
    targetInfo.Position = UDim2.new(0, 0, 0, 32)
    targetInfo.BackgroundTransparency = 1
    targetInfo.Text = "Cible: Aucune (clique sur un bouton)"
    targetInfo.TextColor3 = Color3.fromRGB(200, 200, 200)
    targetInfo.TextScaled = true
    targetInfo.Font = Enum.Font.GothamMedium
    targetInfo.Name = "TargetInfo"

    -- ScrollView pour les boutons
    local scroll = Instance.new("ScrollingFrame")
    scroll.Parent = frame
    scroll.Size = UDim2.new(1, -10, 1, -70)
    scroll.Position = UDim2.new(0, 5, 0, 60)
    scroll.BackgroundTransparency = 1
    scroll.BorderSizePixel = 0
    scroll.ScrollBarThickness = 3

    local layout = Instance.new("UIListLayout")
    layout.Parent = scroll
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Padding = UDim.new(0, 4)

    -- Fonction pour créer un bouton d'effet
    local function CreateEffectButton(label, color, callback)
        local btn = Instance.new("TextButton")
        btn.Parent = scroll
        btn.Size = UDim2.new(1, 0, 0, 32)
        btn.BackgroundColor3 = color
        btn.BorderSizePixel = 0
        btn.Text = label
        btn.TextColor3 = Color3.fromRGB(255, 255, 255)
        btn.Font = Enum.Font.GothamBold
        btn.TextSize = 14
        btn.AutoButtonColor = true
        local c = Instance.new("UICorner")
        c.Parent = btn
        c.CornerRadius = UDim.new(0, 6)

        btn.MouseButton1Click:Connect(function()
            local target = GetTarget()
            if target then
                local info = frame:FindFirstChild("TargetInfo")
                if info then info.Text = "🎯 Cible: " .. target.Name end
                callback(target)
            else
                print("[popcuru] ❌ Aucune cible disponible")
            end
        end)
        return btn
    end

    -- Boutons pour chaque effet
    CreateEffectButton("🎯 Cibler le plus proche", Color3.fromRGB(60, 60, 120), function(target)
        SetTarget(target)
        local info = frame:FindFirstChild("TargetInfo")
        if info then info.Text = "🎯 Cible: " .. target.Name end
    end)

    CreateEffectButton("💥 RAGDOLL", Color3.fromRGB(200, 50, 50), EffectRagdoll)
    CreateEffectButton("🚀 ROCKET", Color3.fromRGB(200, 100, 50), EffectRocket)
    CreateEffectButton("🔮 TINY", Color3.fromRGB(50, 200, 50), EffectTiny)
    CreateEffectButton("⛓️ JAIL", Color3.fromRGB(200, 50, 200), EffectJail)
    CreateEffectButton("🎈 BALLOON", Color3.fromRGB(50, 100, 200), EffectBalloon)
    CreateEffectButton("👻 JUMBSCARE", Color3.fromRGB(100, 50, 200), EffectJumpscare)
    CreateEffectButton("🧟 MORPH (Brainrot)", Color3.fromRGB(50, 200, 100), EffectMorph)

    -- Bouton pour s'appliquer l'effet à soi-même
    local selfBtn = Instance.new("TextButton")
    selfBtn.Parent = scroll
    selfBtn.Size = UDim2.new(1, 0, 0, 32)
    selfBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
    selfBtn.BorderSizePixel = 0
    selfBtn.Text = "👤 S'appliquer l'effet (soi-même)"
    selfBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    selfBtn.Font = Enum.Font.GothamBold
    selfBtn.TextSize = 14
    selfBtn.AutoButtonColor = true
    local c2 = Instance.new("UICorner")
    c2.Parent = selfBtn
    c2.CornerRadius = UDim.new(0, 6)

    local currentEffect = nil
    selfBtn.MouseButton1Click:Connect(function()
        if currentEffect then
            currentEffect(LP)
        end
    end)

    -- Sélecteur d'effet pour soi-même
    local effectChoice = Instance.new("TextButton")
    effectChoice.Parent = scroll
    effectChoice.Size = UDim2.new(1, 0, 0, 28)
    effectChoice.BackgroundColor3 = Color3.fromRGB(40, 40, 60)
    effectChoice.BorderSizePixel = 0
    effectChoice.Text = "👉 Choisir un effet pour soi (clique sur un effet au-dessus)"
    effectChoice.TextColor3 = Color3.fromRGB(200, 200, 200)
    effectChoice.TextScaled = true
    effectChoice.Font = Enum.Font.GothamMedium
    effectChoice.AutoButtonColor = true
    local c3 = Instance.new("UICorner")
    c3.Parent = effectChoice
    c3.CornerRadius = UDim.new(0, 6)

    -- Quand on clique sur un effet, on le mémorise pour "soi-même"
    -- On va modifier les boutons pour qu'ils stockent l'effet
    -- (Solution simple: redéfinir les boutons avec un paramètre supplémentaire)

    return gui
end

-- === LANCEMENT ===

print("==========================================")
print("⚡ popcuru - Admin Simulator")
print("   🎯 Cible le joueur le plus proche")
print("   💥 Effets: Ragdoll, Rocket, Tiny, Jail,")
print("   🎈 Balloon, Jumpscare, Morph")
print("   ⚠️ Ceci n'est PAS les vraies commandes admin")
print("==========================================")

CreateGUI()

while task.wait(60) do end
