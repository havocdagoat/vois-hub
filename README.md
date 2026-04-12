repeat task.wait() until game:IsLoaded()

-- ============================================================
-- MIDNIGHT DUELS SCRIPT
-- ============================================================
local Players        = game:GetService("Players")
local RunService     = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService   = game:GetService("TweenService")
local SoundService   = game:GetService("SoundService")
local Lighting       = game:GetService("Lighting")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local HttpService    = game:GetService("HttpService")
local ContextActionService = game:GetService("ContextActionService")
local Player         = Players.LocalPlayer
local Mouse          = Player:GetMouse()

if not getgenv then getgenv = function() return _G end end

-- ============================================================
-- CONFIG
-- ============================================================
local CFG_FILE = "MD_Config.json"

local Enabled = {
    SpeedBoost=false, AntiRagdoll=false, AntiFling=false, SpinBot=false, SpeedWhileStealing=false,
    AutoSteal=false, Unwalk=false, Optimizer=false, XRay=false, PlayerESP=false, Galaxy=false,
    GalaxySkyBright=false, AutoWalkEnabled=false, AutoRightEnabled=false,
    AutoPlay=false, LockOn=false, InfiniteJump=false, HitCircle=false,
    DropJump=false, AutoTPGround=false,
}

local Values = {
    BoostSpeed=30, SpinSpeed=30, StealingSpeedValue=29,
    DEFAULT_GRAVITY=196.2, GalaxyGravityPercent=70,
    HOP_POWER=35, HOP_COOLDOWN=0.08, LockOnSpeed=80, LockOnRadius=150,
    StealSpeed=1.3, StealRadius=20, AutoPlaySpeed=30,
    L1_X=-476.48, L1_Z=92.73, R1_X=-476.16, R1_Z=25.62,
    L2_X=-483.12, L2_Z=94.80, R2_X=-483.04, R2_Z=23.14,
    guiScale=0.6, phoneScale=0.6, ipadScale=1.15,
    ESPRange=200, XRayTransparency=0.85,
}

local KEYBINDS = {
    SPEED=Enum.KeyCode.V, SPIN=Enum.KeyCode.N, GALAXY=Enum.KeyCode.M,
    NUKE=Enum.KeyCode.Q, AUTOLEFT=Enum.KeyCode.Z, AUTORIGHT=Enum.KeyCode.C,
    LOCKON=Enum.KeyCode.F, AUTOPLAY=Enum.KeyCode.P,
}

pcall(function()
    if readfile and isfile and isfile(CFG_FILE) then
        local d = HttpService:JSONDecode(readfile(CFG_FILE))
        if d then
            for k,v in pairs(d) do if Enabled[k]~=nil then Enabled[k]=v end end
            for k,v in pairs(d) do if Values[k]~=nil then Values[k]=v end end
        end
    end
end)

local function SaveConfig()
    local d={}
    for k,v in pairs(Enabled) do d[k]=v end
    for k,v in pairs(Values) do d[k]=v end
    local ok=false
    if writefile then pcall(function() writefile(CFG_FILE,HttpService:JSONEncode(d)) ok=true end) end
    return ok
end

-- ============================================================
-- SHARED STATE
-- ============================================================
local Connections       = {}
local isStealing        = false
local lastBatSwing      = 0
local BAT_COOLDOWN      = 0.12
local AutoWalkEnabled   = false
local AutoRightEnabled  = false
local spaceHeld         = false
local galaxyEnabled     = false
local hopsEnabled       = false
local originalJumpPower = 50
local waitingForKeybind = nil
local VisualSetters     = {}
local SliderSetters     = {}
local KeyButtons        = {}

local SlapList = {"Bat","Slap","Iron Slap","Gold Slap","Diamond Slap","Emerald Slap","Ruby Slap","Dark Matter Slap","Flame Slap","Nuclear Slap","Galaxy Slap","Glitched Slap"}

local ADMIN_KEY = "78a772b6-9e1c-4827-ab8b-04a07838f298"
local REM_ID    = "352aad58-c786-4998-886b-3e4fa390721e"
local BALLOON   = ReplicatedStorage:FindFirstChild(REM_ID, true)

local function playSound(id,vol,spd)
    pcall(function()
        local s=Instance.new("Sound",SoundService)
        s.SoundId=id s.Volume=vol or 0.3 s.PlaybackSpeed=spd or 1
        s:Play() game:GetService("Debris"):AddItem(s,1)
    end)
end

local function getNearestPlayer()
    local c=Player.Character if not c then return nil end
    local h=c:FindFirstChild("HumanoidRootPart") if not h then return nil end
    local best,bd=nil,math.huge
    for _,p in ipairs(Players:GetPlayers()) do
        if p~=Player and p.Character then
            local oh=p.Character:FindFirstChild("HumanoidRootPart")
            if oh then local d=(h.Position-oh.Position).Magnitude if d<bd then bd=d best=p end end
        end
    end
    return best
end

local function findBat()
    local c=Player.Character if not c then return nil end
    local bp=Player:FindFirstChildOfClass("Backpack")
    for _,ch in ipairs(c:GetChildren()) do if ch:IsA("Tool") and ch.Name:lower():find("bat") then return ch end end
    if bp then for _,ch in ipairs(bp:GetChildren()) do if ch:IsA("Tool") and ch.Name:lower():find("bat") then return ch end end end
    for _,n in ipairs(SlapList) do
        local t=c:FindFirstChild(n) or (bp and bp:FindFirstChild(n))
        if t then return t end
    end
    return nil
end

local function getMovDir()
    local c=Player.Character if not c then return Vector3.zero end
    local h=c:FindFirstChildOfClass("Humanoid") return h and h.MoveDirection or Vector3.zero
end

-- Waypoint helpers
local function AP_L1() return Vector3.new(Values.L1_X,-6.28,Values.L1_Z) end
local function AP_L2() return Vector3.new(Values.L2_X,-4.95,Values.L2_Z) end
local function AP_R1() return Vector3.new(Values.R1_X,-6.52,Values.R1_Z) end
local function AP_R2() return Vector3.new(Values.R2_X,-5.09,Values.R2_Z) end

-- ============================================================
-- SPEED DISPLAY
-- ============================================================
local speedBB = nil
local function setupSpeedDisplay()
    local c=Player.Character if not c then return end
    local hrp=c:FindFirstChild("HumanoidRootPart") if not hrp then return end
    if speedBB then speedBB:Destroy() end
    speedBB=Instance.new("BillboardGui") speedBB.AlwaysOnTop=true
    speedBB.Size=UDim2.new(0,120,0,28) speedBB.StudsOffset=Vector3.new(0,3.2,0) speedBB.Parent=hrp
    local lbl=Instance.new("TextLabel",speedBB) lbl.Name="SpeedLabel"
    lbl.Size=UDim2.new(1,0,1,0) lbl.BackgroundTransparency=1 lbl.Text="001 IS THE GOAT"
    lbl.TextColor3=Color3.fromRGB(186,85,255) lbl.Font=Enum.Font.GothamBold lbl.TextSize=14
    lbl.TextStrokeTransparency=0 lbl.TextStrokeColor3=Color3.new(0,0,0)
end

Player.CharacterAdded:Connect(function() task.wait(1) setupSpeedDisplay() end)
task.spawn(function() task.wait(2) setupSpeedDisplay() end)

RunService.Heartbeat:Connect(function()
    local c=Player.Character if not c then return end
    local hrp=c:FindFirstChild("HumanoidRootPart") if not hrp then return end
    if not speedBB or not speedBB.Parent then return end
    local lbl=speedBB:FindFirstChild("SpeedLabel") if not lbl then return end
    local v=hrp.AssemblyLinearVelocity
    local spd=math.floor(Vector3.new(v.X,0,v.Z).Magnitude)
    lbl.Text=spd.." studs/s"
    lbl.TextColor3=spd>30 and Color3.fromRGB(255,80,80) or Color3.fromRGB(186,85,255)
end)

-- ============================================================
-- DROP JUMP - TP up 35, instantly raycast to floor, auto-refresh
-- ============================================================
local dropJumpConn=nil local dropBusy=false
local function doDropCycle()
    if dropBusy then return end
    local c=Player.Character if not c then return end
    local hrp=c:FindFirstChild("HumanoidRootPart") if not hrp then return end
    local hum=c:FindFirstChildOfClass("Humanoid") if not hum then return end
    if hum.FloorMaterial==Enum.Material.Air then return end
    dropBusy=true
    hrp.CFrame=CFrame.new(hrp.Position+Vector3.new(0,35,0))*hrp.CFrame.Rotation
    hrp.AssemblyLinearVelocity=Vector3.new(0,0,0)
    task.spawn(function()
        task.wait(0.08)
        local c2=Player.Character if not c2 then dropBusy=false return end
        local hrp2=c2:FindFirstChild("HumanoidRootPart") if not hrp2 then dropBusy=false return end
        local rp=RaycastParams.new() rp.FilterType=Enum.RaycastFilterType.Exclude rp.FilterDescendantsInstances={c2}
        local res=workspace:Raycast(hrp2.Position,Vector3.new(0,-500,0),rp)
        if res then
            hrp2.CFrame=CFrame.new(hrp2.Position.X,res.Position.Y+3.1,hrp2.Position.Z)*hrp2.CFrame.Rotation
        else
            hrp2.CFrame=CFrame.new(hrp2.Position-Vector3.new(0,35,0))*hrp2.CFrame.Rotation
        end
        hrp2.AssemblyLinearVelocity=Vector3.new(0,0,0)
        task.wait(0.2)
        dropBusy=false
    end)
end
local function startDropJump()
    if dropJumpConn then return end
    dropBusy=false
    dropJumpConn=RunService.Heartbeat:Connect(function()
        if Enabled.DropJump then doDropCycle() end
    end)
end
local function stopDropJump()
    if dropJumpConn then dropJumpConn:Disconnect() dropJumpConn=nil end
    dropBusy=false
end

-- ============================================================
-- AUTO TP GROUND - raycast to floor, auto-refresh
-- ============================================================
local tpGroundConn=nil local tpGroundBusy=false
local function doTPGroundCycle()
    if tpGroundBusy then return end
    local c=Player.Character if not c then return end
    local hrp=c:FindFirstChild("HumanoidRootPart") if not hrp then return end
    local hum=c:FindFirstChildOfClass("Humanoid") if not hum then return end
    if hum.FloorMaterial~=Enum.Material.Air then return end
    tpGroundBusy=true
    local rp=RaycastParams.new() rp.FilterType=Enum.RaycastFilterType.Exclude rp.FilterDescendantsInstances={c}
    local res=workspace:Raycast(hrp.Position,Vector3.new(0,-500,0),rp)
    if res then
        hrp.CFrame=CFrame.new(hrp.Position.X,res.Position.Y+3.1,hrp.Position.Z)*hrp.CFrame.Rotation
        hrp.AssemblyLinearVelocity=Vector3.new(hrp.AssemblyLinearVelocity.X,0,hrp.AssemblyLinearVelocity.Z)
    end
    task.delay(0.3,function() tpGroundBusy=false end)
end
local function startAutoTPGround()
    if tpGroundConn then return end
    tpGroundBusy=false
    tpGroundConn=RunService.Heartbeat:Connect(function()
        if Enabled.AutoTPGround then doTPGroundCycle() end
    end)
