local SpeedModule = require(script.Parent.SpeedModule)
local pad = workspace:WaitForChild("SpeedPad")

pad.Touched:Connect(function(hit)
	local player = game.Players:GetPlayerFromCharacter(hit.Parent)
	if player then
		SpeedModule.Boost(player, 32, 5)
	end
end)
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local tool = script.Parent
local player = game.Players.LocalPlayer
local mouse = player:GetMouse()

tool.Activated:Connect(function()
	local target = mouse.Target
	if target and target.Parent then
		ReplicatedStorage.SwingEvent:FireServer(target.Parent)
	end
end)
