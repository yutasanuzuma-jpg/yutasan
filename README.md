-- UNIVERSAL HUB 2026 | VERSÃO INTEGRAL (SPEED & JUMP RESET FIXED)
-- Todas as funções preservadas e correções aplicadas.

local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "Universal Hub | 2026 PRO",
   LoadingTitle = "Finalizando Configurações...",
   LoadingSubtitle = "by Gemini",
   ConfigurationSaving = { Enabled = true, FolderName = "GeminiScripts", FileName = "FullConfig" }
})

-- === VARIÁVEIS DE CONTROLE ===
local lp = game.Players.LocalPlayer
local camera = workspace.CurrentCamera
local mouse = lp:GetMouse()
local flying, flySpeed = false, 70
local jumpActive, jumpPowerValue = false, 50
local speedActive, walkSpeedValue = false, 16
local noclipActive, infJumpActive = false, false
local platformActive, platformPart, lastY = false, nil, 0
local platformSize, freezePlatform, invisiblePlatform = 7, false, false
local savedPositions, positionCounter, selectedPos = {}, 1, nil
local espRainbowActive, namesRainbowActive, healthRainbowActive = false, false, false
local selectedGunColor = "Really red"
local originalColors = {}

-- --- FUNÇÃO DE STATUS (COM RESET AO DESATIVAR) ---
local function UpdateStats()
    local char = lp.Character
    if char and char:FindFirstChild("Humanoid") then
        local hum = char.Humanoid
        hum.UseJumpPower = true
        
        -- Velocidade
        if speedActive then 
            hum.WalkSpeed = walkSpeedValue 
        else
            hum.WalkSpeed = 16 -- Valor padrão do Roblox
        end
        
        -- Pulo
        if jumpActive then 
            hum.JumpPower = jumpPowerValue 
        else
            hum.JumpPower = 50 -- Valor padrão do Roblox
        end
    end
end

-- =========================================================
-- PAGINA 1: MOVIMENTAÇÃO (CORRIGIDA)
-- =========================================================
local MovTab = Window:CreateTab("Movimentação", 4483362458)
MovTab:CreateToggle({Name = "Ativar Fly", CurrentValue = false, Callback = function(V)
    flying = V
    if flying then
        task.spawn(function()
            local char = lp.Character
            local root = char:WaitForChild("HumanoidRootPart")
            local bv, bg = Instance.new("BodyVelocity", root), Instance.new("BodyGyro", root)
            bv.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
            bg.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
            while flying do
                bg.CFrame = camera.CFrame
                bv.Velocity = (char.Humanoid.MoveDirection.Magnitude > 0) and (camera.CFrame.LookVector * (char.Humanoid.MoveDirection.Magnitude * flySpeed)) or Vector3.new(0,0.1,0)
                task.wait()
            end
            bv:Destroy() bg:Destroy()
        end)
    end
end})
MovTab:CreateSlider({Name = "Velocidade Voo", Range = {10, 300}, Increment = 5, CurrentValue = 70, Callback = function(V) flySpeed = V end})

-- Super Pulo com Reset
MovTab:CreateToggle({Name = "Super Pulo", CurrentValue = false, Callback = function(V) 
    jumpActive = V 
    UpdateStats() 
end})
MovTab:CreateSlider({Name = "Poder Pulo", Range = {50, 500}, Increment = 10, CurrentValue = 50, Callback = function(V) jumpPowerValue = V if jumpActive then UpdateStats() end end})

-- Super Velocidade com Reset
MovTab:CreateToggle({Name = "Super Velocidade", CurrentValue = false, Callback = function(V) 
    speedActive = V 
    UpdateStats() 
end})
MovTab:CreateSlider({Name = "WalkSpeed", Range = {16, 500}, Increment = 5, CurrentValue = 16, Callback = function(V) walkSpeedValue = V if speedActive then UpdateStats() end end})

MovTab:CreateToggle({Name = "Noclip", CurrentValue = false, Callback = function(V) noclipActive = V end})
MovTab:CreateToggle({Name = "Pulo Infinito", CurrentValue = false, Callback = function(V) infJumpActive = V end})

-- =========================================================
-- PAGINA 2: EXTRAS (PLATAFORMA)
-- =========================================================
local ExtraTab = Window:CreateTab("Extras", 4483362458)
ExtraTab:CreateToggle({Name = "Ativar Plataforma", CurrentValue = false, Callback = function(Value)
    platformActive = Value
    if platformActive then
        local char = lp.Character
        if char and char:FindFirstChild("HumanoidRootPart") then
            lastY = char.HumanoidRootPart.Position.Y - 3.5
            platformPart = Instance.new("Part", workspace)
            platformPart.Size = Vector3.new(platformSize, 1, platformSize)
            platformPart.Anchored = true
            platformPart.Transparency = invisiblePlatform and 1 or 0.3
            platformPart.Material = Enum.Material.Neon
        end
    elseif platformPart then platformPart:Destroy() platformPart = nil end
end})
ExtraTab:CreateToggle({Name = "Congelar no Mapa", CurrentValue = false, Callback = function(V) freezePlatform = V end})
ExtraTab:CreateToggle({Name = "Invisível", CurrentValue = false, Callback = function(V) invisiblePlatform = V if platformPart then platformPart.Transparency = V and 1 or 0.3 end end})
ExtraTab:CreateSlider({Name = "Tamanho", Range = {7, 100}, Increment = 1, CurrentValue = 7, Callback = function(V) platformSize = V if platformPart then platformPart.Size = Vector3.new(V, 1, V) end end})

