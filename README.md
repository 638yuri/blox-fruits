--[[
  NexusStore | Blox Fruits  (v2)
  Abas: Main | Farm | Sea | Raça | Hop | Itens | Mapa

  * Salve como NexusStore.lua na pasta "workspace" do executor para reiniciar
    sozinho depois de cada Server Hop / troca de Sea.
  * Remotes [OK] = conhecidos. [??] = NÃO verificados: ajuste na tabela R.
  * Viola os Termos do Roblox: use numa conta alt.
]]

------------------------------------------------------------------
-- Sessão: desliga qualquer execução anterior antes de começar
------------------------------------------------------------------
local genv = (getgenv and getgenv()) or _G
if genv.NexusStoreUnload then pcall(genv.NexusStoreUnload) end
local SESSION = {}
genv.NexusStoreSession = SESSION
local function running() return genv.NexusStoreSession == SESSION end

local conns = {}
local function track(c) table.insert(conns, c) return c end

------------------------------------------------------------------
-- Serviços
------------------------------------------------------------------
local Players   = game:GetService("Players")
local RS        = game:GetService("ReplicatedStorage")
local VU        = game:GetService("VirtualUser")
local TweenSvc  = game:GetService("TweenService")
local Http      = game:GetService("HttpService")
local TeleSvc   = game:GetService("TeleportService")
local Lighting  = game:GetService("Lighting")
local UIS       = game:GetService("UserInputService")
local lp        = Players.LocalPlayer
local CommF     = RS:WaitForChild("Remotes"):WaitForChild("CommF_")
local SCRIPT_FILE, CFG_FILE, VISITED_FILE = "NexusStore.lua", "NexusStore_cfg.json", "NexusStore_visited.json"
local JOIN_T    = os.clock()

------------------------------------------------------------------
-- Compatibilidade entre executores
------------------------------------------------------------------
local unpack = unpack or table.unpack
local reqFn = (syn and syn.request) or (http and http.request) or http_request or request
    or (fluxus and fluxus.request) or nil
local qot = queue_on_teleport or (syn and syn.queue_on_teleport) or (fluxus and fluxus.queue_on_teleport) or nil
local EXECUTOR = (function()
    local ok, n = pcall(function() return identifyexecutor and identifyexecutor() end)
    return ok and n or "desconhecido"
end)()

local function httpGet(url)
    local ok, res = pcall(function() return game:HttpGet(url) end)
    if ok and type(res) == "string" and res ~= "" then return res end
    if reqFn then
        local ok2, r = pcall(reqFn, { Url = url, Method = "GET" })
        if ok2 and r and r.Body then return r.Body end
    end
    error("HttpGet indisponível neste executor")
end

------------------------------------------------------------------
-- Configuração
------------------------------------------------------------------
local CFG = {
    HopMinutes = 10,                          -- Auto Server Hop: troca a cada X minutos
    MasteryTarget = 400, AttackDelay = 0.08, Hover = 7, TweenSpeed = 280,
    Weapon = "Melee",                         -- Melee | Sword | Blox Fruit | Gun
    AttackMode = "Tudo",                      -- Tudo | Remote | Tool | Clique
    AttackRange = 55,                         -- raio (studs) p/ acertar NPCs próximos
    Boss = "", NearRange = 350, WalkSpeed = 60, JumpPower = 90, FlySpeed = 80,
    Points = { Melee = 0, Defense = 0, Sword = 0, Gun = 0, ["Demon Fruit"] = 0 }, -- metas de pontos (0 a 3000)
    HopGrace = 15,                            -- segundos após entrar antes de decidir pular
    RemoteCooldown = 20,                      -- intervalo mínimo entre chamadas repetidas
    Boat = "Beast Hunter",                    -- [??]
    SailDir = Vector3.new(0, 0, -1),
    SailSpeed = 120, SailMaxStuds = 60000,
    FullMoonIds = { "9709149431" },           -- [??]
}
local R = {
    Buso        = { "BuyHaki", "Buso" },                 -- [OK]
    Geppo       = { "BuyHaki", "Geppo" },                -- [OK]
    KenStart    = { "KenTalk", "Start" },                -- [OK]
    KenBuy      = { "KenTalk", "Buy" },                  -- [OK]
    Boat        = function(n) return { "BuyBoat", n } end, -- [??]
    RaceCheck   = { "UpgradeRace", "Check" },            -- [OK]
    RaceBuy     = { "UpgradeRace", "Buy" },              -- [OK]
    V4Check     = { "RaceV4Progress", "Check" },         -- [??]
    V4Begin     = { "RaceV4Progress", "Begin" },         -- [??]
    V4Teleport  = { "RaceV4Progress", "Teleport" },      -- [??]
    V4Continue  = { "RaceV4Progress", "Continue" },      -- [??]
    RaceReroll  = { "BlackbeardReward", "Reroll", "1" }, -- [??]
    CDKGood     = { "CDKQuest", "Progress", "Good" },    -- [??]
    CDKEvil     = { "CDKQuest", "Progress", "Evil" },    -- [??]
    Skull       = { "gravestoneEvent", 2 },              -- [??]
    Sanguine    = { "BuySanguineArt" },                  -- [OK]
    SwordDealer = function(i) return { "LegendarySwordDealer", tostring(i) } end, -- [??]
    TTK         = { "MysteriousMan", "Craft" },          -- [??]
}

------------------------------------------------------------------
-- Estado / persistência
------------------------------------------------------------------
local Flags, Status, StatusErr = {}, "Parado", false
local canFS = (writefile and readfile and isfile) and true or false

local function saveFlags()
    if canFS then
        pcall(function()
            writefile(CFG_FILE, Http:JSONEncode({
                flags = Flags,
                weapon = CFG.Weapon, mode = CFG.AttackMode, hover = CFG.Hover, points = CFG.Points,
                boss = CFG.Boss, near = CFG.NearRange, ws = CFG.WalkSpeed, jp = CFG.JumpPower, fly = CFG.FlySpeed,
                range = CFG.AttackRange, tween = CFG.TweenSpeed, hopmin = CFG.HopMinutes,
            }))
        end)
    end
end
if canFS and isfile(CFG_FILE) then
    pcall(function()
        local d = Http:JSONDecode(readfile(CFG_FILE))
        Flags = type(d.flags) == "table" and d.flags or {}
        CFG.Weapon = type(d.weapon) == "string" and d.weapon or CFG.Weapon
        CFG.AttackMode = type(d.mode) == "string" and d.mode or CFG.AttackMode
        CFG.Hover = tonumber(d.hover) or CFG.Hover
        CFG.Boss = type(d.boss) == "string" and d.boss or CFG.Boss
        CFG.NearRange = tonumber(d.near) or CFG.NearRange
        CFG.WalkSpeed = tonumber(d.ws) or CFG.WalkSpeed
        CFG.JumpPower = tonumber(d.jp) or CFG.JumpPower
        CFG.FlySpeed = tonumber(d.fly) or CFG.FlySpeed
        CFG.AttackRange = tonumber(d.range) or CFG.AttackRange
        CFG.HopMinutes = tonumber(d.hopmin) or CFG.HopMinutes
        CFG.TweenSpeed = tonumber(d.tween) or CFG.TweenSpeed
        if type(d.points) == "table" then
            for k in pairs(CFG.Points) do CFG.Points[k] = tonumber(d.points[k]) or 0 end
        end
    end)
end
local function setFlag(k, v) Flags[k] = v saveFlags() end

local SCRIPT_URL = ""  -- opcional: link "raw" do script hospedado
if qot then
    if type(genv.NEXUS_KEY) == "table" and genv.NEXUS_KEY.scriptUrl then
        -- aberto pelo loader: no próximo server baixa de novo do servidor com a mesma key
        pcall(function()
            qot(("getgenv().NEXUS_KEY = game:GetService('HttpService'):JSONDecode(%q) loadstring(game:HttpGet(%q))()")
                :format(Http:JSONEncode(genv.NEXUS_KEY), genv.NEXUS_KEY.scriptUrl))
        end)
    elseif SCRIPT_URL ~= "" then
        pcall(function() qot('loadstring(game:HttpGet("' .. SCRIPT_URL .. '"))()') end)
    elseif canFS and isfile(SCRIPT_FILE) then
        pcall(function() qot('loadstring(readfile("' .. SCRIPT_FILE .. '"))()') end)
    end
end

local SEA = ({ [2753915549] = 1, [4442272183] = 2, [7449423635] = 3 })[game.PlaceId] or 1
local function say(s, err) Status, StatusErr = s, err == true end

-- trava: só uma tarefa move o personagem por vez; sempre liberada, mesmo com erro
local Lock
local function withLock(name, fn)
    if Lock ~= nil and Lock ~= name then return false end
    Lock = name
    local ok, err = pcall(fn)
    if Lock == name then Lock = nil end
    if not ok then error(err, 0) end
    return true
end

------------------------------------------------------------------
-- Utilidades
------------------------------------------------------------------
local function root() local c = lp.Character return c and c:FindFirstChild("HumanoidRootPart") end
local function hum() local c = lp.Character return c and c:FindFirstChildOfClass("Humanoid") end
local function alive() local h = hum() return h and h.Health > 0 and root() ~= nil end
local function level()
    local ok, v = pcall(function() return lp.Data.Level.Value end)
    return ok and v or 1
end
local function invoke(a)
    return pcall(function() return CommF:InvokeServer(unpack(a)) end)
end
local lastCall = {}
local function invokeCD(key, a, cd)
    local now = os.clock()
    if now - (lastCall[key] or -1e9) < (cd or CFG.RemoteCooldown) then return false end
    lastCall[key] = now
    return invoke(a)
end
local function isDead(m)
    local h = m and m:FindFirstChildOfClass("Humanoid")
    return not m or not m.Parent or (h ~= nil and h.Health <= 0)
end

local curTween
local function cancelTween() if curTween then pcall(function() curTween:Cancel() end) curTween = nil end end
local function tpTo(cf, maxT)
    local r = root()
    if not r then return false end
    local d = (r.Position - cf.Position).Magnitude
    if d < 6 then return true end
    local dur = d / CFG.TweenSpeed
    cancelTween()
    local tw = TweenSvc:Create(r, TweenInfo.new(dur, Enum.EasingStyle.Linear), { CFrame = cf })
    curTween = tw
    tw:Play()
    local t0 = os.clock()
    while running() and tw.PlaybackState == Enum.PlaybackState.Playing do
        if not alive() or root() ~= r or os.clock() - t0 > (maxT or dur + 5) then tw:Cancel() break end
        task.wait(0.1)
    end
    if curTween == tw then curTween = nil end
    local r2 = root()
    return r2 ~= nil and (r2.Position - cf.Position).Magnitude < 15
end

local function hold(on)
    local r = root()
    if not r then return end
    local bv = r:FindFirstChild("NexusHold")
    if on and not bv then
        bv = Instance.new("BodyVelocity")
        bv.Name, bv.Velocity, bv.MaxForce = "NexusHold", Vector3.zero, Vector3.new(1e9, 1e9, 1e9)
        bv.Parent = r
    elseif not on and bv then
        bv:Destroy()
    end
end

local function findTool(n)
    local c = lp.Character
    return lp.Backpack:FindFirstChild(n) or (c and c:FindFirstChild(n))
end
local function mastery(t) local l = t and t:FindFirstChild("Level") return l and l.Value or 0 end
-- equipa pelo nome (mastery) ou pelo tipo escolhido (CFG.Weapon); se não achar, usa qualquer arma
local function equip(name)
    local h, c = hum(), lp.Character
    if not h or not c then return end
    local cur = c:FindFirstChildOfClass("Tool")
    if name then
        if cur and cur.Name == name then return end
        local t = lp.Backpack:FindFirstChild(name)
        if t then h:EquipTool(t) return end
    end
    if cur and cur.ToolTip == CFG.Weapon then return end
    for _, t in ipairs(lp.Backpack:GetChildren()) do
        if t:IsA("Tool") and t.ToolTip == CFG.Weapon then h:EquipTool(t) return end
    end
    if not cur then
        for _, t in ipairs(lp.Backpack:GetChildren()) do
            if t:IsA("Tool") and t.ToolTip ~= "" then h:EquipTool(t) return end
        end
    end
end

------------------------------------------------------------------
-- AUTO ATTACK
-- "Tudo" = Remote + Tool. O modo Clique simula o mouse e por isso
-- atrapalha seus cliques na GUI enquanto está ligado; ele pausa sozinho
-- quando o mouse está em cima da janela.
-- Métodos:
--   Remote : dispara os remotes de combate do jogo nos NPCs perto  [??]
--   Tool   : tool:Activate() na arma equipada
--   Clique : clique simulado (VirtualInputManager, ou VirtualUser)
------------------------------------------------------------------
local VIM = (function()
    local ok, s = pcall(function() return game:GetService("VirtualInputManager") end)
    return ok and s or nil
end)()
local Net = (function()
    local m = RS:FindFirstChild("Modules")
    return m and m:FindFirstChild("Net")
end)()
local RegAttack = Net and Net:FindFirstChild("RE/RegisterAttack") -- [??]
local RegHit    = Net and Net:FindFirstChild("RE/RegisterHit")    -- [??]

-- true quando você está mexendo na GUI (mouse em cima da janela ou digitando)
local guiHover = false
local function GuiBusy()
    return guiHover or UIS:GetFocusedTextBox() ~= nil
end

local function nearbyTargets(center, radius)
    local out, f = {}, workspace:FindFirstChild("Enemies")
    if not f then return out end
    for _, m in ipairs(f:GetChildren()) do
        local hrp = m:FindFirstChild("HumanoidRootPart")
        if hrp and not isDead(m) and (hrp.Position - center).Magnitude <= radius then
            table.insert(out, { m, hrp })
        end
    end
    return out
end

local function attackOnce()
    local c, r = lp.Character, root()
    local tool = c and c:FindFirstChildOfClass("Tool")
    if not tool or not r then return end
    local mode = CFG.AttackMode
    if (mode == "Remote" or mode == "Tudo") and RegAttack and RegHit then
        local hits = nearbyTargets(r.Position, CFG.AttackRange)
        if #hits > 0 then
            pcall(function() RegAttack:FireServer(0) end)
            pcall(function() RegHit:FireServer(hits[1][2], hits) end)
        end
    end
    if mode == "Tool" or mode == "Tudo" then
        pcall(function() tool:Activate() end)
    end
    if mode == "Clique" and not GuiBusy() then
        local cam = workspace.CurrentCamera
        local p = cam and (cam.ViewportSize / 2) or Vector2.new(400, 300)
        local ok = VIM and pcall(function()
            VIM:SendMouseButtonEvent(p.X, p.Y, 0, true, game, 0)
            VIM:SendMouseButtonEvent(p.X, p.Y, 0, false, game, 0)
        end)
        if not ok then
            pcall(function() VU:Button1Down(p) VU:Button1Up(p) end)
        end
    end
end

