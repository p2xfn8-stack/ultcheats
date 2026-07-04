--[[
    Player Tools UI  —  Teleport + Fly + No-clip (Rayfield-style, v5)
    ------------------------------------------------------------------
    Place this as a LocalScript inside StarterPlayerScripts (or StarterGui).
    Standalone — no companion server script required (Bring was removed).

    Tabs:
      - Main     : search + teleport-to-player, self Respawn button
      - Fly      : enable/disable fly, adjust speed, rebind hotkey, No-clip
      - Settings : toggle notifications, see credits/version

    Everything in this script only ever affects YOUR OWN character:
      - Teleport moves you to the selected player (not the other way around)
      - Fly / No-clip only change your own movement/collisions
      - Respawn only kills/respawns your own character

    NOTE: Native Roblox UI only — no third-party exploit libraries are used
    or required. Intended for use in games you own/develop as an internal
    admin/debug tool.
]]

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer

-- ============================================================
-- THEME  (dark / purple, Rayfield-inspired)
-- ============================================================
local THEME = {
    Background   = Color3.fromRGB(24, 20, 32),
    Sidebar      = Color3.fromRGB(19, 16, 26),
    Panel        = Color3.fromRGB(33, 28, 43),
    PanelLight   = Color3.fromRGB(43, 37, 55),
    AccentA      = Color3.fromRGB(151, 90, 255),
    AccentB      = Color3.fromRGB(96, 68, 255),
    Success      = Color3.fromRGB(88, 217, 150),
    Danger       = Color3.fromRGB(240, 92, 92),
    Text         = Color3.fromRGB(242, 240, 248),
    SubText      = Color3.fromRGB(150, 145, 165),
    Stroke       = Color3.fromRGB(54, 47, 68),
}

local FLY_SPEED_MIN = 20
local FLY_SPEED_MAX = 150
local flySpeed = 55
local flyKeybind = Enum.KeyCode.RightShift
local notificationsEnabled = true
local godModeEnabled = false
local godModeHealthConnection = nil

local FAST_TRAVEL_SPEED_MIN = 40
local FAST_TRAVEL_SPEED_MAX = 300
local FAST_TRAVEL_SPEED_DEFAULT = 120
local fastTravelSpeed = FAST_TRAVEL_SPEED_DEFAULT

local FLING_HEIGHT_MIN = 2
local FLING_HEIGHT_MAX = 500
local FLING_HEIGHT_DEFAULT = 100
local flingHeight = FLING_HEIGHT_DEFAULT

local FLING_FORWARD_MIN = 0
local FLING_FORWARD_MAX = 800
local FLING_FORWARD_DEFAULT = 200
local flingForward = FLING_FORWARD_DEFAULT

-- ============================================================
-- HELPERS
-- ============================================================
local function create(className, props, children)
    local inst = Instance.new(className)
    for k, v in pairs(props or {}) do inst[k] = v end
    for _, child in ipairs(children or {}) do child.Parent = inst end
    return inst
end

local function tween(inst, props, time, style, direction)
    style = style or Enum.EasingStyle.Quint
    direction = direction or Enum.EasingDirection.Out
    local t = TweenService:Create(inst, TweenInfo.new(time or 0.2, style, direction), props)
    t:Play()
    return t
end

local function corner(radius) return create("UICorner", { CornerRadius = UDim.new(0, radius or 8) }) end

local function stroke(color, thickness, transparency)
    return create("UIStroke", { Color = color or THEME.Stroke, Thickness = thickness or 1, Transparency = transparency or 0 })
end

local function gradient(rotation, colorSeq)
    return create("UIGradient", {
        Rotation = rotation or 0,
        Color = colorSeq or ColorSequence.new(THEME.AccentA, THEME.AccentB),
    })
end

local function addShadow(parent, sizeOffset, transparency)
    local shadow = create("ImageLabel", {
        Name = "Shadow",
        BackgroundTransparency = 1,
        Image = "rbxassetid://5028857084",
        ImageColor3 = Color3.new(0, 0, 0),
        ImageTransparency = transparency or 0.55,
        ScaleType = Enum.ScaleType.Slice,
        SliceCenter = Rect.new(24, 24, 276, 276),
        Size = UDim2.new(1, sizeOffset or 46, 1, sizeOffset or 46),
        Position = UDim2.new(0.5, 0, 0.5, 4),
        AnchorPoint = Vector2.new(0.5, 0.5),
        ZIndex = (parent.ZIndex or 1) - 1,
    })
    shadow.Parent = parent
    return shadow
end

local function keyCodeName(keyCode)
    return keyCode.Name:gsub("^Key", ""):gsub("^Left", "L"):gsub("^Right", "R")
end

-- ============================================================
-- GUI ROOT
-- ============================================================
local screenGui = create("ScreenGui", {
    Name = "PlayerToolsRayfieldStyle",
    ResetOnSpawn = false,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    IgnoreGuiInset = true,
})
screenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

-- ============================================================
-- NOTIFICATIONS  (bottom-right, slide-in, countdown bar)
-- ============================================================
local notifHolder = create("Frame", {
    Name = "Notifications",
    BackgroundTransparency = 1,
    AnchorPoint = Vector2.new(1, 1),
    Position = UDim2.new(1, -20, 1, -20),
    Size = UDim2.new(0, 280, 1, -40),
    ZIndex = 50,
})
notifHolder.Parent = screenGui
create("UIListLayout", {
    Padding = UDim.new(0, 8),
    SortOrder = Enum.SortOrder.LayoutOrder,
    VerticalAlignment = Enum.VerticalAlignment.Bottom,
}).Parent = notifHolder

local function notify(title, message, kind)
    if not notificationsEnabled then return end
    kind = kind or "info"
    local color = THEME.AccentA
    if kind == "success" then color = THEME.Success end
    if kind == "error" then color = THEME.Danger end

    local frame = create("Frame", {
        BackgroundColor3 = THEME.Panel,
        Size = UDim2.new(1, 0, 0, 0),
        AutomaticSize = Enum.AutomaticSize.Y,
        ClipsDescendants = true,
        Position = UDim2.new(1.2, 0, 0, 0),
        LayoutOrder = -os.clock() * 1000,
    }, { corner(10), stroke(THEME.Stroke, 1) })
    frame.Parent = notifHolder

    create("TextLabel", {
        BackgroundTransparency = 1,
        Position = UDim2.new(0, 14, 0, 10),
        Size = UDim2.new(1, -28, 0, 16),
        Font = Enum.Font.GothamBold,
        Text = title,
        TextColor3 = THEME.Text,
        TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left,
    }).Parent = frame

    create("TextLabel", {
        BackgroundTransparency = 1,
        Position = UDim2.new(0, 14, 0, 28),
        Size = UDim2.new(1, -28, 0, 0),
        AutomaticSize = Enum.AutomaticSize.Y,
        Font = Enum.Font.Gotham,
        Text = message,
        TextColor3 = THEME.SubText,
        TextSize = 12,
        TextWrapped = true,
        TextXAlignment = Enum.TextXAlignment.Left,
    }).Parent = frame

    create("UIPadding", { PaddingBottom = UDim.new(0, 12) }).Parent = frame

    local progressTrack = create("Frame", {
        Position = UDim2.new(0, 0, 1, -3),
        Size = UDim2.new(1, 0, 0, 3),
        BackgroundColor3 = THEME.PanelLight,
        BorderSizePixel = 0,
    })
    progressTrack.Parent = frame
    local progressBar = create("Frame", { Size = UDim2.new(1, 0, 1, 0), BackgroundColor3 = color, BorderSizePixel = 0 })
    progressBar.Parent = progressTrack

    tween(frame, { Position = UDim2.new(0, 0, 0, 0) }, 0.3, Enum.EasingStyle.Back)
    tween(progressBar, { Size = UDim2.new(0, 0, 1, 0) }, 2.6, Enum.EasingStyle.Linear)

    task.delay(2.6, function()
        tween(frame, { Position = UDim2.new(1.2, 0, 0, 0) }, 0.25, Enum.EasingStyle.Quint)
        task.wait(0.25)
        frame:Destroy()
    end)
