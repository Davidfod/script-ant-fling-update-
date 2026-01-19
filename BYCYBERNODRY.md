-- SERVIÇOS
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer
local AntiFlingEnabled = false

-- CRIANDO A INTERFACE
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "CyberNodry_v2"
ScreenGui.Parent = CoreGui
ScreenGui.ResetOnSpawn = false

-- FRAME PRINCIPAL (DRAGGABLE)
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 200, 0, 130)
MainFrame.Position = UDim2.new(0.5, -100, 0.5, -65)
MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true 
MainFrame.Parent = ScreenGui

local UICorner = Instance.new("UICorner")
UICorner.Parent = MainFrame

-- TÍTULO / CRÉDITOS
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 35)
Title.BackgroundTransparency = 1
Title.Text = "CyberNodry - AntiFling"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 14
Title.Parent = MainFrame

-- BOTÃO TOGGLE
local ToggleBtn = Instance.new("TextButton")
ToggleBtn.Size = UDim2.new(0, 170, 0, 45)
ToggleBtn.Position = UDim2.new(0.5, -85, 0.5, 5)
ToggleBtn.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
ToggleBtn.Text = "STATUS: OFF"
ToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleBtn.Font = Enum.Font.GothamSemibold
ToggleBtn.TextSize = 13
ToggleBtn.Parent = MainFrame

local BtnCorner = Instance.new("UICorner")
BtnCorner.Parent = ToggleBtn

-- BOTÕES DE CONTROLE (MIN/CLOSE)
local MinBtn = Instance.new("TextButton")
MinBtn.Size = UDim2.new(0, 25, 0, 25)
MinBtn.Position = UDim2.new(1, -60, 0, 5)
MinBtn.Text = "-"
MinBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
MinBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MinBtn.Parent = MainFrame

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 25, 0, 25)
CloseBtn.Position = UDim2.new(1, -30, 0, 5)
CloseBtn.Text = "X"
CloseBtn.BackgroundColor3 = Color3.fromRGB(120, 0, 0)
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.Parent = MainFrame

--- LÓGICA OTIMIZADA ---

local function NoCollideLoop()
    if AntiFlingEnabled then
        local char = LocalPlayer.Character
        if char then
            for _, player in pairs(Players:GetPlayers()) do
                if player ~= LocalPlayer and player.Character then
                    -- Em vez de loop em cada parte, desativamos apenas as principais ou o char inteiro
                    for _, part in pairs(player.Character:GetChildren()) do
                        if part:IsA("BasePart") then
                            part.CanCollide = false
                            -- Zera a velocidade para impedir o impacto do fling
                            part.Velocity = Vector3.new(0,0,0)
                            part.RotVelocity = Vector3.new(0,0,0)
                        end
                    end
                end
            end
        end
    end
end

-- Conexão leve
local connection
ToggleBtn.MouseButton1Click:Connect(function()
    AntiFlingEnabled = not AntiFlingEnabled
    if AntiFlingEnabled then
        ToggleBtn.Text = "STATUS: PROTEGIDO"
        ToggleBtn.BackgroundColor3 = Color3.fromRGB(40, 180, 40)
        -- Usamos Heartbeat que é mais estável para física
        connection = RunService.Heartbeat:Connect(NoCollideLoop)
    else
        ToggleBtn.Text = "STATUS: OFF"
        ToggleBtn.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
        if connection then connection:Disconnect() end
    end
end)

--- INTERFACE ---

MinBtn.MouseButton1Click:Connect(function()
    ToggleBtn.Visible = not ToggleBtn.Visible
    MainFrame:TweenSize(ToggleBtn.Visible and UDim2.new(0, 200, 0, 130) or UDim2.new(0, 200, 0, 35), "Out", "Quad", 0.2, true)
end)

CloseBtn.MouseButton1Click:Connect(function()
    if connection then connection:Disconnect() end
    ScreenGui:Destroy()
end)
