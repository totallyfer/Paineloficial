--========================================================--
-- 🔊 SONS PERSONALIZADOS (PASSOS + PULO)
--========================================================--

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

local FOOTSTEP_ID = "rbxassetid://89746938623207"
local JUMP_ID     = "rbxassetid://76693372307958"

local function aplicarSons(char)
	local root = char:FindFirstChild("HumanoidRootPart")
	if not root then return end

	for _,s in ipairs(root:GetChildren()) do
		if s:IsA("Sound") then
			if s.Name == "Running" then
				s.SoundId = FOOTSTEP_ID
				s.Volume = 0.3
			elseif s.Name == "Jumping" then
				s.SoundId = JUMP_ID
				s.Volume = 0.3
			end
		end
	end
end

for _,v in ipairs(Workspace:GetChildren()) do
	if v:FindFirstChild("HumanoidRootPart") then
		aplicarSons(v)
	end
end

Workspace.ChildAdded:Connect(function(c)
	if c:WaitForChild("HumanoidRootPart",3) then
		aplicarSons(c)
	end
end)

--========================================================--
-- 🧠 GUI BASE
--========================================================--

local LocalPlayer = Players.LocalPlayer
local gui = Instance.new("ScreenGui", LocalPlayer:WaitForChild("PlayerGui"))
gui.Name = "FTF_MASTER_GUI"
gui.ResetOnSpawn = false

--========================================================--
-- 🔥 ESP (JOGADORES + PORTAS)
--========================================================--

local ESP_ON = false
local espObjs = {}

local function highlight(obj, color)
	if obj:FindFirstChild("ESP_HIGHLIGHT") then return end
	local h = Instance.new("Highlight")
	h.Name = "ESP_HIGHLIGHT"
	h.FillColor = color
	h.OutlineColor = color
	h.FillTransparency = 0.6
	h.OutlineTransparency = 0.1
	h.Parent = obj
	table.insert(espObjs, obj)
end

local function ativarESP()
	for _,p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and p.Character then
			highlight(p.Character, Color3.fromRGB(255,0,0))
		end
	end

	for _,m in ipairs(Workspace:GetDescendants()) do
		if m:IsA("Model") then
			local n = m.Name:lower()
			if n:find("door") or n:find("exit") then
				local aberta = false
				if m:FindFirstChild("IsOpen") and m.IsOpen.Value then aberta = true end
				if m:FindFirstChild("Open") and m.Open.Value then aberta = true end
				if m:FindFirstChild("Opened") and m.Opened.Value then aberta = true end

				local cor = aberta and Color3.fromRGB(50,255,50)
					or Color3.fromRGB(255,220,0)

				highlight(m, cor)
			end
		end
	end
end

local function desligarESP()
	for _,o in ipairs(espObjs) do
		if o:FindFirstChild("ESP_HIGHLIGHT") then
			o.ESP_HIGHLIGHT:Destroy()
		end
	end
	espObjs = {}
end

--========================================================--
-- 🖥️ PC PROGRESS
--========================================================--

local PC_ENABLED = false

local function corGradiente(p)
	if p >= 1 then return Color3.fromRGB(0,255,0) end
	if p < 0.5 then
		return Color3.fromRGB(255,255*p*2,255*p*2)
	else
		return Color3.fromRGB(255,255-((p-0.5)*2*255),0)
	end
end

local function setupPC(pc)
	if pc:FindFirstChild("ProgressBar") then return end

	local guiB = Instance.new("BillboardGui", pc)
	guiB.Name = "ProgressBar"
	guiB.Size = UDim2.new(0,160,0,16)
	guiB.StudsOffset = Vector3.new(0,2.6,0)
	guiB.AlwaysOnTop = true
	guiB.Enabled = PC_ENABLED

	local bg = Instance.new("Frame", guiB)
	bg.Size = UDim2.new(1,0,1,0)
	bg.BackgroundColor3 = Color3.fromRGB(0,0,0)

	local bar = Instance.new("Frame", bg)
	bar.Size = UDim2.new(0,0,1,0)

	local txt = Instance.new("TextLabel", bg)
	txt.Size = UDim2.new(1,0,1,0)
	txt.BackgroundTransparency = 1
	txt.TextScaled = true
	txt.Font = Enum.Font.SciFi
	txt.TextColor3 = Color3.new(1,1,1)

	local hl = Instance.new("Highlight", pc)
	hl.Name = "ComputerHighlight"
	hl.Enabled = PC_ENABLED

	local save = 0

	RunService.Heartbeat:Connect(function()
		if not PC_ENABLED then return end

		local highest = 0
		for _,p in ipairs(pc:GetChildren()) do
			if p:IsA("BasePart") and p.Name:match("ComputerTrigger") then
				for _,t in ipairs(p:GetTouchingParts()) do
					local pl = Players:GetPlayerFromCharacter(t.Parent)
					if pl then
						local m = pl:FindFirstChild("TempPlayerStatsModule")
						if m and not m.Ragdoll.Value then
							highest = math.max(highest, m.ActionProgress.Value)
						end
					end
				end
			end
		end

		save = math.max(save, highest)
		bar.Size = UDim2.new(save,0,1,0)
		bar.BackgroundColor3 = corGradiente(save)

		if save >= 1 then
			txt.Text = "COMPLETED"
			hl.FillColor = Color3.fromRGB(0,255,0)
		else
			txt.Text = math.floor(save*100).."%"
		end
	end)