end

-- ============================================================
-- MAIN WINDOW
-- ============================================================
local WINDOW_WIDTH, WINDOW_HEIGHT = 520, 400
local SIDEBAR_WIDTH = 150

local window = create("Frame", {
    Name = "Window",
    Size = UDim2.new(0, WINDOW_WIDTH, 0, 0),
    Position = UDim2.new(0.5, -WINDOW_WIDTH / 2, 0.5, -WINDOW_HEIGHT / 2),
    BackgroundColor3 = THEME.Background,
    ClipsDescendants = true,
    ZIndex = 10,
}, { corner(14), stroke(THEME.Stroke, 1) })
window.Parent = screenGui
addShadow(window, 60, 0.55)

-- ---- Top bar ----
local topBar = create("Frame", {
    Name = "TopBar",
    BackgroundColor3 = THEME.Sidebar,
    Size = UDim2.new(1, 0, 0, 42),
    ZIndex = 12,
}, { corner(14) })
topBar.Parent = window
create("Frame", {
    BackgroundColor3 = THEME.Sidebar,
    Position = UDim2.new(0, 0, 1, -14),
    Size = UDim2.new(1, 0, 0, 14),
    BorderSizePixel = 0,
    ZIndex = 12,
}).Parent = topBar

local logoDot = create("Frame", {
    Size = UDim2.new(0, 8, 0, 8),
    Position = UDim2.new(0, 16, 0.5, -4),
    BackgroundColor3 = THEME.AccentA,
    ZIndex = 13,
}, { corner(4) })
logoDot.Parent = topBar
gradient(45).Parent = logoDot

create("TextLabel", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 32, 0, 0),
    Size = UDim2.new(0, 200, 1, 0),
    Font = Enum.Font.GothamBold,
    Text = "Player Tools",
    TextColor3 = THEME.Text,
    TextSize = 14,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 13,
}).Parent = topBar

create("TextLabel", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 118, 0, 0),
    Size = UDim2.new(0, 60, 1, 0),
    Font = Enum.Font.Gotham,
    Text = "v5.0",
    TextColor3 = THEME.SubText,
    TextSize = 11,
    TextXAlignment = Enum.TextXAlignment.Left,
    ZIndex = 13,
}).Parent = topBar

local function topBarButton(text, xOffsetFromRight)
    local btn = create("TextButton", {
        Size = UDim2.new(0, 26, 0, 26),
        Position = UDim2.new(1, xOffsetFromRight, 0.5, -13),
        BackgroundColor3 = THEME.Panel,
        AutoButtonColor = false,
        Font = Enum.Font.GothamBold,
        Text = text,
        TextColor3 = THEME.SubText,
        TextSize = 12,
        ZIndex = 13,
    }, { corner(7) })
    btn.MouseEnter:Connect(function() tween(btn, { BackgroundColor3 = THEME.PanelLight }, 0.12) end)
    btn.MouseLeave:Connect(function() tween(btn, { BackgroundColor3 = THEME.Panel }, 0.12) end)
    return btn
end

local minimizeBtn = topBarButton("-", -68)
minimizeBtn.Parent = topBar
local closeBtn = topBarButton("x", -36)
closeBtn.Parent = topBar
closeBtn.MouseEnter:Connect(function()
    tween(closeBtn, { BackgroundColor3 = THEME.Danger }, 0.12)
    closeBtn.TextColor3 = THEME.Text
end)
closeBtn.MouseLeave:Connect(function()
    tween(closeBtn, { BackgroundColor3 = THEME.Panel }, 0.12)
    closeBtn.TextColor3 = THEME.SubText
end)

-- ---- Body: sidebar + pages ----
local bodyFrame = create("Frame", {
    Name = "BodyFrame",
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 0, 0, 42),
    Size = UDim2.new(1, 0, 1, -42),
    ZIndex = 10,
})
bodyFrame.Parent = window

local sidebar = create("Frame", {
    Name = "Sidebar",
    BackgroundColor3 = THEME.Sidebar,
    Size = UDim2.new(0, SIDEBAR_WIDTH, 1, 0),
    ZIndex = 11,
})
sidebar.Parent = bodyFrame

create("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }).Parent = sidebar
create("UIPadding", {
    PaddingTop = UDim.new(0, 14),
    PaddingLeft = UDim.new(0, 10),
    PaddingRight = UDim.new(0, 10),
}).Parent = sidebar

local pagesHolder = create("Frame", {
    Name = "Pages",
    BackgroundTransparency = 1,
    Position = UDim2.new(0, SIDEBAR_WIDTH, 0, 0),
    Size = UDim2.new(1, -SIDEBAR_WIDTH, 1, 0),
    ZIndex = 10,
})
pagesHolder.Parent = bodyFrame

-- ---- Tab system ----
local tabs = {}
local pages = {}
local activeTab = nil

local function selectTab(name)
    if activeTab == name then return end
    activeTab = name
    for tabName, btn in pairs(tabs) do
        local isActive = tabName == name
        tween(btn, { BackgroundColor3 = isActive and THEME.Panel or THEME.Sidebar }, 0.15)
        btn.TextLabel1.TextColor3 = isActive and THEME.Text or THEME.SubText
        tween(btn.Indicator, { BackgroundTransparency = isActive and 0 or 1 }, 0.15)
    end
    for pageName, page in pairs(pages) do
        page.Visible = pageName == name
    end
end

local function createTabButton(name, icon, order)
    local btn = create("TextButton", {
        Name = name,
        Size = UDim2.new(1, 0, 0, 34),
        BackgroundColor3 = THEME.Sidebar,
        AutoButtonColor = false,
        Text = "",
        LayoutOrder = order,
    }, { corner(8) })
    btn.Parent = sidebar

    local indicator = create("Frame", {
        Name = "Indicator",
        Size = UDim2.new(0, 3, 0, 16),
        Position = UDim2.new(0, 0, 0.5, -8),
        BackgroundColor3 = THEME.AccentA,
        BackgroundTransparency = 1,
    }, { corner(2) })
    indicator.Parent = btn

    create("TextLabel", {
        BackgroundTransparency = 1,
        Position = UDim2.new(0, 12, 0, 0),
        Size = UDim2.new(0, 20, 1, 0),
        Font = Enum.Font.GothamBold,
        Text = icon,
        TextColor3 = THEME.SubText,
        TextSize = 13,
    }).Parent = btn

    create("TextLabel", {
        Name = "TextLabel1",
        BackgroundTransparency = 1,
        Position = UDim2.new(0, 34, 0, 0),
        Size = UDim2.new(1, -40, 1, 0),
        Font = Enum.Font.GothamMedium,
        Text = name,
        TextColor3 = THEME.SubText,
        TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left,
    }).Parent = btn

    btn.MouseEnter:Connect(function()
        if activeTab ~= name then tween(btn, { BackgroundColor3 = THEME.Panel }, 0.12) end
    end)
    btn.MouseLeave:Connect(function()
        if activeTab ~= name then tween(btn, { BackgroundColor3 = THEME.Sidebar }, 0.12) end
    end)
    btn.MouseButton1Click:Connect(function() selectTab(name) end)

    tabs[name] = btn
    return btn
end

local function createPage(name)
    local page = create("ScrollingFrame", {
        Name = name .. "Page",
        BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 1, 0),
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = THEME.AccentA,
        CanvasSize = UDim2.new(0, 0, 0, 0),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        Visible = false,
        ZIndex = 10,
    })
    page.Parent = pagesHolder
    create("UIListLayout", { Padding = UDim.new(0, 12), SortOrder = Enum.SortOrder.LayoutOrder }).Parent = page
    create("UIPadding", {
        PaddingTop = UDim.new(0, 18), PaddingBottom = UDim.new(0, 18),
        PaddingLeft = UDim.new(0, 18), PaddingRight = UDim.new(0, 18),
    }).Parent = page
    pages[name] = page
    return page
