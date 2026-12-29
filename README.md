
-- LocalScript: put in StarterPlayer > StarterPlayerScripts
local UIS = game:GetService("UserInputService")
local player = game:GetService("Players").LocalPlayer
local remote = game:GetService("ReplicatedStorage"):WaitForChild("FootballAction")

local keys = {
	[Enum.KeyCode.F] = "Shoot",
	[Enum.KeyCode.R] = "Flick",
	[Enum.KeyCode.E] = "Dribble",
	[Enum.KeyCode.Q] = "Tackle",
	[Enum.KeyCode.G] = "Dive",
}

UIS.InputBegan:Connect(function(input, typing)
	local action = keys[input.KeyCode]
	if typing or not action then return end
	remote:FireServer(action, workspace.CurrentCamera.CFrame.LookVector)
end)

remote.OnClientEvent:Connect(function(action)
	local root = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	if not root then return end
	local forward = root.CFrame.LookVector
	local up = action == "Dive" and 25 or 0
	root.AssemblyLinearVelocity = forward * 60 + Vector3.new(0, up, 0)
end)
