```lua
local P=game:GetService("Players")local R=game:GetService("RunService")local p=P.LocalPlayer
local c=p.Character or p.CharacterAdded:Wait()local h=c:WaitForChild("Humanoid")
local r=c:WaitForChild("HumanoidRootPart")local g,a,e,cs,at,nc=true,false,true,false,false,false
local sv,s,os=16,nil,h.WalkSpeed local ncC=nil local tpR=false
local function cS()if s then s:Destroy()end s=Instance.new("Part")s.Shape=Enum.PartType.Ball
s.Size=Vector3.new(12,12,12)s.Material=Enum.Material.ForceField s.Transparency=.7
s.CanCollide=false s.Anchored=false s.CFrame=r.CFrame s.Parent=workspace
local w=Instance.new("WeldConstraint")w.Part0=s w.Part1=r w.Parent=s end
local function mG()if not c then return end h.MaxHealth=math.huge h.Health=math.huge
for _,pt in pairs(c:GetDescendants())do if pt:IsA("BasePart")then pt.CanCollide=false end end end
local function eNC()if ncC then ncC:Disconnect()end
ncC=R.Stepped:Connect(function()if nc and c then
for _,pt in pairs(c:GetDescendants())do if pt:IsA("BasePart")then pt.CanCollide=false end end end end)end
local function dNC()if ncC then ncC:Disconnect()ncC=nil end
if c then for _,pt in pairs(c:GetDescendants())do
if pt:IsA("BasePart")and pt.Name~="HumanoidRootPart"then pt.CanCollide=true end end end end
local function fSA()for _,o in pairs(workspace:GetDescendants())do
if o:IsA("Model")or o:IsA("Part")or o:IsA("Folder")then local n=o.Name:lower()
if n:find("secret")or n:find("hidden")or n:find("safe")then local ps=nil
if o:IsA("Part")then ps=o.Position elseif o.PrimaryPart then ps=o.PrimaryPart.Position
elseif o:FindFirstChildWhichIsA("BasePart")then ps=o:FindFirstChildWhichIsA("BasePart").Position end
if ps then return ps+Vector3.new(0,5,0)end end end end return nil end
local function fAD()local ds={}for _,o in pairs(workspace:GetDescendants())do
if o:IsA("Model")or o:IsA("Part")then local n=o.Name:lower()
if n:find("dish")or n:find("disc")or n:find("plate")or n:find("platform")or(o:IsA("Part")and o.Shape==Enum.PartType.Cylinder)then
local ps=nil if o:IsA("Part")then ps=o.Position elseif o.PrimaryPart then ps=o.PrimaryPart.Position
elseif o:FindFirstChildWhichIsA("BasePart")then ps=o:FindFirstChildWhichIsA("BasePart").Position end
if ps then table.insert(ds,{pos=ps,y=ps.Y,obj=o})end end end end
table.sort(ds,function(a,b)return a.y<b.y end)return ds end
local function fEM()local eY=-math.huge local eP=nil
for _,o in pairs(workspace:GetDescendants())do if o:IsA("Model")or o:IsA("Part")or o:IsA("Folder")then
local n=o.Name:lower()if n:find("end")or n:find("finish")or n:find("goal")or n:find("beast")or n:find("celestial")then
local ps=nil if o:IsA("Part")then ps=o.Position elseif o.PrimaryPart then ps=o.PrimaryPart.Position
elseif o:FindFirstChildWhichIsA("BasePart")then ps=o:FindFirstChildWhichIsA("BasePart").Position end
if ps and ps.Y>eY then eY=ps.Y eP=ps+Vector3.new(0,10,0)end end end end
if not eP then for _,pt in pairs(workspace:GetDescendants())do if pt:IsA("BasePart")and pt.CanCollide then
local n=pt.Name:lower()if not(n:find("kill")or n:find("lava")or n:find("wave")or n:find("tsunami")or n:find("water"))then
if pt.Position.Y>eY and pt.Size.Y>1 then eY=pt.Position.Y eP=pt.Position+Vector3.new(0,10,0)end end end end end
return eP or Vector3.new(0,1000,0)end
local function fWS()for _,o in pairs(workspace:GetDescendants())do
if o:IsA("BasePart")or o:IsA("Model")then local n=o.Name:lower()
if n:find("tsunami")or n:find("wave")or n:find("water spawn")or n:find("spawner")then
local ps=o:IsA("BasePart")and o.Position or(o.PrimaryPart and o.PrimaryPart.Position)
if ps then return ps+Vector3.new(0,20,0)end end end end return nil end
local function fSB()local b={}for _,o in pairs(workspace:GetDescendants())do
if o:IsA("Model")or o:IsA("Part")then local n=o.Name
if n:find("Brainrot")or n:find("brainrot")or n:find("Secret")or n:find("Coin")or n:find("Star")then
local ps=nil if o:IsA("Part")then ps=o.Position elseif o.PrimaryPart then ps=o.PrimaryPart.Position
elseif o:FindFirstChildWhichIsA("BasePart")then ps=o:FindFirstChildWhichIsA("BasePart").Position end
if ps and ps.Y<0 then local v=o:FindFirstChild("Value")or o:FindFirstChildOfClass("IntValue")or o:FindFirstChildOfClass("NumberValue")
local val=v and v.Value or"?"table.insert(b,{name=n,value=val,pos=ps,obj=o})end end end end return b end
local function cB(br)r.CFrame=CFrame.new(br.pos)wait(.2)if br.obj:IsA("Part")then
firetouchinterest(r,br.obj,0)wait(.1)firetouchinterest(r,br.obj,1)elseif br.obj:IsA("Model")then
for _,pt in pairs(br.obj:GetDescendants())do if pt:IsA("BasePart")then firetouchinterest(r,pt,0)
wait(.05)firetouchinterest(r,pt,1)end end end wait(.3)end
local function tpTD()if not at or tpR then return end tpR=true
spawn(function()local ds=fAD()if#ds==0 then tpR=false return end
for i,d in ipairs(ds)do if not at then break end
r.CFrame=CFrame.new(d.pos+Vector3.new(0,50,0))wait(.3)
r.CFrame=CFrame.new(d.pos+Vector3.new(0,10,0))wait(.5)end
local endP=fEM()r.CFrame=CFrame.new(endP)tpR=false end)end
local function cT()if not e then return end for _,o in pairs(workspace:GetDescendants())do
if o:IsA("BasePart")or o:IsA("Model")then local n=o.Name:lower()
if n:find("tsunami")or n:find("wave")or n:find("water")or n:find("flood")or n:find("kill")then
local oP=o:IsA("BasePart")and o.Position or(o.PrimaryPart and o.PrimaryPart.Position)
if oP then local d=(oP-r.Position).Magnitude if d<50 then local wS=fWS()
if wS then r.CFrame=CFrame.new(wS)else local sP=fSA()if sP then r.CFrame=CFrame.new(sP)else r.CFrame=CFrame.new(fEM())end end
wait(1)return true end end end end end return false end
local function aCA()local bs=fSB()for i,br in ipairs(bs)do if not a then break end cB(br)if cT()then wait(2)end end end
local function sG()c=p.Character or p.CharacterAdded:Wait()h=c:WaitForChild("Humanoid")
r=c:WaitForChild("HumanoidRootPart")os=h.WalkSpeed mG()
h.HealthChanged:Connect(function()if g then h.Health=math.huge end end)
h.Died:Connect(function()if g then wait(.1)h:ChangeState(Enum.HumanoidStateType.GettingUp)
