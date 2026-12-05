local CONFIG = {
    HUB_NAME = "Freezer Hub",
    VERSION = "v1.0.0",
    OWNER = "Freezer",
    DISCORD_INVITE = "https://discord.gg/kgMDNkmHCD",
}

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local StarterGui = game:GetService("StarterGui")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local LocalPlayer = Players.LocalPlayer

local function Tween(obj, props, t, style, dir)
    style = style or Enum.EasingStyle.Quint
    dir = dir or Enum.EasingDirection.Out
    TweenService:Create(obj, TweenInfo.new(t, style, dir), props):Play()
end

local function Protect(gui)
    local env = (getgenv and getgenv()) or _G
    if env.HIDEUI then gui.Parent = env.HIDEUI
    elseif gethui then gui.Parent = gethui()
    elseif syn and syn.protect_gui then syn.protect_gui(gui); gui.Parent = game:GetService("CoreGui")
    else gui.Parent = game:GetService("CoreGui") end
end

local function New(class, props, parent)
    local inst = Instance.new(class)
    for k, v in pairs(props) do
        if k ~= "Children" and k ~= "Parent" then pcall(function() inst[k] = v end) end
    end
    if props.Children then
        for _, c in ipairs(props.Children) do pcall(function() c.Parent = inst end) end
    end
    inst.Parent = props.Parent or parent
    return inst
end

local function Notify(title, desc, duration)
    pcall(function()
        StarterGui:SetCore("SendNotification", { Title = title or CONFIG.HUB_NAME, Text = desc or "", Duration = duration or 4 })
    end)
end

local COLORS = {
    BG = Color3.fromRGB(12, 22, 38),
    PANEL = Color3.fromRGB(18, 32, 54),
    PANEL_LIGHT = Color3.fromRGB(26, 46, 74),
    ACCENT = Color3.fromRGB(120, 220, 255),
    ACCENT2 = Color3.fromRGB(80, 170, 255),
    TEXT = Color3.fromRGB(225, 245, 255),
    TEXT_DIM = Color3.fromRGB(150, 190, 220),
    STROKE = Color3.fromRGB(90, 180, 240),
    DANGER = Color3.fromRGB(255, 120, 120),
    SUCCESS = Color3.fromRGB(120, 255, 180),
}

local State = { antiAfk = false, fullbright = false, savedPos = nil }

local function ToggleAntiAfk()
    State.antiAfk = not State.antiAfk
    if State.antiAfk then
        Notify(CONFIG.HUB_NAME, "Anti-AFK ativado", 3)
        task.spawn(function()
            while State.antiAfk do
                local vu = game:GetService("VirtualUser")
                pcall(function() vu:CaptureController(); vu:ClickButton2(Vector2.new()) end)
                task.wait(60)
            end
        end)
    else Notify(CONFIG.HUB_NAME, "Anti-AFK desativado", 3) end
    return State.antiAfk
end

local function ToggleFullbright()
    State.fullbright = not State.fullbright
    if State.fullbright then
        Lighting.Brightness = 2; Lighting.ClockTime = 12; Lighting.FogEnd = 100000
        Lighting.GlobalShadows = false; Lighting.OutdoorAmbient = Color3.fromRGB(200, 200, 200)
        Notify(CONFIG.HUB_NAME, "Fullbright ativado", 3)
    else
        Lighting.Brightness = 1; Lighting.ClockTime = 14; Lighting.FogEnd = 100000
        Lighting.GlobalShadows = true; Lighting.OutdoorAmbient = Color3.fromRGB(70, 70, 70)
        Notify(CONFIG.HUB_NAME, "Fullbright desativado", 3)
    end
    return State.fullbright
end

local function Rejoin()
    Notify(CONFIG.HUB_NAME, "Rejoinando...", 3)
    task.wait(0.5)
    pcall(function() game:GetService("TeleportService"):Teleport(game.PlaceId, LocalPlayer) end)
end

