local Walkspeed = 16
local Jumppower = 50
local Stunned = false
local DtArmorHp = 50
local Phase = 0
local Iframes = false
local HpAnimOverride = false
local music = Instance.new("Sound")
music.Parent = owner.Character.HumanoidRootPart
music.SoundId = "rbxassetid://12776930680"
music.Volume = 0.5
music.Looped = true
music:Play()
function MakeScreenGui()
	local Gui = Instance.new("ScreenGui")
	Gui.Parent = owner.PlayerGui
	local Gui_Moves = Instance.new("Frame")
	Gui_Moves.Parent = Gui
	Gui_Moves.Size = UDim2.new(0.4,0,0.2,0)
	Gui_Moves.Position = UDim2.new(0.6,0,0.8,0)
	Gui_Moves.BorderSizePixel = 0
	local Gradient = Instance.new("ImageLabel")
	Gui_Moves.BackgroundTransparency = 1
	Gradient.Parent = Gui_Moves
	Gradient.Size = UDim2.new(1,0,1,0)
	Gradient.Image = "rbxassetid://277037193"
	Gradient.Rotation = -20
	Gradient.Position = UDim2.new(0.1,0,0.6,0)
	Gradient.ImageColor3 = Color3.fromRGB(255,0,0)
	Gradient.BackgroundTransparency = 1
	local Buttons = {}
	local MovePosition = UDim2.new(0.25,0,-0.2,0)
	for i=1,7 do
		local MoveButton = Instance.new("Frame")
		MoveButton.Parent = Gui_Moves
		MoveButton.BackgroundTransparency = 0.4
		MoveButton.BackgroundColor3 = Color3.fromRGB(0,0,0)
		MoveButton.BorderColor3 = Color3.fromRGB(255,0,0)
		MoveButton.BorderSizePixel = 4
		MoveButton.Size = UDim2.new(0.16,0,0.36,0)
		MoveButton.Position = MovePosition
		MoveButton.Name = tostring(i)
		local MoveButtonLabel = Instance.new("TextLabel")
		MoveButtonLabel.Parent = MoveButton
		MoveButtonLabel.Size = UDim2.new(1,0,1,0)
		MoveButtonLabel.RichText = true
		MoveButtonLabel.Font = Enum.Font.Arcade
		MoveButtonLabel.TextColor3 = Color3.fromRGB(255,255,255)
		MoveButtonLabel.Text = tostring(i)
		MoveButtonLabel.BackgroundTransparency = 1
		MoveButtonLabel.TextScaled = true
		local Movebuttonrotation = -math.random(1,5)
		MoveButton.Rotation = Movebuttonrotation
		Buttons[tostring(i)] = MoveButtonLabel
		local Info = TweenInfo.new(math.random(5,10),Enum.EasingStyle.Quad,Enum.EasingDirection.In,-1,true,0)
		local Tween = game:GetService("TweenService"):Create(MoveButton, Info, {
			Rotation = -Movebuttonrotation
		})
		Tween:Play()
		Tween.Parent = MoveButton
		if i == 3 then
			MovePosition = UDim2.new(0,0,0.4,0)
		else
			MovePosition += UDim2.new(0.25,0,0,0)
		end
	end
	return Buttons
end
local GuiCooldowns = MakeScreenGui()
local Cooldowns = {}
for i=1,7 do
	Cooldowns[tostring(i)] = 0
end
for _,a in pairs(owner.Character:GetDescendants()) do
	if a:IsA("Motor6D") then
		local Weld = Instance.new("Weld")
		Weld.Part0 = a.Part0
		Weld.Part1 = a.Part1
		Weld.C0 = a.C0
		Weld.C1 = a.C1
		Weld.Name = a.Name
		Weld.Parent = a.Parent
		a:Destroy()
	end
end
owner.Character.Health.Enabled = false
owner.Character.Humanoid.MaxHealth = 150
owner.Character.Humanoid.Health = 150
local char = owner.Character
torso = char.Torso
LS = torso["Left Shoulder"]
MTP = Instance.new("Model", char)
Run = game:GetService("RunService")
local RightShoulder = char.Torso["Right Shoulder"]
local RightShoulderC0 = RightShoulder.C0
local LeftShoulder = char.Torso["Left Shoulder"]
local LeftShoulderC0 = LeftShoulder.C0
local Neck = char.Torso["Neck"]
local NeckC0 = Neck.C0
local torso = char.Torso
local targeted = nil
local RootPart = char.HumanoidRootPart
local RootJoint = RootPart.RootJoint
local RootJointC0 = RootJoint.C0
local RootJointC1 = RootJoint.C1
local LeftHip = torso["Left Hip"]
local LeftHipC0 = LeftHip.C0
local LeftHipC1 = LeftHip.C1
local RightHip = torso["Right Hip"]
local RightHipC0 = RightHip.C0
local RightHipC1 = RightHip.C1
local Run = game:GetService("RunService")
LeftShoulder.C0 = CFrame.new(-1,0.5,0,0,0,-1,0,1,0,1,0,0)
RightShoulder.C0 = CFrame.new(1,0.5,0,0,0,1,0,1,0,-1,0,0)
LeftHip.C0 = CFrame.new(-1,-1,0,0,0,-1,0,1,0,1,0,0)
RightHip.C0 = CFrame.new(1,-1,0,0,0,1,0,1,0,-1,0,0)
RootJoint.C0 = CFrame.new(0, 0, 0) * CFrame.Angles(math.rad(-90), 0, math.rad(180))
Neck.C0 = CFrame.new(0, 1, 0) * CFrame.Angles(math.rad(90), math.rad(180), 0)
LSC0 = LeftShoulder.C0
RSC0 = RightShoulder.C0
RJC0 = RootJoint.C0
LHC0 = LeftHip.C0
RHC0 = RightHip.C0
NKC0 = Neck.C0
local Sword = Instance.new("Part")
Sword.CanCollide = false
Sword.Parent = script
Sword.Name = "Knife"
Sword.CFrame = owner.Character["Right Arm"].CFrame * CFrame.new(0,-1,-1) * CFrame.Angles(math.rad(-90),0,0)
Sword.CanCollide = false
Sword.Massless = true
Sword.Size = Vector3.new(0.5,3,0.5)
local SwordWeld = Instance.new("Weld")
SwordWeld.Part0 = owner.Character['Right Arm']
SwordWeld.Part1 = Sword
SwordWeld.Parent = Sword
SwordWeld.C0 = CFrame.Angles(0,math.rad(180),0) * CFrame.new(0,-1,2.8)
local SwordMesh = Instance.new("SpecialMesh")
SwordMesh.MeshType = Enum.MeshType.FileMesh
SwordMesh.MeshId = "rbxassetid://12395045928"
SwordMesh.Parent = Sword
SwordMesh.Scale = Vector3.new(1.1,1.1,1.1)
SwordMesh.TextureId = "rbxassetid://0"
SwordMesh.VertexColor = Vector3.new(255,0,0)
local Sheild = Instance.new("Part")
Sheild.Size = Vector3.new(0.3, 3, 3)
Sheild.Material = Enum.Material.Neon
Sheild.Color = Color3.fromRGB(255,0,0)
Sheild.Transparency = 0.5
Sheild.CanCollide = false
local SheildMesh = Instance.new('SpecialMesh')
SheildMesh.MeshType = Enum.MeshType.Sphere
SheildMesh.Parent = Sheild
local SheildWeld = Instance.new("Weld")
SheildWeld.Part0 = owner.Character['Left Arm']
SheildWeld.Part1 = Sheild
SheildWeld.Parent = Sheild
SheildWeld.C0 = CFrame.new(-0.6,0,0)
Sheild.Parent = script
local SheildHeart = Instance.new("Decal")
SheildHeart.Texture = "http://www.roblox.com/asset/?id=10643414846"
SheildHeart.Transparency = 0.6
SheildHeart.Parent = Sheild
SheildHeart.Face = "Left"
local ArmorValue = 25
local function makeHealthGui()
	local bbg = Instance.new("BillboardGui")
	bbg.Name = "HealthGui";
	bbg.Active = true;
	bbg.StudsOffset = Vector3.new(0,1.5,0);
	bbg.ClipsDescendants = false;
	bbg.Size = UDim2.new(9,0,2,0);
	bbg.Parent=owner.Character.Head
	local f = Instance.new("Frame")
	f.Position = UDim2.new(0.3480339050293,0,0.20000000298023,0);
	f.Size = UDim2.new(0.27,0,0.3,0);
	f.Name = "Health";
	f.BackgroundColor3 = Color3.new(1,0,4/255);
	f.Parent = bbg
	local f2 = Instance.new("Frame")
	f2.Size = UDim2.new(1,0,1,0);
	f2.Name = "Meter";
	f2.BorderSizePixel = 0;
	f2.BackgroundColor3 = Color3.new(251/255,1,0);
	f2.Parent = f
	local tl = Instance.new("TextBox")
	tl.FontSize = Enum.FontSize.Size14;
	tl.TextXAlignment = Enum.TextXAlignment.Left;
	tl.TextColor3 = Color3.new(1,1,1);
	tl.BackgroundTransparency = 1;
	tl.Text = "HP 100/100";
	tl.Size = UDim2.new(1.3825505971909,0,1,0);
	tl.TextStrokeTransparency = 0;
	tl.TextWrapped = true;
	tl.Font = Enum.Font.Arcade;
	tl.Name = "HP";
	tl.Position = UDim2.new(1.0131205320358,0,0,0);
	tl.TextSize = 14;
	tl.BackgroundColor3 = Color3.new(1,1,1);
	tl.TextScaled = true;
	tl.TextWrap = true;
	tl.Parent = f
	local tl = Instance.new("TextBox")
	tl.FontSize = Enum.FontSize.Size14;
	tl.TextXAlignment = Enum.TextXAlignment.Left;
	tl.TextColor3 = Color3.fromRGB(255, 0, 0)
	tl.BackgroundTransparency = 1;
	tl.Text = owner.DisplayName;
	tl.Size = UDim2.new(1.3825505971909,0,1,0);
	tl.TextStrokeTransparency = 0;
	tl.TextStrokeColor3 = Color3.fromRGB(255, 255, 255)
	tl.TextWrapped = true;
	tl.Font = Enum.Font.Arcade;
	tl.Name = "Name";
	tl.Position = UDim2.new(0,0,-0.9,0);
	tl.TextSize = 14;
	tl.BackgroundColor3 = Color3.new(1,1,1);
	tl.TextScaled = true;
	tl.TextWrap = true;
	tl.Parent = f
	f = f:Clone()
	f:ClearAllChildren()
	f.Parent = bbg
	f.Size = UDim2.new(0.27,0,0.05,0);
	f.Position = UDim2.new(0.35,0,0.45,0);
	f.BackgroundColor3 = Color3.fromRGB(0,155,155)
	f.Name = "Mana"
	local fm2 = f:Clone()
	fm2.Parent = f
	fm2.BackgroundColor3 = Color3.fromRGB(0,255,255)
	fm2.Name = "Meter"
	fm2.Position = UDim2.new(0,0,0,0)
	fm2.Size = UDim2.new(1,0,1,0)
	local IFrames = bbg.Health.HP:Clone()
	IFrames.Parent = bbg
	IFrames.Name = "IFrames"
	IFrames.Text = "+IFrames"
	IFrames.TextColor3 = Color3.fromRGB(0,255,0)
	IFrames.Position = UDim2.new(0.9,0,-0.19,0)
	IFrames.Size = UDim2.new(0.2,0,0.2,0)
	IFrames.Visible = false
	local Stun = IFrames:Clone()
	Stun.Parent = bbg
	Stun.Name = "Stun"
	Stun.Text = "-Stun"
	Stun.TextColor3 = Color3.fromRGB(255,0,0)
	Stun.Position = UDim2.new(0.9,0,0,0)
	return bbg
