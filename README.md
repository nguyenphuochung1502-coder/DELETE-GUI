local Players = game:GetService("Players")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

if player.PlayerGui:FindFirstChild("DeleteGUI") then
	player.PlayerGui.DeleteGUI:Destroy()
end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "DeleteGUI"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.Parent = playerGui

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 200, 0, 100)
frame.Position = UDim2.new(0.5, -100, 0.5, -50)
frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
frame.Active = true
frame.Parent = screenGui

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 30)
title.Position = UDim2.new(0, 0, -0.1, 0)
title.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
title.Text = "DELETE GUI"
title.Font = Enum.Font.GothamBold
title.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
title.TextStrokeTransparency = 0
title.BackgroundTransparency = 1
title.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextScaled = true
title.Parent = frame

local button = Instance.new("TextButton")
button.Size = UDim2.new(0.5, 0, 0.5, 0)
button.Position = UDim2.new(0.5, 0, 0.65, 0)
button.AnchorPoint = Vector2.new(0.5, 0.5)
button.Text = "DELETE ALL KILLER"
button.TextScaled = true
button.Font = Enum.Font.GothamBold
button.TextStrokeColor3 = Color3.new(0, 0, 0)
button.TextStrokeTransparency = 0
button.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
button.TextColor3 = Color3.fromRGB(255, 255, 255)
button.Parent = frame

local dragging = false
local dragInput, dragStart, startPos

local targets = {
	KillerPath = true,
	Spinner = true,
	Kill = true
}

frame.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 
	or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = frame.Position

		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

frame.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement 
	or input.UserInputType == Enum.UserInputType.Touch then
		dragInput = input
	end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
	if input == dragInput and dragging then
		local delta = input.Position - dragStart
		frame.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)

button.MouseButton1Click:Connect(function()
	for _, obj in ipairs(game:GetDescendants()) do
		if targets[obj.Name] and (obj:IsA("Model") or obj:IsA("Part")) then
			obj:Destroy()
		end
	end
end)