-- =========================================================
-- PAGINA 3: POSIÇÕES
-- =========================================================
local PosTab = Window:CreateTab("Posições", 4483362458)
local PosDropdown
PosTab:CreateButton({Name = "Salvar Posição Atual", Callback = function()
    local char = lp.Character
    if char and char:FindFirstChild("HumanoidRootPart") then
        local name = "Posição "..tostring(positionCounter)
        savedPositions[name] = char.HumanoidRootPart.CFrame
        positionCounter = positionCounter + 1
        local opts = {} for k,v in pairs(savedPositions) do table.insert(opts, k) end
        PosDropdown:Refresh(opts)
    end
end})
PosDropdown = PosTab:CreateDropdown({Name = "Selecionar Posição", Options = {}, Callback = function(Opt) selectedPos = savedPositions[Opt[1]] end})
PosTab:CreateButton({Name = "Teleportar", Callback = function() if selectedPos and lp.Character then lp.Character.HumanoidRootPart.CFrame = selectedPos end end})

-- =========================================================
-- PAGINA 4: OTIMIZAÇÃO
-- =========================================================
local OptiTab = Window:CreateTab("Otimização", 4483362458)
OptiTab:CreateButton({Name = "Remover Neblina", Callback = function() game:GetService("Lighting").FogEnd = 9e9 end})
OptiTab:CreateButton({Name = "Fullbright", Callback = function() game:GetService("Lighting").Brightness = 2 game:GetService("Lighting").ClockTime = 14 end})
OptiTab:CreateButton({Name = "Modo Anti-Lag", Callback = function() 
    for _, v in pairs(workspace:GetDescendants()) do 
        if v:IsA("BasePart") then v.Material = Enum.Material.SmoothPlastic end 
    end 
end})

-- =========================================================
-- PAGINA 5: CONFIG / ESP RAINBOW
-- =========================================================
local EspTab = Window:CreateTab("Config / ESP", 4483362458)
EspTab:CreateToggle({Name = "Personagens Rainbow", CurrentValue = false, Callback = function(V) espRainbowActive = V end})
EspTab:CreateToggle({Name = "Nomes Rainbow", CurrentValue = false, Callback = function(V) namesRainbowActive = V end})
EspTab:CreateToggle({Name = "Vida Rainbow", CurrentValue = false, Callback = function(V) healthRainbowActive = V end})

-- =========================================================
-- PAGINA 6: TEXTURAS
-- =========================================================
local TextTab = Window:CreateTab("Texturas", 4483362458)
TextTab:CreateDropdown({Name = "Mudar Material Global", Options = {"Plastic", "Neon", "ForceField", "Glass", "Wood"}, Callback = function(O) for _,v in pairs(workspace:GetDescendants()) do if v:IsA("BasePart") and not v:IsDescendantOf(lp.Character) then v.Material = Enum.Material[O[1]] end end end})
TextTab:CreateButton({Name = "RESETAR TEXTURAS ORIGINAIS", Callback = function() for _,v in pairs(workspace:GetDescendants()) do if v:IsA("BasePart") and not v:IsDescendantOf(lp.Character) then v.Material = Enum.Material.Plastic end end end})

-- =========================================================
-- PAGINA 7: ARMINHA PINTORA
-- =========================================================
local GunTab = Window:CreateTab("Arminha", 4483362458)
GunTab:CreateDropdown({Name = "Cores", Options = {"Really red", "Really blue", "Lime green", "White", "Hot pink", "Black"}, Callback = function(O) selectedGunColor = O[1] end})
GunTab:CreateButton({Name = "Criar Arminha Pintora", Callback = function()
    local tool = Instance.new("Tool", lp.Backpack) tool.Name = "Arminha_Pintora"
    local h = Instance.new("Part", tool) h.Name = "Handle" h.Size = Vector3.new(0.5,1,0.5)
    tool.Activated:Connect(function() 
        if mouse.Target and mouse.Target:IsA("BasePart") then 
            if originalColors[mouse.Target] == nil then originalColors[mouse.Target] = mouse.Target.BrickColor end
            mouse.Target.BrickColor = BrickColor.new(selectedGunColor) 
        end 
    end)
end})
GunTab:CreateButton({Name = "Remover Arminha da Mão", Callback = function()
    if lp.Character then
        local tool = lp.Character:FindFirstChild("Arminha_Pintora")
        if tool then tool:Destroy() end
    end
end})
GunTab:CreateButton({Name = "Resetar Cores da Arma", Callback = function() 
    for part, color in pairs(originalColors) do if part and part.Parent then part.BrickColor = color end end 
    originalColors = {}
end})