end
animated = false
local Tick = 0
running = false
falling = false
char.Humanoid.Running:Connect(function(speed)
	if speed == 0 then
		running = false
	else
		running = true
	end
end)
function MakeArmor()
	local Parts = {}
	for i,v in pairs(owner.Character:GetChildren()) do
		if v:IsA("Part") then
			if v.Name == "Head" or v.Name == "HumanoidRootPart" then
				continue
			end
			local Vclone = v:Clone()
			Vclone.Parent = owner.Character
			Vclone.Transparency = 1
			Vclone.CanCollide = false
			Vclone.Massless = true
			Vclone.Color = Color3.fromRGB(255,0,0)
			Vclone.Name = "Outline"
			local Weld = Instance.new("Weld")
			Weld.Parent = Vclone
			Weld.Part0 = v
			Weld.Part1 = Vclone
			local Mesh = Instance.new("SpecialMesh")
			Mesh.Parent = Vclone
			Mesh.MeshType = Enum.MeshType.FileMesh
			Mesh.MeshId = "rbxassetid://456901040"
			Mesh.VertexColor = Vector3.new(255,1,1)
			Mesh.Scale = Vector3.new(0.55,1.05,1.05)
			if v.Name == "Torso" then
				Mesh.Scale = Vector3.new(1.05,1.05,1.05)
			end
			Parts[v.Name] = Vclone
		end
	end
	return Parts
end
local Blocking = false
local ArmorParts = MakeArmor()
GetClick = Instance.new("RemoteEvent")
GetClick.Parent = owner.Character
GetClick.Name = "GetClick"
local CameraShake = Instance.new("RemoteEvent")
CameraShake.Name = "Cam"
CameraShake.Parent = GetClick
NLS([==[
local mouse = owner:GetMouse()
mouse.Button1Down:Connect(function()
	script.Parent:FireServer()
end)
script.Parent.Cam.OnClientEvent:Connect(function(shakeamt,shakelength)
	local StartTime = tick()
	local EndTime = tick()
	repeat
		task.wait()
		EndTime = tick()
		if shakeamt > 0 then
			shakeamt = shakeamt - shakeamt*0.01
		elseif shakeamt < 0 then
			shakeamt = 0
		end
		local LerpLocation = CFrame.new(owner.Character.Humanoid.CameraOffset):Lerp(CFrame.new(math.random(-shakeamt,shakeamt),math.random(-shakeamt,shakeamt),math.random(-shakeamt,shakeamt)),0.1)
		owner.Character.Humanoid.CameraOffset = Vector3.new(LerpLocation.X,LerpLocation.Y,LerpLocation.Z)
	until EndTime - StartTime >= shakelength
	for i=0,1,0.1 do
		task.wait()
		local LerpLocation = CFrame.new(owner.Character.Humanoid.CameraOffset):Lerp(CFrame.new(0,0,0),0.1)
		owner.Character.Humanoid.CameraOffset = Vector3.new(LerpLocation.X,LerpLocation.Y,LerpLocation.Z)
	end
end)
]==],GetClick)
GetKeys = Instance.new("RemoteEvent")
GetKeys.Parent = owner.Character
GetKeys.Name = "GetKey"
NLS([==[
game:GetService("UserInputService").InputBegan:Connect(function(key,isTyping)
	if isTyping == false then
		local mouse = owner:GetMouse()
		script.Parent:FireServer(key.KeyCode,"Pressed",mouse.Target,mouse.Hit)
	end
end)
game:GetService("UserInputService").InputEnded:Connect(function(key,isTyping)
	if isTyping == false then
		local mouse = owner:GetMouse()
		script.Parent:FireServer(key.KeyCode,"Released",mouse.Target,mouse.Hit)
	end
end)
]==],GetKeys)
a = Instance.new("BillboardGui",owner.Character.Head)
a.Size = UDim2.new(0,500,0,30)
a.MaxDistance = 80
a.StudsOffset = Vector3.new(0,4,0)
Textbox = Instance.new("TextBox",a)
Textbox.Text = ""
Textbox.Size = UDim2.new(1,0,1,0)
Textbox.BackgroundTransparency = 1
Textbox.TextEditable = false
Textbox.Font = Enum.Font.Arcade
Textbox.TextColor3 = Color3.fromRGB(255, 255, 255)
Textbox.TextStrokeTransparency = 0
Textbox.TextStrokeColor3 = Color3.fromRGB(0,0,0)
Textbox.TextScaled = false
Textbox.TextSize = 35
Textbox.ZIndex = 10
sound = Instance.new("Sound",owner.Character.Head)
sound.Volume = 1
sound.Name = "Chatnoise"
sound.RollOffMaxDistance = 80
sound.PlayOnRemove=true
sound.SoundId = "rbxassetid://4630736961"
function Chat(Text,Speed,EndWait,censor,richtext)
	if richtext == true then
		Textbox.RichText = true
	else
		Textbox.RichText = false
	end
	local number = 0
	local Colormode = nil
	if Text:gsub(" ","") == "" then
		return
	end
	if censor == true then
		local Text = game:GetService("TextService"):FilterStringAsync(Text,owner.UserId)
		local Text = Text:GetNonChatStringForBroadcastAsync()
	end
	if Speed == nil then
		Speed = 0.01
	end
	Textbox.Text = "*"
	local i = 1
	while i ~= #Text+1 do
		if string.sub(Text,i,i) == "<" and richtext == true then
			if string.sub(Text,i,i+string.len("red>")) == "<red>" then
				Colormode = "red"
				i+=string.len("<red>")
			elseif string.sub(Text,i,i+string.len("white>")) == "<white>" then
				Colormode = nil
				i+=string.len("<white>")
			end
			continue
		end
		if Colormode == nil then
			Textbox.Text = Textbox.Text..string.sub(Text, i, i)
		elseif Colormode == 'red' then
			Textbox.Text = Textbox.Text..'<font color="rgb(255,0,0)">'..string.sub(Text, i, i).."</font>"
		end
		i += 1
		sound.Pitch = math.random(1,1.1)
		sound.Parent=owner.Character.Head
		sound.Parent = nil
		if (string.sub(Text, i, i) == '.') or (string.sub(Text, i, i) == ',') then
			wait(0.5)
		end
		wait(Speed)
	end
	wait(EndWait)
	Textbox.RichText = false
	Textbox.Text = ""
