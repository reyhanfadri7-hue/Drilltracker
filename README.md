
local Players = game:GetService("Players")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "DrillTrackerTest"
gui.ResetOnSpawn = false

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 280, 0, 130)
frame.Position = UDim2.new(0.5, -140, 0.5, -65)
frame.BackgroundColor3 = Color3.fromRGB(12, 12, 12)
frame.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = frame

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(255, 35, 45)
stroke.Thickness = 2
stroke.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 45)
title.BackgroundTransparency = 1
title.Text = "DRILL TRACKER"
title.TextColor3 = Color3.fromRGB(255, 40, 50)
title.TextSize = 22
title.Font = Enum.Font.GothamBold
title.Parent = frame

local status = Instance.new("TextLabel")
status.Position = UDim2.new(0, 0, 0, 55)
status.Size = UDim2.new(1, 0, 0, 35)
status.BackgroundTransparency = 1
status.Text = "SCRIPT LOADED SUCCESSFULLY"
status.TextColor3 = Color3.fromRGB(255, 255, 255)
status.TextSize = 13
status.Font = Enum.Font.Gotham
status.Parent = frame

gui.Parent = player:WaitForChild("PlayerGui")
