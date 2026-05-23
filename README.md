-- Referências aos serviços
local Players = game:GetService("Players")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Criando a Interface Principal
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "MeuMenuJogo"
screenGui.Parent = playerGui

-- Criando o Painel (Frame)
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 200, 0, 150)
frame.Position = UDim2.new(0.5, -100, 0.5, -75)
frame.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
frame.BorderSizePixel = 2
frame.Parent = screenGui

-- Título do Menu
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 30)
title.Text = "Menu de Exemplo"
title.TextColor3 = Color3.new(1, 1, 1)
title.BackgroundTransparency = 1
title.Parent = frame

-- Exemplo de Botão Interativo (Mudar Cor do Fundo)
local button = Instance.new("TextButton")
button.Size = UDim2.new(0.8, 0, 0, 40)
button.Position = UDim2.new(0.1, 0, 0.4, 0)
button.Text = "Mudar Cor do Menu"
button.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
button.TextColor3 = Color3.new(1, 1, 1)
button.Parent = frame

-- Lógica do Botão
button.MouseButton1Click:Connect(function()
    -- Gera uma cor aleatória
    frame.BackgroundColor3 = Color3.new(math.random(), math.random(), math.random())
    print("A cor do menu foi alterada!")
end)