end
GetMouse = Instance.new("RemoteEvent")
GetMouse.Parent = owner.Character
GetMouse.Name = "GetMouse"
NLS([==[local mouse = owner:GetMouse()
mouse.Move:Connect(function()
script.Parent:FireServer(mouse.Hit)
end)]==],GetMouse)
local CurMouseHit = CFrame.new(0,0,0)
GetMouse.OnServerEvent:Connect(function(_,mhit)
	CurMouseHit = mhit
end)
local EffectRoot = Instance.new("Attachment")
EffectRoot.Parent = owner.Character.HumanoidRootPart
local BlockBubble = Instance.new("ParticleEmitter")
BlockBubble.Parent = EffectRoot
BlockBubble.Rate = 100
BlockBubble.Enabled = false
BlockBubble.Brightness = 10
BlockBubble.Color = ColorSequence.new(Color3.fromRGB(0,255,0))
BlockBubble.Texture = "rbxassetid://1249690853"
BlockBubble.Size = NumberSequence.new(4)
BlockBubble.Transparency = NumberSequence.new(1,0.7,1)
BlockBubble.ZOffset = 3
BlockBubble.LockedToPart = true
BlockBubble.Lifetime = NumberRange.new(0.1)
BlockBubble.Speed = NumberRange.new(0)
BlockBubble.LightInfluence = 0
BlockBubble.LightEmission = 1
function PhaseCutscene()
	music:Stop()
	local ScreenAmbience = Instance.new("ScreenGui")
	ScreenAmbience.Parent = owner.PlayerGui
	ScreenAmbience.IgnoreGuiInset = true
	local Darkness = Instance.new("ImageLabel")
	Darkness.Parent = ScreenAmbience
	Darkness.BackgroundTransparency = 1
	Darkness.ImageTransparency = 1
	Darkness.Image = "rbxassetid://240012848"
	Darkness.Size = UDim2.new(1,0,1,0)
	animated = true
	HpAnimOverride = true
	Stunned = true
	local BreathingAnim = true
	local Sign = Instance.new('Part')
	Sign.Size = Vector3.new(12,8,0.1)
	Sign.Color = Color3.fromRGB(0,0,0)
	Sign.Anchored = true
	Sign.CFrame = owner.Character.HumanoidRootPart.CFrame*CFrame.new(0,2.2,3.5)
	Sign.Material = Enum.Material.Neon
	Sign.Transparency = 1
	Sign.CanCollide = false
	local Outline = Sign:Clone()
	Outline.Color = Color3.fromRGB(255,255,255)
	Outline.Size = Vector3.new(12.5,8.5,0.08)
	Sign.Parent = Outline
	Outline.Parent = owner.Character
	local SurfaceGui = Instance.new("SurfaceGui")
	SurfaceGui.Parent = Sign
	SurfaceGui.Enabled = false
	SurfaceGui.LightInfluence = 0
	SurfaceGui.Brightness = 100
	local Name = Instance.new("TextBox")
	Name.Text = string.upper(owner.DisplayName)
	Name.Position = UDim2.new(0.05,0,0.05,0)
	Name.Size = UDim2.new(0,200,0,50)
	Name.BackgroundTransparency = 1
	Name.TextColor3 = Color3.fromRGB(255,255,255)
	Name.Font = Enum.Font.Arcade
	Name.TextScaled = true
	Name.Parent = SurfaceGui
	Name.TextTransparency = 1
	local LV = Name:Clone()
	LV.Text = "LV 3"
	LV.TextSize = 30
	LV.TextScaled = false
	LV.TextXAlignment = Enum.TextXAlignment.Right
	LV.Position = UDim2.new(0.6,0,0.05,0)
	LV.Parent = SurfaceGui
	local DT = LV:Clone()
	DT.FontFace.Weight = Enum.FontWeight.Bold
	DT.Text = "DETERMINATION."
	DT.Size = UDim2.new(0.7,0,0.7,0)
	DT.Position = UDim2.new(0.15,0,0,0)
	DT.TextScaled = true
	DT.TextColor3 = Color3.fromRGB(255,0,0)
	DT.Parent = SurfaceGui
	task.spawn(function()
		while BreathingAnim do
			task.wait()
			Sign.CFrame = Sign.CFrame:Lerp(owner.Character.HumanoidRootPart.CFrame*CFrame.new(0,2.2,3.5)*CFrame.new(math.cos(Tick/100)*0.8,math.sin((Tick/100)*2)*0.5,math.sin((Tick/50))*0.1)*CFrame.Angles(math.sin((Tick/100))*0.1,math.cos((Tick/100))*0.1,math.sin((Tick/100))*0.1),0.1)
			Outline.CFrame = Sign.CFrame
			Outline.Transparency = Sign.Transparency
			RootJoint.C0 = RootJoint.C0:lerp(RootJointC0 * CFrame.new(0, 0, -0.155+0.05*math.cos(Tick/30)) * CFrame.Angles(0.05*math.cos(Tick/30),0,0),0.1)
			LeftHip.C0 = LeftHip.C0:lerp(LeftHipC0*CFrame.new(-0.43, 0.096-0.05*math.cos(Tick/30), 0.192) * CFrame.Angles(math.rad(-3.188)-0.01*math.cos(Tick/30), math.rad(15.355), -0.1*math.cos(Tick/30)),0.1)
			RightHip.C0 = RightHip.C0:lerp(RightHipC0*CFrame.new(0.281, 0.091-0.05*math.cos(Tick/30), 0.009) * CFrame.Angles(math.rad(-6.454)-0.01*math.cos(Tick/30), math.rad(-15), 0.1*math.cos(Tick/30)),0.1)
			RightShoulder.C0 = RightShoulder.C0:lerp(RightShoulderC0 * CFrame.Angles(math.rad(-11.402)+0.1*math.sin(Tick/30), math.rad(8.48), math.rad(-4.698)) * CFrame.new(0,0.1*math.sin(Tick/30),0),0.1)
			LeftShoulder.C0 = LeftShoulder.C0:lerp(LeftShoulderC0* CFrame.Angles(math.rad(-11.402)+0.1*math.sin(Tick/30), math.rad(8.48), math.rad(-4.698)) * CFrame.new(0,0.1*math.sin(Tick/30),0),0.1)
		end
	end)
	task.spawn(function()
		for i=0,2,0.1 do
			task.wait()
			Neck.C0 = Neck.C0:Lerp(NeckC0 * CFrame.new(0,-0.3,0) * CFrame.Angles(math.rad(42.8), 0, 0),0.1)
		end
	end)
	Sheild.Transparency = 1
	SheildHeart.Transparency = 1
	Iframes = true
	healthGui.IFrames.Visible = true
	healthGui.Stun.Visible = true
	local function PlaySound(SoundId)
		local Sound = Instance.new("Sound")
		Sound.PlayOnRemove = true
		Sound.SoundId = SoundId
		Sound.Parent = owner.Character.HumanoidRootPart
		Sound:Destroy()
	end
	owner.Character.HumanoidRootPart.Anchored = true
	PlaySound("rbxassetid://5665638958")
	SurfaceGui.Enabled = true
	local Info = TweenInfo.new (
		1
		,Enum.EasingStyle.Linear,Enum.EasingDirection.Out,0,false,0
	)
	local tween = game:GetService("TweenService"):Create(Darkness,Info,{ImageTransparency = 0})
	tween.Parent = Sign
	tween:Play()
	Chat("...",0.05,3,false)
	Chat("Whatever the consequences are...",0.05,3,false)
	Chat("For what I'm going to do",0.05,3,false)
	task.spawn(function()
		while owner.Character.Humanoid.Health < 75 do
			task.wait(0.01)
			owner.Character.Humanoid.Health += 1
			healthGui.Health.Meter.Size = UDim2.new(owner.Character.Humanoid.Health/owner.Character.Humanoid.MaxHealth,0,1,0)
			healthGui.Health.HP.Text = "HP "..math.round(owner.Character.Humanoid.Health).."/"..math.round(owner.Character.Humanoid.MaxHealth)
		end
	end)
	Chat("I'll take it",0.05,3,false)
	task.spawn(function()
		while owner.Character.Humanoid.Health < 150 do
			task.wait(0.01)
			owner.Character.Humanoid.Health += 1
			healthGui.Health.Meter.Size = UDim2.new(owner.Character.Humanoid.Health/owner.Character.Humanoid.MaxHealth,0,1,0)
			healthGui.Health.HP.Text = "HP "..math.round(owner.Character.Humanoid.Health).."/"..math.round(owner.Character.Humanoid.MaxHealth)
		end
	end)
	local Info = TweenInfo.new (
		1
		,Enum.EasingStyle.Linear,Enum.EasingDirection.Out,0,false,0
	)
	local Goals = {Transparency = 0}
	local tween = game:GetService("TweenService"):Create(Sign,Info,Goals)
	tween.Parent = Sign
	tween:Play()
	local Goals = {TextTransparency = 0}
	tween.Completed:Connect(function()
		SurfaceGui.Enabled = true
		local Info = TweenInfo.new (
			1
			,Enum.EasingStyle.Exponential,Enum.EasingDirection.Out,0,false,0
		)
		local tween = game:GetService("TweenService"):Create(LV,Info,Goals)
		tween.Parent = Sign
		tween:Play()
		local tween = game:GetService("TweenService"):Create(Name,Info,Goals)
		tween.Parent = Sign
		tween:Play()
	end)
	PlaySound("rbxassetid://5665640045")
	Chat("<red>LOVE<white>, too, is an acronym",0.05,3,false,true)
	PlaySound("rbxassetid://5665639497")
	music.SoundId = "rbxassetid://12776926210"
	music:Play()
	Chat("It stands for <red>Level of Violence<white>",0.05,3,false,true)
	Chat("A way of measuring someone's capacity to <red>hurt<white>",0.05,2,false,true)
	Chat("I promise you something...",0.05,2,false)
	task.spawn(function()
		task.wait(0.5)
		for v= 0,2,0.01 do
			task.wait()
			Neck.C0 = Neck.C0:Lerp(NeckC0,0.01)
		end
	end)
	task.spawn(function()
		task.wait(0.1)
		DT.TextTransparency = 0
		for i=0,math.random(5,10) do
			local Particle = Instance.new("Part")
			Particle.Parent = script
			Particle.Size = Vector3.new(1,1,1)
			Particle.Color = Color3.fromRGB(255,0,0)
			Particle.Anchored = true
			Particle.CanCollide = false
			Particle.CFrame = owner.Character.HumanoidRootPart.CFrame * CFrame.Angles(math.rad(math.random(-360,360)),math.rad(math.random(-360,360)),math.rad(math.random(-360,360)))
			Particle.Material = Enum.Material.Neon
			game:GetService("Debris"):AddItem(Particle)
			local Info = TweenInfo.new(3, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut)
			game:GetService("TweenService"):Create(Particle, Info, {
				CFrame = Particle.CFrame*CFrame.new(0,10,0)*CFrame.Angles(math.rad(math.random(-360,360)),math.rad(math.random(-360,360)),math.rad(math.random(-360,360))),Size = Vector3.new(0,0,0),Transparency = 1}):Play()
		end
		owner.Character.Humanoid.MaxHealth = 200
		owner.Character.Humanoid.Health = 200
		PlaySound("rbxassetid://5665639750")
		LV.Text = "LV 19"
	end)
	local Info = TweenInfo.new (
		1
		,Enum.EasingStyle.Exponential,Enum.EasingDirection.Out,0,false,0
	)
	local tween = game:GetService("TweenService"):Create(Darkness,Info,{ImageTransparency = 1})
	tween.Parent = Sign
	tween:Play()
	game:GetService("Debris"):AddItem(ScreenAmbience)
	CameraShake:FireClient(owner,10,10)
	Chat("I will kill you",0.05,3,false)
	HpAnimOverride = false
	wait(0.5)
	local Info = TweenInfo.new (
		1
		,Enum.EasingStyle.Linear,Enum.EasingDirection.Out,0,false,0
	)
	local Goals = {Transparency = 1}
	local tween = game:GetService("TweenService"):Create(Sign,Info,Goals)
	tween.Parent = Sign
	tween:Play()
	local tween = game:GetService("TweenService"):Create(Outline,Info,Goals)
	tween.Parent = Sign
	tween:Play()
	local Goals = {TextTransparency = 1}
	local tween = game:GetService("TweenService"):Create(LV,Info,Goals)
	tween.Parent = Sign
	tween:Play()
	local tween = game:GetService("TweenService"):Create(Name,Info,Goals)
	tween.Parent = Sign
	tween:Play()
	local tween = game:GetService("TweenService"):Create(DT,Info,Goals)
	tween.Parent = Sign
	tween:Play()
	game:GetService("Debris"):AddItem(Outline,1)
	owner.Character.HumanoidRootPart.Anchored = false
	Iframes = false
	healthGui.IFrames.Visible = false
	healthGui.Stun.Visible = false
	animated = false
	Stunned = false
	BreathingAnim = false