end
local function stopAutoTPGround()
    if tpGroundConn then tpGroundConn:Disconnect() tpGroundConn=nil end
    tpGroundBusy=false
end

-- ============================================================
-- INFINITE JUMP - only on button press
-- ============================================================
local ijConn=nil
local function startInfiniteJump()
    if ijConn then ijConn:Disconnect() ijConn=nil end
    ijConn=UserInputService.JumpRequest:Connect(function()
        if not Enabled.InfiniteJump then return end
        local c=Player.Character if not c then return end
        local hrp=c:FindFirstChild("HumanoidRootPart") if not hrp then return end
        local hum=c:FindFirstChildOfClass("Humanoid") if not hum then return end
        hrp.AssemblyLinearVelocity=Vector3.new(hrp.AssemblyLinearVelocity.X,math.max(hum.JumpPower,50),hrp.AssemblyLinearVelocity.Z)
    end)
end
local function stopInfiniteJump()
    if ijConn then ijConn:Disconnect() ijConn=nil end
end

-- ============================================================
-- HIT CIRCLE - red opaque flat ring at waist, faces enemy
-- ============================================================
local hitPart=nil local hitConn=nil
local function stopHitCircle()
    if hitConn then hitConn:Disconnect() hitConn=nil end
    if hitPart then hitPart:Destroy() hitPart=nil end
end
local function startHitCircle()
    stopHitCircle()
    hitPart=Instance.new("Part")
    hitPart.Name="MDHitCircle"
    hitPart.Shape=Enum.PartType.Cylinder
    hitPart.Size=Vector3.new(0.4,14,14)
    hitPart.Anchored=true hitPart.CanCollide=false hitPart.CastShadow=false hitPart.CanQuery=false
    hitPart.Material=Enum.Material.Neon
    hitPart.Color=Color3.fromRGB(220,30,30)
    hitPart.Transparency=0.08
    hitPart.Parent=workspace
    hitConn=RunService.Heartbeat:Connect(function()
        if not Enabled.HitCircle then return end
        local ch=Player.Character if not ch then hitPart.Transparency=1 return end
        local hrp=ch:FindFirstChild("HumanoidRootPart") if not hrp then hitPart.Transparency=1 return end
        hitPart.Transparency=0.08
        -- waist level = HRP position (already at waist)
        local ctr=Vector3.new(hrp.Position.X,hrp.Position.Y,hrp.Position.Z)
        local nearest,nd=nil,math.huge
        for _,p in ipairs(Players:GetPlayers()) do
            if p~=Player and p.Character then
                local eh=p.Character:FindFirstChild("HumanoidRootPart")
                local hum=p.Character:FindFirstChildOfClass("Humanoid")
                if eh and hum and hum.Health>0 then
                    local d=(eh.Position-hrp.Position).Magnitude
                    if d<nd then nd=d nearest=eh end
                end
            end
        end
        if nearest then
            local angle=math.atan2(nearest.Position.Z-ctr.Z,nearest.Position.X-ctr.X)
            -- CFrame.Angles: lay cylinder flat (X axis vertical) then spin to face enemy
            hitPart.CFrame=CFrame.new(ctr)*CFrame.Angles(0,angle,math.rad(90))
        else
            hitPart.CFrame=CFrame.new(ctr)*CFrame.Angles(0,0,math.rad(90))
        end
    end)
end

-- ============================================================
-- SPIN BOT
-- ============================================================
local spinBAV=nil
local function startSpinBot()
    local c=Player.Character if not c then return end
    local hrp=c:FindFirstChild("HumanoidRootPart") if not hrp then return end
    if spinBAV then spinBAV:Destroy() end
    for _,v in ipairs(hrp:GetChildren()) do if v.Name=="SpinBAV" then v:Destroy() end end
    spinBAV=Instance.new("BodyAngularVelocity",hrp)
    spinBAV.Name="SpinBAV" spinBAV.MaxTorque=Vector3.new(0,math.huge,0) spinBAV.AngularVelocity=Vector3.new(0,Values.SpinSpeed,0)
end
local function stopSpinBot()
    if spinBAV then spinBAV:Destroy() spinBAV=nil end
    local c=Player.Character if c then local h=c:FindFirstChild("HumanoidRootPart") if h then for _,v in ipairs(h:GetChildren()) do if v.Name=="SpinBAV" then v:Destroy() end end end end
end
RunService.Heartbeat:Connect(function()
    if Enabled.SpinBot and spinBAV then
        spinBAV.AngularVelocity=Player:GetAttribute("Stealing") and Vector3.new(0,0,0) or Vector3.new(0,Values.SpinSpeed,0)
    end
end)

-- ============================================================
-- LOCK ON
-- ============================================================
local lockTarget=nil local lockHL=nil local lockBB=nil local lockEnabled=false
local function clearLockVis()
    if lockHL then lockHL:Destroy() lockHL=nil end
    if lockBB then lockBB:Destroy() lockBB=nil end
end
local function findLockTarget()
    local c=Player.Character if not c then return nil end
    local hrp=c:FindFirstChild("HumanoidRootPart") if not hrp then return nil end
    local cam=workspace.CurrentCamera
    local best,bestS=nil,math.huge
    for _,p in ipairs(Players:GetPlayers()) do
        if p~=Player and p.Character then
            local eh=p.Character:FindFirstChild("HumanoidRootPart")
            local hum=p.Character:FindFirstChildOfClass("Humanoid")
            if eh and hum and hum.Health>0 then
                local dist=(eh.Position-hrp.Position).Magnitude
                if dist<=Values.LockOnRadius then
                    local sp=cam:WorldToViewportPoint(eh.Position)
                    local cd=(Vector2.new(sp.X,sp.Y)-cam.ViewportSize/2).Magnitude
                    local s=dist*0.4+cd*0.6
                    if s<bestS then bestS=s best=p end
                end
            end
        end
    end
    return best
end
local function applyLockVis(target)
    clearLockVis()
    if not target or not target.Character then return end
    lockHL=Instance.new("SelectionBox")
    lockHL.Color3=Color3.fromRGB(138,43,226) lockHL.LineThickness=0.06
    lockHL.SurfaceTransparency=0.7 lockHL.SurfaceColor3=Color3.fromRGB(160,60,255)
    lockHL.Adornee=target.Character lockHL.Parent=workspace
    local th=target.Character:FindFirstChild("HumanoidRootPart")
    if th then
        lockBB=Instance.new("BillboardGui") lockBB.AlwaysOnTop=true lockBB.Size=UDim2.new(0,140,0,28) lockBB.StudsOffset=Vector3.new(0,3.5,0) lockBB.Parent=th
        local l=Instance.new("TextLabel",lockBB) l.Size=UDim2.new(1,0,1,0) l.BackgroundTransparency=1
        l.Text="[LOCKED] "..target.Name l.TextColor3=Color3.fromRGB(186,85,255)
        l.Font=Enum.Font.GothamBold l.TextSize=14 l.TextStrokeTransparency=0
    end
end
local function startLockOn()
    if Connections.lockOn then return end
    lockEnabled=true lockTarget=findLockTarget() if lockTarget then applyLockVis(lockTarget) end
    Connections.lockOn=RunService.Heartbeat:Connect(function(dt)
        if not lockEnabled then return end
        local c=Player.Character if not c then return end
        local myHRP=c:FindFirstChild("HumanoidRootPart") if not myHRP then return end
        local myHum=c:FindFirstChildOfClass("Humanoid")
        -- Reacquire if needed
        local needNew=not lockTarget or not lockTarget.Character or not lockTarget.Character:FindFirstChild("HumanoidRootPart")
        if not needNew then
            local h=lockTarget.Character:FindFirstChildOfClass("Humanoid")
            if h and h.Health<=0 then needNew=true end
        end
        if needNew then clearLockVis() lockTarget=findLockTarget() if lockTarget then applyLockVis(lockTarget) end return end
        local tHRP=lockTarget.Character:FindFirstChild("HumanoidRootPart")
        local tTorso=lockTarget.Character:FindFirstChild("UpperTorso") or lockTarget.Character:FindFirstChild("Torso") or tHRP
        if not tHRP then return end
        local myPos=myHRP.Position local tPos=tHRP.Position
        local dist=(tPos-myPos).Magnitude local tv=tHRP.AssemblyLinearVelocity
        local predicted=tPos+tv*0.1
        -- Camera
        local cam=workspace.CurrentCamera
        local aimDir=(tTorso.Position-cam.CFrame.Position)
        if aimDir.Magnitude>0.1 then cam.CFrame=cam.CFrame:Lerp(CFrame.new(cam.CFrame.Position,cam.CFrame.Position+aimDir.Unit),math.min(dt*12,1)) end
        -- Movement - full 3D including Y to follow jumps
        local spd=Values.LockOnSpeed
        if dist>4 then
            local dir=(predicted-myPos)
            if dir.Magnitude>0.1 then
                local u=dir.Unit
                myHRP.AssemblyLinearVelocity=Vector3.new(u.X*spd+tv.X*0.4,u.Y*spd*0.8+tv.Y*0.5,u.Z*spd+tv.Z*0.4)
            end
        elseif dist>1.5 then
            myHRP.AssemblyLinearVelocity=Vector3.new(tv.X,tv.Y*0.8,tv.Z)
        end
        -- Auto bat
        local bat=findBat()
        if bat and myHum then
            if bat.Parent~=c then myHum:EquipTool(bat) end
            if dist<=5 then local now=tick() if now-lastBatSwing>=BAT_COOLDOWN then lastBatSwing=now pcall(function() bat:Activate() end) end end
        end
    end)
end
local function stopLockOn()
    lockEnabled=false
    if Connections.lockOn then Connections.lockOn:Disconnect() Connections.lockOn=nil end
    clearLockVis() lockTarget=nil
end

-- ============================================================
-- AUTO PLAY
-- ============================================================
local apConn=nil local apPhase="steal" local apSide="left" local apSubPhase=1 local apLocked=false

local function isMyPlot(pn)
    local plots=workspace:FindFirstChild("Plots") if not plots then return false end
    local plot=plots:FindFirstChild(pn) if not plot then return false end
    local sign=plot:FindFirstChild("PlotSign")
    if sign then local yb=sign:FindFirstChild("YourBase") if yb and yb:IsA("BillboardGui") then return yb.Enabled end end
    return false
end
local function findPrompt(radius)
    local h=Player.Character and Player.Character:FindFirstChild("HumanoidRootPart") if not h then return nil end
    local plots=workspace:FindFirstChild("Plots") if not plots then return nil end
    local np,nd=nil,math.huge
    for _,plot in ipairs(plots:GetChildren()) do
        if isMyPlot(plot.Name) then continue end
        local pods=plot:FindFirstChild("AnimalPodiums") if not pods then continue end
        for _,pod in ipairs(pods:GetChildren()) do
            pcall(function()
                local base=pod:FindFirstChild("Base") local sp=base and base:FindFirstChild("Spawn")
                if sp then
                    local d=(sp.Position-h.Position).Magnitude
                    if d<nd and d<=radius then
                        local att=sp:FindFirstChild("PromptAttachment")
                        if att then for _,ch in ipairs(att:GetChildren()) do if ch:IsA("ProximityPrompt") then np=ch nd=d break end end end
                    end
                end
            end)
        end
    end
    return np