local function ServerHop()
    Notify(CONFIG.HUB_NAME, "Procurando servidor...", 3)
    task.spawn(function()
        local ok, servers = pcall(function()
            local url = ("https://games.roblox.com/v1/games/%d/servers/Public?sortOrder=Asc&limit=100"):format(game.PlaceId)
            return game:GetService("HttpService"):JSONDecode(game:HttpGet(url))
        end)
        if ok and servers and servers.data then
            for _, s in ipairs(servers.data) do
                if s.playing < s.maxPlayers and s.id ~= game.JobId then
                    pcall(function() game:GetService("TeleportService"):TeleportToPlaceInstance(game.PlaceId, s.id, LocalPlayer) end)
                    return
                end
            end
        end
        Notify(CONFIG.HUB_NAME, "Nenhum servidor encontrado", 4)
    end)
end

local function ResetChar()
    local char = LocalPlayer.Character
    if char then
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then hum.Health = 0; Notify(CONFIG.HUB_NAME, "Personagem resetado", 3) end
    end
end

local function CopyJobId()
    pcall(function()
        if setclipboard then setclipboard(tostring(game.JobId)); Notify(CONFIG.HUB_NAME, "Job ID copiado!", 3)
        else Notify(CONFIG.HUB_NAME, "Job ID: " .. tostring(game.JobId), 5) end
    end)
end

local function TeleportToPlayer(targetName)
    local target = Players:FindFirstChild(targetName)
    if not target or not target.Character then Notify(CONFIG.HUB_NAME, "Jogador não encontrado", 3); return end
    local char = LocalPlayer.Character; if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local targetHrp = target.Character:FindFirstChild("HumanoidRootPart")
    if hrp and targetHrp then hrp.CFrame = targetHrp.CFrame * CFrame.new(0, 0, 3); Notify(CONFIG.HUB_NAME, "TP para " .. targetName, 3) end
end

local function BringPlayer(targetName)
    local target = Players:FindFirstChild(targetName)
    if not target or not target.Character then Notify(CONFIG.HUB_NAME, "Jogador não encontrado", 3); return end
    local char = LocalPlayer.Character; if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    local targetHrp = target.Character:FindFirstChild("HumanoidRootPart")
    if hrp and targetHrp then targetHrp.CFrame = hrp.CFrame * CFrame.new(0, 0, 3); Notify(CONFIG.HUB_NAME, targetName .. " trazido", 3) end
end

local function SavePosition()
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if hrp then State.savedPos = hrp.CFrame; Notify(CONFIG.HUB_NAME, "Posição salva!", 3) end
end

local function GoToSavedPosition()
    if not State.savedPos then Notify(CONFIG.HUB_NAME, "Nenhuma posição salva", 3); return end
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if hrp then hrp.CFrame = State.savedPos; Notify(CONFIG.HUB_NAME, "Teleportado!", 3) end
end

local function GoToSpawn()
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if hrp then
        local spawn = game.Workspace:FindFirstChildOfClass("SpawnLocation")
        if spawn then hrp.CFrame = spawn.CFrame + Vector3.new(0, 5, 0); Notify(CONFIG.HUB_NAME, "TP pro spawn", 3)
        else Notify(CONFIG.HUB_NAME, "Spawn não encontrado", 3) end
    end
end

local SG = Instance.new("ScreenGui")
SG.Name = "FreezerHub_" .. tostring(math.random(1e6))
SG.ZIndexBehavior = Enum.ZIndexBehavior.Global
SG.ResetOnSpawn = false
SG.IgnoreGuiInset = true
Protect(SG)

local W, H = 620, 460
local Card = New("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new(0.5, 0, 0.5, 0),
    Size = UDim2.new(0, W, 0, H),
    BackgroundColor3 = COLORS.PANEL,
    BorderSizePixel = 0,
    ZIndex = 101,
    ClipsDescendants = true,
    Parent = SG,
    Children = {
        New("UICorner", { CornerRadius = UDim.new(0, 16) }),
        New("UIStroke", { Color = COLORS.STROKE, Transparency = 0.2, Thickness = 1.5, ApplyStrokeMode = Enum.ApplyStrokeMode.Border }),
    }
})

