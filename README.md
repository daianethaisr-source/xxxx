-- CONFIG
local NPC = script.Parent
local Humanoid = NPC:WaitForChild("Humanoid")
local Root = NPC:WaitForChild("HumanoidRootPart")

local ATTACK_RANGE = 12
local DAMAGE = 8
local ATTACKS_PER_SECOND = 10 -- ⚡ VELOCIDADE DO ATAQUE

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local lastAttack = 0
local attackInterval = 1 / ATTACKS_PER_SECOND

-- FUNÇÃO: pegar alvo mais próximo
local function getTarget()
	local closestHumanoid
	local closestDistance = ATTACK_RANGE

	for _, player in ipairs(Players:GetPlayers()) do
		local char = player.Character
		if char then
			local hrp = char:FindFirstChild("HumanoidRootPart")
			local hum = char:FindFirstChild("Humanoid")

			if hrp and hum and hum.Health > 0 then
				local dist = (hrp.Position - Root.Position).Magnitude
				if dist < closestD