end
local APStealData={}
local function doAPSteal(prompt)
    if isStealing then return end
    if not APStealData[prompt] then
        APStealData[prompt]={hold={},trigger={},ready=true}
        pcall(function()
            if getconnections then
                for _,c2 in ipairs(getconnections(prompt.PromptButtonHoldBegan)) do if c2.Function then table.insert(APStealData[prompt].hold,c2.Function) end end
                for _,c2 in ipairs(getconnections(prompt.Triggered)) do if c2.Function then table.insert(APStealData[prompt].trigger,c2.Function) end end
            end
        end)
    end
    local data=APStealData[prompt] if not data.ready then return end
    data.ready=false isStealing=true
    task.spawn(function()
        for _,f in ipairs(data.hold) do task.spawn(f) end
        task.wait(Values.StealSpeed)
        for _,f in ipairs(data.trigger) do task.spawn(f) end
        data.ready=true isStealing=false
    end)
end
local function apMove(hrp,hum,target,spd)
    local dir=Vector3.new(target.X-hrp.Position.X,0,target.Z-hrp.Position.Z)
    if dir.Magnitude<1.5 then hum:Move(Vector3.zero,false) return true end
    local u=dir.Unit hum:Move(u,false)
    hrp.AssemblyLinearVelocity=Vector3.new(u.X*spd,hrp.AssemblyLinearVelocity.Y,u.Z*spd)
    return false
end
local function getOppoSide()
    local c=Player.Character if not c then return "left" end
    local hrp=c:FindFirstChild("HumanoidRootPart") if not hrp then return "left" end
    return (hrp.Position-AP_R1()).Magnitude<(hrp.Position-AP_L1()).Magnitude and "left" or "right"
end
local function startAutoPlay()
    if apConn then apConn:Disconnect() end
    if not apLocked then apSide=getOppoSide() apLocked=true end
    apPhase="steal" apSubPhase=1
    apConn=RunService.Heartbeat:Connect(function()
        if not Enabled.AutoPlay then return end
        local c=Player.Character if not c then return end
        local hrp=c:FindFirstChild("HumanoidRootPart") if not hrp then return end
        local hum=c:FindFirstChildOfClass("Humanoid") if not hum then return end
        local spd=Values.AutoPlaySpeed
        if apPhase=="steal" then
            if isStealing then return end
            local p=findPrompt(Values.StealRadius)
            if p then
                doAPSteal(p)
                task.spawn(function() task.wait(Values.StealSpeed+0.1) if Enabled.AutoPlay then apPhase="walk" apSubPhase=1 end end)
            else
                apPhase="walk" apSubPhase=1
            end
        elseif apPhase=="walk" then
            local wp1=apSide=="left" and AP_L1() or AP_R1()
            local wp2=apSide=="left" and AP_L2() or AP_R2()
            if apSubPhase==1 then
                if apMove(hrp,hum,wp1,spd) then apSubPhase=2 end
            elseif apSubPhase==2 then
                if apMove(hrp,hum,wp2,spd) then
                    hum:Move(Vector3.zero,false)
                    hrp.AssemblyLinearVelocity=Vector3.new(0,hrp.AssemblyLinearVelocity.Y,0)
                    apPhase="steal" apSubPhase=1
                end
            end
        end
    end)
end
local function stopAutoPlay()
    Enabled.AutoPlay=false apLocked=false
    if apConn then apConn:Disconnect() apConn=nil end
    local c=Player.Character if c then local h=c:FindFirstChildOfClass("Humanoid") if h then h:Move(Vector3.zero,false) end end
end

-- ============================================================
-- SPEED BOOST
-- ============================================================
local function startSpeedBoost()
    if Connections.speed then return end
    Connections.speed=RunService.Heartbeat:Connect(function()
        if not Enabled.SpeedBoost then return end
        local c=Player.Character if not c then return end
        local h=c:FindFirstChild("HumanoidRootPart") if not h then return end
        local md=getMovDir()
        if md.Magnitude>0.1 then h.AssemblyLinearVelocity=Vector3.new(md.X*Values.BoostSpeed,h.AssemblyLinearVelocity.Y,md.Z*Values.BoostSpeed) end
    end)
end
local function stopSpeedBoost() if Connections.speed then Connections.speed:Disconnect() Connections.speed=nil end end

-- ============================================================
-- AUTO WALK LEFT / RIGHT
-- ============================================================
local autoWalkConn=nil local autoRightConn=nil
local awPhase=1 local arPhase=1

local function startAutoWalk()
    if autoWalkConn then autoWalkConn:Disconnect() end awPhase=1
    autoWalkConn=RunService.Heartbeat:Connect(function()
        if not AutoWalkEnabled then return end
        local c=Player.Character if not c then return end
        local h=c:FindFirstChild("HumanoidRootPart") local hum=c:FindFirstChildOfClass("Humanoid") if not h or not hum then return end
        local tgt=awPhase==1 and AP_L1() or AP_L2()
        local dir=Vector3.new(tgt.X-h.Position.X,0,tgt.Z-h.Position.Z)
        if dir.Magnitude<1 then
            if awPhase==1 then awPhase=2
            else
                hum:Move(Vector3.zero,false) h.AssemblyLinearVelocity=Vector3.new(0,h.AssemblyLinearVelocity.Y,0)
                AutoWalkEnabled=false Enabled.AutoWalkEnabled=false
                if VisualSetters.AutoWalkEnabled then VisualSetters.AutoWalkEnabled(false,true) end
                if autoWalkConn then autoWalkConn:Disconnect() autoWalkConn=nil end
            end
            return
        end
        local u=dir.Unit hum:Move(u,false) h.AssemblyLinearVelocity=Vector3.new(u.X*Values.BoostSpeed,h.AssemblyLinearVelocity.Y,u.Z*Values.BoostSpeed)
    end)
end
local function stopAutoWalk()
    if autoWalkConn then autoWalkConn:Disconnect() autoWalkConn=nil end awPhase=1
    local c=Player.Character if c then local h=c:FindFirstChildOfClass("Humanoid") if h then h:Move(Vector3.zero,false) end end
end
local function startAutoRight()
    if autoRightConn then autoRightConn:Disconnect() end arPhase=1
    autoRightConn=RunService.Heartbeat:Connect(function()
        if not AutoRightEnabled then return end
        local c=Player.Character if not c then return end
        local h=c:FindFirstChild("HumanoidRootPart") local hum=c:FindFirstChildOfClass("Humanoid") if not h or not hum then return end
        local tgt=arPhase==1 and AP_R1() or AP_R2()
        local dir=Vector3.new(tgt.X-h.Position.X,0,tgt.Z-h.Position.Z)
        if dir.Magnitude<1 then
            if arPhase==1 then arPhase=2
            else
                hum:Move(Vector3.zero,false) h.AssemblyLinearVelocity=Vector3.new(0,h.AssemblyLinearVelocity.Y,0)
                AutoRightEnabled=false Enabled.AutoRightEnabled=false
                if VisualSetters.AutoRightEnabled then VisualSetters.AutoRightEnabled(false,true) end
                if autoRightConn then autoRightConn:Disconnect() autoRightConn=nil end
            end
            return
        end
        local u=dir.Unit hum:Move(u,false) h.AssemblyLinearVelocity=Vector3.new(u.X*Values.BoostSpeed,h.AssemblyLinearVelocity.Y,u.Z*Values.BoostSpeed)
    end)
end
local function stopAutoRight()
    if autoRightConn then autoRightConn:Disconnect() autoRightConn=nil end arPhase=1
    local c=Player.Character if c then local h=c:FindFirstChildOfClass("Humanoid") if h then h:Move(Vector3.zero,false) end end
end

-- ============================================================
-- ANTI RAGDOLL
-- ============================================================
local function startAntiRagdoll()
    if Connections.antiRag then return end
    Connections.antiRag=RunService.Heartbeat:Connect(function()
        if not Enabled.AntiRagdoll then return end
        local ch=Player.Character if not ch then return end
        local hum=ch:FindFirstChildOfClass("Humanoid")
        local root=ch:FindFirstChild("HumanoidRootPart")
        if hum then
            local s=hum:GetState()
            if s==Enum.HumanoidStateType.Physics
            or s==Enum.HumanoidStateType.Ragdoll
            or s==Enum.HumanoidStateType.FallingDown
            or s==Enum.HumanoidStateType.Seated then
                hum:ChangeState(Enum.HumanoidStateType.Running)
                workspace.CurrentCamera.CameraSubject=hum
                -- Re-enable movement controls
                pcall(function()
                    local pm=Player.PlayerScripts:FindFirstChild("PlayerModule")
                    if pm then
                        local cm=require(pm):GetControls()
                        if cm and cm.Enable then cm:Enable() end
                    end
                end)
                if root then
                    root.Velocity=Vector3.zero
                    root.RotVelocity=Vector3.zero
                end
            end
        end
        -- Re-enable all motor joints so animations work
        for _,v in ipairs(ch:GetDescendants()) do
            if v:IsA("Motor6D") and not v.Enabled then v.Enabled=true end
        end
    end)
end
local function stopAntiRagdoll()
    if Connections.antiRag then Connections.antiRag:Disconnect() Connections.antiRag=nil end
end

-- ============================================================
-- ANTI FLING
-- ============================================================
local function startAntiFling()
    if Connections.antiFling then return end
    Connections.antiFling=RunService.Heartbeat:Connect(function()
        if not Enabled.AntiFling then return end
        local c=Player.Character if not c then return end
        local hrp=c:FindFirstChild("HumanoidRootPart") if not hrp then return end
        local vel=hrp.AssemblyLinearVelocity
        -- If velocity is absurdly high (being flung), clamp it
        local speed=vel.Magnitude
        if speed>200 then
            hrp.AssemblyLinearVelocity=vel.Unit*math.min(speed,80)
        end
    end)
end
local function stopAntiFling()
    if Connections.antiFling then Connections.antiFling:Disconnect() Connections.antiFling=nil end
end

-- ============================================================
-- PLAYER ESP - highlights + name tags above all players
-- ============================================================
local espHighlights={}
local espBillboards={}

local function clearESP()
    for _,h in pairs(espHighlights) do if h then h:Destroy() end end
    for _,b in pairs(espBillboards) do if b then b:Destroy() end end
    espHighlights={} espBillboards={}
end