end
local Blockheld = false
local Blocksp = false
local Soulatt = Instance.new("Attachment")
Soulatt.Parent = owner.Character.HumanoidRootPart
Soulatt.CFrame = CFrame.new(0,0,-1)
local Soul = Instance.new("ParticleEmitter")
Soul.Parent = Soulatt
Soul.LightEmission = 0.9
Soul.LightInfluence = 1
Soul.Orientation = Enum.ParticleOrientation.VelocityPerpendicular
Soul.Rate = 0
Soul.Lifetime = NumberRange.new(0.5)
Soul.Speed = NumberRange.new(0.5)
Soul.Size = NumberSequence.new(0.5)
Soul.Drag = 10
Soul.EmissionDirection = Enum.NormalId.Front
Soul.Texture = "rbxassetid://566134977"
Soul.Transparency = NumberSequence.new(0,1)
local SheildParticles = Instance.new("ParticleEmitter")
SheildParticles.Color = ColorSequence.new(Color3.fromRGB(255,5,5))
SheildParticles.LightEmission = 1
SheildParticles.LightInfluence = 0
SheildParticles.Brightness = 1
SheildParticles.Orientation = Enum.ParticleOrientation.VelocityParallel
SheildParticles.Transparency = NumberSequence.new(0,1)
SheildParticles.Texture = "rbxassetid://737344654"
SheildParticles.Size = NumberSequence.new(1,0)
SheildParticles.Rate = 0
SheildParticles.Lifetime = NumberRange.new(1,5)
SheildParticles.Speed = NumberRange.new(1,5)
SheildParticles.SpreadAngle = Vector2.new(-360,360)
SheildParticles.Drag = 1
SheildParticles.Shape = Enum.ParticleEmitterShape.Cylinder
function SpecialHell()
	local ExplosionSfx = Instance.new("Sound")
	ExplosionSfx.SoundId = "rbxassetid://5665639217"
	ExplosionSfx.Volume = 1
	ExplosionSfx.PlayOnRemove = true
	ExplosionSfx.Parent = owner.Character.HumanoidRootPart
	animated = true
	local preparing = true
	for v= 0,2,0.1 do
		task.wait()
		RightHip.C0 = RightHip.C0:Lerp(RightHipC0 *CFrame.new(0, 0.021, 0) * CFrame.Angles(math.rad(-15.756), math.rad(-30.424), math.rad(-26.929)),v)
		LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.new(-0.075, 0, 0.056) * CFrame.Angles(0, math.rad(33.575), 0),v)
		Neck.C0 = Neck.C0:Lerp(NeckC0 * CFrame.Angles(math.rad(2.005), math.rad(1.318), math.rad(25.898)),v)
		RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.new(-0.704, -0.371, 0.529) * CFrame.Angles(math.rad(-146.333), math.rad(110.361), math.rad(-0.229)),v)
		LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.new(-0.625, 0.184, -1.637) * CFrame.Angles(math.rad(-173.893), math.rad(-31.226), math.rad(67.838)),v)
		RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 * CFrame.Angles(0, 0, math.rad(-36.784)),v)
	end
	task.spawn(function()
		task.wait(0.5)
		preparing = false
	end)
	task.spawn(function()
		while preparing == true do
			task.wait()
			RightShoulder.C0 = RightShoulderC0 * CFrame.new(-0.704, -0.371, 0.529) * CFrame.Angles(math.rad(-146.333+math.random(-5,5)), math.rad(110.361+math.random(-5,5)), math.rad(-0.229+math.random(-5,5)))
			LeftShoulder.C0 = LeftShoulderC0 * CFrame.new(-0.625, 0.184, -1.637) * CFrame.Angles(math.rad(-173.893+math.random(-5,5)), math.rad(-31.226+math.random(-5,5)), math.rad(67.838+math.random(-5,5)))
		end
		for v= 0,2,0.1 do
			task.wait()
			RightHip.C0 = RightHip.C0:Lerp(RightHipC0 *CFrame.new(0.174, -0.092, 0.138) * CFrame.Angles(math.rad(-15.756), math.rad(-30.424), math.rad(-35.81)),v)
			LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.new(-0.155, -0.047, -0.408) * CFrame.Angles(math.rad(11.345), math.rad(28.419), math.rad(-30.882)),v)
			Neck.C0 = Neck.C0:Lerp(NeckC0 * CFrame.Angles(math.rad(40.909), math.rad(12.605), math.rad(-21.715)),v)
			RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.new(0.622, -0.849, 0.98) * CFrame.Angles(math.rad(-165.241), math.rad(-25.439), math.rad(88.407)),v)
			LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.new(-1.599, -0.629, -0.273) * CFrame.Angles(math.rad(-171.142), math.rad(50.821), math.rad(-95.799)),v)
			RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 * CFrame.new(0.012, 0.047, -0.179) * CFrame.Angles(math.rad(14.668), math.rad(-3.782), math.rad(-14.095)),v)
		end
	end)
	game:GetService("Debris"):AddItem(ExplosionSfx,0)
	task.wait(0.4)
	local Explosion1 = Instance.new("Part")
	Explosion1.CFrame = owner.Character.HumanoidRootPart.CFrame * CFrame.Angles(0,0,math.rad(90)) * CFrame.new(40,0,0)
	Explosion1.Transparency = 0.8
	Explosion1.Anchored = true
	Explosion1.CanCollide = false
	Explosion1.Parent = script
	local Explosion1Mesh = Instance.new("FileMesh")
	Explosion1Mesh.Parent = Explosion1
	Explosion1Mesh.MeshId = "rbxassetid://482906818"
	Explosion1Mesh.TextureId = "rbxassetid://0"
	Explosion1Mesh.VertexColor = Vector3.new(255,0,0)
	Explosion1Mesh.Scale = Vector3.new(100,0,0)
	Explosion1Mesh.Name="Mesh"
	local Explosion2 = Explosion1:Clone()
	Explosion2.Parent = script
	Explosion2.Mesh.VertexColor = Vector3.new(255,255,255)
	Explosion2.Mesh.Scale = Vector3.new(90,0,0)
	Explosion2.Transparency = 0.4
	local Info = TweenInfo.new (
		0.2
		,Enum.EasingStyle.Quart,Enum.EasingDirection.Out,0,true,0.5
	)
	local Goals = {Scale = Vector3.new(100,10,10)}
	local tween = game:GetService("TweenService"):Create(Explosion1Mesh,Info,Goals)
	tween:Play()
	local Goals = {Scale = Vector3.new(90,9,9)}
	local tween = game:GetService("TweenService"):Create(Explosion2.Mesh,Info,Goals)
	tween:Play()
	local exploding = true
	game:GetService("Debris"):AddItem(Explosion1)
	game:GetService("Debris"):AddItem(Explosion2)
	task.wait(0.8)
	local Info = TweenInfo.new (
		5
		,Enum.EasingStyle.Exponential,Enum.EasingDirection.Out,0,false,0
	)
	local Explosion4 =  Explosion2:Clone()
	local Explosion4mesh = Instance.new("SpecialMesh")
	Explosion4mesh.Parent = Explosion4
	Explosion4mesh.MeshId = "rbxassetid://2689837482"
	Explosion4mesh.VertexColor = Vector3.new(255,255,255)
	Explosion4mesh.TextureId = "rbxassetid://0"
	Explosion4mesh.Scale = Vector3.new(0,0,0)
	Explosion4.CFrame = owner.Character.HumanoidRootPart.CFrame
	Explosion4.Parent = script
	local Goals = {Scale = Vector3.new(1.5,1.5,1.5)}
	local tween = game:GetService("TweenService"):Create(Explosion4mesh,Info,Goals)
	tween:Play()
	local Goals = {Transparency = 1,CFrame = Explosion4.CFrame * CFrame.new(0,30,0) * CFrame.Angles(0,math.rad(math.random(-360,360)),0)}
	local tween = game:GetService("TweenService"):Create(Explosion4,Info,Goals)
	tween:Play()
	local BrokenGround = Instance.new("Part")
	BrokenGround.Material = Enum.Material.Slate
	BrokenGround.Color = Color3.fromRGB(155,155,155)
	BrokenGround.Shape = Enum.PartType.Cylinder
	BrokenGround.Size = Vector3.new(1,100,100)
	BrokenGround.CFrame = owner.Character.HumanoidRootPart.CFrame * CFrame.Angles(0,0,math.rad(90)) * CFrame.new(-3,0,0)
	BrokenGround.Parent = script
	BrokenGround.CanCollide = false
	BrokenGround.Anchored = true
	local Explosion1 = Instance.new("Part")
	Explosion1.CFrame = owner.Character.HumanoidRootPart.CFrame * CFrame.Angles(0,0,math.rad(90)) * CFrame.new(40,0,0)
	Explosion1.Transparency = 0.8
	Explosion1.Anchored = true
	Explosion1.CanCollide = false
	Explosion1.Parent = script
	local Explosion1Mesh = Instance.new("FileMesh")
	Explosion1Mesh.Parent = Explosion1
	Explosion1Mesh.MeshId = "rbxassetid://482906818"
	Explosion1Mesh.TextureId = "rbxassetid://0"
	Explosion1Mesh.VertexColor = Vector3.new(255,0,0)
	Explosion1Mesh.Scale = Vector3.new(100,0,0)
	Explosion1Mesh.Name="Mesh"
	local Explosion2 = Explosion1:Clone()
	Explosion2.Parent = script
	Explosion2.Mesh.VertexColor = Vector3.new(255,255,255)
	Explosion2.Mesh.Scale = Vector3.new(90,0,0)
	Explosion2.Transparency = 0.4
	local Info = TweenInfo.new (
		1
		,Enum.EasingStyle.Quart,Enum.EasingDirection.Out,0,false,0.5
	)
	local Goals = {Scale = Vector3.new(1000,10,10)}
	local tween = game:GetService("TweenService"):Create(Explosion1Mesh,Info,Goals)
	tween:Play()
	local Goals = {Scale = Vector3.new(990,5,5)}
	local tween = game:GetService("TweenService"):Create(Explosion2.Mesh,Info,Goals)
	tween:Play()
	Explosion1.CastShadow = false
	Explosion2.CastShadow = false
	game:GetService("Debris"):AddItem(Explosion1,10)
	game:GetService("Debris"):AddItem(Explosion2,10)
	local Info = TweenInfo.new (
		5
		,Enum.EasingStyle.Exponential,Enum.EasingDirection.Out,0,false,10
	)
	local Goals = {Transparency = 1}
	local tween = game:GetService("TweenService"):Create(BrokenGround,Info,Goals)
	tween:Play()
	for rot=1,(360*2) do
		local speed = 0.1
		local radius = 50
		local baseCFrame = owner.Character.HumanoidRootPart.CFrame*CFrame.new(0,10,0)
		local x =math.sin((rot*speed)*radius)
		local z = math.cos((rot*speed) * radius)
		if rot%10 == 0 then
			local part = Instance.new("Part")
			part.CFrame = owner.Character.HumanoidRootPart.CFrame * CFrame.new(x*radius,-3,(z*radius)) * CFrame.Angles(math.rad(math.random(0,60)),math.rad(math.random(0,60)),math.rad(math.random(0,60)))
			part.Parent = script
			part.Anchored = true
			part.Color = BrokenGround.Color 
			part.Material = Enum.Material.Slate
			part.CanCollide = false
			game:GetService("Debris"):AddItem(part,15)
			part.Size = Vector3.new(math.random(5,10),math.random(10,40),math.random(5,10))
			local Goals = {Transparency = 1}
			local tween = game:GetService("TweenService"):Create(part,Info,Goals)
			tween:Play()
		end
	end
	game:GetService("Debris"):AddItem(BrokenGround,15)
	game:GetService("Debris"):AddItem(Explosion4,3)
	local Info = TweenInfo.new (
		1
		,Enum.EasingStyle.Exponential,Enum.EasingDirection.Out,0,false,0
	)
	task.spawn(function()
		task.wait(4)
		local Info = TweenInfo.new (
			2
			,Enum.EasingStyle.Quart,Enum.EasingDirection.Out,0,false,0.5
		)
		local Goals = {Scale = Vector3.new(1000,0,0)}
		local tween = game:GetService("TweenService"):Create(Explosion1Mesh,Info,Goals)
		tween:Play()
		local Goals = {Scale = Vector3.new(990,0,0)}
		local tween = game:GetService("TweenService"):Create(Explosion2.Mesh,Info,Goals)
		tween:Play()
		task.wait(1)
		exploding = false
		animated = false
	end)
	while exploding == true do
		task.wait(0.05)
		local Explosion = Instance.new("Part")
		Explosion.CFrame = owner.Character.HumanoidRootPart.CFrame
		Explosion.Material = Enum.Material.Neon
		Explosion.Color = Color3.fromRGB(255,0,0)
		Explosion.Anchored = true
		Explosion.CanCollide = false
		Explosion.Parent = script
		Explosion.Shape = Enum.PartType.Ball
		local Goals = {Size = Vector3.new(100,100,100),Transparency = 1}
		local tween = game:GetService("TweenService"):Create(Explosion,Info,Goals)
		tween:Play()
		local Explosion3 =  Explosion:Clone()
		local Explosion3mesh = Instance.new("SpecialMesh")
		Explosion3mesh.Parent = Explosion3
		Explosion3mesh.MeshId = "rbxassetid://2689837482"
		Explosion3mesh.VertexColor = Vector3.new(255,0,0)
		Explosion3mesh.TextureId = "rbxassetid://0"
		Explosion3mesh.Scale = Vector3.new(0,0,0)
		Explosion3.Parent = script
		local Goals = {Scale = Vector3.new(1,1,1)}
		local tween = game:GetService("TweenService"):Create(Explosion3mesh,Info,Goals)
		tween:Play()
		local Goals = {Transparency = 1,CFrame = Explosion3.CFrame*CFrame.new(0,20,0)* CFrame.Angles(0,math.rad(math.random(-360,360)),0)}
		local tween = game:GetService("TweenService"):Create(Explosion3,Info,Goals)
		tween:Play()
		game:GetService("Debris"):AddItem(Explosion3,1)
		game:GetService("Debris"):AddItem(Explosion,1)
	end
