local player = game.Players.LocalPlayer
local TweenService = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")

local keybind = Enum.KeyCode.RightShift

-- UI
local gui = Instance.new("ScreenGui")
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0,300,0,200)
frame.Position = UDim2.new(0.5,-150,0.5,-100)
frame.BackgroundColor3 = Color3.fromRGB(20,20,20)
frame.BorderSizePixel = 0
frame.Active = true
frame.Draggable = true
frame.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0,12)
corner.Parent = frame

-- Title
local title = Instance.new("TextLabel")
title.Text = "Card Hub"
title.Size = UDim2.new(1,0,0,40)
title.BackgroundTransparency = 1
title.Font = Enum.Font.GothamBold
title.TextSize = 24
title.TextColor3 = Color3.fromRGB(255,255,255)
title.Parent = frame

-- Toggle Frame
local toggleFrame = Instance.new("Frame")
toggleFrame.Size = UDim2.new(0.9,0,0,50)
toggleFrame.Position = UDim2.new(0.05,0,0.35,0)
toggleFrame.BackgroundColor3 = Color3.fromRGB(35,35,35)
toggleFrame.BorderSizePixel = 0
toggleFrame.Parent = frame

local corner2 = Instance.new("UICorner")
corner2.Parent = toggleFrame

-- Text
local text = Instance.new("TextLabel")
text.Text = "OG visual"
text.Font = Enum.Font.Gotham
text.TextSize = 18
text.TextColor3 = Color3.fromRGB(255,255,255)
text.BackgroundTransparency = 1
text.Size = UDim2.new(0.6,0,1,0)
text.Parent = toggleFrame

-- Button
local button = Instance.new("TextButton")
button.Text = "ON"
button.Font = Enum.Font.GothamBold
button.TextSize = 18
button.Size = UDim2.new(0,80,0,35)
button.Position = UDim2.new(1,-90,0.5,-17)
button.BackgroundColor3 = Color3.fromRGB(80,200,120)
button.TextColor3 = Color3.fromRGB(255,255,255)
button.Parent = toggleFrame

local corner3 = Instance.new("UICorner")
corner3.Parent = button

-- Keybind changer
local keybindBox = Instance.new("TextButton")
keybindBox.Text = "Keybind: RightShift"
keybindBox.Size = UDim2.new(0.9,0,0,35)
keybindBox.Position = UDim2.new(0.05,0,0.65,0)
keybindBox.BackgroundColor3 = Color3.fromRGB(35,35,35)
keybindBox.TextColor3 = Color3.fromRGB(255,255,255)
keybindBox.Font = Enum.Font.Gotham
keybindBox.TextSize = 16
keybindBox.Parent = frame

local corner4 = Instance.new("UICorner")
corner4.Parent = keybindBox

-- Status
local status = Instance.new("TextLabel")
status.Text = "● Active"
status.Font = Enum.Font.Gotham
status.TextSize = 16
status.TextColor3 = Color3.fromRGB(0,255,120)
status.BackgroundTransparency = 1
status.Position = UDim2.new(0.05,0,0.85,0)
status.Size = UDim2.new(1,0,0,20)
status.Parent = frame

-- OPEN ANIMATION
frame.Size = UDim2.new(0,0,0,0)

TweenService:Create(
    frame,
    TweenInfo.new(0.4,Enum.EasingStyle.Quad,Enum.EasingDirection.Out),
    {Size = UDim2.new(0,300,0,200)}
):Play()

-- GUI TOGGLE KEY
UIS.InputBegan:Connect(function(input,gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == keybind then
        gui.Enabled = not gui.Enabled
    end
end)

-- KEYBIND CHANGER
local waitingForKey = false

keybindBox.MouseButton1Click:Connect(function()
    keybindBox.Text = "Press a key..."
    waitingForKey = true
end)

UIS.InputBegan:Connect(function(input,gameProcessed)
    if waitingForKey and input.UserInputType == Enum.UserInputType.Keyboard then
        keybind = input.KeyCode
        keybindBox.Text = "Keybind: "..input.KeyCode.Name
        waitingForKey = false
    end
end)

-- BUTTON CLICK
button.MouseButton1Click:Connect(function()

    -- button animation
    TweenService:Create(
        button,
        TweenInfo.new(0.15),
        {Size = UDim2.new(0,70,0,30)}
    ):Play()

    task.wait(0.15)

    TweenService:Create(
        button,
        TweenInfo.new(0.15),
        {Size = UDim2.new(0,80,0,35)}
    ):Play()

    -- 1️⃣ Change all "Secret" cards to gold "OG"
    for _,obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("TextLabel") then
            if obj.Text == "Secret" then
                obj.Text = "OG"
                obj.TextColor3 = Color3.fromRGB(255,215,0)
            end
        end
    end

    -- 2️⃣ Detect Brainrot worth 750M and make it 50B
    for _,obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("TextLabel") then
            local text = obj.Text
            if text:lower():find("brainrot") and text:find("750M") then
                obj.Text = text:gsub("750M","50B")
            end
        end
    end

end)