end

local function addSectionLabel(page, text, order)
    local l = create("TextLabel", {
        BackgroundTransparency = 1,
        Size = UDim2.new(1, 0, 0, 14),
        Font = Enum.Font.GothamBold,
        Text = text,
        TextColor3 = THEME.SubText,
        TextSize = 11,
        TextXAlignment = Enum.TextXAlignment.Left,
        LayoutOrder = order,
    })
    l.Parent = page
    return l
end

local function addCard(page, height, order)
    local card = create("Frame", {
        BackgroundColor3 = THEME.Panel,
        Size = UDim2.new(1, 0, 0, height),
        LayoutOrder = order,
    }, { corner(10), stroke(THEME.Stroke, 1) })
    card.Parent = page
    return card
end

local function addToggleRow(card, labelText)
    create("TextLabel", {
        BackgroundTransparency = 1,
        Position = UDim2.new(0, 12, 0, 0),
        Size = UDim2.new(1, -80, 1, 0),
        Font = Enum.Font.GothamMedium,
        Text = labelText,
        TextColor3 = THEME.Text,
        TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left,
    }).Parent = card

    local track = create("Frame", {
        Position = UDim2.new(1, -54, 0.5, -11),
        Size = UDim2.new(0, 42, 0, 22),
        BackgroundColor3 = THEME.PanelLight,
    }, { corner(11) })
    track.Parent = card
    local knob = create("Frame", {
        Position = UDim2.new(0, 2, 0.5, -9),
        Size = UDim2.new(0, 18, 0, 18),
        BackgroundColor3 = THEME.SubText,
    }, { corner(9) })
    knob.Parent = track
    local btn = create("TextButton", { Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, Text = "" })
    btn.Parent = track

    return track, knob, btn
end

-- ============================================================
-- TAB 1: MAIN (teleport + respawn)
-- ============================================================
createTabButton("Main", "T", 1)
local mainPage = createPage("Main")

addSectionLabel(mainPage, "SELECT PLAYER", 1)

local searchCard = addCard(mainPage, 38, 2)
local searchBox = create("TextBox", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 12, 0, 0),
    Size = UDim2.new(1, -24, 1, 0),
    Font = Enum.Font.Gotham,
    PlaceholderText = "Search players...",
    PlaceholderColor3 = THEME.SubText,
    Text = "",
    TextColor3 = THEME.Text,
    TextSize = 13,
    TextXAlignment = Enum.TextXAlignment.Left,
    ClearTextOnFocus = false,
})
searchBox.Parent = searchCard
searchBox.Focused:Connect(function() tween(searchCard.UIStroke, { Color = THEME.AccentA }, 0.15) end)
searchBox.FocusLost:Connect(function() tween(searchCard.UIStroke, { Color = THEME.Stroke }, 0.15) end)

local listCard = create("ScrollingFrame", {
    BackgroundColor3 = THEME.Panel,
    Size = UDim2.new(1, 0, 0, 108),
    BorderSizePixel = 0,
    ScrollBarThickness = 3,
    ScrollBarImageColor3 = THEME.AccentA,
    CanvasSize = UDim2.new(0, 0, 0, 0),
    AutomaticCanvasSize = Enum.AutomaticSize.Y,
    LayoutOrder = 3,
}, { corner(10), stroke(THEME.Stroke, 1) })
listCard.Parent = mainPage
create("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder }).Parent = listCard
create("UIPadding", {
    PaddingTop = UDim.new(0, 6), PaddingBottom = UDim.new(0, 6),
    PaddingLeft = UDim.new(0, 6), PaddingRight = UDim.new(0, 6),
}).Parent = listCard

local selectedCard = addCard(mainPage, 34, 4)
local selectedText = create("TextLabel", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 12, 0, 0),
    Size = UDim2.new(1, -24, 1, 0),
    Font = Enum.Font.Gotham,
    Text = "No player selected",
    TextColor3 = THEME.SubText,
    TextSize = 13,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextTruncate = Enum.TextTruncate.AtEnd,
})
selectedText.Parent = selectedCard

local teleportButton = create("TextButton", {
    BackgroundColor3 = THEME.AccentA,
    Size = UDim2.new(1, 0, 0, 38),
    AutoButtonColor = false,
    Font = Enum.Font.GothamBold,
    Text = "Teleport to them",
    TextColor3 = Color3.new(1, 1, 1),
    TextSize = 14,
    LayoutOrder = 5,
}, { corner(10) })
teleportButton.Parent = mainPage
gradient(90).Parent = teleportButton
teleportButton.MouseEnter:Connect(function() tween(teleportButton, { BackgroundColor3 = THEME.AccentB }, 0.15) end)
teleportButton.MouseLeave:Connect(function() tween(teleportButton, { BackgroundColor3 = THEME.AccentA }, 0.15) end)

addSectionLabel(mainPage, "FAST TRAVEL", 6)
local fastTravelCard = addCard(mainPage, 44, 7)
local fastTravelTrack, fastTravelKnob, fastTravelButton = addToggleRow(fastTravelCard, "Move fast to them")

local fastTravelSpeedCard = addCard(mainPage, 54, 8)
local fastTravelSpeedLabel = create("TextLabel", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 12, 0, 8),
    Size = UDim2.new(1, -24, 0, 14),
    Font = Enum.Font.Gotham,
    Text = "Travel speed — " .. FAST_TRAVEL_SPEED_DEFAULT,
    TextColor3 = THEME.SubText,
    TextSize = 12,
    TextXAlignment = Enum.TextXAlignment.Left,
})
fastTravelSpeedLabel.Parent = fastTravelSpeedCard

local fastTravelSliderTrack = create("Frame", {
    Position = UDim2.new(0, 12, 0, 32),
    Size = UDim2.new(1, -24, 0, 6),
    BackgroundColor3 = THEME.PanelLight,
}, { corner(3) })
fastTravelSliderTrack.Parent = fastTravelSpeedCard
local fastTravelSliderFill = create("Frame", {
    Size = UDim2.new((FAST_TRAVEL_SPEED_DEFAULT - FAST_TRAVEL_SPEED_MIN) / (FAST_TRAVEL_SPEED_MAX - FAST_TRAVEL_SPEED_MIN), 0, 1, 0),
    BackgroundColor3 = THEME.AccentA,
}, { corner(3) })
fastTravelSliderFill.Parent = fastTravelSliderTrack
gradient(0).Parent = fastTravelSliderFill
local fastTravelSliderKnob = create("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new((FAST_TRAVEL_SPEED_DEFAULT - FAST_TRAVEL_SPEED_MIN) / (FAST_TRAVEL_SPEED_MAX - FAST_TRAVEL_SPEED_MIN), 0, 0.5, 0),
    Size = UDim2.new(0, 16, 0, 16),
    BackgroundColor3 = Color3.new(1, 1, 1),
    ZIndex = 12,
}, { corner(8), stroke(THEME.AccentA, 2) })
fastTravelSliderKnob.Parent = fastTravelSliderTrack