local function refreshESP()
    clearESP()
    if not Enabled.PlayerESP then return end
    for _,p in ipairs(Players:GetPlayers()) do
        if p~=Player and p.Character then
            local char=p.Character
            -- Highlight box
            local hl=Instance.new("SelectionBox")
            hl.Color3=Color3.fromRGB(255,60,60)
            hl.LineThickness=0.05
            hl.SurfaceTransparency=0.8
            hl.SurfaceColor3=Color3.fromRGB(255,60,60)
            hl.Adornee=char hl.Parent=workspace
            espHighlights[p.Name]=hl
            -- Name billboard above head
            local hrp=char:FindFirstChild("HumanoidRootPart")
            if hrp then
                local bb=Instance.new("BillboardGui")
                bb.AlwaysOnTop=true bb.Size=UDim2.new(0,140,0,24)
                bb.StudsOffset=Vector3.new(0,3.5,0) bb.MaxDistance=Values.ESPRange bb.Parent=hrp
                local lbl=Instance.new("TextLabel",bb)
                lbl.Size=UDim2.new(1,0,1,0) lbl.BackgroundTransparency=1
                lbl.Text=p.Name lbl.TextColor3=Color3.fromRGB(255,100,100)
                lbl.Font=Enum.Font.GothamBold lbl.TextSize=13
                lbl.TextStrokeTransparency=0 lbl.TextStrokeColor3=Color3.new(0,0,0)
                espBillboards[p.Name]=bb
            end
        end
    end
end

local espConn=nil
local function startPlayerESP()
    refreshESP()
    if espConn then return end
    espConn=Players.PlayerRemoving:Connect(function(p)
        if espHighlights[p.Name] then espHighlights[p.Name]:Destroy() espHighlights[p.Name]=nil end
        if espBillboards[p.Name] then espBillboards[p.Name]:Destroy() espBillboards[p.Name]=nil end
    end)
    -- Re-add when chars respawn
    Connections.espChar=Players.PlayerAdded:Connect(function(p)
        p.CharacterAdded:Connect(function() task.wait(1) if Enabled.PlayerESP then refreshESP() end end)
    end)
    for _,p in ipairs(Players:GetPlayers()) do
        if p~=Player then
            p.CharacterAdded:Connect(function() task.wait(1) if Enabled.PlayerESP then refreshESP() end end)
        end
    end
end
local function stopPlayerESP()
    if espConn then espConn:Disconnect() espConn=nil end
    if Connections.espChar then Connections.espChar:Disconnect() Connections.espChar=nil end
    clearESP()
end

-- ============================================================
-- X-RAY (walls become transparent)
-- ============================================================
local xrayParts={}
local function startXRay()
    xrayParts={}
    for _,v in ipairs(workspace:GetDescendants()) do
        if v:IsA("BasePart") and v.Anchored then
            table.insert(xrayParts,{part=v, orig=v.LocalTransparencyModifier})
            v.LocalTransparencyModifier=Values.XRayTransparency
        end
    end
end
local function stopXRay()
    for _,d in ipairs(xrayParts) do
        if d.part then d.part.LocalTransparencyModifier=d.orig end
    end
    xrayParts={}
end
local function updateXRayTransparency()
    for _,d in ipairs(xrayParts) do
        if d.part then d.part.LocalTransparencyModifier=Values.XRayTransparency end
    end
end

-- ============================================================
-- SPEED WHILE STEALING
-- ============================================================
local function startSpeedStealing()
    if Connections.sws then return end
    Connections.sws=RunService.Heartbeat:Connect(function()
        if not Enabled.SpeedWhileStealing or not Player:GetAttribute("Stealing") then return end
        local c=Player.Character if not c then return end
        local h=c:FindFirstChild("HumanoidRootPart") if not h then return end
        local md=getMovDir()
        if md.Magnitude>0.1 then h.AssemblyLinearVelocity=Vector3.new(md.X*Values.StealingSpeedValue,h.AssemblyLinearVelocity.Y,md.Z*Values.StealingSpeedValue) end
    end)
end
local function stopSpeedStealing() if Connections.sws then Connections.sws:Disconnect() Connections.sws=nil end end