end
local DTSlashNoise = Instance.new("Sound")
DTSlashNoise.SoundId = "rbxassetid://5665640795"
DTSlashNoise.PlayOnRemove = true
function DtSlash()
	DTSlashNoise.Parent = owner.Character.HumanoidRootPart
	DTSlashNoise.Parent = nil
	local Slash = Instance.new("Part")
	Slash.Anchored = true
	Slash.CanCollide = false
	Slash.Parent = script
	Slash.CFrame = owner.Character.HumanoidRootPart.CFrame * CFrame.Angles(math.rad(90),0,math.rad(-90))
	local SlashMesh = Instance.new("SpecialMesh")
	SlashMesh.Parent = Slash
	SlashMesh.MeshId = "rbxassetid://991968698"
	SlashMesh.TextureId = "rbxassetid://0"
	SlashMesh.VertexColor = Vector3.new(255,0,0)
	task.spawn(function()
		while Slash.Parent~=nil do
			task.wait()
			Slash.CFrame = Slash.CFrame:Lerp(Slash.CFrame * CFrame.new(5,0,0),0.8)
		end
	end)
	local Info = TweenInfo.new (
		1
		,Enum.EasingStyle.Quart,Enum.EasingDirection.Out,0,false,0
	)
	for i=1,3 do
		local Impact = Instance.new("Part")
		Impact.CanCollide = false
		Impact.Anchored = true
		Impact.CFrame = owner.Character.HumanoidRootPart.CFrame * CFrame.Angles(math.rad(90),0,0)*CFrame.new(0,-math.random(1,5)*i,0)
		Impact.Parent = script
		local Impactmesh = Instance.new("FileMesh")
		Impactmesh.Parent = Impact
		Impactmesh.MeshId = "http://www.roblox.com/asset/?id=20329976"
		Impactmesh.TextureId = "rbxassetid://0"
		Impactmesh.VertexColor = Vector3.new(255,255,255)
		local Goals = {Scale = Vector3.new(10*i,10*i,10*i)}
		local tween = game:GetService("TweenService"):Create(Impactmesh,Info,Goals)
		tween:Play()
		tween.Parent = Impact
		local Goals = {Transparency = 1,CFrame = Impact.CFrame*CFrame.new(0,-5*i,0)*CFrame.Angles(0,math.rad(math.random(-360,360)),0)
		}
		local tween = game:GetService("TweenService"):Create(Impact,Info,Goals)
		tween.Parent = Impact
		tween:Play()
		game:GetService("Debris"):AddItem(Impact)
	end
	game:GetService("Debris"):AddItem(Slash,4)
end
GetKeys.OnServerEvent:Connect(function(plr,key,val,targ,hit)
	if Stunned == true then
		return
	end
	if key == Enum.KeyCode.F and val == "Pressed" then
		Blockheld = true
		while (animated) == true or (Stunned == true) do
			task.wait()
			if Blockheld == false then
				return
			end
		end
		BlockBubble.Enabled = true
		Blocking = true
		animated = true
		while true do
			task.wait()
			if Blocking == false then
				break
			end
			owner.Character.Humanoid.WalkSpeed = 0
			owner.Character.Humanoid.JumpPower = 0
			owner.Character.Humanoid.UseJumpPower = true
			RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 * CFrame.new(0, 0.26, -0.644) * CFrame.Angles(math.rad(-9.912), 0, math.rad(-43.831)),0.1)
			LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.new(-0.62, 0.56, 0.216) * CFrame.Angles(0, math.rad(19.194), math.rad(17.246)),0.1)
			RightHip.C0 = RightHip.C0:Lerp(RightHipC0 * CFrame.new(0.745, -0.372, -0.031) * CFrame.Angles(math.rad(-10.6), math.rad(20.684), math.rad(-80.615)),0.1)
			LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.new(-0.6, -0.088, -0.235) * CFrame.Angles(math.rad(12.777), math.rad(-48.816), math.rad(-73.224)),0.1)
			RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.Angles(math.rad(-13.293), math.rad(-38.904), math.rad(-0.057)),0.1)
			Neck.C0 = Neck.C0:Lerp(NeckC0 * CFrame.Angles(math.rad(14.9), math.rad(6.875), math.rad(24.24)),0.1)
		end
	elseif key == Enum.KeyCode.F and val == "Released" then
		if Blocksp == true then
			return
		end
		Blockheld = false
		owner.Character.Humanoid.WalkSpeed = Walkspeed
		owner.Character.Humanoid.JumpPower = Jumppower
		BlockBubble.Enabled = false
		Blocking = false
		animated = false
	elseif key == Enum.KeyCode.One and val == "Pressed" then
		DtSlash()
	elseif key == Enum.KeyCode.Four and val == "Pressed" then
		if animated == true or Cooldowns["4"] > 0 then
			return
		end
		Blocking = true
		animated = true
		Blocksp = true
		local mgsheild = Instance.new("Part")
		mgsheild.Parent = script
		mgsheild.Anchored = true
		mgsheild.CanCollide = false
		mgsheild.Transparency = 1
		mgsheild.CFrame = owner.Character.HumanoidRootPart.CFrame * CFrame.new(0,0,-4) * CFrame.Angles(0,math.rad(-90),math.rad(135))
		local Info = TweenInfo.new (
			0.5
			,Enum.EasingStyle.Exponential,Enum.EasingDirection.Out,0,false,0
		)
		local Goals = {Transparency = 0.35,CFrame = owner.Character.HumanoidRootPart.CFrame*CFrame.new(0,2,-4)*CFrame.Angles(0,math.rad(-90),math.rad(40))}
		local tween = game:GetService("TweenService"):Create(mgsheild,Info,Goals)
		tween:Play()
		local Goals = {Transparency = 1}
		local tween = game:GetService("TweenService"):Create(Sword,Info,Goals)
		tween:Play()
		local tween = game:GetService("TweenService"):Create(Sheild,Info,Goals)
		tween:Play()
		local tween = game:GetService("TweenService"):Create(SheildHeart,Info,Goals)
		tween:Play()
		local particleemitterpart = Instance.new("Part")
		particleemitterpart.Parent = script
		particleemitterpart.Anchored = true
		particleemitterpart.CanCollide = false
		particleemitterpart.Transparency =1
		particleemitterpart.Size = Vector3.new(8,18,8)
		particleemitterpart.CFrame = owner.Character.HumanoidRootPart.CFrame*CFrame.new(0,2,-6)*CFrame.Angles(0,math.rad(-90),math.rad(-40))
		SheildParticles.Parent = particleemitterpart
		SheildParticles:Emit(1000)
		SheildParticles.Rate = 20
		task.spawn(function()
			task.wait(1.5)
			SheildParticles.Parent = owner.Character.HumanoidRootPart
			SheildParticles.Rate = 0
		end)
		game:GetService("Debris"):AddItem(particleemitterpart,2)
		local mgsheildmesh = Instance.new("SpecialMesh")
		mgsheildmesh.Parent = mgsheild
		mgsheildmesh.MeshId = "rbxassetid://3805526853"
		mgsheildmesh.TextureId = "rbxassetid://0"
		mgsheildmesh.Scale = Vector3.new(4,4,4)
		mgsheildmesh.VertexColor = Vector3.new(255,0,0)
		Soul.Rate = 50
		owner.Character.Humanoid.AutoRotate = false
		while true do
			task.wait()
			if Blocking == false then
				break
			end
			Soulatt.CFrame = Soulatt.CFrame:Lerp(CFrame.new(0,0,-1)*CFrame.new(math.cos(Tick/100)*0.8,math.sin((Tick/100)*2)*0.5,-1),0.8)
			owner.Character.Humanoid.WalkSpeed = 0
			owner.Character.Humanoid.JumpPower = 0
			owner.Character.Humanoid.UseJumpPower = true
			RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 * CFrame.new(0, 0.051, -0.538) * CFrame.Angles(math.rad(32.659), 0, 0),0.1)
			LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.new(-0.791, 0.879, 0) * CFrame.Angles(0, 0, math.rad(-14.324)),0.1)
			RightHip.C0 = RightHip.C0:Lerp(RightHipC0 * CFrame.new(0.37, -0.194, 0) * CFrame.Angles(0, 0, math.rad(-31.283)),0.1)
			LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.new(0.153, -0.217, 0.124) * CFrame.Angles(math.rad(16.043), math.rad(-27.903), math.rad(101.356)),0.1)
			RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.new(-0.561, -0.154, 0) * CFrame.Angles(math.rad(3.438), math.rad(20.34), math.rad(-80.214)),0.1)
			Neck.C0 = Neck.C0:Lerp(NeckC0 * CFrame.Angles(math.rad(-15.928), 0, 0),0.1)
		end
		local Info = TweenInfo.new (
			0.5
			,Enum.EasingStyle.Exponential,Enum.EasingDirection.Out,0,false,0
		)
		local Goals = {Transparency = 1}
		local tween = game:GetService("TweenService"):Create(mgsheild,Info,Goals)
		tween:Play()
		game:GetService("Debris"):AddItem(mgsheild,0.5)
		Soul.Rate = 0
		owner.Character.Humanoid.AutoRotate = true
	elseif key == Enum.KeyCode.Four and val == "Released" and Blocksp == true then
		Cooldowns["4"] = 10
		Blocking = false
		Blocksp = false
		animated = false
		Sword.Transparency = 0
		if Phase == 0 then
			Sheild.Transparency = 0.5
			SheildHeart.Transparency = 0.6
		end
		owner.Character.Humanoid.WalkSpeed = Walkspeed
		owner.Character.Humanoid.JumpPower = Jumppower
	elseif key == Enum.KeyCode.Seven and val == "Pressed" and Cooldowns["7"] <= 0 then
		Cooldowns["7"] = 120
		SpecialHell()
	end