addSectionLabel(mainPage, "SELF", 9)
local respawnCard = addCard(mainPage, 44, 10)
create("TextLabel", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 12, 0, 0),
    Size = UDim2.new(1, -100, 1, 0),
    Font = Enum.Font.GothamMedium,
    Text = "Respawn",
    TextColor3 = THEME.Text,
    TextSize = 13,
    TextXAlignment = Enum.TextXAlignment.Left,
}).Parent = respawnCard

local respawnButton = create("TextButton", {
    Position = UDim2.new(1, -86, 0.5, -13),
    Size = UDim2.new(0, 74, 0, 26),
    BackgroundColor3 = THEME.Danger,
    AutoButtonColor = false,
    Font = Enum.Font.GothamBold,
    Text = "Respawn",
    TextColor3 = Color3.new(1, 1, 1),
    TextSize = 11,
}, { corner(7) })
respawnButton.Parent = respawnCard
respawnButton.MouseEnter:Connect(function() tween(respawnButton, { BackgroundColor3 = Color3.fromRGB(200, 70, 70) }, 0.12) end)
respawnButton.MouseLeave:Connect(function() tween(respawnButton, { BackgroundColor3 = THEME.Danger }, 0.12) end)

-- Only ever affects your own character — kills + respawns yourself.
respawnButton.MouseButton1Click:Connect(function()
    local character = LocalPlayer.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if humanoid then
        -- Temporarily unhook God Mode so the intentional health drop actually sticks.
        -- It re-hooks itself automatically on the next CharacterAdded.
        if godModeHealthConnection then
            godModeHealthConnection:Disconnect()
            godModeHealthConnection = nil
        end
        humanoid.Health = 0
        notify("Respawn", "Respawning...", "info")
    else
        notify("Respawn", "Character not found", "error")
    end
end)

addSectionLabel(mainPage, "GOD MODE", 10)
local godModeCard = addCard(mainPage, 44, 11)
local godModeTrack, godModeKnob, godModeButton = addToggleRow(godModeCard, "No damage")

addSectionLabel(mainPage, "BOOST", 12)
local flingCard = addCard(mainPage, 44, 13)
create("TextLabel", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 12, 0, 0),
    Size = UDim2.new(1, -100, 1, 0),
    Font = Enum.Font.GothamMedium,
    Text = "Fling (jump ~10ft + forward)",
    TextColor3 = THEME.Text,
    TextSize = 13,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextTruncate = Enum.TextTruncate.AtEnd,
}).Parent = flingCard

local flingButton = create("TextButton", {
    Position = UDim2.new(1, -86, 0.5, -13),
    Size = UDim2.new(0, 74, 0, 26),
    BackgroundColor3 = THEME.AccentA,
    AutoButtonColor = false,
    Font = Enum.Font.GothamBold,
    Text = "Fling",
    TextColor3 = Color3.new(1, 1, 1),
    TextSize = 11,
}, { corner(7) })
flingButton.Parent = flingCard
flingButton.MouseEnter:Connect(function() tween(flingButton, { BackgroundColor3 = THEME.AccentB }, 0.12) end)
flingButton.MouseLeave:Connect(function() tween(flingButton, { BackgroundColor3 = THEME.AccentA }, 0.12) end)

local flingHeightCard = addCard(mainPage, 54, 14)
local flingHeightLabel = create("TextLabel", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 12, 0, 8),
    Size = UDim2.new(1, -24, 0, 14),
    Font = Enum.Font.Gotham,
    Text = "Height — " .. FLING_HEIGHT_DEFAULT .. " ft",
    TextColor3 = THEME.SubText,
    TextSize = 12,
    TextXAlignment = Enum.TextXAlignment.Left,
})
flingHeightLabel.Parent = flingHeightCard

local flingHeightSliderTrack = create("Frame", {
    Position = UDim2.new(0, 12, 0, 32),
    Size = UDim2.new(1, -24, 0, 6),
    BackgroundColor3 = THEME.PanelLight,
}, { corner(3) })
flingHeightSliderTrack.Parent = flingHeightCard
local flingHeightSliderFill = create("Frame", {
    Size = UDim2.new((FLING_HEIGHT_DEFAULT - FLING_HEIGHT_MIN) / (FLING_HEIGHT_MAX - FLING_HEIGHT_MIN), 0, 1, 0),
    BackgroundColor3 = THEME.AccentA,
}, { corner(3) })
flingHeightSliderFill.Parent = flingHeightSliderTrack
gradient(0).Parent = flingHeightSliderFill
local flingHeightSliderKnob = create("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new((FLING_HEIGHT_DEFAULT - FLING_HEIGHT_MIN) / (FLING_HEIGHT_MAX - FLING_HEIGHT_MIN), 0, 0.5, 0),
    Size = UDim2.new(0, 16, 0, 16),
    BackgroundColor3 = Color3.new(1, 1, 1),
    ZIndex = 12,
}, { corner(8), stroke(THEME.AccentA, 2) })
flingHeightSliderKnob.Parent = flingHeightSliderTrack

local flingForwardCard = addCard(mainPage, 54, 15)
local flingForwardLabel = create("TextLabel", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 12, 0, 8),
    Size = UDim2.new(1, -24, 0, 14),
    Font = Enum.Font.Gotham,
    Text = "Forward push — " .. FLING_FORWARD_DEFAULT,
    TextColor3 = THEME.SubText,
    TextSize = 12,
    TextXAlignment = Enum.TextXAlignment.Left,
})
flingForwardLabel.Parent = flingForwardCard

local flingForwardSliderTrack = create("Frame", {
    Position = UDim2.new(0, 12, 0, 32),
    Size = UDim2.new(1, -24, 0, 6),
    BackgroundColor3 = THEME.PanelLight,
}, { corner(3) })
flingForwardSliderTrack.Parent = flingForwardCard
local flingForwardSliderFill = create("Frame", {
    Size = UDim2.new((FLING_FORWARD_DEFAULT - FLING_FORWARD_MIN) / (FLING_FORWARD_MAX - FLING_FORWARD_MIN), 0, 1, 0),
    BackgroundColor3 = THEME.AccentA,
}, { corner(3) })
flingForwardSliderFill.Parent = flingForwardSliderTrack
gradient(0).Parent = flingForwardSliderFill
local flingForwardSliderKnob = create("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new((FLING_FORWARD_DEFAULT - FLING_FORWARD_MIN) / (FLING_FORWARD_MAX - FLING_FORWARD_MIN), 0, 0.5, 0),
    Size = UDim2.new(0, 16, 0, 16),
    BackgroundColor3 = Color3.new(1, 1, 1),
    ZIndex = 12,
}, { corner(8), stroke(THEME.AccentA, 2) })
flingForwardSliderKnob.Parent = flingForwardSliderTrack

-- ============================================================
-- TAB 2: FLY
-- ============================================================
createTabButton("Fly", "F", 2)
local flyPage = createPage("Fly")

addSectionLabel(flyPage, "FLY MODE", 1)

local flyToggleCard = addCard(flyPage, 44, 2)
local toggleTrack, toggleKnob, toggleButton = addToggleRow(flyToggleCard, "Enabled")

addSectionLabel(flyPage, "SPEED", 3)
local speedCard = addCard(flyPage, 54, 4)
local speedLabel = create("TextLabel", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 12, 0, 8),
    Size = UDim2.new(1, -24, 0, 14),
    Font = Enum.Font.Gotham,
    Text = "Fly speed — " .. flySpeed,
    TextColor3 = THEME.SubText,
    TextSize = 12,
    TextXAlignment = Enum.TextXAlignment.Left,
})
speedLabel.Parent = speedCard