-- ============================================================
-- AUTO STEAL (manual - not AutoPlay)
-- ============================================================
local ProgressBarFill=nil local ProgressLabel=nil local ProgressPercentLabel=nil
local stealStart=nil local progConn=nil local StealData={}
local DISCORD="discord.gg/MidnightDuels"
local function discordProg(pct) return string.sub(DISCORD,1,math.floor((math.min(pct*1.5,100)/100)*#DISCORD)) end

local function findNearestPrompt()
    local h=Player.Character and Player.Character:FindFirstChild("HumanoidRootPart") if not h then return nil end
    local plots=workspace:FindFirstChild("Plots") if not plots then return nil end
    local np,nd,nn=nil,math.huge,nil
    for _,plot in ipairs(plots:GetChildren()) do
        if isMyPlot(plot.Name) then continue end
        local pods=plot:FindFirstChild("AnimalPodiums") if not pods then continue end
        for _,pod in ipairs(pods:GetChildren()) do
            pcall(function()
                local base=pod:FindFirstChild("Base") local sp=base and base:FindFirstChild("Spawn")
                if sp then
                    local d=(sp.Position-h.Position).Magnitude
                    if d<nd and d<=Values.StealRadius then
                        local att=sp:FindFirstChild("PromptAttachment")
                        if att then for _,ch in ipairs(att:GetChildren()) do if ch:IsA("ProximityPrompt") then np=ch nd=d nn=pod.Name break end end end
                    end
                end
            end)
        end
    end
    return np,nd,nn
end
local function resetPB()
    if ProgressLabel then ProgressLabel.Text="READY" end
    if ProgressPercentLabel then ProgressPercentLabel.Text="" end
    if ProgressBarFill then ProgressBarFill.Size=UDim2.new(0,0,1,0) end
end
local function execSteal(prompt,name)
    if isStealing then return end
    if not StealData[prompt] then
        StealData[prompt]={hold={},trigger={},ready=true}
        pcall(function()
            if getconnections then
                for _,c2 in ipairs(getconnections(prompt.PromptButtonHoldBegan)) do if c2.Function then table.insert(StealData[prompt].hold,c2.Function) end end
                for _,c2 in ipairs(getconnections(prompt.Triggered)) do if c2.Function then table.insert(StealData[prompt].trigger,c2.Function) end end
            end
        end)
    end
    local data=StealData[prompt] if not data.ready then return end
    data.ready=false isStealing=true stealStart=tick()
    if ProgressLabel then ProgressLabel.Text=name or "STEALING..." end
    if progConn then progConn:Disconnect() end
    progConn=RunService.Heartbeat:Connect(function()
        if not isStealing then progConn:Disconnect() return end
        local prog=math.clamp((tick()-stealStart)/Values.StealSpeed,0,1)
        if ProgressBarFill then ProgressBarFill.Size=UDim2.new(prog,0,1,0) end
        if ProgressPercentLabel then ProgressPercentLabel.Text=discordProg(math.floor(prog*100)) end
    end)
    task.spawn(function()
        for _,f in ipairs(data.hold) do task.spawn(f) end
        task.wait(Values.StealSpeed)
        for _,f in ipairs(data.trigger) do task.spawn(f) end
        if progConn then progConn:Disconnect() end
        resetPB() data.ready=true isStealing=false
    end)
end
local function startAutoSteal()
    if Connections.autoSteal then return end
    Connections.autoSteal=RunService.Heartbeat:Connect(function()
        if not Enabled.AutoSteal or isStealing then return end
        local p,_,n=findNearestPrompt() if p then execSteal(p,n) end
    end)
end
local function stopAutoSteal()
    if Connections.autoSteal then Connections.autoSteal:Disconnect() Connections.autoSteal=nil end
    isStealing=false resetPB()
end

-- ============================================================
-- UNWALK
-- ============================================================
local savedAnim={}
local function startUnwalk()
    local c=Player.Character if not c then return end
    local hum=c:FindFirstChildOfClass("Humanoid") if hum then for _,t in ipairs(hum:GetPlayingAnimationTracks()) do t:Stop() end end
    local anim=c:FindFirstChild("Animate") if anim then savedAnim.Animate=anim:Clone() anim:Destroy() end
end
local function stopUnwalk()
    local c=Player.Character if c and savedAnim.Animate then savedAnim.Animate:Clone().Parent=c savedAnim.Animate=nil end
end

-- ============================================================
-- OPTIMIZER
-- ============================================================
local origTrans={} local xray=false
local function enableOptimizer()
    if getgenv and getgenv().OPT_ACTIVE then return end if getgenv then getgenv().OPT_ACTIVE=true end
    pcall(function() settings().Rendering.QualityLevel=Enum.QualityLevel.Level01 Lighting.GlobalShadows=false Lighting.Brightness=3 end)
    pcall(function()
        for _,v in ipairs(workspace:GetDescendants()) do
            pcall(function()
                if v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Beam") then v:Destroy()
                elseif v:IsA("BasePart") then v.CastShadow=false v.Material=Enum.Material.Plastic end
            end)
        end
    end)
    xray=true
    pcall(function()
        for _,v in ipairs(workspace:GetDescendants()) do
            if v:IsA("BasePart") and v.Anchored and (v.Name:lower():find("base") or (v.Parent and v.Parent.Name:lower():find("base"))) then
                origTrans[v]=v.LocalTransparencyModifier v.LocalTransparencyModifier=0.85
            end
        end
    end)
end
local function disableOptimizer()
    if getgenv then getgenv().OPT_ACTIVE=false end
    if xray then for p,v in pairs(origTrans) do if p then p.LocalTransparencyModifier=v end end origTrans={} xray=false end
end

-- ============================================================
-- GALAXY
-- ============================================================
local galaxyVF=nil local galaxyAtt=nil local lastHop=0

local function captureJP()
    local c=Player.Character if not c then return end
    local h=c:FindFirstChildOfClass("Humanoid") if h and h.JumpPower>0 then originalJumpPower=h.JumpPower end
end
task.spawn(function() task.wait(1) captureJP() end)
Player.CharacterAdded:Connect(function() task.wait(1) captureJP() end)

local function setupGalaxyForce()
    local c=Player.Character if not c then return end
    local h=c:FindFirstChild("HumanoidRootPart") if not h then return end
    if galaxyVF then galaxyVF:Destroy() end if galaxyAtt then galaxyAtt:Destroy() end
    galaxyAtt=Instance.new("Attachment",h)
    galaxyVF=Instance.new("VectorForce",h) galaxyVF.Attachment0=galaxyAtt galaxyVF.ApplyAtCenterOfMass=true
    galaxyVF.RelativeTo=Enum.ActuatorRelativeTo.World galaxyVF.Force=Vector3.zero
end
local function updateGalaxyForce()
    if not galaxyEnabled or not galaxyVF then return end
    local c=Player.Character if not c then return end
    local mass=0 for _,p in ipairs(c:GetDescendants()) do if p:IsA("BasePart") then mass=mass+p:GetMass() end end
    local tg=Values.DEFAULT_GRAVITY*(Values.GalaxyGravityPercent/100)
    galaxyVF.Force=Vector3.new(0,mass*(Values.DEFAULT_GRAVITY-tg)*0.95,0)
end
local function adjustGalaxyJump()
    local c=Player.Character if not c then return end
    local h=c:FindFirstChildOfClass("Humanoid") if not h then return end
    if not galaxyEnabled then h.JumpPower=originalJumpPower return end
    h.JumpPower=originalJumpPower*math.sqrt((Values.DEFAULT_GRAVITY*(Values.GalaxyGravityPercent/100))/Values.DEFAULT_GRAVITY)
end
local function startGalaxy() galaxyEnabled=true hopsEnabled=true setupGalaxyForce() adjustGalaxyJump() end
local function stopGalaxy()
    galaxyEnabled=false hopsEnabled=false
    if galaxyVF then galaxyVF:Destroy() galaxyVF=nil end if galaxyAtt then galaxyAtt:Destroy() galaxyAtt=nil end
    adjustGalaxyJump()
end
RunService.Heartbeat:Connect(function()
    if hopsEnabled and spaceHeld then
        local c=Player.Character if c then
            local h=c:FindFirstChild("HumanoidRootPart") local hum=c:FindFirstChildOfClass("Humanoid")
            if h and hum and tick()-lastHop>=Values.HOP_COOLDOWN and hum.FloorMaterial==Enum.Material.Air then
                lastHop=tick() h.AssemblyLinearVelocity=Vector3.new(h.AssemblyLinearVelocity.X,Values.HOP_POWER,h.AssemblyLinearVelocity.Z)
            end
        end
    end
    if galaxyEnabled then updateGalaxyForce() end
end)

-- ============================================================
-- GALAXY SKY
-- ============================================================
local origSky=nil local galSky=nil local galSkyConn=nil local galPlanets={} local galBloom=nil local galCC=nil
local function enableGalaxySky()
    if galSky then return end
    origSky=Lighting:FindFirstChildOfClass("Sky") if origSky then origSky.Parent=nil end
    galSky=Instance.new("Sky")
    for _,f in ipairs({"Bk","Dn","Ft","Lf","Rt","Up"}) do galSky["Skybox"..f]="rbxassetid://1534951537" end
    galSky.StarCount=10000 galSky.CelestialBodiesShown=false galSky.Parent=Lighting
    galBloom=Instance.new("BloomEffect",Lighting) galBloom.Intensity=1.5 galBloom.Size=40 galBloom.Threshold=0.8
    galCC=Instance.new("ColorCorrectionEffect",Lighting) galCC.Saturation=0.8 galCC.Contrast=0.3 galCC.TintColor=Color3.fromRGB(200,150,255)
    Lighting.Ambient=Color3.fromRGB(120,60,180) Lighting.Brightness=3 Lighting.ClockTime=0
    galSkyConn=RunService.Heartbeat:Connect(function()
        if not Enabled.GalaxySkyBright then return end
        local t=tick()*0.5
        Lighting.Ambient=Color3.fromRGB(120+math.sin(t)*60,50+math.sin(t*0.8)*40,180+math.sin(t*1.2)*50)
        if galBloom then galBloom.Intensity=1.2+math.sin(t*2)*0.4 end
    end)
end
local function disableGalaxySky()
    if galSkyConn then galSkyConn:Disconnect() galSkyConn=nil end
    if galSky then galSky:Destroy() galSky=nil end
    if origSky then origSky.Parent=Lighting end
    if galBloom then galBloom:Destroy() galBloom=nil end if galCC then galCC:Destroy() galCC=nil end
    Lighting.Ambient=Color3.fromRGB(127,127,127) Lighting.Brightness=2 Lighting.ClockTime=14
end

-- ============================================================
-- COORD ESP MARKERS
-- ============================================================
local espFolder=Instance.new("Folder",workspace) espFolder.Name="MD_ESP"
local espMarkers={}
local function updateESP()
    for _,v in pairs(espMarkers) do v:Destroy() end espMarkers={}
    local function mk(pos,lbl,col)
        local dot=Instance.new("Part",espFolder) dot.Anchored=true dot.CanCollide=false dot.CastShadow=false
        dot.Material=Enum.Material.Neon dot.Color=col dot.Shape=Enum.PartType.Ball dot.Size=Vector3.one dot.Position=pos dot.Transparency=0.2
        local bb=Instance.new("BillboardGui",dot) bb.AlwaysOnTop=true bb.Size=UDim2.new(0,80,0,18) bb.StudsOffset=Vector3.new(0,2,0)
        local t=Instance.new("TextLabel",bb) t.Size=UDim2.new(1,0,1,0) t.BackgroundTransparency=1 t.Text=lbl
        t.TextColor3=col t.TextStrokeColor3=Color3.new(0,0,0) t.TextStrokeTransparency=0 t.Font=Enum.Font.GothamBold t.TextSize=11
        table.insert(espMarkers,dot)
    end
    mk(AP_L1(),"L1",Color3.fromRGB(160,80,255)) mk(AP_L2(),"L END",Color3.fromRGB(138,43,226))
    mk(AP_R1(),"R1",Color3.fromRGB(186,85,255)) mk(AP_R2(),"R END",Color3.fromRGB(120,40,200))
end
updateESP()

-- ============================================================
-- FEATURE RUNNER
-- ============================================================
local function runFeature(key,state)
    if key=="SpeedBoost" then if state then startSpeedBoost() else stopSpeedBoost() end
    elseif key=="AntiRagdoll" then if state then startAntiRagdoll() else stopAntiRagdoll() end
    elseif key=="AntiFling" then if state then startAntiFling() else stopAntiFling() end
    elseif key=="SpinBot" then if state then startSpinBot() else stopSpinBot() end
    elseif key=="SpeedWhileStealing" then if state then startSpeedStealing() else stopSpeedStealing() end
    elseif key=="AutoSteal" then if state then startAutoSteal() else stopAutoSteal() end
    elseif key=="Unwalk" then if state then startUnwalk() else stopUnwalk() end
    elseif key=="Optimizer" then if state then enableOptimizer() else disableOptimizer() end
    elseif key=="PlayerESP" then if state then startPlayerESP() else stopPlayerESP() end
    elseif key=="XRay" then if state then startXRay() else stopXRay() end
    elseif key=="Galaxy" then if state then startGalaxy() else stopGalaxy() end
    elseif key=="GalaxySkyBright" then if state then enableGalaxySky() else disableGalaxySky() end
    elseif key=="AutoWalkEnabled" then AutoWalkEnabled=state if state then startAutoWalk() else stopAutoWalk() end
    elseif key=="AutoRightEnabled" then AutoRightEnabled=state if state then startAutoRight() else stopAutoRight() end
    elseif key=="AutoPlay" then if state then startAutoPlay() else stopAutoPlay() end
    elseif key=="LockOn" then if state then startLockOn() else stopLockOn() end
    elseif key=="InfiniteJump" then if state then startInfiniteJump() else stopInfiniteJump() end
    elseif key=="HitCircle" then if state then startHitCircle() else stopHitCircle() end
    elseif key=="DropJump" then stopDropJump() if state then startDropJump() end
    elseif key=="AutoTPGround" then stopAutoTPGround() if state then startAutoTPGround() end
    end
end

-- ============================================================
-- GUI
-- ============================================================
local C={
    bg=Color3.fromRGB(255,255,255),
    purple=Color3.fromRGB(212,175,55),
    purpleLight=Color3.fromRGB(255,215,90),
    text=Color3.fromRGB(30,25,15),
    textDim=Color3.fromRGB(160,130,45),
    success=Color3.fromRGB(34,197,94),
    danger=Color3.fromRGB(239,68,68),
}

local sg=Instance.new("ScreenGui",Player.PlayerGui)
sg.Name="MIDNIGHT_DUELS" sg.ResetOnSpawn=false

-- Progress bar
local pbFrame=Instance.new("Frame",sg)
pbFrame.Size=UDim2.new(0,380,0,50) pbFrame.Position=UDim2.new(0.5,-190,1,-155)
pbFrame.BackgroundColor3=C.bg pbFrame.BorderSizePixel=0 pbFrame.ClipsDescendants=true
Instance.new("UICorner",pbFrame).CornerRadius=UDim.new(0,12)
local pbStroke=Instance.new("UIStroke",pbFrame) pbStroke.Thickness=2 pbStroke.Color=C.purple
ProgressLabel=Instance.new("TextLabel",pbFrame)
ProgressLabel.Size=UDim2.new(0.4,0,0.5,0) ProgressLabel.Position=UDim2.new(0,10,0,0)
ProgressLabel.BackgroundTransparency=1 ProgressLabel.Text="READY" ProgressLabel.TextColor3=C.text
ProgressLabel.Font=Enum.Font.GothamBold ProgressLabel.TextSize=13 ProgressLabel.ZIndex=3
ProgressPercentLabel=Instance.new("TextLabel",pbFrame)
ProgressPercentLabel.Size=UDim2.new(1,0,0.5,0) ProgressPercentLabel.BackgroundTransparency=1
ProgressPercentLabel.Text="" ProgressPercentLabel.TextColor3=C.purpleLight
ProgressPercentLabel.Font=Enum.Font.GothamBlack ProgressPercentLabel.TextSize=14 ProgressPercentLabel.ZIndex=3
local pbTrack=Instance.new("Frame",pbFrame) pbTrack.Size=UDim2.new(0.94,0,0,6) pbTrack.Position=UDim2.new(0.03,0,1,-11)
pbTrack.BackgroundColor3=Color3.fromRGB(5,5,8) pbTrack.ZIndex=2 Instance.new("UICorner",pbTrack).CornerRadius=UDim.new(1,0)
ProgressBarFill=Instance.new("Frame",pbTrack) ProgressBarFill.Size=UDim2.new(0,0,1,0) ProgressBarFill.BackgroundColor3=C.purple ProgressBarFill.ZIndex=2
Instance.new("UICorner",ProgressBarFill).CornerRadius=UDim.new(1,0)

-- MD mini button
local mdBtn=Instance.new("TextButton",sg)
mdBtn.Size=UDim2.new(0,48,0,48) mdBtn.Position=UDim2.new(1,-56,0,8)
mdBtn.BackgroundColor3=C.purple mdBtn.Text="MD" mdBtn.TextColor3=Color3.new(1,1,1)
mdBtn.Font=Enum.Font.GothamBlack mdBtn.TextSize=16 mdBtn.BorderSizePixel=0 mdBtn.ZIndex=60 mdBtn.Visible=false
Instance.new("UICorner",mdBtn).CornerRadius=UDim.new(0,10)
Instance.new("UIStroke",mdBtn).Color=C.purpleLight

-- Main GUI scale
local gs=Values.guiScale or 0.6
local isIpad=(gs>=1)
local MW=math.floor(430*gs) local MH=math.floor(560*gs)

local main=Instance.new("Frame",sg) main.Name="Main"
main.Size=UDim2.new(0,MW,0,MH) main.Position=UDim2.new(1,-MW-8,0,8)
main.BackgroundColor3=C.bg main.BorderSizePixel=0 main.Active=true main.Draggable=true main.ClipsDescendants=true
Instance.new("UICorner",main).CornerRadius=UDim.new(0,14)
local mStroke=Instance.new("UIStroke",main) mStroke.Thickness=2.5 mStroke.Color=C.purple
local mGrad=Instance.new("UIGradient",mStroke)
mGrad.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,Color3.fromRGB(186,85,255)),ColorSequenceKeypoint.new(0.5,Color3.fromRGB(80,0,180)),ColorSequenceKeypoint.new(1,Color3.fromRGB(186,85,255))})
task.spawn(function() local r=0 while main.Parent do r=(r+2)%360 mGrad.Rotation=r task.wait(0.03) end end)