end)
--Cooldown timer/update
task.spawn(function()
	while true do
		task.wait(0.01)
		for i,v in pairs(Cooldowns) do
			if v <= 0 then
				GuiCooldowns[i].Text = i
			else
				GuiCooldowns[i].Text = "<font color='rgb(255,0,0)'>"..string.sub(tostring(v), 1,4).."</font>"
				Cooldowns[i] -= 0.01
			end
		end
	end
end)
healthGui = makeHealthGui()
healthGui.Health.Meter.Size = UDim2.new(owner.Character.Humanoid.Health/owner.Character.Humanoid.MaxHealth,0,1,0)
healthGui.Health.HP.Text = "HP "..owner.Character.Humanoid.Health.."/"..owner.Character.Humanoid.MaxHealth
lastHealth = owner.Character.Humanoid.MaxHealth
local SwingSound =Instance.new("Sound")
SwingSound.SoundId = "rbxassetid://5079445797"
SwingSound.PlayOnRemove = true
local SlashSound =Instance.new("Sound")
SlashSound.SoundId = "rbxassetid://935843979"
SlashSound.PlayOnRemove = true
MeleeNumber = 0
Meleecooldown = 0
local function MakeSlash()
	local Slash1 = Instance.new("Part")
	Slash1.CanCollide = false
	Slash1.Anchored = true
	Slash1.Transparency = 0.1
	local SlashMesh = Instance.new("FileMesh")
	SlashMesh.MeshId = "rbxassetid://6824059098"
	SlashMesh.TextureId = "http://www.roblox.com/asset/?id=6825099800"
	SlashMesh.Scale = Vector3.new(8,5,8)
	SlashMesh.VertexColor = Vector3.new(255,1,1)
	SlashMesh.Parent = Slash1
	local Slash2 = Slash1:Clone()
	Slash2.Mesh.Scale = Vector3.new(-8,-5,-8)
	Slash2.Mesh.VertexColor = Vector3.new(255,1.5,1)
	Slash2.Rotation = Vector3.new(0,180,0)
	game:GetService("Debris"):AddItem(Slash1)
	game:GetService("Debris"):AddItem(Slash2)
	return Slash1,Slash2
end
local Puncheffectatt = Instance.new("Attachment")
Puncheffectatt.Parent = owner.Character.HumanoidRootPart
local Puncheffect = Instance.new("ParticleEmitter")
Puncheffect.Parent = Puncheffectatt
Puncheffect.Rate = 0
Puncheffect.Brightness = 1
Puncheffect.LightEmission = 1
Puncheffect.LightInfluence = 0
Puncheffect.Lifetime = NumberRange.new(1)
Puncheffect.Color = ColorSequence.new(Color3.fromRGB(0,255,255))
Puncheffect.Rotation = NumberRange.new(90)
Puncheffect.SpreadAngle = Vector2.new(-360,360)
Puncheffect.Drag = 10
Puncheffect.Speed = NumberRange.new(50)
Puncheffect.Transparency = NumberSequence.new(0,1)
Puncheffect.Squash = NumberSequence.new(1,0)
Puncheffect.Texture = "rbxassetid://8490559232"
Puncheffect.Orientation = Enum.ParticleOrientation.VelocityParallel
Puncheffect.Size = NumberSequence.new(2,0)
local Punchsfx = Instance.new("Sound")
Punchsfx.PlayOnRemove = true
Punchsfx.SoundId = "rbxassetid://3201554155"
Punchsfx.Volume = 0.3
local function Puncheffectf(cframe)
	Punchsfx.Parent = owner.Character.HumanoidRootPart
	Punchsfx.Parent = nil
	Puncheffectatt.WorldCFrame = cframe
	if math.random(0,1) == 1 then
		Puncheffect.Color = ColorSequence.new(Color3.fromRGB(0,255,255))
	else
		Puncheffect.Color = ColorSequence.new(Color3.fromRGB(255,255,0))
	end
	Puncheffect:Emit(20)
	local Info = TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut)
	for i=0,math.random(10,15) do
		local Particle = Instance.new("Part")
		Particle.Parent = script
		Particle.Size = Vector3.new(0.5,5,0.5)
		Particle.Anchored = true
		Particle.CanCollide = false
		Particle.Material = Enum.Material.Neon
		game:GetService("Debris"):AddItem(Particle,0.5)
		local function GetAngle()
			return math.rad(math.random(-360,360))
		end
		Particle.CFrame = cframe * CFrame.Angles(GetAngle(),GetAngle(),GetAngle())
		if math.random(0,1) == 1 then
			Particle.Color = Puncheffect.Color.Keypoints[1].Value
		else
			Particle.Color = Color3.fromRGB(255,255,255)
		end
		local Mesh = Instance.new("SpecialMesh")
		Mesh.Parent = Particle
		Mesh.MeshType = Enum.MeshType.Sphere
		game:GetService("TweenService"):Create(Particle, Info, {CFrame = Particle.CFrame*CFrame.new(0,math.random(10,15),0),Transparency = 1}):Play()
	end
end
local function SwordHitEffect(cframe)
	SlashSound.Parent = owner.Character.HumanoidRootPart
	SlashSound.Parent = nil
	local Info = TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut)
	for i=0,math.random(10,15) do
		local Particle = Instance.new("Part")
		Particle.Parent = script
		Particle.Size = Vector3.new(1,5,1)
		Particle.Anchored = true
		Particle.CanCollide = false
		Particle.Material = Enum.Material.Neon
		game:GetService("Debris"):AddItem(Particle,0.5)
		local function GetAngle()
			return math.rad(math.random(-360,360))
		end
		Particle.CFrame = cframe * CFrame.Angles(GetAngle(),GetAngle(),GetAngle())
		Particle.Color = Color3.fromRGB(255,0,0)
		local Mesh = Instance.new("SpecialMesh")
		Mesh.Parent = Particle
		Mesh.MeshType = Enum.MeshType.Sphere
		game:GetService("TweenService"):Create(Particle, Info, {CFrame = Particle.CFrame*CFrame.new(0,math.random(10,15),0),Transparency = 1,Size = Vector3.new(0.5,5,0.5)}):Play()
	end