local sliderTrack = create("Frame", {
    Position = UDim2.new(0, 12, 0, 32),
    Size = UDim2.new(1, -24, 0, 6),
    BackgroundColor3 = THEME.PanelLight,
}, { corner(3) })
sliderTrack.Parent = speedCard
local sliderFill = create("Frame", {
    Size = UDim2.new((flySpeed - FLY_SPEED_MIN) / (FLY_SPEED_MAX - FLY_SPEED_MIN), 0, 1, 0),
    BackgroundColor3 = THEME.AccentA,
}, { corner(3) })
sliderFill.Parent = sliderTrack
gradient(0).Parent = sliderFill
local sliderKnob = create("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new((flySpeed - FLY_SPEED_MIN) / (FLY_SPEED_MAX - FLY_SPEED_MIN), 0, 0.5, 0),
    Size = UDim2.new(0, 16, 0, 16),
    BackgroundColor3 = Color3.new(1, 1, 1),
    ZIndex = 12,
}, { corner(8), stroke(THEME.AccentA, 2) })
sliderKnob.Parent = sliderTrack

addSectionLabel(flyPage, "KEYBIND", 5)
local keybindCard = addCard(flyPage, 44, 6)
create("TextLabel", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 12, 0, 0),
    Size = UDim2.new(1, -110, 1, 0),
    Font = Enum.Font.GothamMedium,
    Text = "Toggle fly hotkey",
    TextColor3 = THEME.Text,
    TextSize = 13,
    TextXAlignment = Enum.TextXAlignment.Left,
}).Parent = keybindCard

local keybindButton = create("TextButton", {
    Position = UDim2.new(1, -92, 0.5, -14),
    Size = UDim2.new(0, 80, 0, 28),
    BackgroundColor3 = THEME.PanelLight,
    AutoButtonColor = false,
    Font = Enum.Font.GothamBold,
    Text = keyCodeName(flyKeybind),
    TextColor3 = THEME.Text,
    TextSize = 12,
}, { corner(7) })
keybindButton.Parent = keybindCard

addSectionLabel(flyPage, "NO-CLIP", 7)
local noclipCard = addCard(flyPage, 44, 8)
local noclipTrack, noclipKnob, noclipButton = addToggleRow(noclipCard, "Enabled")

create("TextLabel", {
    BackgroundTransparency = 1,
    Size = UDim2.new(1, 0, 0, 16),
    Font = Enum.Font.Gotham,
    Text = "WASD move · Space up · Ctrl down",
    TextColor3 = THEME.SubText,
    TextSize = 11,
    TextXAlignment = Enum.TextXAlignment.Left,
    LayoutOrder = 9,
}).Parent = flyPage

-- ============================================================
-- TAB 3: SETTINGS
-- ============================================================
createTabButton("Settings", "S", 3)
local settingsPage = createPage("Settings")

addSectionLabel(settingsPage, "PREFERENCES", 1)
local notifCard = addCard(settingsPage, 44, 2)
local notifToggleTrack, notifToggleKnob, notifToggleButton = addToggleRow(notifCard, "Notifications")
tween(notifToggleTrack, { BackgroundColor3 = THEME.AccentA }, 0)
tween(notifToggleKnob, { Position = UDim2.new(1, -20, 0.5, -9), BackgroundColor3 = Color3.new(1, 1, 1) }, 0)

notifToggleButton.MouseButton1Click:Connect(function()
    notificationsEnabled = not notificationsEnabled
    if notificationsEnabled then
        tween(notifToggleTrack, { BackgroundColor3 = THEME.AccentA }, 0.15)
        tween(notifToggleKnob, { Position = UDim2.new(1, -20, 0.5, -9) }, 0.15)
    else
        tween(notifToggleTrack, { BackgroundColor3 = THEME.PanelLight }, 0.15)
        tween(notifToggleKnob, { Position = UDim2.new(0, 2, 0.5, -9) }, 0.15)
    end
end)

addSectionLabel(settingsPage, "ABOUT", 3)
local aboutCard = addCard(settingsPage, 60, 4)
create("TextLabel", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 12, 0, 8),
    Size = UDim2.new(1, -24, 0, 16),
    Font = Enum.Font.GothamBold,
    Text = "Player Tools v5.0",
    TextColor3 = THEME.Text,
    TextSize = 13,
    TextXAlignment = Enum.TextXAlignment.Left,
}).Parent = aboutCard
create("TextLabel", {
    BackgroundTransparency = 1,
    Position = UDim2.new(0, 12, 0, 28),
    Size = UDim2.new(1, -24, 0, 16),
    Font = Enum.Font.Gotham,
    Text = "Teleport, fly, no-clip & respawn",
    TextColor3 = THEME.SubText,
    TextSize = 11,
    TextXAlignment = Enum.TextXAlignment.Left,
}).Parent = aboutCard

selectTab("Main")

-- ============================================================
-- WINDOW OPEN / CLOSE / MINIMIZE + REOPEN BUBBLE
-- ============================================================
local isOpen, isMinimized = false, false

local reopenBubble = create("TextButton", {
    Size = UDim2.new(0, 50, 0, 50),
    Position = UDim2.new(0, 24, 0.5, -25),
    BackgroundColor3 = THEME.AccentA,
    AutoButtonColor = false,
    Text = "",
    Visible = false,
    ZIndex = 10,
}, { corner(25) })
reopenBubble.Parent = screenGui
gradient(45).Parent = reopenBubble
addShadow(reopenBubble, 30, 0.6)
create("TextLabel", {
    BackgroundTransparency = 1, Size = UDim2.new(1, 0, 1, 0),
    Font = Enum.Font.GothamBold, Text = ">", TextColor3 = Color3.new(1, 1, 1), TextSize = 20, ZIndex = 11,
}).Parent = reopenBubble

local function openWindow()
    isOpen = true
    window.Visible = true
    reopenBubble.Visible = false
    tween(window, { Size = UDim2.new(0, WINDOW_WIDTH, 0, WINDOW_HEIGHT) }, 0.3, Enum.EasingStyle.Back)
end

local function closeWindow()
    isOpen = false
    tween(window, { Size = UDim2.new(0, WINDOW_WIDTH, 0, 0) }, 0.22)
    task.delay(0.22, function()
        if not isOpen then
            window.Visible = false
            reopenBubble.Visible = true
            reopenBubble.Size = UDim2.new(0, 0, 0, 0)
            tween(reopenBubble, { Size = UDim2.new(0, 50, 0, 50) }, 0.2, Enum.EasingStyle.Back)
        end
    end)
end

local function setMinimized(min)
    isMinimized = min
    bodyFrame.Visible = not min
    minimizeBtn.Text = min and "+" or "-"
    tween(window, { Size = UDim2.new(0, WINDOW_WIDTH, 0, min and 42 or WINDOW_HEIGHT) }, 0.22)
end

closeBtn.MouseButton1Click:Connect(closeWindow)
minimizeBtn.MouseButton1Click:Connect(function() setMinimized(not isMinimized) end)

do
    local dragging, dragStart, startPos, moved = false, nil, nil, false
    reopenBubble.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging, moved = true, false
            dragStart, startPos = input.Position, reopenBubble.Position
        end
    end)
    reopenBubble.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
            if not moved then openWindow() end
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            if delta.Magnitude > 4 then moved = true end
            reopenBubble.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
end

do
    local dragging, dragStart, startPos = false, nil, nil
    topBar.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart, startPos = input.Position, window.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            local viewport = workspace.CurrentCamera.ViewportSize
            local newX = math.clamp(startPos.X.Offset + delta.X, 0, viewport.X - WINDOW_WIDTH)
            local newY = math.clamp(startPos.Y.Offset + delta.Y, 0, viewport.Y - 42)
            window.Position = UDim2.new(0, newX, 0, newY)
        end
    end)
end