-- Floating particles in bg
for i=1,15 do
    local b=Instance.new("Frame",main) b.Size=UDim2.new(0,2,0,2)
    b.Position=UDim2.new(math.random(2,98)/100,0,math.random(2,98)/100,0)
    b.BackgroundColor3=Color3.fromRGB(160,60,255) b.BackgroundTransparency=0.4 b.BorderSizePixel=0 b.ZIndex=1
    Instance.new("UICorner",b).CornerRadius=UDim.new(1,0)
    task.spawn(function()
        local sx=b.Position.X.Scale local sy=b.Position.Y.Scale local ph=math.random()*math.pi*2 local sm=0.3+math.random()*0.4
        while b.Parent do local t=tick()+ph
            b.Position=UDim2.new(math.clamp(sx+math.sin(t*sm)*0.02,0.01,0.99),0,math.clamp(sy+math.cos(t*sm*0.8)*0.015,0.01,0.99),0)
            task.wait(0.04) end
    end)
end

-- Header
local hdr=Instance.new("Frame",main) hdr.Size=UDim2.new(1,0,0,46) hdr.BackgroundTransparency=1 hdr.ZIndex=4
local titleLbl=Instance.new("TextLabel",hdr) titleLbl.Size=UDim2.new(1,0,0,26) titleLbl.Position=UDim2.new(0,0,0,6)
titleLbl.BackgroundTransparency=1 titleLbl.Text="MidnightDuel" titleLbl.TextColor3=C.text
titleLbl.Font=Enum.Font.GothamBlack titleLbl.TextSize=18 titleLbl.TextXAlignment=Enum.TextXAlignment.Center titleLbl.ZIndex=5
local subLbl=Instance.new("TextLabel",hdr) subLbl.Size=UDim2.new(1,0,0,14) subLbl.Position=UDim2.new(0,0,0,30)
subLbl.BackgroundTransparency=1 subLbl.Text="MIDNIGHT DUELS" subLbl.TextColor3=C.purpleLight
subLbl.Font=Enum.Font.GothamBold subLbl.TextSize=11 subLbl.TextXAlignment=Enum.TextXAlignment.Center subLbl.ZIndex=5
local xBtn=Instance.new("TextButton",hdr) xBtn.Size=UDim2.new(0,26,0,26) xBtn.Position=UDim2.new(1,-30,0.5,-13)
xBtn.BackgroundTransparency=1 xBtn.Text="x" xBtn.TextColor3=C.purpleLight xBtn.Font=Enum.Font.GothamBold xBtn.TextSize=16 xBtn.ZIndex=6
xBtn.MouseButton1Click:Connect(function() main.Visible=false mdBtn.Visible=true end)
mdBtn.MouseButton1Click:Connect(function() main.Visible=true mdBtn.Visible=false end)

-- Scroll
local scroll=Instance.new("ScrollingFrame",main)
scroll.Size=UDim2.new(1,0,1,-46) scroll.Position=UDim2.new(0,0,0,46)
scroll.BackgroundTransparency=1 scroll.BorderSizePixel=0 scroll.ScrollBarThickness=4 scroll.ScrollBarImageColor3=C.purple scroll.ZIndex=3

local leftSide=Instance.new("Frame",scroll) leftSide.Size=UDim2.new(0.48,0,0,3000) leftSide.Position=UDim2.new(0.01,0,0,4) leftSide.BackgroundTransparency=1 leftSide.ZIndex=3
local rightSide=Instance.new("Frame",scroll) rightSide.Size=UDim2.new(0.48,0,0,3000) rightSide.Position=UDim2.new(0.51,0,0,4) rightSide.BackgroundTransparency=1 rightSide.ZIndex=3

-- ============================================================
-- TOGGLE ROW builder
-- ============================================================
local function makeToggle(parent,yPos,label,key,color,kbKey)
    local row=Instance.new("Frame",parent) row.Size=UDim2.new(1,-6,0,50) row.Position=UDim2.new(0,3,0,yPos)
    row.BackgroundColor3=Color3.fromRGB(248,244,230) row.BorderSizePixel=0 row.ZIndex=4
    Instance.new("UICorner",row).CornerRadius=UDim.new(0,8)
    local rs=Instance.new("UIStroke",row) rs.Thickness=1 rs.Color=Color3.fromRGB(60,20,100) rs.Transparency=0.6
    local onColor=color or C.purple
    local lbl=Instance.new("TextLabel",row)
    lbl.BackgroundTransparency=1 lbl.Text=label lbl.TextColor3=C.text lbl.Font=Enum.Font.GothamBold lbl.TextSize=13 lbl.TextXAlignment=Enum.TextXAlignment.Left lbl.ZIndex=5
    if kbKey then
        lbl.Size=UDim2.new(0.55,0,1,0) lbl.Position=UDim2.new(0,38,0,0)
        local kb=Instance.new("TextButton",row) kb.Size=UDim2.new(0,32,0,18) kb.Position=UDim2.new(0,5,0.5,-9)
        kb.BackgroundColor3=C.purple kb.Text=KEYBINDS[kbKey] and KEYBINDS[kbKey].Name or "?" kb.TextColor3=Color3.new(1,1,1)
        kb.Font=Enum.Font.GothamBold kb.TextSize=9 kb.ZIndex=6 Instance.new("UICorner",kb).CornerRadius=UDim.new(0,4)
        KeyButtons[kbKey]=kb
        kb.MouseButton1Click:Connect(function() waitingForKeybind=kbKey kb.Text="..." end)
    else
        lbl.Size=UDim2.new(0.7,0,1,0) lbl.Position=UDim2.new(0,8,0,0)
    end
    local bg=Instance.new("Frame",row) bg.Size=UDim2.new(0,44,0,22) bg.Position=UDim2.new(1,-50,0.5,-11)
    bg.BackgroundColor3=Enabled[key] and onColor or Color3.fromRGB(220,205,150) bg.ZIndex=5
    Instance.new("UICorner",bg).CornerRadius=UDim.new(1,0)
    local circ=Instance.new("Frame",bg) circ.Size=UDim2.new(0,16,0,16) circ.BackgroundColor3=Color3.new(1,1,1) circ.ZIndex=6
    circ.Position=Enabled[key] and UDim2.new(1,-19,0.5,-8) or UDim2.new(0,3,0.5,-8)
    Instance.new("UICorner",circ).CornerRadius=UDim.new(1,0)
    local clk=Instance.new("TextButton",row) clk.Size=UDim2.new(1,0,1,0) clk.BackgroundTransparency=1 clk.Text="" clk.ZIndex=7
    local isOn=Enabled[key] or false
    local function setVis(state,skip)
        isOn=state
        TweenService:Create(bg,TweenInfo.new(0.2),{BackgroundColor3=state and onColor or Color3.fromRGB(220,205,150)}):Play()
        TweenService:Create(circ,TweenInfo.new(0.2,Enum.EasingStyle.Back),{Position=state and UDim2.new(1,-19,0.5,-8) or UDim2.new(0,3,0.5,-8)}):Play()
        if not skip then
            Enabled[key]=state
            if key=="AutoWalkEnabled" then AutoWalkEnabled=state end
            if key=="AutoRightEnabled" then AutoRightEnabled=state end
            runFeature(key,state)
        end
    end
    VisualSetters[key]=setVis
    clk.MouseButton1Click:Connect(function() isOn=not isOn setVis(isOn) playSound("rbxassetid://6895079813",0.3,1) end)
    return row,setVis
end

-- Slider builder
local function makeSlider(parent,yPos,label,minV,maxV,valKey,cb,isFloat)
    local cont=Instance.new("Frame",parent) cont.Size=UDim2.new(1,-6,0,48) cont.Position=UDim2.new(0,3,0,yPos)
    cont.BackgroundColor3=Color3.fromRGB(248,244,230) cont.BorderSizePixel=0 cont.ZIndex=4
    Instance.new("UICorner",cont).CornerRadius=UDim.new(0,8)
    local lbl=Instance.new("TextLabel",cont) lbl.Size=UDim2.new(0.58,0,0,16) lbl.Position=UDim2.new(0,8,0,2)
    lbl.BackgroundTransparency=1 lbl.Text=label lbl.TextColor3=C.textDim lbl.Font=Enum.Font.GothamMedium lbl.TextSize=10 lbl.TextXAlignment=Enum.TextXAlignment.Left lbl.ZIndex=5
    local dv=Values[valKey]
    local vi=Instance.new("TextBox",cont) vi.Size=UDim2.new(0,52,0,16) vi.Position=UDim2.new(1,-56,0,2)
    vi.BackgroundColor3=Color3.fromRGB(245,239,220) vi.Text=isFloat and string.format("%.2f",dv) or tostring(dv)
    vi.TextColor3=C.purpleLight vi.Font=Enum.Font.GothamBold vi.TextSize=10 vi.ClearTextOnFocus=false vi.ZIndex=5
    Instance.new("UICorner",vi).CornerRadius=UDim.new(0,4)
    local sbg=Instance.new("Frame",cont) sbg.Size=UDim2.new(0.9,0,0,7) sbg.Position=UDim2.new(0.05,0,0,28)
    sbg.BackgroundColor3=Color3.fromRGB(245,239,220) sbg.ZIndex=5 Instance.new("UICorner",sbg).CornerRadius=UDim.new(1,0)
    local pct=(dv-minV)/(maxV-minV)
    local fill=Instance.new("Frame",sbg) fill.Size=UDim2.new(pct,0,1,0) fill.BackgroundColor3=C.purple fill.ZIndex=6 Instance.new("UICorner",fill).CornerRadius=UDim.new(1,0)
    local thumb=Instance.new("Frame",sbg) thumb.Size=UDim2.new(0,13,0,13) thumb.BackgroundColor3=Color3.new(1,1,1) thumb.ZIndex=7 thumb.Position=UDim2.new(pct,-6.5,0.5,-6.5) Instance.new("UICorner",thumb).CornerRadius=UDim.new(1,0)
    local sb=Instance.new("TextButton",sbg) sb.Size=UDim2.new(1,0,3,0) sb.Position=UDim2.new(0,0,-1,0) sb.BackgroundTransparency=1 sb.Text="" sb.ZIndex=8
    local drag=false
    local function sv(val)
        if isFloat then val=math.floor(math.clamp(val,minV,maxV)*100+0.5)/100 else val=math.clamp(math.floor(val+0.5),minV,maxV) end
        local rel=(val-minV)/(maxV-minV) fill.Size=UDim2.new(rel,0,1,0) thumb.Position=UDim2.new(rel,-6.5,0.5,-6.5)
        vi.Text=isFloat and string.format("%.2f",val) or tostring(val) Values[valKey]=val
    end
    SliderSetters[valKey]=sv
    sb.MouseButton1Down:Connect(function() drag=true end)
    UserInputService.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drag=false end end)
    UserInputService.InputChanged:Connect(function(i)
        if drag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then
            sv(minV+(maxV-minV)*math.clamp((i.Position.X-sbg.AbsolutePosition.X)/sbg.AbsoluteSize.X,0,1))
            cb(Values[valKey])
        end
    end)
    vi.FocusLost:Connect(function() local n=tonumber(vi.Text) if n then sv(n) cb(Values[valKey]) end end)
    return cont,sv
end