end

task.spawn(function()
	local lastMap
	while true do
		local current = tostring(ReplicatedStorage.CurrentMap.Value)
		if current ~= lastMap then
			lastMap = current
			local map = Workspace:FindFirstChild(current)
			if map then
				for _,o in ipairs(map:GetChildren()) do
					if o.Name == "ComputerTable" then
						setupPC(o)
					end
				end
			end
		end
		task.wait(1)
	end
end)

--========================================================--
-- 🔁 GET UP (TEMPO REAL)
--========================================================--

local getupGui = Instance.new("ScreenGui", gui)
getupGui.Enabled = false
getupGui.ResetOnSpawn = false

local lista = Instance.new("Frame", getupGui)
lista.Size = UDim2.new(0,250,0,400)
lista.Position = UDim2.new(1,-20,1,-20)
lista.AnchorPoint = Vector2.new(1,1)
lista.BackgroundTransparency = 1

local layout = Instance.new("UIListLayout", lista)
layout.SortOrder = Enum.SortOrder.LayoutOrder
layout.VerticalAlignment = Enum.VerticalAlignment.Bottom
layout.Padding = UDim.new(0,5)

local function gradiente(p)
	if p >= 1 then return Color3.fromRGB(0,255,0) end
	if p > 0.5 then
		local t = (p - 0.5) * 2
		return Color3.fromRGB(255 * (1 - t), 255, 0)
	else
		local t = p * 2
		return Color3.fromRGB(255, 255 * t, 0)
	end
end

local function criarGetUp(plr)
	local lbl = Instance.new("TextLabel", lista)
	lbl.Size = UDim2.new(1,0,0,35)
	lbl.BackgroundTransparency = 1
	lbl.TextScaled = true
	lbl.Font = Enum.Font.GothamBold
	lbl.TextXAlignment = Enum.TextXAlignment.Right
	lbl.TextStrokeTransparency = 0.4

	local inicio = tick()
	local duracao = 28

	local conn
	conn = RunService.RenderStepped:Connect(function()
		lbl.Visible = PC_ENABLED
		local restante = duracao - (tick() - inicio)
		local progress = math.clamp(restante / duracao, 0, 1)

		if restante > 0 then
			lbl.Text = string.format("%s - %.1fs", plr.Name, restante)
			lbl.TextColor3 = gradiente(progress)
		else
			lbl.Text = plr.Name .. " levantou!"
			lbl.TextColor3 = Color3.fromRGB(0,200,255)
			conn:Disconnect()
			task.delay(2,function()
				lbl:Destroy()
			end)
		end
	end)
end

local function monitor(plr)
	local function char(c)
		local hum = c:WaitForChild("Humanoid")
		hum:GetPropertyChangedSignal("PlatformStand"):Connect(function()
			if hum.PlatformStand then
				criarGetUp(plr)
			end
		end)
	end
	if plr.Character then char(plr.Character) end
	plr.CharacterAdded:Connect(char)
end

for _,p in ipairs(Players:GetPlayers()) do monitor(p) end
Players.PlayerAdded:Connect(monitor)

--========================================================--
-- 🔘 BOTÃO ON / OFF
--========================================================--

local btn = Instance.new("TextButton", gui)
btn.Size = UDim2.new(0,120,0,60)
btn.Position = UDim2.new(0,10,0,10)
btn.BackgroundColor3 = Color3.fromRGB(25,25,25)
btn.BorderSizePixel = 0
btn.Text = "OFF"
btn.TextScaled = true
btn.Font = Enum.Font.GothamBold
btn.TextColor3 = Color3.fromRGB(255,80,80)

btn.MouseButton1Click:Connect(function()
	PC_ENABLED = not PC_ENABLED
	ESP_ON = PC_ENABLED

	if PC_ENABLED then
		btn.Text = "ON"
		btn.TextColor3 = Color3.fromRGB(80,255,80)
		ativarESP()
	else
		btn.Text = "OFF"
		btn.TextColor3 = Color3.fromRGB(255,80,80)
		desligarESP()
	end

	for _,d in ipairs(Workspace:GetDescendants()) do
		if d:IsA("BillboardGui") and d.Name == "ProgressBar" then
			d.Enabled = PC_ENABLED
		elseif d:IsA("Highlight") and d.Name == "ComputerHighlight" then
			d.Enabled = PC_ENABLED
		end
	end

	getupGui.Enabled = PC_ENABLED
end)

print("✅ SCRIPT ORIGINAL — SEM OFUSCAÇÃO")