-- ============================================================
-- FLY LOGIC
-- ============================================================
local flying = false
local keysDown = {}
local flyConnection, flyBodyVelocity = nil, nil
local awaitingKeybind = false

local function setToggleVisual(track, knob, on)
    if on then
        tween(track, { BackgroundColor3 = THEME.AccentA }, 0.15)
        tween(knob, { Position = UDim2.new(1, -20, 0.5, -9), BackgroundColor3 = Color3.new(1, 1, 1) }, 0.15)
    else
        tween(track, { BackgroundColor3 = THEME.PanelLight }, 0.15)
        tween(knob, { Position = UDim2.new(0, 2, 0.5, -9), BackgroundColor3 = THEME.SubText }, 0.15)
    end
end

local function stopFlying(silent)
    flying = false
    setToggleVisual(toggleTrack, toggleKnob, false)
    if flyConnection then flyConnection:Disconnect(); flyConnection = nil end
    if flyBodyVelocity then flyBodyVelocity:Destroy(); flyBodyVelocity = nil end

    local character = LocalPlayer.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if humanoid then
        humanoid.PlatformStand = false
        humanoid:SetStateEnabled(Enum.HumanoidStateType.Jumping, true)
        humanoid:SetStateEnabled(Enum.HumanoidStateType.Freefall, true)
    end
    if not silent then notify("Fly", "Fly disabled", "info") end
end

local function startFlying()
    local character = LocalPlayer.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local root = character and character:FindFirstChild("HumanoidRootPart")
    if not (humanoid and root) then
        notify("Fly", "Character not ready", "error")
        return
    end

    flying = true
    setToggleVisual(toggleTrack, toggleKnob, true)
    notify("Fly", "Fly enabled", "success")

    humanoid.PlatformStand = true
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Jumping, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Freefall, false)

    flyBodyVelocity = create("BodyVelocity", {
        Name = "FlyVelocity",
        MaxForce = Vector3.new(math.huge, math.huge, math.huge),
        Velocity = Vector3.new(),
    })
    flyBodyVelocity.Parent = root

    flyConnection = RunService.Heartbeat:Connect(function()
        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if not (hrp and flyBodyVelocity and flyBodyVelocity.Parent) then
            stopFlying(true)
            return
        end
        local camera = workspace.CurrentCamera
        local moveVector = Vector3.new()
        if keysDown[Enum.KeyCode.W] then moveVector += camera.CFrame.LookVector end
        if keysDown[Enum.KeyCode.S] then moveVector -= camera.CFrame.LookVector end
        if keysDown[Enum.KeyCode.A] then moveVector -= camera.CFrame.RightVector end
        if keysDown[Enum.KeyCode.D] then moveVector += camera.CFrame.RightVector end
        if keysDown[Enum.KeyCode.Space] then moveVector += Vector3.new(0, 1, 0) end
        if keysDown[Enum.KeyCode.LeftControl] then moveVector -= Vector3.new(0, 1, 0) end
        flyBodyVelocity.Velocity = moveVector.Magnitude > 0 and moveVector.Unit * flySpeed or Vector3.new()
    end)
end

toggleButton.MouseButton1Click:Connect(function()
    if flying then stopFlying() else startFlying() end
end)

keybindButton.MouseButton1Click:Connect(function()
    awaitingKeybind = true
    keybindButton.Text = "..."
end)

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if awaitingKeybind then
        if input.UserInputType == Enum.UserInputType.Keyboard then
            flyKeybind = input.KeyCode
            keybindButton.Text = keyCodeName(flyKeybind)
            awaitingKeybind = false
        end
        return
    end
    if gameProcessed then return end
    keysDown[input.KeyCode] = true
    if input.KeyCode == flyKeybind then
        if flying then stopFlying() else startFlying() end
    end
end)
UserInputService.InputEnded:Connect(function(input)
    keysDown[input.KeyCode] = nil
end)

-- Speed slider drag logic
do
    local dragging = false
    local function updateFromX(xPos)
        local relative = math.clamp((xPos - sliderTrack.AbsolutePosition.X) / sliderTrack.AbsoluteSize.X, 0, 1)
        flySpeed = math.floor(FLY_SPEED_MIN + relative * (FLY_SPEED_MAX - FLY_SPEED_MIN) + 0.5)
        sliderFill.Size = UDim2.new(relative, 0, 1, 0)
        sliderKnob.Position = UDim2.new(relative, 0, 0.5, 0)
        speedLabel.Text = "Fly speed — " .. flySpeed
    end
    sliderTrack.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            updateFromX(input.Position.X)
        end
    end)
    sliderKnob.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            updateFromX(input.Position.X)
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

-- Fast Travel speed slider drag logic
do
    local dragging = false
    local function updateFromX(xPos)
        local relative = math.clamp((xPos - fastTravelSliderTrack.AbsolutePosition.X) / fastTravelSliderTrack.AbsoluteSize.X, 0, 1)
        fastTravelSpeed = math.floor(FAST_TRAVEL_SPEED_MIN + relative * (FAST_TRAVEL_SPEED_MAX - FAST_TRAVEL_SPEED_MIN) + 0.5)
        fastTravelSliderFill.Size = UDim2.new(relative, 0, 1, 0)
        fastTravelSliderKnob.Position = UDim2.new(relative, 0, 0.5, 0)
        fastTravelSpeedLabel.Text = "Travel speed — " .. fastTravelSpeed
    end
    fastTravelSliderTrack.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            updateFromX(input.Position.X)
        end
    end)
    fastTravelSliderKnob.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            updateFromX(input.Position.X)
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

-- Fling height slider drag logic
do
    local dragging = false
    local function updateFromX(xPos)
        local relative = math.clamp((xPos - flingHeightSliderTrack.AbsolutePosition.X) / flingHeightSliderTrack.AbsoluteSize.X, 0, 1)
        flingHeight = math.floor(FLING_HEIGHT_MIN + relative * (FLING_HEIGHT_MAX - FLING_HEIGHT_MIN) + 0.5)
        flingHeightSliderFill.Size = UDim2.new(relative, 0, 1, 0)
        flingHeightSliderKnob.Position = UDim2.new(relative, 0, 0.5, 0)
        flingHeightLabel.Text = "Height — " .. flingHeight .. " ft"
    end
    flingHeightSliderTrack.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            updateFromX(input.Position.X)
        end
    end)
    flingHeightSliderKnob.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            updateFromX(input.Position.X)
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

-- Fling forward push slider drag logic
do
    local dragging = false
    local function updateFromX(xPos)
        local relative = math.clamp((xPos - flingForwardSliderTrack.AbsolutePosition.X) / flingForwardSliderTrack.AbsoluteSize.X, 0, 1)
        flingForward = math.floor(FLING_FORWARD_MIN + relative * (FLING_FORWARD_MAX - FLING_FORWARD_MIN) + 0.5)
        flingForwardSliderFill.Size = UDim2.new(relative, 0, 1, 0)
        flingForwardSliderKnob.Position = UDim2.new(relative, 0, 0.5, 0)
        flingForwardLabel.Text = "Forward push — " .. flingForward
    end
    flingForwardSliderTrack.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            updateFromX(input.Position.X)
        end
    end)
    flingForwardSliderKnob.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            updateFromX(input.Position.X)
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

-- ============================================================
-- NO-CLIP LOGIC  (self only — lets you walk through walls)
-- ============================================================
local noclipEnabled = false
local noclipDescendantConnection = nil
local noclipHeartbeatConnection = nil
local originalCanCollide = setmetatable({}, { __mode = "k" }) -- weak keys, auto-cleans on part destroy

local function noclipPart(part)
    if part:IsA("BasePart") then
        if originalCanCollide[part] == nil then
            originalCanCollide[part] = part.CanCollide
        end
        part.CanCollide = false
    end