end
GetClick.OnServerEvent:Connect(function(plr)
	if Blocking == true or Stunned == true or animated == true then
		return
	end
	if MeleeNumber == 0 then
		animated = true
		MeleeNumber+=1
		Meleecooldown = 1.5
		task.spawn(function()
			while Meleecooldown > 0 do
				task.wait(0.1)
				Meleecooldown -= 0.1
			end
			MeleeNumber = 0
		end)
		for v= 0,1,0.1 do
			task.wait()
			RightHip.C0 = RightHip.C0:Lerp(RightHipC0 * CFrame.Angles(math.rad(-4.068), math.rad(-22.002), math.rad(-1.547)),v)
			LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.Angles(0, math.rad(50.993), math.rad(-3.495)),v)
			Neck.C0 = Neck.C0:Lerp(NeckC0 * CFrame.Angles(0, 0, math.rad(52.483)),0.1)
			LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.Angles(math.rad(-43.316), 0, 0),v)
			RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 * CFrame.Angles(math.rad(10.772), math.rad(-3.724), math.rad(-18.85)),v)
		end
		for v= 0,1,0.1 do
			task.wait()
			RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.Angles(math.rad(-30),math.rad(30),math.rad(20)) * CFrame.new(0,0,0),v)
			LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.Angles(math.rad(0),math.rad(-25),math.rad(-70)) * CFrame.new(0,-1.5,-0.5),v)
			RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 * CFrame.Angles(math.rad(0), math.rad(-3.724), math.rad(-70)),v)
		end
		local OverlapParam = OverlapParams.new()
		OverlapParam.FilterDescendantsInstances = {owner.Character}
		OverlapParam.FilterType = Enum.RaycastFilterType.Blacklist
		local Result = workspace:GetPartBoundsInBox(owner.Character.HumanoidRootPart.CFrame*CFrame.new(0,0,-3),Vector3.new(5,5,5),OverlapParam)
		local DetectedHumanoids = {}
		for i,v in pairs(Result) do
			if v.Parent:FindFirstChild("Humanoid") and not (DetectedHumanoids[v.Parent:FindFirstChild("Humanoid")] == true) then
				DetectedHumanoids[v.Parent:FindFirstChild("Humanoid")] = true
				v.Parent:FindFirstChild("Humanoid"):TakeDamage(10)
				if v.Parent.Humanoid.RigType == Enum.HumanoidRigType.R6 then
					Puncheffectf(v.Parent:FindFirstChild("Torso").CFrame)
				else if v.Parent.Humanoid.RigType == Enum.HumanoidRigType.R15 then
						Puncheffectf(v.Parent:FindFirstChild("HumanoidRootPart").CFrame)
					end
				end
			end
		end
		task.wait(0.1)
		animated = false
	elseif MeleeNumber == 1 or MeleeNumber == 3 then
		SwingSound.Parent = owner.Character.HumanoidRootPart
		animated = true
		MeleeNumber+=1
		Meleecooldown = 1.5
		for v= 0,1,0.1 do
			task.wait()
			RightHip.C0 = RightHip.C0:Lerp(RightHipC0 * CFrame.new(0.477, 0.455, 0.217) * CFrame.Angles(0, math.rad(-24.465), 0),v)
			LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.new(-0.635, 0.37, -0.231) * CFrame.Angles(0, math.rad(49.217), math.rad(-2.063)),v)
			Neck.C0 = Neck.C0:Lerp(NeckC0 * CFrame.Angles(0, 0, math.rad(58.671)),0.1)
			RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.new(0.22, -0.506, 0.804) * CFrame.Angles(math.rad(-160.314), math.rad(-33.575), math.rad(-74.599)),v)
			LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.Angles(math.rad(-3.037), math.rad(-6.474), math.rad(-79.641)),v)
			RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 * CFrame.new(0, 0, -0.449) * CFrame.Angles(0, 0, math.rad(-70.359)),v)
		end
		SwingSound.Parent = nil
		local SlashEffect,SlashEffect2 = MakeSlash()
		SlashEffect.Parent = workspace
		SlashEffect.CFrame = owner.Character.HumanoidRootPart.CFrame*CFrame.new(-2,1,-5)*CFrame.Angles(math.rad(-50),math.rad(90),0)
		SlashEffect2.Parent = workspace
		SlashEffect2.CFrame = owner.Character.HumanoidRootPart.CFrame*CFrame.new(-2,1,-5)*CFrame.Angles(math.rad(-50),math.rad(270),0)
		local Info = TweenInfo.new (
			0.5
			,Enum.EasingStyle.Linear,Enum.EasingDirection.Out,0,false,0
		)
		local Goals = {CFrame = SlashEffect.CFrame*CFrame.Angles(0,math.rad(-90),0), Transparency = 1}
		local tween = game:GetService("TweenService"):Create(SlashEffect,Info,Goals)
		tween.Parent = SlashEffect
		tween:Play()
		local Goals = {CFrame = SlashEffect.CFrame*CFrame.Angles(0,math.rad(90),0), Transparency = 1}
		local tween = game:GetService("TweenService"):Create(SlashEffect2,Info,Goals)
		tween.Parent = SlashEffect2
		tween:Play()
		local OverlapParam = OverlapParams.new()
		OverlapParam.FilterDescendantsInstances = {owner.Character}
		OverlapParam.FilterType = Enum.RaycastFilterType.Blacklist
		local Result = workspace:GetPartBoundsInBox(owner.Character.HumanoidRootPart.CFrame*CFrame.new(0,0,-6),Vector3.new(8,10,8),OverlapParam)
		local DetectedHumanoids = {}
		for i,v in pairs(Result) do
			if v.Parent:FindFirstChild("Humanoid") and not (DetectedHumanoids[v.Parent:FindFirstChild("Humanoid")] == true) then
				DetectedHumanoids[v.Parent:FindFirstChild("Humanoid")] = true
				v.Parent:FindFirstChild("Humanoid"):TakeDamage(10)
				if v.Parent.Humanoid.RigType == Enum.HumanoidRigType.R6 then
					SwordHitEffect(v.Parent:FindFirstChild("Torso").CFrame)
				else if v.Parent.Humanoid.RigType == Enum.HumanoidRigType.R15 then
						SwordHitEffect(v.Parent:FindFirstChild("HumanoidRootPart").CFrame)
					end
				end
			end
		end
		for v= 0,1,0.1 do
			task.wait()
			RightHip.C0 = RightHip.C0:Lerp(RightHipC0 * CFrame.new(0.763, -0.113, 0.347) * CFrame.Angles(0, math.rad(-24.465), math.rad(-61.077)),v)
			LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.new(-0.621, 1.001, -0.248) * CFrame.Angles(0, math.rad(49.217), math.rad(-2.063)),v)
			Neck.C0 = Neck.C0:Lerp(NeckC0 * CFrame.Angles(0, 0, math.rad(-46.295)),0.1)
			RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.new(0.68, -0.463, 0.034) * CFrame.Angles(math.rad(83.824), math.rad(0), math.rad(16.73)),v)
			LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.new(0.617, -0.303, 0.086) * CFrame.Angles(math.rad(-3.037), math.rad(-6.474), math.rad(-56.895)),v)
			RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 * CFrame.new(0, 0, -1.072) * CFrame.Angles(0, 0, math.rad(42.112)),v)
		end
		if MeleeNumber == 1 then
			task.wait(0.1)
		else
			task.wait(0.3)
		end
		animated = false
	elseif MeleeNumber == 2 or MeleeNumber == 4 then
		SwingSound.Parent = owner.Character.HumanoidRootPart
		animated = true
		MeleeNumber+=1
		Meleecooldown = 1.5
		for v= 0,1,0.1 do
			task.wait()
			RightHip.C0 = RightHip.C0:Lerp(RightHipC0 * CFrame.Angles(0, math.rad(-45.951), 0),v)
			LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.Angles(0, math.rad(16.96), 0),v)
			Neck.C0 = Neck.C0:Lerp(NeckC0 * CFrame.Angles(math.rad(23.835), 0, math.rad(29.106)),v)
			RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.new(0.263, -0.213, -0.146) * CFrame.Angles(math.rad(28.934), math.rad(30.94), math.rad(42.915)),v)
			LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.new(0.166, -0.408, 0.249) * CFrame.Angles(math.rad(-15.642), math.rad(20.283), math.rad(26.127)),v)
			RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 * CFrame.Angles(0, 0, math.rad(65.489)),v)
		end
		SwingSound.Parent = nil
		local SlashEffect,SlashEffect2 = MakeSlash()
		SlashEffect.Parent = workspace
		SlashEffect.CFrame = owner.Character.HumanoidRootPart.CFrame*CFrame.new(-2,1,-5)*CFrame.Angles(math.rad(40),math.rad(90),0)
		SlashEffect2.Parent = workspace
		SlashEffect2.CFrame = owner.Character.HumanoidRootPart.CFrame*CFrame.new(-2,1,-5)*CFrame.Angles(math.rad(40),math.rad(270),0)
		local Info = TweenInfo.new (
			0.5
			,Enum.EasingStyle.Linear,Enum.EasingDirection.Out,0,false,0
		)
		local Goals = {CFrame = SlashEffect.CFrame*CFrame.Angles(0,math.rad(-90),0), Transparency = 1}
		local tween = game:GetService("TweenService"):Create(SlashEffect,Info,Goals)
		tween.Parent = SlashEffect
		tween:Play()
		local Goals = {CFrame = SlashEffect.CFrame*CFrame.Angles(0,math.rad(90),0), Transparency = 1}
		local tween = game:GetService("TweenService"):Create(SlashEffect2,Info,Goals)
		tween.Parent = SlashEffect2
		tween:Play()
		local OverlapParam = OverlapParams.new()
		OverlapParam.FilterDescendantsInstances = {owner.Character}
		OverlapParam.FilterType = Enum.RaycastFilterType.Blacklist
		local Result = workspace:GetPartBoundsInBox(owner.Character.HumanoidRootPart.CFrame*CFrame.new(0,0,-6),Vector3.new(8,10,8),OverlapParam)
		local DetectedHumanoids = {}
		for i,v in pairs(Result) do
			if v.Parent:FindFirstChild("Humanoid") and not (DetectedHumanoids[v.Parent:FindFirstChild("Humanoid")] == true) then
				DetectedHumanoids[v.Parent:FindFirstChild("Humanoid")] = true
				v.Parent:FindFirstChild("Humanoid"):TakeDamage(10)
				if v.Parent.Humanoid.RigType == Enum.HumanoidRigType.R6 then
					SwordHitEffect(v.Parent:FindFirstChild("Torso").CFrame)
				else if v.Parent.Humanoid.RigType == Enum.HumanoidRigType.R15 then
						SwordHitEffect(v.Parent:FindFirstChild("HumanoidRootPart").CFrame)
					end
				end
			end
		end
		for v= 0,1,0.1 do
			task.wait()
			RightHip.C0 = RightHip.C0:Lerp(RightHipC0 * CFrame.new(0.154, 0, -0.385) * CFrame.Angles(0, math.rad(-72.021), 0),v)
			LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.new(0.345, -0.016, -0.068) * CFrame.Angles(math.rad(-4.125), math.rad(16.902), math.rad(1.203)),v)
			Neck.C0 = Neck.C0:Lerp(NeckC0 * CFrame.Angles(math.rad(23.835), 0, math.rad(67.666)),v)
			RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.new(0.171, -0.21, -0.015) * CFrame.Angles(math.rad(-1.261), math.rad(-35.294), math.rad(4.412)),v)
			LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.new(0.167, -0.409, 0.246) * CFrame.Angles(math.rad(-10.313), math.rad(-20.798), math.rad(3.552)),v)
			RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 * CFrame.Angles(0, 0, math.rad(-78.495)),v)
		end
		if MeleeNumber == 3 then
			task.wait(0.05)
		else
			task.wait(0.1)
		end
		animated = false
	elseif MeleeNumber == 5 then
		SwingSound.Parent = owner.Character.HumanoidRootPart
		animated = true
		MeleeNumber+=1
		Meleecooldown = 1.5
		for v= 0,1,0.1 do
			task.wait()
			RightHip.C0 = RightHip.C0:Lerp(RightHipC0 * CFrame.new(0.703, 0.938, 0) * CFrame.Angles(0, 0, math.rad(17.361)),v)
			LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.new(-1.097, 0.746, 0) * CFrame.Angles(0, 0, math.rad(0.115)),v)
			Neck.C0 = Neck.C0:Lerp(NeckC0,v)
			RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.new(-0.05, -0.844, 0) * CFrame.Angles(0, 0, math.rad(131.437)),v)
			LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.Angles(0, 0, math.rad(-25.497)),v)
			RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 *CFrame.new(0, 0, -0.749) * CFrame.Angles(math.rad(18.678), 0, 0),v)
		end
		for v= 0,1,0.1 do
			task.wait()
			RightHip.C0 = RightHip.C0:Lerp(RightHipC0 * CFrame.new(0.453, 0.21, -0.134) * CFrame.Angles(0, 0, math.rad(58.155)),v)
			LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.new(-1.096, 0.251, 0) * CFrame.Angles(0, 0, math.rad(0.115)),v)
			RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.new(-0.217, 0.086, 0) * CFrame.Angles(math.rad(19.079), math.rad(-10.772), math.rad(-118.316)),v)
			LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.Angles(math.rad(-0.172), math.rad(26.413), math.rad(-45.55)),v)
			RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 *CFrame.new(0, 0, 1.811) * CFrame.Angles(math.rad(18.678), 0, 0),v)
		end
		SwingSound.Parent = nil
		local SlashEffect,SlashEffect2 = MakeSlash()
		SlashEffect.Parent = workspace
		SlashEffect.CFrame = owner.Character.HumanoidRootPart.CFrame*CFrame.new(-2,1,-2)*CFrame.Angles(0,math.rad(180),math.rad(-90))
		SlashEffect2.Parent = workspace
		SlashEffect2.CFrame = owner.Character.HumanoidRootPart.CFrame*CFrame.new(-2,1,-2)*CFrame.Angles(0,math.rad(180),math.rad(-90))
		local Info = TweenInfo.new (
			0.5
			,Enum.EasingStyle.Linear,Enum.EasingDirection.Out,0,false,0
		)
		local Goals = {CFrame = SlashEffect.CFrame*CFrame.Angles(0,math.rad(-90),0), Transparency = 1}
		local tween = game:GetService("TweenService"):Create(SlashEffect,Info,Goals)
		tween.Parent = SlashEffect
		tween:Play()
		local Goals = {CFrame = SlashEffect.CFrame*CFrame.Angles(0,math.rad(90),0), Transparency = 1}
		local tween = game:GetService("TweenService"):Create(SlashEffect2,Info,Goals)
		tween.Parent = SlashEffect2
		tween:Play()
		local OverlapParam = OverlapParams.new()
		OverlapParam.FilterDescendantsInstances = {owner.Character}
		OverlapParam.FilterType = Enum.RaycastFilterType.Blacklist
		local Result = workspace:GetPartBoundsInBox(owner.Character.HumanoidRootPart.CFrame*CFrame.new(0,0,-3),Vector3.new(5,10,5),OverlapParam)
		local DetectedHumanoids = {}
		for i,v in pairs(Result) do
			if v.Parent:FindFirstChild("Humanoid") and not (DetectedHumanoids[v.Parent:FindFirstChild("Humanoid")] == true) then
				DetectedHumanoids[v.Parent:FindFirstChild("Humanoid")] = true
				v.Parent:FindFirstChild("Humanoid"):TakeDamage(10)
				if v.Parent.Humanoid.RigType == Enum.HumanoidRigType.R6 then
					SwordHitEffect(v.Parent:FindFirstChild("Torso").CFrame)
				else if v.Parent.Humanoid.RigType == Enum.HumanoidRigType.R15 then
						SwordHitEffect(v.Parent:FindFirstChild("HumanoidRootPart").CFrame)
					end
				end
			end
		end
		for v= 0,2,0.1 do
			task.wait()
			RightHip.C0 = RightHip.C0:Lerp(RightHipC0 * CFrame.new(0.45, 1.185, 0) * CFrame.Angles(0, 0, math.rad(45.779)),v)
			LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.new(-1.097, 0.746, 0) * CFrame.Angles(0, 0, math.rad(0.115)),v)
			RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.new(0.825, -0.361, -0.288) * CFrame.Angles(math.rad(-11.058), math.rad(12.261), math.rad(71.849)),v)
			LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.Angles(math.rad(5.5), math.rad(49.332), math.rad(-21.085)),v)
			RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 *CFrame.new(0, 0, -0.749) * CFrame.Angles(math.rad(47.899), 0, 0),v)
		end
		task.wait(0.2)
		animated = false
	end