local function makeSectionLabel(parent,yPos,txt)
    local l=Instance.new("TextLabel",parent) l.Size=UDim2.new(1,-6,0,16) l.Position=UDim2.new(0,3,0,yPos)
    l.BackgroundTransparency=1 l.Text=txt l.TextColor3=Color3.fromRGB(120,60,200) l.Font=Enum.Font.GothamBold l.TextSize=9 l.TextXAlignment=Enum.TextXAlignment.Center l.ZIndex=4
end

local function makeActionBtn(parent,yPos,label,color,onClick)
    local btn=Instance.new("TextButton",parent) btn.Size=UDim2.new(1,-6,0,34) btn.Position=UDim2.new(0,3,0,yPos)
    btn.BackgroundColor3=color or C.purple btn.Text=label btn.TextColor3=Color3.new(1,1,1)
    btn.Font=Enum.Font.GothamBold btn.TextSize=12 btn.ZIndex=5 Instance.new("UICorner",btn).CornerRadius=UDim.new(0,7)
    btn.MouseButton1Click:Connect(function() playSound("rbxassetid://6895079813",0.4,1.2) onClick() end)
    return btn
end

-- ============================================================
-- LEFT SIDE
-- ============================================================
local lY=4
local function lA(h) local y=lY lY=lY+h+5 return y end

makeToggle(leftSide,lA(50),"Speed Boost","SpeedBoost",C.purple,"SPEED")
makeSlider(leftSide,lA(48),"Boost Speed",1,70,"BoostSpeed",function(v) Values.BoostSpeed=v end)
makeToggle(leftSide,lA(50),"Anti Ragdoll","AntiRagdoll")
makeToggle(leftSide,lA(50),"Anti Fling","AntiFling",Color3.fromRGB(255,140,0))
makeToggle(leftSide,lA(50),"Player ESP","PlayerESP",Color3.fromRGB(255,60,60))
makeSlider(leftSide,lA(48),"ESP Range",50,500,"ESPRange",function(v) Values.ESPRange=v if Enabled.PlayerESP then refreshESP() end end)
makeToggle(leftSide,lA(50),"X-Ray Walls","XRay",Color3.fromRGB(255,200,0))
makeSlider(leftSide,lA(48),"X-Ray Opacity",0.1,0.99,"XRayTransparency",function(v)
    Values.XRayTransparency=v
    if Enabled.XRay then updateXRayTransparency() end
end,true)
makeToggle(leftSide,lA(50),"Spin Bot","SpinBot",C.purple,"SPIN")
makeSlider(leftSide,lA(48),"Spin Speed",5,50,"SpinSpeed",function(v) Values.SpinSpeed=v end)
makeToggle(leftSide,lA(50),"Auto Steal","AutoSteal")
makeSlider(leftSide,lA(48),"Steal Speed (sec)",0.3,3.0,"StealSpeed",function(v) Values.StealSpeed=v end,true)
makeSlider(leftSide,lA(48),"Steal Radius",5,100,"StealRadius",function(v) Values.StealRadius=v end)
makeToggle(leftSide,lA(50),"Galaxy Sky","GalaxySkyBright",Color3.fromRGB(180,80,255))
makeToggle(leftSide,lA(50),"Infinite Jump","InfiniteJump",Color3.fromRGB(60,180,255))
makeToggle(leftSide,lA(50),"Hit Circle","HitCircle",Color3.fromRGB(220,30,30))
makeToggle(leftSide,lA(50),"Drop Jump (35↑→floor)","DropJump",Color3.fromRGB(80,40,180))
makeToggle(leftSide,lA(50),"Auto TP Ground","AutoTPGround",Color3.fromRGB(40,120,200))
makeSectionLabel(leftSide,lA(16),"── Waypoint Positions ──")
makeSlider(leftSide,lA(48),"L1 X",-600,-400,"L1_X",function(v) Values.L1_X=v updateESP() end)
makeSlider(leftSide,lA(48),"L1 Z",-100,200,"L1_Z",function(v) Values.L1_Z=v updateESP() end)
makeSlider(leftSide,lA(48),"L2 X",-600,-400,"L2_X",function(v) Values.L2_X=v updateESP() end)
makeSlider(leftSide,lA(48),"L2 Z",-100,200,"L2_Z",function(v) Values.L2_Z=v updateESP() end)
local saveBtn=makeActionBtn(leftSide,lA(34),"SAVE CONFIG",C.purple,function()
    local ok=SaveConfig()
    saveBtn.Text=ok and "SAVED!" or "FAILED"
    saveBtn.BackgroundColor3=ok and C.success or C.danger
    task.delay(1.5,function() saveBtn.Text="SAVE CONFIG" saveBtn.BackgroundColor3=C.purple end)
end)

-- ============================================================
-- RIGHT SIDE
-- ============================================================
local rY=4
local function rA(h) local y=rY rY=rY+h+5 return y end

makeToggle(rightSide,rA(50),"Galaxy Mode","Galaxy",Color3.fromRGB(100,20,200),"GALAXY")
makeSlider(rightSide,rA(48),"Gravity %",25,130,"GalaxyGravityPercent",function(v) Values.GalaxyGravityPercent=v if galaxyEnabled then adjustGalaxyJump() end end)
makeSlider(rightSide,rA(48),"Hop Power",10,80,"HOP_POWER",function(v) Values.HOP_POWER=v end)
makeToggle(rightSide,rA(50),"Speed Stealing","SpeedWhileStealing")
makeSlider(rightSide,rA(48),"Steal Walk Spd",10,35,"StealingSpeedValue",function(v) Values.StealingSpeedValue=v end)
makeToggle(rightSide,rA(50),"Unwalk","Unwalk")
makeToggle(rightSide,rA(50),"Optimizer","Optimizer")
makeToggle(rightSide,rA(50),"Auto Left","AutoWalkEnabled",Color3.fromRGB(160,80,255),"AUTOLEFT")
makeToggle(rightSide,rA(50),"Auto Right","AutoRightEnabled",Color3.fromRGB(186,85,255),"AUTORIGHT")
makeToggle(rightSide,rA(50),"Lock On","LockOn",Color3.fromRGB(220,80,80),"LOCKON")
makeSlider(rightSide,rA(48),"Lock On Speed",20,150,"LockOnSpeed",function(v) Values.LockOnSpeed=v end)
makeSlider(rightSide,rA(48),"Lock On Radius",30,300,"LockOnRadius",function(v) Values.LockOnRadius=v end)
makeToggle(rightSide,rA(50),"Auto Play","AutoPlay",Color3.fromRGB(80,200,120),"AUTOPLAY")
makeSlider(rightSide,rA(48),"Auto Play Speed",10,60,"AutoPlaySpeed",function(v) Values.AutoPlaySpeed=v end)
makeSectionLabel(rightSide,rA(16),"── Waypoint Positions ──")
makeSlider(rightSide,rA(48),"R1 X",-600,-400,"R1_X",function(v) Values.R1_X=v updateESP() end)
makeSlider(rightSide,rA(48),"R1 Z",-100,200,"R1_Z",function(v) Values.R1_Z=v updateESP() end)
makeSlider(rightSide,rA(48),"R2 X",-600,-400,"R2_X",function(v) Values.R2_X=v updateESP() end)
makeSlider(rightSide,rA(48),"R2 Z",-100,200,"R2_Z",function(v) Values.R2_Z=v updateESP() end)

-- iPad/Phone size switch + individual scale savers
makeSectionLabel(rightSide,rA(16),"── GUI Size ──")
do
    local sw=Instance.new("Frame",rightSide) sw.Size=UDim2.new(1,-6,0,44) sw.Position=UDim2.new(0,3,0,rA(44))
    sw.BackgroundColor3=Color3.fromRGB(248,244,230) sw.BorderSizePixel=0 sw.ZIndex=4
    Instance.new("UICorner",sw).CornerRadius=UDim.new(0,8)
    local l=Instance.new("TextLabel",sw) l.Size=UDim2.new(0.7,0,0.5,0) l.Position=UDim2.new(0,8,0,4)
    l.BackgroundTransparency=1 l.Text="iPad Mode (off=Phone)" l.TextColor3=C.text l.Font=Enum.Font.GothamBold l.TextSize=11 l.TextXAlignment=Enum.TextXAlignment.Left l.ZIndex=5
    local l2=Instance.new("TextLabel",sw) l2.Size=UDim2.new(0.7,0,0.5,0) l2.Position=UDim2.new(0,8,0.5,0)
    l2.BackgroundTransparency=1 l2.Text=string.format("Phone %.1f  iPad %.1f",Values.phoneScale,Values.ipadScale) l2.TextColor3=C.textDim l2.Font=Enum.Font.Gotham l2.TextSize=9 l2.TextXAlignment=Enum.TextXAlignment.Left l2.ZIndex=5
    local sbg=Instance.new("Frame",sw) sbg.Size=UDim2.new(0,40,0,20) sbg.Position=UDim2.new(1,-46,0.5,-10)
    sbg.BackgroundColor3=isIpad and C.purple or Color3.fromRGB(220,205,150) sbg.ZIndex=5
    Instance.new("UICorner",sbg).CornerRadius=UDim.new(1,0)
    local sc=Instance.new("Frame",sbg) sc.Size=UDim2.new(0,14,0,14) sc.BackgroundColor3=Color3.new(1,1,1) sc.ZIndex=6
    sc.Position=isIpad and UDim2.new(1,-17,0.5,-7) or UDim2.new(0,3,0.5,-7)
    Instance.new("UICorner",sc).CornerRadius=UDim.new(1,0)
    local sbtn=Instance.new("TextButton",sbg) sbtn.Size=UDim2.new(1,0,1,0) sbtn.BackgroundTransparency=1 sbtn.Text="" sbtn.ZIndex=7
    sbtn.MouseButton1Click:Connect(function()
        isIpad=not isIpad
        TweenService:Create(sbg,TweenInfo.new(0.2),{BackgroundColor3=isIpad and C.purple or Color3.fromRGB(220,205,150)}):Play()
        TweenService:Create(sc,TweenInfo.new(0.2,Enum.EasingStyle.Back),{Position=isIpad and UDim2.new(1,-17,0.5,-7) or UDim2.new(0,3,0.5,-7)}):Play()
        local newGs=isIpad and Values.ipadScale or Values.phoneScale
        Values.guiScale=newGs
        local nW=math.floor(430*newGs) local nH=math.floor(560*newGs)
        main.Size=UDim2.new(0,nW,0,nH) main.Position=UDim2.new(1,-nW-8,0,8)
        SaveConfig()
        playSound("rbxassetid://6895079813",0.3,isIpad and 1.2 or 0.9)
    end)
end
-- Phone scale slider with save
makeSlider(rightSide,rA(48),"Phone Scale",0.3,0.9,"phoneScale",function(v)
    Values.phoneScale=v
    if not isIpad then
        Values.guiScale=v
        local nW=math.floor(430*v) local nH=math.floor(560*v)
        main.Size=UDim2.new(0,nW,0,nH) main.Position=UDim2.new(1,-nW-8,0,8)
    end
    SaveConfig()
end,true)
-- iPad scale slider with save
makeSlider(rightSide,rA(48),"iPad Scale",0.8,1.5,"ipadScale",function(v)
    Values.ipadScale=v
    if isIpad then
        Values.guiScale=v
        local nW=math.floor(430*v) local nH=math.floor(560*v)
        main.Size=UDim2.new(0,nW,0,nH) main.Position=UDim2.new(1,-nW-8,0,8)
    end
    SaveConfig()
end,true)