end

local function applyNoclip(character)
    for _, part in ipairs(character:GetDescendants()) do
        noclipPart(part)
    end
    noclipDescendantConnection = character.DescendantAdded:Connect(function(part)
        if noclipEnabled then
            task.defer(noclipPart, part) -- defer so newly-added parts finish initializing first
        end
    end)
    -- Roblox can silently flip CanCollide back on (state changes, tools, respawned
    -- limbs, etc.), so keep re-forcing it every frame while no-clip is on.
    if noclipHeartbeatConnection then noclipHeartbeatConnection:Disconnect() end
    noclipHeartbeatConnection = RunService.Heartbeat:Connect(function()
        if not noclipEnabled then return end
        local char = LocalPlayer.Character
        if not char then return end
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") and part.CanCollide then
                noclipPart(part)
            end
        end
    end)
end

local function removeNoclip(character)
    if noclipDescendantConnection then
        noclipDescendantConnection:Disconnect()
        noclipDescendantConnection = nil
    end
    if noclipHeartbeatConnection then
        noclipHeartbeatConnection:Disconnect()
        noclipHeartbeatConnection = nil
    end
    if character then
        for _, part in ipairs(character:GetDescendants()) do
            if part:IsA("BasePart") and originalCanCollide[part] ~= nil then
                part.CanCollide = originalCanCollide[part]
            end
        end
    end
end

local function setNoclip(enabled)
    noclipEnabled = enabled
    setToggleVisual(noclipTrack, noclipKnob, enabled)
    local character = LocalPlayer.Character
    if not character then return end
    if enabled then
        applyNoclip(character)
        notify("No-clip", "No-clip enabled", "success")
    else
        removeNoclip(character)
        notify("No-clip", "No-clip disabled", "info")
    end
end

noclipButton.MouseButton1Click:Connect(function()
    setNoclip(not noclipEnabled)
end)

-- Reset fly/no-clip state on respawn so a fresh character isn't stuck
LocalPlayer.CharacterAdded:Connect(function(character)
    stopFlying(true)
    if noclipEnabled then
        -- re-apply to the new character rather than turning it off
        task.defer(applyNoclip, character)
    end
end)

-- ============================================================
-- PLAYER LIST (search + avatar rows) for the Main tab
-- ============================================================
local selectedPlayer = nil
local rowsByPlayer = {}

local function selectPlayer(player)
    selectedPlayer = player
    selectedText.Text = player.Name
    selectedText.TextColor3 = THEME.Text
    for p, row in pairs(rowsByPlayer) do
        tween(row, { BackgroundColor3 = (p == player) and THEME.AccentA or THEME.PanelLight }, 0.12)
    end
end

local function getThumbnail(player)
    local ok, content = pcall(function()
        return Players:GetUserThumbnailAsync(player.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size48x48)
    end)
    if ok then return content end
    return "rbxasset://textures/ui/GuiImagePlaceholder.png"
end

local function createPlayerRow(player)
    local row = create("TextButton", {
        Name = player.Name,
        Size = UDim2.new(1, 0, 0, 40),
        BackgroundColor3 = THEME.PanelLight,
        AutoButtonColor = false,
        Text = "",
    }, { corner(8) })
    row.Parent = listCard

    local avatar = create("ImageLabel", {
        Position = UDim2.new(0, 5, 0.5, -14),
        Size = UDim2.new(0, 28, 0, 28),
        BackgroundColor3 = THEME.Panel,
        Image = "",
    }, { corner(14) })
    avatar.Parent = row
    task.spawn(function() avatar.Image = getThumbnail(player) end)

    create("TextLabel", {
        BackgroundTransparency = 1,
        Position = UDim2.new(0, 42, 0, 0),
        Size = UDim2.new(1, -50, 1, 0),
        Font = Enum.Font.GothamMedium,
        Text = player.Name,
        TextColor3 = THEME.Text,
        TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }).Parent = row

    row.MouseEnter:Connect(function()
        if player ~= selectedPlayer then tween(row, { BackgroundColor3 = THEME.Panel }, 0.12) end
    end)
    row.MouseLeave:Connect(function()
        if player ~= selectedPlayer then tween(row, { BackgroundColor3 = THEME.PanelLight }, 0.12) end
    end)
    row.MouseButton1Click:Connect(function() selectPlayer(player) end)

    rowsByPlayer[player] = row
    return row
end

local function applySearchFilter()
    local query = searchBox.Text:lower()
    for player, row in pairs(rowsByPlayer) do
        row.Visible = query == "" or player.Name:lower():find(query, 1, true) ~= nil
    end
end

local function populatePlayerList()
    for player, row in pairs(rowsByPlayer) do
        if not player.Parent then row:Destroy(); rowsByPlayer[player] = nil end
    end
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and not rowsByPlayer[player] then
            createPlayerRow(player)
        end
    end
    applySearchFilter()
    if selectedPlayer and not selectedPlayer.Parent then
        selectedPlayer = nil
        selectedText.Text = "No player selected"
        selectedText.TextColor3 = THEME.SubText
    end
end

searchBox:GetPropertyChangedSignal("Text"):Connect(applySearchFilter)
Players.PlayerAdded:Connect(function() task.wait(0.5); populatePlayerList() end)
Players.PlayerRemoving:Connect(function() task.wait(); populatePlayerList() end)
populatePlayerList()

-- ============================================================
-- TELEPORT LOGIC  (moves only YOUR OWN character)
-- ============================================================
teleportButton.MouseButton1Click:Connect(function()
    if not selectedPlayer or not selectedPlayer.Parent then
        notify("Teleport", "Pick a player first", "error")
        return
    end

    local myCharacter = LocalPlayer.Character
    local myHumanoid = myCharacter and myCharacter:FindFirstChildOfClass("Humanoid")
    local myRoot = myCharacter and myCharacter:FindFirstChild("HumanoidRootPart")
    local targetCharacter = selectedPlayer.Character
    local targetRoot = targetCharacter and targetCharacter:FindFirstChild("HumanoidRootPart")

    if not (myRoot and targetRoot) then
        notify("Teleport", "Character not ready", "error")
        return
    end

    local offset = targetRoot.CFrame * CFrame.new(3, 0, 0)

    if myHumanoid and not myHumanoid.PlatformStand then
        if myHumanoid:GetState() == Enum.HumanoidStateType.Seated then myHumanoid.Sit = false end
        myHumanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
    end

    myRoot.AssemblyLinearVelocity = Vector3.new()
    myRoot.AssemblyAngularVelocity = Vector3.new()
    myRoot.CFrame = offset + Vector3.new(0, 0.5, 0)

    notify("Teleport", "Teleported to " .. selectedPlayer.Name, "success")
end)

-- ============================================================
-- FAST TRAVEL LOGIC  (self only — flies YOUR character to the
-- selected player at high speed, then auto-stops on arrival)
-- ============================================================
local FAST_TRAVEL_ARRIVE_DISTANCE = 6

local fastTravelling = false
local fastTravelConnection, fastTravelBodyVelocity = nil, nil

local function stopFastTravel(silent, arrived)
    fastTravelling = false
    setToggleVisual(fastTravelTrack, fastTravelKnob, false)
    if fastTravelConnection then fastTravelConnection:Disconnect(); fastTravelConnection = nil end
    if fastTravelBodyVelocity then fastTravelBodyVelocity:Destroy(); fastTravelBodyVelocity = nil end

    local character = LocalPlayer.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if humanoid then
        humanoid.PlatformStand = false
        humanoid:SetStateEnabled(Enum.HumanoidStateType.Jumping, true)
        humanoid:SetStateEnabled(Enum.HumanoidStateType.Freefall, true)
    end

    if not silent then
        if arrived then
            notify("Fast Travel", "Arrived at " .. (selectedPlayer and selectedPlayer.Name or "player"), "success")
        else
            notify("Fast Travel", "Stopped", "info")
        end
    end