New("Frame", { BackgroundColor3 = COLORS.ACCENT, BackgroundTransparency = 0.88, BorderSizePixel = 0, Position = UDim2.new(0, -80, 0, -80), Size = UDim2.new(0, 260, 0, 260), ZIndex = 101, Parent = Card, Children = { New("UICorner", { CornerRadius = UDim.new(1, 0) }) } })
New("Frame", { BackgroundColor3 = COLORS.ACCENT2, BackgroundTransparency = 0.9, BorderSizePixel = 0, Position = UDim2.new(1, -120, 1, -120), Size = UDim2.new(0, 220, 0, 220), ZIndex = 101, Parent = Card, Children = { New("UICorner", { CornerRadius = UDim.new(1, 0) }) } })

local Header = New("Frame", {
    BackgroundColor3 = COLORS.PANEL_LIGHT,
    BorderSizePixel = 0,
    Size = UDim2.new(1, 0, 0, 50),
    ZIndex = 102,
    Parent = Card,
    Children = {
        New("UICorner", { CornerRadius = UDim.new(0, 16) }),
        New("Frame", { BackgroundColor3 = COLORS.PANEL_LIGHT, BorderSizePixel = 0, Position = UDim2.new(0, 0, 0.5, 0), Size = UDim2.new(1, 0, 0.5, 0), ZIndex = 102 }),
    }
})

New("TextLabel", { BackgroundTransparency = 1, Position = UDim2.new(0, 15, 0, 0), Size = UDim2.new(1, -160, 1, 0), Font = Enum.Font.GothamBold, Text = "❄  " .. CONFIG.HUB_NAME .. "  •  " .. CONFIG.VERSION, TextColor3 = COLORS.TEXT, TextSize = 15, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 103, Parent = Header })
New("TextLabel", { AnchorPoint = Vector2.new(1, 0.5), BackgroundTransparency = 1, Position = UDim2.new(1, -45, 0.5, 0), Size = UDim2.new(0, 100, 0, 22), Font = Enum.Font.Gotham, Text = "Dono: " .. CONFIG.OWNER, TextColor3 = COLORS.ACCENT, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Right, ZIndex = 103, Parent = Header })

local CloseBtn = New("TextButton", { BackgroundTransparency = 1, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.new(0, 24, 0, 24), Text = "✕", Font = Enum.Font.GothamBold, TextSize = 16, TextColor3 = COLORS.DANGER, ZIndex = 104, Parent = Header })
CloseBtn.MouseButton1Click:Connect(function()
    Tween(Card, { Size = UDim2.new(0, W * 0.7, 0, H * 0.7), BackgroundTransparency = 1 }, 0.2)
    task.wait(0.2); SG:Destroy()
end)

local dragging, dragStart, startPos
Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true; dragStart = input.Position; startPos = Card.Position
        input.Changed:Connect(function() if input.UserInputState == Enum.UserInputState.End then dragging = false end end)
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        Card.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

New("Frame", { BackgroundColor3 = COLORS.STROKE, BackgroundTransparency = 0.5, BorderSizePixel = 0, Position = UDim2.new(0, 0, 0, 50), Size = UDim2.new(1, 0, 0, 1), ZIndex = 102, Parent = Card })

local SideW = 170
local Sidebar = New("Frame", {
    BackgroundColor3 = COLORS.BG, BackgroundTransparency = 0.3, BorderSizePixel = 0,
    Position = UDim2.new(0, 10, 0, 60), Size = UDim2.new(0, SideW, 0, H - 70), ZIndex = 102, Parent = Card,
    Children = {
        New("UICorner", { CornerRadius = UDim.new(0, 10) }),
        New("UIStroke", { Color = COLORS.STROKE, Transparency = 0.5, Thickness = 1 }),
        New("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }),
        New("UIPadding", { PaddingTop = UDim.new(0, 10), PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8) }),
    }
})