-- ataca um modelo flutuando acima dele; keep() permite parar quando a flag desliga
local function attack(m, pick, maxT, keep)
    local t0 = os.clock()
    hold(true)
    while running() and not isDead(m) and os.clock() - t0 < (maxT or 60) and (not keep or keep()) do
        local c, r = lp.Character, root()
        local mr = m:FindFirstChild("HumanoidRootPart") or m.PrimaryPart
        if not c or not r or not mr or not alive() then break end
        r.CFrame = mr.CFrame * CFrame.new(0, CFG.Hover, 0) * CFrame.Angles(math.rad(-90), 0, 0)
        equip(pick)
        attackOnce()
        task.wait(CFG.AttackDelay)
    end
    hold(false)
end

local function findIn(folder, pred)
    if not folder then return end
    for _, m in ipairs(folder:GetChildren()) do
        if not isDead(m) and pred(m) then return m end
    end
end
local function enemy(pred) return findIn(workspace:FindFirstChild("Enemies"), pred) end
local function named(n)
    n = n:lower()
    return function(m) return m.Name:lower():find(n, 1, true) ~= nil end
end

------------------------------------------------------------------
-- Server Hop
------------------------------------------------------------------
local visited = {}
if canFS and isfile(VISITED_FILE) then
    pcall(function() visited = Http:JSONDecode(readfile(VISITED_FILE)) or {} end)
end
visited[game.JobId] = true

local hopping = false
track(TeleSvc.TeleportInitFailed:Connect(function(p, _, msg)
    if p == lp then hopping = false say("Hop falhou: " .. tostring(msg):sub(1, 50), true) end
end))

local function hop()
    if hopping then return false end
    hopping = true
    say("Server Hop...")
    local cursor = ""
    for _ = 1, 6 do
        local url = ("https://games.roblox.com/v1/games/%d/servers/Public?sortOrder=Asc&limit=100%s")
            :format(game.PlaceId, cursor ~= "" and ("&cursor=" .. cursor) or "")
        local ok, body = pcall(httpGet, url)
        if not ok then break end
        local ok2, data = pcall(function() return Http:JSONDecode(body) end)
        if not ok2 or type(data) ~= "table" or type(data.data) ~= "table" then break end
        for _, s in ipairs(data.data) do
            if s.id and s.id ~= game.JobId and not visited[s.id]
                and tonumber(s.playing) and tonumber(s.maxPlayers) and s.playing < s.maxPlayers - 1 then
                visited[s.id] = true
                if canFS then pcall(function() writefile(VISITED_FILE, Http:JSONEncode(visited)) end) end
                saveFlags()
                pcall(function() TeleSvc:TeleportToPlaceInstance(game.PlaceId, s.id, lp) end)
                task.wait(10)
                hopping = false
                return true
            end
        end
        cursor = data.nextPageCursor or ""
        if cursor == "" then break end
    end
    visited = { [game.JobId] = true }
    hopping = false
    say("Nenhum server livre encontrado", true)
    return false
end

local function isFullMoon()
    local sky = Lighting:FindFirstChildOfClass("Sky")
    if not sky then return false end
    local tex = tostring(sky.MoonTextureId)
    for _, id in ipairs(CFG.FullMoonIds) do
        if tex:find(id, 1, true) then return true end
    end
    return false
end

------------------------------------------------------------------
-- FARM de nível + mastery
------------------------------------------------------------------
local QUESTS = {}
do
    local ok, Q = pcall(function() return require(RS:WaitForChild("Quests", 10)) end)
    if ok and type(Q) == "table" then
        for qn, qd in pairs(Q) do
            if qn ~= "CitizenQuest" and type(qd) == "table" then
                for idx, q in pairs(qd) do
                    if type(q) == "table" and q.LevelReq and type(q.Task) == "table" then
                        for tn, c in pairs(q.Task) do
                            if type(c) == "number" and c > 1 then
                                table.insert(QUESTS, { lvl = q.LevelReq, quest = qn, idx = idx,
                                    mob = (tn:gsub("%s*%[Lv%.%s*%d+%]", "")) })
                            end
                        end
                    end
                end
            end
        end
        table.sort(QUESTS, function(a, b) return a.lvl < b.lvl end)
    end
end

