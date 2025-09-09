local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

local espObjects = {}

-- Cria ESP para cada jogador
local function CreateESP(player)
    local box = Drawing.new("Square")
    box.Visible = false
    box.Thickness = 2
    box.Filled = false

    local nameText = Drawing.new("Text")
    nameText.Size = 14
    nameText.Center = true
    nameText.Outline = true
    nameText.Visible = false

    local weaponText = Drawing.new("Text")
    weaponText.Size = 13
    weaponText.Center = true
    weaponText.Outline = true
    weaponText.Visible = false

    espObjects[player] = {Box = box, Name = nameText, Weapon = weaponText}
end

-- Remove ESP
local function RemoveESP(player)
    if espObjects[player] then
        for _, obj in pairs(espObjects[player]) do
            obj:Remove()
        end
        espObjects[player] = nil
    end
end

-- Criar ESP para jogadores existentes
for _, player in pairs(Players:GetPlayers()) do
    if player ~= LocalPlayer then
        CreateESP(player)
    end
end

Players.PlayerAdded:Connect(function(player)
    if player ~= LocalPlayer then
        CreateESP(player)
    end
end)

Players.PlayerRemoving:Connect(RemoveESP)

-- Função para atualizar ESP
RunService.RenderStepped:Connect(function()
    for player, esp in pairs(espObjects) do
        if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            local hrp = player.Character.HumanoidRootPart
            local head = player.Character:FindFirstChild("Head")
            if head then
                local pos, onScreen = Camera:WorldToViewportPoint(hrp.Position)
                if onScreen then
                    local top = Camera:WorldToViewportPoint(head.Position + Vector3.new(0,0.5,0))
                    local bottom = Camera:WorldToViewportPoint(hrp.Position - Vector3.new(0,3,0))
                    local height = math.abs(bottom.Y - top.Y)
                    local width = height / 2

                    esp.Box.Position = Vector2.new(pos.X - width/2, pos.Y - height/2)
                    esp.Box.Size = Vector2.new(width, height)
                    esp.Box.Visible = true
                    esp.Box.Color = Color3.fromRGB(0, 255, 0)

                    esp.Name.Text = player.Name
                    esp.Name.Position = Vector2.new(pos.X, pos.Y - height/2 - 15)
                    esp.Name.Color = Color3.fromRGB(255, 255, 255)
                    esp.Name.Visible = true

                    -- Arma equipada
                    local tool = player.Character:FindFirstChildOfClass("Tool")
                    if tool then
                        esp.Weapon.Text = "[" .. tool.Name .. "]"
                        esp.Weapon.Position = Vector2.new(pos.X, pos.Y - height/2 - 30)
                        esp.Weapon.Color = Color3.fromRGB(255, 255, 0)
                        esp.Weapon.Visible = true
                    else
                        esp.Weapon.Visible = false
                    end
                else
                    esp.Box.Visible = false
                    esp.Name.Visible = false
                    esp.Weapon.Visible = false
                end
            end
        else
            esp.Box.Visible = false
            esp.Name.Visible = false
            esp.Weapon.Visible = false
        end
    end
end)