local ContentX = SideW + 20
local ContentW = W - ContentX - 10
local Content = New("Frame", { BackgroundTransparency = 1, Position = UDim2.new(0, ContentX, 0, 60), Size = UDim2.new(0, ContentW, 0, H - 70), ZIndex = 102, Parent = Card })

local TabFrames = {}
local TabButtons = {}

local function ShowTab(name)
    for n, f in pairs(TabFrames) do f.Visible = (n == name) end
    for n, b in pairs(TabButtons) do Tween(b, { BackgroundColor3 = (n == name) and COLORS.ACCENT2 or COLORS.PANEL_LIGHT }, 0.15) end
end

local function MakeTab(name, icon)
    local btn = New("TextButton", {
        BackgroundColor3 = COLORS.PANEL_LIGHT, BorderSizePixel = 0, Size = UDim2.new(1, 0, 0, 38),
        Text = "  " .. icon .. "  " .. name, Font = Enum.Font.GothamBold, TextSize = 12,
        TextColor3 = COLORS.TEXT, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 103, Parent = Sidebar,
        Children = { New("UICorner", { CornerRadius = UDim.new(0, 8) }) }
    })
    TabButtons[name] = btn
    local scroll = New("ScrollingFrame", {
        BackgroundTransparency = 1, BorderSizePixel = 0, Size = UDim2.new(1, 0, 1, 0),
        CanvasSize = UDim2.new(0, 0, 0, 0), ScrollBarThickness = 4, ScrollBarImageColor3 = COLORS.ACCENT,
        AutomaticCanvasSize = Enum.AutomaticSize.Y, Visible = false, ZIndex = 103, Parent = Content,
        Children = { New("UIListLayout", { Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder }) }
    })
    TabFrames[name] = scroll
    btn.MouseButton1Click:Connect(function() ShowTab(name) end)
    return scroll
end

local TabInfo = MakeTab("Info", "📊")
local TabTeleport = MakeTab("Teleporte", "🌀")
local TabServer = MakeTab("Servidor", "🌐")
local TabVisual = MakeTab("Visual", "👁")
local TabSocial = MakeTab("Social", "💬")

local function MakeButton(parent, text, desc, callback, color)
    local btn = New("TextButton", {
        BackgroundColor3 = COLORS.PANEL_LIGHT, BorderSizePixel = 0, Size = UDim2.new(1, -8, 0, 50),
        Text = "", ZIndex = 104, Parent = parent,
        Children = {
            New("UICorner", { CornerRadius = UDim.new(0, 10) }),
            New("UIStroke", { Color = COLORS.STROKE, Transparency = 0.5, Thickness = 1 }),
        }
    })
    New("TextLabel", { BackgroundTransparency = 1, Position = UDim2.new(0, 14, 0, 7), Size = UDim2.new(1, -28, 0, 18), Font = Enum.Font.GothamBold, Text = text, TextColor3 = color or COLORS.TEXT, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 105, Parent = btn })
    New("TextLabel", { BackgroundTransparency = 1, Position = UDim2.new(0, 14, 0, 26), Size = UDim2.new(1, -28, 0, 14), Font = Enum.Font.Gotham, Text = desc or "", TextColor3 = COLORS.TEXT_DIM, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd, ZIndex = 105, Parent = btn })
    btn.MouseEnter:Connect(function() Tween(btn, { BackgroundColor3 = COLORS.PANEL }, 0.15) end)
    btn.MouseLeave:Connect(function() Tween(btn, { BackgroundColor3 = COLORS.PANEL_LIGHT }, 0.15) end)
    btn.MouseButton1Click:Connect(callback)
    return btn
end