-- RESET ALL button
local resetY=math.max(lY,rY)+5
local resetBtnL=Instance.new("TextButton",scroll)
resetBtnL.Size=UDim2.new(0.97,0,0,34) resetBtnL.Position=UDim2.new(0.015,0,0,resetY)
resetBtnL.BackgroundColor3=Color3.fromRGB(180,30,30) resetBtnL.Text="RESET ALL SETTINGS OFF"
resetBtnL.TextColor3=Color3.new(1,1,1) resetBtnL.Font=Enum.Font.GothamBold resetBtnL.TextSize=12 resetBtnL.ZIndex=5
Instance.new("UICorner",resetBtnL).CornerRadius=UDim.new(0,8)
resetBtnL.MouseButton1Click:Connect(function()
    for key in pairs(Enabled) do
        if Enabled[key] then
            Enabled[key]=false
            if VisualSetters[key] then VisualSetters[key](false,true) end
            runFeature(key,false)
        end
    end
    AutoWalkEnabled=false AutoRightEnabled=false
    resetBtnL.Text="RESET DONE!" resetBtnL.BackgroundColor3=C.success
    task.delay(1.5,function() resetBtnL.Text="RESET ALL SETTINGS OFF" resetBtnL.BackgroundColor3=Color3.fromRGB(180,30,30) end)
    playSound("rbxassetid://6895079813",0.5,0.7)
end)

scroll.CanvasSize=UDim2.new(0,0,0,resetY+50)

-- ============================================================
-- 2x2 QUICK PANEL
-- ============================================================
local quickDefs={
    {key="AutoPlay",         label="AUTO\nPLAY",  color=Color3.fromRGB(80,200,120)},
    {key="LockOn",           label="LOCK\nON",    color=Color3.fromRGB(220,60,60)},
    {key="AutoWalkEnabled",  label="AUTO\nLEFT",  color=Color3.fromRGB(160,80,255)},
    {key="AutoRightEnabled", label="AUTO\nRGHT",  color=Color3.fromRGB(186,85,255)},
    {key="DropJump",         label="DROP\nJUMP",  color=Color3.fromRGB(80,40,180)},
    {key="AutoTPGround",     label="TP\nGROUND",  color=Color3.fromRGB(40,120,200)},
}
local QB=90 local QGAP=8 local QCOLS=2 local QROWS=3
local QW=QCOLS*QB+(QCOLS-1)*QGAP+16
local QH=QROWS*QB+(QROWS-1)*QGAP+48

local qPanel=Instance.new("Frame",sg) qPanel.Name="QuickPanel"
qPanel.Size=UDim2.new(0,QW,0,QH) qPanel.Position=UDim2.new(0,8,0.5,-QH/2)
qPanel.BackgroundColor3=C.bg qPanel.BorderSizePixel=0 qPanel.Active=true qPanel.Draggable=true qPanel.ZIndex=20
Instance.new("UICorner",qPanel).CornerRadius=UDim.new(0,14)
local qStroke=Instance.new("UIStroke",qPanel) qStroke.Thickness=2.5 qStroke.Color=C.purple
local qGrad=Instance.new("UIGradient",qStroke)
qGrad.Color=ColorSequence.new({ColorSequenceKeypoint.new(0,Color3.fromRGB(186,85,255)),ColorSequenceKeypoint.new(0.5,Color3.fromRGB(80,0,180)),ColorSequenceKeypoint.new(1,Color3.fromRGB(186,85,255))})
task.spawn(function() local r=0 while qPanel.Parent do r=(r+2)%360 qGrad.Rotation=r task.wait(0.03) end end)

local qHdr=Instance.new("TextLabel",qPanel) qHdr.Size=UDim2.new(1,0,0,36) qHdr.BackgroundTransparency=1
qHdr.Text="Mobile Mode" qHdr.TextColor3=C.purpleLight qHdr.Font=Enum.Font.GothamBlack qHdr.TextSize=15 qHdr.ZIndex=22

for i,def in ipairs(quickDefs) do
    local col=(i-1)%QCOLS local row=math.floor((i-1)/QCOLS)
    local bx=8+col*(QB+QGAP) local by=38+row*(QB+QGAP)
    local btn=Instance.new("TextButton",qPanel)
    btn.Size=UDim2.new(0,QB,0,QB) btn.Position=UDim2.new(0,bx,0,by)
    btn.BackgroundColor3=Color3.fromRGB(12,6,22) btn.Text=def.label
    btn.TextColor3=Color3.fromRGB(200,160,255) btn.Font=Enum.Font.GothamBlack btn.TextSize=13
    btn.BorderSizePixel=0 btn.ZIndex=22
    Instance.new("UICorner",btn).CornerRadius=UDim.new(0,12)
    local stroke=Instance.new("UIStroke",btn) stroke.Thickness=2 stroke.Color=def.color stroke.Transparency=0.4
    local isOn=Enabled[def.key] or false
    local function updateQ(state)
        isOn=state
        TweenService:Create(btn,TweenInfo.new(0.15),{
            BackgroundColor3=state and def.color or Color3.fromRGB(12,6,22),
            TextColor3=state and Color3.fromRGB(255,255,255) or Color3.fromRGB(200,160,255),
        }):Play()
        stroke.Transparency=state and 0 or 0.4
    end
    updateQ(isOn)
    -- Wrap VisualSetter to sync quick panel
    local prevSetter=VisualSetters[def.key]
    VisualSetters[def.key]=function(state,skip)
        if prevSetter then prevSetter(state,skip) end
        updateQ(state)
    end
    local defKey=def.key
    local defColor=def.color
    btn.MouseButton1Click:Connect(function()
        isOn=not isOn
        Enabled[defKey]=isOn
        if defKey=="AutoWalkEnabled" then AutoWalkEnabled=isOn end
        if defKey=="AutoRightEnabled" then AutoRightEnabled=isOn end
        updateQ(isOn)
        if VisualSetters[defKey] then VisualSetters[defKey](isOn,true) end
        runFeature(defKey,isOn)
        playSound("rbxassetid://6895079813",0.4,isOn and 1.2 or 0.9)
    end)
end

-- ============================================================
-- STARTUP
-- ============================================================
local guiVisible=true

task.spawn(function()
    task.wait(3)
    local c=Player.Character
    if not c or not c:FindFirstChild("HumanoidRootPart") then c=Player.CharacterAdded:Wait() task.wait(1) end
    for k,btn in pairs(KeyButtons) do if btn and KEYBINDS[k] then btn.Text=KEYBINDS[k].Name end end
    for k,setter in pairs(VisualSetters) do if Enabled[k] then setter(true,true) end end
    for k,setter in pairs(SliderSetters) do if Values[k] then setter(Values[k]) end end
    if Enabled.AntiRagdoll then startAntiRagdoll() end
    if Enabled.AntiFling then startAntiFling() end
    if Enabled.AutoSteal then startAutoSteal() end
    if Enabled.PlayerESP then startPlayerESP() end
    if Enabled.XRay then startXRay() end
    if Enabled.Optimizer then enableOptimizer() end
    if Enabled.GalaxySkyBright then enableGalaxySky() end
    task.wait(0.3)
    if Enabled.SpeedBoost then startSpeedBoost() end
    if Enabled.SpinBot then startSpinBot() end
    if Enabled.Galaxy then startGalaxy() end
    if Enabled.SpeedWhileStealing then startSpeedStealing() end
    if Enabled.Unwalk then startUnwalk() end
    if Enabled.AutoWalkEnabled then AutoWalkEnabled=true startAutoWalk() end
    if Enabled.AutoRightEnabled then AutoRightEnabled=true startAutoRight() end
    if Enabled.LockOn then startLockOn() end
    if Enabled.AutoPlay then startAutoPlay() end
    if Enabled.InfiniteJump then startInfiniteJump() end
    if Enabled.HitCircle then startHitCircle() end
    if Enabled.DropJump then startDropJump() end
    if Enabled.AutoTPGround then startAutoTPGround() end
end)

-- ============================================================
-- INPUT
-- ============================================================
UserInputService.InputBegan:Connect(function(input,gpe)
    if gpe then return end
    if waitingForKeybind and input.KeyCode~=Enum.KeyCode.Unknown then
        local k=input.KeyCode KEYBINDS[waitingForKeybind]=k
        if KeyButtons[waitingForKeybind] then KeyButtons[waitingForKeybind].Text=k.Name end
        waitingForKeybind=nil return
    end
    if input.KeyCode==Enum.KeyCode.U then guiVisible=not guiVisible main.Visible=guiVisible return end
    if input.KeyCode==Enum.KeyCode.Space then spaceHeld=true end
    local function tog(k) Enabled[k]=not Enabled[k] if VisualSetters[k] then VisualSetters[k](Enabled[k]) end runFeature(k,Enabled[k]) end
    if input.KeyCode==KEYBINDS.SPEED then tog("SpeedBoost") end
    if input.KeyCode==KEYBINDS.SPIN then tog("SpinBot") end
    if input.KeyCode==KEYBINDS.GALAXY then tog("Galaxy") end
    if input.KeyCode==KEYBINDS.NUKE then local n=getNearestPlayer() if n and BALLOON then for _,p in ipairs({"balloon","ragdoll","jumpscare","morph","tiny","rocket","inverse","jail"}) do BALLOON:FireServer(ADMIN_KEY,n,p) end end end
    if input.KeyCode==KEYBINDS.AUTOLEFT then AutoWalkEnabled=not AutoWalkEnabled Enabled.AutoWalkEnabled=AutoWalkEnabled if VisualSetters.AutoWalkEnabled then VisualSetters.AutoWalkEnabled(AutoWalkEnabled) end if AutoWalkEnabled then startAutoWalk() else stopAutoWalk() end end
    if input.KeyCode==KEYBINDS.AUTORIGHT then AutoRightEnabled=not AutoRightEnabled Enabled.AutoRightEnabled=AutoRightEnabled if VisualSetters.AutoRightEnabled then VisualSetters.AutoRightEnabled(AutoRightEnabled) end if AutoRightEnabled then startAutoRight() else stopAutoRight() end end
    if input.KeyCode==KEYBINDS.LOCKON then tog("LockOn") end
    if input.KeyCode==KEYBINDS.AUTOPLAY then tog("AutoPlay") end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.KeyCode==Enum.KeyCode.Space then spaceHeld=false end
end)

Player.CharacterAdded:Connect(function()
    task.wait(1)
    setupSpeedDisplay()
    if Enabled.SpinBot then stopSpinBot() task.wait(0.1) startSpinBot() end
    if Enabled.Galaxy then setupGalaxyForce() adjustGalaxyJump() end
    if Enabled.Unwalk then startUnwalk() end
    if Enabled.LockOn then stopLockOn() task.wait(0.1) startLockOn() end
    if Enabled.HitCircle then stopHitCircle() task.wait(0.1) startHitCircle() end
    if Enabled.InfiniteJump then startInfiniteJump() end
    if Enabled.DropJump then startDropJump() end
    if Enabled.AutoTPGround then startAutoTPGround() end
    apLocked=false
end)