local spawnFolder = (function()
    local w = workspace:FindFirstChild("_WorldOrigin")
    return w and w:FindFirstChild("EnemySpawns")
end)()
local spawnCache = {}
-- todos os pontos de spawn do mob (nome exato primeiro; depois nome + sufixo; por fim substring)
local function spawnList(mob)
    if spawnCache[mob] ~= nil then return spawnCache[mob] end
    local exact, prefix, loose = {}, {}, {}
    local ml = mob:lower()
    if spawnFolder then
        for _, p in ipairs(spawnFolder:GetChildren()) do
            if p:IsA("BasePart") then
                local n = p.Name:lower()
                if n == ml then table.insert(exact, p)
                elseif n:sub(1, #ml) == ml and not n:sub(#ml + 1, #ml + 1):match("%a") then table.insert(prefix, p)
                elseif n:find(ml, 1, true) then table.insert(loose, p) end
            end
        end
    end
    local out = #exact > 0 and exact or (#prefix > 0 and prefix or loose)
    spawnCache[mob] = out
    return out
end
local function spawnFor(mob) return spawnList(mob)[1] end

-- faixa de nível de cada Sea (fallback quando EnemySpawns não existe ou os nomes não batem)
local SEA_MIN = { [1] = 0, [2] = 700, [3] = 1500 }
local SEA_MAX = { [1] = 699, [2] = 1499, [3] = 99999 }

-- quest certa p/ o nível: a de maior LevelReq <= nível, entre as que existem NESTE Sea.
-- se o nível for menor que todas, usa a mais baixa do Sea.
local function pickQuest()
    local lv = level()
    local function scan(okSea)
        local best, lowest
        for _, e in ipairs(QUESTS) do
            if okSea(e) then
                lowest = lowest or e
                if e.lvl <= lv then best = e end
            end
        end
        return best or lowest
    end
    local e = spawnFolder and scan(function(q) return #spawnList(q.mob) > 0 end) or nil
    return e or scan(function(q) return q.lvl >= SEA_MIN[SEA] and q.lvl <= SEA_MAX[SEA] end)
end
local function questActive()
    local ok, v = pcall(function() return lp.PlayerGui.Main.Quest.Visible end)
    return ok and v
end
local function questTitle()
    local ok, v = pcall(function() return lp.PlayerGui.Main.Quest.Container.QuestTitle.Title.Text end)
    return ok and v or ""
end

local STYLES = { "Black Leg", "Electro", "Fishman Karate", "Dragon Claw", "Superhuman", "Death Step",
    "Sharkman Karate", "Electric Claw", "Dragon Talon", "Sanguine Art", "Godhuman" }
local BUY = {
    ["Black Leg"] = { "BuyBlackLeg" }, ["Electro"] = { "BuyElectro" }, ["Fishman Karate"] = { "BuyFishmanKarate" },
    ["Dragon Claw"] = { "BlackbeardReward", "DragonClaw", "2" }, ["Superhuman"] = { "BuySuperhuman" },
    ["Death Step"] = { "BuyDeathStep" }, ["Sharkman Karate"] = { "BuySharkmanKarate" },
    ["Electric Claw"] = { "BuyElectricClaw" }, ["Dragon Talon"] = { "BuyDragonTalon" },
    ["Sanguine Art"] = R.Sanguine, ["Godhuman"] = { "BuyGodhuman" },
}
local function nextMasteryStyle()
    for _, s in ipairs(STYLES) do
        local t = findTool(s)
        if t and s ~= "Godhuman" and mastery(t) < CFG.MasteryTarget then return s end
    end
end

-- mob vivo mais PERTO de você (antes pegava o primeiro da lista, às vezes do outro lado do mapa)
local function nearestMob(name)
    local f, r = workspace:FindFirstChild("Enemies"), root()
    if not f or not r then return end
    local best, bd
    for _, m in ipairs(f:GetChildren()) do
        if m.Name == name and not isDead(m) then
            local hrp = m:FindFirstChild("HumanoidRootPart")
            if hrp then
                local d = (hrp.Position - r.Position).Magnitude
                if not bd or d < bd then best, bd = m, d end
            end
        end
    end
    return best
end

-- só abandona/reinicia a quest quando ela MUDA (antes comparava o texto do título e,
-- se o texto não batesse, reiniciava a quest toda hora e zerava a contagem)
local activeQuest
local function ensureQuest(e)
    local key = e.quest .. "#" .. tostring(e.idx)
    if questActive() then
        if activeQuest == key then return end
        if activeQuest == nil and questTitle():lower():find(e.mob:lower():sub(1, 6), 1, true) then
            activeQuest = key
            return
        end
        invoke({ "AbandonQuest" })
        task.wait(0.4)
    end
    invoke({ "StartQuest", e.quest, e.idx })
    activeQuest = key
    task.wait(0.6)
end

local function farmStep()
    local lv = level()
    local pick = Flags.mastery and nextMasteryStyle() or nil
    if Flags.autosea then
        if SEA == 1 and lv >= 700 then invokeCD("sea2", { "TravelDressrosa" }, 30)
        elseif SEA == 2 and lv >= 1500 then invokeCD("sea3", { "TravelZou" }, 30) end
    end
    local e = pickQuest()
    if not e then
        say(#QUESTS == 0 and "Módulo Quests não carregou neste executor" or "Sem quest p/ este Sea/nível", true)
        return
    end
    ensureQuest(e)
    local mob = nearestMob(e.mob)
    if not mob then
        -- sem mob carregado: vai até o spawn mais perto (o jogo só carrega os mobs quando você chega)
        local r, sp, bd = root(), nil, nil
        for _, p in ipairs(spawnList(e.mob)) do
            local d = r and (p.Position - r.Position).Magnitude or 0
            if not bd or d < bd then sp, bd = p, d end
        end
        say("Indo até " .. e.mob)
        if sp then hold(true) tpTo(sp.CFrame + Vector3.new(0, CFG.Hover + 8, 0)) end
        task.wait(0.5)
        return
    end
    -- mob longe: desliza até perto antes de atacar (evita teleporte seco de longe)
    local mr, r = mob:FindFirstChild("HumanoidRootPart"), root()
    if mr and r and (mr.Position - r.Position).Magnitude > 120 then
        hold(true)
        tpTo(mr.CFrame * CFrame.new(0, CFG.Hover, 0))
    end
    say(("Lv %d | %s (quest Lv %d)%s"):format(lv, e.mob, e.lvl, pick and (" | maestria: " .. pick) or ""))
    equip(pick)
    attack(mob, pick, 40, function() return Flags.farm end)
end

------------------------------------------------------------------
-- Tarefas
------------------------------------------------------------------
local Tasks = {}

Tasks.farm = function() withLock("farm", farmStep) end

Tasks.buystyles = function()
    if findTool("Godhuman") then return end
    for i, s in ipairs(STYLES) do
        if not findTool(s) and BUY[s] then
            local prevOk = true
            for j = 1, i - 1 do
                local t = findTool(STYLES[j])
                if t and STYLES[j] ~= "Godhuman" and mastery(t) < CFG.MasteryTarget then prevOk = false break end
            end
            if prevOk then invokeCD("style_" .. s, BUY[s], 60) task.wait(0.5) end
        end
    end
end

Tasks.fruits = function()
    local fruit
    for _, o in ipairs(workspace:GetChildren()) do
        if o:IsA("Tool") and o.Name:find("Fruit") and o:FindFirstChild("Handle") then fruit = o break end
    end
    if not fruit then return end
    withLock("fruit", function()
        say("Pegando " .. fruit.Name)
        hold(false)
        if not tpTo(fruit.Handle.CFrame, 30) then return end
        pcall(function()
            firetouchinterest(root(), fruit.Handle, 0)
            firetouchinterest(root(), fruit.Handle, 1)
        end)
        task.wait(0.6)
        local t = findTool(fruit.Name)
        if t then invoke({ "StoreFruit", t:GetAttribute("OriginalName") or fruit.Name, t }) end
    end)
end

local HUNT = {
    { flag = "hop_indra",     label = "rip_indra",                 find = function() return enemy(named("rip_indra")) end },
    { flag = "hop_katv2",     label = "Katakuri V2 (Dough King)",  find = function() return enemy(named("Dough King")) end },
    { flag = "hop_katv1",     label = "Katakuri V1 (Cake Prince)", find = function() return enemy(named("Cake Prince")) end },
    { flag = "hop_darkbeard", label = "Barba Negra (Darkbeard)",   find = function() return enemy(named("Darkbeard")) end },
}
Tasks.hunt = function()
    if os.clock() - JOIN_T < CFG.HopGrace then say("Carregando server...") return end
    local any = false
    for _, h in ipairs(HUNT) do
        if Flags[h.flag] then
            any = true
            local m = h.find()
            if m then
                withLock("hunt", function()
                    say("Caçando " .. h.label)
                    equip(nil)
                    attack(m, nil, 120, function() return Flags[h.flag] end)
                    if isDead(m) then setFlag(h.flag, false) say(h.label .. " derrotado") end
                end)
                return
            end
        end
    end
    if Flags.hop_swords then
        any = true
        local d = findIn(workspace:FindFirstChild("NPCs"), named("Sword Dealer"))
        local dp = d and (d:FindFirstChild("HumanoidRootPart") or d.PrimaryPart)
        if dp then
            withLock("hunt", function()
                say("Dealer de espadas encontrado")
                if tpTo(dp.CFrame + Vector3.new(0, 3, 0), 60) then
                    for i = 1, 3 do invoke(R.SwordDealer(i)) task.wait(0.5) end
                    setFlag("hop_swords", false)
                end
            end)
            return
        end
    end
    if Flags.hop_fullmoon then
        any = true
        if isFullMoon() then say("LUA CHEIA neste server!") setFlag("hop_fullmoon", false) return end
    end
    if any and not Lock then hop() end
end

local function myBoat()
    local b = workspace:FindFirstChild("Boats")
    if not b then return end
    for _, m in ipairs(b:GetChildren()) do
        local o = m:FindFirstChild("Owner")
        if o and o.Value == lp then return m end
    end
end
local ISLANDS = { kitsune = "kitsune", prehistoric = "prehistoric", mirage = "mirage" }
local function findIsland(key)
    local wo = workspace:FindFirstChild("_WorldOrigin")
    for _, p in ipairs({ workspace:FindFirstChild("Map"), wo and wo:FindFirstChild("Locations") }) do
        if p then
            for _, c in ipairs(p:GetChildren()) do
                if c.Name:lower():find(key, 1, true) then return c end
            end
        end
    end
end
local sailed = 0
Tasks.sail = function()
    if SEA ~= 3 then say("Sail só funciona no Sea 3") setFlag("sail", false) return end
    for flag, key in pairs(ISLANDS) do
        if Flags["isl_" .. flag] then
            local isl = findIsland(key)
            if isl then
                say("Ilha encontrada: " .. isl.Name)
                Flags["isl_" .. flag] = false
                setFlag("sail", false)
                return
            end
        end
    end
    withLock("sail", function()
        local boat = myBoat()
        if not boat then
            say("Comprando barco: " .. CFG.Boat)
            invokeCD("boat", R.Boat(CFG.Boat), 15)
            task.wait(3)
            boat = myBoat()
            if not boat then say("Sem barco: vá ao dealer e ajuste CFG.Boat", true) return end
        end
        local seat = boat:FindFirstChildWhichIsA("VehicleSeat", true)
        local h = hum()
        if seat and h and h.Health > 0 and h.SeatPart ~= seat then
            tpTo(seat.CFrame + Vector3.new(0, 3, 0), 30)
            task.wait(0.5)
        end
        say(("Navegando... %d/%d studs"):format(sailed, CFG.SailMaxStuds))
        local step = CFG.SailSpeed * 0.1
        boat:PivotTo(boat:GetPivot() + CFG.SailDir.Unit * step)
        sailed += step
        if sailed >= CFG.SailMaxStuds then say("Limite de navegação atingido") setFlag("sail", false) end
    end)
end

Tasks.beasts = function()
    local folder = workspace:FindFirstChild("SeaBeasts")
    local pred
    if Flags.beast_shark then pred = named("terrorshark")
    elseif Flags.beast_levi then pred = named("leviathan")
    else pred = function() return true end end
    local m = folder and findIn(folder, pred)
    if not m then say("Procurando Sea Beast...") return end
    withLock("beasts", function()
        say("Atacando " .. m.Name)
        equip(nil)
        attack(m, nil, 90, function() return Flags.beast_hunt or Flags.beast_shark or Flags.beast_levi end)
    end)
end

Tasks.race = function()
    local needHop = false
    withLock("race", function()
        if Flags.race_upg then
            local _, r = invokeCD("racecheck", R.RaceCheck, 30)
            if r ~= nil then say("Raça V2/V3: " .. tostring(r)) end
            invokeCD("racebuy", R.RaceBuy, 30)
        end
        if Flags.race_v4 then
            if isFullMoon() then
                say("Lua cheia: avançando V4")
                invoke(R.V4Check) invoke(R.V4Teleport) invoke(R.V4Begin) invoke(R.V4Continue)
            else
                Flags.hop_fullmoon = true
                needHop = true
            end
        end
    end)
    if needHop and os.clock() - JOIN_T > CFG.HopGrace then saveFlags() hop() end
end

-- Pontos de status
local STATS = {
    { key = "Melee", label = "Soco (Melee)" },
    { key = "Defense", label = "Defesa" },
    { key = "Sword", label = "Espada" },
    { key = "Demon Fruit", label = "Fruta" },
    { key = "Gun", label = "Arma (Gun)" },
}
local function freePoints()
    local ok, v = pcall(function() return lp.Data.Points.Value end)
    return ok and tonumber(v) or 0
end
local function statLevel(key) -- [??] caminho Data.Stats.<stat>.Level
    local ok, v = pcall(function() return lp.Data.Stats[key].Level.Value end)
    return ok and tonumber(v) or nil
end
local function addPoints(key, n)
    n = math.floor(n)
    if n <= 0 then return false end
    local ok = invoke({ "AddPoint", key, n }) -- [OK]
    return ok
end
-- coloca pontos até cada status chegar na meta (ou acabarem os pontos)
local function applyPoints()
    local free = freePoints()
    if free <= 0 then return 0 end
    local used = 0
    for _, st in ipairs(STATS) do
        local goal = CFG.Points[st.key] or 0
        local cur = statLevel(st.key)
        if goal > 0 and free > 0 then
            local need = cur and (goal - cur) or goal
            local n = math.min(need, free)
            if n > 0 and addPoints(st.key, n) then
                free -= n used += n
                task.wait(0.3)
            end
        end
    end
    return used
end
Tasks.points = function()
    local used = applyPoints()
    if used > 0 then say(("Pontos: +%d distribuídos"):format(used)) end
end

-- Auto Attack solto: bate em qualquer NPC perto, sem mover você
Tasks.autoattack = function()
    if Lock then return end -- farm/hunt/beasts já atacam sozinhos
    local r = root()
    if not r or not alive() then return end
    if #nearbyTargets(r.Position, CFG.AttackRange) == 0 then return end
    equip(nil)
    attackOnce()
end

-- Auto Server Hop: troca de server quando passa o tempo escolhido (conta desde que você entrou)
local nextHopTry = 0
local function hopLeft()
    return CFG.HopMinutes * 60 - (os.clock() - JOIN_T)
end
Tasks.autohop = function()
    if hopping or os.clock() < nextHopTry or hopLeft() > 0 then return end
    saveFlags()
    if not hop() then nextHopTry = os.clock() + 60 end -- sem server livre: espera 1 min antes de tentar de novo
end

Tasks.items = function()
    if Flags.cdk_good then invokeCD("cdkg", R.CDKGood) end
    if Flags.cdk_evil then invokeCD("cdke", R.CDKEvil) end
    if Flags.skull    then invokeCD("skull", R.Skull) end
    if Flags.sanguine then invokeCD("sang", R.Sanguine) end
    if Flags.ttk      then invokeCD("ttk", R.TTK) end
end

------------------------------------------------------------------
-- Key local, tempo de uso, ciclo do dia e lua
------------------------------------------------------------------
------------------------------------------------------------------
-- KEY SYSTEM (NexusStores)
-- Coloque em Server o endereço do seu site de keys (o Worker da Cloudflare).
-- A key é conferida no site e fica presa ao aparelho de quem usou primeiro.
------------------------------------------------------------------
local KEYSYS = {
    -- servidor do gerador NEX (o mesmo do loader do Sintonia). painel = slug cadastrado na aba Paineis
    CheckURL       = "https://keys.yuricorreia518.workers.dev/check",
    Panel          = "bloxfruits",
    -- alternativa: site NexusStore (worker.js). só é usado se CheckURL estiver vazio
    Server         = "",   -- endereço do seu site de keys, ex.: "https://nexusstore-keys.SEU-USUARIO.workers.dev"
    Product        = "bloxfruits",
    LocalKeys      = {},   -- vazio para vender (keys só do site)
    RecheckMinutes = 30,   -- reconfere a key no site de tempos em tempos
}
KEYSYS.ValidateURL = KEYSYS.Server ~= ""
    and (KEYSYS.Server:gsub("/+$", "") .. "/api/validate?key={key}&hwid={hwid}&p=" .. KEYSYS.Product) or ""
local KEY_FILE = "NexusStore_key.json"
local sessionStart = os.time()
local keyData      -- { key = "...", expires = unix ou nil }
local Unlocked = false
local onKeyLost    -- preenchido pela GUI

local function hwid()
    local ok, id = pcall(function() return gethwid and gethwid() end)
    if ok and id then return tostring(id) end
    local ok2, id2 = pcall(function() return game:GetService("RbxAnalyticsService"):GetClientId() end)
    return ok2 and tostring(id2) or tostring(lp.UserId)
end

local function trim(k) return ((k or ""):gsub("^%s+", ""):gsub("%s+$", "")) end

-- retorna ok, expires (unix ou nil), mensagem
local KEY_MSG = {
    invalid = "Key inválida ou de outro painel",
    expired = "Essa key expirou",
    revoked = "Essa key foi revogada",
    hwid = "Essa key já está presa a outro dispositivo",
    off = "Esse painel está desligado no momento",
    bad = "Dados inválidos",
    server = "Erro no servidor, tente de novo",
}
local function validateKey(k)
    k = trim(k):gsub("%s+", ""):upper()
    if k == "" then return false, nil, "Digite a sua key" end
    if KEYSYS.CheckURL ~= "" then
        if not reqFn then return false, nil, "Seu executor não tem request" end
        local sent, res = pcall(reqFn, {
            Url = KEYSYS.CheckURL, Method = "POST",
            Headers = {
                ["Content-Type"] = "application/json", ["Accept"] = "application/json",
                ["User-Agent"] = "Mozilla/5.0 (Linux; Android 13) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Mobile Safari/537.36",
            },
            Body = Http:JSONEncode({ panel = KEYSYS.Panel, key = k, hwid = hwid() }),
        })
        if not sent or not res then return false, nil, "Sem resposta do servidor" end
        local body = res.Body or res.body
        local okJ, data = pcall(function() return Http:JSONDecode(body) end)
        if not okJ or type(data) ~= "table" then return false, nil, "O servidor bloqueou a requisição" end
        if not data.ok then return false, nil, KEY_MSG[data.err] or tostring(data.err or "Key inválida") end
        local left = tonumber(data.left)
        return true, left and (os.time() + left) or nil, "Key válida"
    end
    if KEYSYS.ValidateURL ~= "" then
        local url = KEYSYS.ValidateURL
            :gsub("{key}", function() return Http:UrlEncode(k) end)
            :gsub("{hwid}", function() return Http:UrlEncode(hwid()) end)
        local ok, body = pcall(httpGet, url)
        if not ok or type(body) ~= "string" then return false, nil, "Sem conexão com o servidor de keys" end
        local okJ, data = pcall(function() return Http:JSONDecode(body) end)
        if okJ and type(data) == "table" then
            if data.valid == true or data.success == true then
                return true, tonumber(data.expires), "Key válida"
            end
            return false, nil, tostring(data.message or "Key inválida ou expirada")
        end
        local b = body:lower():gsub("%s", "")
        if b == "true" or b == "valid" or b == "ok" then return true, nil, "Key válida" end
        return false, nil, "Key inválida ou expirada"
    end
    -- modo teste (sem servidor)
    if next(KEYSYS.LocalKeys) == nil then return false, nil, "Site de keys não configurado (KEYSYS.Server)" end
    local h = KEYSYS.LocalKeys[k]
    if not h then return false, nil, "Key inválida" end
    local exp = (keyData and keyData.key == k and keyData.expires) or (os.time() + h * 3600)
    if os.time() >= exp then return false, nil, "Key expirada" end
    return true, exp, "Key válida (modo teste)"
end

local function saveKey()
    if canFS then pcall(function() writefile(KEY_FILE, Http:JSONEncode(keyData or {})) end) end
end
local function clearKey()
    keyData, Unlocked = nil, false
    if canFS then pcall(function() if delfile and isfile(KEY_FILE) then delfile(KEY_FILE) else writefile(KEY_FILE, "{}") end end) end
end
local function tryKey(k)
    local ok, exp, msg = validateKey(k)
    if ok then
        keyData, Unlocked = { key = trim(k), expires = exp }, true
        saveKey()
    end
    return ok, msg
end

local function keyLeft()
    if not keyData or not keyData.expires then return nil end
    return keyData.expires - os.time()
end
local function keyOk()
    if not Unlocked then return false end
    local l = keyLeft()
    return l == nil or l > 0
end

-- aberto pelo loader: a key já foi conferida lá, entra direto
if type(genv.NEXUS_KEY) == "table" and type(genv.NEXUS_KEY.key) == "string" then
    keyData = { key = genv.NEXUS_KEY.key, expires = tonumber(genv.NEXUS_KEY.expires) }
    Unlocked = true
    if type(genv.NEXUS_KEY.validateUrl) == "string" then KEYSYS.ValidateURL = genv.NEXUS_KEY.validateUrl end
-- key salva: tenta liberar direto, sem mostrar o HUD
elseif canFS and isfile(KEY_FILE) then
    pcall(function()
        local d = Http:JSONDecode(readfile(KEY_FILE))
        if type(d) == "table" and type(d.key) == "string" then
            keyData = d
            tryKey(d.key)
        end
    end)
end

-- expiração / reconferência periódica
task.spawn(function()
    local lastCheck = os.clock()
    while running() and task.wait(5) do
        if Unlocked then
            local expired = not keyOk()
            if not expired and KEYSYS.ValidateURL ~= "" and os.clock() - lastCheck > KEYSYS.RecheckMinutes * 60 then
                lastCheck = os.clock()
                expired = not (keyData and validateKey(keyData.key))
            end
            if expired then
                clearKey()
                if onKeyLost then pcall(onKeyLost) end
            end
        end
    end
end)

local function fmt(s)
    if not s then return "--" end
    s = math.max(0, math.floor(s))
    return ("%dh %02dm %02ds"):format(s // 3600, s % 3600 // 60, s % 60)
end

local clockRate
task.spawn(function()
    local last, lt, acc, n = Lighting.ClockTime, os.clock(), 0, 0
    while running() and task.wait(2) do
        local c, t = Lighting.ClockTime, os.clock()
        local d = (c - last) % 24
        if d > 0 and d < 12 and t > lt then acc += d / (t - lt) n += 1 clockRate = acc / n end
        last, lt = c, t
    end
end)

local moonLog, lastMoon = {}, nil
local function moonId()
    local s = Lighting:FindFirstChildOfClass("Sky")
    return s and (tostring(s.MoonTextureId):match("%d+") or "?") or "?"
end
task.spawn(function()
    while running() and task.wait(5) do
        local id = moonId()
        if id ~= lastMoon then table.insert(moonLog, { id = id, t = os.time() }) lastMoon = id end
    end
end)

local function moonText()
    local c, out = Lighting.ClockTime, {}
    out[1] = isFullMoon() and "Lua: CHEIA agora" or ("Lua: fase " .. moonId() .. " (não é cheia)")
    if clockRate and clockRate > 0 then
        if c >= 18 or c < 6 then out[2] = "Amanhece em " .. fmt(((6 - c) % 24) / clockRate)
        else out[2] = "Anoitece em " .. fmt(((18 - c) % 24) / clockRate) end
        out[3] = "Dia completo: " .. fmt(24 / clockRate)
    else
        out[2] = "Calculando ciclo do dia..."
    end
    local seen = {}
    for _, e in ipairs(moonLog) do
        for _, fid in ipairs(CFG.FullMoonIds) do
            if e.id == fid then table.insert(seen, e.t) end
        end
    end
    if #seen >= 2 then
        local p = seen[#seen] - seen[#seen - 1]
        local nxt = seen[#seen] + p * math.max(1, math.ceil((os.time() - seen[#seen]) / p))
        out[#out + 1] = "Próx. lua cheia (estimativa): " .. fmt(nxt - os.time())
    else
        out[#out + 1] = "Próx. lua cheia: sem dados (use o Hop de lua cheia)"
    end
    return table.concat(out, "\n")
end

local function infoText()
    local d = lp:FindFirstChild("Data")
    local function dv(n) local v = d and d:FindFirstChild(n) return v and v.Value or "?" end
    return table.concat({
        ("Sea %d | Nível %s | Beli %s | Frag %s"):format(SEA, tostring(dv("Level")), tostring(dv("Beli")), tostring(dv("Fragments"))),
        "Raça: " .. tostring(dv("Race")),
        "Uso nesta sessão: " .. fmt(os.time() - sessionStart),
        keyData and ("Key expira em: " .. (keyLeft() and fmt(keyLeft()) or "sem limite")) or "Key: não ativada",
        moonText(),
        "Executor: " .. tostring(EXECUTOR) .. (UIS.TouchEnabled and " | toque" or " | mouse"),
    }, "\n")
end

------------------------------------------------------------------
-- Loops das tarefas
------------------------------------------------------------------
local function runner(name, flagCheck, delay)
    task.spawn(function()
        while running() and task.wait(delay) do
            if flagCheck() and keyOk() then
                local ok, err = pcall(Tasks[name])
                if not ok then say("Erro em " .. name .. ": " .. tostring(err):sub(1, 60), true) end
            end
        end
    end)
end
runner("farm",      function() return Flags.farm end, 0.1)
runner("autoattack", function() return Flags.autoattack end, CFG.AttackDelay)
runner("points",    function() return Flags.autopoints end, 5)
runner("buystyles", function() return Flags.mastery end, 8)
runner("fruits",    function() return Flags.fruits end, 2)
runner("hunt",      function() return Flags.hop_indra or Flags.hop_katv2 or Flags.hop_katv1 or Flags.hop_darkbeard or Flags.hop_swords or Flags.hop_fullmoon end, 3)
runner("sail",      function() return Flags.sail end, 0.1)
runner("beasts",    function() return Flags.beast_hunt or Flags.beast_shark or Flags.beast_levi end, 1)
runner("race",      function() return Flags.race_upg or Flags.race_v4 end, 6)
runner("autohop",   function() return Flags.autohop end, 2)
runner("items",     function() return Flags.cdk_good or Flags.cdk_evil or Flags.skull or Flags.sanguine or Flags.ttk end, 6)

track(lp.Idled:Connect(function() VU:CaptureController() VU:ClickButton2(Vector2.new()) end))
track(lp.CharacterAdded:Connect(function() cancelTween() end))

------------------------------------------------------------------
-- FUNÇÕES EXTRAS: boss, baú, ESP, jogador, servidor
------------------------------------------------------------------
local X = {}
do
    local RunS = game:GetService("RunService")

    -- bosses por Sea [??] os nomes vêm do jogo; se algum não aparecer, ajuste aqui
    X.BOSSES = {
        [1] = { "Gorilla King", "Bobby", "Yeti", "Mob Leader", "Vice Admiral", "Warden", "Chief Warden", "Swan",
            "Magma Admiral", "Fishman Lord", "Wysper", "Thunder God", "Cyborg", "Saber Expert", "Greybeard" },
        [2] = { "Diamond", "Jeremy", "Fajita", "Don Swan", "Smoke Admiral", "Cursed Captain", "Darkbeard", "Order",
            "Awakened Ice Admiral", "Tide Keeper" },
        [3] = { "Stone", "Island Empress", "Kilo Admiral", "Captain Elephant", "Beautiful Pirate", "Longma",
            "Cake Queen", "Soul Reaper", "Cake Prince", "Dough King", "rip_indra" },
    }

    -- inimigo vivo mais perto, dentro do alcance
    local function nearestEnemy(range)
        local r = root()
        local f = workspace:FindFirstChild("Enemies")
        if not r or not f then return end
        local best, bd
        for _, m in ipairs(f:GetChildren()) do
            local hrp = m:FindFirstChild("HumanoidRootPart")
            if hrp and not isDead(m) then
                local d = (hrp.Position - r.Position).Magnitude
                if d <= range and (not bd or d < bd) then best, bd = m, d end
            end
        end
        return best
    end

    Tasks.farmnear = function()
        local m = nearestEnemy(CFG.NearRange)
        if not m then say("Nenhum inimigo por perto") return end
        withLock("near", function()
            say("Atacando " .. m.Name)
            equip(nil)
            attack(m, nil, 40, function() return Flags.farm_near end)
        end)
    end

    -- boss: se ele ainda não nasceu, o jogo guarda o modelo no ReplicatedStorage; vai até lá pra ele carregar
    local function bossModel(name)
        local pred = named(name)
        local m = enemy(pred)
        if m then return m, true end
        for _, c in ipairs(RS:GetChildren()) do
            if c:IsA("Model") and pred(c) and c:FindFirstChild("HumanoidRootPart") then return c, false end
        end
    end
    Tasks.boss = function()
        if CFG.Boss == "" then say("Escolha um boss na aba Boss", true) return end
        local m, spawned = bossModel(CFG.Boss)
        if not m then say(CFG.Boss .. " não está neste server") return end
        withLock("boss", function()
            if not spawned then
                say("Indo até " .. CFG.Boss)
                hold(true)
                tpTo(m.HumanoidRootPart.CFrame + Vector3.new(0, 30, 0), 60)
                return
            end
            say("Atacando " .. m.Name)
            equip(nil)
            attack(m, nil, 120, function() return Flags.farm_boss end)
        end)
    end

    -- baús
    X.chests, X.chestScan = {}, -1e9
    function X.scanChests()
        local list = {}
        for _, d in ipairs(workspace:GetDescendants()) do
            if d:IsA("BasePart") and d.Name:match("^Chest%d*$") then table.insert(list, d) end
        end
        X.chests, X.chestScan = list, os.clock()
    end
    Tasks.chest = function()
        local r = root()
        if not r then return end
        if os.clock() - X.chestScan > 15 then X.scanChests() end
        local best, bd
        for _, c in ipairs(X.chests) do
            if c.Parent and c.Transparency < 1 then
                local d = (c.Position - r.Position).Magnitude
                if not bd or d < bd then best, bd = c, d end
            end
        end
        if not best then say("Nenhum baú encontrado") return end
        withLock("chest", function()
            say("Pegando baú")
            hold(false)
            tpTo(best.CFrame, 40)
            pcall(function() firetouchinterest(root(), best, 0) firetouchinterest(root(), best, 1) end)
            task.wait(0.3)
            for i, v in ipairs(X.chests) do if v == best then table.remove(X.chests, i) break end end
        end)
    end

    Tasks.buso = function()
        local c = lp.Character
        if c and not c:FindFirstChild("HasBuso") then invokeCD("buso_on", { "Buso" }, 8) end -- [??]
    end
    Tasks.randfruit = function() invokeCD("cousin", { "Cousin", "Buy" }, 60) end -- [??]

    function X.redeem(code)
        code = tostring(code or ""):gsub("%s+", "")
        if code == "" then return false, "Digite o código" end
        local rem = RS:FindFirstChild("Remotes")
        rem = rem and rem:FindFirstChild("Redeem")
        if not rem then return false, "Remote de códigos não encontrado" end -- [??]
        local ok, res = pcall(function() return rem:InvokeServer(code) end)
        return ok, ok and tostring(res) or "Erro ao enviar"
    end

    function X.rejoin()
        pcall(function() TeleSvc:TeleportToPlaceInstance(game.PlaceId, game.JobId, lp) end)
    end
    function X.setWhite(on) pcall(function() RunS:Set3dRenderingEnabled(not on) end) end
    function X.fpsBoost()
        task.spawn(function()
            local n = 0
            pcall(function() Lighting.GlobalShadows = false Lighting.FogEnd = 9e9 end)
            for _, d in ipairs(workspace:GetDescendants()) do
                if d:IsA("ParticleEmitter") or d:IsA("Trail") or d:IsA("Smoke") or d:IsA("Fire") then
                    pcall(function() d.Enabled = false end)
                elseif d:IsA("Decal") or d:IsA("Texture") then
                    pcall(function() d.Transparency = 1 end)
                elseif d:IsA("BasePart") then
                    pcall(function() d.Material = Enum.Material.SmoothPlastic d.CastShadow = false end)
                end
                n += 1
                if n % 2000 == 0 then task.wait() end
            end
        end)
    end

    -- ESP (fruta, baú, jogador)
    X.espFolder = Instance.new("Folder")
    X.espFolder.Name = "NexusESP"
    local tags = {}
    local function tag(adornee, text, color)
        local bb = tags[adornee]
        if not bb then
            bb = Instance.new("BillboardGui")
            bb.AlwaysOnTop, bb.Size, bb.StudsOffset = true, UDim2.fromOffset(170, 28), Vector3.new(0, 2.5, 0)
            local l = Instance.new("TextLabel")
            l.Name, l.Size, l.BackgroundTransparency = "t", UDim2.fromScale(1, 1), 1
            l.Font, l.TextSize, l.TextStrokeTransparency = Enum.Font.GothamBold, 13, 0.4
            l.Parent = bb
            bb.Adornee, bb.Parent = adornee, X.espFolder
            tags[adornee] = bb
        end
        bb.t.Text, bb.t.TextColor3 = text, color
    end
    local function espStep()
        local seen, r = {}, root()
        local function dist(p) return r and (math.floor((p.Position - r.Position).Magnitude / 3) .. "m") or "" end
        if Flags.esp_fruit then
            for _, o in ipairs(workspace:GetChildren()) do
                local h = o:IsA("Tool") and o:FindFirstChild("Handle")
                if h and o.Name:find("Fruit") then tag(h, o.Name .. "  " .. dist(h), Color3.fromRGB(255, 170, 60)) seen[h] = true end
            end
        end
        if Flags.esp_chest then
            if os.clock() - X.chestScan > 15 then X.scanChests() end
            for _, c in ipairs(X.chests) do
                if c.Parent then tag(c, "Baú  " .. dist(c), Color3.fromRGB(255, 220, 80)) seen[c] = true end
            end
        end
        if Flags.esp_player then
            for _, p in ipairs(Players:GetPlayers()) do
                local hrp = p ~= lp and p.Character and p.Character:FindFirstChild("HumanoidRootPart")
                if hrp then
                    local h = p.Character:FindFirstChildOfClass("Humanoid")
                    tag(hrp, p.DisplayName .. "  " .. dist(hrp) .. (h and ("  " .. math.floor(h.Health) .. " HP") or ""), Color3.fromRGB(120, 190, 255))
                    seen[hrp] = true
                end
            end
        end
        for a, bb in pairs(tags) do
            if not seen[a] or not a.Parent then bb:Destroy() tags[a] = nil end
        end
    end
    task.spawn(function()
        while running() and task.wait(0.5) do
            if keyOk() then pcall(espStep) end
        end
    end)

    -- jogador: velocidade, pulo, pulo infinito, atravessar paredes, voar
    track(RunS.Heartbeat:Connect(function()
        if not keyOk() then return end
        local h = hum()
        if not h then return end
        if Flags.speed then h.WalkSpeed = CFG.WalkSpeed end
        if Flags.jump then h.UseJumpPower = true h.JumpPower = CFG.JumpPower end
    end))
    track(UIS.JumpRequest:Connect(function()
        if Flags.infjump and keyOk() then
            local h = hum()
            if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
        end
    end))
    track(RunS.Stepped:Connect(function()
        if not (Flags.noclip and keyOk()) then return end
        local c = lp.Character
        if not c then return end
        for _, p in ipairs(c:GetDescendants()) do
            if p:IsA("BasePart") then p.CanCollide = false end
        end
    end))
    track(RunS.RenderStepped:Connect(function()
        local r = root()
        if not r then return end
        local bv = r:FindFirstChild("NexusFly")
        if Flags.fly and keyOk() and not Lock then
            if not bv then
                bv = Instance.new("BodyVelocity")
                bv.Name, bv.MaxForce = "NexusFly", Vector3.new(1e9, 1e9, 1e9)
                bv.Parent = r
            end
            local cam, h = workspace.CurrentCamera, hum()
            local dir = h and h.MoveDirection or Vector3.zero
            local up = (UIS:IsKeyDown(Enum.KeyCode.Space) and 1 or 0) - (UIS:IsKeyDown(Enum.KeyCode.LeftControl) and 1 or 0)
            local v = Vector3.new(0, up * CFG.FlySpeed, 0)
            if dir.Magnitude > 0 and cam then
                local look = cam.CFrame.LookVector
                local flat = Vector3.new(look.X, 0, look.Z)
                local fwd = flat.Magnitude > 0 and dir:Dot(flat.Unit) or 0
                v += dir * CFG.FlySpeed + Vector3.new(0, look.Y * fwd * CFG.FlySpeed, 0)
            end
            bv.Velocity = v
        elseif bv then
            bv:Destroy()
        end
    end))
end

runner("farmnear",  function() return Flags.farm_near end, 0.2)
runner("boss",      function() return Flags.farm_boss end, 0.5)
runner("chest",     function() return Flags.chest end, 0.3)
runner("buso",      function() return Flags.autobuso end, 3)
runner("randfruit", function() return Flags.randfruit end, 30)

------------------------------------------------------------------
-- AUTO COLETA: flores, berries, ossos, engrenagens, drops (+ frutas e baús)
-- Nomes marcados [??] não foram verificados: ajuste no scan se algo não aparecer.
------------------------------------------------------------------
local function partOf(o)
    if not o then return end
    if o:IsA("BasePart") then return o end
    if o:IsA("Tool") then return o:FindFirstChild("Handle") end
    if o:IsA("Model") then return o.PrimaryPart or o:FindFirstChildWhichIsA("BasePart", true) end
end

local function childrenNamed(parent, names)
    local out = {}
    if not parent then return out end
    for _, c in ipairs(parent:GetChildren()) do
        for _, n in ipairs(names) do
            if c.Name == n then table.insert(out, c) break end
        end
    end
    return out
end

local descCache = {}
local function descNamed(key, pat, every)
    local c = descCache[key]
    if c and os.clock() - c.t < (every or 10) then return c.list end
    local list = {}
    for _, d in ipairs(workspace:GetDescendants()) do
        if d.Name:find(pat) and (d:IsA("Model") or d:IsA("BasePart") or d:IsA("Tool") or d:IsA("ProximityPrompt")) then
            table.insert(list, d)
        end
    end
    descCache[key] = { t = os.clock(), list = list }
    return list
end

local COLLECT = {
    { flag = "col_flower", label = "Flor",
      scan = function() return childrenNamed(workspace, { "Flower1", "Flower2", "Flower3" }) end },   -- [??] Sea 2
    { flag = "col_berry", label = "Berry",
      scan = function() return descNamed("berry", "^BerryBush") end },                                -- [??]
    { flag = "col_bone", label = "Osso",
      scan = function() return descNamed("bone", "^Bone$") end },                                     -- [??]
    { flag = "col_drops", label = "Drop",
      scan = function()
          local out = {}
          for _, o in ipairs(workspace:GetChildren()) do
              if o:IsA("Tool") and not o.Name:find("Fruit") and o:FindFirstChild("Handle") then
                  table.insert(out, o)
              end
          end
          return out
      end },
    { flag = "col_gear", label = "Engrenagem",
      scan = function() return descNamed("gear", "^Gear") end },                                      -- [??] Mirage
    { flag = "col_essence", label = "Hallow Essence",
      scan = function() return descNamed("essence", "Hallow Essence") end },                          -- [??]
    { flag = "col_prompt", label = "Item interativo",
      scan = function()
          local out = {}
          for _, p in ipairs(descNamed("prompts", "^ProximityPrompt$", 15)) do
              if p:IsA("ProximityPrompt") and p.Parent and p.Parent:IsA("BasePart") then
                  table.insert(out, p.Parent)
              end
          end
          return out
      end },
}

local collectSkip = {}
local function isNpc(o)
    local m = o:IsA("Model") and o or o:FindFirstAncestorOfClass("Model")
    return m ~= nil and m:FindFirstChildOfClass("Humanoid") ~= nil
end
local function collectOne(label, o)
    if isNpc(o) then collectSkip[o] = os.clock() + 300 return end -- não mexe em NPC/jogador
    local p = partOf(o)
    if not p or not p.Parent then collectSkip[o] = os.clock() + 60 return end
    say("Coletando " .. label)
    hold(false)
    tpTo(p.CFrame + Vector3.new(0, 3, 0), 40)
    local r = root()
    if r then
        pcall(function() firetouchinterest(r, p, 0) firetouchinterest(r, p, 1) end)
        for _, d in ipairs(o:GetDescendants()) do
            if d:IsA("ProximityPrompt") then pcall(function() fireproximityprompt(d) end) end
        end
        local pp = o:IsA("BasePart") and o:FindFirstChildWhichIsA("ProximityPrompt") or nil
        if pp then pcall(function() fireproximityprompt(pp) end) end
    end
    task.wait(0.4)
    collectSkip[o] = os.clock() + 30 -- não insiste no mesmo item
end

Tasks.collect = function()
    if Flags.collect_all then
        Tasks.fruits()
        Tasks.chest()
    end
    local r = root()
    if not r or Lock then return end
    for _, e in ipairs(COLLECT) do
        if Flags.collect_all or Flags[e.flag] then
            local best, bd
            for _, o in ipairs(e.scan()) do
                local p = partOf(o)
                if p and p.Parent and (collectSkip[o] or 0) < os.clock() then
                    local d = (p.Position - r.Position).Magnitude
                    if not bd or d < bd then best, bd = o, d end
                end
            end
            if best then
                withLock("collect", function() collectOne(e.label, best) end)
                return
            end
        end
    end
end

runner("collect", function()
    return Flags.collect_all or Flags.col_flower or Flags.col_berry or Flags.col_bone
        or Flags.col_drops or Flags.col_gear or Flags.col_essence or Flags.col_prompt
end, 0.5)

------------------------------------------------------------------
-- INTERFACE NEXUS STORE
------------------------------------------------------------------
local function buildUI()
    local RunS = game:GetService("RunService")
    local T = {
        bg = Color3.fromRGB(13, 14, 24), side = Color3.fromRGB(17, 18, 31), card = Color3.fromRGB(23, 25, 42),
        card2 = Color3.fromRGB(32, 35, 58), line = Color3.fromRGB(46, 50, 78), tx = Color3.fromRGB(236, 238, 252),
        mut = Color3.fromRGB(128, 135, 168), off = Color3.fromRGB(52, 56, 86),
        a1 = Color3.fromRGB(90, 140, 255), a2 = Color3.fromRGB(175, 95, 255),
        good = Color3.fromRGB(85, 210, 135), bad = Color3.fromRGB(240, 100, 90),
    }
    local WHITE = Color3.new(1, 1, 1)
    local ORD = 0

    local function mk(class, props, parent)
        local o = Instance.new(class)
        if o:IsA("GuiObject") then
            o.BorderSizePixel = 0
            ORD += 1
            o.LayoutOrder = ORD
        end
        for k, v in pairs(props) do o[k] = v end
        if parent then o.Parent = parent end
        return o
    end
    local function round(o, r) mk("UICorner", { CornerRadius = r and UDim.new(0, r) or UDim.new(1, 0) }, o) end
    local function grad(o, rot)
        return mk("UIGradient", { Rotation = rot or 0, Color = ColorSequence.new(T.a1, T.a2) }, o)
    end
    local function tw(o, t, props, style, dir)
        local ok, a = pcall(function()
            local x = TweenSvc:Create(o, TweenInfo.new(t, style or Enum.EasingStyle.Quint, dir or Enum.EasingDirection.Out), props)
            x:Play()
            return x
        end)
        return ok and a or nil
    end
    local function lbl(parent, p)
        local o = mk("TextLabel", {
            BackgroundTransparency = 1, Font = Enum.Font.GothamMedium, TextSize = 13, TextColor3 = T.tx,
            TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
        })
        for k, v in pairs(p) do o[k] = v end
        o.Parent = parent
        return o
    end

    -- onde a interface fica; apaga a versão antiga
    local parent = (function()
        local ok, h = pcall(function() return gethui and gethui() end)
        if ok and h then return h end
        if pcall(function() return game:GetService("CoreGui"):GetChildren() end) then return game:GetService("CoreGui") end
        return lp:WaitForChild("PlayerGui")
    end)()
    for _, p in ipairs({ parent, lp:FindFirstChild("PlayerGui") }) do
        for _, n in ipairs({ "NexusStore", "NexusESP" }) do
            local o = p and p:FindFirstChild(n)
            if o then o:Destroy() end
        end
    end
    local gui = Instance.new("ScreenGui")
    gui.Name, gui.ResetOnSpawn, gui.IgnoreGuiInset, gui.DisplayOrder = "NexusStore", false, true, 50
    gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    pcall(function() if syn and syn.protect_gui then syn.protect_gui(gui) end end)
    gui.Parent = parent
    X.espFolder.Parent = parent

    local cam0 = workspace.CurrentCamera
    local vp = cam0 and cam0.ViewportSize or Vector2.new(1280, 720)
    local fitScale = math.clamp(math.min(vp.X / 640, vp.Y / 440), 0.55, 1)

    -- aviso rápido no topo
    local toast = mk("Frame", {
        Size = UDim2.fromOffset(300, 40), AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, -60),
        BackgroundColor3 = T.card, ZIndex = 60,
    }, gui)
    round(toast, 10)
    mk("UIStroke", { Color = T.line }, toast)
    local tbar = mk("Frame", { Size = UDim2.new(0, 4, 1, -14), Position = UDim2.fromOffset(9, 7), BackgroundColor3 = WHITE, ZIndex = 61 }, toast)
    round(tbar, 2) grad(tbar, 90)
    local ttxt = lbl(toast, { Size = UDim2.new(1, -30, 1, 0), Position = UDim2.fromOffset(22, 0), ZIndex = 61 })
    local tok = 0
    local function notify(text)
        if Flags.notoast then return end
        tok += 1
        local my = tok
        ttxt.Text = text
        tw(toast, 0.4, { Position = UDim2.new(0.5, 0, 0, 14) }, Enum.EasingStyle.Back)
        task.delay(2, function()
            if tok == my then tw(toast, 0.3, { Position = UDim2.new(0.5, 0, 0, -60) }) end
        end)
    end

    ------------------------------------------------------------
    -- janela principal
    ------------------------------------------------------------
    local holder = mk("Frame", {
        Size = UDim2.fromOffset(600, 400), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
        BackgroundTransparency = 1, Visible = false,
    }, gui)
    mk("UIScale", { Scale = fitScale }, holder)
    local anim = mk("Frame", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1 }, holder)
    local animScale = mk("UIScale", { Scale = 1 }, anim)
    local shadow = mk("Frame", {
        Size = UDim2.new(1, 26, 1, 26), Position = UDim2.fromOffset(-13, -6), BackgroundColor3 = Color3.new(0, 0, 0),
        BackgroundTransparency = 0.55, ZIndex = 0,
    }, anim)
    round(shadow, 24)
    local win = mk("Frame", { Size = UDim2.fromScale(1, 1), BackgroundColor3 = T.bg, ClipsDescendants = true, Active = true }, anim)
    round(win, 14)
    local wStroke = mk("UIStroke", { Color = WHITE, Thickness = 1.5, Transparency = 0.15 }, win)
    local wGrad = mk("UIGradient", {
        Color = ColorSequence.new({ ColorSequenceKeypoint.new(0, T.a1), ColorSequenceKeypoint.new(0.5, T.line), ColorSequenceKeypoint.new(1, T.a2) }),
    }, wStroke)
    win.MouseEnter:Connect(function() guiHover = true end)
    win.MouseLeave:Connect(function() guiHover = false end)

    -- barra lateral
    local side = mk("Frame", { Size = UDim2.new(0, 156, 1, 0), BackgroundColor3 = T.side }, win)
    mk("Frame", { Size = UDim2.new(0, 1, 1, 0), Position = UDim2.new(1, -1, 0, 0), BackgroundColor3 = T.line }, side)
    local sideHead = mk("Frame", { Size = UDim2.new(1, 0, 0, 62), BackgroundTransparency = 1, Active = true }, side)
    local logo = mk("Frame", { Size = UDim2.fromOffset(38, 38), Position = UDim2.fromOffset(14, 13), BackgroundColor3 = WHITE }, sideHead)
    round(logo, 11)
    local logoGrad = grad(logo, 45)
    local logoScale = mk("UIScale", { Scale = 1 }, logo)
    lbl(logo, { Text = "NS", Size = UDim2.fromScale(1, 1), Font = Enum.Font.GothamBlack, TextSize = 16, TextXAlignment = Enum.TextXAlignment.Center })
    lbl(sideHead, { Text = "NEXUS STORE", Size = UDim2.fromOffset(96, 16), Position = UDim2.fromOffset(58, 15), Font = Enum.Font.GothamBlack, TextSize = 13 })
    lbl(sideHead, { Text = "Blox Fruits", Size = UDim2.fromOffset(96, 14), Position = UDim2.fromOffset(58, 32), Font = Enum.Font.Gotham, TextSize = 11, TextColor3 = T.mut })

    local tabList = mk("ScrollingFrame", {
        Size = UDim2.new(1, -16, 1, -132), Position = UDim2.fromOffset(8, 66), BackgroundTransparency = 1,
        ScrollBarThickness = 0, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
    }, side)
    mk("UIListLayout", { Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder }, tabList)

    local userCard = mk("Frame", { Size = UDim2.new(1, -16, 0, 54), Position = UDim2.new(0, 8, 1, -62), BackgroundColor3 = T.card }, side)
    round(userCard, 10)
    local av = mk("ImageLabel", { Size = UDim2.fromOffset(38, 38), Position = UDim2.fromOffset(8, 8), BackgroundColor3 = T.card2 }, userCard)
    round(av)
    task.spawn(function()
        local ok, img = pcall(function()
            return Players:GetUserThumbnailAsync(lp.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
        end)
        if ok and av.Parent then av.Image = img end
    end)
    lbl(userCard, { Text = lp.DisplayName, Size = UDim2.new(1, -56, 0, 16), Position = UDim2.fromOffset(52, 10), Font = Enum.Font.GothamBold, TextSize = 12 })
    local lvLbl = lbl(userCard, { Text = "", Size = UDim2.new(1, -56, 0, 14), Position = UDim2.fromOffset(52, 28), Font = Enum.Font.Gotham, TextSize = 11, TextColor3 = T.mut })

    -- conteúdo
    local content = mk("Frame", { Size = UDim2.new(1, -156, 1, 0), Position = UDim2.fromOffset(156, 0), BackgroundTransparency = 1 }, win)
    local top = mk("Frame", { Size = UDim2.new(1, 0, 0, 56), BackgroundTransparency = 1, Active = true }, content)
    local pageTitle = lbl(top, { Text = "", Size = UDim2.new(1, -250, 0, 22), Position = UDim2.fromOffset(16, 9), Font = Enum.Font.GothamBold, TextSize = 18 })
    local statusLbl = lbl(top, { Text = "", Size = UDim2.new(1, -250, 0, 14), Position = UDim2.fromOffset(16, 32), Font = Enum.Font.Gotham, TextSize = 11, TextColor3 = T.mut })

    local pill = mk("Frame", { Size = UDim2.fromOffset(124, 32), Position = UDim2.new(1, -206, 0, 12), BackgroundColor3 = T.card }, top)
    round(pill, 9)
    lbl(pill, { Text = "KEY EXPIRA EM", Size = UDim2.new(1, 0, 0, 10), Position = UDim2.fromOffset(0, 4), Font = Enum.Font.GothamBold, TextSize = 8, TextColor3 = T.mut, TextXAlignment = Enum.TextXAlignment.Center })
    local pillVal = lbl(pill, { Text = "--", Size = UDim2.new(1, 0, 0, 14), Position = UDim2.fromOffset(0, 15), Font = Enum.Font.GothamBold, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Center })

    local function topBtn(txt, x, fn)
        local b = mk("TextButton", {
            Size = UDim2.fromOffset(30, 30), Position = UDim2.new(1, x, 0, 13), BackgroundColor3 = T.card,
            Text = txt, Font = Enum.Font.GothamBold, TextSize = 14, TextColor3 = T.mut, AutoButtonColor = false,
        }, top)
        round(b, 9)
        b.MouseEnter:Connect(function() tw(b, 0.15, { BackgroundColor3 = T.card2, TextColor3 = T.tx }) end)
        b.MouseLeave:Connect(function() tw(b, 0.15, { BackgroundColor3 = T.card, TextColor3 = T.mut }) end)
        b.MouseButton1Click:Connect(fn)
    end

    local pagesArea = mk("Frame", { Size = UDim2.new(1, 0, 1, -56), Position = UDim2.fromOffset(0, 56), BackgroundTransparency = 1, ClipsDescendants = true }, content)

    -- abrir/fechar
    local winTok, showWin = 0, nil
    showWin = function(v)
        winTok += 1
        local my = winTok
        if v then
            holder.Visible = true
            animScale.Scale = 0.86
            anim.Position = UDim2.fromOffset(0, 22)
            tw(animScale, 0.5, { Scale = 1 }, Enum.EasingStyle.Back)
            tw(anim, 0.5, { Position = UDim2.fromOffset(0, 0) })
        else
            tw(animScale, 0.2, { Scale = 0.9 }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
            task.delay(0.2, function() if winTok == my then holder.Visible = false end end)
        end
    end
    topBtn("-", -74, function() showWin(false) end)
    topBtn("x", -38, function() showWin(false) end)

    -- arrastar
    local function makeDrag(handle)
        local dragging, s0, o0 = false, nil, nil
        handle.InputBegan:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
                dragging, s0, o0 = true, i.Position, holder.Position
            end
        end)
        track(UIS.InputChanged:Connect(function(i)
            if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
                local d = i.Position - s0
                holder.Position = UDim2.new(o0.X.Scale, o0.X.Offset + d.X, o0.Y.Scale, o0.Y.Offset + d.Y)
            end
        end))
        track(UIS.InputEnded:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then dragging = false end
        end))
    end
    makeDrag(top)
    makeDrag(sideHead)

    -- botão flutuante
    local fab = mk("TextButton", {
        Size = UDim2.fromOffset(50, 50), Position = UDim2.new(1, -68, 0, 74), BackgroundColor3 = T.bg,
        Text = "", AutoButtonColor = false, Visible = false, ZIndex = 40,
    }, gui)
    round(fab)
    local fabStroke = mk("UIStroke", { Thickness = 2.2, Color = WHITE }, fab)
    local fabGrad = grad(fabStroke)
    lbl(fab, { Text = "NS", Size = UDim2.fromScale(1, 1), Font = Enum.Font.GothamBlack, TextSize = 16, TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 41 })
    do
        local down, moved, i0, p0 = false, false, nil, nil
        fab.InputBegan:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
                down, moved, i0, p0 = true, false, i.Position, fab.Position
            end
        end)
        track(UIS.InputChanged:Connect(function(i)
            if down and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
                local d = i.Position - i0
                if d.Magnitude > 6 then moved = true end
                if moved then fab.Position = UDim2.new(p0.X.Scale, p0.X.Offset + d.X, p0.Y.Scale, p0.Y.Offset + d.Y) end
            end
        end))
        track(UIS.InputEnded:Connect(function(i)
            if down and (i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch) then
                down = false
                if not moved then showWin(not holder.Visible) end
            end
        end))
    end
    track(UIS.InputBegan:Connect(function(i, gp)
        if not gp and i.KeyCode == Enum.KeyCode.RightShift and fab.Visible then showWin(not holder.Visible) end
    end))

    ------------------------------------------------------------
    -- abas e widgets
    ------------------------------------------------------------
    local pages, tabs, cur, curName = {}, {}, nil, nil
    local refresh = {}

    local function selectTab(name)
        if curName == name then return end
        curName = name
        for n, t in pairs(tabs) do
            local on = n == name
            tw(t.bg, 0.25, { BackgroundTransparency = on and 0 or 1 })
            tw(t.bar, 0.3, { Size = UDim2.fromOffset(3, on and 18 or 0) })
            tw(t.txt, 0.25, { TextColor3 = on and T.tx or T.mut })
            local pg = pages[n]
            if on then
                pg.Visible = true
                pg.GroupTransparency = 1
                pg.Position = UDim2.fromOffset(0, 16)
                tw(pg, 0.4, { GroupTransparency = 0, Position = UDim2.fromOffset(0, 0) })
            else
                pg.Visible = false
            end
        end
        pageTitle.Text = name
    end

    local function page(name)
        local cg = mk("CanvasGroup", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Visible = false }, pagesArea)
        local sf = mk("ScrollingFrame", {
            Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, ScrollBarThickness = 3, ScrollBarImageColor3 = T.a2,
            CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
        }, cg)
        mk("UIListLayout", { Padding = UDim.new(0, 7), SortOrder = Enum.SortOrder.LayoutOrder }, sf)
        mk("UIPadding", { PaddingLeft = UDim.new(0, 14), PaddingRight = UDim.new(0, 14), PaddingTop = UDim.new(0, 2), PaddingBottom = UDim.new(0, 16) }, sf)
        pages[name] = cg
        local b = mk("TextButton", { Size = UDim2.new(1, 0, 0, 33), BackgroundTransparency = 1, Text = "", AutoButtonColor = false }, tabList)
        local bg = mk("Frame", { Size = UDim2.fromScale(1, 1), BackgroundColor3 = T.card, BackgroundTransparency = 1 }, b)
        round(bg, 9)
        local bar = mk("Frame", { Size = UDim2.fromOffset(3, 0), AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.fromScale(0, 0.5), BackgroundColor3 = WHITE }, b)
        round(bar, 2) grad(bar, 90)
        local txt = lbl(b, { Text = name, Size = UDim2.new(1, -18, 1, 0), Position = UDim2.fromOffset(15, 0), TextColor3 = T.mut })
        tabs[name] = { bg = bg, bar = bar, txt = txt }
        b.MouseButton1Click:Connect(function() selectTab(name) end)
        b.MouseEnter:Connect(function() if curName ~= name then tw(txt, 0.15, { TextColor3 = T.tx }) end end)
        b.MouseLeave:Connect(function() if curName ~= name then tw(txt, 0.15, { TextColor3 = T.mut }) end end)
        cur = sf
        return sf
    end

    local function card(h)
        local c = mk("Frame", { Size = UDim2.new(1, 0, 0, h), BackgroundColor3 = T.card }, cur)
        round(c, 10)
        local st = mk("UIStroke", { Color = T.line, Transparency = 0.6 }, c)
        c.MouseEnter:Connect(function() tw(c, 0.2, { BackgroundColor3 = T.card2 }) tw(st, 0.2, { Transparency = 0.15 }) end)
        c.MouseLeave:Connect(function() tw(c, 0.2, { BackgroundColor3 = T.card }) tw(st, 0.2, { Transparency = 0.6 }) end)
        return c
    end

    local function section(t)
        local f = mk("Frame", { Size = UDim2.new(1, 0, 0, 24), BackgroundTransparency = 1 }, cur)
        local d = mk("Frame", { Size = UDim2.fromOffset(14, 3), Position = UDim2.fromOffset(0, 13), BackgroundColor3 = WHITE }, f)
        round(d, 2) grad(d)
        lbl(f, { Text = t:upper(), Size = UDim2.new(1, -22, 1, 0), Position = UDim2.fromOffset(22, 3), Font = Enum.Font.GothamBold, TextSize = 11, TextColor3 = T.mut })
    end

    local function toggle(t, flag, desc, onSet)
        local c = card(desc and 54 or 42)
        lbl(c, { Text = t, Size = UDim2.new(1, -74, 0, 18), Position = UDim2.fromOffset(14, desc and 9 or 12) })
        if desc then
            lbl(c, { Text = desc, Size = UDim2.new(1, -74, 0, 14), Position = UDim2.fromOffset(14, 29), Font = Enum.Font.Gotham, TextSize = 11, TextColor3 = T.mut })
        end
        local trk = mk("Frame", { Size = UDim2.fromOffset(42, 22), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -14, 0.5, 0), BackgroundColor3 = T.off }, c)
        round(trk)
        local fill = mk("Frame", { Size = UDim2.fromScale(1, 1), BackgroundColor3 = WHITE, BackgroundTransparency = 1 }, trk)
        round(fill) grad(fill)
        local knob = mk("Frame", { Size = UDim2.fromOffset(16, 16), AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 3, 0.5, 0), BackgroundColor3 = WHITE, ZIndex = 3 }, trk)
        round(knob)
        local function paint(instant)
            local on = Flags[flag] == true
            local d = instant == true and 0 or 0.3
            tw(fill, d, { BackgroundTransparency = on and 0 or 1 })
            tw(knob, d, { Position = on and UDim2.new(1, -19, 0.5, 0) or UDim2.new(0, 3, 0.5, 0) }, Enum.EasingStyle.Back)
        end
        paint(true)
        table.insert(refresh, paint)
        local hit = mk("TextButton", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 5 }, c)
        hit.MouseButton1Click:Connect(function()
            setFlag(flag, not Flags[flag])
            paint()
            notify(t .. (Flags[flag] and ": ligado" or ": desligado"))
            if onSet then task.spawn(onSet, Flags[flag]) end
        end)
    end

    local function slider(t, key, lo, hi, step, suffix, onChange)
        step = step or 1
        local pg = cur
        local c = card(58)
        lbl(c, { Text = t, Size = UDim2.new(1, -96, 0, 18), Position = UDim2.fromOffset(14, 9) })
        local val = lbl(c, { Size = UDim2.fromOffset(84, 18), Position = UDim2.new(1, -98, 0, 9), TextXAlignment = Enum.TextXAlignment.Right, Font = Enum.Font.GothamBold, TextColor3 = T.a1 })
        local bar = mk("Frame", { Size = UDim2.new(1, -28, 0, 6), Position = UDim2.fromOffset(14, 38), BackgroundColor3 = T.off }, c)
        round(bar)
        local fill = mk("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = WHITE }, bar)
        round(fill) grad(fill)
        local knob = mk("Frame", { Size = UDim2.fromOffset(14, 14), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0, 0.5), BackgroundColor3 = WHITE, ZIndex = 3 }, bar)
        round(knob)
        local function show()
            local v = CFG[key]
            local rel = math.clamp((v - lo) / (hi - lo), 0, 1)
            fill.Size = UDim2.fromScale(rel, 1)
            knob.Position = UDim2.fromScale(rel, 0.5)
            val.Text = string.format("%g", v) .. (suffix or "")
        end
        show()
        table.insert(refresh, show)
        local dragging = false
        local function setX(x)
            local rel = math.clamp((x - bar.AbsolutePosition.X) / math.max(bar.AbsoluteSize.X, 1), 0, 1)
            CFG[key] = math.clamp(lo + math.floor((hi - lo) * rel / step + 0.5) * step, lo, hi)
            show()
            if onChange then onChange(CFG[key]) end
        end
        local hit = mk("TextButton", { Size = UDim2.new(1, -16, 0, 28), Position = UDim2.fromOffset(8, 27), BackgroundTransparency = 1, Text = "", ZIndex = 5 }, c)
        hit.InputBegan:Connect(function(i)
            if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
                dragging = true
                pg.ScrollingEnabled = false
                tw(knob, 0.15, { Size = UDim2.fromOffset(19, 19) })
                setX(i.Position.X)
            end
        end)
        track(UIS.InputChanged:Connect(function(i)
            if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then setX(i.Position.X) end
        end))
        track(UIS.InputEnded:Connect(function(i)
            if dragging and (i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch) then
                dragging = false
                pg.ScrollingEnabled = true
                tw(knob, 0.2, { Size = UDim2.fromOffset(14, 14) })
                saveFlags()
            end
        end))
    end

    -- botão (primary = colorido). opt.parent/size/pos permitem usar dentro de uma linha dupla
    local function button(t, fn, primary, opt)
        opt = opt or {}
        local c = mk("TextButton", {
            Size = opt.size or UDim2.new(1, 0, 0, 40), Position = opt.pos or UDim2.new(),
            BackgroundColor3 = primary and WHITE or T.card, Text = "", AutoButtonColor = false,
        }, opt.parent or cur)
        round(c, 10)
        local st
        if primary then grad(c, 15) else st = mk("UIStroke", { Color = T.line, Transparency = 0.6 }, c) end
        lbl(c, { Text = t, Size = UDim2.new(1, -36, 1, 0), Position = UDim2.fromOffset(14, 0), Font = Enum.Font.GothamBold, TextColor3 = primary and WHITE or T.tx, ZIndex = 3 })
        lbl(c, { Text = ">", Size = UDim2.new(0, 20, 1, 0), Position = UDim2.new(1, -28, 0, 0), Font = Enum.Font.GothamBold, TextColor3 = primary and WHITE or T.mut, TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 3 })
        local sc = mk("UIScale", { Scale = 1 }, c)
        c.MouseEnter:Connect(function() if not primary then tw(c, 0.2, { BackgroundColor3 = T.card2 }) end end)
        c.MouseLeave:Connect(function()
            if not primary then tw(c, 0.2, { BackgroundColor3 = T.card }) end
            tw(sc, 0.15, { Scale = 1 })
        end)
        c.MouseButton1Down:Connect(function() tw(sc, 0.1, { Scale = 0.97 }) end)
        c.MouseButton1Up:Connect(function() tw(sc, 0.25, { Scale = 1 }, Enum.EasingStyle.Back) end)
        c.MouseButton1Click:Connect(function()
            task.spawn(function()
                local ok, e = pcall(fn)
                if not ok then notify("Erro: " .. tostring(e):sub(1, 50)) end
            end)
        end)
        return c
    end

    local function pair(ta, fa, tb, fb)
        local r = mk("Frame", { Size = UDim2.new(1, 0, 0, 40), BackgroundTransparency = 1 }, cur)
        button(ta, fa, false, { parent = r, size = UDim2.new(0.5, -3, 1, 0), pos = UDim2.new(0, 0, 0, 0) })
        button(tb, fb, false, { parent = r, size = UDim2.new(0.5, -3, 1, 0), pos = UDim2.new(0.5, 3, 0, 0) })
    end

    local function dropdown(t, getOptions, key, onSet)
        local c = card(42)
        c.ClipsDescendants = true
        lbl(c, { Text = t, Size = UDim2.new(0.5, -14, 0, 42), Position = UDim2.fromOffset(14, 0) })
        local curL = lbl(c, { Text = tostring(CFG[key]), Size = UDim2.new(0.5, -42, 0, 42), Position = UDim2.fromScale(0.5, 0), TextXAlignment = Enum.TextXAlignment.Right, Font = Enum.Font.GothamBold, TextColor3 = T.a1 })
        local arrow = lbl(c, { Text = "v", Size = UDim2.fromOffset(20, 42), Position = UDim2.new(1, -30, 0, 0), Font = Enum.Font.GothamBold, TextColor3 = T.mut, TextXAlignment = Enum.TextXAlignment.Center })
        local list = mk("ScrollingFrame", {
            Size = UDim2.new(1, -16, 0, 0), Position = UDim2.fromOffset(8, 46), BackgroundTransparency = 1,
            ScrollBarThickness = 2, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
        }, c)
        mk("UIListLayout", { Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder }, list)
        local open = false
        local function close()
            open = false
            tw(c, 0.25, { Size = UDim2.new(1, 0, 0, 42) })
            tw(arrow, 0.25, { Rotation = 0 })
        end
        local function build()
            for _, ch in ipairs(list:GetChildren()) do if ch:IsA("TextButton") then ch:Destroy() end end
            local opts = type(getOptions) == "function" and getOptions() or getOptions
            for _, o in ipairs(opts) do
                local sel = o == CFG[key]
                local b = mk("TextButton", {
                    Size = UDim2.new(1, -4, 0, 26), BackgroundColor3 = sel and T.card2 or T.bg, Text = "  " .. o,
                    Font = Enum.Font.GothamMedium, TextSize = 12, TextColor3 = sel and T.a1 or T.tx,
                    TextXAlignment = Enum.TextXAlignment.Left, AutoButtonColor = false,
                }, list)
                round(b, 6)
                b.MouseButton1Click:Connect(function()
                    CFG[key] = o
                    saveFlags()
                    curL.Text = o
                    close()
                    notify(t .. ": " .. o)
                    if onSet then task.spawn(onSet, o) end
                end)
            end
            return #opts
        end
        local hit = mk("TextButton", { Size = UDim2.new(1, 0, 0, 42), BackgroundTransparency = 1, Text = "", ZIndex = 5 }, c)
        hit.MouseButton1Click:Connect(function()
            if open then close() return end
            open = true
            local n = build()
            local h = math.min(n, 6) * 29
            list.Size = UDim2.new(1, -16, 0, h)
            tw(c, 0.3, { Size = UDim2.new(1, 0, 0, 52 + h) })
            tw(arrow, 0.3, { Rotation = 180 })
        end)
        table.insert(refresh, function() curL.Text = tostring(CFG[key]) end)
    end

    local function input(t, placeholder, get, set)
        local c = card(42)
        lbl(c, { Text = t, Size = UDim2.new(1, -150, 1, 0), Position = UDim2.fromOffset(14, 0) })
        local b = mk("TextBox", {
            Size = UDim2.fromOffset(124, 28), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0),
            BackgroundColor3 = T.bg, Text = tostring(get()), PlaceholderText = placeholder, PlaceholderColor3 = T.mut,
            TextColor3 = T.tx, Font = Enum.Font.GothamMedium, TextSize = 12, ClearTextOnFocus = false, ZIndex = 6,
        }, c)
        round(b, 7)
        local st = mk("UIStroke", { Color = T.line }, b)
        b.Focused:Connect(function() tw(st, 0.2, { Color = T.a1 }) end)
        b.FocusLost:Connect(function()
            tw(st, 0.2, { Color = T.line })
            set(b.Text)
            b.Text = tostring(get())
        end)
        table.insert(refresh, function() if not b:IsFocused() then b.Text = tostring(get()) end end)
        return b
    end

    local function infoCard(h)
        local c = card(h)
        return lbl(c, {
            Size = UDim2.new(1, -28, 1, -16), Position = UDim2.fromOffset(14, 8), TextWrapped = true,
            TextYAlignment = Enum.TextYAlignment.Top, TextTruncate = Enum.TextTruncate.None,
            Font = Enum.Font.Gotham, TextSize = 12,
        })
    end

    ------------------------------------------------------------
    -- parar tudo / descarregar
    ------------------------------------------------------------
    local stopAll, unload
    stopAll = function()
        for k, v in pairs(Flags) do if v == true then Flags[k] = false end end
        saveFlags()
        cancelTween() hold(false)
        local h = hum()
        if h then h.WalkSpeed, h.JumpPower = 16, 50 end
        X.setWhite(false)
        for _, f in ipairs(refresh) do pcall(f) end
        say("Tudo parado")
        notify("Tudo parado")
    end
    unload = function()
        if genv.NexusStoreSession == SESSION then genv.NexusStoreSession = nil end
        for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
        table.clear(conns)
        cancelTween()
        pcall(hold, false)
        pcall(function() local r = root() local f = r and r:FindFirstChild("NexusFly") if f then f:Destroy() end end)
        X.setWhite(false)
        pcall(function() X.espFolder:Destroy() end)
        pcall(function() gui:Destroy() end)
        pcall(function() local bl = Lighting:FindFirstChild("NexusLoginBlur") if bl then bl:Destroy() end end)
    end
    genv.NexusStoreUnload = unload

    ------------------------------------------------------------
    -- PÁGINAS
    ------------------------------------------------------------
    local infoL, homeSub, ptInfo, ptLabels, srvInfo

    page("Início")
    do
        local c = card(88)
        local big = mk("ImageLabel", { Size = UDim2.fromOffset(62, 62), Position = UDim2.fromOffset(14, 13), BackgroundColor3 = T.card2 }, c)
        round(big)
        local ringS = mk("UIStroke", { Thickness = 2.5, Color = WHITE }, big)
        X.ringGrad = grad(ringS)
        task.spawn(function()
            local ok, img = pcall(function()
                return Players:GetUserThumbnailAsync(lp.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
            end)
            if ok and big.Parent then big.Image = img end
        end)
        lbl(c, { Text = "Olá, " .. lp.DisplayName, Size = UDim2.new(1, -104, 0, 22), Position = UDim2.fromOffset(90, 16), Font = Enum.Font.GothamBold, TextSize = 16 })
        homeSub = lbl(c, { Text = "", Size = UDim2.new(1, -104, 0, 34), Position = UDim2.fromOffset(90, 40), Font = Enum.Font.Gotham, TextSize = 12, TextColor3 = T.mut, TextWrapped = true, TextYAlignment = Enum.TextYAlignment.Top, TextTruncate = Enum.TextTruncate.None })
    end
    section("Resumo")
    infoL = infoCard(150)
    section("Controle")
    button("Parar tudo", stopAll, true)
    button("Trocar key", function() clearKey() if onKeyLost then onKeyLost() end end)
    button("Descarregar script", unload)

    page("Farm")
    section("Nível")
    toggle("Auto Farm Level", "farm", "Pega a quest certa do seu nível e farma")
    toggle("Trocar de Sea sozinho", "autosea", "Sea 2 no nível 700 e Sea 3 no 1500")
    section("Sem quest")
    toggle("Farm do mais próximo", "farm_near", "Ataca qualquer inimigo perto de você")
    slider("Alcance da busca", "NearRange", 50, 1500, 50, " st")
    section("Maestria")
    toggle("Mastery + Godhuman", "mastery", "Upa cada estilo e compra o próximo")
    section("Ataque")
    toggle("Auto Attack (NPCs perto)", "autoattack", "Bate sem mover você")
    toggle("Haki Buso automático", "autobuso", "Liga o Buso sempre que cair")
    dropdown("Arma", { "Melee", "Sword", "Blox Fruit", "Gun" }, "Weapon", function() equip(nil) end)
    dropdown("Modo de ataque", { "Tudo", "Remote", "Tool", "Clique" }, "AttackMode")
    slider("Distância acima do NPC", "Hover", 0, 30, 1, " st")
    slider("Alcance do ataque", "AttackRange", 10, 120, 5, " st")
    slider("Velocidade do deslocamento", "TweenSpeed", 100, 400, 10, "")

    page("Boss")
    section("Auto Boss")
    dropdown("Boss", function() return X.BOSSES[SEA] or {} end, "Boss")
    toggle("Auto Farm Boss", "farm_boss", "Vai até o boss escolhido e ataca")
    section("Caçar trocando de server")
    toggle("rip_indra", "hop_indra")
    toggle("Katakuri V2 (Dough King)", "hop_katv2")
    toggle("Katakuri V1 (Cake Prince)", "hop_katv1")
    toggle("Barba Negra (Darkbeard)", "hop_darkbeard")
    toggle("3 Espadas Lendárias", "hop_swords")
    toggle("Lua cheia", "hop_fullmoon")
    button("Trocar de server agora", hop)

    page("Pontos")
    ptInfo = infoCard(40)
    ptLabels = {}
    for _, st in ipairs(STATS) do
        local c = card(46)
        ptLabels[st.key] = lbl(c, { Text = st.label, Size = UDim2.new(1, -210, 1, 0), Position = UDim2.fromOffset(14, 0) })
        local tb = mk("TextBox", {
            Size = UDim2.fromOffset(70, 28), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -96, 0.5, 0),
            BackgroundColor3 = T.bg, Text = tostring(CFG.Points[st.key] or 0), PlaceholderText = "0-3000", PlaceholderColor3 = T.mut,
            TextColor3 = T.tx, Font = Enum.Font.GothamMedium, TextSize = 12, ClearTextOnFocus = false, ZIndex = 6,
        }, c)
        round(tb, 7)
        local sk = mk("UIStroke", { Color = T.line }, tb)
        tb.Focused:Connect(function() tw(sk, 0.2, { Color = T.a1 }) end)
        tb.FocusLost:Connect(function()
            tw(sk, 0.2, { Color = T.line })
            local n = tonumber(tb.Text)
            if n then CFG.Points[st.key] = math.clamp(math.floor(n), 0, 3000) saveFlags() end
            tb.Text = tostring(CFG.Points[st.key])
        end)
        table.insert(refresh, function() if not tb:IsFocused() then tb.Text = tostring(CFG.Points[st.key]) end end)
        local add = mk("TextButton", {
            Size = UDim2.fromOffset(76, 28), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0),
            BackgroundColor3 = WHITE, Text = "Colocar", Font = Enum.Font.GothamBold, TextSize = 12, TextColor3 = WHITE,
            AutoButtonColor = false, ZIndex = 6,
        }, c)
        round(add, 7) grad(add, 15)
        add.MouseButton1Click:Connect(function()
            task.spawn(function()
                local goal = CFG.Points[st.key] or 0
                local lv = statLevel(st.key)
                local n = math.min(lv and (goal - lv) or goal, freePoints())
                if n > 0 and addPoints(st.key, n) then notify(("%s: +%d pontos"):format(st.label, n))
                else notify(st.label .. ": nada a colocar") end
            end)
        end)
    end
    button("Colocar em todos (até a meta)", function()
        local used = applyPoints()
        notify(used > 0 and ("+%d pontos distribuídos"):format(used) or "Sem pontos livres ou metas atingidas")
    end, true)
    toggle("Auto pontos ao upar", "autopoints", "Distribui os pontos novos até a meta")

    page("Sea")
    section("Navegação")
    toggle("Navegar (compra/usa barco)", "sail", "Só funciona no Sea 3")
    toggle("Achar Ilha Kitsune", "isl_kitsune")
    toggle("Achar Ilha Pré-Histórica", "isl_prehistoric")
    toggle("Achar Ilha da Miragem", "isl_mirage")
    section("Sea Beasts")
    toggle("Caçar Sea Beasts", "beast_hunt")
    toggle("Caçar Terrorshark", "beast_shark")
    toggle("Caçar Leviathan", "beast_levi")

    page("Raça")
    section("Upgrades")
    toggle("Comprar Raça V2/V3", "race_upg")
    toggle("Raça V4", "race_v4", "Troca de server até a lua cheia e avança")
    button("Trocar de raça (reroll)", function() invoke(R.RaceReroll) end)
    button("Treinar V4 (trial)", function() invoke(R.V4Begin) invoke(R.V4Continue) end)

    page("Itens")
    section("Coleta")
    toggle("Auto Coleta (tudo)", "collect_all", "Frutas, baús, flores, berries, ossos e drops")
    toggle("Flores", "col_flower", "Sea 2")
    toggle("Berries", "col_berry")
    toggle("Ossos", "col_bone")
    toggle("Drops soltos", "col_drops", "Itens no chão que não são fruta")
    toggle("Engrenagens (Mirage)", "col_gear")
    toggle("Hallow Essence", "col_essence")
    toggle("Itens interativos", "col_prompt", "Tudo que tem botão de pegar")
    toggle("Frutas no chão", "fruits", "Pega e guarda sozinho")
    toggle("Auto Baús", "chest", "Vai de baú em baú")
    toggle("Fruta aleatória", "randfruit", "Compra 1 fruta aleatória por minuto")
    section("Haki")
    button("Haki V1 (Buso + Geppo)", function() invoke(R.Buso) invoke(R.Geppo) end)
    button("Haki V2 (Observation)", function() invoke(R.KenStart) invoke(R.KenBuy) end)
    section("Quests de item")
    toggle("CDK: caminho Good", "cdk_good")
    toggle("CDK: caminho Evil", "cdk_evil")
    toggle("Skull Guitar", "skull")
    toggle("Sanguine Art", "sanguine")
    toggle("TTK (craft)", "ttk")
    section("Códigos")
    do
        local code = ""
        input("Código", "cole aqui", function() return code end, function(v) code = v end)
        button("Resgatar código", function()
            local ok, res = X.redeem(code)
            notify(ok and ("Resposta: " .. res:sub(1, 40)) or res)
        end)
    end

    page("Teleporte")
    section("Seas")
    button("Ir para o Sea 1", function() invoke({ "TravelMain" }) end)
    button("Ir para o Sea 2", function() invoke({ "TravelDressrosa" }) end)
    button("Ir para o Sea 3", function() invoke({ "TravelZou" }) end)
    section("Modo")
    toggle("Teleporte direto", "tpdirect", "Pula direto no local, sem deslizar")
    section("Locais deste Sea")
    local locBox
    -- teleporte direto em saltos de 150 studs: um salto único e longo é revertido pelo servidor (volta pro lugar)
    local function stepTp(dest)
        cancelTween()
        hold(true)
        local STEP = 150
        while running() do
            local r = root()
            if not r then break end
            local diff = dest.Position - r.Position
            if diff.Magnitude <= STEP then r.CFrame = dest break end
            r.CFrame = r.CFrame + diff.Unit * STEP
            task.wait(0.06)
        end
        task.wait(0.4)
        hold(false)
        local r2 = root()
        return r2 ~= nil and (r2.Position - dest.Position).Magnitude < 40
    end
    local function refreshMap()
        if not locBox then return end
        for _, ch in ipairs(locBox:GetChildren()) do if ch:IsA("GuiObject") then ch:Destroy() end end
        local wo = workspace:FindFirstChild("_WorldOrigin")
        local f = wo and wo:FindFirstChild("Locations")
        local r, list = root(), {}
        if f then
            for _, c in ipairs(f:GetChildren()) do
                local cf
                if c:IsA("BasePart") then cf = c.CFrame else
                    local ok, p = pcall(function() return c:GetPivot() end)
                    cf = ok and p or nil
                end
                if cf then table.insert(list, { n = c.Name, cf = cf, d = r and (r.Position - cf.Position).Magnitude or 0 }) end
            end
        end
        table.sort(list, function(a, b) return a.d < b.d end)
        local prev = cur
        cur = locBox
        for _, e in ipairs(list) do
            button(("%s  (%d st)"):format(e.n, math.floor(e.d)), function()
                -- as tarefas de farm/coleta puxavam você de volta pro lugar antigo: pausa elas antes de ir
                for _, k in ipairs({ "farm", "farm_near", "farm_boss", "chest", "fruits", "sail", "beast_hunt",
                    "beast_shark", "beast_levi", "collect_all", "col_flower", "col_berry", "col_bone", "col_drops",
                    "col_gear", "col_essence", "col_prompt", "hop_indra", "hop_katv2", "hop_katv1", "hop_darkbeard",
                    "hop_swords", "hop_fullmoon", "race_v4" }) do
                    Flags[k] = false
                end
                saveFlags()
                for _, f in ipairs(refresh) do pcall(f) end
                local waited = 0
                while Lock and waited < 8 do task.wait(0.25) waited += 0.25 end -- espera a tarefa atual soltar
                if Lock then notify("Outra tarefa está em uso, tente de novo") return end
                withLock("map", function()
                    local dest = e.cf + Vector3.new(0, 40, 0)
                    if Flags.tpdirect then
                        say("Teleportando para " .. e.n)
                        if stepTp(dest) then notify("Chegou em " .. e.n)
                        else notify("O servidor puxou de volta. Desligue o teleporte direto") end
                    else
                        tpTo(dest)
                    end
                end)
            end)
        end
        cur = prev
        if #list == 0 then notify("Nenhum local encontrado neste Sea") end
    end
    button("Atualizar lista de locais", refreshMap, true)
    locBox = mk("Frame", { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1 }, cur)
    mk("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, locBox)
    task.delay(3, function() if running() then pcall(refreshMap) end end)

    page("Visual")
    section("ESP")
    toggle("ESP de frutas", "esp_fruit", "Mostra frutas soltas no mapa")
    toggle("ESP de baús", "esp_chest")
    toggle("ESP de jogadores", "esp_player", "Nome, distância e vida")
    section("Desempenho")
    toggle("Tela branca (economiza GPU)", "whitescreen", "Desliga o 3D; ótimo pra farmar parado", X.setWhite)
    button("Otimizar gráficos (FPS)", function() X.fpsBoost() notify("Otimizando gráficos...") end)

    page("Jogador")
    section("Movimento")
    toggle("Velocidade", "speed", nil, function(v) if not v then local h = hum() if h then h.WalkSpeed = 16 end end end)
    slider("Valor da velocidade", "WalkSpeed", 16, 300, 2, "")
    toggle("Pulo alto", "jump", nil, function(v) if not v then local h = hum() if h then h.JumpPower = 50 end end end)
    slider("Valor do pulo", "JumpPower", 50, 400, 5, "")
    toggle("Pulo infinito", "infjump")
    toggle("Atravessar paredes", "noclip")
    toggle("Voar", "fly", "WASD, Espaço sobe e Ctrl desce")
    slider("Velocidade do voo", "FlySpeed", 20, 300, 5, "")

    page("Server")
    section("Informações")
    srvInfo = infoCard(92)
    section("Auto Server Hop")
    toggle("Auto Server Hop", "autohop", "Troca de server sozinho no tempo escolhido")
    slider("Trocar a cada", "HopMinutes", 1, 60, 1, " min")
    section("Ações")
    button("Trocar de server (pouca gente)", hop, true)
    button("Entrar de novo neste server", X.rejoin)
    button("Copiar ID do server", function()
        if setclipboard then setclipboard(game.JobId) notify("ID copiado") else notify("Seu executor não copia texto") end
    end)

    page("Config")
    section("Painel")
    toggle("Esconder avisos", "notoast")
    button("Salvar configuração", function() saveFlags() notify("Configuração salva") end, true)
    section("Atalhos")
    do
        local c = card(58)
        lbl(c, { Text = "RightShift abre e fecha o painel.\nO botão NS na tela também (dá pra arrastar).", Size = UDim2.new(1, -28, 1, -12), Position = UDim2.fromOffset(14, 6), TextWrapped = true, TextYAlignment = Enum.TextYAlignment.Top, TextTruncate = Enum.TextTruncate.None, Font = Enum.Font.Gotham, TextSize = 12, TextColor3 = T.mut })
    end

    ------------------------------------------------------------
    -- atualização ao vivo
    ------------------------------------------------------------
    local function fmtKey(left)
        local t = math.floor(left)
        return ("%dd %02dh %02dm %02ds"):format(t // 86400, t % 86400 // 3600, t % 3600 // 60, t % 60)
    end
    task.spawn(function()
        while running() do
            pcall(function()
                statusLbl.Text = Status .. (Lock and ("  ·  " .. Lock) or "")
                statusLbl.TextColor3 = StatusErr and T.bad or T.mut
                local left = keyLeft()
                if not keyData then pillVal.Text, pillVal.TextColor3 = "sem key", T.bad
                elseif not left then pillVal.Text, pillVal.TextColor3 = "sem limite", T.tx
                elseif left <= 0 then pillVal.Text, pillVal.TextColor3 = "expirada", T.bad
                else
                    pillVal.Text = fmtKey(left)
                    pillVal.TextColor3 = left < 600 and T.bad or (left < 3600 and Color3.fromRGB(235, 175, 60) or T.tx)
                end
                if holder.Visible then
                    infoL.Text = infoText()
                    local d = lp:FindFirstChild("Data")
                    lvLbl.Text = "Nível " .. tostring(level()) .. "  ·  Sea " .. SEA
                    homeSub.Text = ("Sea %d  ·  %s\nExecutor: %s"):format(SEA, UIS.TouchEnabled and "celular" or "PC", tostring(EXECUTOR))
                    ptInfo.Text = ("Pontos livres: %d\nDigite a meta de cada status (0 a 3000) e toque em Colocar."):format(freePoints())
                    for key, l in pairs(ptLabels) do
                        local lv = statLevel(key)
                        local name = key
                        for _, st in ipairs(STATS) do if st.key == key then name = st.label end end
                        l.Text = name .. ": " .. (lv and tostring(lv) or "?")
                    end
                    srvInfo.Text = ("Jogadores: %d / %d\nPlaceId: %d\nJobId: %s\nAuto hop: %s"):format(#Players:GetPlayers(), Players.MaxPlayers, game.PlaceId, game.JobId:sub(1, 24), Flags.autohop and fmt(math.max(0, hopLeft())) or "desligado")
                end
            end)
            task.wait(0.5)
        end
    end)
    track(RunS.Heartbeat:Connect(function()
        local t = os.clock()
        wGrad.Rotation = (t * 40) % 360
        fabGrad.Rotation = (t * 90) % 360
        logoGrad.Rotation = 45 + math.sin(t * 1.5) * 25
        logoScale.Scale = 1.03 + math.sin(t * 2.4) * 0.04
        if X.ringGrad then X.ringGrad.Rotation = (t * 120) % 360 end
    end))

    selectTab("Início")

    ------------------------------------------------------------
    -- TELA DE LOGIN (NEXUS STORE)
    ------------------------------------------------------------
    local dim = mk("Frame", {
        Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0), BackgroundTransparency = 1,
        Active = true, ClipsDescendants = true, ZIndex = 80, Visible = false,
    }, gui)
    local fit = mk("UIScale", { Scale = math.clamp(math.min(vp.X / 400, vp.Y / 340), 0.6, 1) }, dim)
    local particles = {}
    for i = 1, 20 do
        local size, x, y = math.random(4, 11), math.random(), math.random()
        local pf = mk("Frame", {
            Size = UDim2.fromOffset(size, size), Position = UDim2.new(x, 0, y, 0), BackgroundColor3 = (i % 2 == 0) and T.a1 or T.a2,
            BackgroundTransparency = 0.78 + math.random() * 0.14, ZIndex = 80,
        }, dim)
        round(pf)
        table.insert(particles, { f = pf, x = x, y = y, speed = 0.07 + math.random() * 0.09 })
    end
    local lcard = mk("Frame", {
        Size = UDim2.fromOffset(350, 292), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
        BackgroundColor3 = T.card, ClipsDescendants = true, ZIndex = 81,
    }, dim)
    round(lcard, 18)
    local lScale = mk("UIScale", { Scale = 0.85 }, lcard)
    local lStroke = mk("UIStroke", { Color = WHITE, Thickness = 2 }, lcard)
    local lStrokeGrad = grad(lStroke)
    local lbar = mk("Frame", { Size = UDim2.new(1, 0, 0, 4), BackgroundColor3 = WHITE, ZIndex = 82 }, lcard)
    local lbarGrad = grad(lbar)
    local llogo = mk("Frame", { Size = UDim2.fromOffset(48, 48), Position = UDim2.fromOffset(24, 28), BackgroundColor3 = WHITE, ZIndex = 82 }, lcard)
    round(llogo, 13) grad(llogo, 45)
    local llScale = mk("UIScale", { Scale = 1 }, llogo)
    lbl(llogo, { Text = "NS", Size = UDim2.fromScale(1, 1), Font = Enum.Font.GothamBlack, TextSize = 21, TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 83 })
    lbl(lcard, { Text = "NEXUS STORE", Size = UDim2.fromOffset(240, 26), Position = UDim2.fromOffset(84, 26), Font = Enum.Font.GothamBlack, TextSize = 21, ZIndex = 82 })
    lbl(lcard, { Text = "Blox Fruits  \194\183  acesso por key", Size = UDim2.fromOffset(230, 18), Position = UDim2.fromOffset(84, 53), Font = Enum.Font.Gotham, TextSize = 12, TextColor3 = T.mut, ZIndex = 82 })
    local lclose = mk("TextButton", { Size = UDim2.fromOffset(28, 28), Position = UDim2.new(1, -42, 0, 18), BackgroundTransparency = 1, Text = "x", Font = Enum.Font.GothamBold, TextSize = 16, TextColor3 = T.mut, ZIndex = 82 }, lcard)
    lbl(lcard, { Text = "SUA KEY", Size = UDim2.fromOffset(200, 14), Position = UDim2.fromOffset(24, 100), Font = Enum.Font.GothamBold, TextSize = 11, TextColor3 = T.mut, ZIndex = 82 })
    local lfield = mk("Frame", { Size = UDim2.fromOffset(302, 46), Position = UDim2.fromOffset(24, 120), BackgroundColor3 = T.bg, ZIndex = 82 }, lcard)
    round(lfield, 11)
    local lfStroke = mk("UIStroke", { Color = T.line, Thickness = 1 }, lfield)
    local lbox = mk("TextBox", {
        Size = UDim2.new(1, -24, 1, 0), Position = UDim2.fromOffset(12, 0), BackgroundTransparency = 1, Text = "",
        PlaceholderText = "XXXX-XXXX-XXXX-XXXX", PlaceholderColor3 = T.mut, TextColor3 = T.tx, Font = Enum.Font.Code,
        TextSize = 15, ClearTextOnFocus = false, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 83,
    }, lfield)
    local lbtn = mk("TextButton", { Size = UDim2.fromOffset(302, 48), Position = UDim2.fromOffset(24, 180), BackgroundColor3 = WHITE, Text = "", AutoButtonColor = false, ZIndex = 82 }, lcard)
    round(lbtn, 11)
    local lbtnGrad = grad(lbtn, 20)
    local lbtnScale = mk("UIScale", { Scale = 1 }, lbtn)
    local lbtnText = lbl(lbtn, { Text = "Entrar", Size = UDim2.fromScale(1, 1), Font = Enum.Font.GothamBold, TextSize = 15, TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 83 })
    local lstatus = lbl(lcard, { Text = "", Size = UDim2.fromOffset(302, 34), Position = UDim2.fromOffset(24, 238), Font = Enum.Font.Gotham, TextSize = 12, TextColor3 = T.mut, TextWrapped = true, TextYAlignment = Enum.TextYAlignment.Top, TextTruncate = Enum.TextTruncate.None, ZIndex = 82 })
    local lfoot = lbl(lcard, { Text = "A key fica ligada ao seu dispositivo", Size = UDim2.fromOffset(200, 14), Position = UDim2.fromOffset(24, 272), Font = Enum.Font.Gotham, TextSize = 11, TextColor3 = Color3.fromRGB(88, 96, 124), ZIndex = 82 })
    lbl(lcard, { Text = "NEXUS STORE", Size = UDim2.fromOffset(90, 14), Position = UDim2.fromOffset(236, 272), Font = Enum.Font.GothamBold, TextSize = 10, TextColor3 = T.a1, TextXAlignment = Enum.TextXAlignment.Right, ZIndex = 82 })

    local blur, busy, lclock, lanim = nil, false, 0, nil
    local function sayLogin(text, color)
        lstatus.Text, lstatus.TextColor3 = text, color or T.mut
        local long = #text > 58
        lstatus.Size = UDim2.fromOffset(302, long and 52 or 34)
        lfoot.Visible = not long
    end
    local function flash(color, secs)
        lStrokeGrad.Enabled = false
        lStroke.Color = color
        task.delay(secs or 0.7, function() lStroke.Color = WHITE lStrokeGrad.Enabled = true end)
    end
    local function shake()
        task.spawn(function()
            for _, dx in ipairs({ -10, 10, -7, 7, -4, 0 }) do
                local t = tw(lcard, 0.045, { Position = UDim2.new(0.5, dx, 0.5, 0) })
                if t then t.Completed:Wait() else task.wait(0.045) end
            end
        end)
    end
    local function startAnim()
        if lanim then return end
        lanim = track(RunS.RenderStepped:Connect(function(dt)
            lclock += dt
            lStrokeGrad.Rotation = (lclock * 90) % 360
            lbarGrad.Offset = Vector2.new(math.sin(lclock * 2.2) * 0.5, 0)
            llScale.Scale = 1.045 + math.sin(lclock * 2.4) * 0.045
            for _, p in ipairs(particles) do
                p.y -= p.speed * dt
                if p.y < -0.1 then p.y = 1.1 end
                p.f.Position = UDim2.new(p.x, 0, p.y, 0)
            end
            if busy then lbtnGrad.Rotation = (lclock * 420) % 360 end
        end))
    end
    local function stopAnim() if lanim then lanim:Disconnect() lanim = nil end end

    local function setLocked(locked)
        fab.Visible = not locked
        if locked then
            if holder.Visible then showWin(false) end
            dim.Visible = true
            dim.BackgroundTransparency = 1
            lScale.Scale = 0.85
            if not blur then
                pcall(function()
                    blur = Instance.new("BlurEffect")
                    blur.Name, blur.Size = "NexusLoginBlur", 0
                    blur.Parent = Lighting
                end)
            end
            tw(dim, 0.4, { BackgroundTransparency = 0.45 })
            if blur then tw(blur, 0.4, { Size = 14 }) end
            tw(lScale, 0.5, { Scale = 1 }, Enum.EasingStyle.Back)
            startAnim()
            pcall(function() if keyData and keyData.key then lbox.Text = keyData.key end end)
        else
            stopAnim()
            tw(lScale, 0.22, { Scale = 0.88 }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
            tw(dim, 0.25, { BackgroundTransparency = 1 })
            if blur then tw(blur, 0.25, { Size = 0 }) end
            task.delay(0.3, function()
                if Unlocked then dim.Visible = false end
                if blur then pcall(function() blur:Destroy() end) blur = nil end
            end)
            X.setWhite(Flags.whitescreen == true)
            showWin(true)
        end
    end
    onKeyLost = function()
        stopAll()
        setLocked(true)
        sayLogin("Sua key expirou ou foi removida. Digite uma key válida.", T.bad)
        flash(T.bad)
    end

    lbox.Focused:Connect(function() tw(lfStroke, 0.15, { Color = T.a1, Thickness = 2 }) end)
    lbox.FocusLost:Connect(function() tw(lfStroke, 0.15, { Color = T.line, Thickness = 1 }) end)
    lbtn.MouseEnter:Connect(function() tw(lbtnScale, 0.12, { Scale = 1.03 }) end)
    lbtn.MouseLeave:Connect(function() tw(lbtnScale, 0.12, { Scale = 1 }) end)
    lbtn.MouseButton1Down:Connect(function() tw(lbtnScale, 0.08, { Scale = 0.96 }) end)
    lbtn.MouseButton1Up:Connect(function() tw(lbtnScale, 0.12, { Scale = 1.03 }) end)
    lclose.MouseButton1Click:Connect(function()
        stopAnim()
        tw(dim, 0.25, { BackgroundTransparency = 1 })
        if blur then tw(blur, 0.25, { Size = 0 }) end
        task.delay(0.3, unload)
    end)

    local function submit()
        if busy then return end
        local key = lbox.Text:gsub("%s+", ""):upper()
        if key == "" then sayLogin("Digite a sua key", T.bad) flash(T.bad) shake() return end
        busy = true
        sayLogin("")
        task.spawn(function()
            local n = 0
            while busy do
                n = n % 3 + 1
                lbtnText.Text = "Verificando" .. string.rep(".", n)
                task.wait(0.3)
            end
        end)
        task.spawn(function()
            local ok, m = tryKey(key)
            busy = false
            lbtnGrad.Rotation = 20
            if not ok then
                lbtnText.Text = "Entrar"
                sayLogin(m, T.bad)
                flash(T.bad)
                shake()
                return
            end
            lbtnText.Text = "Liberado"
            local left = keyLeft()
            sayLogin("Acesso liberado. " .. (left and ("Sua key expira em %dd %dh %dm"):format(left // 86400, left % 86400 // 3600, left % 3600 // 60) or "Key sem limite"), T.good)
            flash(T.good, 2)
            tw(lScale, 0.18, { Scale = 1.05 })
            task.delay(0.18, function() tw(lScale, 0.2, { Scale = 1 }, Enum.EasingStyle.Back) end)
            task.wait(1.3)
            lbtnText.Text = "Entrar"
            setLocked(false)
            say("Key ativada")
        end)
    end
    lbtn.MouseButton1Click:Connect(submit)
    lbox.FocusLost:Connect(function(enter) if enter then submit() end end)

    setLocked(not Unlocked)
end

local okUI, errUI = pcall(buildUI)
if not okUI then warn("[NexusStore] erro na interface: " .. tostring(errUI)) end
