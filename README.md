-- Chryrrray Hub - Survive Zombie Arena
-- Todas funções ligadas por padrão

local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local root = char:WaitForChild("HumanoidRootPart")
local hum = char:WaitForChild("Humanoid")

local farm = true
local hitkill = true
local aura = true
local god = true
local dmg = 100
local range = 20

local function getZombies()
    local list = {}
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("Model") and obj:FindFirstChild("Humanoid") and obj:FindFirstChild("HumanoidRootPart") then
            local name = obj.Name:lower()
            if (name:find("zombie") or name:find("enemy") or name:find("monster")) and obj.Humanoid.Health > 0 then
                table.insert(list, obj)
            end
        end
    end
    return list
end

-- Interface
local gui = Instance.new("ScreenGui")
gui.Name = "ChryrrrayHub"
gui.Parent = game.CoreGui

local toggle = Instance.new("TextButton")
toggle.Size = UDim2.new(0, 130, 0, 35)
toggle.Position = UDim2.new(0, 10, 0, 10)
toggle.BackgroundColor3 = Color3.fromRGB(30,30,30)
toggle.Text = "🔴 ABRIR HUB"
toggle.TextColor3 = Color3.new(1,1,1)
toggle.Font = Enum.Font.GothamBold
toggle.TextSize = 13
toggle.Parent = gui

local main = Instance.new("Frame")
main.Size = UDim2.new(0, 300, 0, 380)
main.Position = UDim2.new(0.5, -150, 0.5, -190)
main.BackgroundColor3 = Color3.fromRGB(20,20,20)
main.BorderSizePixel = 0
main.Visible = false
main.Parent = gui

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,0,0,30)
title.BackgroundColor3 = Color3.fromRGB(200,0,0)
title.Text = "CHRYRRRAY HUB"
title.TextColor3 = Color3.new(1,1,1)
title.Font = Enum.Font.GothamBlack
title.TextSize = 16
title.Parent = main

local function criarBotao(texto, y, ativo, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0,280,0,35)
    btn.Position = UDim2.new(0,10,0,y)
    btn.BackgroundColor3 = ativo and Color3.fromRGB(0,150,0) or Color3.fromRGB(50,50,50)
    btn.Text = texto
    btn.TextColor3 = Color3.new(1,1,1)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 13
    btn.AutoButtonColor = false
    btn.Parent = main
    local estado = ativo
    btn.MouseButton1Click:Connect(function()
        estado = not estado
        btn.BackgroundColor3 = estado and Color3.fromRGB(0,150,0) or Color3.fromRGB(50,50,50)
        callback(estado)
    end)
end

local function criarSlider(texto, y, min, max, padrao, callback)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0,280,0,45)
    frame.Position = UDim2.new(0,10,0,y)
    frame.BackgroundTransparency = 1
    frame.Parent = main
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1,0,0,20)
    label.BackgroundTransparency = 1
    label.Text = texto..": "..padrao
    label.TextColor3 = Color3.new(1,1,1)
    label.Font = Enum.Font.Gotham
    label.TextSize = 12
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame
    local input = Instance.new("TextBox")
    input.Size = UDim2.new(1,0,0,22)
    input.Position = UDim2.new(0,0,0,22)
    input.BackgroundColor3 = Color3.fromRGB(70,70,70)
    input.Text = tostring(padrao)
    input.TextColor3 = Color3.new(1,1,1)
    input.Font = Enum.Font.Gotham
    input.TextSize = 12
    input.PlaceholderText = min.." - "..max
    input.Parent = frame
    input.FocusLost:Connect(function()
        local val = tonumber(input.Text)
        if val and val >= min and val <= max then
            label.Text = texto..": "..val
            callback(val)
        else
            input.Text = tostring(padrao)
        end
    end)
end

toggle.MouseButton1Click:Connect(function()
    main.Visible = not main.Visible
    toggle.Text = main.Visible and "🟢 FECHAR HUB" or "🔴 ABRIR HUB"
end)

criarBotao("⚔️ Auto Farm", 40, farm, function(v) farm = v end)
criarBotao("💀 Hit Kill", 85, hitkill, function(v) hitkill = v end)
criarBotao("⚡ Kill Aura", 130, aura, function(v) aura = v end)
criarSlider("🗡️ Dano da Aura", 175, 1, 10000, dmg, function(v) dmg = v end)
criarSlider("📏 Alcance Aura", 230, 1, 100, range, function(v) range = v end)
criarBotao("🛡️ God Mode", 285, god, function(v) god = v end)

-- Auto Farm
task.spawn(function()
    while task.wait(1) do
        if farm and root then
            local alvo = nil
            local distMin = math.huge
            for _, z in pairs(getZombies()) do
                local d = (root.Position - z.HumanoidRootPart.Position).Magnitude
                if d < distMin then
                    distMin = d
                    alvo = z
                end
            end
            if alvo then
                root.CFrame = alvo.HumanoidRootPart.CFrame * CFrame.new(0,5,2)
                task.wait(0.2)
                for _, tool in pairs(player.Backpack:GetChildren()) do
                    if tool:IsA("Tool") then
                        tool.Parent = char
                        tool:Activate()
                        task.wait(0.1)
                    end
                end
                -- Coleta gems e fragmentos do vazio
                for _, item in pairs(workspace:GetDescendants()) do
                    if item:IsA("BasePart") then
                        local n = item.Name:lower()
                        if n:find("gem") or n:find("fragment") or n:find("crystal") or n:find("coin") then
                            item.CFrame = root.CFrame
                            task.wait()
                        end
                    end
                end
            end
        end
    end
end)

-- Hit Kill
task.spawn(function()
    while task.wait(0.2) do
        if hitkill and char then
            for _, tool in pairs(char:GetChildren()) do
                if tool:IsA("Tool") then
                    for _, v in pairs(tool:GetDescendants()) do
                        if (v:IsA("NumberValue") or v:IsA("IntValue")) and v.Name:lower():find("damage") then
                            v.Value = 999999
                        end
                    end
                end
            end
        end
    end
end)

-- Kill Aura
task.spawn(function()
    while task.wait(0.3) do
        if aura and root then
            for _, z in pairs(getZombies()) do
                if (root.Position - z.HumanoidRootPart.Position).Magnitude <= range then
                    z.Humanoid:TakeDamage(dmg)
                end
            end
        end
    end
end)

-- God Mode
task.spawn(function()
    while task.wait(0.1) do
        if god and hum then
            hum.Health = hum.MaxHealth
            for _, part in pairs(char:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end
    end
end)