local fpsLabel = New("TextLabel", { BackgroundColor3 = COLORS.PANEL_LIGHT, BorderSizePixel = 0, Size = UDim2.new(1, -8, 0, 46), Font = Enum.Font.GothamBold, Text = "FPS: --", TextColor3 = COLORS.ACCENT, TextSize = 14, ZIndex = 104, Parent = TabInfo, Children = { New("UICorner", { CornerRadius = UDim.new(0, 10) }), New("UIStroke", { Color = COLORS.STROKE, Transparency = 0.5, Thickness = 1 }) } })
local pingLabel = New("TextLabel", { BackgroundColor3 = COLORS.PANEL_LIGHT, BorderSizePixel = 0, Size = UDim2.new(1, -8, 0, 46), Font = Enum.Font.GothamBold, Text = "Ping: -- ms", TextColor3 = COLORS.ACCENT, TextSize = 14, ZIndex = 104, Parent = TabInfo, Children = { New("UICorner", { CornerRadius = UDim.new(0, 10) }), New("UIStroke", { Color = COLORS.STROKE, Transparency = 0.5, Thickness = 1 }) } })
local playersLabel = New("TextLabel", { BackgroundColor3 = COLORS.PANEL_LIGHT, BorderSizePixel = 0, Size = UDim2.new(1, -8, 0, 46), Font = Enum.Font.GothamBold, Text = "Jogadores: --", TextColor3 = COLORS.ACCENT, TextSize = 14, ZIndex = 104, Parent = TabInfo, Children = { New("UICorner", { CornerRadius = UDim.new(0, 10) }), New("UIStroke", { Color = COLORS.STROKE, Transparency = 0.5, Thickness = 1 }) } })

task.spawn(function()
    local frames = 0; local lastUpdate = tick()
    RunService.RenderStepped:Connect(function()
        frames = frames + 1
        if tick() - lastUpdate >= 1 then fpsLabel.Text = "FPS: " .. frames; frames = 0; lastUpdate = tick() end
    end)
    task.spawn(function()
        while true do
            local ping = 0
            pcall(function() ping = math.floor(game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()) end)
            pingLabel.Text = "Ping: " .. ping .. " ms"
            playersLabel.Text = "Jogadores: " .. #Players:GetPlayers() .. "/" .. Players.MaxPlayers
            task.wait(2)
        end
    end)
end)

MakeButton(TabTeleport, "Salvar posição atual", "Salva onde você está", SavePosition)
MakeButton(TabTeleport, "Ir para posição salva", "Volta pro local salvo", GoToSavedPosition)
MakeButton(TabTeleport, "Teleportar pro spawn", "Volta ao início", GoToSpawn)

local playerList = New("ScrollingFrame", {
    BackgroundColor3 = COLORS.BG, BackgroundTransparency = 0.3, BorderSizePixel = 0,
    Size = UDim2.new(1, -8, 0, 160), CanvasSize = UDim2.new(0, 0, 0, 0),
    ScrollBarThickness = 4, ScrollBarImageColor3 = COLORS.ACCENT,
    AutomaticCanvasSize = Enum.AutomaticSize.Y, ZIndex = 104, Parent = TabTeleport,
    Children = {
        New("UICorner", { CornerRadius = UDim.new(0, 10) }),
        New("UIStroke", { Color = COLORS.STROKE, Transparency = 0.5, Thickness = 1 }),
        New("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }),
        New("UIPadding", { PaddingTop = UDim.new(0, 6), PaddingLeft = UDim.new(0, 6), PaddingRight = UDim.new(0, 6) }),
    }
})

local function RefreshPlayerList()
    for _, child in ipairs(playerList:GetChildren()) do if child:IsA("Frame") then child:Destroy() end end
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer then
            local row = New("Frame", { BackgroundColor3 = COLORS.PANEL_LIGHT, BorderSizePixel = 0, Size = UDim2.new(1, -4, 0, 32), ZIndex = 105, Parent = playerList, Children = { New("UICorner", { CornerRadius = UDim.new(0, 6) }) } })
            New("TextLabel", { BackgroundTransparency = 1, Position = UDim2.new(0, 8, 0, 0), Size = UDim2.new(1, -120, 1, 0), Font = Enum.Font.GothamBold, Text = plr.Name, TextColor3 = COLORS.TEXT, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 106, Parent = row })
            local tpBtn = New("TextButton", { BackgroundColor3 = COLORS.ACCENT2, BorderSizePixel = 0, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -8, 0.5, 0), Size = UDim2.new(0, 50, 0, 22), Font = Enum.Font.GothamBold, Text = "TP", TextColor3 = COLORS.BG, TextSize = 10, ZIndex = 106, Parent = row, Children = { New("UICorner", { CornerRadius = UDim.new(0, 5) }) } })
            tpBtn.MouseButton1Click:Connect(function() TeleportToPlayer(plr.Name) end)
            local bringBtn = New("TextButton", { BackgroundColor3 = COLORS.PANEL, BorderSizePixel = 0, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -64, 0.5, 0), Size = UDim2.new(0, 50, 0, 22), Font = Enum.Font.GothamBold, Text = "Trazer", TextColor3 = COLORS.ACCENT, TextSize = 10, ZIndex = 106, Parent = row, Children = { New("UICorner", { CornerRadius = UDim.new(0, 5) }) } })
            bringBtn.MouseButton1Click:Connect(function() BringPlayer(plr.Name) end)
        end
    end