-- =========================================================
-- PAGINA 8: INVENTÁRIO
-- =========================================================
local InvTab = Window:CreateTab("Inventário", 4483362458)
InvTab:CreateButton({Name = "Guardar Itens da Mão", Callback = function() if lp.Character then lp.Character.Humanoid:UnequipTools() end end})
InvTab:CreateButton({Name = "Deletar Item Equipado", Callback = function() for _,v in pairs(lp.Character:GetChildren()) do if v:IsA("Tool") then v:Destroy() end end end})
InvTab:CreateButton({Name = "Pegar Tudo do Mapa", Callback = function() for _,v in pairs(workspace:GetDescendants()) do if v:IsA("Tool") then v.Parent = lp.Backpack end end end})

-- === LOGICAS BACKGROUND ===
task.spawn(function()
    while task.wait() do
        local color = Color3.fromHSV(tick() % 5 / 5, 1, 1)
        if platformActive and platformPart and not invisiblePlatform then platformPart.Color = color end
        for _, p in pairs(game.Players:GetPlayers()) do
            if p ~= lp and p.Character then
                local hi = p.Character:FindFirstChild("GeminiHighlight")
                if not hi then
                    hi = Instance.new("Highlight", p.Character)
                    hi.Name = "GeminiHighlight"
                    hi.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                end
                hi.Enabled = espRainbowActive
                hi.FillColor = color
                hi.OutlineColor = color
                hi.FillTransparency = 0.4
                hi.OutlineTransparency = 0
                local head = p.Character:FindFirstChild("Head")
                local esp = head and head:FindFirstChild("GeminiESP")
                if esp then
                    esp.NameLabel.Visible = namesRainbowActive
                    esp.NameLabel.TextColor3 = color
                    local hum = p.Character:FindFirstChild("Humanoid")
                    if hum then 
                        esp.HealthLabel.Visible = healthRainbowActive 
                        esp.HealthLabel.Text = "HP: "..math.floor(hum.Health) 
                        esp.HealthLabel.TextColor3 = color 
                    end
                end
            end
        end
    end
end)

local function ApplyESP(character, player)
    task.wait(0.5)
    local head = character:WaitForChild("Head", 10)
    if not head then return end
    local bb = head:FindFirstChild("GeminiESP") or Instance.new("BillboardGui", head)
    bb.Name = "GeminiESP"
    bb.Size = UDim2.new(0, 200, 0, 50)
    bb.StudsOffset = Vector3.new(0, 3, 0)
    bb.AlwaysOnTop = true
    local nL = bb:FindFirstChild("NameLabel") or Instance.new("TextLabel", bb)
    nL.Name = "NameLabel"
    nL.BackgroundTransparency = 1
    nL.Size = UDim2.new(1, 0, 0.5, 0)
    nL.Font = Enum.Font.SourceSansBold
    nL.TextSize = 14
    nL.Text = player.Name
    nL.Visible = false
    local hL = bb:FindFirstChild("HealthLabel") or Instance.new("TextLabel", bb)
    hL.Name = "HealthLabel"
    hL.BackgroundTransparency = 1
    hL.Position = UDim2.new(0, 0, 0.5, 0)
    hL.Size = UDim2.new(1, 0, 0.5, 0)
    hL.Font = Enum.Font.SourceSansBold
    hL.TextSize = 14
    hL.Visible = false
end

for _, p in pairs(game.Players:GetPlayers()) do
    if p ~= lp then
        p.CharacterAdded:Connect(function(c) ApplyESP(c, p) end)
        if p.Character then ApplyESP(p.Character, p) end
    end
end
game.Players.PlayerAdded:Connect(function(p) p.CharacterAdded:Connect(function(c) ApplyESP(c, p) end) end)

game:GetService("RunService").RenderStepped:Connect(function()
    if platformActive and platformPart and not freezePlatform then
        local root = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
        if root then
            if (root.Position.Y - 3.5) > lastY then lastY = root.Position.Y - 3.5 end
            platformPart.CFrame = CFrame.new(root.Position.X, lastY, root.Position.Z)
        end
    end
    UpdateStats() -- Atualização contínua para garantir o reset
    if noclipActive and lp.Character then for _, v in pairs(lp.Character:GetDescendants()) do if v:IsA("BasePart") then v.CanCollide = false end end end
end)

game:GetService("UserInputService").JumpRequest:Connect(function() if infJumpActive and lp.Character then lp.Character:FindFirstChildOfClass("Humanoid"):ChangeState("Jumping") end end)

Rayfield:LoadConfiguration()