end)
local BlockSfx = Instance.new("Sound")
BlockSfx.SoundId = "rbxassetid://3201554155"
BlockSfx.PlayOnRemove = true
BlockSfx.Volume = 0.5
local function BlockEffect()
	local Amount = math.random(2,5)
	for i=0,Amount do
		local Disk = Instance.new("SpawnLocation")
		Disk.Enabled = false
		Disk.Parent = script
		Disk.Anchored = true
		Disk.CFrame = owner.Character.HumanoidRootPart.CFrame
		Disk.CanCollide= false
		Disk.Size = Vector3.new(0.1,0.1,0.1)
		Disk.Color =Color3.fromRGB(255,255,255)
		game:GetService("Debris"):AddItem(Disk,1)
		local DiskMesh = Instance.new("SpecialMesh")
		DiskMesh.MeshType = Enum.MeshType.FileMesh
		DiskMesh.MeshId = "rbxassetid://8414268111"
		DiskMesh.TextureId = "rbxassetid://0"
		DiskMesh.VertexColor = Vector3.new(255,255,255)
		DiskMesh.Parent = Disk
		DiskMesh.Scale = Vector3.new(0,0,0)
		local SizeModifier = math.clamp(math.random(),0,0.4)
		local Info = TweenInfo.new (
			1
			,Enum.EasingStyle.Exponential,Enum.EasingDirection.Out,0,false,0
		)
		local Goals = {Transparency = 1,CFrame = Disk.CFrame * CFrame.Angles(math.rad(math.random(-360,360)),math.rad(math.random(-360,360)),math.rad(math.random(-360,360)))}
		local tween = game:GetService("TweenService"):Create(Disk,Info,Goals)
		tween.Parent = Disk
		tween:Play()
		local Goals = {Scale = Vector3.new(0.1+SizeModifier,0.1+SizeModifier,0.1+SizeModifier)}
		local tween = game:GetService("TweenService"):Create(DiskMesh,Info,Goals)
		tween:Play()
		tween.Parent = Disk
	end
end
owner.Character.Humanoid.HealthChanged:Connect(function(amt)
	if Blocking == true then
		if owner.Character.Humanoid.Health >= lastHealth then
			return
		end
		owner.Character.Humanoid.Health = lastHealth
		BlockSfx.Parent = owner.Character.HumanoidRootPart
		BlockSfx.Parent = nil
		BlockEffect()
		return
	end
	if (owner.Character.Humanoid.Health < lastHealth) and (DtArmorHp > 0) then
		for i,v in pairs(ArmorParts) do
			v.Transparency = 0.5
			local Info = TweenInfo.new(1,Enum.EasingStyle.Linear,Enum.EasingDirection.InOut,0,false,0)
			local Tween = game:GetService("TweenService"):Create(v, Info, {
				Transparency = 1
			})
			Tween:Play()
			game:GetService("Debris"):AddItem(Tween)
		end
		DtArmorHp -= lastHealth-amt
		if DtArmorHp < 0 then
			owner.Character.Humanoid.Health = lastHealth+DtArmorHp
		else
			owner.Character.Humanoid.Health = lastHealth
		end
	end
	if (owner.Character.Humanoid.Health == 0) and (Phase == 0) then
		owner.Character.Humanoid.Health = 0.1
		PhaseCutscene()
		Phase+=1
	end
	if (Iframes == true) and (owner.Character.Humanoid.Health < lastHealth) then
		owner.Character.Humanoid.Health = lastHealth
	end
	lastHealth = owner.Character.Humanoid.Health
	if HpAnimOverride == false then
		healthGui.Health.Meter:TweenSize(
			UDim2.new(owner.Character.Humanoid.Health/owner.Character.Humanoid.MaxHealth,0,1,0),
			Enum.EasingDirection.In,
			Enum.EasingStyle.Sine,
			1,
			true
		)
		healthGui.Health.HP.Text = "HP "..math.round(owner.Character.Humanoid.Health).."/"..math.round(owner.Character.Humanoid.MaxHealth)
	end
end)
Run.Stepped:Connect(function()
	Tick = Tick + 1
	if owner.Character.Humanoid.FloorMaterial == Enum.Material.Air then
		falling = true
	else
		falling = false
	end
	if animated then
		return
	end
	if falling == true then
		LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.Angles(0, 0, math.rad(30)),0.1)
		RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.Angles(math.rad(-30), 0, 0),0.1)
		LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.Angles(math.rad(-40), 0, 0),0.1)
		RightHip.C0 = RightHip.C0:Lerp(RightHipC0*CFrame.Angles(0, 0, math.rad(19)),0.1)
	elseif running == false then
		RightHip.C0 = RightHip.C0:Lerp(RightHipC0 *CFrame.new(0.023, 0.1+-0.1*math.sin(Tick/25), -0.049) * CFrame.Angles(0.1*math.sin(Tick/25), math.rad(-25.153), 0.1+0.05*math.sin(Tick/25)),0.1)
		LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.new(0.036, 0.2-0.1*math.sin(Tick/25), -0.1) * CFrame.Angles(math.rad(6.016), math.rad(52.999), math.rad(-15)-0.05*math.sin(Tick/25)),0.1)
		Neck.C0 = Neck.C0:Lerp(NeckC0 * CFrame.Angles(math.rad(0), math.rad(3), math.rad(36.784)),0.1)
		RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0 * CFrame.Angles(0, math.rad(-50), -0.05*math.cos(Tick/25))*CFrame.new(0.4,0.05*math.cos(Tick/25),0),0.1)
		LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0 * CFrame.Angles(math.rad(-6.36), 0, 0.05*math.cos(Tick/25))*CFrame.new(0,0.05*math.cos(Tick/25),0),0.1)
		RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 * CFrame.new(0.01, 0.029, -0.163+0.1*math.sin(Tick/25)) * CFrame.Angles(math.rad(9.969)+ 0.05*math.sin(Tick/25), math.rad(-3.323), math.rad(-39.305)),0.1)
	else
		local angle = 0
		local dir = 0
		local vel = owner.Character.HumanoidRootPart.Velocity * Vector3.new(1,0,1)
		if vel.Magnitude > 2 then
			dir = vel.Unit
			angle = owner.Character.HumanoidRootPart.CFrame.RightVector:Dot(dir)
		else
			angle = 0
		end
		Neck.C0 = Neck.C0:Lerp(NeckC0 * CFrame.Angles(math.rad(-10),0,0),0.1)
		RootJoint.C0 = RootJoint.C0:Lerp(RootJointC0 * CFrame.new(0,0,.2 * math.sin(Tick/5)) * CFrame.Angles(math.rad(14.553),-angle*0.1, 0),0.1)
		RightHip.C0 = RightHip.C0:Lerp(RightHipC0 * CFrame.new(0.296, -0.2 * math.sin(Tick/10), 0) * CFrame.Angles(0,0,math.rad(25)*math.cos(Tick/10)),0.1)
		LeftHip.C0 = LeftHip.C0:Lerp(LeftHipC0 * CFrame.new(-0.3, 0.2 * math.sin(Tick/10), 0) * CFrame.Angles(0,0,-math.rad(25)*-math.cos(Tick/10)),0.1)
		RightShoulder.C0 = RightShoulder.C0:Lerp(RightShoulderC0*CFrame.new(0.26, -.05 * math.sin(Tick/6), 0.05) * CFrame.Angles(math.rad(7.678), math.rad(-20.626) + math.rad(10)* math.sin(Tick/25), math.rad(26.07)),0.1)
		LeftShoulder.C0 = LeftShoulder.C0:Lerp(LeftShoulderC0*CFrame.new(-0.431, 0, 0) * CFrame.Angles(0, math.rad(-83.938), math.rad(-79.068)),0.1)
	end
end)