end
RefreshPlayerList()
Players.PlayerAdded:Connect(function() task.wait(0.5); RefreshPlayerList() end)
Players.PlayerRemoving:Connect(function() task.wait(0.5); RefreshPlayerList() end)

MakeButton(TabServer, "Rejoin (mesmo servidor)", "Reentra no servidor atual", Rejoin)
MakeButton(TabServer, "Server Hop", "Entra em outro servidor", ServerHop)
MakeButton(TabServer, "Copiar Job ID", "Copia o ID do servidor", CopyJobId)
MakeButton(TabServer, "Resetar personagem", "Mata seu personagem", ResetChar, COLORS.DANGER)

local fbBtn = MakeButton(TabVisual, "Fullbright", "Aumenta o brilho do jogo", function()
    local on = ToggleFullbright()
    fbBtn.BackgroundColor3 = on and COLORS.SUCCESS or COLORS.PANEL_LIGHT
end)
local afkBtn = MakeButton(TabVisual, "Anti-AFK", "Não é kickado por inatividade", function()
    local on = ToggleAntiAfk()
    afkBtn.BackgroundColor3 = on and COLORS.SUCCESS or COLORS.PANEL_LIGHT
end)

MakeButton(TabVisual, "Esconder UI", "Esconde o hub (clica no canto pra voltar)", function()
    Card.Visible = false
    local restore = New("TextButton", {
        BackgroundColor3 = COLORS.PANEL, BackgroundTransparency = 0.3, BorderSizePixel = 0,
        Position = UDim2.new(0, 10, 0, 10), Size = UDim2.new(0, 100, 0, 30),
        Font = Enum.Font.GothamBold, Text = "❄ Mostrar Hub", TextColor3 = COLORS.ACCENT, TextSize = 11,
        ZIndex = 200, Parent = SG,
        Children = { New("UICorner", { CornerRadius = UDim.new(0, 6) }), New("UIStroke", { Color = COLORS.STROKE, Transparency = 0.3, Thickness = 1 }) }
    })
    restore.MouseButton1Click:Connect(function() Card.Visible = true; restore:Destroy() end)
end)

MakeButton(TabSocial, "💬 Entrar no Discord", CONFIG.DISCORD_INVITE, function()
    pcall(function()
        if setclipboard then setclipboard(CONFIG.DISCORD_INVITE); Notify(CONFIG.HUB_NAME, "Link do Discord copiado!", 3)
        else Notify(CONFIG.HUB_NAME, CONFIG.DISCORD_INVITE, 5) end
    end)
end)

ShowTab("Info")
Notify(CONFIG.HUB_NAME, "Hub carregado! Dono: " .. CONFIG.OWNER, 5)