end

local function startFastTravel()
    if not selectedPlayer or not selectedPlayer.Parent then
        notify("Fast Travel", "Pick a player first", "error")
        return
    end

    local character = LocalPlayer.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local root = character and character:FindFirstChild("HumanoidRootPart")
    if not (humanoid and root) then
        notify("Fast Travel", "Character not ready", "error")
        return
    end

    -- Don't run at the same time as fly — both drive the root with a BodyVelocity.
    if flying then stopFlying(true) end

    fastTravelling = true
    setToggleVisual(fastTravelTrack, fastTravelKnob, true)
    notify("Fast Travel", "Heading to " .. selectedPlayer.Name .. "...", "info")

    humanoid.PlatformStand = true
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Jumping, false)
    humanoid:SetStateEnabled(Enum.HumanoidStateType.Freefall, false)

    fastTravelBodyVelocity = create("BodyVelocity", {
        Name = "FastTravelVelocity",
        MaxForce = Vector3.new(math.huge, math.huge, math.huge),
        Velocity = Vector3.new(),
    })
    fastTravelBodyVelocity.Parent = root

    fastTravelConnection = RunService.Heartbeat:Connect(function()
        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if not (hrp and fastTravelBodyVelocity and fastTravelBodyVelocity.Parent) then
            stopFastTravel(true)
            return
        end
        if not (selectedPlayer and selectedPlayer.Parent) then
            stopFastTravel(false, false)
            return
        end
        local targetCharacter = selectedPlayer.Character
        local targetRoot = targetCharacter and targetCharacter:FindFirstChild("HumanoidRootPart")
        if not targetRoot then
            stopFastTravel(false, false)
            return
        end

        local toTarget = targetRoot.Position - hrp.Position
        local distance = toTarget.Magnitude
        if distance <= FAST_TRAVEL_ARRIVE_DISTANCE then
            stopFastTravel(false, true)
            return
        end
        fastTravelBodyVelocity.Velocity = toTarget.Unit * fastTravelSpeed
    end)
end

fastTravelButton.MouseButton1Click:Connect(function()
    if fastTravelling then stopFastTravel(false, false) else startFastTravel() end
end)

-- Stop fast travel if fly is turned on manually, so they never fight over the root
toggleButton.MouseButton1Click:Connect(function()
    if fastTravelling then stopFastTravel(true) end
end)

-- Reset fast travel state on respawn
LocalPlayer.CharacterAdded:Connect(function()
    stopFastTravel(true)
end)

-- ============================================================
-- FLING LOGIC  (self only — one-shot jump boost: height + forward
-- push are adjustable via the sliders on the Main tab)
-- ============================================================

flingButton.MouseButton1Click:Connect(function()
    local character = LocalPlayer.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local root = character and character:FindFirstChild("HumanoidRootPart")
    if not (humanoid and root) then
        notify("Fling", "Character not ready", "error")
        return
    end

    -- End any fly/fast-travel first so they don't fight this impulse
    if flying then stopFlying(true) end
    if fastTravelling then stopFastTravel(true) end

    if humanoid:GetState() == Enum.HumanoidStateType.Seated then humanoid.Sit = false end
    humanoid:ChangeState(Enum.HumanoidStateType.Freefall)

    local gravity = workspace.Gravity
    local upSpeed = math.sqrt(2 * gravity * flingHeight)
    local forward = root.CFrame.LookVector * flingForward
    local launchVelocity = Vector3.new(forward.X, upSpeed, forward.Z)

    -- Setting AssemblyLinearVelocity once gets overwritten almost instantly by the
    -- humanoid's own movement controller (especially the horizontal component when
    -- you're not actively holding a direction). A short, high-force BodyVelocity
    -- burst pushes through that so the launch actually sticks.
    local flingVelocity = create("BodyVelocity", {
        Name = "FlingVelocity",
        MaxForce = Vector3.new(math.huge, math.huge, math.huge),
        Velocity = launchVelocity,
    })
    flingVelocity.Parent = root

    task.delay(0.15, function()
        if flingVelocity and flingVelocity.Parent then
            flingVelocity:Destroy()
        end
    end)

    notify("Fling", "Wheee!", "success")
end)

-- ============================================================
-- GOD MODE LOGIC  (self only — instantly heals back to full any
-- time your own character takes damage)
-- ============================================================
local godModeDiedConnection = nil
local godModeOriginalBreakJoints = nil

local function hookGodModeHumanoid(humanoid)
    if godModeHealthConnection then
        godModeHealthConnection:Disconnect()
        godModeHealthConnection = nil
    end
    if godModeDiedConnection then
        godModeDiedConnection:Disconnect()
        godModeDiedConnection = nil
    end

    -- Prevent the ragdoll/joint-break on death so a revive attempt (below) has
    -- an actual character left to revive.
    godModeOriginalBreakJoints = humanoid.BreakJointsOnDeath
    humanoid.BreakJointsOnDeath = false

    -- BUG FIX: this used to require health > 0, which meant a single hit that
    -- dropped you straight to 0 was never caught — exactly the hit God Mode is
    -- supposed to stop. Now it catches any drop below max, including to 0.
    godModeHealthConnection = humanoid.HealthChanged:Connect(function(health)
        if godModeEnabled and health < humanoid.MaxHealth then
            humanoid.Health = humanoid.MaxHealth
        end
    end)

    -- Backstop: if the engine still registers a death before our health hook
    -- can react, try to revive immediately since joints weren't broken.
    godModeDiedConnection = humanoid.Died:Connect(function()
        if godModeEnabled then
            task.defer(function()
                if humanoid and humanoid.Parent then
                    humanoid.Health = humanoid.MaxHealth
                end
            end)
        end
    end)
end

local function unhookGodModeHumanoid(humanoid)
    if godModeHealthConnection then
        godModeHealthConnection:Disconnect()
        godModeHealthConnection = nil
    end
    if godModeDiedConnection then
        godModeDiedConnection:Disconnect()
        godModeDiedConnection = nil
    end
    if humanoid and humanoid.Parent and godModeOriginalBreakJoints ~= nil then
        humanoid.BreakJointsOnDeath = godModeOriginalBreakJoints
    end
end

local function setGodMode(enabled)
    godModeEnabled = enabled
    setToggleVisual(godModeTrack, godModeKnob, enabled)
    local character = LocalPlayer.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if enabled then
        if humanoid then
            hookGodModeHumanoid(humanoid)
            humanoid.Health = humanoid.MaxHealth
        end
        notify("God Mode", "God mode enabled", "success")
    else
        unhookGodModeHumanoid(humanoid)
        notify("God Mode", "God mode disabled", "info")
    end
end

godModeButton.MouseButton1Click:Connect(function()
    setGodMode(not godModeEnabled)
end)

-- Re-hook on every respawn so a fresh character stays protected if God Mode is on
LocalPlayer.CharacterAdded:Connect(function(character)
    if godModeEnabled then
        local humanoid = character:WaitForChild("Humanoid")
        hookGodModeHumanoid(humanoid)
        humanoid.Health = humanoid.MaxHealth
    end
end)

-- Hook the character that's already loaded, if any, in case God Mode gets
-- turned on before any respawn happens
do
    local existingHumanoid = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
    if existingHumanoid and godModeEnabled then
        hookGodModeHumanoid(existingHumanoid)
    end
end

-- ============================================================
-- BOOT
-- ============================================================
window.Visible = true
openWindow()
