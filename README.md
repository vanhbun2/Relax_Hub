local VERSION = "2.0.0"
local DEVELOPER = "RELAX Project"
local ENV_KEY = "__RELAX_HUB"
local CONFIG_DIR = "RELAX"
local CONFIG_FILE = "RELAX/config.json"

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local HttpService = game:GetService("HttpService")
local MarketplaceService = game:GetService("MarketplaceService")
local ContentProvider = game:GetService("ContentProvider")
local SoundService = game:GetService("SoundService")
local GuiService = game:GetService("GuiService")
local Stats = game:GetService("Stats")
local okCoreGui, CoreGui = pcall(game.GetService, game, "CoreGui")
if not okCoreGui then CoreGui = nil end

if not game:IsLoaded() then game.Loaded:Wait() end
local LocalPlayer = Players.LocalPlayer
while not LocalPlayer do
    task.wait()
    LocalPlayer = Players.LocalPlayer
end

local Env = (type(getgenv) == "function" and getgenv()) or _G
if type(Env[ENV_KEY]) == "table" and type(Env[ENV_KEY].Destroy) == "function" then
    pcall(Env[ENV_KEY].Destroy, Env[ENV_KEY])
end
Env[ENV_KEY] = nil
do
    local oldCat = rawget(Env, "CatSettingsUnload")
    if type(oldCat) == "function" then pcall(oldCat) end
end

local Config = { Ext = {} }

local Caps = {
    Executor = "Standard Roblox client (no executor)",
    GetHui = (type(gethui) == "function") and gethui or nil,
    Protect = (type(syn) == "table" and type(syn.protect_gui) == "function" and syn.protect_gui)
        or (type(protectgui) == "function" and protectgui)
        or (type(protect_gui) == "function" and protect_gui) or nil,
    Clipboard = (type(setclipboard) == "function" and setclipboard)
        or (type(toclipboard) == "function" and toclipboard)
        or (type(set_clipboard) == "function" and set_clipboard)
        or (type(Clipboard) == "table" and type(Clipboard.set) == "function" and Clipboard.set) or nil,
    WriteFile = (type(writefile) == "function") and writefile or nil,
    ReadFile = (type(readfile) == "function") and readfile or nil,
    IsFile = (type(isfile) == "function") and isfile or nil,
    MakeFolder = (type(makefolder) == "function") and makefolder or nil,
    IsFolder = (type(isfolder) == "function") and isfolder or nil,
    ListFiles = (type(listfiles) == "function") and listfiles or nil,
    DelFile = (type(delfile) == "function") and delfile or nil,
    CustomAsset = (type(getcustomasset) == "function" and getcustomasset)
        or (type(getsynasset) == "function" and getsynasset) or nil,
    Request = (type(request) == "function" and request)
        or (type(http_request) == "function" and http_request)
        or (type(syn) == "table" and type(syn.request) == "function" and syn.request)
        or (type(fluxus) == "table" and type(fluxus.request) == "function" and fluxus.request)
        or (type(http) == "table" and type(http.request) == "function" and http.request) or nil,
}
Caps.FileIO = (Caps.WriteFile ~= nil and Caps.ReadFile ~= nil and Caps.IsFile ~= nil)
if type(identifyexecutor) == "function" then
    local ok, name, ver = pcall(identifyexecutor)
    if ok and name then Caps.Executor = tostring(name) .. (ver and (" " .. tostring(ver)) or "") end
end

local WHITE, BLACK = Color3.new(1, 1, 1), Color3.new(0, 0, 0)

local function clamp(v, lo, hi) return math.max(lo, math.min(hi, v)) end
local function round(v, step)
    step = step or 1
    return math.floor(v / step + 0.5) * step
end
local function fmtHMS(sec)
    sec = math.max(0, math.floor(sec))
    return string.format("%02d:%02d:%02d", sec // 3600, (sec % 3600) // 60, sec % 60)
end
local function fmtMS(sec)
    sec = math.max(0, math.floor(sec))
    return string.format("%d:%02d", sec // 60, sec % 60)
end

local Maid = {}
Maid.__index = Maid
function Maid.new() return setmetatable({ _tasks = {} }, Maid) end
function Maid:Give(item)
    if item ~= nil then self._tasks[#self._tasks + 1] = item end
    return item
end
function Maid:Clean()
    local tasks = self._tasks
    self._tasks = {}
    for i = #tasks, 1, -1 do
        local t = tasks[i]
        local ty = typeof(t)
        if ty == "RBXScriptConnection" then
            pcall(t.Disconnect, t)
        elseif ty == "Instance" then
            pcall(t.Destroy, t)
        elseif ty == "function" then
            pcall(t)
        elseif ty == "thread" then
            pcall(task.cancel, t)
        elseif ty == "table" and type(t.Destroy) == "function" then
            pcall(t.Destroy, t)
        end
    end
end
function Maid:Count() return #self._tasks end

local Hub = { Version = VERSION, Maid = Maid.new(), Destroyed = false, StartClock = os.clock() }
local Notifier = {}

local debounceTokens = {}
local function debounce(key, delay, fn)
    local token = (debounceTokens[key] or 0) + 1
    debounceTokens[key] = token
    task.delay(delay, function()
        if debounceTokens[key] == token and not Hub.Destroyed then
            local ok, err = pcall(fn)
            if not ok then warn("[RELAX] " .. tostring(err)) end
        end
    end)
end

local function runCallback(name, cb, ...)
    if type(cb) ~= "function" then return end
    local ok, err = pcall(cb, ...)
    if not ok then
        warn(string.format("[RELAX] Callback error in '%s': %s", tostring(name), tostring(err)))
        if Notifier.Push then
            Notifier.Push({ Type = "Error", Title = "Callback error", Content = tostring(name) .. ": " .. tostring(err) })
        end
    end
end

local function hex(s) return Color3.fromHex(s) end
local Themes = {
    Midnight = {
        Background = hex("0D1016"), Secondary = hex("151B25"), Surface = hex("1C2532"),
        SurfaceHover = hex("253146"), Stroke = hex("2C3850"), Accent = hex("4A9EFF"),
        Text = hex("ECEAE3"), SubText = hex("8D9DB4"), Muted = hex("56637A"),
        Success = hex("5CC98F"), Warning = hex("E2B95B"), Error = hex("D4605E"),
    },
    Ocean = {
        Background = hex("08141A"), Secondary = hex("0E1F28"), Surface = hex("152D39"),
        SurfaceHover = hex("1E3E4D"), Stroke = hex("255062"), Accent = hex("3DB7C9"),
        Text = hex("E8EFEC"), SubText = hex("83A3AE"), Muted = hex("52707B"),
        Success = hex("5CC98F"), Warning = hex("E2B95B"), Error = hex("D4605E"),
    },
    Graphite = {
        Background = hex("111213"), Secondary = hex("1A1C1E"), Surface = hex("232629"),
        SurfaceHover = hex("2F3337"), Stroke = hex("3A4046"), Accent = hex("8DA9C4"),
        Text = hex("ECEBE8"), SubText = hex("9AA1A8"), Muted = hex("666D74"),
        Success = hex("5CC98F"), Warning = hex("E2B95B"), Error = hex("D4605E"),
    },
}
local ThemeNames = { "Midnight", "Ocean", "Graphite" }

local FontFamilies = {
    Gotham = "rbxasset://fonts/families/GothamSSm.json",
    Montserrat = "rbxasset://fonts/families/Montserrat.json",
    Nunito = "rbxasset://fonts/families/Nunito.json",
    ["Source Sans"] = "rbxasset://fonts/families/SourceSansPro.json",
    Ubuntu = "rbxasset://fonts/families/Ubuntu.json",
}
local FontNames = { "Gotham", "Montserrat", "Nunito", "Source Sans", "Ubuntu" }
local FontWeights = {
    Regular = Enum.FontWeight.Regular, Medium = Enum.FontWeight.Medium,
    SemiBold = Enum.FontWeight.SemiBold, Bold = Enum.FontWeight.Bold,
}

local Theme = {
    Name = "Midnight", FontName = "Gotham",
    AccentOverride = nil, BackgroundOverride = nil,
    Override = nil,
    Palette = {},
    Bound = setmetatable({}, { __mode = "k" }),
    Fonts = setmetatable({}, { __mode = "k" }),
    Watchers = {},
}
local Palette = Theme.Palette

local function luminance(c) return 0.299 * c.R + 0.587 * c.G + 0.114 * c.B end

function Theme.Compute()
    local base = Themes[Theme.Name] or Themes.Midnight
    local p = {}
    for k, v in pairs(base) do p[k] = v end
    if Theme.BackgroundOverride then
        local bg = Theme.BackgroundOverride
        p.Background = bg
        p.Secondary = bg:Lerp(WHITE, 0.035)
        p.Surface = bg:Lerp(WHITE, 0.08)
        p.SurfaceHover = bg:Lerp(WHITE, 0.13)
        p.Stroke = bg:Lerp(WHITE, 0.18)
    end
    if Theme.AccentOverride then p.Accent = Theme.AccentOverride end
    p.AccentDim = p.Accent:Lerp(p.Surface, 0.7)
    p.OnAccent = luminance(p.Accent) > 0.5 and hex("0B1018") or hex("FFFFFF")
    for k, v in pairs(p) do Palette[k] = v end
end
Theme.Compute()

function Theme.Bind(inst, prop, key)
    local list = Theme.Bound[inst]
    if not list then
        list = {}
        Theme.Bound[inst] = list
    end
    for _, b in ipairs(list) do
        if b[1] == prop then
            b[2] = key
            return
        end
    end
    list[#list + 1] = { prop, key }
end

Theme.BoldVariant = {
    Gotham = "GothamBold", GothamSemibold = "GothamBold", GothamBlack = "GothamBlack",
    SourceSans = "SourceSansBold", SourceSansLight = "SourceSansBold", SourceSansSemibold = "SourceSansBold",
    Arial = "ArialBold",
}

function Theme.MakeFont(weightName)
    local ov = Theme.Override
    if ov then
        if ov.e then
            local n = Theme.BoldVariant[ov.e.Name]
            if n and (weightName == "Bold" or weightName == "SemiBold") then
                return Font.fromEnum(Enum.Font[n])
            end
            return Font.fromEnum(ov.e)
        elseif ov.f then
            local okF, f = pcall(Font.new, ov.f.Family, FontWeights[weightName] or FontWeights.Regular, ov.f.Style)
            if okF and f then return f end
        end
    end
    local family = FontFamilies[Theme.FontName] or FontFamilies.Gotham
    local ok, f = pcall(Font.new, family, FontWeights[weightName] or FontWeights.Regular, Enum.FontStyle.Normal)
    if ok and f then return f end
    return Font.fromEnum(Enum.Font.Gotham)
end

function Theme.SetFont(inst, weightName)
    Theme.Fonts[inst] = weightName
    pcall(function() inst.FontFace = Theme.MakeFont(weightName) end)
end

function Theme.ApplyFonts()
    for inst, w in pairs(Theme.Fonts) do
        pcall(function() inst.FontFace = Theme.MakeFont(w) end)
    end
end

function Theme.Watch(inst, fn)
    Theme.Watchers[#Theme.Watchers + 1] = { inst, fn }
end

local Gui

function Theme.Apply()
    Theme.Compute()
    for inst, list in pairs(Theme.Bound) do
        for _, b in ipairs(list) do
            pcall(function() inst[b[1]] = Palette[b[2]] end)
        end
    end
    local alive = {}
    for _, w in ipairs(Theme.Watchers) do
        if Gui and w[1]:IsDescendantOf(Gui) then
            alive[#alive + 1] = w
            local ok, err = pcall(w[2])
            if not ok then warn("[RELAX] theme watcher: " .. tostring(err)) end
        end
    end
    Theme.Watchers = alive
end

local State = { Animations = true, Reduced = false, Lite = false }

local function tween(inst, duration, props, style, direction)
    if not inst then return nil end
    if not State.Animations or (State.Lite and duration <= 0.2) then
        for k, v in pairs(props) do pcall(function() inst[k] = v end) end
        return nil
    end
    if State.Lite then duration = duration * 0.6 end
    local tw = TweenService:Create(inst, TweenInfo.new(duration, style or Enum.EasingStyle.Quint, direction or Enum.EasingDirection.Out), props)
    tw:Play()
    return tw
end

local function setProps(inst, dur, props)
    if dur and dur > 0 then
        tween(inst, dur, props)
    else
        for k, v in pairs(props) do pcall(function() inst[k] = v end) end
    end
end

local ColorProps = {
    BackgroundColor3 = true, TextColor3 = true, ImageColor3 = true, BorderColor3 = true,
    PlaceholderColor3 = true, ScrollBarImageColor3 = true, Color = true, TextStrokeColor3 = true,
}
local TextClasses = { TextLabel = true, TextButton = true, TextBox = true }

local function new(className, props, children)
    local inst = Instance.new(className)
    local p = props or {}
    if inst:IsA("GuiObject") then inst.BorderSizePixel = 0 end
    if TextClasses[className] then
        if p.TextColor3 == nil then
            inst.TextColor3 = Palette.Text
            Theme.Bind(inst, "TextColor3", "Text")
        end
        inst.TextSize = 13
        if className == "TextLabel" then inst.BackgroundTransparency = 1 end
        if className == "TextButton" then
            inst.AutoButtonColor = false
            inst.Text = ""
        end
        if className == "TextBox" then inst.ClearTextOnFocus = false end
        Theme.SetFont(inst, p.Weight or "Regular")
    elseif className == "ImageLabel" or className == "ImageButton" or className == "ScrollingFrame" then
        inst.BackgroundTransparency = 1
        if className == "ImageButton" then inst.AutoButtonColor = false end
    end
    for k, v in pairs(p) do
        if k ~= "Parent" and k ~= "Weight" then
            if type(v) == "string" and ColorProps[k] and Palette[v] then
                inst[k] = Palette[v]
                Theme.Bind(inst, k, v)
            else
                inst[k] = v
            end
        end
    end
    if children then
        for _, c in ipairs(children) do c.Parent = inst end
    end
    if p.Parent then inst.Parent = p.Parent end
    return inst
end

local function corner(parent, r)
    return new("UICorner", { CornerRadius = UDim.new(0, r), Parent = parent })
end
local function stroke(parent, colorKey, thickness, transparency)
    return new("UIStroke", {
        Color = colorKey or "Stroke", Thickness = thickness or 1, Transparency = transparency or 0,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = parent,
    })
end
local function pad(parent, l, t, r, b)
    return new("UIPadding", {
        PaddingLeft = UDim.new(0, l or 0), PaddingTop = UDim.new(0, t or l or 0),
        PaddingRight = UDim.new(0, r or l or 0), PaddingBottom = UDim.new(0, b or t or l or 0),
        Parent = parent,
    })
end
local function list(parent, padding, dir, halign, valign)
    return new("UIListLayout", {
        Padding = UDim.new(0, padding or 0),
        FillDirection = dir or Enum.FillDirection.Vertical,
        HorizontalAlignment = halign or Enum.HorizontalAlignment.Left,
        VerticalAlignment = valign or Enum.VerticalAlignment.Top,
        SortOrder = Enum.SortOrder.LayoutOrder, Parent = parent,
    })
end
local function txt(parent, text, size, weight, color, extra)
    local p = {
        Text = text, TextSize = size or 13, Weight = weight or "Regular", TextColor3 = color or "Text",
        TextXAlignment = Enum.TextXAlignment.Left, Parent = parent,
    }
    if extra then
        for k, v in pairs(extra) do p[k] = v end
    end
    return new("TextLabel", p)
end

local Icons = {}

function Icons.Create(name, parent, color, size)
    size = size or 20
    color = color or Palette.SubText
    local root = new("Frame", {
        Name = "Icon_" .. name, BackgroundTransparency = 1,
        Size = UDim2.fromOffset(size, size), Parent = parent,
    })
    local canvas = new("Frame", { Name = "Canvas", BackgroundTransparency = 1, Size = UDim2.fromOffset(20, 20), Parent = root })
    if size ~= 20 then new("UIScale", { Scale = size / 20, Parent = canvas }) end
    local parts = {}
    local function box(x, y, w, h, r, rot, par)
        local f = new("Frame", {
            BackgroundColor3 = color, Position = UDim2.fromOffset(x, y), Size = UDim2.fromOffset(w, h),
            Rotation = rot or 0, Parent = par or canvas,
        })
        if r and r > 0 then corner(f, r) end
        parts[#parts + 1] = { f, "BackgroundColor3" }
        return f
    end
    local function ring(x, y, w, h, r, th)
        local f = new("Frame", {
            BackgroundTransparency = 1, Position = UDim2.fromOffset(x, y), Size = UDim2.fromOffset(w, h), Parent = canvas,
        })
        corner(f, r)
        local s = new("UIStroke", { Color = color, Thickness = th or 1.6, Parent = f })
        parts[#parts + 1] = { s, "Color" }
        return f
    end
    local function tri(flatX, top, h, dir)
        local w = h / 2
        local clipX = (dir == "right") and flatX or (flatX - w)
        local clip = new("Frame", {
            BackgroundTransparency = 1, ClipsDescendants = true,
            Position = UDim2.fromOffset(clipX, top), Size = UDim2.fromOffset(w, h), Parent = canvas,
        })
        local s = h / 1.41421
        local d = new("Frame", {
            BackgroundColor3 = color, AnchorPoint = Vector2.new(0.5, 0.5),
            Position = UDim2.fromOffset(dir == "right" and 0 or w, h / 2),
            Size = UDim2.fromOffset(s, s), Rotation = 45, Parent = clip,
        })
        corner(d, 1)
        parts[#parts + 1] = { d, "BackgroundColor3" }
    end
    if name == "home" then
        box(2, 2, 7, 7, 2); box(11, 2, 7, 7, 2); box(2, 11, 7, 7, 2); box(11, 11, 7, 7, 2)
    elseif name == "user" then
        box(6.5, 2, 7, 7, 3.5)
        local clip = new("Frame", {
            BackgroundTransparency = 1, ClipsDescendants = true,
            Position = UDim2.fromOffset(3, 11), Size = UDim2.fromOffset(14, 7), Parent = canvas,
        })
        box(0, 0, 14, 14, 7, 0, clip)
    elseif name == "music" then
        box(3, 12, 7, 6, 3); box(8.5, 3, 2, 12, 1); box(8.5, 3, 7, 2.2, 1); box(13.8, 4.5, 2, 4, 1)
    elseif name == "relax" then
        ring(1, 1, 18, 18, 9, 1.5); ring(5, 5, 10, 10, 5, 1.5); box(8.5, 8.5, 3, 3, 1.5)
    elseif name == "settings" then
        box(2, 4, 16, 2, 1); box(2, 9, 16, 2, 1); box(2, 14, 16, 2, 1)
        box(4, 2, 6, 6, 3); box(11, 7, 6, 6, 3); box(6, 12, 6, 6, 3)
    elseif name == "bell" then
        box(4, 2, 12, 11, 6); box(2, 12, 16, 2.5, 1.25); box(8, 15.5, 4, 2.5, 1.25)
    elseif name == "info" then
        ring(1, 1, 18, 18, 9, 1.6); box(9, 5.2, 2, 2, 1); box(9, 8.6, 2, 6, 1)
    elseif name == "eye" then
        ring(1, 4.5, 18, 11, 5.5, 1.6); box(7.5, 7.5, 5, 5, 2.5)
    elseif name == "search" then
        ring(2.5, 2.5, 11, 11, 5.5, 1.8); box(11.5, 14, 7, 2, 1, 45)
    elseif name == "gauge" then
        ring(1, 1, 18, 18, 9, 1.6); box(11.35, 3.8, 1.8, 7, 0.9, 40); box(8.5, 8.5, 3, 3, 1.5)
    elseif name == "sun" then
        box(6, 6, 8, 8, 4); box(9, 1, 2, 3, 1); box(9, 16, 2, 3, 1); box(1, 9, 3, 2, 1); box(16, 9, 3, 2, 1)
    elseif name == "target" then
        ring(4.5, 4.5, 11, 11, 5.5, 1.6); box(9, 1, 2, 4.5, 1); box(9, 14.5, 2, 4.5, 1); box(1, 9, 4.5, 2, 1); box(14.5, 9, 4.5, 2, 1)
    elseif name == "globe" then
        ring(1, 1, 18, 18, 9, 1.6); ring(6, 1, 8, 18, 4, 1.4); box(1, 9.2, 18, 1.6, 0.8)
    elseif name == "minimize" then
        box(4, 14, 12, 2, 1)
    elseif name == "expand" then
        ring(4, 4, 12, 12, 2.5, 1.6)
    elseif name == "close" then
        box(2, 9, 16, 2, 1, 45); box(2, 9, 16, 2, 1, -45)
    elseif name == "play" then
        tri(6.5, 3, 14, "right")
    elseif name == "pause" then
        box(5, 3.5, 3.5, 13, 1); box(11.5, 3.5, 3.5, 13, 1)
    elseif name == "stop" then
        box(4.5, 4.5, 11, 11, 2)
    elseif name == "next" then
        tri(5, 4.5, 11, "right"); box(12.5, 4.5, 2.5, 11, 1)
    elseif name == "prev" then
        box(5, 4.5, 2.5, 11, 1); tri(15, 4.5, 11, "left")
    elseif name == "volume" then
        box(2.5, 7.5, 4, 5, 1); tri(11.5, 4, 12, "left"); box(13.5, 7, 2, 6, 1); box(16.5, 4.5, 2, 11, 1)
    elseif name == "mute" then
        box(2.5, 7.5, 4, 5, 1); tri(11.5, 4, 12, "left"); box(13, 9, 6, 2, 1, 45); box(13, 9, 6, 2, 1, -45)
    elseif name == "loop" then
        ring(2.5, 5.5, 15, 10, 5, 1.6); tri(10.8, 2.5, 6, "right")
    elseif name == "plus" then
        box(9, 3.5, 2, 13, 1); box(3.5, 9, 13, 2, 1)
    elseif name == "trash" then
        box(5, 7, 10, 11, 2); box(3.5, 4.5, 13, 2, 1); box(8, 2.5, 4, 2.5, 1)
    elseif name == "copy" then
        ring(7, 7, 10.5, 10.5, 2.5, 1.5); ring(2.5, 2.5, 10.5, 10.5, 2.5, 1.5)
    elseif name == "check" then
        box(4.08, 11.58, 6, 2, 1, 45); box(7.06, 9.1, 12, 2, 1, -50)
    elseif name == "chevron" then
        box(3.5, 8.5, 8, 2, 1, 45); box(8.5, 8.5, 8, 2, 1, -45)
    elseif name == "success" then
        ring(1, 1, 18, 18, 9, 1.6); box(5.2, 10.4, 4.2, 1.8, 0.9, 45); box(7.2, 9.7, 8, 1.8, 0.9, -50)
    elseif name == "warning" then
        ring(1, 1, 18, 18, 9, 1.6); box(9, 5, 2, 6.5, 1); box(9, 12.8, 2, 2, 1)
    elseif name == "error" then
        ring(1, 1, 18, 18, 9, 1.6); box(5.5, 9, 9, 1.8, 0.9, 45); box(5.5, 9, 9, 1.8, 0.9, -45)
    else
        ring(3, 3, 14, 14, 7, 1.6)
    end
    local icon = { Root = root, Parts = parts, Color = color }
    function icon:SetColor(c, animate)
        self.Color = c
        for _, p in ipairs(self.Parts) do
            if animate then
                tween(p[1], 0.15, { [p[2]] = c })
            else
                pcall(function() p[1][p[2]] = c end)
            end
        end
    end
    function icon:Center()
        root.AnchorPoint = Vector2.new(0.5, 0.5)
        root.Position = UDim2.fromScale(0.5, 0.5)
        return self
    end
    return icon
end

Gui = new("ScreenGui", {
    Name = "RELAX_Hub", ResetOnSpawn = false, IgnoreGuiInset = true,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 100,
})

local function tryParent(gui, parent)
    local ok = pcall(function() gui.Parent = parent end)
    return ok and gui.Parent == parent
end
local function mountGui(gui)
    if Caps.GetHui then
        local ok, h = pcall(Caps.GetHui)
        if ok and typeof(h) == "Instance" and tryParent(gui, h) then return "gethui()" end
    end
    if Caps.Protect then pcall(Caps.Protect, gui) end
    if CoreGui and tryParent(gui, CoreGui) then return "CoreGui" end
    gui.Parent = LocalPlayer:WaitForChild("PlayerGui")
    return "PlayerGui"
end
Hub.MountedOn = mountGui(Gui)
Hub.Maid:Give(Gui)

local TOPBAR_H, FOOTER_H = 44, 26
local SIDEBAR_W, SIDEBAR_COMPACT_W = 176, 58
local MIN_W, MIN_H = 640, 420
local BTN_H, BTN_GAP, LIST_TOP = 36, 4, 12

local Win = {
    Width = 780, Height = 500, UserScale = 1, AutoScale = 1,
    Minimized = false, Visible = false, Compact = false, Relax = false,
    PosNorm = nil, Transparency = 0, SidebarStyle = "Indicator", SidebarW = SIDEBAR_W,
    Tabs = {}, Flags = {}, Keybinds = {}, Search = {}, Current = nil, ShowToken = 0, Capturing = nil,
}

local Metrics = { FPS = 60, Frames = 0, FrameAcc = 0, StepMs = 0 }
local Jobs = {}
local function addJob(name, interval, fn, onlyVisible)
    Jobs[name] = { Interval = interval, Acc = interval, Fn = fn, OnlyVisible = onlyVisible ~= false, Errors = 0 }
end
Hub.Maid:Give(RunService.Heartbeat:Connect(function(dt)
    Metrics.Frames += 1
    Metrics.FrameAcc += dt
    if Metrics.FrameAcc >= 0.5 then
        Metrics.FPS = Metrics.Frames / Metrics.FrameAcc
        Metrics.Frames, Metrics.FrameAcc = 0, 0
    end
    local t0 = os.clock()
    for name, job in pairs(Jobs) do
        job.Acc += dt
        if job.Acc >= job.Interval then
            local elapsed = job.Acc
            job.Acc = 0
            if (not job.OnlyVisible) or Win.Visible then
                local ok, err = pcall(job.Fn, elapsed)
                if not ok then
                    job.Errors += 1
                    warn(string.format("[RELAX] job '%s': %s", name, tostring(err)))
                    if job.Errors >= 5 then Jobs[name] = nil end
                end
            end
        end
    end
    Metrics.StepMs = Metrics.StepMs * 0.9 + (os.clock() - t0) * 1000 * 0.1
end))

local Drag = { Active = nil }
Hub.Maid:Give(UserInputService.InputChanged:Connect(function(input)
    if Drag.Active and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        Drag.Active(Vector2.new(input.Position.X, input.Position.Y))
    end
end))
local function isPress(input)
    return input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch
end
local function beginDrag(input, onMove, onEnd)
    Drag.Active = onMove
    local c
    c = input.Changed:Connect(function()
        if input.UserInputState == Enum.UserInputState.End then
            c:Disconnect()
            if Drag.Active == onMove then Drag.Active = nil end
            if onEnd then onEnd() end
        end
    end)
end

local function bindDrag(region, onMove, onEnd)
    region.InputBegan:Connect(function(input)
        if isPress(input) then
            local function update(pos)
                local sx = region.AbsoluteSize.X
                onMove(sx > 0 and clamp((pos.X - region.AbsolutePosition.X) / sx, 0, 1) or 0)
            end
            update(input.Position)
            beginDrag(input, update, onEnd)
        end
    end)
end

local TYPE_STYLE = {
    Success = { Key = "Success", Icon = "success" },
    Info = { Key = "Accent", Icon = "info" },
    Warning = { Key = "Warning", Icon = "warning" },
    Error = { Key = "Error", Icon = "error" },
}
Notifier.History = {}
Notifier.Limit = 50
Notifier.Floating = true
Notifier.Unread = 0
Notifier.NextId = 1
Notifier.Listeners = {}
Notifier.Viewing = false
Notifier.Dismissers = {}

local ToastHost = new("Frame", {
    Name = "Toasts", BackgroundTransparency = 1, AnchorPoint = Vector2.new(1, 1),
    Position = UDim2.new(1, -16, 1, -16), Size = UDim2.new(0, 320, 1, -32), Parent = Gui,
})
list(ToastHost, 8, Enum.FillDirection.Vertical, Enum.HorizontalAlignment.Right, Enum.VerticalAlignment.Bottom)

function Notifier.Toast(entry, duration)
    local P = Palette
    local style = TYPE_STYLE[entry.Type]
    local color = P[style.Key]
    duration = tonumber(duration) or ((entry.Type == "Error" and 7) or (entry.Type == "Warning" and 6) or 4)
    local holder = new("Frame", { Size = UDim2.new(1, 0, 0, 66), BackgroundTransparency = 1, LayoutOrder = entry.Id, Parent = ToastHost })
    local toast = new("CanvasGroup", {
        Size = UDim2.fromScale(1, 1), Position = UDim2.fromOffset(340, 0), BackgroundColor3 = "Surface",
        GroupTransparency = 1, Parent = holder,
    })
    corner(toast, 8)
    new("Frame", { BackgroundColor3 = color, Size = UDim2.new(0, 3, 1, 0), Parent = toast })
    local ic = Icons.Create(style.Icon, toast, color, 18)
    ic.Root.Position = UDim2.fromOffset(16, 12)
    txt(toast, entry.Title, 13, "SemiBold", "Text", {
        Position = UDim2.fromOffset(44, 9), Size = UDim2.new(1, -56, 0, 18), TextTruncate = Enum.TextTruncate.AtEnd,
    })
    txt(toast, entry.Content, 12, "Regular", "SubText", {
        Position = UDim2.fromOffset(44, 27), Size = UDim2.new(1, -56, 0, 32), TextWrapped = true,
        TextYAlignment = Enum.TextYAlignment.Top, TextTruncate = Enum.TextTruncate.AtEnd,
    })
    local bar = new("Frame", {
        BackgroundColor3 = color, BackgroundTransparency = 0.45, Position = UDim2.new(0, 0, 1, -2),
        Size = UDim2.new(1, 0, 0, 2), Parent = toast,
    })
    local hit = new("TextButton", { BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), Parent = toast })
    local dismissed = false
    local function dismiss()
        if dismissed then return end
        dismissed = true
        tween(toast, 0.22, { Position = UDim2.fromOffset(340, 0), GroupTransparency = 1 }, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
        task.delay(State.Animations and 0.24 or 0, function()
            if holder.Parent then
                tween(holder, 0.16, { Size = UDim2.new(1, 0, 0, 0) })
                task.delay(State.Animations and 0.18 or 0, function() holder:Destroy() end)
            end
        end)
    end
    hit.MouseButton1Click:Connect(dismiss)
    tween(toast, 0.32, { Position = UDim2.fromOffset(0, 0), GroupTransparency = 0 })
    if State.Animations and not State.Lite then
        tween(bar, duration, { Size = UDim2.new(0, 0, 0, 2) }, Enum.EasingStyle.Linear)
    else
        bar.Visible = false
    end
    task.delay(duration, dismiss)
    table.insert(Notifier.Dismissers, dismiss)
    while #Notifier.Dismissers > 4 do
        local oldest = table.remove(Notifier.Dismissers, 1)
        oldest()
    end
end

function Notifier.Push(o)
    if Hub.Destroyed then return nil end
    if type(o) ~= "table" then o = { Content = tostring(o) } end
    local ty = TYPE_STYLE[o.Type] and o.Type or "Info"
    local entry = {
        Id = Notifier.NextId, Type = ty, Title = tostring(o.Title or ty), Content = tostring(o.Content or ""),
        Time = os.time(), Clock = os.date("%H:%M:%S"),
    }
    Notifier.NextId += 1
    table.insert(Notifier.History, 1, entry)
    while #Notifier.History > Notifier.Limit do table.remove(Notifier.History) end
    if not Notifier.Viewing then Notifier.Unread += 1 end
    for _, fn in ipairs(Notifier.Listeners) do pcall(fn) end
    if Notifier.Floating and not o.NoToast then
        local ok, err = pcall(Notifier.Toast, entry, o.Duration)
        if not ok then warn("[RELAX] toast: " .. tostring(err)) end
    end
    return entry
end

function Notifier.Remove(id)
    for i, e in ipairs(Notifier.History) do
        if e.Id == id then
            table.remove(Notifier.History, i)
            break
        end
    end
    for _, fn in ipairs(Notifier.Listeners) do pcall(fn) end
end

function Notifier.Clear()
    Notifier.History = {}
    Notifier.Unread = 0
    for _, fn in ipairs(Notifier.Listeners) do pcall(fn) end
end

function Notifier.SetLimit(n)
    Notifier.Limit = clamp(math.floor(tonumber(n) or 50), 5, 200)
    while #Notifier.History > Notifier.Limit do table.remove(Notifier.History) end
    for _, fn in ipairs(Notifier.Listeners) do pcall(fn) end
end

local Widgets = {}

function Widgets.Press(btn, target)
    local sc = new("UIScale", { Scale = 1, Parent = target or btn })
    btn.MouseButton1Down:Connect(function() tween(sc, 0.08, { Scale = 0.96 }) end)
    local function release() tween(sc, 0.14, { Scale = 1 }) end
    btn.MouseButton1Up:Connect(release)
    btn.MouseLeave:Connect(release)
    return sc
end

function Widgets.RowHover(row, hitbox)
    hitbox = hitbox or row
    hitbox.MouseEnter:Connect(function() tween(row, 0.12, { BackgroundColor3 = Palette.SurfaceHover }) end)
    hitbox.MouseLeave:Connect(function() tween(row, 0.16, { BackgroundColor3 = Palette.Surface }) end)
end

function Widgets.Loader(parent, props)
    local holder = new("Frame", { BackgroundTransparency = 1, ClipsDescendants = true, Visible = false, Size = UDim2.new(1, 0, 0, 3), Parent = parent })
    for k, v in pairs(props or {}) do holder[k] = v end
    local bar = new("Frame", { BackgroundColor3 = "Accent", Size = UDim2.fromScale(0.35, 1), Position = UDim2.fromScale(-0.35, 0), Parent = holder })
    corner(bar, 2)
    local tw
    local api = { Instance = holder }
    function api:Start()
        if tw then return end
        holder.Visible = true
        if not State.Animations then
            bar.Position = UDim2.fromScale(0.325, 0)
            return
        end
        bar.Position = UDim2.fromScale(-0.35, 0)
        tw = TweenService:Create(bar, TweenInfo.new(1.1, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, false), { Position = UDim2.fromScale(1, 0) })
        tw:Play()
    end
    function api:Stop()
        if tw then
            tw:Cancel()
            tw = nil
        end
        holder.Visible = false
    end
    return api
end

function Widgets.Button(parent, o)
    local style = o.Style or "Soft"
    local enabled = true
    local hover = false
    local callback = o.Callback
    local b = new("TextButton", {
        Size = o.Size or UDim2.fromOffset(100, 30), BackgroundColor3 = Palette.SurfaceHover,
        LayoutOrder = o.LayoutOrder or 0, Parent = parent,
    })
    corner(b, 7)
    local inner = new("Frame", {
        BackgroundTransparency = 1, AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromScale(1, 1), Parent = b,
    })
    list(inner, 6, Enum.FillDirection.Horizontal, Enum.HorizontalAlignment.Center, Enum.VerticalAlignment.Center)
    local icon
    if o.Icon then
        icon = Icons.Create(o.Icon, inner, Palette.Text, o.IconSize or 16)
        icon.Root.LayoutOrder = 1
    end
    local lbl = txt(inner, o.Text or "", 12, "SemiBold", Palette.Text, {
        AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.fromOffset(0, 16),
        TextXAlignment = Enum.TextXAlignment.Center, LayoutOrder = 2,
    })
    if (o.Text or "") == "" then lbl.Visible = false end
    local function colors()
        local P = Palette
        if style == "Primary" then
            return P.Accent, P.Accent:Lerp(WHITE, 0.14), P.OnAccent
        elseif style == "Danger" then
            return P.Error:Lerp(P.Surface, 0.72), P.Error:Lerp(P.Surface, 0.55), P.Error
        end
        return P.SurfaceHover, P.Stroke, P.Text
    end
    local function render(animate)
        local base, hov, tc = colors()
        local bg = hover and hov or base
        if not enabled then bg, tc = Palette.Secondary, Palette.Muted end
        local d = animate and 0.12 or 0
        setProps(b, d, { BackgroundColor3 = bg })
        setProps(lbl, d, { TextColor3 = tc })
        if icon then icon:SetColor(tc, animate) end
    end
    render(false)
    Theme.Watch(b, function() render(false) end)
    b.MouseEnter:Connect(function() hover = true; render(true) end)
    b.MouseLeave:Connect(function() hover = false; render(true) end)
    Widgets.Press(b, inner)
    b.MouseButton1Click:Connect(function()
        if enabled then runCallback(o.Text or "Button", callback) end
    end)
    local api = { Instance = b, Label = lbl, Icon = icon }
    function api:SetText(t) lbl.Text = tostring(t); lbl.Visible = tostring(t) ~= "" end
    function api:SetEnabled(v) enabled = (v ~= false); render(true) end
    function api:SetStyle(s) style = s; render(true) end
    function api:SetCallback(f) callback = f end
    function api:SetIcon(name)
        if icon then icon.Root:Destroy() end
        icon = Icons.Create(name, inner, Palette.Text, o.IconSize or 16)
        icon.Root.LayoutOrder = 1
        render(false)
    end
    return api
end

function Widgets.Segmented(parent, options, default, onChange)
    local current = default or options[1]
    local count = 0
    local frame = new("Frame", {
        BackgroundColor3 = "Surface", Size = UDim2.fromOffset(0, 34), AutomaticSize = Enum.AutomaticSize.X, Parent = parent,
    })
    corner(frame, 9)
    pad(frame, 3, 3, 3, 3)
    list(frame, 2, Enum.FillDirection.Horizontal, Enum.HorizontalAlignment.Left, Enum.VerticalAlignment.Center)
    local buttons = {}
    local function render(animate)
        local P = Palette
        for name, b in pairs(buttons) do
            local on = (name == current)
            local d = animate and 0.14 or 0
            setProps(b, d, { BackgroundTransparency = on and 0 or 1, TextColor3 = on and P.Text or P.SubText })
        end
    end
    local function addOption(name)
        count += 1
        local b = new("TextButton", {
            Text = name, TextSize = 12, Weight = "SemiBold", BackgroundColor3 = "SurfaceHover", BackgroundTransparency = 1,
            TextColor3 = Palette.SubText, Size = UDim2.new(0, 0, 1, 0), AutomaticSize = Enum.AutomaticSize.X,
            LayoutOrder = count, Parent = frame,
        })
        corner(b, 7)
        pad(b, 14, 0, 14, 0)
        buttons[name] = b
        b.MouseButton1Click:Connect(function()
            if current ~= name then
                current = name
                render(true)
                runCallback("Segmented", onChange, name)
            end
        end)
        b.MouseEnter:Connect(function()
            if current ~= name then tween(b, 0.1, { TextColor3 = Palette.Text }) end
        end)
        b.MouseLeave:Connect(function()
            if current ~= name then tween(b, 0.1, { TextColor3 = Palette.SubText }) end
        end)
    end
    for _, name in ipairs(options) do addOption(name) end
    render(false)
    Theme.Watch(frame, function() render(false) end)
    local api = { Instance = frame }
    function api:Get() return current end
    function api:Add(name)
        addOption(name)
        if current == nil then current = name end
        render(false)
    end
    function api:Set(name, silent)
        if buttons[name] and name ~= current then
            current = name
            render(true)
            if not silent then runCallback("Segmented", onChange, name) end
        end
    end
    return api
end

function Hub:Destroy()
    if Hub.Destroyed then return end
    Hub.Destroyed = true
    if Hub.OnDestroy then pcall(Hub.OnDestroy) end
    Hub.Maid:Clean()
    if Env[ENV_KEY] == Hub then Env[ENV_KEY] = nil end
end

local function viewport()
    local s = Gui.AbsoluteSize
    if s.X < 50 or s.Y < 50 then
        local cam = workspace.CurrentCamera
        if cam then return cam.ViewportSize end
        return Vector2.new(1280, 720)
    end
    return s
end

local Avatar = { Image = nil, Callbacks = {} }
task.spawn(function()
    local ok, content = pcall(Players.GetUserThumbnailAsync, Players, LocalPlayer.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size150x150)
    if ok and content and not Hub.Destroyed then
        Avatar.Image = content
        for _, cb in ipairs(Avatar.Callbacks) do pcall(cb, content) end
    end
end)
function Avatar.With(cb)
    if Avatar.Image then cb(Avatar.Image) else table.insert(Avatar.Callbacks, cb) end
end

function Win.Scale() return Win.UserScale * Win.AutoScale end
function Win.LogicalHeight() return Win.Minimized and TOPBAR_H or Win.Height end

function Win.ComputeAuto()
    local vp = viewport()
    local fitW = (vp.X * 0.96) / (Win.Width * Win.UserScale)
    local fitH = (vp.Y * 0.94) / (Win.Height * Win.UserScale)
    Win.AutoScale = clamp(math.min(1, fitW, fitH), 0.4, 1)
end

function Win.SyncPosNorm()
    local vp = viewport()
    local a = Win.Anchor
    local cx = a.Position.X.Offset + a.Size.X.Offset / 2
    local cy = a.Position.Y.Offset + a.Size.Y.Offset / 2
    Win.PosNorm = Vector2.new(clamp(cx / vp.X, 0, 1), clamp(cy / vp.Y, 0, 1))
end

function Win.Apply(animate, topLeft)
    Win.ComputeAuto()
    local s = Win.Scale()
    local vp = viewport()
    local lh = Win.LogicalHeight()
    local pw, ph = Win.Width * s, lh * s
    local x, y
    if topLeft then
        x, y = topLeft.X, topLeft.Y
    else
        local n = Win.PosNorm or Vector2.new(0.5, 0.5)
        x, y = n.X * vp.X - pw / 2, n.Y * vp.Y - ph / 2
    end
    x = clamp(x, 0, math.max(0, vp.X - pw))
    y = clamp(y, 0, math.max(0, vp.Y - ph))
    local d = animate and 0.26 or 0
    setProps(Win.Anchor, d, { Position = UDim2.fromOffset(x, y), Size = UDim2.fromOffset(pw, ph) })
    setProps(Win.Main, d, { Size = UDim2.fromOffset(Win.Width, lh) })
    setProps(Win.Scaler, d, { Scale = s })
    Win.AnchorCorner.CornerRadius = UDim.new(0, 10 * s)
    Win.Grip.Visible = not Win.Minimized
end

function Win.UpdateViewing()
    local cur = Win.Current
    Notifier.Viewing = (Win.Visible and cur ~= nil and cur.IsNotifications == true) or false
    if Notifier.Viewing and Notifier.Unread > 0 then
        Notifier.Unread = 0
        for _, fn in ipairs(Notifier.Listeners) do pcall(fn) end
    end
end

function Win.Show()
    Win.ShowToken += 1
    Win.Visible = true
    Win.Closing = false
    Win.Apply(false)
    Win.Anchor.Visible = true
    Win.Chip.Visible = false
    local s = Win.Scale()
    Win.Main.GroupTransparency = 1
    Win.Scaler.Scale = s * 0.95
    Win.AnchorStroke.Transparency = 1
    tween(Win.Main, 0.24, { GroupTransparency = 0 })
    tween(Win.Scaler, 0.3, { Scale = s })
    tween(Win.AnchorStroke, 0.24, { Transparency = 0.35 })
    Win.UpdateViewing()
end

function Win.Hide()
    Win.ShowToken += 1
    local token = Win.ShowToken
    Win.Visible = false
    Win.CancelCapture()
    tween(Win.Main, 0.18, { GroupTransparency = 1 })
    tween(Win.Scaler, 0.18, { Scale = Win.Scale() * 0.96 })
    tween(Win.AnchorStroke, 0.18, { Transparency = 1 })
    Win.Chip.Visible = not Win.Closing
    local function finish()
        if Win.ShowToken == token and not Win.Visible and Win.Anchor.Parent then Win.Anchor.Visible = false end
    end
    if State.Animations then task.delay(0.2, finish) else finish() end
    Win.UpdateViewing()
end

function Win.Toggle()
    if Win.Visible then Win.Hide() else Win.Show() end
end

function Win.SetMinimized(v)
    Win.Minimized = v and true or false
    Win.MinIcon.Root.Visible = not Win.Minimized
    Win.ExpandIcon.Root.Visible = Win.Minimized
    Win.Apply(true, Vector2.new(Win.Anchor.Position.X.Offset, Win.Anchor.Position.Y.Offset))
end

function Win.SetUserScale(s)
    Win.UserScale = clamp(s, 0.6, 1.5)
    Win.Apply(Win.Visible)
end

function Win.SetTransparency(t)
    Win.Transparency = clamp(t, 0, 0.6)
    for _, f in ipairs({ Win.Main, Win.Topbar, Win.Sidebar, Win.Footer }) do
        tween(f, 0.15, { BackgroundTransparency = Win.Transparency })
    end
end

function Win.SetStatus(text, key)
    Win.StatusLabel.Text = text
    tween(Win.StatusDot, 0.2, { BackgroundColor3 = Palette[key or "Success"] })
end

function Win.KeyName(flag, fallback)
    local c = Win.Flags[flag]
    if c then
        local ok, k = pcall(c.Get, c)
        if ok and k then return k.Name end
        return "None"
    end
    return fallback
end

function Win.RefreshFooter()
    if not Win.FooterInfo then return end
    local P = Palette
    local good = Metrics.StepMs < 3 and Metrics.FPS > 20
    local word = State.Lite and "Lite" or (good and "Stable" or "Busy")
    local col = (good or State.Lite) and P.Success or P.Warning
    Win.FooterInfo.Text = string.format(
        'RELAX Hub v%s  |  Music, performance and visuals  |  UI <font color="#%s">%s</font>', VERSION, col:ToHex(), word)
    Win.FooterKeys.Text = string.format("%s Toggle  |  %s Close  |  %s Notifications",
        Win.KeyName("keys.toggle", "RightShift"), Win.KeyName("keys.close", "End"), Win.KeyName("keys.notify", "N"))
end

function Win.MoveIndicator(animate)
    local tab = Win.Current
    if not tab then return end
    local y = (tab.Index - 1) * (BTN_H + BTN_GAP)
    local d = animate and 0.26 or 0
    setProps(Win.Bar, d, { Position = UDim2.fromOffset(0, y + (BTN_H - 18) / 2) })
    setProps(Win.Pill, d, { Position = UDim2.fromOffset(10, y), Size = UDim2.fromOffset(Win.SidebarW - 20, BTN_H) })
    Win.Bar.Visible = Win.SidebarStyle == "Indicator"
    Win.Pill.Visible = Win.SidebarStyle == "Pill"
    local sc = Win.Scroll
    local view = sc.AbsoluteWindowSize.Y / math.max(Win.Scale(), 0.01)
    local pos = sc.CanvasPosition.Y
    if y < pos then
        sc.CanvasPosition = Vector2.new(0, math.max(0, y - 4))
    elseif y + BTN_H > pos + view and view > 0 then
        sc.CanvasPosition = Vector2.new(0, y + BTN_H - view + 4)
    end
end

function Win.UpdateChrome(animate)
    local sw = (Win.Compact or Win.Relax) and SIDEBAR_COMPACT_W or SIDEBAR_W
    local fh = Win.Relax and 0 or FOOTER_H
    Win.SidebarW = sw
    local d = animate and 0.26 or 0
    setProps(Win.Sidebar, d, { Size = UDim2.new(0, sw, 1, -(TOPBAR_H + fh)) })
    setProps(Win.Content, d, { Position = UDim2.fromOffset(sw, TOPBAR_H), Size = UDim2.new(1, -sw, 1, -(TOPBAR_H + fh)) })
    setProps(Win.Footer, d, { Position = UDim2.new(0, 0, 1, -fh) })
    for _, tab in ipairs(Win.Tabs) do tab:_layout(sw == SIDEBAR_COMPACT_W, animate) end
    Win.MoveIndicator(animate)
end

function Win.SetCompact(v)
    Win.Compact = v and true or false
    Win.UpdateChrome(true)
end

function Win.SetSidebarStyle(style)
    Win.SidebarStyle = style
    for _, tab in ipairs(Win.Tabs) do tab:_render() end
    Win.MoveIndicator(false)
end

function Win.CancelCapture()
    local cap = Win.Capturing
    if cap then
        Win.Capturing = nil
        if cap.Render then cap.Render() end
    end
end

function Win.SelectTab(tab, instant)
    if not tab or tab.Disabled or Win.Current == tab then return end
    Win.CancelCapture()
    local prev = Win.Current
    Win.Current = tab
    if prev then
        prev.Active = false
        prev.Holder.Visible = false
        prev:_render()
        if prev.OnHide then pcall(prev.OnHide, prev) end
    end
    tab.Active = true
    tab.Holder.Visible = true
    if instant then
        tab.Holder.GroupTransparency = 0
        tab.Holder.Position = UDim2.fromOffset(0, 0)
    else
        tab.Holder.GroupTransparency = 1
        tab.Holder.Position = UDim2.fromOffset(0, 12)
        tween(tab.Holder, 0.26, { GroupTransparency = 0, Position = UDim2.fromOffset(0, 0) })
    end
    tab:_render()
    Win.MoveIndicator(not instant)
    Win.UpdateViewing()
    if tab.OnShow then pcall(tab.OnShow, tab) end
end

function Win:Notify(o) return Notifier.Push(o) end

function Win.ShowTextDialog(title, text)
    if Win.Dialog then pcall(function() Win.Dialog:Destroy() end) end
    local overlay = new("TextButton", {
        Name = "Dialog", BackgroundColor3 = BLACK, BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1),
        ZIndex = 50, Parent = Win.Main,
    })
    Win.Dialog = overlay
    tween(overlay, 0.2, { BackgroundTransparency = 0.45 })
    local card = new("Frame", {
        BackgroundColor3 = "Surface", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(400, 214), ZIndex = 51, Parent = overlay,
    })
    corner(card, 10)
    stroke(card, "Stroke", 1, 0.3)
    txt(card, title, 14, "Bold", "Text", { Position = UDim2.fromOffset(16, 12), Size = UDim2.new(1, -32, 0, 20), ZIndex = 52 })
    txt(card, "Select all (Ctrl+A) and copy (Ctrl+C), or long-press on mobile.", 12, "Regular", "SubText", {
        Position = UDim2.fromOffset(16, 34), Size = UDim2.new(1, -32, 0, 16), ZIndex = 52,
    })
    local box = new("TextBox", {
        Text = text, BackgroundColor3 = "Secondary", Position = UDim2.fromOffset(16, 58), Size = UDim2.new(1, -32, 0, 100),
        TextSize = 12, MultiLine = true, TextWrapped = true, ClearTextOnFocus = false, TextEditable = true,
        TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top, ZIndex = 52, Parent = card,
    })
    corner(box, 6)
    pad(box, 8, 6, 8, 6)
    box.Focused:Connect(function()
        task.defer(function()
            pcall(function()
                box.CursorPosition = #box.Text + 1
                box.SelectionStart = 1
            end)
        end)
    end)
    local close = Widgets.Button(card, { Text = "Close", Style = "Primary", Size = UDim2.fromOffset(90, 30) })
    close.Instance.AnchorPoint = Vector2.new(1, 1)
    close.Instance.Position = UDim2.new(1, -16, 1, -14)
    close.Instance.ZIndex = 52
    close:SetCallback(function()
        tween(overlay, 0.15, { BackgroundTransparency = 1 })
        task.delay(State.Animations and 0.16 or 0, function() overlay:Destroy() end)
    end)
    pcall(function() box:CaptureFocus() end)
end

local function copyText(text, label)
    text = tostring(text or "")
    label = label or "Text"
    if Caps.Clipboard then
        local ok, err = pcall(Caps.Clipboard, text)
        if ok then
            Notifier.Push({ Type = "Success", Title = "Copied", Content = label .. " copied to clipboard." })
            return true
        end
        Notifier.Push({ Type = "Error", Title = "Copy failed", Content = tostring(err) })
    else
        Notifier.Push({
            Type = "Warning", Title = "Clipboard unavailable",
            Content = "No clipboard API in this environment. A dialog with the text was opened instead.",
        })
    end
    Win.ShowTextDialog("Copy " .. label, text)
    return false
end

function Win.Build()
    local P = Palette
    local Anchor = new("Frame", {
        Name = "Anchor", BackgroundTransparency = 1, Size = UDim2.fromOffset(Win.Width, Win.Height),
        Visible = false, Parent = Gui,
    })
    Win.AnchorCorner = corner(Anchor, 10)
    Win.AnchorStroke = stroke(Anchor, "Stroke", 1, 0.35)
    local Main = new("CanvasGroup", {
        Name = "Window", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(Win.Width, Win.Height), BackgroundColor3 = "Background",
        GroupTransparency = 1, Parent = Anchor,
    })
    corner(Main, 10)
    Win.Anchor, Win.Main = Anchor, Main
    Win.Scaler = new("UIScale", { Parent = Main })
    local Topbar = new("Frame", { Name = "Topbar", BackgroundColor3 = "Secondary", Size = UDim2.new(1, 0, 0, TOPBAR_H), Parent = Main })
    new("Frame", { BackgroundColor3 = "Stroke", BackgroundTransparency = 0.5, Position = UDim2.new(0, 0, 1, -1), Size = UDim2.new(1, 0, 0, 1), Parent = Topbar })
    Win.Topbar = Topbar
    local left = new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(0, 0, 1, 0), AutomaticSize = Enum.AutomaticSize.X, Parent = Topbar })
    list(left, 10, Enum.FillDirection.Horizontal, Enum.HorizontalAlignment.Left, Enum.VerticalAlignment.Center)
    pad(left, 14, 0, 0, 0)
    local logo = new("Frame", { BackgroundColor3 = "Accent", Size = UDim2.fromOffset(24, 24), LayoutOrder = 1, Parent = left })
    corner(logo, 7)
    txt(logo, "R", 14, "Bold", "OnAccent", { Size = UDim2.fromScale(1, 1), TextXAlignment = Enum.TextXAlignment.Center })
    txt(left, "RELAX", 15, "Bold", "Text", { AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.fromOffset(0, 20), LayoutOrder = 2 })
    txt(left, "Hub", 12, "Medium", "SubText", { AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.fromOffset(0, 20), LayoutOrder = 3 })
    local pill = new("Frame", {
        BackgroundColor3 = "Surface", Size = UDim2.fromOffset(0, 22), AutomaticSize = Enum.AutomaticSize.X, LayoutOrder = 4, Parent = left,
    })
    corner(pill, 11)
    pad(pill, 9, 0, 10, 0)
    list(pill, 6, Enum.FillDirection.Horizontal, Enum.HorizontalAlignment.Left, Enum.VerticalAlignment.Center)
    Win.StatusDot = new("Frame", { BackgroundColor3 = P.Success, Size = UDim2.fromOffset(6, 6), LayoutOrder = 1, Parent = pill })
    corner(Win.StatusDot, 3)
    Win.StatusLabel = txt(pill, "Active", 11, "Medium", "SubText", {
        AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.fromOffset(0, 16), LayoutOrder = 2,
    })
    local right = new("Frame", {
        BackgroundTransparency = 1, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0),
        Size = UDim2.new(0, 0, 1, 0), AutomaticSize = Enum.AutomaticSize.X, Parent = Topbar,
    })
    list(right, 4, Enum.FillDirection.Horizontal, Enum.HorizontalAlignment.Right, Enum.VerticalAlignment.Center)
    local acct = new("Frame", { BackgroundColor3 = "Surface", Size = UDim2.fromOffset(26, 26), LayoutOrder = 1, Parent = right })
    corner(acct, 13)
    local acctIcon = Icons.Create("user", acct, P.SubText, 16):Center()
    local acctImg = new("ImageLabel", { Size = UDim2.fromScale(1, 1), Parent = acct })
    corner(acctImg, 13)
    Avatar.With(function(img) acctImg.Image = img; acctIcon.Root.Visible = false end)
    new("Frame", { BackgroundTransparency = 1, Size = UDim2.fromOffset(6, 1), LayoutOrder = 2, Parent = right })
    local function topButton(iconName, order, hoverKey)
        local b = new("TextButton", { Size = UDim2.fromOffset(30, 28), BackgroundColor3 = "SurfaceHover", BackgroundTransparency = 1, LayoutOrder = order, Parent = right })
        corner(b, 7)
        local ic = Icons.Create(iconName, b, Palette.SubText, 16):Center()
        local ic2
        b.MouseEnter:Connect(function()
            local hk = hoverKey and Palette[hoverKey] or Palette.Text
            tween(b, 0.12, { BackgroundTransparency = hoverKey and 0.8 or 0.4, BackgroundColor3 = hoverKey and Palette[hoverKey] or Palette.SurfaceHover })
            ic:SetColor(hk, true)
            if ic2 then ic2:SetColor(hk, true) end
        end)
        b.MouseLeave:Connect(function()
            tween(b, 0.12, { BackgroundTransparency = 1 })
            ic:SetColor(Palette.SubText, true)
            if ic2 then ic2:SetColor(Palette.SubText, true) end
        end)
        return b, ic, function(second) ic2 = second end
    end
    local searchBtn = topButton("search", 3)
    local hideBtn = topButton("eye", 4)
    local minBtn, minIcon, setIc2 = topButton("minimize", 5)
    local expandIcon = Icons.Create("expand", minBtn, Palette.SubText, 16):Center()
    expandIcon.Root.Visible = false
    setIc2(expandIcon)
    local closeBtn = topButton("close", 6, "Error")
    Win.MinIcon, Win.ExpandIcon = minIcon, expandIcon
    searchBtn.MouseButton1Click:Connect(function() Win.OpenSearch() end)
    hideBtn.MouseButton1Click:Connect(function()
        Win.Hide()
        Notifier.Push({
            Type = "Info", Title = "UI hidden",
            Content = "Press " .. Win.KeyName("keys.toggle", "RightShift") .. " or tap the round R button to show it again.",
        })
    end)
    minBtn.MouseButton1Click:Connect(function() Win.SetMinimized(not Win.Minimized) end)
    closeBtn.MouseButton1Click:Connect(function()
        Win.Closing = true
        Win.Hide()
        task.delay(State.Animations and 0.22 or 0, function() Hub:Destroy() end)
    end)
    local Sidebar = new("Frame", {
        Name = "Sidebar", BackgroundColor3 = "Secondary", Position = UDim2.fromOffset(0, TOPBAR_H),
        Size = UDim2.new(0, SIDEBAR_W, 1, -(TOPBAR_H + FOOTER_H)), Parent = Main,
    })
    new("Frame", { BackgroundColor3 = "Stroke", BackgroundTransparency = 0.55, Position = UDim2.new(1, -1, 0, 0), Size = UDim2.new(0, 1, 1, 0), Parent = Sidebar })
    Win.Sidebar = Sidebar
    Win.Scroll = new("ScrollingFrame", {
        Name = "Tabs", Position = UDim2.fromOffset(0, LIST_TOP), Size = UDim2.new(1, -2, 1, -LIST_TOP - 6),
        CanvasSize = UDim2.new(), ScrollBarThickness = 2, ScrollBarImageColor3 = "Stroke",
        ScrollingDirection = Enum.ScrollingDirection.Y, Parent = Sidebar,
    })
    Win.Pill = new("Frame", {
        BackgroundColor3 = "Surface", Position = UDim2.fromOffset(10, 0), Size = UDim2.fromOffset(SIDEBAR_W - 20, BTN_H),
        Visible = false, ZIndex = 1, Parent = Win.Scroll,
    })
    corner(Win.Pill, 8)
    Win.TabList = new("Frame", {
        BackgroundTransparency = 1, Position = UDim2.fromOffset(10, 0), Size = UDim2.new(1, -20, 1, 0),
        ZIndex = 2, Parent = Win.Scroll,
    })
    list(Win.TabList, BTN_GAP)
    Win.Bar = new("Frame", {
        BackgroundColor3 = "Accent", Position = UDim2.fromOffset(0, 9), Size = UDim2.fromOffset(3, 18), ZIndex = 3, Parent = Win.Scroll,
    })
    corner(Win.Bar, 2)
    Win.Content = new("Frame", {
        Name = "Content", BackgroundTransparency = 1, ClipsDescendants = true,
        Position = UDim2.fromOffset(SIDEBAR_W, TOPBAR_H), Size = UDim2.new(1, -SIDEBAR_W, 1, -(TOPBAR_H + FOOTER_H)), Parent = Main,
    })
    local Footer = new("Frame", {
        Name = "Footer", BackgroundColor3 = "Secondary", Position = UDim2.new(0, 0, 1, -FOOTER_H),
        Size = UDim2.new(1, 0, 0, FOOTER_H), Parent = Main,
    })
    new("Frame", { BackgroundColor3 = "Stroke", BackgroundTransparency = 0.5, Size = UDim2.new(1, 0, 0, 1), Parent = Footer })
    Win.Footer = Footer
    Win.FooterInfo = txt(Footer, "", 11, "Regular", "SubText", {
        RichText = true, Position = UDim2.fromOffset(14, 0), Size = UDim2.new(0.55, -14, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd,
    })
    Win.FooterKeys = txt(Footer, "", 11, "Regular", "SubText", {
        Position = UDim2.new(0.55, 0, 0, 0), Size = UDim2.new(0.45, -30, 1, 0), TextXAlignment = Enum.TextXAlignment.Right,
        TextTruncate = Enum.TextTruncate.AtEnd,
    })
    local grip = new("TextButton", {
        BackgroundTransparency = 1, AnchorPoint = Vector2.new(1, 1), Position = UDim2.fromScale(1, 1),
        Size = UDim2.fromOffset(22, 22), ZIndex = 20, Parent = Main,
    })
    for _, p in ipairs({ { 15, 15 }, { 11, 15 }, { 15, 11 } }) do
        new("Frame", { BackgroundColor3 = "Muted", Position = UDim2.fromOffset(p[1], p[2]), Size = UDim2.fromOffset(2, 2), ZIndex = 20, Parent = grip })
    end
    Win.Grip = grip
    grip.InputBegan:Connect(function(input)
        if not isPress(input) then return end
        local start = Vector2.new(input.Position.X, input.Position.Y)
        local w0, h0 = Win.Width, Win.Height
        local s = Win.Scale()
        local vp = viewport()
        local maxW = math.max(MIN_W, (vp.X - Anchor.Position.X.Offset) / s)
        local maxH = math.max(MIN_H, (vp.Y - Anchor.Position.Y.Offset) / s)
        beginDrag(input, function(pos)
            local d = (pos - start) / s
            Win.Width = clamp(w0 + d.X, MIN_W, maxW)
            Win.Height = clamp(h0 + d.Y, MIN_H, maxH)
            Anchor.Size = UDim2.fromOffset(Win.Width * s, Win.Height * s)
            Main.Size = UDim2.fromOffset(Win.Width, Win.Height)
        end, function() Win.SyncPosNorm() end)
    end)
    Topbar.InputBegan:Connect(function(input)
        if not isPress(input) then return end
        local start = Vector2.new(input.Position.X, input.Position.Y)
        local p0 = Vector2.new(Anchor.Position.X.Offset, Anchor.Position.Y.Offset)
        beginDrag(input, function(pos)
            local d = pos - start
            local vp = viewport()
            local pw = Anchor.Size.X.Offset
            Anchor.Position = UDim2.fromOffset(clamp(p0.X + d.X, 80 - pw, vp.X - 80), clamp(p0.Y + d.Y, 0, vp.Y - 44))
        end, function() Win.SyncPosNorm() end)
    end)
    local chip = new("TextButton", {
        Name = "RestoreChip", BackgroundColor3 = "Accent", Position = UDim2.new(0, 14, 0.5, -21),
        Size = UDim2.fromOffset(42, 42), Visible = false, Parent = Gui,
    })
    corner(chip, 21)
    txt(chip, "R", 17, "Bold", "OnAccent", { Size = UDim2.fromScale(1, 1), TextXAlignment = Enum.TextXAlignment.Center })
    Win.Chip = chip
    chip.InputBegan:Connect(function(input)
        if not isPress(input) then return end
        local start = Vector2.new(input.Position.X, input.Position.Y)
        local p0 = chip.Position
        local moved = false
        beginDrag(input, function(pos)
            local d = pos - start
            if d.Magnitude > 6 then moved = true end
            if moved then chip.Position = UDim2.new(p0.X.Scale, p0.X.Offset + d.X, p0.Y.Scale, p0.Y.Offset + d.Y) end
        end, function()
            if not moved then
                Win.Show()
            else
                local vp = viewport()
                local ap = chip.AbsolutePosition
                chip.Position = UDim2.fromOffset(clamp(ap.X, 0, vp.X - 42), clamp(ap.Y, 0, vp.Y - 42))
            end
        end)
    end)
    Gui:GetPropertyChangedSignal("AbsoluteSize"):Connect(function()
        debounce("viewport", 0.12, function() Win.Apply(false) end)
    end)
end

Win.Build()

function Win.Splash()
    if not State.Animations then return end
    local overlay = new("CanvasGroup", { Name = "Splash", BackgroundColor3 = "Background", Size = UDim2.fromScale(1, 1), ZIndex = 60, Parent = Win.Main })
    local logo = new("Frame", {
        BackgroundColor3 = "Accent", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, -24),
        Size = UDim2.fromOffset(46, 46), ZIndex = 61, Parent = overlay,
    })
    corner(logo, 13)
    txt(logo, "R", 24, "Bold", "OnAccent", { Size = UDim2.fromScale(1, 1), TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 62 })
    txt(overlay, "RELAX", 15, "Bold", "Text", {
        AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0.5, 10), Size = UDim2.fromOffset(120, 20),
        TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 61,
    })
    local loader = Widgets.Loader(overlay, {
        AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0.5, 42), Size = UDim2.fromOffset(120, 3), ZIndex = 61,
    })
    loader:Start()
    task.spawn(function()
        local t0 = os.clock()
        repeat
            task.wait(0.05)
        until Hub.Destroyed or (Avatar.Image ~= nil and os.clock() - t0 > 0.6) or os.clock() - t0 > 1.5
        if Hub.Destroyed then return end
        loader:Stop()
        tween(overlay, 0.35, { GroupTransparency = 1 })
        task.delay(State.Animations and 0.4 or 0, function() overlay:Destroy() end)
    end)
end

local Host = {}
Host.__index = Host
local Tab = setmetatable({}, { __index = Host })
Tab.__index = Tab
local Subtab = setmetatable({}, { __index = Host })
Subtab.__index = Subtab

local Dummy = setmetatable({}, { __index = function() return function() end end })

local function ownerOf(self)
    if self._tabRef then return self._tabRef, self._subRef end
    if self.Tab then return self.Tab, self end
    return self, nil
end

local function factory(typeName, builder)
    return function(self, o)
        if type(o) == "string" then o = { Name = o } end
        if type(o) ~= "table" then o = {} end
        o.Name = tostring(o.Name or typeName)
        if o.Flag then
            local inner, changed = o.Callback, o.Changed
            o.Callback = function(...)
                Config.Touch()
                if inner then return inner(...) end
            end
            o.Changed = function(...)
                Config.Touch()
                if changed then return changed(...) end
            end
        end
        local before = self._order or 0
        local ok, comp = pcall(builder, self, o)
        if ok and type(comp) == "table" then
            if comp.Flag then Win.Flags[comp.Flag] = comp end
            if typeName ~= "Divider" and typeName ~= "Paragraph" then
                local t, s = ownerOf(self)
                if t and t.Index then
                    Win.Search[#Win.Search + 1] = { Name = o.Name, Type = typeName, Tab = t, Sub = s, Instance = comp.Instance }
                end
            end
            return comp
        end
        warn(string.format("[RELAX] %s '%s' failed: %s", typeName, o.Name, tostring(comp)))
        if (self._order or 0) > before and self._lastRow then pcall(function() self._lastRow:Destroy() end) end
        Notifier.Push({ Type = "Error", Title = "Component failed", Content = typeName .. " '" .. o.Name .. "': " .. tostring(comp) })
        return Dummy
    end
end

local function toKeyCode(v)
    if typeof(v) == "EnumItem" and v.EnumType == Enum.KeyCode then return v end
    if type(v) == "string" and v ~= "" and v ~= "None" then
        local ok, k = pcall(function() return Enum.KeyCode[v] end)
        if ok and k then return k end
    end
    return nil
end

function Host:_next()
    self._order = (self._order or 0) + 1
    return self._order
end

function Host:_row(height)
    local row = new("Frame", {
        BackgroundColor3 = "Surface", Size = UDim2.new(1, 0, 0, height), LayoutOrder = self:_next(), Parent = self.Container,
    })
    corner(row, 8)
    self._lastRow = row
    return row
end

function Host:CreateGroup()
    local frame = new("Frame", {
        BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
        LayoutOrder = self:_next(), Parent = self.Container,
    })
    list(frame, 8)
    local t, s = ownerOf(self)
    local g = setmetatable({ Container = frame, Window = Win, _order = 0, Frame = frame, _tabRef = t, _subRef = s }, Host)
    function g:SetVisible(v) frame.Visible = v and true or false end
    return g
end

Host.CreateSection = factory("Section", function(self, o)
    local f = new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 30), LayoutOrder = self:_next(), Parent = self.Container })
    self._lastRow = f
    local label = txt(f, string.upper(o.Name), 11, "SemiBold", "SubText", {
        Position = UDim2.fromOffset(2, 0), Size = UDim2.new(1, -4, 1, -6), TextYAlignment = Enum.TextYAlignment.Bottom,
    })
    new("Frame", { BackgroundColor3 = "Stroke", BackgroundTransparency = 0.5, Position = UDim2.new(0, 0, 1, -1), Size = UDim2.new(1, 0, 0, 1), Parent = f })
    local comp = { Type = "Section", Name = o.Name, Instance = f }
    function comp:Get() return label.Text end
    function comp:Set(t) label.Text = string.upper(tostring(t)) end
    function comp:Destroy() f:Destroy() end
    return comp
end)

Host.CreateParagraph = factory("Paragraph", function(self, o)
    local row = self:_row(10)
    row.AutomaticSize = Enum.AutomaticSize.Y
    row.Size = UDim2.new(1, 0, 0, 0)
    pad(row, 14, 12, 14, 12)
    list(row, 4)
    local title = txt(row, tostring(o.Title or o.Name), 13, "SemiBold", "Text", {
        AutomaticSize = Enum.AutomaticSize.Y, Size = UDim2.new(1, 0, 0, 0), TextWrapped = true, LayoutOrder = 1,
    })
    local body = txt(row, tostring(o.Content or ""), 12, "Regular", "SubText", {
        AutomaticSize = Enum.AutomaticSize.Y, Size = UDim2.new(1, 0, 0, 0), TextWrapped = true, LayoutOrder = 2,
        RichText = o.RichText == true, Visible = (o.Content ~= nil and o.Content ~= ""),
    })
    local comp = { Type = "Paragraph", Name = o.Name, Instance = row, Label = body }
    function comp:Get() return title.Text, body.Text end
    function comp:Set(t, c)
        if t ~= nil then title.Text = tostring(t); title.Visible = tostring(t) ~= "" end
        if c ~= nil then body.Text = tostring(c); body.Visible = tostring(c) ~= "" end
    end
    function comp:Destroy() row:Destroy() end
    return comp
end)

Host.CreateDivider = factory("Divider", function(self, o)
    local f = new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 10), LayoutOrder = self:_next(), Parent = self.Container })
    self._lastRow = f
    new("Frame", { BackgroundColor3 = "Stroke", BackgroundTransparency = 0.5, AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.fromScale(0, 0.5), Size = UDim2.new(1, 0, 0, 1), Parent = f })
    local comp = { Type = "Divider", Name = o.Name, Instance = f }
    function comp:Destroy() f:Destroy() end
    return comp
end)

Host.CreateButton = factory("Button", function(self, o)
    local row = self:_row(42)
    local label = txt(row, o.Name, 13, "Medium", "Text", { Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -140, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd })
    local btn = Widgets.Button(row, {
        Text = o.ButtonText or "Run", Style = o.Style or "Soft", Icon = o.Icon, Size = UDim2.fromOffset(96, 28), Callback = o.Callback,
    })
    btn.Instance.AnchorPoint = Vector2.new(1, 0.5)
    btn.Instance.Position = UDim2.new(1, -10, 0.5, 0)
    Widgets.RowHover(row, row)
    local comp = { Type = "Button", Name = o.Name, Instance = row, Button = btn }
    function comp:Get() return label.Text end
    function comp:Set(t) label.Text = tostring(t) end
    function comp:SetText(t) btn:SetText(t) end
    function comp:SetCallback(f) btn:SetCallback(f) end
    function comp:SetEnabled(v) btn:SetEnabled(v) end
    function comp:Fire() runCallback(o.Name, o.Callback) end
    function comp:Destroy() row:Destroy() end
    return comp
end)

Host.CreateToggle = factory("Toggle", function(self, o)
    local value = o.Default == true
    local callback = o.Callback
    local row = self:_row(42)
    txt(row, o.Name, 13, "Medium", "Text", { Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -80, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd })
    local track = new("Frame", {
        AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -14, 0.5, 0), Size = UDim2.fromOffset(38, 20),
        BackgroundColor3 = Palette.Stroke, Parent = row,
    })
    corner(track, 10)
    local knob = new("Frame", {
        AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.fromOffset(3, 10), Size = UDim2.fromOffset(14, 14),
        BackgroundColor3 = Palette.SubText, Parent = track,
    })
    corner(knob, 7)
    local hit = new("TextButton", { BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), Parent = row })
    Widgets.RowHover(row, hit)
    local function render(animate)
        local P = Palette
        local d = animate and 0.16 or 0
        setProps(track, d, { BackgroundColor3 = value and P.Accent or P.Stroke })
        setProps(knob, d, {
            Position = value and UDim2.fromOffset(21, 10) or UDim2.fromOffset(3, 10),
            BackgroundColor3 = value and P.OnAccent or P.SubText,
        })
    end
    render(false)
    Theme.Watch(row, function() render(false) end)
    local comp = { Type = "Toggle", Name = o.Name, Instance = row, Flag = o.Flag, Default = value }
    function comp:Get() return value end
    function comp:Set(v, silent)
        v = (v == true)
        if v == value then return end
        value = v
        render(true)
        if not silent then runCallback(o.Name, callback, value) end
    end
    function comp:SetCallback(f) callback = f end
    function comp:Toggle() self:Set(not value) end
    function comp:Serialize() return value end
    function comp:Deserialize(v) self:Set(v == true) end
    function comp:Destroy() row:Destroy() end
    hit.MouseButton1Click:Connect(function() comp:Toggle() end)
    return comp
end)

local function buildOptions(raw)
    local out = {}
    for _, v in ipairs(type(raw) == "table" and raw or {}) do out[#out + 1] = tostring(v) end
    return out
end

local function buildDropdown(self, o, multi)
    local options = buildOptions(o.Options)
    local value
    local selected = {}
    if multi then
        for _, v in ipairs(type(o.Default) == "table" and o.Default or {}) do selected[tostring(v)] = true end
    else
        value = o.Default ~= nil and tostring(o.Default) or nil
        if value == nil or not table.find(options, value) then value = options[1] end
    end
    local callback = o.Callback
    local row = self:_row(42)
    row.ClipsDescendants = true
    local head = new("TextButton", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 42), Parent = row })
    txt(head, o.Name, 13, "Medium", "Text", { Position = UDim2.fromOffset(14, 0), Size = UDim2.new(0.5, -14, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd })
    local valueLabel = txt(head, "", 12, "Medium", "SubText", {
        AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -40, 0, 0), Size = UDim2.new(0.5, -46, 1, 0),
        TextXAlignment = Enum.TextXAlignment.Right, TextTruncate = Enum.TextTruncate.AtEnd,
    })
    local chev = Icons.Create("chevron", head, Palette.SubText, 16)
    chev.Root.AnchorPoint = Vector2.new(1, 0.5)
    chev.Root.Position = UDim2.new(1, -14, 0.5, 0)
    local listFrame = new("ScrollingFrame", {
        Position = UDim2.fromOffset(8, 46), Size = UDim2.new(1, -16, 0, 0), CanvasSize = UDim2.new(),
        AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollBarThickness = 2, ScrollBarImageColor3 = "Stroke", Parent = row,
    })
    list(listFrame, 2)
    local buttons = {}
    local open = false
    local function selectedList()
        local out = {}
        for _, opt in ipairs(options) do
            if selected[opt] then out[#out + 1] = opt end
        end
        return out
    end
    local function summary()
        if not multi then return value or "-" end
        local l = selectedList()
        if #l == 0 then return "None" end
        if #l <= 2 then return table.concat(l, ", ") end
        return #l .. " selected"
    end
    local function renderOptions(animate)
        local P = Palette
        for opt, b in pairs(buttons) do
            local on = multi and selected[opt] or (opt == value)
            setProps(b.Button, animate and 0.12 or 0, { BackgroundTransparency = on and 0 or 1, TextColor3 = on and P.Accent or P.Text })
            if b.Check then b.Check.Root.Visible = on and true or false; b.Check:SetColor(P.Accent, false) end
        end
        valueLabel.Text = summary()
    end
    local function listHeight() return math.min(#options, 6) * 32 end
    local function setOpen(state)
        if state == open then return end
        open = state
        local lh = listHeight()
        tween(row, 0.2, { Size = UDim2.new(1, 0, 0, open and (46 + lh + 8) or 42) })
        tween(listFrame, 0.2, { Size = UDim2.new(1, -16, 0, open and lh or 0) })
        tween(chev.Root, 0.2, { Rotation = open and 180 or 0 })
    end
    local comp = { Type = multi and "MultiDropdown" or "Dropdown", Name = o.Name, Instance = row, Flag = o.Flag }
    local function fire()
        if multi then
            runCallback(o.Name, callback, selectedList())
        else
            runCallback(o.Name, callback, value)
        end
    end
    local function rebuild()
        for _, b in pairs(buttons) do b.Button:Destroy() end
        buttons = {}
        for i, opt in ipairs(options) do
            local b = new("TextButton", {
                Text = opt, TextSize = 12, Weight = "Medium", TextXAlignment = Enum.TextXAlignment.Left,
                BackgroundColor3 = "SurfaceHover", BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 30),
                LayoutOrder = i, Parent = listFrame,
            })
            corner(b, 6)
            pad(b, 10, 0, 10, 0)
            local entry = { Button = b }
            if multi then
                entry.Check = Icons.Create("check", b, Palette.Accent, 14)
                entry.Check.Root.AnchorPoint = Vector2.new(1, 0.5)
                entry.Check.Root.Position = UDim2.new(1, 0, 0.5, 0)
                entry.Check.Root.Visible = false
            end
            buttons[opt] = entry
            b.MouseEnter:Connect(function()
                local on = multi and selected[opt] or (opt == value)
                if not on then tween(b, 0.1, { BackgroundTransparency = 0.5 }) end
            end)
            b.MouseLeave:Connect(function()
                local on = multi and selected[opt] or (opt == value)
                if not on then tween(b, 0.1, { BackgroundTransparency = 1 }) end
            end)
            b.MouseButton1Click:Connect(function()
                if multi then
                    selected[opt] = not selected[opt] or nil
                    renderOptions(true)
                    fire()
                else
                    local changed = (value ~= opt)
                    value = opt
                    renderOptions(true)
                    setOpen(false)
                    if changed then fire() end
                end
            end)
        end
        renderOptions(false)
        if open then
            row.Size = UDim2.new(1, 0, 0, 46 + listHeight() + 8)
            listFrame.Size = UDim2.new(1, -16, 0, listHeight())
        end
    end
    rebuild()
    Theme.Watch(row, function() renderOptions(false) end)
    head.MouseButton1Click:Connect(function() setOpen(not open) end)
    Widgets.RowHover(row, head)
    comp.Default = multi and selectedList() or value
    function comp:Get() if multi then return selectedList() end return value end
    function comp:Set(v, silent)
        if multi then
            local new_sel = {}
            for _, x in ipairs(type(v) == "table" and v or {}) do
                if table.find(options, tostring(x)) then new_sel[tostring(x)] = true end
            end
            selected = new_sel
            renderOptions(true)
            if not silent then fire() end
            return true
        end
        v = tostring(v)
        if not table.find(options, v) then
            warn(string.format("[RELAX] Dropdown '%s': '%s' is not a valid option", o.Name, v))
            return false
        end
        if v == value then return true end
        value = v
        renderOptions(true)
        if not silent then fire() end
        return true
    end
    function comp:SetCallback(f) callback = f end
    function comp:Refresh(newOptions, keep)
        local old = self:Get()
        options = buildOptions(newOptions)
        if multi then
            local keepSel = {}
            for _, x in ipairs(old) do
                if keep and table.find(options, x) then keepSel[x] = true end
            end
            selected = keepSel
        else
            value = (keep and table.find(options, old)) and old or options[1]
        end
        rebuild()
    end
    function comp:Open() setOpen(true) end
    function comp:Close() setOpen(false) end
    function comp:Serialize() return self:Get() end
    function comp:Deserialize(v)
        if multi then self:Set(v) elseif type(v) == "string" then self:Set(v) end
    end
    function comp:Destroy() row:Destroy() end
    return comp
end
Host.CreateDropdown = factory("Dropdown", function(self, o) return buildDropdown(self, o, false) end)
Host.CreateMultiDropdown = factory("MultiDropdown", function(self, o) return buildDropdown(self, o, true) end)

Host.CreateSlider = factory("Slider", function(self, o)
    local min, max = tonumber(o.Min) or 0, tonumber(o.Max) or 100
    if max <= min then max = min + 1 end
    local inc = tonumber(o.Increment) or 1
    if inc <= 0 then inc = 1 end
    local suffix = o.Suffix and tostring(o.Suffix) or ""
    local callback = o.Callback
    local function norm(v)
        v = tonumber(v) or min
        return clamp(round(v - min, inc) + min, min, max)
    end
    local value = norm(o.Default or min)
    local row = self:_row(54)
    txt(row, o.Name, 13, "Medium", "Text", { Position = UDim2.fromOffset(14, 8), Size = UDim2.new(1, -110, 0, 18), TextTruncate = Enum.TextTruncate.AtEnd })
    local valueLabel = txt(row, "", 12, "SemiBold", "SubText", {
        AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -14, 0, 8), Size = UDim2.fromOffset(90, 18), TextXAlignment = Enum.TextXAlignment.Right,
    })
    local region = new("TextButton", { BackgroundTransparency = 1, Position = UDim2.fromOffset(14, 28), Size = UDim2.new(1, -28, 0, 20), Parent = row })
    local track = new("Frame", {
        AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.fromScale(0, 0.5), Size = UDim2.new(1, 0, 0, 6),
        BackgroundColor3 = "Stroke", Parent = region,
    })
    corner(track, 3)
    local fill = new("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = "Accent", Parent = track })
    corner(fill, 3)
    local knob = new("Frame", {
        AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0, 0.5), Size = UDim2.fromOffset(12, 12),
        BackgroundColor3 = "Text", Parent = track,
    })
    corner(knob, 6)
    local function render(animate)
        local r = (value - min) / (max - min)
        local d = animate and 0.08 or 0
        setProps(fill, d, { Size = UDim2.fromScale(r, 1) })
        setProps(knob, d, { Position = UDim2.fromScale(r, 0.5) })
        valueLabel.Text = string.format("%g", value) .. suffix
    end
    render(false)
    region.MouseEnter:Connect(function() tween(knob, 0.12, { Size = UDim2.fromOffset(15, 15) }) end)
    region.MouseLeave:Connect(function() tween(knob, 0.12, { Size = UDim2.fromOffset(12, 12) }) end)
    Widgets.RowHover(row, region)
    local comp = { Type = "Slider", Name = o.Name, Instance = row, Flag = o.Flag, Default = value, Min = min, Max = max }
    function comp:Get() return value end
    function comp:Set(v, silent)
        v = norm(v)
        if v == value then return end
        value = v
        render(true)
        if not silent then runCallback(o.Name, callback, value) end
    end
    function comp:SetCallback(f) callback = f end
    function comp:Serialize() return value end
    function comp:Deserialize(v) if type(v) == "number" then self:Set(v) end end
    function comp:Destroy() row:Destroy() end
    bindDrag(region, function(r) comp:Set(min + r * (max - min)) end)
    return comp
end)

Host.CreateTextbox = factory("Textbox", function(self, o)
    local callback = o.Callback
    local value = tostring(o.Default or "")
    local row = self:_row(42)
    txt(row, o.Name, 13, "Medium", "Text", { Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -210, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd })
    local box = new("TextBox", {
        AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.fromOffset(180, 28),
        BackgroundColor3 = "Secondary", Text = value, PlaceholderText = tostring(o.Placeholder or ""), PlaceholderColor3 = "Muted",
        TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, ClearTextOnFocus = o.ClearOnFocus == true, Parent = row,
    })
    corner(box, 6)
    pad(box, 8, 0, 8, 0)
    local st = stroke(box, "Accent", 1, 1)
    box.Focused:Connect(function() tween(st, 0.12, { Transparency = 0 }) end)
    local comp = { Type = "Textbox", Name = o.Name, Instance = row, Box = box, Flag = o.Flag, Default = value }
    box.FocusLost:Connect(function(enter)
        tween(st, 0.15, { Transparency = 1 })
        local t = box.Text
        if o.NumbersOnly then t = (t:gsub("[^%d%.%-]", "")) end
        if type(o.Validate) == "function" then
            local ok, valid = pcall(o.Validate, t)
            if not ok or valid == false then
                box.Text = value
                Notifier.Push({ Type = "Warning", Title = o.Name, Content = "Invalid value, kept the previous one." })
                return
            end
        end
        box.Text = t
        value = t
        runCallback(o.Name, callback, t, enter)
    end)
    Widgets.RowHover(row, row)
    function comp:Get() return box.Text end
    function comp:Set(t, silent)
        value = tostring(t or "")
        box.Text = value
        if not silent then runCallback(o.Name, callback, value, false) end
    end
    function comp:SetCallback(f) callback = f end
    function comp:Serialize() return box.Text end
    function comp:Deserialize(v) if type(v) == "string" then self:Set(v) end end
    function comp:Destroy() row:Destroy() end
    return comp
end)

Host.CreateKeybind = factory("Keybind", function(self, o)
    local key = toKeyCode(o.Default)
    local callback = o.Callback
    local row = self:_row(42)
    txt(row, o.Name, 13, "Medium", "Text", { Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -150, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd })
    local btn = new("TextButton", {
        AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.fromOffset(116, 28),
        BackgroundColor3 = "Secondary", TextSize = 12, Weight = "SemiBold", Parent = row,
    })
    corner(btn, 6)
    local comp = { Type = "Keybind", Name = o.Name, Instance = row, Flag = o.Flag, Default = key }
    local function render()
        local P = Palette
        if Win.Capturing == comp then
            btn.Text = "Press a key..."
            btn.TextColor3 = P.Accent
        else
            btn.Text = key and key.Name or "None"
            btn.TextColor3 = key and P.Text or P.Muted
        end
    end
    render()
    Theme.Watch(row, render)
    Widgets.RowHover(row, row)
    btn.MouseButton1Click:Connect(function()
        if Win.Capturing == comp then
            Win.Capturing = nil
        else
            local prev = Win.Capturing
            Win.Capturing = comp
            if prev and prev.Render then prev.Render() end
        end
        render()
    end)
    comp.Render = render
    function comp:Get() return key end
    function comp:Set(k, silent)
        key = toKeyCode(k)
        render()
        if not silent then runCallback(o.Name, o.Changed, key) end
    end
    function comp:Trigger() runCallback(o.Name, callback, key) end
    function comp:SetCallback(f) callback = f end
    function comp:Serialize() return key and key.Name or "None" end
    function comp:Deserialize(v) self:Set(toKeyCode(v)) end
    function comp:Destroy()
        local i = table.find(Win.Keybinds, comp)
        if i then table.remove(Win.Keybinds, i) end
        row:Destroy()
    end
    table.insert(Win.Keybinds, comp)
    return comp
end)

Host.CreateColorPicker = factory("ColorPicker", function(self, o)
    local color = typeof(o.Default) == "Color3" and o.Default or Palette.Accent
    local h, s, v = color:ToHSV()
    local callback = o.Callback
    local row = self:_row(42)
    row.ClipsDescendants = true
    local head = new("TextButton", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 42), Parent = row })
    txt(head, o.Name, 13, "Medium", "Text", { Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -140, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd })
    local hexLabel = txt(head, "", 12, "Medium", "SubText", {
        AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -52, 0, 0), Size = UDim2.fromOffset(72, 42), TextXAlignment = Enum.TextXAlignment.Right,
    })
    local swatch = new("Frame", {
        AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -14, 0.5, 0), Size = UDim2.fromOffset(28, 16), BackgroundColor3 = color, Parent = head,
    })
    corner(swatch, 5)
    local panel = new("Frame", { BackgroundTransparency = 1, Position = UDim2.fromOffset(0, 46), Size = UDim2.new(1, 0, 0, 116), Parent = row })
    local function makeBar(y, letter)
        txt(panel, letter, 11, "SemiBold", "SubText", { Position = UDim2.fromOffset(14, y), Size = UDim2.fromOffset(16, 20), TextXAlignment = Enum.TextXAlignment.Center })
        local region = new("TextButton", { BackgroundTransparency = 1, Position = UDim2.fromOffset(38, y), Size = UDim2.new(1, -54, 0, 20), Parent = panel })
        local track = new("Frame", {
            AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.fromScale(0, 0.5), Size = UDim2.new(1, 0, 0, 10),
            BackgroundColor3 = WHITE, Parent = region,
        })
        corner(track, 5)
        local grad = new("UIGradient", { Parent = track })
        local knob = new("Frame", {
            AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0, 0.5), Size = UDim2.fromOffset(6, 16),
            BackgroundColor3 = WHITE, Parent = track,
        })
        corner(knob, 3)
        stroke(knob, "Background", 1, 0.2)
        return { Region = region, Grad = grad, Knob = knob }
    end
    local hueBar, satBar, valBar = makeBar(4, "H"), makeBar(30, "S"), makeBar(56, "V")
    local keys = {}
    for i = 0, 6 do keys[#keys + 1] = ColorSequenceKeypoint.new(i / 6, Color3.fromHSV(math.min(i / 6, 0.9999), 1, 1)) end
    hueBar.Grad.Color = ColorSequence.new(keys)
    txt(panel, "HEX", 11, "SemiBold", "SubText", { Position = UDim2.fromOffset(14, 86), Size = UDim2.fromOffset(24, 26) })
    local hexBox = new("TextBox", {
        Position = UDim2.fromOffset(38, 86), Size = UDim2.fromOffset(96, 26), BackgroundColor3 = "Secondary", TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = panel,
    })
    corner(hexBox, 6)
    pad(hexBox, 8, 0, 8, 0)
    local comp = { Type = "ColorPicker", Name = o.Name, Instance = row, Flag = o.Flag, Default = color }
    local function render()
        color = Color3.fromHSV(h, s, v)
        hueBar.Knob.Position = UDim2.fromScale(h, 0.5)
        satBar.Knob.Position = UDim2.fromScale(s, 0.5)
        valBar.Knob.Position = UDim2.fromScale(v, 0.5)
        satBar.Grad.Color = ColorSequence.new(Color3.fromHSV(h, 0, v), Color3.fromHSV(h, 1, v))
        valBar.Grad.Color = ColorSequence.new(BLACK, Color3.fromHSV(h, s, 1))
        swatch.BackgroundColor3 = color
        hexLabel.Text = "#" .. color:ToHex():upper()
        if not hexBox:IsFocused() then hexBox.Text = color:ToHex():upper() end
    end
    render()
    local function fire() runCallback(o.Name, callback, color) end
    bindDrag(hueBar.Region, function(r) h = math.min(r, 0.9999); render(); fire() end)
    bindDrag(satBar.Region, function(r) s = r; render(); fire() end)
    bindDrag(valBar.Region, function(r) v = r; render(); fire() end)
    hexBox.FocusLost:Connect(function()
        local text = hexBox.Text:gsub("#", ""):gsub("%s", "")
        if #text == 6 then
            local ok, c = pcall(Color3.fromHex, text)
            if ok and c then
                h, s, v = c:ToHSV()
                render()
                fire()
                return
            end
        end
        hexBox.Text = color:ToHex():upper()
    end)
    local open = false
    head.MouseButton1Click:Connect(function()
        open = not open
        tween(row, 0.2, { Size = UDim2.new(1, 0, 0, open and 170 or 42) })
    end)
    Widgets.RowHover(row, head)
    function comp:Get() return color end
    function comp:Set(c, silent)
        if typeof(c) ~= "Color3" then return end
        h, s, v = c:ToHSV()
        render()
        if not silent then fire() end
    end
    function comp:SetCallback(f) callback = f end
    function comp:Serialize() return color:ToHex() end
    function comp:Deserialize(x)
        if type(x) == "string" then
            local ok, c = pcall(Color3.fromHex, x)
            if ok and c then self:Set(c) end
        end
    end
    function comp:Destroy() row:Destroy() end
    return comp
end)

function Tab:_render()
    local P = Palette
    local active, hover, dis = self.Active, self.Hover, self.Disabled
    local textC = dis and P.Muted or ((active or hover) and P.Text or P.SubText)
    local iconC = dis and P.Muted or (active and P.Accent or (hover and P.Text or P.SubText))
    local bgT = 1
    if not dis then
        if active then
            bgT = (Win.SidebarStyle == "Indicator") and 0.45 or 1
        elseif hover then
            bgT = 0.7
        end
    end
    tween(self.Label, 0.15, { TextColor3 = textC })
    self.Icon:SetColor(iconC, true)
    tween(self.Button, 0.15, { BackgroundTransparency = bgT })
end

function Tab:_layout(compact, animate)
    local d = animate and 0.24 or 0
    setProps(self.Icon.Root, d, { Position = UDim2.fromOffset(compact and 8 or 12, 8) })
    setProps(self.Label, d, { TextTransparency = compact and 1 or 0 })
    self.Badge.AnchorPoint = Vector2.new(1, 0.5)
    self.Badge.Position = compact and UDim2.new(1, -1, 0, 8) or UDim2.new(1, -8, 0.5, 0)
end

function Tab:SetDisabled(v)
    self.Disabled = v and true or false
    self:_render()
end

function Tab:SetBadge(n)
    n = tonumber(n) or 0
    self.Badge.Visible = n > 0
    self.BadgeLabel.Text = n > 99 and "99+" or tostring(n)
end

function Tab:Select() Win.SelectTab(self) end

function Tab:CreateSubtab(name)
    name = tostring(name or "Subtab")
    if not self._subBar then
        local barFrame = new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 34), LayoutOrder = -100, Parent = self.Container })
        self._subHolder = new("Frame", {
            BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
            LayoutOrder = -99, Parent = self.Container,
        })
        self._subs = {}
        self._subBar = Widgets.Segmented(barFrame, {}, nil, function(n) self:SelectSubtab(n) end)
    end
    local frame = new("Frame", {
        BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
        Visible = (#self._subs == 0), Parent = self._subHolder,
    })
    list(frame, 8)
    local sub = setmetatable({ Name = name, Container = frame, Window = Win, Tab = self, _order = 0 }, Subtab)
    self._subs[#self._subs + 1] = sub
    self._subBar:Add(name)
    return sub
end

function Tab:SelectSubtab(name)
    Win.CancelCapture()
    for _, sub in ipairs(self._subs or {}) do
        local on = (sub.Name == name)
        sub.Container.Visible = on
        sub.Active = on
        if on and sub.OnShow then pcall(sub.OnShow, sub) end
    end
    if self._subBar then self._subBar:Set(name, true) end
end

function Win:CreateTab(name, iconName)
    name = tostring(name or "Tab")
    local index = #Win.Tabs + 1
    local tab = setmetatable({
        Name = name, Window = Win, Index = index, _order = 0, Disabled = false, Active = false, Hover = false,
    }, Tab)
    local btn = new("TextButton", {
        Name = name, Size = UDim2.new(1, 0, 0, BTN_H), BackgroundColor3 = "Surface", BackgroundTransparency = 1,
        LayoutOrder = index, Parent = Win.TabList,
    })
    corner(btn, 8)
    tab.Button = btn
    tab.Icon = Icons.Create(iconName or "info", btn, Palette.SubText)
    tab.Icon.Root.Position = UDim2.fromOffset(12, 8)
    tab.Label = txt(btn, name, 13, "Medium", Palette.SubText, {
        Position = UDim2.fromOffset(44, 0), Size = UDim2.new(1, -52, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd,
    })
    tab.Badge = new("Frame", { BackgroundColor3 = "Accent", Size = UDim2.fromOffset(20, 16), Visible = false, Parent = btn })
    corner(tab.Badge, 8)
    tab.BadgeLabel = txt(tab.Badge, "0", 10, "Bold", "OnAccent", { Size = UDim2.fromScale(1, 1), TextXAlignment = Enum.TextXAlignment.Center })
    tab.Holder = new("CanvasGroup", {
        Name = name .. "Page", BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), Visible = false, Parent = Win.Content,
    })
    tab.Container = new("ScrollingFrame", {
        Size = UDim2.fromScale(1, 1), CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
        ScrollBarThickness = 3, ScrollBarImageColor3 = "Stroke", ScrollingDirection = Enum.ScrollingDirection.Y, Parent = tab.Holder,
    })
    list(tab.Container, 8)
    pad(tab.Container, 16, 16, 18, 20)
    btn.MouseEnter:Connect(function() tab.Hover = true; tab:_render() end)
    btn.MouseLeave:Connect(function() tab.Hover = false; tab:_render() end)
    btn.MouseButton1Click:Connect(function() Win.SelectTab(tab) end)
    Win.Tabs[index] = tab
    Win.Scroll.CanvasSize = UDim2.fromOffset(0, index * (BTN_H + BTN_GAP) + 8)
    tab:_layout(Win.SidebarW == SIDEBAR_COMPACT_W, false)
    tab:_render()
    Theme.Watch(btn, function() tab:_render() end)
    return tab
end

local Music = {
    State = "Stopped",
    CurrentId = nil, Title = "No track loaded", Artist = "", ErrorText = nil,
    Volume = 0.5, Muted = false, Loop = false,
    Playlist = {}, Index = nil, Token = 0, Listeners = {},
}
local Sound = Instance.new("Sound")
Sound.Name = "RELAX_Audio"
Sound.Volume = Music.Volume
Sound.Parent = SoundService
Hub.Maid:Give(Sound)

function Music.Fire()
    for _, fn in ipairs(Music.Listeners) do
        local ok, err = pcall(fn)
        if not ok then warn("[RELAX] music listener: " .. tostring(err)) end
    end
end
function Music.OnChange(fn) table.insert(Music.Listeners, fn) end

function Music.ParseId(text)
    local digits = tostring(text or ""):match("%d+")
    if digits and #digits >= 3 and #digits <= 16 then return digits end
    return nil
end

function Music.FindInPlaylist(id)
    for i, e in ipairs(Music.Playlist) do
        if e.Id == id then return i end
    end
    return nil
end

local function fetchInfo(id, cb)
    task.spawn(function()
        local ok, info = pcall(MarketplaceService.GetProductInfo, MarketplaceService, tonumber(id), Enum.InfoType.Asset)
        if Hub.Destroyed then return end
        cb((ok and type(info) == "table") and info or nil)
    end)
end

local function applyVolume() Sound.Volume = Music.Muted and 0 or Music.Volume end

function Music.Fail(token, msg)
    if token ~= Music.Token then return end
    Sound:Stop()
    Music.State = "Error"
    Music.ErrorText = msg
    Music.Title = "Playback unavailable"
    Notifier.Push({ Type = "Error", Title = "Audio failed", Content = string.format("ID %s: %s", tostring(Music.CurrentId), msg) })
    Music.Fire()
end

function Music.Load(rawId, autoplay)
    local id = Music.ParseId(rawId)
    if not id then
        Notifier.Push({ Type = "Warning", Title = "Invalid Audio ID", Content = "Enter a numeric Roblox audio ID or a library link." })
        return false
    end
    Music.Token += 1
    local token = Music.Token
    Sound:Stop()
    Music.CurrentId = id
    Music.State = "Loading"
    Music.ErrorText = nil
    Music.Title = "Loading audio " .. id
    Music.Artist = ""
    Music.Index = Music.FindInPlaylist(id)
    if Music.Index then
        local e = Music.Playlist[Music.Index]
        if not e.Pending then Music.Title, Music.Artist = e.Title, e.Artist end
    end
    Sound.SoundId = "rbxassetid://" .. id
    Sound.TimePosition = 0
    Sound.Looped = Music.Loop
    applyVolume()
    Music.Fire()
    fetchInfo(id, function(info)
        if token ~= Music.Token then return end
        if info then
            if info.AssetTypeId and info.AssetTypeId ~= 3 then
                Music.Fail(token, "This asset is not an audio file.")
                return
            end
            Music.Title = tostring(info.Name or Music.Title)
            Music.Artist = (type(info.Creator) == "table" and info.Creator.Name) and tostring(info.Creator.Name) or ""
            local e = Music.Index and Music.Playlist[Music.Index]
            if e then e.Title, e.Artist, e.Pending = Music.Title, Music.Artist, false end
            Music.Fire()
        end
    end)
    task.spawn(function()
        local status
        pcall(function()
            ContentProvider:PreloadAsync({ Sound }, function(_, st) status = st end)
        end)
        if token ~= Music.Token or Hub.Destroyed then return end
        if status == Enum.AssetFetchStatus.Failure or status == Enum.AssetFetchStatus.TimedOut then
            Music.Fail(token, "Roblox refused to load this audio (private, deleted, moderated or not allowed in this experience).")
            return
        end
        local t0 = os.clock()
        while not Sound.IsLoaded and os.clock() - t0 < 5 and token == Music.Token and not Hub.Destroyed do task.wait(0.1) end
        if token ~= Music.Token or Hub.Destroyed then return end
        if Sound.IsLoaded and Sound.TimeLength > 0 then
            Music.State = "Stopped"
            if autoplay ~= false then Music.Play() else Music.Fire() end
        else
            Music.Fail(token, "The audio did not finish loading.")
        end
    end)
    return true
end

function Music.Play()
    if not Music.CurrentId then
        if #Music.Playlist > 0 then return Music.PlayIndex(Music.Index or 1) end
        Notifier.Push({ Type = "Info", Title = "Music", Content = "Enter an Audio ID or add a track to the playlist first." })
        return
    end
    if Music.State == "Paused" then return Music.Resume() end
    if Music.State == "Loading" or Music.State == "Playing" then return end
    if Music.State == "Error" or not Sound.IsLoaded then return Music.Load(Music.CurrentId, true) end
    Sound.Looped = Music.Loop
    Sound:Play()
    Music.State = "Playing"
    Music.Fire()
end
function Music.Pause()
    if Music.State == "Playing" then
        Sound:Pause()
        Music.State = "Paused"
        Music.Fire()
    end
end
function Music.Resume()
    if Music.State == "Paused" then
        Sound:Resume()
        Music.State = "Playing"
        Music.Fire()
    end
end
function Music.Stop()
    if Music.State == "Loading" then Music.Token += 1 end
    Sound:Stop()
    Sound.TimePosition = 0
    if Music.CurrentId and Music.State ~= "Error" then Music.State = "Stopped" end
    Music.Fire()
end
function Music.SetVolume(v)
    Music.Volume = clamp(v, 0, 1)
    applyVolume()
    Music.Fire()
end
function Music.SetMuted(m)
    Music.Muted = m and true or false
    applyVolume()
    Music.Fire()
end
function Music.SetLoop(l)
    Music.Loop = l and true or false
    Sound.Looped = Music.Loop
    Music.Fire()
end
function Music.Seek(ratio)
    if (Music.State == "Playing" or Music.State == "Paused") and Sound.TimeLength > 0 then
        Sound.TimePosition = clamp(ratio, 0, 1) * Sound.TimeLength
    end
end

function Music.AddToPlaylist(rawId)
    local id = Music.ParseId(rawId)
    if not id then
        Notifier.Push({ Type = "Warning", Title = "Playlist", Content = "That is not a valid Audio ID." })
        return false
    end
    if Music.FindInPlaylist(id) then
        Notifier.Push({ Type = "Info", Title = "Playlist", Content = "This track is already in the playlist." })
        return false
    end
    local entry = { Id = id, Title = "Audio " .. id, Artist = "", Pending = true }
    table.insert(Music.Playlist, entry)
    if Music.CurrentId == id then
        Music.Index = #Music.Playlist
        entry.Title, entry.Artist, entry.Pending = Music.Title, Music.Artist, false
    end
    Music.Fire()
    if entry.Pending then
        fetchInfo(id, function(info)
            local idx = table.find(Music.Playlist, entry)
            if not idx then return end
            if info and info.AssetTypeId and info.AssetTypeId ~= 3 then
                table.remove(Music.Playlist, idx)
                Notifier.Push({ Type = "Warning", Title = "Playlist", Content = "ID " .. id .. " is not an audio asset and was removed." })
            elseif info then
                entry.Title = tostring(info.Name or entry.Title)
                entry.Artist = (type(info.Creator) == "table" and info.Creator.Name) and tostring(info.Creator.Name) or ""
            end
            entry.Pending = false
            Music.Fire()
        end)
    end
    return true
end

function Music.RemoveFromPlaylist(i)
    if not Music.Playlist[i] then return end
    table.remove(Music.Playlist, i)
    if Music.Index == i then
        Music.Index = nil
    elseif Music.Index and i < Music.Index then
        Music.Index -= 1
    end
    Music.Fire()
end

function Music.ClearPlaylist()
    Music.Playlist = {}
    Music.Index = nil
    Music.Fire()
end

function Music.PlayIndex(i)
    local e = Music.Playlist[i]
    if not e then return end
    Music.Load(e.Id, true)
end

function Music.Next()
    local n = #Music.Playlist
    if n == 0 then
        Notifier.Push({ Type = "Info", Title = "Music", Content = "The playlist is empty." })
        return
    end
    local idx = (Music.Index or 0) + 1
    if idx > n then idx = 1 end
    Music.PlayIndex(idx)
end

function Music.Prev()
    local n = #Music.Playlist
    if n == 0 then
        Notifier.Push({ Type = "Info", Title = "Music", Content = "The playlist is empty." })
        return
    end
    if (Music.State == "Playing" or Music.State == "Paused") and Sound.TimePosition > 3 then
        Sound.TimePosition = 0
        return
    end
    local idx = (Music.Index or 2) - 1
    if idx < 1 then idx = n end
    Music.PlayIndex(idx)
end

Hub.Maid:Give(Sound.Ended:Connect(function()
    if Music.State ~= "Playing" then return end
    if Music.Index and Music.Index < #Music.Playlist then
        Music.PlayIndex(Music.Index + 1)
        return
    end
    Music.State = "Stopped"
    Sound.TimePosition = 0
    Music.Fire()
end))

local Kit = {}

function Kit.Card(tab, height)
    local f = new("Frame", { BackgroundColor3 = "Surface", Size = UDim2.new(1, 0, 0, height), LayoutOrder = tab:_next(), Parent = tab.Container })
    corner(f, 10)
    return f
end

function Kit.Tiles(tab, titles)
    local n = #titles
    local grid = new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 72), LayoutOrder = tab:_next(), Parent = tab.Container })
    new("UIGridLayout", {
        CellSize = UDim2.new(1 / n, -8 * (n - 1) / n, 1, 0), CellPadding = UDim2.fromOffset(8, 0),
        SortOrder = Enum.SortOrder.LayoutOrder, Parent = grid,
    })
    local values, captions = {}, {}
    for i, title in ipairs(titles) do
        local t = new("Frame", { BackgroundColor3 = "Surface", LayoutOrder = i, Parent = grid })
        corner(t, 10)
        captions[i] = txt(t, string.upper(title), 10, "SemiBold", "SubText", { Position = UDim2.fromOffset(14, 12), Size = UDim2.new(1, -28, 0, 14) })
        values[i] = txt(t, "-", 20, "Bold", "Text", { Position = UDim2.fromOffset(14, 30), Size = UDim2.new(1, -28, 0, 28), TextTruncate = Enum.TextTruncate.AtEnd })
    end
    return values, captions
end

function Kit.InfoCard(tab)
    local f = new("Frame", {
        BackgroundColor3 = "Surface", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
        LayoutOrder = tab:_next(), Parent = tab.Container,
    })
    corner(f, 10)
    list(f, 0)
    return { Frame = f, n = 0 }
end

function Kit.InfoRow(card, labelText, copyFn)
    card.n += 1
    local row = new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 38), LayoutOrder = card.n, Parent = card.Frame })
    if card.n > 1 then
        new("Frame", { BackgroundColor3 = "Stroke", BackgroundTransparency = 0.6, Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -28, 0, 1), Parent = row })
    end
    txt(row, labelText, 12, "Medium", "SubText", { Position = UDim2.fromOffset(14, 0), Size = UDim2.new(0.4, -14, 1, 0) })
    local rightPad = copyFn and 48 or 14
    local value = txt(row, "-", 12, "Medium", "Text", {
        AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -rightPad, 0, 0), Size = UDim2.new(0.6, -rightPad, 1, 0),
        TextXAlignment = Enum.TextXAlignment.Right, TextTruncate = Enum.TextTruncate.AtEnd,
    })
    if copyFn then
        local b = new("TextButton", {
            AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), Size = UDim2.fromOffset(26, 26),
            BackgroundColor3 = "SurfaceHover", BackgroundTransparency = 1, Parent = row,
        })
        corner(b, 6)
        local ic = Icons.Create("copy", b, Palette.SubText, 14):Center()
        b.MouseEnter:Connect(function() tween(b, 0.1, { BackgroundTransparency = 0.3 }); ic:SetColor(Palette.Text, true) end)
        b.MouseLeave:Connect(function() tween(b, 0.1, { BackgroundTransparency = 1 }); ic:SetColor(Palette.SubText, true) end)
        Widgets.Press(b)
        b.MouseButton1Click:Connect(function() runCallback(labelText, copyFn) end)
    end
    return value
end

local function getPing()
    local ok, v = pcall(function() return Stats.Network.ServerStatsItem["Data Ping"]:GetValue() end)
    if ok and type(v) == "number" and v > 0 then return v end
    local ok2, p = pcall(function() return LocalPlayer:GetNetworkPing() end)
    if ok2 and type(p) == "number" and p > 0 then return p * 2000 end
    return nil
end

local function pingColor(ms)
    if not ms then return Palette.SubText end
    if ms < 100 then return Palette.Success end
    if ms < 200 then return Palette.Warning end
    return Palette.Error
end

do
    local tab = Win:CreateTab("Home", "home")
    local hero = Kit.Card(tab, 96)
    local av = new("Frame", { BackgroundColor3 = "Secondary", Position = UDim2.fromOffset(16, 16), Size = UDim2.fromOffset(64, 64), Parent = hero })
    corner(av, 32)
    local avIcon = Icons.Create("user", av, Palette.Muted, 32):Center()
    local avImg = new("ImageLabel", { Size = UDim2.fromScale(1, 1), Parent = av })
    corner(avImg, 32)
    Avatar.With(function(img) avImg.Image = img; avIcon.Root.Visible = false end)
    local hour = tonumber(os.date("%H")) or 12
    local greeting = hour < 5 and "Good night" or (hour < 12 and "Good morning" or (hour < 18 and "Good afternoon" or "Good evening"))
    txt(hero, greeting .. ", " .. LocalPlayer.DisplayName, 18, "Bold", "Text", {
        Position = UDim2.fromOffset(96, 17), Size = UDim2.new(1, -240, 0, 24), TextTruncate = Enum.TextTruncate.AtEnd,
    })
    txt(hero, "@" .. LocalPlayer.Name .. "   |   Display name: " .. LocalPlayer.DisplayName, 12, "Regular", "SubText", {
        Position = UDim2.fromOffset(96, 43), Size = UDim2.new(1, -240, 0, 18), TextTruncate = Enum.TextTruncate.AtEnd,
    })
    txt(hero, "User ID " .. LocalPlayer.UserId .. "   |   Account age " .. LocalPlayer.AccountAge .. " days", 12, "Regular", "SubText", {
        Position = UDim2.fromOffset(96, 61), Size = UDim2.new(1, -240, 0, 18), TextTruncate = Enum.TextTruncate.AtEnd,
    })
    local connPill = new("Frame", {
        BackgroundColor3 = "Secondary", AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -16, 0, 16),
        Size = UDim2.fromOffset(0, 24), AutomaticSize = Enum.AutomaticSize.X, Parent = hero,
    })
    corner(connPill, 12)
    pad(connPill, 10, 0, 12, 0)
    list(connPill, 6, Enum.FillDirection.Horizontal, Enum.HorizontalAlignment.Left, Enum.VerticalAlignment.Center)
    local connDot = new("Frame", { BackgroundColor3 = Palette.Success, Size = UDim2.fromOffset(7, 7), LayoutOrder = 1, Parent = connPill })
    corner(connDot, 4)
    local connLabel = txt(connPill, "Connected", 11, "SemiBold", "Text", { AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.fromOffset(0, 16), LayoutOrder = 2 })
    local tiles = Kit.Tiles(tab, { "Players", "Ping", "FPS", "Time in game" })
    tab:CreateSection("Experience")
    local info = Kit.InfoCard(tab)
    local rGame = Kit.InfoRow(info, "Game name")
    local rPlace = Kit.InfoRow(info, "Place ID", function() copyText(game.PlaceId, "Place ID") end)
    local rUniverse = Kit.InfoRow(info, "Universe ID")
    local rJob = Kit.InfoRow(info, "Server Job ID", function()
        if game.JobId == "" then
            Notifier.Push({ Type = "Info", Title = "Job ID", Content = "No Job ID in a local / Studio session." })
        else
            copyText(game.JobId, "Job ID")
        end
    end)
    local rType = Kit.InfoRow(info, "Server type")
    local rUptime = Kit.InfoRow(info, "Server uptime")
    local rConn = Kit.InfoRow(info, "Connection")
    rGame.Text = game.Name
    rPlace.Text = tostring(game.PlaceId)
    rUniverse.Text = tostring(game.GameId)
    rJob.Text = game.JobId ~= "" and game.JobId or "N/A (local session)"
    local okPid, pid = pcall(function() return game.PrivateServerId end)
    if okPid and type(pid) == "string" and pid ~= "" then
        local okOwner, owner = pcall(function() return game.PrivateServerOwnerId end)
        rType.Text = (okOwner and owner and owner ~= 0) and ("VIP server (owner " .. owner .. ")") or "Reserved server"
    else
        rType.Text = "Public server"
    end
    task.spawn(function()
        local ok, pinfo = pcall(MarketplaceService.GetProductInfo, MarketplaceService, game.PlaceId)
        if ok and type(pinfo) == "table" and pinfo.Name and not Hub.Destroyed then rGame.Text = tostring(pinfo.Name) end
    end)
    local function refreshHome()
        local count = #Players:GetPlayers()
        tiles[1].Text = count .. " / " .. Players.MaxPlayers
        local ping = getPing()
        tiles[2].Text = ping and (math.floor(ping + 0.5) .. " ms") or "N/A"
        tiles[2].TextColor3 = pingColor(ping)
        tiles[3].Text = tostring(math.floor(Metrics.FPS + 0.5))
        tiles[3].TextColor3 = Metrics.FPS >= 45 and Palette.Text or (Metrics.FPS >= 25 and Palette.Warning or Palette.Error)
        tiles[4].Text = fmtHMS(time())
        rUptime.Text = fmtHMS(workspace.DistributedGameTime)
        local label, key
        if not ping then
            label, key = "Connected", "Success"
            rConn.Text = "Connected (ping unavailable)"
        elseif ping <= 150 then
            label, key = "Connected", "Success"
            rConn.Text = "Stable"
        elseif ping <= 300 then
            label, key = "Unstable", "Warning"
            rConn.Text = "Unstable (high ping)"
        else
            label, key = "Poor", "Error"
            rConn.Text = "Poor (very high ping)"
        end
        rConn.TextColor3 = Palette[key]
        connLabel.Text = label
        connDot.BackgroundColor3 = Palette[key]
    end
    refreshHome()
    tab.OnShow = refreshHome
    addJob("home", 1, function() if Win.Current == tab then refreshHome() end end)
    Hub.HomeTab = tab
end

do
    local tab = Win:CreateTab("Player", "user")
    tab:CreateSection("Vitals")
    local hc = Kit.Card(tab, 82)
    txt(hc, "HEALTH", 10, "SemiBold", "SubText", { Position = UDim2.fromOffset(16, 14), Size = UDim2.new(0.5, 0, 0, 14) })
    local hpText = txt(hc, "- / -", 20, "Bold", "Text", { Position = UDim2.fromOffset(16, 30), Size = UDim2.new(1, -32, 0, 26) })
    local barTrack = new("Frame", { BackgroundColor3 = "Stroke", Position = UDim2.new(0, 16, 1, -22), Size = UDim2.new(1, -32, 0, 6), Parent = hc })
    corner(barTrack, 3)
    local barFill = new("Frame", { BackgroundColor3 = Palette.Success, Size = UDim2.fromScale(0, 1), Parent = barTrack })
    corner(barFill, 3)
    local tiles, captions = Kit.Tiles(tab, { "WalkSpeed", "Jump power", "Max health", "State" })
    tab:CreateSection("Details")
    local info = Kit.InfoCard(tab)
    local rStatus = Kit.InfoRow(info, "Character status")
    local rJumpMode = Kit.InfoRow(info, "Jump mode")
    local rRig = Kit.InfoRow(info, "Rig type")
    local rUser = Kit.InfoRow(info, "Username", function() copyText(LocalPlayer.Name, "Username") end)
    local rUid = Kit.InfoRow(info, "User ID", function() copyText(LocalPlayer.UserId, "User ID") end)
    rUser.Text = LocalPlayer.Name
    rUid.Text = tostring(LocalPlayer.UserId)
    tab:CreateSection("Tools")
    local toolRow = tab:_row(46)
    local toolList = new("Frame", { BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), Parent = toolRow })
    list(toolList, 8, Enum.FillDirection.Horizontal, Enum.HorizontalAlignment.Left, Enum.VerticalAlignment.Center)
    pad(toolList, 10, 0, 10, 0)
    local refreshBtn = Widgets.Button(toolList, { Text = "Refresh Information", Icon = "loop", Style = "Primary", Size = UDim2.fromOffset(160, 30), LayoutOrder = 1 })
    Widgets.Button(toolList, { Text = "Copy Username", Icon = "copy", Size = UDim2.fromOffset(130, 30), LayoutOrder = 2,
        Callback = function() copyText(LocalPlayer.Name, "Username") end })
    Widgets.Button(toolList, { Text = "Copy User ID", Icon = "copy", Size = UDim2.fromOffset(120, 30), LayoutOrder = 3,
        Callback = function() copyText(LocalPlayer.UserId, "User ID") end })
    local ps = { Humanoid = nil, Status = "Not spawned", Dirty = true }
    local CharMaid = Maid.new()
    Hub.Maid:Give(function() CharMaid:Clean() end)
    local function refresh(force)
        if not force and not (Win.Visible and Win.Current == tab) then
            ps.Dirty = true
            return
        end
        ps.Dirty = false
        local hum = ps.Humanoid
        if hum and hum.Parent then
            local hp, mhp = hum.Health, hum.MaxHealth
            hpText.Text = string.format("%d / %d", math.floor(hp + 0.5), math.floor(mhp + 0.5))
            local ratio = mhp > 0 and clamp(hp / mhp, 0, 1) or 0
            local col = ratio > 0.6 and Palette.Success or (ratio > 0.3 and Palette.Warning or Palette.Error)
            tween(barFill, 0.2, { Size = UDim2.fromScale(ratio, 1), BackgroundColor3 = col })
            local usePower = hum.UseJumpPower
            tiles[1].Text = string.format("%g", round(hum.WalkSpeed, 0.1))
            captions[2].Text = usePower and "JUMP POWER" or "JUMP HEIGHT"
            tiles[2].Text = string.format("%g", round(usePower and hum.JumpPower or hum.JumpHeight, 0.1))
            tiles[3].Text = string.format("%g", round(mhp, 0.1))
            tiles[4].Text = hum:GetState().Name
            rStatus.Text = hp <= 0 and "Dead" or "Alive"
            rStatus.TextColor3 = hp <= 0 and Palette.Error or Palette.Success
            rJumpMode.Text = usePower and "JumpPower" or "JumpHeight"
            rRig.Text = hum.RigType.Name
        else
            hpText.Text = "- / -"
            tween(barFill, 0.2, { Size = UDim2.fromScale(0, 1) })
            for i = 1, 4 do tiles[i].Text = "-" end
            rStatus.Text = ps.Status
            rStatus.TextColor3 = Palette.SubText
            rJumpMode.Text = "-"
            rRig.Text = "-"
        end
    end
    local function bindCharacter(char)
        CharMaid:Clean()
        ps.Humanoid = nil
        ps.Status = char and "Loading" or "Not spawned"
        refresh()
        if not char then return end
        task.spawn(function()
            local hum = char:FindFirstChildOfClass("Humanoid") or char:WaitForChild("Humanoid", 10)
            if Hub.Destroyed or LocalPlayer.Character ~= char then return end
            if not hum then
                ps.Status = "No Humanoid"
                refresh()
                return
            end
            ps.Humanoid = hum
            local function r() refresh() end
            CharMaid:Give(hum.HealthChanged:Connect(r))
            CharMaid:Give(hum.StateChanged:Connect(r))
            CharMaid:Give(hum.Died:Connect(r))
            for _, prop in ipairs({ "MaxHealth", "WalkSpeed", "JumpPower", "JumpHeight", "UseJumpPower" }) do
                CharMaid:Give(hum:GetPropertyChangedSignal(prop):Connect(r))
            end
            refresh()
        end)
    end
    Hub.Maid:Give(LocalPlayer.CharacterAdded:Connect(bindCharacter))
    Hub.Maid:Give(LocalPlayer.CharacterRemoving:Connect(function()
        CharMaid:Clean()
        ps.Humanoid = nil
        ps.Status = "Respawning"
        refresh()
    end))
    refreshBtn:SetCallback(function()
        bindCharacter(LocalPlayer.Character)
        refresh(true)
        Notifier.Push({ Type = "Success", Title = "Player", Content = "Character information refreshed." })
    end)
    tab.OnShow = function() refresh(true) end
    bindCharacter(LocalPlayer.Character)
end

do
    local tab = Win:CreateTab("Music", "music")
    tab:CreateSection("Now playing")
    local card = Kit.Card(tab, 196)
    local X0 = 196
    local art = new("Frame", {
        BackgroundColor3 = Palette.Secondary, Position = UDim2.fromOffset(16, 16), Size = UDim2.fromOffset(164, 164),
        ClipsDescendants = true, Parent = card,
    })
    corner(art, 10)
    new("UIGradient", { Color = ColorSequence.new(WHITE, Color3.fromRGB(150, 150, 160)), Rotation = 45, Parent = art })
    local artIcon = Icons.Create("music", art, Palette.Muted, 64):Center()
    local artImg = new("ImageLabel", { Size = UDim2.fromScale(1, 1), ScaleType = Enum.ScaleType.Crop, Parent = art })
    corner(artImg, 10)
    local titleL = txt(card, "No track loaded", 16, "Bold", "Text", { Position = UDim2.fromOffset(X0, 16), Size = UDim2.new(1, -X0 - 16, 0, 22), TextTruncate = Enum.TextTruncate.AtEnd })
    local artistL = txt(card, "", 12, "Regular", "SubText", { Position = UDim2.fromOffset(X0, 40), Size = UDim2.new(1, -X0 - 16, 0, 16), TextTruncate = Enum.TextTruncate.AtEnd })
    local metaL = txt(card, "", 11, "Medium", "SubText", { Position = UDim2.fromOffset(X0, 60), Size = UDim2.new(1, -X0 - 16, 0, 16), TextTruncate = Enum.TextTruncate.AtEnd })
    local seek = new("TextButton", { BackgroundTransparency = 1, Position = UDim2.fromOffset(X0, 88), Size = UDim2.new(1, -X0 - 16, 0, 18), Parent = card })
    local seekTrack = new("Frame", { AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.fromScale(0, 0.5), Size = UDim2.new(1, 0, 0, 4), BackgroundColor3 = "Stroke", Parent = seek })
    corner(seekTrack, 2)
    local seekFill = new("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = "Accent", Parent = seekTrack })
    corner(seekFill, 2)
    local seekKnob = new("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0, 0.5), Size = UDim2.fromOffset(10, 10), BackgroundColor3 = "Text", Parent = seekTrack })
    corner(seekKnob, 5)
    local loader = Widgets.Loader(seek, { AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.fromScale(0, 0.5), Size = UDim2.new(1, 0, 0, 4) })
    local posL = txt(card, "0:00", 11, "Medium", "SubText", { Position = UDim2.fromOffset(X0, 108), Size = UDim2.fromOffset(50, 14) })
    local lenL = txt(card, "0:00", 11, "Medium", "SubText", {
        AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -16, 0, 108), Size = UDim2.fromOffset(50, 14), TextXAlignment = Enum.TextXAlignment.Right,
    })
    local trRow = new("Frame", { BackgroundTransparency = 1, Position = UDim2.fromOffset(X0, 134), Size = UDim2.new(1, -X0 - 16, 0, 40), Parent = card })
    list(trRow, 6, Enum.FillDirection.Horizontal, Enum.HorizontalAlignment.Left, Enum.VerticalAlignment.Center)
    Widgets.Button(trRow, { Icon = "prev", Size = UDim2.fromOffset(36, 36), LayoutOrder = 1, Callback = Music.Prev })
    local bPlay = Widgets.Button(trRow, {
        Icon = "play", Style = "Primary", Size = UDim2.fromOffset(44, 36), LayoutOrder = 2,
        Callback = function() if Music.State == "Playing" then Music.Pause() else Music.Play() end end,
    })
    Widgets.Button(trRow, { Icon = "next", Size = UDim2.fromOffset(36, 36), LayoutOrder = 3, Callback = Music.Next })
    Widgets.Button(trRow, { Icon = "stop", Size = UDim2.fromOffset(36, 36), LayoutOrder = 4, Callback = Music.Stop })
    local bMute = Widgets.Button(trRow, {
        Icon = "volume", Size = UDim2.fromOffset(36, 36), LayoutOrder = 5, Callback = function() Music.SetMuted(not Music.Muted) end,
    })
    tab:CreateSection("Source")
    local inputRow = tab:_row(56)
    local box = new("TextBox", {
        PlaceholderText = "Audio ID or library link", PlaceholderColor3 = "Muted", BackgroundColor3 = "Secondary",
        Position = UDim2.fromOffset(12, 12), Size = UDim2.new(1, -208, 0, 32), TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = inputRow,
    })
    corner(box, 6)
    pad(box, 10, 0, 10, 0)
    local boxStroke = stroke(box, "Accent", 1, 1)
    box.Focused:Connect(function() tween(boxStroke, 0.12, { Transparency = 0 }) end)
    local function playFromBox()
        if Music.Load(box.Text, true) then box.Text = "" end
    end
    box.FocusLost:Connect(function(enter)
        tween(boxStroke, 0.15, { Transparency = 1 })
        if enter and box.Text ~= "" then playFromBox() end
    end)
    local playIn = Widgets.Button(inputRow, { Text = "Play", Icon = "play", Style = "Primary", Size = UDim2.fromOffset(84, 32), Callback = playFromBox })
    playIn.Instance.AnchorPoint = Vector2.new(1, 0)
    playIn.Instance.Position = UDim2.new(1, -104, 0, 12)
    local addIn = Widgets.Button(inputRow, {
        Text = "Add", Icon = "plus", Size = UDim2.fromOffset(84, 32),
        Callback = function()
            if Music.AddToPlaylist(box.Text) then box.Text = "" end
        end,
    })
    addIn.Instance.AnchorPoint = Vector2.new(1, 0)
    addIn.Instance.Position = UDim2.new(1, -12, 0, 12)
    tab:CreateSection("Controls")
    tab:CreateSlider({
        Name = "Volume", Min = 0, Max = 100, Default = 50, Increment = 1, Suffix = "%", Flag = "music.volume",
        Callback = function(v) Music.SetVolume(v / 100) end,
    })
    tab:CreateToggle({ Name = "Loop current track", Default = false, Flag = "music.loop", Callback = function(v) Music.SetLoop(v) end })
    tab:CreateSection("Playlist")
    tab:CreateButton({
        Name = "Clear playlist", ButtonText = "Clear", Style = "Danger",
        Callback = function()
            Music.ClearPlaylist()
            Notifier.Push({ Type = "Info", Title = "Playlist", Content = "Playlist cleared." })
        end,
    })
    local plHost = new("Frame", {
        BackgroundColor3 = "Surface", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
        LayoutOrder = tab:_next(), Parent = tab.Container,
    })
    corner(plHost, 8)
    pad(plHost, 6, 6, 6, 6)
    list(plHost, 2)
    local plSig = nil
    local function rebuildPlaylist()
        local sig = tostring(Music.Index)
        for _, e in ipairs(Music.Playlist) do sig = sig .. "|" .. e.Id .. e.Title .. e.Artist end
        if sig == plSig then return end
        plSig = sig
        for _, c in ipairs(plHost:GetChildren()) do
            if c:IsA("GuiObject") then c:Destroy() end
        end
        if #Music.Playlist == 0 then
            txt(plHost, "The playlist is empty. Type an Audio ID above and press Add.", 12, "Regular", "SubText", {
                Size = UDim2.new(1, 0, 0, 52), TextXAlignment = Enum.TextXAlignment.Center, TextWrapped = true,
            })
            return
        end
        for i, e in ipairs(Music.Playlist) do
            local cur = (i == Music.Index)
            local row = new("TextButton", {
                BackgroundColor3 = "SurfaceHover", BackgroundTransparency = cur and 0.35 or 1,
                Size = UDim2.new(1, 0, 0, 44), LayoutOrder = i, Parent = plHost,
            })
            corner(row, 7)
            txt(row, tostring(i), 12, "SemiBold", cur and "Accent" or "Muted", { Position = UDim2.fromOffset(12, 0), Size = UDim2.fromOffset(22, 44) })
            txt(row, e.Title, 13, "Medium", cur and "Accent" or "Text", {
                Position = UDim2.fromOffset(40, 5), Size = UDim2.new(1, -90, 0, 18), TextTruncate = Enum.TextTruncate.AtEnd,
            })
            txt(row, ((e.Artist ~= "") and e.Artist or "Unknown artist") .. "   |   ID " .. e.Id, 11, "Regular", "SubText", {
                Position = UDim2.fromOffset(40, 23), Size = UDim2.new(1, -90, 0, 15), TextTruncate = Enum.TextTruncate.AtEnd,
            })
            local del = new("TextButton", {
                AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -8, 0.5, 0), Size = UDim2.fromOffset(28, 28),
                BackgroundColor3 = "Error", BackgroundTransparency = 1, Parent = row,
            })
            corner(del, 6)
            local delIcon = Icons.Create("trash", del, Palette.Muted, 14):Center()
            del.MouseEnter:Connect(function() tween(del, 0.1, { BackgroundTransparency = 0.8 }); delIcon:SetColor(Palette.Error, true) end)
            del.MouseLeave:Connect(function() tween(del, 0.1, { BackgroundTransparency = 1 }); delIcon:SetColor(Palette.Muted, true) end)
            del.MouseButton1Click:Connect(function() Music.RemoveFromPlaylist(i) end)
            row.MouseEnter:Connect(function() if i ~= Music.Index then tween(row, 0.1, { BackgroundTransparency = 0.6 }) end end)
            row.MouseLeave:Connect(function() if i ~= Music.Index then tween(row, 0.1, { BackgroundTransparency = 1 }) end end)
            row.MouseButton1Click:Connect(function() Music.PlayIndex(i) end)
        end
    end
    local artKey = nil
    local function render()
        local P = Palette
        titleL.Text = Music.Title
        artistL.Text = (Music.Artist ~= "") and Music.Artist or (Music.CurrentId and "Unknown artist" or "")
        local stateText = ({ Stopped = "Stopped", Loading = "Loading...", Playing = "Playing", Paused = "Paused", Error = "Error" })[Music.State]
        if Music.State == "Error" then
            metaL.Text = Music.ErrorText or "Playback failed"
            metaL.TextColor3 = P.Error
        else
            metaL.Text = Music.CurrentId and ("Audio ID " .. Music.CurrentId .. "   |   " .. stateText) or "Enter an Audio ID below to start"
            metaL.TextColor3 = P.SubText
        end
        if Music.State == "Loading" then loader:Start() else loader:Stop() end
        bPlay:SetIcon(Music.State == "Playing" and "pause" or "play")
        bMute:SetIcon((Music.Muted or Music.Volume == 0) and "mute" or "volume")
        if artKey ~= Music.CurrentId then
            artKey = Music.CurrentId
            if artKey then
                art.BackgroundColor3 = Color3.fromHSV((tonumber(artKey) % 360) / 360, 0.38, 0.34)
                artImg.Image = "rbxthumb://type=Asset&id=" .. artKey .. "&w=150&h=150"
                artIcon:SetColor(P.SubText, false)
            else
                art.BackgroundColor3 = P.Secondary
                artImg.Image = ""
                artIcon:SetColor(P.Muted, false)
            end
        end
        rebuildPlaylist()
    end
    Music.OnChange(render)
    Theme.Watch(card, function() artKey = false; render() end)
    render()
    bindDrag(seek, function(r)
        Music.Seek(r)
        seekFill.Size = UDim2.fromScale(r, 1)
        seekKnob.Position = UDim2.fromScale(r, 0.5)
    end)
    addJob("music.progress", 0.1, function()
        if Win.Current ~= tab then return end
        local len, pos = Sound.TimeLength, Sound.TimePosition
        local active = (Music.State == "Playing" or Music.State == "Paused") and len > 0
        local r = active and clamp(pos / len, 0, 1) or 0
        tween(seekFill, 0.1, { Size = UDim2.fromScale(r, 1) }, Enum.EasingStyle.Linear)
        tween(seekKnob, 0.1, { Position = UDim2.fromScale(r, 0.5) }, Enum.EasingStyle.Linear)
        posL.Text = active and fmtMS(pos) or "0:00"
        lenL.Text = active and fmtMS(len) or "0:00"
    end)
end

local RelaxApi = {}
do
    local tab = Win:CreateTab("Relax", "relax")
    local AmbientThemes = {
        ["Midnight Sky"] = { glow = hex("14233B"), tint = hex("6FB3FF") },
        Forest = { glow = hex("14301F"), tint = hex("6FD39A") },
        Ember = { glow = hex("33231A"), tint = hex("F0B070") },
        Mist = { glow = hex("1F262E"), tint = hex("B8C6D6") },
    }
    local AmbientOrder = { "Midnight Sky", "Forest", "Ember", "Mist" }
    local Ambient = { Name = "Midnight Sky", Enabled = true, Running = false, Particles = {} }
    local afkMinutes = 5
    local lastInput = os.clock()
    local afkTotal = 0
    local hero = new("Frame", {
        BackgroundColor3 = AmbientThemes["Midnight Sky"].glow, Size = UDim2.new(1, 0, 0, 176),
        ClipsDescendants = true, LayoutOrder = tab:_next(), Parent = tab.Container,
    })
    corner(hero, 12)
    new("UIGradient", { Color = ColorSequence.new(WHITE, Color3.fromRGB(150, 150, 165)), Rotation = 125, Parent = hero })
    local fx = new("Frame", { BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), Parent = hero })
    for i = 1, 9 do
        local sz = math.random(3, 8)
        local p = new("Frame", {
            BackgroundColor3 = AmbientThemes["Midnight Sky"].tint, BackgroundTransparency = 0.8,
            AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(sz, sz), Position = UDim2.fromScale(math.random(), 1.1),
            Visible = false, Parent = fx,
        })
        corner(p, sz)
        Ambient.Particles[i] = { Frame = p }
    end
    local layout = {}
    local function element(inst, normal, relaxed)
        layout[#layout + 1] = { inst, normal, relaxed }
        return inst
    end
    local function column(xScale, caption, initial, subText)
        local c = txt(hero, caption, 10, "SemiBold", "SubText", { Position = UDim2.new(xScale, 24, 0, 22), Size = UDim2.new(0.5, -24, 0, 14) })
        element(c, { Position = UDim2.new(xScale, 24, 0, 22) }, { Position = UDim2.new(xScale, 24, 0, 34) })
        local t = txt(hero, initial, 34, "Bold", "Text", { Position = UDim2.new(xScale, 24, 0, 40), Size = UDim2.new(0.5, -24, 0, 44) })
        element(t, { Position = UDim2.new(xScale, 24, 0, 40), TextSize = 34, Size = UDim2.new(0.5, -24, 0, 44) },
            { Position = UDim2.new(xScale, 24, 0, 58), TextSize = 46, Size = UDim2.new(0.5, -24, 0, 60) })
        local s = txt(hero, subText, 12, "Regular", "SubText", { Position = UDim2.new(xScale, 24, 0, 88), Size = UDim2.new(0.5, -30, 0, 16), TextTruncate = Enum.TextTruncate.AtEnd })
        element(s, { Position = UDim2.new(xScale, 24, 0, 88) }, { Position = UDim2.new(xScale, 24, 0, 128) })
        return t, s
    end
    local sessionTime, sessionSub = column(0, "SESSION TIME", "00:00:00", "Since this script started")
    local afkTime, afkSub = column(0.5, "AFK TIMER", "00:00:00", "Active")
    local exitBtn = Widgets.Button(hero, { Text = "Exit Relax Mode", Icon = "close", IconSize = 12, Size = UDim2.fromOffset(150, 28) })
    exitBtn.Instance.AnchorPoint = Vector2.new(1, 0)
    exitBtn.Instance.Position = UDim2.new(1, -14, 0, 12)
    exitBtn.Instance.Visible = false
    local mc = Kit.Card(tab, 64)
    local mTitle = txt(mc, "No track loaded", 13, "SemiBold", "Text", { Position = UDim2.fromOffset(16, 13), Size = UDim2.new(1, -190, 0, 18), TextTruncate = Enum.TextTruncate.AtEnd })
    local mSub = txt(mc, "Music shortcut", 11, "Regular", "SubText", { Position = UDim2.fromOffset(16, 33), Size = UDim2.new(1, -190, 0, 16), TextTruncate = Enum.TextTruncate.AtEnd })
    local mBtns = new("Frame", { BackgroundTransparency = 1, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -12, 0.5, 0), Size = UDim2.fromOffset(150, 32), Parent = mc })
    list(mBtns, 6, Enum.FillDirection.Horizontal, Enum.HorizontalAlignment.Right, Enum.VerticalAlignment.Center)
    Widgets.Button(mBtns, { Icon = "prev", Size = UDim2.fromOffset(32, 32), LayoutOrder = 1, Callback = Music.Prev })
    local mPlay = Widgets.Button(mBtns, {
        Icon = "play", Style = "Primary", Size = UDim2.fromOffset(40, 32), LayoutOrder = 2,
        Callback = function() if Music.State == "Playing" then Music.Pause() else Music.Play() end end,
    })
    Widgets.Button(mBtns, { Icon = "next", Size = UDim2.fromOffset(32, 32), LayoutOrder = 3, Callback = Music.Next })
    Music.OnChange(function()
        mTitle.Text = Music.Title
        local st = ({ Stopped = "Stopped", Loading = "Loading...", Playing = "Playing", Paused = "Paused", Error = "Error" })[Music.State]
        mSub.Text = Music.CurrentId and (st .. ((Music.Artist ~= "") and ("   |   " .. Music.Artist) or "")) or "Open the Music tab to pick a track"
        mPlay:SetIcon(Music.State == "Playing" and "pause" or "play")
    end)
    local function launch(pp)
        if not Ambient.Running or Hub.Destroyed then return end
        local x = math.random()
        pp.Frame.Position = UDim2.fromScale(x, 1.08)
        pp.Frame.Visible = true
        local tw = TweenService:Create(pp.Frame, TweenInfo.new(8 + math.random() * 8, Enum.EasingStyle.Linear), {
            Position = UDim2.fromScale(clamp(x + (math.random() - 0.5) * 0.25, 0, 1), -0.1),
        })
        pp.Tween = tw
        tw.Completed:Connect(function(st)
            if st == Enum.PlaybackState.Completed then launch(pp) end
        end)
        tw:Play()
    end
    local function checkAmbient()
        local should = Ambient.Enabled and State.Animations and not State.Reduced and not State.Lite and Win.Visible and Win.Current == tab
        if should and not Ambient.Running then
            Ambient.Running = true
            for i, pp in ipairs(Ambient.Particles) do
                task.delay(i * 0.5, function() launch(pp) end)
            end
        elseif not should and Ambient.Running then
            Ambient.Running = false
            for _, pp in ipairs(Ambient.Particles) do
                if pp.Tween then pp.Tween:Cancel() end
                pp.Frame.Visible = false
            end
        end
    end
    local function setAmbient(name)
        local a = AmbientThemes[name]
        if not a then return end
        Ambient.Name = name
        tween(hero, 0.4, { BackgroundColor3 = a.glow })
        for _, pp in ipairs(Ambient.Particles) do tween(pp.Frame, 0.4, { BackgroundColor3 = a.tint }) end
    end
    local function applyLayout(relax, animate)
        for _, l in ipairs(layout) do
            setProps(l[1], animate and 0.3 or 0, relax and l[3] or l[2])
        end
        setProps(hero, animate and 0.3 or 0, { Size = UDim2.new(1, 0, 0, relax and 250 or 176) })
    end
    local controls = tab:CreateGroup()
    local relaxToggle
    local function setRelax(on)
        on = on and true or false
        if on then Win.SelectTab(tab) end
        Win.Relax = on
        for _, t in ipairs(Win.Tabs) do
            if t ~= tab then t:SetDisabled(on) end
        end
        Win.UpdateChrome(true)
        controls:SetVisible(not on)
        exitBtn.Instance.Visible = on
        applyLayout(on, true)
        Hub.LastStatus = nil
        Notifier.Push({
            Type = "Info", Title = on and "Relax Mode on" or "Relax Mode off", NoToast = false,
            Content = on and "Minimal interface enabled. Use Exit Relax Mode to go back." or "Full interface restored.",
        })
    end
    exitBtn:SetCallback(function() if relaxToggle then relaxToggle:Set(false) end end)
    controls:CreateSection("Relax")
    relaxToggle = controls:CreateToggle({ Name = "Relax Mode", Default = false, Callback = setRelax })
    controls:CreateDropdown({ Name = "Ambient Theme", Options = AmbientOrder, Default = "Midnight Sky", Flag = "relax.ambient", Callback = setAmbient })
    controls:CreateToggle({
        Name = "Ambient Effects", Default = true, Flag = "relax.effects",
        Callback = function(v) Ambient.Enabled = v; checkAmbient() end,
    })
    controls:CreateSection("AFK display")
    controls:CreateSlider({
        Name = "AFK threshold", Min = 1, Max = 30, Default = 5, Increment = 1, Suffix = " min", Flag = "relax.afk",
        Callback = function(v) afkMinutes = v end,
    })
    controls:CreateButton({
        Name = "Reset AFK counters", ButtonText = "Reset",
        Callback = function()
            lastInput = os.clock()
            afkTotal = 0
        end,
    })
    controls:CreateParagraph({
        Title = "About AFK mode",
        Content = "The AFK timer only measures how long you have not touched the keyboard, mouse or screen. It never simulates input and does not interfere with Roblox's own AFK rules.",
    })
    Hub.Maid:Give(UserInputService.InputBegan:Connect(function() lastInput = os.clock() end))
    Hub.Maid:Give(UserInputService.InputChanged:Connect(function(i)
        if i.UserInputType ~= Enum.UserInputType.None then lastInput = os.clock() end
    end))
    addJob("relax", 0.5, function(dt)
        local idle = os.clock() - lastInput
        local isAfk = idle >= afkMinutes * 60
        if isAfk then afkTotal += dt end
        local status, key
        if Win.Relax then
            status, key = "Relax mode", "Accent"
        elseif isAfk then
            status, key = "AFK", "Warning"
        else
            status, key = "Active", "Success"
        end
        if Hub.LastStatus ~= status then
            Hub.LastStatus = status
            Win.SetStatus(status, key)
        end
        if Win.Visible and Win.Current == tab then
            sessionTime.Text = fmtHMS(os.clock() - Hub.StartClock)
            afkTime.Text = fmtHMS(idle)
            afkSub.Text = (isAfk and "AFK" or "Active") .. "   |   total AFK " .. fmtHMS(afkTotal)
            afkSub.TextColor3 = isAfk and Palette.Warning or Palette.SubText
        end
    end, false)
    addJob("relax.ambient", 1, checkAmbient, false)
    tab.OnShow = checkAmbient
    tab.OnHide = checkAmbient
    RelaxApi.Check = checkAmbient
end

local Lighting = game:GetService("Lighting")
local TeleportService = game:GetService("TeleportService")
local TextService = game:GetService("TextService")

local Vis = {
    Mod = { light = {}, atm = {}, sky = {}, cc = {}, fx = {} },
    Syncs = {},
    Snap = { light = {}, water = {} },
}

local function visual(comp)
    comp.Visual = true
    return comp
end

function Config.AddExt(name, ext)
    ext.Name = name
    table.insert(Config.Ext, ext)
end
Config.AutoSave = true
function Config.Touch()
    if Hub.Loading or Hub.Destroyed or not Config.AutoSave or not Caps.FileIO then return end
    debounce("autosave", 1.2, function() Config.Save(true) end)
end

function Vis.Note(title, content, ty)
    Notifier.Push({ Type = ty or "Info", Title = title, Content = content })
end
function Vis.Trim(v) return (tostring(v):match("^%s*(.-)%s*$")) end
function Vis.NID(v)
    local t = tostring(v)
    return t:match("^%s*(%d+)%s*$") or t:match("rbxassetid://(%d+)") or t:match("[?&]id=(%d+)")
        or t:match("/library/(%d+)") or t:match("/asset/(%d+)") or t:match("/catalog/(%d+)")
end
function Vis.Hex(v)
    local h = tostring(v):gsub("[#%s]", "")
    if #h ~= 6 or not h:match("^%x+$") then return nil end
    return Color3.fromHex(h)
end
function Vis.ToHex(c) return "#" .. c:ToHex():upper() end
function Vis.RP(o, p, d)
    if o then
        local ok, v = pcall(function() return o[p] end)
        if ok and v ~= nil then return v end
    end
    return d
end
function Vis.AddSync(fn) table.insert(Vis.Syncs, fn) end
function Vis.Sync()
    for _, fn in ipairs(Vis.Syncs) do
        local ok, err = pcall(fn)
        if not ok then warn("[RELAX] sync: " .. tostring(err)) end
    end
end
function Vis.Overlay(name, order)
    local g = Instance.new("ScreenGui")
    g.Name = "RELAX_" .. name
    g.ResetOnSpawn = false
    g.IgnoreGuiInset = true
    g.DisplayOrder = order
    g.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    g.Parent = Gui.Parent
    Hub.Maid:Give(g)
    return g
end
function Vis.EnsureDir(path)
    if not (Caps.IsFolder and Caps.MakeFolder) then return false end
    local cur = ""
    for part in path:gmatch("[^/]+") do
        cur = (cur == "") and part or (cur .. "/" .. part)
        local ok, exists = pcall(Caps.IsFolder, cur)
        if ok and not exists then pcall(Caps.MakeFolder, cur) end
    end
    return true
end

for _, p in ipairs({ "Brightness", "ClockTime", "Ambient", "OutdoorAmbient", "ColorShift_Top", "ColorShift_Bottom", "FogColor", "FogStart", "FogEnd", "ExposureCompensation", "GlobalShadows", "EnvironmentDiffuseScale", "EnvironmentSpecularScale" }) do
    local ok, v = pcall(function() return Lighting[p] end)
    if ok then Vis.Snap.light[p] = v end
end
Vis.Terrain = workspace:FindFirstChildOfClass("Terrain")
if Vis.Terrain then
    for _, p in ipairs({ "WaterWaveSize", "WaterWaveSpeed", "WaterReflectance" }) do
        pcall(function() Vis.Snap.water[p] = Vis.Terrain[p] end)
    end
end
pcall(function() Vis.Snap.quality = settings().Rendering.QualityLevel end)
for _, o in ipairs(Lighting:GetChildren()) do
    if o:IsA("Sky") and not Vis.Snap.sky then Vis.Snap.sky = o end
    if o:IsA("Atmosphere") and not Vis.Snap.atm then Vis.Snap.atm = o end
end

local function actionRow(host, label, buttons, height)
    local total = 10
    for _, b in ipairs(buttons) do total += (b.w or 64) + 6 end
    local row = host:_row(height or 42)
    txt(row, label, 13, "Medium", "Text", {
        Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -(total + 20), 1, 0), TextTruncate = Enum.TextTruncate.AtEnd,
    })
    local holder = new("Frame", {
        BackgroundTransparency = 1, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0),
        Size = UDim2.fromOffset(total, 28), Parent = row,
    })
    list(holder, 6, Enum.FillDirection.Horizontal, Enum.HorizontalAlignment.Right, Enum.VerticalAlignment.Center)
    for i, b in ipairs(buttons) do
        Widgets.Button(holder, { Text = b.t, Style = b.s or "Soft", Size = UDim2.fromOffset(b.w or 64, 28), LayoutOrder = i, Callback = b.f })
    end
    Widgets.RowHover(row, row)
    return row
end

local function noteRow(host, text)
    local row = host:_row(36)
    txt(row, text, 12, "Regular", "SubText", {
        Position = UDim2.fromOffset(14, 0), Size = UDim2.new(1, -28, 1, 0), TextWrapped = true, TextTruncate = Enum.TextTruncate.AtEnd,
    })
    return row
end

local function clearGroup(g)
    for _, c in ipairs(g.Container:GetChildren()) do
        if c:IsA("GuiObject") then c:Destroy() end
    end
    g._order = 0
end

function Win.Confirm(title, text, yesText, onYes)
    if Win.Dialog then pcall(function() Win.Dialog:Destroy() end) end
    local overlay = new("TextButton", {
        Name = "Dialog", BackgroundColor3 = BLACK, BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1),
        ZIndex = 50, Parent = Win.Main,
    })
    Win.Dialog = overlay
    tween(overlay, 0.2, { BackgroundTransparency = 0.45 })
    local card = new("Frame", {
        BackgroundColor3 = "Surface", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(380, 150), Active = true, Parent = overlay,
    })
    corner(card, 10)
    stroke(card, "Stroke", 1, 0.3)
    txt(card, title, 14, "Bold", "Text", { Position = UDim2.fromOffset(16, 14), Size = UDim2.new(1, -32, 0, 20) })
    txt(card, text, 12, "Regular", "SubText", {
        Position = UDim2.fromOffset(16, 40), Size = UDim2.new(1, -32, 0, 44), TextWrapped = true, TextYAlignment = Enum.TextYAlignment.Top,
    })
    local function close()
        if Win.Dialog == overlay then Win.Dialog = nil end
        tween(overlay, 0.15, { BackgroundTransparency = 1 })
        task.delay(State.Animations and 0.16 or 0, function()
            if overlay.Parent then overlay:Destroy() end
        end)
    end
    local no = Widgets.Button(card, { Text = "Cancel", Size = UDim2.fromOffset(90, 30), Callback = close })
    no.Instance.AnchorPoint = Vector2.new(1, 1)
    no.Instance.Position = UDim2.new(1, -114, 1, -14)
    local yes = Widgets.Button(card, {
        Text = yesText or "Confirm", Style = "Danger", Size = UDim2.fromOffset(90, 30),
        Callback = function()
            close()
            if onYes then runCallback("Confirm", onYes) end
        end,
    })
    yes.Instance.AnchorPoint = Vector2.new(1, 1)
    yes.Instance.Position = UDim2.new(1, -16, 1, -14)
end

function Win.OpenSearch()
    if Win.Relax then
        Notifier.Push({ Type = "Info", Title = "Relax Mode", Content = "Exit Relax Mode to search settings." })
        return
    end
    if not Win.Visible then Win.Show() end
    if Win.Dialog then pcall(function() Win.Dialog:Destroy() end) end
    local overlay = new("TextButton", {
        Name = "Dialog", BackgroundColor3 = BLACK, BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1),
        ZIndex = 50, Parent = Win.Main,
    })
    Win.Dialog = overlay
    tween(overlay, 0.2, { BackgroundTransparency = 0.45 })
    local function close()
        if Win.Dialog == overlay then Win.Dialog = nil end
        tween(overlay, 0.15, { BackgroundTransparency = 1 })
        task.delay(State.Animations and 0.16 or 0, function()
            if overlay.Parent then overlay:Destroy() end
        end)
    end
    overlay.MouseButton1Click:Connect(close)
    local card = new("Frame", {
        BackgroundColor3 = "Surface", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(440, 340), Active = true, Parent = overlay,
    })
    corner(card, 10)
    stroke(card, "Stroke", 1, 0.3)
    local box = new("TextBox", {
        PlaceholderText = "Search settings...", PlaceholderColor3 = "Muted", BackgroundColor3 = "Secondary",
        Position = UDim2.fromOffset(12, 12), Size = UDim2.new(1, -24, 0, 32), TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = card,
    })
    corner(box, 7)
    pad(box, 10, 0, 10, 0)
    local scroll = new("ScrollingFrame", {
        Position = UDim2.fromOffset(12, 54), Size = UDim2.new(1, -24, 1, -66), CanvasSize = UDim2.new(),
        AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollBarThickness = 2, ScrollBarImageColor3 = "Stroke", Parent = card,
    })
    list(scroll, 3)
    local first = nil
    local function go(e)
        close()
        task.spawn(function()
            if Hub.Destroyed or Win.Relax then return end
            Win.SelectTab(e.Tab)
            if e.Sub then e.Tab:SelectSubtab(e.Sub.Name) end
            RunService.Heartbeat:Wait()
            RunService.Heartbeat:Wait()
            local inst, sc = e.Instance, e.Tab.Container
            if inst and inst.Parent and sc.Parent then
                local y = (inst.AbsolutePosition.Y - sc.AbsolutePosition.Y) / math.max(Win.Scale(), 0.01) + sc.CanvasPosition.Y - 12
                sc.CanvasPosition = Vector2.new(0, math.max(0, y))
                local st = stroke(inst, "Accent", 1.5, 0)
                tween(st, 0.9, { Transparency = 1 })
                task.delay(1, function() st:Destroy() end)
            end
        end)
    end
    local function fill()
        for _, c in ipairs(scroll:GetChildren()) do
            if c:IsA("GuiObject") then c:Destroy() end
        end
        first = nil
        local q = Vis.Trim(box.Text):lower()
        local n = 0
        for _, e in ipairs(Win.Search) do
            local tabName = e.Tab and e.Tab.Name or ""
            local subName = e.Sub and e.Sub.Name or ""
            if e.Tab and (q == "" or (e.Name .. " " .. tabName .. " " .. subName):lower():find(q, 1, true)) then
                n += 1
                if n > 40 then break end
                first = first or e
                local b = new("TextButton", {
                    BackgroundColor3 = "SurfaceHover", BackgroundTransparency = 1, Size = UDim2.new(1, -4, 0, 32),
                    LayoutOrder = n, Parent = scroll,
                })
                corner(b, 6)
                txt(b, e.Name, 12, "Medium", "Text", {
                    Position = UDim2.fromOffset(10, 0), Size = UDim2.new(1, -160, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd,
                })
                txt(b, e.Sub and (tabName .. "  >  " .. subName) or tabName, 11, "Regular", "SubText", {
                    AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -10, 0, 0), Size = UDim2.fromOffset(140, 32),
                    TextXAlignment = Enum.TextXAlignment.Right, TextTruncate = Enum.TextTruncate.AtEnd,
                })
                b.MouseEnter:Connect(function() tween(b, 0.1, { BackgroundTransparency = 0.4 }) end)
                b.MouseLeave:Connect(function() tween(b, 0.1, { BackgroundTransparency = 1 }) end)
                b.MouseButton1Click:Connect(function() go(e) end)
            end
        end
        if n == 0 then
            txt(scroll, "No match", 12, "Regular", "SubText", { Size = UDim2.new(1, -4, 0, 32) })
        end
    end
    fill()
    box:GetPropertyChangedSignal("Text"):Connect(function() debounce("search", 0.08, fill) end)
    box.FocusLost:Connect(function(enter)
        if enter and first then go(first) end
    end)
    task.defer(function()
        if box.Parent then pcall(function() box:CaptureFocus() end) end
    end)
end

do
    local Gfx = {
        Flags = { shd = false, ptc = false, tex = false, pst = false, mat = false, wtr = false, low = false },
        Orig = setmetatable({}, { __mode = "k" }),
        Dirty = {},
        Queue = {}, QHead = 1, QTail = 0, ScanTok = 0,
        RTok = { e = 0, p = 0, d = 0, m = 0 },
        FlagOf = { e = "ptc", p = "pst", d = "tex", m = "mat" },
        KindOf = { ptc = "e", pst = "p", tex = "d", mat = "m" },
    }
    Vis.Gfx = Gfx
    function Gfx.Kind(o)
        if not o or not o.Parent then return nil end
        if o:IsA("ParticleEmitter") or o:IsA("Trail") or o:IsA("Beam") then return "e" end
        if o:IsA("PostEffect") then
            if o.Name:sub(1, 5) == "Relax" then return nil end
            return "p"
        end
        if o:IsA("Decal") then
            if o.Name:lower() == "face" then return nil end
            return "d"
        end
        if Gfx.Flags.mat and o:IsA("BasePart") and not o:IsA("Terrain") then return "m" end
        return nil
    end
    function Gfx.Capture(o, k)
        local e = Gfx.Orig[o]
        if e then return e end
        local d
        if k == "e" or k == "p" then
            d = { k = k, en = o.Enabled }
        elseif k == "d" then
            d = { k = k, t = o.Transparency }
        elseif k == "m" then
            d = { k = k, m = o.Material, r = o.Reflectance }
        end
        Gfx.Orig[o] = d
        return d
    end
    function Gfx.ApplyD(o, d)
        local f = Gfx.Flags
        if d.k == "e" then
            o.Enabled = d.en and not f.ptc
        elseif d.k == "p" then
            o.Enabled = d.en and not f.pst
        elseif d.k == "d" then
            o.Transparency = f.tex and 1 or d.t
        elseif d.k == "m" then
            if f.mat then
                o.Material = Enum.Material.SmoothPlastic
                o.Reflectance = 0
            else
                o.Material = d.m
                o.Reflectance = d.r
            end
        end
    end
    function Gfx.Scan()
        Gfx.ScanTok += 1
        local tok = Gfx.ScanTok
        task.delay(0.05, function()
            if Hub.Destroyed or tok ~= Gfx.ScanTok then return end
            local f = Gfx.Flags
            if not (f.ptc or f.pst or f.tex or f.mat) then return end
            local t = os.clock()
            for _, root in ipairs({ workspace, Lighting }) do
                for _, o in ipairs(root:GetDescendants()) do
                    if Hub.Destroyed or tok ~= Gfx.ScanTok then return end
                    local k = Gfx.Kind(o)
                    if k and f[Gfx.FlagOf[k]] then
                        pcall(function()
                            local d = Gfx.Capture(o, k)
                            if d then Gfx.ApplyD(o, d) end
                        end)
                    end
                    if os.clock() - t > 0.002 then
                        task.wait()
                        t = os.clock()
                    end
                end
            end
        end)
    end
    function Gfx.Restore(k)
        Gfx.RTok[k] += 1
        local tok = Gfx.RTok[k]
        local items = {}
        for o, d in pairs(Gfx.Orig) do
            if type(d) == "table" and d.k == k then items[#items + 1] = { o, d } end
        end
        if #items == 0 then return end
        local function step(i)
            local o, d = items[i][1], items[i][2]
            if o.Parent then pcall(Gfx.ApplyD, o, d) end
            if Gfx.Orig[o] == d then Gfx.Orig[o] = nil end
        end
        if Hub.Destroyed then
            for i = 1, #items do step(i) end
            return
        end
        task.spawn(function()
            local t = os.clock()
            for i = 1, #items do
                if Hub.Destroyed or Gfx.RTok[k] ~= tok then return end
                step(i)
                if os.clock() - t > 0.002 then
                    task.wait()
                    t = os.clock()
                end
            end
        end)
    end
    function Gfx.SetKind(k)
        if Gfx.Flags[Gfx.FlagOf[k]] then
            Gfx.RTok[k] += 1
            Gfx.Scan()
        else
            Gfx.Restore(k)
        end
    end
    function Gfx.Enq(o)
        Gfx.QTail += 1
        Gfx.Queue[Gfx.QTail] = o
    end
    function Gfx.Pump()
        if Gfx.QHead > Gfx.QTail then
            if Gfx.QTail > 0 then Gfx.QHead, Gfx.QTail = 1, 0 end
            return
        end
        local t = os.clock()
        while Gfx.QHead <= Gfx.QTail do
            local o = Gfx.Queue[Gfx.QHead]
            Gfx.Queue[Gfx.QHead] = nil
            Gfx.QHead += 1
            if o and o.Parent then Vis.Handle(o) end
            if os.clock() - t > 0.0015 then break end
        end
    end
    function Gfx.Handle(o)
        local k = Gfx.Kind(o)
        if k and Gfx.Flags[Gfx.FlagOf[k]] then
            pcall(function()
                local d = Gfx.Capture(o, k)
                if d then Gfx.ApplyD(o, d) end
            end)
        end
    end
    function Gfx.Shadows()
        local b = Vis.Snap.light.GlobalShadows
        if b == nil then b = true end
        pcall(function() Lighting.GlobalShadows = b and not Gfx.Flags.shd end)
    end
    function Gfx.Water()
        local ter = Vis.Terrain
        if not ter then return end
        pcall(function()
            if Gfx.Flags.wtr then
                ter.WaterWaveSize = 0
                ter.WaterWaveSpeed = 0
                ter.WaterReflectance = 0
            else
                for p, v in pairs(Vis.Snap.water) do ter[p] = v end
            end
        end)
    end
    function Gfx.Quality()
        pcall(function()
            local r = settings().Rendering
            if Gfx.Flags.low then
                r.QualityLevel = Enum.QualityLevel.Level01
            elseif Vis.Snap.quality then
                r.QualityLevel = Vis.Snap.quality
            end
        end)
    end
    function Gfx.Set(flag, v)
        Gfx.Flags[flag] = v
        Gfx.Dirty[flag] = true
        if flag == "shd" then
            Gfx.Shadows()
        elseif flag == "wtr" then
            Gfx.Water()
        elseif flag == "low" then
            Gfx.Quality()
        else
            Gfx.SetKind(Gfx.KindOf[flag])
        end
    end
    function Gfx.RestoreAll()
        for flag in pairs(Gfx.Flags) do Gfx.Flags[flag] = false end
        for _, k in ipairs({ "e", "p", "d", "m" }) do Gfx.Restore(k) end
        if Gfx.Dirty.shd then Gfx.Shadows() end
        if Gfx.Dirty.wtr then Gfx.Water() end
        if Gfx.Dirty.low then Gfx.Quality() end
        table.clear(Gfx.Dirty)
        if Vis.GfxSync then Vis.GfxSync() end
    end
    Hub.Maid:Give(function() Gfx.RestoreAll() end)
end

do
    local Gfx = Vis.Gfx
    local tab = Win:CreateTab("Performance", "gauge")
    local T = {}
    local Meters = {}
    local mg = Vis.Overlay("Meters", 60)
    local function meter(key, y)
        local l = new("TextLabel", {
            BackgroundColor3 = "Surface", BackgroundTransparency = 0.1, Text = "", TextSize = 12, Weight = "SemiBold",
            TextColor3 = Palette.Success, TextXAlignment = Enum.TextXAlignment.Center, Size = UDim2.fromOffset(112, 28),
            Position = UDim2.new(1, -128, 0, y), Visible = false, Active = true, Parent = mg,
        })
        corner(l, 8)
        l.InputBegan:Connect(function(input)
            if not isPress(input) then return end
            local start = Vector2.new(input.Position.X, input.Position.Y)
            local p0 = l.AbsolutePosition
            beginDrag(input, function(pos)
                local d = pos - start
                local vp = viewport()
                l.Position = UDim2.fromOffset(clamp(p0.X + d.X, 0, vp.X - 112), clamp(p0.Y + d.Y, 0, vp.Y - 28))
            end)
        end)
        Meters[key] = { Label = l, Home = l.Position }
    end
    meter("fps", 12)
    meter("ping", 46)
    meter("mem", 80)
    local function updateMeters()
        local f, p, m = Meters.fps.Label, Meters.ping.Label, Meters.mem.Label
        if f.Visible then
            local n = math.floor(Metrics.FPS + 0.5)
            f.Text = "FPS: " .. n
            f.TextColor3 = n >= 50 and Palette.Success or (n >= 30 and Palette.Warning or Palette.Error)
        end
        if p.Visible then
            local ms = getPing()
            p.Text = ms and ("PING: " .. math.floor(ms + 0.5) .. " ms") or "PING: --"
            p.TextColor3 = pingColor(ms)
        end
        if m.Visible then
            local ok, v = pcall(function() return Stats:GetTotalMemoryUsageMb() end)
            m.Text = (ok and v) and ("MEM: " .. math.floor(v) .. " MB") or "MEM: --"
        end
    end
    addJob("meters", 0.5, updateMeters, false)
    tab:CreateSection("On-screen meters")
    for _, d in ipairs({ { "Show FPS", "fps" }, { "Show Ping", "ping" }, { "Show Memory", "mem" } }) do
        tab:CreateToggle({
            Name = d[1], Default = false, Flag = "meter." .. d[2],
            Callback = function(v)
                Meters[d[2]].Label.Visible = v
                updateMeters()
            end,
        })
    end
    tab:CreateButton({
        Name = "Reset meter positions", ButtonText = "Reset",
        Callback = function()
            for _, m in pairs(Meters) do m.Label.Position = m.Home end
        end,
    })
    tab:CreateSection("Fix lag")
    local function syncMaster()
        local f = Gfx.Flags
        T.lag:Set(f.shd and f.ptc and f.pst and f.mat and f.wtr and f.low, true)
    end
    T.lag = tab:CreateToggle({
        Name = "Fix Lag (all in one)", Default = false,
        Callback = function(v)
            for _, k in ipairs({ "shd", "ptc", "pst", "mat", "wtr", "low" }) do
                Gfx.Set(k, v)
                T[k]:Set(v, true)
            end
            Config.Touch()
            Vis.Note("Performance", v and "Fix Lag enabled" or "Fix Lag disabled", "Info")
        end,
    })
    tab:CreateParagraph({
        Title = "What Fix Lag does",
        Content = "Removes shadows, particles and post effects, uses smooth materials and simple water, and sets the lowest quality level. Textures stay as they are (switch them separately). Everything is restored when you turn it off or close RELAX.",
    })
    tab:CreateSection("Graphics")
    for _, d in ipairs({
        { "Remove Shadows", "shd" }, { "Remove Particles", "ptc" }, { "Remove Textures", "tex" },
        { "Remove Post Effects", "pst" }, { "Smooth Materials", "mat" }, { "Simple Water", "wtr" },
        { "Low Quality Level", "low" },
    }) do
        T[d[2]] = visual(tab:CreateToggle({
            Name = d[1], Default = false, Flag = "gfx." .. d[2],
            Callback = function(v)
                Gfx.Set(d[2], v)
                syncMaster()
            end,
        }))
    end
    tab:CreateButton({
        Name = "Restore Graphics", ButtonText = "Restore",
        Callback = function()
            Gfx.RestoreAll()
            Config.Touch()
            Vis.Note("Performance", "Graphics restored", "Info")
        end,
    })
    function Vis.GfxSync()
        for k, c in pairs(T) do
            if k ~= "lag" then c:Set(Gfx.Flags[k], true) end
        end
        syncMaster()
    end
end

do
    local Sky = {
        Saved = {}, Active = nil, Hidden = {}, HiddenAtm = {}, Undo = nil,
        Spin = 0, Flow = 0, Cyc = 0, Hue = 0, CycBase = nil, Local = nil,
    }
    Vis.Sky = Sky
    local Mod = Vis.Mod
    local FACES = { "SkyboxBk", "SkyboxDn", "SkyboxFt", "SkyboxLf", "SkyboxRt", "SkyboxUp" }
    Vis.Faces = FACES
    local SKY_PROPS = {
        "SkyboxBk", "SkyboxDn", "SkyboxFt", "SkyboxLf", "SkyboxRt", "SkyboxUp", "StarCount", "CelestialBodiesShown",
        "SunAngularSize", "MoonAngularSize", "SunTextureId", "MoonTextureId", "SkyboxOrientation",
    }
    local ATM_PROPS = { "Density", "Offset", "Color", "Decay", "Glare", "Haze" }
    Sky.Builtin = {
        { Name = "SKY 01 - CLASSIC", Ids = { "15983968922", "15983966825", "15983965025", "15983967420", "15983966246", "15983964246" } },
        { Name = "SKY 02 - NOVA", Ids = { "11362875469", "11362888971", "11362882324", "11362894347", "11362878718", "11363654446" } },
        { Name = "SKY 03 - ANIME", Ids = { "13107325341", "13107329809", "13107334845", "13107337703", "13107340396", "13107344387" } },
        { Name = "SKY 04 - ECLIPSE", Ids = { "5260808177", "5260653793", "5260817288", "5260800833", "5260811073", "5260824661" } },
    }
    local fadeGui = Vis.Overlay("Fade", 90)
    local fadeFrame = new("Frame", {
        BackgroundColor3 = BLACK, BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1), ZIndex = 30, Active = false, Parent = fadeGui,
    })
    Vis.FadeTime = 1.5
    local fadeTok = 0
    function Vis.Run(fn, msg)
        fadeTok += 1
        local id = fadeTok
        if Hub.Destroyed then return end
        local function exec()
            local ok, err = pcall(fn)
            if not ok then warn("[RELAX] " .. tostring(err)) end
            if msg then Vis.Note("Visuals", msg, "Success") end
            Vis.Sync()
        end
        if Vis.FadeTime <= 0 or not State.Animations then
            exec()
            return
        end
        tween(fadeFrame, 0.18, { BackgroundTransparency = 0.45 })
        task.delay(0.2, function()
            if Hub.Destroyed or id ~= fadeTok then return end
            exec()
            tween(fadeFrame, clamp(Vis.FadeTime / 3, 0.2, 1.5), { BackgroundTransparency = 1 })
        end)
    end
    local function hideAll(cls, store, keep)
        for _, o in ipairs(Lighting:GetChildren()) do
            if o:IsA(cls) and o.Name ~= keep then
                table.insert(store, o)
                o.Parent = nil
            end
        end
    end
    function Sky.Cur() return Lighting:FindFirstChild("RelaxSky") or Lighting:FindFirstChildOfClass("Sky") end
    function Sky.CurAtm() return Lighting:FindFirstChild("RelaxAtmosphere") or Lighting:FindFirstChildOfClass("Atmosphere") end
    function Sky.Own(fresh)
        local e = Lighting:FindFirstChild("RelaxSky")
        if e and not fresh then return e end
        if e then e:Destroy() end
        local sk = Instance.new("Sky")
        sk.Name = "RelaxSky"
        local o = Vis.Snap.sky
        if not fresh and o and o.Parent then
            for _, p in ipairs(SKY_PROPS) do pcall(function() sk[p] = o[p] end) end
        end
        hideAll("Sky", Sky.Hidden, "RelaxSky")
        sk.Parent = Lighting
        return sk
    end
    function Sky.OwnAtm()
        local e = Lighting:FindFirstChild("RelaxAtmosphere")
        if e then return e end
        local a = Instance.new("Atmosphere")
        a.Name = "RelaxAtmosphere"
        local o = Vis.Snap.atm
        if o and o.Parent then
            for _, p in ipairs(ATM_PROPS) do pcall(function() a[p] = o[p] end) end
        end
        hideAll("Atmosphere", Sky.HiddenAtm, "RelaxAtmosphere")
        a.Parent = Lighting
        return a
    end
    function Sky.SetProp(prop, v)
        local sk = Sky.Own()
        pcall(function() sk[prop] = v end)
        Mod.sky[prop] = v
        Config.Touch()
    end
    function Sky.Apply(e)
        local cs = Sky.Cur()
        if cs then
            local snap, n = {}, 0
            for i, f in ipairs(FACES) do
                local v = Vis.NID(cs[f])
                if v then
                    snap[i] = v
                    n += 1
                end
            end
            if n == 6 then Sky.Undo = { Ids = snap, Name = "Previous sky" } end
        end
        Vis.Run(function()
            local sk = Sky.Own(true)
            for i, f in ipairs(FACES) do sk[f] = "rbxassetid://" .. (e.Ids[i] or e.Ids[1]) end
            Sky.Active = { Name = e.Name, Ids = e.Ids }
            Config.Touch()
        end, e.Name .. " applied")
    end
    function Sky.Restore(quiet)
        Sky.Spin = 0
        local a = Lighting:FindFirstChild("RelaxSky")
        if a then a:Destroy() end
        for _, o in ipairs(Sky.Hidden) do pcall(function() o.Parent = Lighting end) end
        table.clear(Sky.Hidden)
        table.clear(Mod.sky)
        Sky.Active = nil
        if not quiet then
            Vis.Note("Visuals", "Default sky restored", "Info")
            Config.Touch()
        end
    end
    local FILEKEYS = { bk = "SkyboxBk", dn = "SkyboxDn", ft = "SkyboxFt", lf = "SkyboxLf", rt = "SkyboxRt", up = "SkyboxUp" }
    Sky.HasLocal = (Caps.FileIO and Caps.IsFolder and Caps.ListFiles and Caps.MakeFolder and Caps.CustomAsset) and true or false
    function Sky.ScanLocal()
        Sky.Local = {}
        if not Sky.HasLocal then return end
        local function walk(dir, depth)
            local files, n, subs = {}, 0, {}
            local ok, entries = pcall(Caps.ListFiles, dir)
            if not ok or type(entries) ~= "table" then return end
            for _, fp in ipairs(entries) do
                if Caps.IsFolder(fp) then
                    subs[#subs + 1] = fp
                else
                    local k = fp:lower():match("[_%-%s](%a%a)%.%w+$")
                    if k and FILEKEYS[k] then
                        if not files[k] then n += 1 end
                        files[k] = fp
                    end
                end
            end
            if n == 6 then table.insert(Sky.Local, { n = dir:match("[^/\\]+$") or dir, f = files }) end
            if depth < 3 then
                for _, sd in ipairs(subs) do walk(sd, depth + 1) end
            end
        end
        Vis.EnsureDir("RELAX/Skies")
        for _, root in ipairs({ "RELAX/Skies", "CatSkies" }) do
            local ok, isf = pcall(Caps.IsFolder, root)
            if ok and isf then pcall(walk, root, 0) end
        end
        table.sort(Sky.Local, function(a, b) return a.n < b.n end)
    end
    function Sky.ApplyLocal(e)
        task.spawn(function()
            local urls = {}
            local ok = pcall(function()
                local base = e.n:gsub("[^%w]", "_")
                Vis.EnsureDir("RELAX/cache")
                for k, prop in pairs(FILEKEYS) do
                    local dst = "RELAX/cache/sky_" .. base .. "_" .. k .. ".png"
                    if not Caps.IsFile(dst) then Caps.WriteFile(dst, Caps.ReadFile(e.f[k])) end
                    urls[prop] = Caps.CustomAsset(dst)
                end
            end)
            if not ok then
                Vis.Note("Visuals", "Local sky failed to load.", "Error")
                return
            end
            Vis.Run(function()
                local sk = Sky.Own(true)
                for prop, u in pairs(urls) do sk[prop] = u end
                Sky.Active = nil
            end, e.n .. " applied")
        end)
    end
    function Sky.Random()
        if Sky.HasLocal and not Sky.Local then Sky.ScanLocal() end
        local pool = {}
        for _, e in ipairs(Sky.Saved) do pool[#pool + 1] = function() Sky.Apply(e) end end
        for _, e in ipairs(Sky.Builtin) do pool[#pool + 1] = function() Sky.Apply(e) end end
        for _, e in ipairs(Sky.Local or {}) do pool[#pool + 1] = function() Sky.ApplyLocal(e) end end
        if #pool == 0 then
            Vis.Note("Visuals", "No sky available.", "Warning")
            return
        end
        pool[math.random(#pool)]()
    end
    function Sky.Pids(v)
        local ids = {}
        for t in tostring(v):gmatch("[^,%s;]+") do
            local i = Vis.NID(t)
            if not i then return nil end
            table.insert(ids, i)
        end
        if #ids == 1 or #ids == 6 then return ids end
        return nil
    end
    function Sky.ModelSky(id)
        local ok, res = pcall(function() return game:GetObjects("rbxassetid://" .. id) end)
        if not ok or type(res) ~= "table" then return nil end
        for _, o in ipairs(res) do
            local sk = o:IsA("Sky") and o or o:FindFirstChildWhichIsA("Sky", true)
            if sk then
                local ids = {}
                for i, f in ipairs(FACES) do
                    local n = Vis.NID(sk[f])
                    if not n then return nil end
                    ids[i] = n
                end
                return ids
            end
        end
        return nil
    end
    function Sky.AddFromInput(name, link)
        local ids = Sky.Pids(link)
        if not ids then
            Vis.Note("Sky", "Need a valid link or ID (1 or 6).", "Warning")
            return false
        end
        name = Vis.Trim(name)
        task.spawn(function()
            if #ids == 1 then
                Vis.Note("Sky", "Loading sky...", "Info")
                ids = Sky.ModelSky(ids[1]) or ids
            end
            if name == "" then name = "Sky " .. (#Sky.Saved + 1) end
            local e = { Name = name, Ids = ids }
            table.insert(Sky.Saved, e)
            Config.Touch()
            if Vis.RebuildLists then Vis.RebuildLists() end
            Sky.Apply(e)
        end)
        return true
    end
end

do
    local Sky, Mod = Vis.Sky, Vis.Mod
    local Light = { Lock = false, LockT = Lighting.ClockTime, Fog = true, FB = false, FBSaved = nil }
    Vis.Light = Light
    local lockConn
    function Light.Relock()
        if lockConn then
            lockConn:Disconnect()
            lockConn = nil
        end
        if Light.Lock and not Hub.Destroyed then
            lockConn = Lighting:GetPropertyChangedSignal("ClockTime"):Connect(function()
                if Light.Lock and math.abs(Lighting.ClockTime - Light.LockT) > 0.001 then Lighting.ClockTime = Light.LockT end
            end)
        end
    end
    Hub.Maid:Give(function()
        if lockConn then lockConn:Disconnect() end
        lockConn = nil
    end)
    function Light.SetLock(on)
        Light.Lock = on
        Light.LockT = Lighting.ClockTime
        Light.Relock()
    end
    function Light.Set(prop, v)
        pcall(function() Lighting[prop] = v end)
        Mod.light[prop] = (typeof(v) == "Color3") and Vis.ToHex(v) or v
        Config.Touch()
    end
    function Light.SetClock(v)
        Light.LockT = v
        Lighting.ClockTime = v
        Mod.light.ClockTime = v
        Config.Touch()
    end
    function Light.SetAtm(prop, v)
        local a = Sky.OwnAtm()
        pcall(function() a[prop] = v end)
        Mod.atm[prop] = (typeof(v) == "Color3") and Vis.ToHex(v) or v
        Config.Touch()
    end
    function Light.SetFog(on)
        Light.Fog = on
        if on then
            Lighting.FogStart = Vis.Snap.light.FogStart or Lighting.FogStart
            Lighting.FogEnd = Vis.Snap.light.FogEnd or Lighting.FogEnd
            Mod.light.FogStart, Mod.light.FogEnd = nil, nil
        else
            Lighting.FogStart = 100000
            Lighting.FogEnd = 100000
            Mod.light.FogStart, Mod.light.FogEnd = 100000, 100000
        end
        Config.Touch()
    end
    function Light.SetFB(on)
        local was = Light.FB
        Light.FB = on
        if on then
            if not was then
                Light.FBSaved = {}
                for _, p in ipairs({ "Brightness", "Ambient", "OutdoorAmbient", "FogStart", "FogEnd" }) do
                    Light.FBSaved[p] = Lighting[p]
                end
            end
            Lighting.Brightness = 2.5
            Lighting.Ambient = Color3.fromRGB(200, 200, 200)
            Lighting.OutdoorAmbient = Color3.fromRGB(200, 200, 200)
            Lighting.FogStart = 100000
            Lighting.FogEnd = 100000
        elseif was and Light.FBSaved then
            for p, v in pairs(Light.FBSaved) do pcall(function() Lighting[p] = v end) end
            Light.FBSaved = nil
        end
    end
    Light.Presets = {
        { n = "Day", t = 13.5, b = 2, amb = Color3.fromRGB(150, 158, 175), oamb = Color3.fromRGB(180, 188, 205), fogc = Color3.fromRGB(196, 206, 220), exp = 0, dens = 0.32, glare = 0, color = Color3.fromRGB(199, 170, 107) },
        { n = "Golden", t = 17.4, b = 2.4, amb = Color3.fromRGB(178, 142, 104), oamb = Color3.fromRGB(214, 168, 110), fogc = Color3.fromRGB(224, 168, 110), exp = 0.1, dens = 0.36, glare = 1.4, color = Color3.fromRGB(226, 168, 94) },
        { n = "Sunset", t = 19.1, b = 1.6, amb = Color3.fromRGB(120, 88, 96), oamb = Color3.fromRGB(196, 120, 104), fogc = Color3.fromRGB(186, 116, 104), exp = -0.05, dens = 0.44, glare = 2.6, color = Color3.fromRGB(206, 124, 92) },
        { n = "Night", t = 0.5, b = 0.6, amb = Color3.fromRGB(28, 32, 52), oamb = Color3.fromRGB(38, 44, 70), fogc = Color3.fromRGB(24, 28, 44), exp = -0.15, dens = 0.4, glare = 0, color = Color3.fromRGB(44, 48, 72) },
        { n = "Dawn", t = 6.6, b = 1.4, amb = Color3.fromRGB(128, 122, 142), oamb = Color3.fromRGB(166, 142, 150), fogc = Color3.fromRGB(170, 150, 152), exp = 0, dens = 0.5, glare = 1.1, color = Color3.fromRGB(186, 158, 156) },
        { n = "Overcast", t = 10, b = 1.8, amb = Color3.fromRGB(168, 170, 176), oamb = Color3.fromRGB(186, 188, 194), fogc = Color3.fromRGB(190, 192, 198), exp = -0.05, dens = 0.62, glare = 0, color = Color3.fromRGB(186, 188, 196) },
    }
    function Light.ApplyPreset(p)
        Light.SetClock(p.t)
        Light.Set("Brightness", p.b)
        Light.Set("Ambient", p.amb)
        Light.Set("OutdoorAmbient", p.oamb)
        Light.Set("FogColor", p.fogc)
        Light.Set("ExposureCompensation", p.exp)
        Light.SetAtm("Density", p.dens)
        Light.SetAtm("Glare", p.glare)
        Light.SetAtm("Haze", 0)
        Light.SetAtm("Color", p.color)
        Light.Lock = false
        Light.Relock()
        Vis.Sync()
    end
    function Light.Restore(quiet)
        local touched = {}
        for p in pairs(Mod.light) do touched[p] = true end
        if Sky.Cyc ~= 0 then touched.Ambient, touched.OutdoorAmbient, touched.FogColor = true, true, true end
        if Sky.Flow ~= 0 then touched.ClockTime = true end
        Sky.Flow, Sky.Cyc, Sky.CycBase = 0, 0, nil
        Light.SetFB(false)
        local b = Lighting:FindFirstChild("RelaxAtmosphere")
        if b then b:Destroy() end
        for _, o in ipairs(Sky.HiddenAtm) do pcall(function() o.Parent = Lighting end) end
        table.clear(Sky.HiddenAtm)
        for p in pairs(touched) do
            local v = Vis.Snap.light[p]
            if v ~= nil then pcall(function() Lighting[p] = v end) end
        end
        Light.Fog, Light.Lock, Light.LockT = true, false, Lighting.ClockTime
        Light.Relock()
        if Vis.Gfx.Flags.shd then Vis.Gfx.Shadows() end
        table.clear(Mod.light)
        table.clear(Mod.atm)
        if not quiet then
            Vis.Note("Visuals", "Lighting restored", "Info")
            Config.Touch()
        end
    end
    local cycAcc = 0
    addJob("vis.anim", 0, function(dt)
        if Sky.Spin ~= 0 then
            local sk = Lighting:FindFirstChild("RelaxSky")
            if sk then
                local o = sk.SkyboxOrientation
                sk.SkyboxOrientation = Vector3.new(o.X, (o.Y + Sky.Spin * dt) % 360, o.Z)
            end
        end
        if Sky.Flow ~= 0 and not Light.Lock then
            Lighting.ClockTime = (Lighting.ClockTime + Sky.Flow * dt) % 24
        end
        if Sky.Cyc ~= 0 then
            cycAcc += dt
            if cycAcc >= 0.05 then
                Sky.Hue = (Sky.Hue + Sky.Cyc * 0.1 * cycAcc) % 1
                cycAcc = 0
                Sky.OwnAtm().Color = Color3.fromHSV(Sky.Hue, 0.55, 1)
                Lighting.OutdoorAmbient = Color3.fromHSV(Sky.Hue, 0.45, 0.85)
                Lighting.FogColor = Color3.fromHSV(Sky.Hue, 0.5, 1)
            end
        end
    end, false)
end

do
    local Mod = Vis.Mod
    local Fx = {}
    Vis.Fx = Fx
    local ED = {
        bloom = { c = "BloomEffect", n = "RelaxBloom", d = { Intensity = 0.35, Size = 32, Threshold = 1 } },
        blur = { c = "BlurEffect", n = "RelaxBlur", d = { Size = 8 } },
        rays = { c = "SunRaysEffect", n = "RelaxSunRays", d = { Intensity = 0.25, Spread = 1 } },
        dof = { c = "DepthOfFieldEffect", n = "RelaxDoF", d = { FarIntensity = 0.3, FocusDistance = 50, InFocusRadius = 30, NearIntensity = 0 } },
    }
    Fx.ED = ED
    Fx.Keys = { "bloom", "blur", "rays", "dof" }
    Fx.On = { bloom = false, blur = false, rays = false, dof = false }
    Fx.EV = {}
    for k, d in pairs(ED) do Fx.EV[k] = table.clone(d.d) end
    Fx.CV = { Brightness = 0, Contrast = 0, Saturation = 0, TintColor = Color3.new(1, 1, 1) }
    Fx.Vig = { On = false, Strength = 0.6, Color = Color3.new(0, 0, 0) }
    Fx.MB = { On = false, Strength = 1, Inst = nil, Last = nil }
    local cam0 = workspace.CurrentCamera
    Fx.FOV = { On = false, Val = cam0 and cam0.FieldOfView or 70, Orig = nil }
    function Fx.SetEffect(k, on)
        local d = ED[k]
        local e = Lighting:FindFirstChild(d.n)
        Fx.On[k] = on
        Mod.fx[k] = Mod.fx[k] or {}
        Mod.fx[k]._on = on and 1 or 0
        if on then
            if not e then
                e = Instance.new(d.c)
                e.Name = d.n
                e.Parent = Lighting
            end
            for p, v in pairs(Fx.EV[k]) do pcall(function() e[p] = v end) end
        elseif e then
            e:Destroy()
        end
        Config.Touch()
    end
    function Fx.SetEV(k, p, v)
        Fx.EV[k][p] = v
        Mod.fx[k] = Mod.fx[k] or {}
        Mod.fx[k][p] = v
        local e = Lighting:FindFirstChild(ED[k].n)
        if e then pcall(function() e[p] = v end) end
        Config.Touch()
    end
    function Fx.SetCC(p, v)
        Fx.CV[p] = v
        if type(v) == "number" then
            Mod.cc[p] = v
        elseif typeof(v) == "Color3" then
            Mod.cc[p] = Vis.ToHex(v)
        end
        local e = Lighting:FindFirstChild("RelaxColorCorrection")
        if not e then
            e = Instance.new("ColorCorrectionEffect")
            e.Name = "RelaxColorCorrection"
            e.Parent = Lighting
        end
        for n, x in pairs(Fx.CV) do pcall(function() e[n] = x end) end
        Config.Touch()
    end
    function Fx.BindFOV()
        pcall(function() RunService:UnbindFromRenderStep("RelaxFOV") end)
        if Fx.FOV.On and not Hub.Destroyed then
            RunService:BindToRenderStep("RelaxFOV", Enum.RenderPriority.Camera.Value + 1, function()
                local cam = workspace.CurrentCamera
                local v = clamp(Fx.FOV.Val, 1, 120)
                if cam and cam.FieldOfView ~= v then cam.FieldOfView = v end
            end)
        end
    end
    function Fx.SetFOV(on)
        local cam = workspace.CurrentCamera
        Fx.FOV.On = on
        if on then
            if cam and not Fx.FOV.Orig then Fx.FOV.Orig = cam.FieldOfView end
        else
            if cam and Fx.FOV.Orig then cam.FieldOfView = Fx.FOV.Orig end
            Fx.FOV.Orig = nil
        end
        Fx.BindFOV()
    end
    Hub.Maid:Give(function()
        pcall(function() RunService:UnbindFromRenderStep("RelaxFOV") end)
        local cam = workspace.CurrentCamera
        if cam and Fx.FOV.Orig then cam.FieldOfView = Fx.FOV.Orig end
    end)
    local vg
    function Fx.VFix()
        if not (vg and vg.Parent) then return end
        for _, f in ipairs(vg:GetChildren()) do
            if f:IsA("Frame") then
                f.BackgroundColor3 = Fx.Vig.Color
                local g = f:FindFirstChildOfClass("UIGradient")
                if g then g.Transparency = NumberSequence.new(1 - Fx.Vig.Strength, 1) end
            end
        end
    end
    function Fx.SetVignette(on)
        Fx.Vig.On = on
        if on then
            if not (vg and vg.Parent) then
                vg = Vis.Overlay("Vignette", 5)
                local defs = {
                    { UDim2.new(1, 0, 0.3, 0), UDim2.new(0, 0, 0, 0), 90 },
                    { UDim2.new(1, 0, 0.3, 0), UDim2.new(0, 0, 0.7, 0), 270 },
                    { UDim2.new(0.22, 0, 1, 0), UDim2.new(0, 0, 0, 0), 0 },
                    { UDim2.new(0.22, 0, 1, 0), UDim2.new(0.78, 0, 0, 0), 180 },
                }
                for _, d in ipairs(defs) do
                    local f = Instance.new("Frame")
                    f.Size = d[1]
                    f.Position = d[2]
                    f.BorderSizePixel = 0
                    f.Active = false
                    local g = Instance.new("UIGradient")
                    g.Rotation = d[3]
                    g.Parent = f
                    f.Parent = vg
                end
            end
            Fx.VFix()
            vg.Enabled = true
        elseif vg then
            vg.Enabled = false
        end
    end
    function Fx.SetMB(on)
        Fx.MB.On = on
        Fx.MB.Last = nil
        if on then
            if not (Fx.MB.Inst and Fx.MB.Inst.Parent) then
                local b = Instance.new("BlurEffect")
                b.Name = "RelaxMotionBlur"
                b.Size = 0
                b.Parent = Lighting
                Fx.MB.Inst = b
            end
        elseif Fx.MB.Inst then
            Fx.MB.Inst:Destroy()
            Fx.MB.Inst = nil
        end
    end
    addJob("vis.motionblur", 0, function(dt)
        local mb = Fx.MB
        if not (mb.On and mb.Inst and mb.Inst.Parent) then return end
        local cam = workspace.CurrentCamera
        if not cam then return end
        local v = cam.CFrame.LookVector
        if mb.Last and dt > 0 then
            local target = math.clamp((v - mb.Last).Magnitude / dt * 4 * mb.Strength, 0, 28)
            mb.Inst.Size = mb.Inst.Size + (target - mb.Inst.Size) * math.min(dt * 12, 1)
        end
        mb.Last = v
    end, false)
    Fx.ColorPresets = {
        { "Vivid", 0, 0.1, 0.5, Color3.fromRGB(255, 255, 255) },
        { "Cinematic", -0.03, 0.25, -0.1, Color3.fromRGB(255, 235, 215) },
        { "Dreamy", 0.05, -0.1, 0.3, Color3.fromRGB(255, 220, 245) },
        { "Cyber", 0, 0.2, 0.4, Color3.fromRGB(200, 220, 255) },
        { "Noir", 0, 0.3, -1, Color3.fromRGB(255, 255, 255) },
    }
    Fx.Looks = {
        { n = "Cinematic", fx = { bloom = { Intensity = 0.5, Size = 36, Threshold = 0.9 }, rays = { Intensity = 0.15, Spread = 0.8 } }, cc = { -0.02, 0.2, -0.05, Color3.fromRGB(255, 235, 215) } },
        { n = "Dreamy", fx = { bloom = { Intensity = 0.9, Size = 56, Threshold = 0.7 }, dof = { FarIntensity = 0.25, FocusDistance = 60, InFocusRadius = 40, NearIntensity = 0 } }, cc = { 0.05, -0.1, 0.3, Color3.fromRGB(255, 220, 245) } },
        { n = "Cyber Glow", fx = { bloom = { Intensity = 1.2, Size = 40, Threshold = 0.6 } }, cc = { 0, 0.25, 0.5, Color3.fromRGB(200, 220, 255) } },
        { n = "Clean", fx = {}, cc = { 0, 0.05, 0.15, Color3.new(1, 1, 1) } },
    }
    function Fx.ApplyLook(d)
        for _, k in ipairs(Fx.Keys) do
            if d.fx[k] then
                Fx.SetEffect(k, true)
                for p, v in pairs(d.fx[k]) do Fx.SetEV(k, p, v) end
            else
                Fx.SetEffect(k, false)
            end
        end
        Fx.SetCC("Brightness", d.cc[1])
        Fx.SetCC("Contrast", d.cc[2])
        Fx.SetCC("Saturation", d.cc[3])
        Fx.SetCC("TintColor", d.cc[4])
        Vis.Note("Visuals", d.n .. " applied", "Success")
        Vis.Sync()
    end
    function Fx.Reset(quiet)
        for _, k in ipairs(Fx.Keys) do
            Fx.On[k] = false
            local e = Lighting:FindFirstChild(ED[k].n)
            if e then e:Destroy() end
            Fx.EV[k] = table.clone(ED[k].d)
        end
        local cc = Lighting:FindFirstChild("RelaxColorCorrection")
        if cc then cc:Destroy() end
        Fx.CV.Brightness, Fx.CV.Contrast, Fx.CV.Saturation, Fx.CV.TintColor = 0, 0, 0, Color3.new(1, 1, 1)
        Fx.SetFOV(false)
        Fx.SetVignette(false)
        Fx.SetMB(false)
        table.clear(Mod.fx)
        table.clear(Mod.cc)
        if not quiet then
            Vis.Note("Visuals", "Effects reset", "Info")
            Config.Touch()
        end
    end
end

do
    local Fonts = { Spec = nil, Key = nil, Game = true, Menu = true, Saved = {}, GTX = setmetatable({}, { __mode = "k" }), SweepTok = 0 }
    Vis.Fonts = Fonts
    Fonts.Items = {}
    for _, i in ipairs(Enum.Font:GetEnumItems()) do
        if i.Name ~= "Legacy" and i.Name ~= "Unknown" then table.insert(Fonts.Items, i) end
    end
    table.sort(Fonts.Items, function(a, b) return a.Name < b.Name end)
    function Fonts.ApplyTo(o, sp)
        if not o or not o.Parent or not sp then return end
        if sp.e then
            o.Font = sp.e
        elseif sp.f then
            o.FontFace = sp.f
        end
    end
    function Fonts.IsGT(o)
        if not (o:IsA("TextLabel") or o:IsA("TextButton") or o:IsA("TextBox")) then return false end
        local root = o:FindFirstAncestorOfClass("ScreenGui")
        return not (root and root.Name:sub(1, 5) == "RELAX")
    end
    function Fonts.Style(o)
        local sp = Fonts.Spec
        if not sp or not Fonts.Game then return end
        if Fonts.GTX[o] == nil then
            local ok, f = pcall(function() return o.FontFace end)
            if not ok then return end
            Fonts.GTX[o] = f
        end
        pcall(Fonts.ApplyTo, o, sp)
    end
    function Fonts.Handle(o)
        if Fonts.Spec and Fonts.Game and Fonts.IsGT(o) then Fonts.Style(o) end
    end
    function Fonts.Sweep()
        Fonts.SweepTok += 1
        local tok = Fonts.SweepTok
        task.spawn(function()
            local t = os.clock()
            local roots = { workspace }
            local pg = LocalPlayer:FindFirstChildOfClass("PlayerGui")
            if pg then roots = { pg, workspace } end
            for _, r in ipairs(roots) do
                for _, o in ipairs(r:GetDescendants()) do
                    if tok ~= Fonts.SweepTok or Hub.Destroyed then return end
                    if Fonts.IsGT(o) then Fonts.Style(o) end
                    if os.clock() - t > 0.002 then
                        task.wait()
                        t = os.clock()
                    end
                end
            end
        end)
    end
    function Fonts.Restore()
        Fonts.SweepTok += 1
        for o, f in pairs(Fonts.GTX) do
            if o.Parent then pcall(function() o.FontFace = f end) end
        end
        table.clear(Fonts.GTX)
    end
    function Fonts.UpdateMenu()
        Theme.Override = (Fonts.Menu and Fonts.Spec) or nil
        Theme.ApplyFonts()
    end
    function Fonts.Set(sp, quiet)
        Fonts.Spec = sp
        Fonts.Key = sp and sp.k or nil
        Fonts.UpdateMenu()
        if sp then
            if Fonts.Game then Fonts.Sweep() end
        else
            Fonts.Restore()
        end
        Config.Touch()
        Vis.Sync()
        if not quiet then Vis.Note("Fonts", sp and "Font applied" or "Font restored", "Info") end
    end
    function Fonts.SetGame(on)
        Fonts.Game = on
        if on and Fonts.Spec then Fonts.Sweep() else Fonts.Restore() end
    end
    function Fonts.SetMenu(on)
        Fonts.Menu = on
        Fonts.UpdateMenu()
    end
    function Fonts.Loads(face)
        local done, bad, missing, res = false, false, false, nil
        task.spawn(function()
            local ok, r = pcall(function()
                local p = Instance.new("GetTextBoundsParams")
                p.Text = "Test"
                p.Size = 14
                p.Width = 1000
                if not pcall(function() p.Font = face end) then error("Font API unavailable") end
                return TextService:GetTextBoundsAsync(p)
            end)
            if not ok then
                local msg = tostring(r)
                if msg:find("GetTextBoundsParams", 1, true) or msg:find("API unavailable", 1, true) then missing = true end
            end
            bad = not ok
            res = r
            done = true
        end)
        local t = 0
        while not done and t < 0.8 do
            task.wait(0.05)
            t += 0.05
        end
        if not done or missing then return true end
        return not bad and typeof(res) == "Vector2"
    end
    function Fonts.Parse(v, check)
        v = Vis.Trim(v)
        if v == "" then return nil end
        for _, i in ipairs(Fonts.Items) do
            if i.Name:lower() == v:lower() then return { e = i, k = "Enum:" .. i.Name } end
        end
        local id = Vis.NID(v)
        local fam = id and ("rbxassetid://" .. id) or (v:find("^rbxasset") and v)
        if not fam then return nil end
        local ok, face = pcall(Font.new, fam, Enum.FontWeight.Regular, Enum.FontStyle.Normal)
        if not ok then return nil end
        if check and not Fonts.Loads(face) then return nil end
        return { f = face, k = "Face:" .. fam }
    end
    function Fonts.FromKey(k) return Fonts.Parse(k:match("^%a+:(.+)$") or "") end
    local function same(o, sp)
        if sp.e then return o.Font == sp.e end
        local f = o.FontFace
        return f.Family == sp.f.Family and f.Weight == sp.f.Weight and f.Style == sp.f.Style
    end
    addJob("vis.fonts", 1, function()
        local sp = Fonts.Spec
        if not (sp and Fonts.Game) then return end
        for o in pairs(Fonts.GTX) do
            if o.Parent then
                local ok, m = pcall(same, o, sp)
                if ok and not m then pcall(Fonts.ApplyTo, o, sp) end
            else
                Fonts.GTX[o] = nil
            end
        end
    end, false)
    Hub.Maid:Give(function()
        Theme.Override = nil
        Fonts.Restore()
    end)
end

do
    local Gfx, Fonts = Vis.Gfx, Vis.Fonts
    function Vis.Handle(o)
        if Hub.Destroyed or not o.Parent then return end
        Gfx.Handle(o)
        Fonts.Handle(o)
    end
    function Vis.Added(o)
        if Hub.Destroyed then return end
        local f = Gfx.Flags
        local fa = Fonts.Spec ~= nil and Fonts.Game
        if not (fa or f.ptc or f.tex or f.pst or f.mat) then return end
        local k = Gfx.Kind(o)
        if (k and f[Gfx.FlagOf[k]]) or (fa and Fonts.IsGT(o)) then Gfx.Enq(o) end
    end
    Hub.Maid:Give(workspace.DescendantAdded:Connect(Vis.Added))
    Hub.Maid:Give(Lighting.DescendantAdded:Connect(Vis.Added))
    local pg = LocalPlayer:FindFirstChildOfClass("PlayerGui")
    if pg then
        Hub.Maid:Give(pg.DescendantAdded:Connect(function(o)
            if not Hub.Destroyed and Fonts.Spec ~= nil and Fonts.Game and Fonts.IsGT(o) then Gfx.Enq(o) end
        end))
    end
    addJob("vis.queue", 0, Gfx.Pump, false)
    function Hub.ResetVisuals(quiet)
        Gfx.RestoreAll()
        Vis.Light.Restore(true)
        Vis.Sky.Restore(true)
        Vis.Fx.Reset(true)
        Fonts.Set(nil, true)
        Vis.Sync()
        Config.Touch()
        if not quiet then Vis.Note("Visuals", "Game visuals restored.", "Success") end
    end
    Hub.Maid:Give(function()
        Vis.Light.Restore(true)
        Vis.Sky.Restore(true)
        Vis.Fx.Reset(true)
    end)
end

do
    local Sky, Light, Fx, Fonts, Mod = Vis.Sky, Vis.Light, Vis.Fx, Vis.Fonts, Vis.Mod
    Config.AddExt("lists", {
        Collect = function(d)
            d.skies = Sky.Saved
            d.fonts = Fonts.Saved
        end,
        Apply = function(d)
            Sky.Saved, Fonts.Saved = {}, {}
            for _, e in ipairs(type(d.skies) == "table" and d.skies or {}) do
                if type(e) == "table" and type(e.Name) == "string" and type(e.Ids) == "table" then
                    local ids = {}
                    for _, r in ipairs(e.Ids) do
                        local n = Vis.NID(r)
                        if n then ids[#ids + 1] = n end
                    end
                    if #ids == 1 or #ids == 6 then table.insert(Sky.Saved, { Name = e.Name, Ids = ids }) end
                end
            end
            for _, e in ipairs(type(d.fonts) == "table" and d.fonts or {}) do
                if type(e) == "table" and type(e.Name) == "string" and type(e.Value) == "string" then
                    table.insert(Fonts.Saved, { Name = e.Name, Value = e.Value })
                end
            end
            if Vis.RebuildLists then Vis.RebuildLists() end
        end,
        Reset = function()
            Sky.Saved, Fonts.Saved = {}, {}
            if Vis.RebuildLists then Vis.RebuildLists() end
        end,
    })
    Config.AddExt("visuals", {
        Visual = true,
        Collect = function(d)
            d.visuals = {
                light = Mod.light, atm = Mod.atm, sky = Mod.sky, cc = Mod.cc, fx = Mod.fx,
                activeSky = Sky.Active, activeFont = Fonts.Key,
            }
        end,
        Apply = function(d)
            local v = type(d.visuals) == "table" and d.visuals or {}
            for _, key in ipairs({ "light", "atm", "cc" }) do
                table.clear(Mod[key])
                for k, x in pairs(type(v[key]) == "table" and v[key] or {}) do
                    if type(x) == "number" or type(x) == "string" then Mod[key][k] = x end
                end
            end
            table.clear(Mod.sky)
            for k, x in pairs(type(v.sky) == "table" and v.sky or {}) do
                if type(x) == "number" or type(x) == "boolean" then Mod.sky[k] = x end
            end
            table.clear(Mod.fx)
            for k, t in pairs(type(v.fx) == "table" and v.fx or {}) do
                if type(t) == "table" and Fx.ED[k] then
                    Mod.fx[k] = {}
                    for p, x in pairs(t) do
                        if type(x) == "number" then Mod.fx[k][p] = x end
                    end
                end
            end
            Sky.Active = nil
            local a = v.activeSky
            if type(a) == "table" and type(a.Name) == "string" and type(a.Ids) == "table" then
                local ids = {}
                for _, r in ipairs(a.Ids) do
                    local n = Vis.NID(r)
                    if n then ids[#ids + 1] = n end
                end
                if #ids == 1 or #ids == 6 then Sky.Active = { Name = a.Name, Ids = ids } end
            end
            for k, x in pairs(Mod.light) do
                if type(x) == "number" then
                    pcall(function() Lighting[k] = x end)
                else
                    local c = Vis.Hex(x)
                    if c then pcall(function() Lighting[k] = c end) end
                end
            end
            local fs = Mod.light.FogStart
            Light.Fog = not (type(fs) == "number" and fs >= 100000)
            if type(Mod.light.ClockTime) == "number" then Light.LockT = Mod.light.ClockTime end
            if next(Mod.atm) ~= nil then
                local at = Sky.OwnAtm()
                for k, x in pairs(Mod.atm) do
                    if type(x) == "number" then
                        pcall(function() at[k] = x end)
                    else
                        local c = Vis.Hex(x)
                        if c then pcall(function() at[k] = c end) end
                    end
                end
            end
            if Sky.Active then
                local sk = Sky.Own(true)
                for i, f in ipairs(Vis.Faces) do
                    pcall(function() sk[f] = "rbxassetid://" .. (Sky.Active.Ids[i] or Sky.Active.Ids[1]) end)
                end
            end
            if next(Mod.sky) ~= nil then
                local sk = Sky.Own()
                for k, x in pairs(Mod.sky) do pcall(function() sk[k] = x end) end
            end
            for k, t in pairs(table.clone(Mod.fx)) do
                for p, x in pairs(t) do
                    if Fx.ED[k].d[p] ~= nil then Fx.EV[k][p] = x end
                end
                if t._on == 1 then Fx.SetEffect(k, true) end
            end
            for p, x in pairs(table.clone(Mod.cc)) do
                if type(x) == "number" then
                    Fx.SetCC(p, x)
                else
                    local c = Vis.Hex(x)
                    if c then Fx.SetCC(p, c) end
                end
            end
            if type(v.activeFont) == "string" then
                local sp = Fonts.FromKey(v.activeFont)
                if sp then Fonts.Set(sp, true) end
            end
            Vis.Sync()
        end,
        Reset = function()
            Vis.Light.Restore(true)
            Sky.Restore(true)
            Fx.Reset(true)
            Fonts.Set(nil, true)
            Vis.Sync()
        end,
    })
end

do
    local Sky, Light, Fx, Fonts, Mod = Vis.Sky, Vis.Light, Vis.Fx, Vis.Fonts, Vis.Mod
    local tab = Win:CreateTab("Visuals", "sun")
    local sSky = tab:CreateSubtab("Sky")
    local sLight = tab:CreateSubtab("Lighting")
    local sFx = tab:CreateSubtab("Effects")
    local sFont = tab:CreateSubtab("Fonts")
    local function slider(host, name, min, max, step, read, apply, suffix)
        local c = host:CreateSlider({ Name = name, Min = min, Max = max, Increment = step, Suffix = suffix, Default = read(), Callback = apply })
        Vis.AddSync(function() c:Set(read(), true) end)
        return c
    end
    local function toggle(host, name, read, apply)
        local c = host:CreateToggle({ Name = name, Default = read(), Callback = apply })
        Vis.AddSync(function() c:Set(read(), true) end)
        return c
    end
    local function color(host, name, read, apply)
        local c = host:CreateColorPicker({ Name = name, Default = read(), Callback = apply })
        Vis.AddSync(function() c:Set(read(), true) end)
        return c
    end
    local function savedToggle(host, name, flag, read, apply)
        local c = visual(host:CreateToggle({ Name = name, Default = false, Flag = flag, Callback = apply }))
        Vis.AddSync(function() c:Set(read(), true) end)
        return c
    end
    local function savedSlider(host, name, flag, min, max, step, default, read, apply, suffix)
        local c = visual(host:CreateSlider({ Name = name, Min = min, Max = max, Increment = step, Suffix = suffix, Default = default, Flag = flag, Callback = apply }))
        Vis.AddSync(function() c:Set(read(), true) end)
        return c
    end
    sSky:CreateSection("Sky pack")
    sSky:CreateButton({ Name = "Random sky", ButtonText = "Random", Icon = "loop", Callback = Sky.Random })
    for _, e in ipairs(Sky.Builtin) do
        sSky:CreateButton({ Name = e.Name, ButtonText = "Apply", Callback = function() Sky.Apply(e) end })
    end
    sSky:CreateSection("Sky from link")
    local nameBox = sSky:CreateTextbox({ Name = "Name", Placeholder = "Optional" })
    local linkBox = sSky:CreateTextbox({ Name = "Link or ID", Placeholder = "ID, link or 6 IDs" })
    sSky:CreateButton({
        Name = "Add and apply", ButtonText = "Add", Style = "Primary",
        Callback = function()
            if Sky.AddFromInput(nameBox:Get(), linkBox:Get()) then
                nameBox:Set("", true)
                linkBox:Set("", true)
            end
        end,
    })
    local savedSkies = sSky:CreateGroup()
    sSky:CreateSection("Local skies")
    sSky:CreateButton({
        Name = "Rescan the skies folder", ButtonText = "Rescan",
        Callback = function()
            Sky.ScanLocal()
            Vis.RebuildLists()
        end,
    })
    local localSkies = sSky:CreateGroup()
    sSky:CreateSection("Sky settings")
    slider(sSky, "Star Count", 0, 5000, 100, function() return Vis.RP(Sky.Cur(), "StarCount", 3000) end, function(v) Sky.SetProp("StarCount", v) end)
    slider(sSky, "Sun Size", 0, 60, 1, function() return Vis.RP(Sky.Cur(), "SunAngularSize", 21) end, function(v) Sky.SetProp("SunAngularSize", v) end)
    slider(sSky, "Moon Size", 0, 60, 1, function() return Vis.RP(Sky.Cur(), "MoonAngularSize", 11) end, function(v) Sky.SetProp("MoonAngularSize", v) end)
    toggle(sSky, "Sun and Moon", function() return Vis.RP(Sky.Cur(), "CelestialBodiesShown", true) end, function(v) Sky.SetProp("CelestialBodiesShown", v) end)
    sSky:CreateSection("Animation")
    slider(sSky, "Transition Time", 0, 5, 0.1, function() return Vis.FadeTime end, function(v) Vis.FadeTime = v end, " s")
    slider(sSky, "Sky Rotation", -20, 20, 0.5, function() return Sky.Spin end, function(v)
        Sky.Spin = v
        if v ~= 0 then Sky.Own() end
    end)
    slider(sSky, "Time Flow", -1, 1, 0.05, function() return Sky.Flow end, function(v) Sky.Flow = v end)
    slider(sSky, "Color Cycle", 0, 1, 0.05, function() return Sky.Cyc end, function(v)
        local was = Sky.Cyc
        Sky.Cyc = v
        if v ~= 0 and was == 0 then
            Sky.CycBase = { Ambient = Lighting.Ambient, OutdoorAmbient = Lighting.OutdoorAmbient, FogColor = Lighting.FogColor }
        elseif v == 0 and was ~= 0 and Sky.CycBase then
            pcall(function()
                Lighting.Ambient = Sky.CycBase.Ambient
                Lighting.OutdoorAmbient = Sky.CycBase.OutdoorAmbient
                Lighting.FogColor = Sky.CycBase.FogColor
            end)
            Sky.CycBase = nil
        end
    end)
    sSky:CreateButton({
        Name = "Undo last sky change", ButtonText = "Undo",
        Callback = function()
            if Sky.Undo then Sky.Apply(Sky.Undo) else Vis.Note("Sky", "Nothing to undo yet.", "Info") end
        end,
    })
    sSky:CreateButton({
        Name = "Default Sky", ButtonText = "Restore",
        Callback = function()
            Sky.Restore()
            Vis.Sync()
        end,
    })
    sLight:CreateSection("Presets")
    for _, p in ipairs(Light.Presets) do
        sLight:CreateButton({ Name = p.n, ButtonText = "Apply", Callback = function() Light.ApplyPreset(p) end })
    end
    sLight:CreateSection("Time")
    slider(sLight, "Time of Day", 0, 24, 0.1, function() return Lighting.ClockTime end, Light.SetClock)
    toggle(sLight, "Lock Time", function() return Light.Lock end, Light.SetLock)
    sLight:CreateSection("Light")
    slider(sLight, "Brightness", 0, 6, 0.1, function() return Lighting.Brightness end, function(v) Light.Set("Brightness", v) end)
    slider(sLight, "Exposure", -3, 3, 0.1, function() return Lighting.ExposureCompensation end, function(v) Light.Set("ExposureCompensation", v) end)
    for _, d in ipairs({ { "Diffuse Scale", "EnvironmentDiffuseScale" }, { "Specular Scale", "EnvironmentSpecularScale" } }) do
        slider(sLight, d[1], 0, 1, 0.05, function() return Vis.RP(Lighting, d[2], 1) end, function(v) Light.Set(d[2], v) end)
    end
    toggle(sLight, "Fog", function() return Light.Fog end, Light.SetFog)
    toggle(sLight, "Fullbright", function() return Light.FB end, Light.SetFB)
    sLight:CreateSection("Colors")
    for _, d in ipairs({
        { "Ambient", "Ambient" }, { "Outdoor Ambient", "OutdoorAmbient" }, { "Fog Color", "FogColor" },
        { "Shift Top", "ColorShift_Top" }, { "Shift Bottom", "ColorShift_Bottom" },
    }) do
        color(sLight, d[1], function() return Lighting[d[2]] end, function(c) Light.Set(d[2], c) end)
    end
    sLight:CreateSection("Atmosphere")
    for _, d in ipairs({ { "Density", 0, 1, 0.395, 0.01 }, { "Offset", 0, 1, 0, 0.01 }, { "Haze", 0, 10, 0, 0.1 }, { "Glare", 0, 10, 0, 0.1 } }) do
        slider(sLight, d[1], d[2], d[3], d[5], function() return Vis.RP(Sky.CurAtm(), d[1], d[4]) end, function(v) Light.SetAtm(d[1], v) end)
    end
    color(sLight, "Atmosphere Color", function() return Vis.RP(Sky.CurAtm(), "Color", Color3.fromRGB(199, 170, 107)) end, function(c) Light.SetAtm("Color", c) end)
    color(sLight, "Atmosphere Decay", function() return Vis.RP(Sky.CurAtm(), "Decay", Color3.fromRGB(92, 60, 13)) end, function(c) Light.SetAtm("Decay", c) end)
    sLight:CreateButton({
        Name = "Restore Lighting", ButtonText = "Restore",
        Callback = function()
            Light.Restore()
            Vis.Sync()
        end,
    })
    local function effectBlock(title, key, label, sliders)
        sFx:CreateSection(title)
        toggle(sFx, label, function() return Fx.On[key] end, function(v) Fx.SetEffect(key, v) end)
        for _, d in ipairs(sliders) do
            slider(sFx, d[1], d[2], d[3], d[5], function() return Fx.EV[key][d[4]] end, function(v) Fx.SetEV(key, d[4], v) end)
        end
    end
    effectBlock("Bloom", "bloom", "Bloom", { { "Bloom Intensity", 0, 3, "Intensity", 0.05 }, { "Bloom Size", 0, 56, "Size", 1 }, { "Bloom Threshold", 0, 4, "Threshold", 0.05 } })
    effectBlock("Blur", "blur", "Blur", { { "Blur Size", 0, 56, "Size", 1 } })
    effectBlock("Sun rays", "rays", "Sun Rays", { { "Rays Intensity", 0, 1, "Intensity", 0.01 }, { "Rays Spread", 0, 1, "Spread", 0.01 } })
    effectBlock("Depth of field", "dof", "Depth of Field", {
        { "Far Intensity", 0, 1, "FarIntensity", 0.01 }, { "Focus Distance", 0, 200, "FocusDistance", 1 }, { "Focus Radius", 0, 100, "InFocusRadius", 1 },
    })
    sFx:CreateSection("Color")
    for _, d in ipairs({ { "Color Brightness", -0.5, 0.5, "Brightness", 0.01 }, { "Contrast", -1, 1, "Contrast", 0.05 }, { "Saturation", -1, 1, "Saturation", 0.05 } }) do
        slider(sFx, d[1], d[2], d[3], d[5], function() return Fx.CV[d[4]] end, function(v) Fx.SetCC(d[4], v) end)
    end
    color(sFx, "Tint", function() return Fx.CV.TintColor end, function(c) Fx.SetCC("TintColor", c) end)
    sFx:CreateSection("Color presets")
    for _, d in ipairs(Fx.ColorPresets) do
        sFx:CreateButton({
            Name = d[1], ButtonText = "Apply",
            Callback = function()
                Fx.SetCC("Brightness", d[2])
                Fx.SetCC("Contrast", d[3])
                Fx.SetCC("Saturation", d[4])
                Fx.SetCC("TintColor", d[5])
                Vis.Note("Visuals", d[1] .. " applied", "Success")
                Vis.Sync()
            end,
        })
    end
    sFx:CreateSection("Look presets")
    for _, d in ipairs(Fx.Looks) do
        sFx:CreateButton({ Name = d.n, ButtonText = "Apply", Callback = function() Fx.ApplyLook(d) end })
    end
    sFx:CreateSection("Vignette")
    savedToggle(sFx, "Vignette", "fx.vignette", function() return Fx.Vig.On end, Fx.SetVignette)
    savedSlider(sFx, "Vignette Strength", "fx.vignette.strength", 0, 1, 0.05, 0.6, function() return Fx.Vig.Strength end, function(v)
        Fx.Vig.Strength = v
        Fx.VFix()
    end)
    do
        local c = visual(sFx:CreateColorPicker({
            Name = "Vignette Color", Default = Color3.new(0, 0, 0), Flag = "fx.vignette.color",
            Callback = function(col)
                Fx.Vig.Color = col
                Fx.VFix()
            end,
        }))
        Vis.AddSync(function() c:Set(Fx.Vig.Color, true) end)
    end
    sFx:CreateSection("Motion blur")
    savedToggle(sFx, "Motion Blur", "fx.mb", function() return Fx.MB.On end, Fx.SetMB)
    savedSlider(sFx, "Blur Strength", "fx.mb.strength", 0.2, 3, 0.1, 1, function() return Fx.MB.Strength end, function(v) Fx.MB.Strength = v end)
    sFx:CreateSection("Camera")
    savedToggle(sFx, "Custom FOV", "fx.fov", function() return Fx.FOV.On end, Fx.SetFOV)
    savedSlider(sFx, "Field of View", "fx.fov.value", 30, 120, 1, clamp(round(Fx.FOV.Val), 30, 120), function() return clamp(Fx.FOV.Val, 30, 120) end, function(v) Fx.FOV.Val = v end)
    sFx:CreateButton({
        Name = "Reset Effects", ButtonText = "Reset",
        Callback = function()
            Fx.Reset()
            Vis.Sync()
        end,
    })
    sFont:CreateSection("Target")
    visual(sFont:CreateToggle({ Name = "Game Text", Default = true, Flag = "font.game", Callback = function(v) Fonts.SetGame(v) end }))
    visual(sFont:CreateToggle({ Name = "Menu Text (this window)", Default = true, Flag = "font.menu", Callback = function(v) Fonts.SetMenu(v) end }))
    sFont:CreateSection("Built-in font")
    local fontNames = { "Default (game)" }
    for _, i in ipairs(Fonts.Items) do fontNames[#fontNames + 1] = i.Name end
    local fontDrop = sFont:CreateDropdown({
        Name = "Font", Options = fontNames, Default = "Default (game)",
        Callback = function(name)
            if name == "Default (game)" then
                Fonts.Set(nil)
            else
                Fonts.Set({ e = Enum.Font[name], k = "Enum:" .. name })
            end
        end,
    })
    local activePara = sFont:CreateParagraph({ Title = "Active font", Content = "Default (game)" })
    Vis.AddSync(function()
        local key = Fonts.Key
        activePara:Set(nil, key and (key:gsub("^%a+:", "")) or "Default (game)")
        local n = key and key:match("^Enum:(.+)$")
        fontDrop:Set(n or "Default (game)", true)
    end)
    sFont:CreateSection("Custom font")
    local fontBox = sFont:CreateTextbox({ Name = "Font name or ID", Placeholder = "e.g. Bangers or 12187370928" })
    sFont:CreateButton({
        Name = "Add and apply", ButtonText = "Add", Style = "Primary",
        Callback = function()
            local val = Vis.Trim(fontBox:Get())
            task.spawn(function()
                local sp = Fonts.Parse(val, true)
                if not sp then
                    Vis.Note("Fonts", "Font not found.", "Warning")
                    return
                end
                if sp.f then
                    local exists = false
                    for _, e in ipairs(Fonts.Saved) do
                        if e.Value == val then exists = true end
                    end
                    if not exists then table.insert(Fonts.Saved, { Name = val, Value = val }) end
                end
                fontBox:Set("", true)
                Fonts.Set(sp)
                Vis.RebuildLists()
            end)
        end,
    })
    local savedFonts = sFont:CreateGroup()
    sFont:CreateButton({
        Name = "Default font", ButtonText = "Reset", Style = "Danger",
        Callback = function() Fonts.Set(nil) end,
    })
    function Vis.RebuildLists()
        clearGroup(savedSkies)
        if #Sky.Saved == 0 then noteRow(savedSkies, "No saved skies yet. Skies you add above appear here.") end
        for _, e in ipairs(Sky.Saved) do
            actionRow(savedSkies, e.Name, {
                { t = "Apply", f = function() Sky.Apply(e) end },
                { t = "X", w = 34, s = "Danger", f = function()
                    local i = table.find(Sky.Saved, e)
                    if i then table.remove(Sky.Saved, i) end
                    Config.Touch()
                    Vis.RebuildLists()
                end },
            })
        end
        clearGroup(localSkies)
        if not Sky.HasLocal then
            noteRow(localSkies, "This executor has no local file support (listfiles / getcustomasset).")
        else
            if not Sky.Local then Sky.ScanLocal() end
            if #Sky.Local == 0 then
                noteRow(localSkies, "Put sky folders in RELAX/Skies: 6 images whose names end in _bk _dn _ft _lf _rt _up.")
            end
            for _, e in ipairs(Sky.Local) do
                actionRow(localSkies, e.n, { { t = "Apply", f = function() Sky.ApplyLocal(e) end } })
            end
        end
        clearGroup(savedFonts)
        for _, e in ipairs(Fonts.Saved) do
            actionRow(savedFonts, e.Name, {
                { t = "Apply", f = function()
                    local sp = Fonts.Parse(e.Value)
                    if sp then Fonts.Set(sp) else Vis.Note("Fonts", "Font not found.", "Warning") end
                end },
                { t = "X", w = 34, s = "Danger", f = function()
                    local i = table.find(Fonts.Saved, e)
                    if i then table.remove(Fonts.Saved, i) end
                    Config.Touch()
                    Vis.RebuildLists()
                end },
            })
        end
    end
    Vis.RebuildLists()
    tab.OnShow = Vis.Sync
    tab:SelectSubtab("Sky")
end

do
    local C = {
        on = false, m = 1, st = 1, sz = 10, th = 2, tr = 0, c = { 255, 255, 255 },
        ol = true, al = false, rb = false, fl = false, off = 1.75,
    }
    Vis.Cursor = C
    local STYLES = { "Dot", "Ring", "Dot + Ring", "Cross", "Crosshair", "Plus", "Diamond" }
    local canfile = (Caps.FileIO and Caps.CustomAsset ~= nil) and true or false
    local cg = Vis.Overlay("Crosshair", 4)
    cg.Enabled = false
    local box = new("Frame", {
        BackgroundTransparency = 1, Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromOffset(0, 0), Parent = cg,
    })
    local els = {}
    local curl
    local ours = {}
    local flon = false
    local hid, ocur = false, true
    local pvt = 0
    local regenTok = 0
    local ciCreated, ciOrig = false, nil
    local function paint(c)
        for _, e in ipairs(els) do
            if e.k == "f" then e.o.BackgroundColor3 = c else e.o.Color = c end
        end
    end
    local function fr(w, h, x, y, round)
        local f = Instance.new("Frame")
        f.AnchorPoint = Vector2.new(0.5, 0.5)
        f.Size = UDim2.fromOffset(w, h)
        f.Position = UDim2.fromOffset(x, y)
        f.BorderSizePixel = 0
        f.BackgroundTransparency = C.tr
        if round then
            local u = Instance.new("UICorner")
            u.CornerRadius = UDim.new(1, 0)
            u.Parent = f
        end
        if C.ol then
            local k = Instance.new("UIStroke")
            k.Color = Color3.new(0, 0, 0)
            k.Thickness = 1
            k.Transparency = math.min(1, C.tr + 0.2)
            k.Parent = f
        end
        f.Parent = box
        table.insert(els, { k = "f", o = f })
    end
    local function ring(d, round)
        local f = Instance.new("Frame")
        f.AnchorPoint = Vector2.new(0.5, 0.5)
        f.Size = UDim2.fromOffset(d, d)
        f.Position = UDim2.fromOffset(0, 0)
        f.BackgroundTransparency = 1
        f.BorderSizePixel = 0
        if round then
            local u = Instance.new("UICorner")
            u.CornerRadius = UDim.new(1, 0)
            u.Parent = f
        end
        local k = Instance.new("UIStroke")
        k.Thickness = C.th
        k.Transparency = C.tr
        k.Parent = f
        f.Parent = box
        table.insert(els, { k = "s", o = k })
        return f
    end
    local function build()
        box:ClearAllChildren()
        els = {}
        local sz, th, st = C.sz, C.th, C.st
        if st == 1 then
            local d = math.max(2, sz * 0.5)
            fr(d, d, 0, 0, true)
        elseif st == 2 then
            ring(sz, true)
        elseif st == 3 then
            ring(sz, true)
            fr(th + 2, th + 2, 0, 0, true)
        elseif st == 4 or st == 5 then
            local g, l = sz * 0.35, sz * 0.65
            fr(l, th, -(g + l / 2), 0)
            fr(l, th, g + l / 2, 0)
            fr(th, l, 0, -(g + l / 2))
            fr(th, l, 0, g + l / 2)
            if st == 5 then fr(th + 1, th + 1, 0, 0, true) end
        elseif st == 6 then
            fr(sz * 1.6, th, 0, 0)
            fr(th, sz * 1.6, 0, 0)
        else
            ring(sz * 0.8, false).Rotation = 45
        end
        paint(Color3.fromRGB(C.c[1], C.c[2], C.c[3]))
    end
    build()
    local crct
    local function crc32(str)
        if not crct then
            crct = {}
            for i = 0, 255 do
                local x = i
                for _ = 1, 8 do
                    if bit32.band(x, 1) == 1 then
                        x = bit32.bxor(bit32.rshift(x, 1), 0xEDB88320)
                    else
                        x = bit32.rshift(x, 1)
                    end
                end
                crct[i] = x
            end
        end
        local x = 0xFFFFFFFF
        for i = 1, #str do
            x = bit32.bxor(crct[bit32.band(bit32.bxor(x, string.byte(str, i)), 255)], bit32.rshift(x, 8))
        end
        return bit32.bxor(x, 0xFFFFFFFF)
    end
    local function u32(n)
        return string.char(bit32.band(bit32.rshift(n, 24), 255), bit32.band(bit32.rshift(n, 16), 255), bit32.band(bit32.rshift(n, 8), 255), bit32.band(n, 255))
    end
    local function chunk(t, d) return u32(#d) .. t .. d .. u32(crc32(t .. d)) end
    local function makepng(tok)
        local N, SS = 96, 3
        local half = N / 2
        local sz, th, st = C.sz, C.th, C.st
        local fns = {}
        local function circ(r)
            table.insert(fns, function(x, y) return math.sqrt(x * x + y * y) - r end)
        end
        local function annulus(rm, w)
            table.insert(fns, function(x, y) return math.abs(math.sqrt(x * x + y * y) - rm) - w / 2 end)
        end
        local function bx(cx, cy, hx, hy)
            table.insert(fns, function(x, y)
                local qx, qy = math.abs(x - cx) - hx, math.abs(y - cy) - hy
                local ox, oy = math.max(qx, 0), math.max(qy, 0)
                return math.sqrt(ox * ox + oy * oy) + math.min(math.max(qx, qy), 0)
            end)
        end
        if st == 1 then
            circ(math.max(1, sz * 0.25))
        elseif st == 2 then
            annulus(sz / 2 - th / 2, th)
        elseif st == 3 then
            annulus(sz / 2 - th / 2, th)
            circ((th + 2) / 2)
        elseif st == 4 or st == 5 then
            local g, l = sz * 0.35, sz * 0.65
            bx(-(g + l / 2), 0, l / 2, th / 2)
            bx(g + l / 2, 0, l / 2, th / 2)
            bx(0, -(g + l / 2), th / 2, l / 2)
            bx(0, g + l / 2, th / 2, l / 2)
            if st == 5 then circ((th + 1) / 2) end
        elseif st == 6 then
            bx(0, 0, sz * 0.8, th / 2)
            bx(0, 0, th / 2, sz * 0.8)
        else
            table.insert(fns, function(x, y) return math.abs((math.abs(x) + math.abs(y)) * 0.70711 - sz * 0.4) - th / 2 end)
        end
        local base = 1 - C.tr
        local r0, g0, b0 = C.c[1], C.c[2], C.c[3]
        local rows = {}
        for py = 0, N - 1 do
            local row = { string.char(0) }
            for px = 0, N - 1 do
                local sa, sr, sg, sb = 0, 0, 0, 0
                for iy = 0, SS - 1 do
                    for ix = 0, SS - 1 do
                        local x = px + (ix + 0.5) / SS - half
                        local y = py + (iy + 0.5) / SS - half
                        local d = 1e9
                        for _, f in ipairs(fns) do
                            local v = f(x, y)
                            if v < d then d = v end
                        end
                        if d <= 0 then
                            sa += base
                            sr += r0 * base
                            sg += g0 * base
                            sb += b0 * base
                        elseif C.ol and d <= 1 then
                            sa += base * 0.85
                        end
                    end
                end
                if sa > 0 then
                    row[#row + 1] = string.char(math.floor(sr / sa + 0.5), math.floor(sg / sa + 0.5), math.floor(sb / sa + 0.5), math.floor(sa / (SS * SS) * 255 + 0.5))
                else
                    row[#row + 1] = string.char(0, 0, 0, 0)
                end
            end
            rows[#rows + 1] = table.concat(row)
            if py % 8 == 7 then
                task.wait()
                if tok ~= regenTok or Hub.Destroyed then return nil end
            end
        end
        local raw = table.concat(rows)
        local a, b = 1, 0
        for i = 1, #raw do
            a = (a + string.byte(raw, i)) % 65521
            b = (b + a) % 65521
        end
        local ln = #raw
        local nl = 65535 - ln
        local z = string.char(120, 1, 1, ln % 256, math.floor(ln / 256), nl % 256, math.floor(nl / 256)) .. raw .. u32(b * 65536 + a)
        return string.char(137, 80, 78, 71, 13, 10, 26, 10)
            .. chunk("IHDR", u32(N) .. u32(N) .. string.char(8, 6, 0, 0, 0))
            .. chunk("IDAT", z)
            .. chunk("IEND", "")
    end
    local function genurl(tok)
        if not canfile then return nil end
        local key = table.concat({ C.st, C.sz, C.th, math.floor(C.tr * 100 + 0.5), C.c[1], C.c[2], C.c[3], C.ol and 1 or 0 }, "_")
        Vis.EnsureDir("RELAX/cache")
        local path = "RELAX/cache/cursor_" .. key .. ".png"
        local ok, url = pcall(function()
            if not Caps.IsFile(path) then
                local png = makepng(tok)
                if not png then error("superseded") end
                Caps.WriteFile(path, png)
            end
            return Caps.CustomAsset(path)
        end)
        if ok and type(url) == "string" and url ~= "" then return url end
        return nil
    end
    local function setci(url)
        local ps = LocalPlayer:FindFirstChild("PlayerScripts")
        local pm = ps and ps:FindFirstChild("PlayerModule")
        local cm = pm and pm:FindFirstChild("CameraModule")
        local m = cm and cm:FindFirstChild("MouseLockController")
        if not m then return end
        local v = m:FindFirstChild("CursorImage")
        if url then
            if not (v and v:IsA("StringValue")) then
                if v then v:Destroy() end
                v = Instance.new("StringValue")
                v.Name = "CursorImage"
                v.Parent = m
                ciCreated = true
            elseif not ciCreated and ciOrig == nil then
                ciOrig = v.Value
            end
            v.Value = url
        elseif v then
            if ciCreated then
                v:Destroy()
            elseif ciOrig ~= nil then
                v.Value = ciOrig
            end
            ciCreated = false
            ciOrig = nil
        end
    end
    local function sysapply()
        if C.on and C.m == 1 and curl then setci(curl) else setci(nil) end
    end
    local function regen(now)
        regenTok += 1
        local id = regenTok
        local function go()
            curl = nil
            if C.on and C.m == 1 then
                curl = genurl(id)
                if id ~= regenTok or Hub.Destroyed then return end
                if curl then ours[curl] = true end
            end
            sysapply()
            build()
        end
        if now then
            task.spawn(go)
        else
            task.delay(0.35, function()
                if id == regenTok and not Hub.Destroyed then go() end
            end)
        end
    end
    local function showcur()
        if hid then
            hid = false
            UserInputService.MouseIconEnabled = ocur
        end
    end
    local function flset(on)
        local was = flon
        flon = on
        if on or not was then return end
        local ch = LocalPlayer.Character
        local hum = ch and ch:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.AutoRotate = true
            hum.CameraOffset = Vector3.new(0, 0, 0)
        end
        if UserInputService.MouseBehavior == Enum.MouseBehavior.LockCenter then
            UserInputService.MouseBehavior = Enum.MouseBehavior.Default
        end
    end
    local function forceupd()
        if not (C.fl and flon) then return end
        local ch = LocalPlayer.Character
        local hum = ch and ch:FindFirstChildOfClass("Humanoid")
        if Win.Visible then
            UserInputService.MouseBehavior = Enum.MouseBehavior.Default
            if hum then hum.AutoRotate = true end
            return
        end
        UserInputService.MouseBehavior = Enum.MouseBehavior.LockCenter
        local root = ch and ch:FindFirstChild("HumanoidRootPart")
        local cam = workspace.CurrentCamera
        if hum and root and cam and hum.Health > 0 and not hum.Sit then
            hum.AutoRotate = false
            hum.CameraOffset = hum.CameraOffset:Lerp(Vector3.new(C.off, 0, 0), 0.2)
            local lv = cam.CFrame.LookVector
            root.CFrame = CFrame.new(root.Position) * CFrame.Angles(0, math.atan2(-lv.X, -lv.Z), 0)
        end
    end
    local function update()
        if Hub.Destroyed then return end
        if not (C.on or flon or hid or cg.Enabled or os.clock() < pvt or ours[UserInputService.MouseIcon]) then return end
        forceupd()
        local locked = UserInputService.MouseBehavior == Enum.MouseBehavior.LockCenter
        local sys = C.on and C.m == 1 and curl ~= nil
        local ov = C.on and not sys
        if sys and locked and (flon or UserInputService.MouseIcon ~= "") then
            if UserInputService.MouseIcon ~= curl then UserInputService.MouseIcon = curl end
        end
        if not locked and ours[UserInputService.MouseIcon] and os.clock() > pvt then UserInputService.MouseIcon = "" end
        local prev = (not curl) and os.clock() < pvt
        local want = prev or (ov and (locked or C.al) and (locked or not Win.Visible))
        if want then
            if not cg.Enabled then cg.Enabled = true end
            if C.rb then paint(Color3.fromHSV((os.clock() * 0.25) % 1, 0.8, 1)) end
        elseif cg.Enabled then
            cg.Enabled = false
        end
        if want and locked then
            if not hid then
                hid = true
                ocur = UserInputService.MouseIconEnabled
            end
            if UserInputService.MouseIconEnabled then UserInputService.MouseIconEnabled = false end
        else
            showcur()
        end
    end
    Hub.Maid:Give(RunService.RenderStepped:Connect(update))
    Hub.Maid:Give(UserInputService.InputBegan:Connect(function(i, processed)
        if processed or Hub.Destroyed then return end
        if C.fl and i.KeyCode == Enum.KeyCode.LeftShift then
            flset(not flon)
            Vis.Note("Shift lock", flon and "Shift lock on" or "Shift lock off", "Info")
        end
    end))
    Hub.Maid:Give(function()
        flset(false)
        setci(nil)
        cg.Enabled = false
        showcur()
        if ours[UserInputService.MouseIcon] then UserInputService.MouseIcon = "" end
    end)
    local tab = Win:CreateTab("Cursor", "target")
    local all = {}
    local function reg(c)
        all[#all + 1] = c
        return c
    end
    local function preview()
        pvt = os.clock() + 2
        if curl then UserInputService.MouseIcon = curl end
    end
    tab:CreateSection("Custom cursor")
    reg(visual(tab:CreateToggle({
        Name = "Enable", Default = false, Flag = "cursor.on",
        Callback = function(v)
            C.on = v
            regen(true)
        end,
    })))
    reg(visual(tab:CreateDropdown({
        Name = "Mode", Options = { "System cursor", "Overlay (GUI)" }, Default = "System cursor", Flag = "cursor.mode",
        Callback = function(v)
            C.m = (v == "System cursor") and 1 or 2
            regen(true)
        end,
    })))
    tab:CreateParagraph({
        Title = "System cursor vs overlay",
        Content = canfile
            and "System cursor draws a real PNG cursor (needs file support, made once and cached). Overlay draws the crosshair as UI in the middle of the screen."
            or "This executor has no file / custom asset support, so the overlay crosshair is used instead of a system cursor.",
    })
    tab:CreateButton({
        Name = "Preview for 3 seconds", ButtonText = "Show",
        Callback = function()
            pvt = os.clock() + 3
            if curl then UserInputService.MouseIcon = curl end
        end,
    })
    tab:CreateSection("Shift lock")
    reg(visual(tab:CreateToggle({
        Name = "Force Shift Lock (press Left Shift)", Default = false, Flag = "cursor.shiftlock",
        Callback = function(v)
            C.fl = v
            if not v then flset(false) end
        end,
    })))
    reg(visual(tab:CreateSlider({
        Name = "Camera Offset", Min = 0, Max = 4, Default = 1.75, Increment = 0.25, Flag = "cursor.offset",
        Callback = function(v) C.off = v end,
    })))
    tab:CreateSection("Style")
    reg(visual(tab:CreateDropdown({
        Name = "Style", Options = STYLES, Default = "Dot", Flag = "cursor.style",
        Callback = function(v)
            C.st = table.find(STYLES, v) or 1
            regen(true)
            preview()
        end,
    })))
    tab:CreateSection("Look")
    reg(visual(tab:CreateSlider({ Name = "Size", Min = 4, Max = 40, Default = 10, Increment = 1, Flag = "cursor.size", Callback = function(v) C.sz = v; regen() end })))
    reg(visual(tab:CreateSlider({ Name = "Thickness", Min = 1, Max = 6, Default = 2, Increment = 1, Flag = "cursor.thickness", Callback = function(v) C.th = v; regen() end })))
    reg(visual(tab:CreateSlider({ Name = "Transparency", Min = 0, Max = 0.9, Default = 0, Increment = 0.05, Flag = "cursor.transparency", Callback = function(v) C.tr = v; regen() end })))
    reg(visual(tab:CreateColorPicker({
        Name = "Color", Default = Color3.new(1, 1, 1), Flag = "cursor.color",
        Callback = function(c)
            C.c = { math.round(c.R * 255), math.round(c.G * 255), math.round(c.B * 255) }
            regen()
        end,
    })))
    reg(visual(tab:CreateToggle({ Name = "Outline", Default = true, Flag = "cursor.outline", Callback = function(v) C.ol = v; regen() end })))
    reg(visual(tab:CreateToggle({ Name = "Always Show (overlay mode)", Default = false, Flag = "cursor.always", Callback = function(v) C.al = v end })))
    reg(visual(tab:CreateToggle({
        Name = "Rainbow (overlay mode)", Default = false, Flag = "cursor.rainbow",
        Callback = function(v)
            C.rb = v
            if not v then paint(Color3.fromRGB(C.c[1], C.c[2], C.c[3])) end
        end,
    })))
    tab:CreateButton({
        Name = "Restore cursor settings", ButtonText = "Reset", Style = "Danger",
        Callback = function()
            for _, c in ipairs(all) do c:Set(c.Default) end
            regen(true)
            Vis.Note("Cursor", "Cursor settings restored", "Info")
        end,
    })
end

do
    local Servers = { List = {}, Busy = false, Pages = 2, MinFree = 1, MaxPing = 0, MaxPl = 0, Sort = "Ping", TpList = nil, TpI = 0 }
    local function httpGet(url)
        if Caps.Request then
            local ok, r = pcall(Caps.Request, { Url = url, Method = "GET" })
            if ok and type(r) == "table" then
                if r.StatusCode == 200 then return r.Body end
                return nil, r.StatusCode
            end
        end
        local ok, b = pcall(HttpService.GetAsync, HttpService, url)
        if ok and type(b) == "string" then return b end
        return nil, "nohttp"
    end
    local function fetch()
        local out, cursor, code = {}, "", nil
        for p = 1, Servers.Pages do
            local url = "https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&excludeFullGames=true&limit=100"
            if cursor ~= "" then url = url .. "&cursor=" .. HttpService:UrlEncode(cursor) end
            local body, c = httpGet(url)
            if not body then
                code = c
                break
            end
            local ok, d = pcall(HttpService.JSONDecode, HttpService, body)
            if not ok or type(d) ~= "table" or type(d.data) ~= "table" then
                code = "bad"
                break
            end
            for _, v in ipairs(d.data) do
                if type(v) == "table" and v.id ~= game.JobId and type(v.playing) == "number" and type(v.maxPlayers) == "number"
                    and v.maxPlayers - v.playing >= Servers.MinFree then
                    local pn = tonumber(v.ping)
                    if (Servers.MaxPing <= 0 or (pn and pn <= Servers.MaxPing)) and (Servers.MaxPl <= 0 or v.playing <= Servers.MaxPl) then
                        table.insert(out, { id = v.id, ping = pn, fps = tonumber(v.fps), playing = v.playing, max = v.maxPlayers })
                    end
                end
            end
            if type(d.nextPageCursor) ~= "string" or d.nextPageCursor == "" then break end
            cursor = d.nextPageCursor
            if p < Servers.Pages then task.wait(0.6) end
        end
        return out, code
    end
    local function sortList(l, m)
        local out = {}
        for _, v in ipairs(l or {}) do
            if (m ~= "ping" or v.ping) and (m ~= "fps" or v.fps) then table.insert(out, v) end
        end
        if m == "random" then
            for i = #out, 2, -1 do
                local j = math.random(i)
                out[i], out[j] = out[j], out[i]
            end
        else
            table.sort(out, function(a, b)
                if m == "players" then return a.playing < b.playing end
                if m == "fps" then return a.fps > b.fps end
                if a.ping == b.ping then return a.playing < b.playing end
                return a.ping < b.ping
            end)
        end
        return out
    end
    local function tpgo()
        Servers.TpI += 1
        local v = Servers.TpList and Servers.TpList[Servers.TpI]
        if not v or Servers.TpI > 6 then
            Servers.TpList = nil
            Servers.Busy = false
            Vis.Note("Servers", "No server available.", "Warning")
            return
        end
        Vis.Note("Servers", "Joining " .. (v.ping and (math.floor(v.ping + 0.5) .. " ms") or "server") .. "...", "Info")
        local ok = pcall(function() TeleportService:TeleportToPlaceInstance(game.PlaceId, v.id, LocalPlayer) end)
        if not ok then
            tpgo()
            return
        end
        task.delay(12, function()
            Servers.Busy = false
            Servers.TpList = nil
        end)
    end
    Hub.Maid:Give(TeleportService.TeleportInitFailed:Connect(function(plr)
        if plr == LocalPlayer and not Hub.Destroyed and Servers.TpList then tpgo() end
    end))
    local render
    local function hop(mode, listOnly)
        if Servers.Busy then return end
        Servers.Busy = true
        Vis.Note("Servers", "Scanning servers...", "Info")
        task.spawn(function()
            local found, code = fetch()
            if Hub.Destroyed then return end
            if #found == 0 then
                Servers.Busy = false
                if code == 429 then
                    Vis.Note("Servers", "Rate limited, try again later.", "Warning")
                elseif code == "nohttp" then
                    Vis.Note("Servers", "This executor has no HTTP support.", "Warning")
                elseif Servers.MaxPing > 0 then
                    Vis.Note("Servers", "No server under " .. Servers.MaxPing .. " ms.", "Warning")
                else
                    Vis.Note("Servers", "No server found.", "Warning")
                end
                return
            end
            if listOnly then
                Servers.List = found
                Servers.Busy = false
                Vis.Note("Servers", #found .. " servers found.", "Success")
                render()
                return
            end
            local l = sortList(found, mode)
            if #l == 0 then
                Servers.Busy = false
                Vis.Note("Servers", "Servers have no " .. mode .. " data.", "Warning")
                return
            end
            Servers.TpList = l
            Servers.TpI = 0
            tpgo()
        end)
    end
    local tab = Win:CreateTab("Servers", "globe")
    tab:CreateSection("Current server")
    local info = Kit.InfoCard(tab)
    local rPing = Kit.InfoRow(info, "Ping")
    local rPlayers = Kit.InfoRow(info, "Players")
    local rJob = Kit.InfoRow(info, "Job ID", function()
        if game.JobId == "" then
            Vis.Note("Job ID", "No Job ID in a local / Studio session.", "Info")
        else
            copyText(game.JobId, "Job ID")
        end
    end)
    local function refreshInfo()
        local ping = getPing()
        rPing.Text = ping and (math.floor(ping + 0.5) .. " ms") or "N/A"
        rPing.TextColor3 = pingColor(ping)
        rPlayers.Text = #Players:GetPlayers() .. " / " .. Players.MaxPlayers
        rJob.Text = game.JobId ~= "" and (string.sub(game.JobId, 1, 8) .. "...") or "N/A (local session)"
    end
    refreshInfo()
    tab.OnShow = refreshInfo
    addJob("servers.info", 2, function()
        if Win.Current == tab then refreshInfo() end
    end)
    tab:CreateButton({
        Name = "Rejoin this server", ButtonText = "Rejoin", Icon = "loop",
        Callback = function()
            Vis.Note("Servers", "Rejoining...", "Info")
            Servers.TpList = nil
            pcall(function() TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer) end)
        end,
    })
    tab:CreateSection("Quick hop")
    tab:CreateButton({ Name = "Lowest ping", ButtonText = "Hop", Style = "Primary", Callback = function() hop("ping") end })
    tab:CreateButton({ Name = "Fewest players", ButtonText = "Hop", Callback = function() hop("players") end })
    tab:CreateButton({ Name = "Highest FPS", ButtonText = "Hop", Callback = function() hop("fps") end })
    tab:CreateButton({ Name = "Random server", ButtonText = "Hop", Callback = function() hop("random") end })
    tab:CreateSection("Join by ID")
    local jobBox = tab:CreateTextbox({ Name = "Job ID", Placeholder = "paste a Job ID" })
    tab:CreateButton({
        Name = "Join this Job ID", ButtonText = "Join",
        Callback = function()
            local id = Vis.Trim(jobBox:Get())
            if not id:match("^[%w%-]+$") then
                Vis.Note("Servers", "Invalid Job ID.", "Warning")
                return
            end
            if Servers.Busy then return end
            Servers.Busy = true
            Servers.TpList = { { id = id } }
            Servers.TpI = 0
            tpgo()
        end,
    })
    tab:CreateSection("Filters")
    tab:CreateSlider({ Name = "Pages to Scan", Min = 1, Max = 8, Default = 2, Increment = 1, Callback = function(v) Servers.Pages = v end })
    tab:CreateSlider({ Name = "Min Free Slots", Min = 1, Max = 10, Default = 1, Increment = 1, Callback = function(v) Servers.MinFree = v end })
    tab:CreateSlider({ Name = "Max Ping (0 = off)", Min = 0, Max = 400, Default = 0, Increment = 10, Callback = function(v) Servers.MaxPing = v end })
    tab:CreateSlider({ Name = "Max Players (0 = off)", Min = 0, Max = 100, Default = 0, Increment = 1, Callback = function(v) Servers.MaxPl = v end })
    tab:CreateSection("Server list")
    tab:CreateButton({ Name = "Scan servers", ButtonText = "Scan", Icon = "search", Callback = function() hop("ping", true) end })
    tab:CreateDropdown({
        Name = "Sort list by", Options = { "Ping", "Players", "FPS" }, Default = "Ping",
        Callback = function(v)
            Servers.Sort = v
            render()
        end,
    })
    local listHost = tab:CreateGroup()
    render = function()
        clearGroup(listHost)
        if #Servers.List == 0 then
            noteRow(listHost, "No scan yet. Press Scan servers.")
            return
        end
        local m = ({ Ping = "ping", Players = "players", FPS = "fps" })[Servers.Sort] or "ping"
        local shown = sortList(Servers.List, m)
        if #shown == 0 then noteRow(listHost, "No server has " .. m .. " data.") end
        for i = 1, math.min(#shown, 12) do
            local v = shown[i]
            actionRow(listHost,
                (v.ping and (math.floor(v.ping + 0.5) .. " ms") or "? ms") .. "  |  " .. v.playing .. "/" .. v.max .. "  |  "
                    .. (v.fps and (math.floor(v.fps + 0.5) .. " fps") or "? fps"),
                { { t = "Join", w = 64, s = "Primary", f = function()
                    if Servers.Busy then return end
                    Servers.Busy = true
                    Servers.TpList = { v }
                    Servers.TpI = 0
                    tpgo()
                end } })
        end
    end
    render()
end

do
    local DEFAULT_INVITE = "rAnMe9pN2D"
    local invite = DEFAULT_INVITE
    local para
    local function code(v)
        v = Vis.Trim(v)
        return v:match("discord%.gg/([%w%-_]+)") or v:match("discord%.com/invite/([%w%-_]+)")
            or v:match("discordapp%.com/invite/([%w%-_]+)") or (v:match("^[%w%-_]+$") and v) or nil
    end
    local function refresh()
        if para then para:Set(nil, invite ~= "" and ("discord.gg/" .. invite) or "No invite set.") end
    end
    local function join()
        if invite == "" then return end
        if Caps.Request then
            local ok, r = pcall(Caps.Request, {
                Url = "http://127.0.0.1:6463/rpc?v=1", Method = "POST",
                Headers = { ["Content-Type"] = "application/json", ["Origin"] = "https://discord.com" },
                Body = HttpService:JSONEncode({ cmd = "INVITE_BROWSER", args = { code = invite }, nonce = HttpService:GenerateGUID(false) }),
            })
            if ok and type(r) == "table" and (r.StatusCode == 200 or r.Success) then
                Vis.Note("Discord", "Opening Discord...", "Success")
                return
            end
        end
        if Caps.Clipboard and pcall(Caps.Clipboard, "https://discord.gg/" .. invite) then
            Vis.Note("Discord", "Discord app not found, the link was copied.", "Info")
        else
            copyText("https://discord.gg/" .. invite, "Discord invite")
        end
    end
    function Hub.BuildCommunity(tab)
        tab:CreateSection("Community")
        para = tab:CreateParagraph({ Title = "Discord", Content = "discord.gg/" .. invite })
        tab:CreateButton({ Name = "Join Discord", ButtonText = "Join", Style = "Primary", Callback = function() task.spawn(join) end })
        tab:CreateButton({ Name = "Copy invite link", ButtonText = "Copy", Callback = function() copyText("https://discord.gg/" .. invite, "Discord invite") end })
        local box = tab:CreateTextbox({ Name = "Invite link or code", Placeholder = "discord.gg/..." })
        tab:CreateButton({
            Name = "Save invite", ButtonText = "Save",
            Callback = function()
                local c = code(box:Get())
                if not c then
                    Vis.Note("Discord", "Invalid invite.", "Warning")
                    return
                end
                invite = c
                box:Set("", true)
                refresh()
                Config.Touch()
                Vis.Note("Discord", "Invite saved.", "Success")
            end,
        })
    end
    Config.AddExt("community", {
        Collect = function(d) d.discord = invite end,
        Apply = function(d)
            if type(d.discord) == "string" and d.discord:match("^[%w%-_]+$") then invite = d.discord end
            refresh()
        end,
        Reset = function()
            invite = DEFAULT_INVITE
            refresh()
        end,
    })
end

function Hub.BuildAppearanceExtras(sApp)
    local grad = new("UIGradient", { Parent = Win.AnchorStroke })
    grad.Enabled = false
    local mode = "Solid"
    local rainbow = {}
    for i = 0, 6 do rainbow[#rainbow + 1] = ColorSequenceKeypoint.new(i / 6, Color3.fromHSV(i / 6 % 1, 0.75, 1)) end
    local function render()
        if mode == "Solid" then
            grad.Enabled = false
            Win.AnchorStroke.Color = Palette.Stroke
        else
            grad.Enabled = true
            Win.AnchorStroke.Color = WHITE
            if mode == "RGB" then
                grad.Color = ColorSequence.new(rainbow)
            else
                local a = Palette.Accent
                grad.Color = ColorSequence.new({
                    ColorSequenceKeypoint.new(0, a), ColorSequenceKeypoint.new(0.5, a:Lerp(WHITE, 0.45)), ColorSequenceKeypoint.new(1, a),
                })
            end
        end
    end
    Theme.Watch(Win.Anchor, render)
    sApp:CreateSection("Window border")
    sApp:CreateDropdown({
        Name = "Border Style", Options = { "Solid", "Gradient", "RGB" }, Default = "Solid", Flag = "ui.border",
        Callback = function(v)
            mode = v
            render()
        end,
    })
    addJob("border", 0, function(dt)
        if mode ~= "Solid" then grad.Rotation = (grad.Rotation + 60 * dt) % 360 end
    end)
end

local SettingsApi = {}
local PROFILES_FILE = CONFIG_DIR .. "/profiles.json"
Config.Profiles = { List = { "Default" }, Active = "Default" }
Config.LastJson = {}

local function encodeJson(t)
    local ok, s = pcall(HttpService.JSONEncode, HttpService, t)
    if ok then return s end
    return nil, s
end

function Config.FileFor(name)
    if name == "Default" then return CONFIG_FILE end
    return string.format("%s/profile_%s.json", CONFIG_DIR, (tostring(name):gsub("[^%w%-_]", "_")))
end
function Config.Path() return Config.FileFor(Config.Profiles.Active) end

function Config.ReadJson(path)
    if not Caps.FileIO then return nil end
    local okE, exists = pcall(Caps.IsFile, path)
    if not (okE and exists) then return nil end
    local okR, raw = pcall(Caps.ReadFile, path)
    if not okR or type(raw) ~= "string" then return nil, "read" end
    local okD, data = pcall(HttpService.JSONDecode, HttpService, raw)
    if not okD or type(data) ~= "table" then return nil, "corrupt" end
    return data
end

function Config.Collect()
    local data = { version = 2, flags = {}, window = {}, playlist = {} }
    for flag, comp in pairs(Win.Flags) do
        local ok, v = pcall(comp.Serialize, comp)
        if ok and v ~= nil then data.flags[flag] = v end
    end
    if Theme.AccentOverride then data.accent = Theme.AccentOverride:ToHex() end
    if Theme.BackgroundOverride then data.background = Theme.BackgroundOverride:ToHex() end
    if Win.PosNorm then
        data.window.x, data.window.y = Win.PosNorm.X, Win.PosNorm.Y
    end
    data.window.w, data.window.h = Win.Width, Win.Height
    for _, e in ipairs(Music.Playlist) do
        table.insert(data.playlist, { id = e.Id, title = e.Title, artist = e.Artist })
    end
    for _, ext in ipairs(Config.Ext) do
        if ext.Collect then
            local ok, err = pcall(ext.Collect, data)
            if not ok then warn("[RELAX] config '" .. tostring(ext.Name) .. "': " .. tostring(err)) end
        end
    end
    return data
end

function Config.Apply(data)
    Hub.Loading = true
    local flags = type(data.flags) == "table" and data.flags or {}
    local safe = flags["safe.mode"] == true
    for flag, v in pairs(flags) do
        local comp = Win.Flags[flag]
        if comp and not (safe and comp.Visual) then
            local ok, err = pcall(comp.Deserialize, comp, v)
            if not ok then warn("[RELAX] config '" .. flag .. "': " .. tostring(err)) end
        end
    end
    Theme.AccentOverride, Theme.BackgroundOverride = nil, nil
    if type(data.accent) == "string" then pcall(function() Theme.AccentOverride = Color3.fromHex(data.accent) end) end
    if type(data.background) == "string" then pcall(function() Theme.BackgroundOverride = Color3.fromHex(data.background) end) end
    Theme.Apply()
    SettingsApi.Sync()
    local w = type(data.window) == "table" and data.window or {}
    if type(w.w) == "number" and type(w.h) == "number" then
        Win.Width, Win.Height = clamp(w.w, MIN_W, 1400), clamp(w.h, MIN_H, 1000)
    end
    if type(w.x) == "number" and type(w.y) == "number" then
        Win.PosNorm = Vector2.new(clamp(w.x, 0, 1), clamp(w.y, 0, 1))
    end
    Win.Apply(Win.Visible)
    if type(data.playlist) == "table" then
        Music.Playlist = {}
        for _, e in ipairs(data.playlist) do
            local id = Music.ParseId(type(e) == "table" and e.id or nil)
            if id and not Music.FindInPlaylist(id) then
                table.insert(Music.Playlist, { Id = id, Title = tostring(e.title or ("Audio " .. id)), Artist = tostring(e.artist or ""), Pending = false })
            end
        end
        Music.Index = Music.CurrentId and Music.FindInPlaylist(Music.CurrentId) or nil
        Music.Fire()
    end
    for _, ext in ipairs(Config.Ext) do
        if ext.Apply and not (safe and ext.Visual) then
            local ok, err = pcall(ext.Apply, data)
            if not ok then warn("[RELAX] config '" .. tostring(ext.Name) .. "': " .. tostring(err)) end
        end
    end
    Hub.Loading = false
end

function Config.Save(quiet)
    if not Caps.FileIO then
        if not quiet then
            Notifier.Push({
                Type = "Error", Title = "Save not supported",
                Content = "This executor has no writefile / readfile / isfile. Use Export Configuration to copy your settings instead.",
            })
        end
        return false
    end
    local json, err = encodeJson(Config.Collect())
    if not json then
        if not quiet then Notifier.Push({ Type = "Error", Title = "Save failed", Content = "Could not encode settings: " .. tostring(err) }) end
        return false
    end
    local path = Config.Path()
    if quiet and Config.LastJson[path] == json then return true end
    Vis.EnsureDir(CONFIG_DIR)
    local okW, errW = pcall(Caps.WriteFile, path, json)
    if not okW then
        if not quiet then Notifier.Push({ Type = "Error", Title = "Save failed", Content = tostring(errW) }) end
        return false
    end
    local okR, back = pcall(Caps.ReadFile, path)
    if okR and back == json then
        Config.LastJson[path] = json
        if not quiet then Notifier.Push({ Type = "Success", Title = "Settings saved", Content = "Verified on disk: " .. path }) end
        return true
    end
    if not quiet then Notifier.Push({ Type = "Error", Title = "Save not verified", Content = "The file was written but could not be read back correctly." }) end
    return false
end

function Config.Load(quiet)
    if not Caps.FileIO then
        Notifier.Push({ Type = "Error", Title = "Load not supported", Content = "This executor has no readfile / isfile." })
        return false
    end
    local path = Config.Path()
    local okE, exists = pcall(Caps.IsFile, path)
    if not (okE and exists) then
        if not quiet then
            Notifier.Push({ Type = "Warning", Title = "Load settings", Content = "No saved configuration found yet. Use Save Settings first." })
        end
        return false
    end
    local data, why = Config.ReadJson(path)
    if not data then
        Notifier.Push({
            Type = "Error", Title = "Load failed",
            Content = why == "corrupt" and "The configuration file is corrupted." or "The configuration file could not be read.",
        })
        return false
    end
    Config.Apply(data)
    Notifier.Push({ Type = "Success", Title = "Settings loaded", Content = "Applied " .. path })
    return true
end

function Config.ResetState()
    Hub.Loading = true
    for _, comp in pairs(Win.Flags) do
        if comp.Default ~= nil then pcall(function() comp:Set(comp.Default) end) end
    end
    for _, ext in ipairs(Config.Ext) do
        if ext.Reset then pcall(ext.Reset) end
    end
    Theme.AccentOverride, Theme.BackgroundOverride = nil, nil
    Theme.Apply()
    SettingsApi.Sync()
    Hub.Loading = false
end

function Config.Reset()
    Config.ResetState()
    Win.PosNorm = nil
    Win.Width, Win.Height = 780, 500
    Win.Apply(true)
    Notifier.Push({ Type = "Success", Title = "Settings reset", Content = "All settings are back to their defaults." })
end

function Config.Export()
    local json, err = encodeJson(Config.Collect())
    if not json then
        Notifier.Push({ Type = "Error", Title = "Export failed", Content = tostring(err) })
        return
    end
    if Caps.Clipboard then
        copyText(json, "Configuration")
    elseif Caps.FileIO then
        local path = string.format("%s/export_%s.json", CONFIG_DIR, os.date("%Y%m%d_%H%M%S"))
        Vis.EnsureDir(CONFIG_DIR)
        local ok, e = pcall(Caps.WriteFile, path, json)
        if ok then
            Notifier.Push({ Type = "Success", Title = "Configuration exported", Content = "Written to " .. path })
        else
            Notifier.Push({ Type = "Error", Title = "Export failed", Content = tostring(e) })
        end
    else
        Notifier.Push({ Type = "Warning", Title = "Export fallback", Content = "No clipboard or file API. The configuration is shown in a dialog instead." })
        Win.ShowTextDialog("Export configuration", json)
    end
end

function Config.Import(text)
    text = Vis.Trim(text)
    if text == "" then
        Notifier.Push({ Type = "Warning", Title = "Import", Content = "Paste an exported configuration first." })
        return false
    end
    local ok, data = pcall(HttpService.JSONDecode, HttpService, text)
    if not ok or type(data) ~= "table" or type(data.flags) ~= "table" then
        Notifier.Push({ Type = "Error", Title = "Import failed", Content = "That is not a RELAX configuration." })
        return false
    end
    Config.ResetState()
    Config.Apply(data)
    Config.Save(true)
    Notifier.Push({ Type = "Success", Title = "Configuration imported", Content = "Settings applied." })
    return true
end

function Config.LoadProfiles()
    local d = Config.ReadJson(PROFILES_FILE)
    local P = Config.Profiles
    P.List, P.Active = { "Default" }, "Default"
    if type(d) == "table" then
        local seen = { Default = true }
        for _, p in ipairs(type(d.Profiles) == "table" and d.Profiles or {}) do
            if type(p) == "string" and p:match("^[%w_%-]+$") and #p <= 24 and not seen[p] then
                seen[p] = true
                table.insert(P.List, p)
            end
        end
        if type(d.Active) == "string" and table.find(P.List, d.Active) then P.Active = d.Active end
    end
end

function Config.SaveProfiles()
    if not Caps.FileIO then return end
    local json = encodeJson({ Profiles = Config.Profiles.List, Active = Config.Profiles.Active })
    if json then
        Vis.EnsureDir(CONFIG_DIR)
        pcall(Caps.WriteFile, PROFILES_FILE, json)
    end
end

local function validProfileName(name)
    name = Vis.Trim(name)
    if name == "" or #name > 24 or not name:match("^[%w_%-]+$") then
        Notifier.Push({ Type = "Warning", Title = "Profiles", Content = "Use 1-24 letters, digits, - or _ for a profile name." })
        return nil
    end
    return name
end

function Config.SwitchProfile(name)
    if name == Config.Profiles.Active or Hub.Destroyed then return end
    Config.Save(true)
    Config.Profiles.Active = name
    Config.SaveProfiles()
    Config.ResetState()
    local data = Config.ReadJson(Config.Path())
    if data then Config.Apply(data) end
    if Config.OnProfiles then Config.OnProfiles() end
    Notifier.Push({ Type = "Success", Title = "Profile loaded", Content = name })
end

function Config.CreateProfile(name)
    name = validProfileName(name)
    if not name then return end
    if table.find(Config.Profiles.List, name) then
        Notifier.Push({ Type = "Warning", Title = "Profiles", Content = "That profile already exists." })
        return
    end
    Config.Save(true)
    table.insert(Config.Profiles.List, name)
    Config.Profiles.Active = name
    Config.SaveProfiles()
    Config.Save(true)
    if Config.OnProfiles then Config.OnProfiles() end
    Notifier.Push({ Type = "Success", Title = "Profile created", Content = name })
end

function Config.RenameProfile(new)
    local old = Config.Profiles.Active
    if old == "Default" then
        Notifier.Push({ Type = "Warning", Title = "Profiles", Content = "The Default profile cannot be renamed." })
        return
    end
    new = validProfileName(new)
    if not new or new == old then return end
    if table.find(Config.Profiles.List, new) then
        Notifier.Push({ Type = "Warning", Title = "Profiles", Content = "That profile already exists." })
        return
    end
    Config.Save(true)
    local oldFile, newFile = Config.FileFor(old), Config.FileFor(new)
    local data = Config.ReadJson(oldFile)
    if data then
        local json = encodeJson(data)
        if json then pcall(Caps.WriteFile, newFile, json) end
    end
    if Caps.DelFile then pcall(Caps.DelFile, oldFile) end
    Config.LastJson[oldFile] = nil
    local idx = table.find(Config.Profiles.List, old)
    if idx then Config.Profiles.List[idx] = new end
    Config.Profiles.Active = new
    Config.SaveProfiles()
    if Config.OnProfiles then Config.OnProfiles() end
    Notifier.Push({ Type = "Success", Title = "Profile renamed", Content = old .. " -> " .. new })
end

function Config.DeleteProfile()
    local p = Config.Profiles.Active
    if p == "Default" then
        Notifier.Push({ Type = "Warning", Title = "Profiles", Content = "The Default profile cannot be deleted." })
        return
    end
    Win.Confirm("Delete profile '" .. p .. "'?", "The saved settings of this profile are removed. The Default profile is loaded afterwards.", "Delete", function()
        local file = Config.FileFor(p)
        if Caps.DelFile then pcall(Caps.DelFile, file) end
        Config.LastJson[file] = nil
        local idx = table.find(Config.Profiles.List, p)
        if idx then table.remove(Config.Profiles.List, idx) end
        Config.Profiles.Active = "Default"
        Config.SaveProfiles()
        Config.ResetState()
        local data = Config.ReadJson(Config.Path())
        if data then Config.Apply(data) end
        if Config.OnProfiles then Config.OnProfiles() end
        Notifier.Push({ Type = "Success", Title = "Profile deleted", Content = p })
    end)
end

function Hub.BuildDataExtras(sData)
    sData:CreateSection("Auto-save")
    sData:CreateToggle({
        Name = "Auto-save settings", Default = true, Flag = "data.autosave",
        Callback = function(v) Config.AutoSave = v end,
    })
    sData:CreateSection("Import")
    local importBox = sData:CreateTextbox({ Name = "Config JSON", Placeholder = "paste an exported config" })
    sData:CreateButton({
        Name = "Import Configuration", ButtonText = "Import",
        Callback = function()
            Config.Import(importBox:Get())
            importBox:Set("", true)
        end,
    })
    sData:CreateSection("Profiles")
    local profDrop = sData:CreateDropdown({
        Name = "Active profile", Options = Config.Profiles.List, Default = Config.Profiles.Active,
        Callback = function(name) Config.SwitchProfile(name) end,
    })
    function Config.OnProfiles()
        profDrop:Refresh(Config.Profiles.List, false)
        profDrop:Set(Config.Profiles.Active, true)
    end
    local nameBox = sData:CreateTextbox({ Name = "Profile name", Placeholder = "letters, digits, - _" })
    sData:CreateButton({
        Name = "Create profile (copy of current settings)", ButtonText = "Create", Style = "Primary",
        Callback = function()
            Config.CreateProfile(nameBox:Get())
            nameBox:Set("", true)
        end,
    })
    sData:CreateButton({
        Name = "Rename the active profile", ButtonText = "Rename",
        Callback = function()
            Config.RenameProfile(nameBox:Get())
            nameBox:Set("", true)
        end,
    })
    sData:CreateButton({ Name = "Delete the active profile", ButtonText = "Delete", Style = "Danger", Callback = function() Config.DeleteProfile() end })
    sData:CreateSection("Safety")
    sData:CreateToggle({
        Name = "Safe Mode (do not apply saved visuals on load)", Default = false, Flag = "safe.mode",
        Callback = function(v)
            if Hub.Loading or not v then return end
            Hub.ResetVisuals(true)
            Vis.Note("Safe Mode", "On: game visuals were restored and saved visuals will not be applied at startup.", "Info")
        end,
    })
    sData:CreateButton({ Name = "Restore game visuals", ButtonText = "Restore", Callback = function() Hub.ResetVisuals() end })
end

local NotifTab
do
    local tab = Win:CreateTab("Settings", "settings")
    local sUI = tab:CreateSubtab("Interface")
    local sApp = tab:CreateSubtab("Appearance")
    local sCtl = tab:CreateSubtab("Controls")
    local sPerf = tab:CreateSubtab("Efficiency")
    local sData = tab:CreateSubtab("Data")
    sUI.Active = true
    local animToggle, noAnimToggle, accentPicker, bgPicker, posDrop
    sUI:CreateSection("Window")
    sUI:CreateSlider({
        Name = "UI Scale", Min = 70, Max = 130, Default = 100, Increment = 5, Suffix = "%", Flag = "ui.scale",
        Callback = function(v) Win.SetUserScale(v / 100) end,
    })
    sUI:CreateSlider({
        Name = "UI Transparency", Min = 0, Max = 40, Default = 0, Increment = 5, Suffix = "%", Flag = "ui.transparency",
        Callback = function(v) Win.SetTransparency(v / 100) end,
    })
    posDrop = sUI:CreateDropdown({
        Name = "UI Position", Options = { "Center", "Top Left", "Top Right", "Bottom Left", "Bottom Right" }, Default = "Center",
        Callback = function(name)
            local vp = viewport()
            local s = Win.Scale()
            local pw, ph = Win.Width * s, Win.LogicalHeight() * s
            local m = 24
            local cx, cy = vp.X / 2, vp.Y / 2
            if name:find("Left") then cx = m + pw / 2 elseif name:find("Right") then cx = vp.X - m - pw / 2 end
            if name:find("Top") then cy = m + ph / 2 elseif name:find("Bottom") then cy = vp.Y - m - ph / 2 end
            Win.PosNorm = Vector2.new(cx / vp.X, cy / vp.Y)
            Win.Apply(true)
        end,
    })
    sUI:CreateButton({
        Name = "Reset Position", ButtonText = "Reset",
        Callback = function()
            Win.PosNorm = nil
            Win.Apply(true)
            posDrop:Set("Center", true)
        end,
    })
    sUI:CreateButton({
        Name = "Reset Window Size", ButtonText = "Reset",
        Callback = function()
            Win.Width, Win.Height = 780, 500
            Win.Apply(true)
        end,
    })
    sUI:CreateSection("Behaviour")
    sUI:CreateToggle({ Name = "Compact Mode (icon sidebar)", Default = false, Flag = "ui.compact", Callback = function(v) Win.SetCompact(v) end })
    animToggle = sUI:CreateToggle({
        Name = "Animations", Default = true, Flag = "ui.animations",
        Callback = function(v)
            State.Animations = v
            if noAnimToggle then noAnimToggle:Set(not v, true) end
            if RelaxApi.Check then RelaxApi.Check() end
        end,
    })
    function SettingsApi.Sync()
        if accentPicker then accentPicker:Set(Theme.AccentOverride or Palette.Accent, true) end
        if bgPicker then bgPicker:Set(Theme.BackgroundOverride or Palette.Background, true) end
        Hub.LastStatus = nil
        Win.RefreshFooter()
    end
    sApp:CreateSection("Theme")
    sApp:CreateDropdown({
        Name = "Theme", Options = ThemeNames, Default = "Midnight", Flag = "ui.theme",
        Callback = function(v)
            Theme.Name = v
            Theme.Apply()
            SettingsApi.Sync()
        end,
    })
    sApp:CreateSection("Colors")
    accentPicker = sApp:CreateColorPicker({
        Name = "Accent Color", Default = Palette.Accent,
        Callback = function(c)
            debounce("accent", 0.05, function()
                Theme.AccentOverride = c
                Theme.Apply()
                Hub.LastStatus = nil
                Config.Touch()
            end)
        end,
    })
    bgPicker = sApp:CreateColorPicker({
        Name = "Background Color", Default = Palette.Background,
        Callback = function(c)
            debounce("background", 0.05, function()
                Theme.BackgroundOverride = c
                Theme.Apply()
                Hub.LastStatus = nil
                Config.Touch()
            end)
        end,
    })
    sApp:CreateButton({
        Name = "Reset Colors", ButtonText = "Reset",
        Callback = function()
            Theme.AccentOverride, Theme.BackgroundOverride = nil, nil
            Theme.Apply()
            SettingsApi.Sync()
            Config.Touch()
        end,
    })
    Hub.BuildAppearanceExtras(sApp)
    sApp:CreateSection("Layout and type")
    sApp:CreateDropdown({
        Name = "Sidebar Style", Options = { "Indicator", "Pill" }, Default = "Indicator", Flag = "ui.sidebar",
        Callback = function(v) Win.SetSidebarStyle(v) end,
    })
    sApp:CreateDropdown({
        Name = "Font", Options = FontNames, Default = "Gotham", Flag = "ui.font",
        Callback = function(v)
            Theme.FontName = v
            Theme.ApplyFonts()
        end,
    })
    local function openNotifications()
        if not Win.Visible then Win.Show() end
        if Win.Relax then
            Notifier.Push({ Type = "Info", Title = "Relax Mode", Content = "Exit Relax Mode to open other tabs." })
        elseif NotifTab then
            Win.SelectTab(NotifTab)
        end
    end
    sCtl:CreateSection("Keybinds")
    sCtl:CreateKeybind({
        Name = "Toggle UI", Default = Enum.KeyCode.RightShift, Flag = "keys.toggle",
        Callback = function() Win.Toggle() end, Changed = function() Win.RefreshFooter() end,
    })
    sCtl:CreateKeybind({
        Name = "Close UI", Default = Enum.KeyCode.End, Flag = "keys.close",
        Callback = function() Hub:Destroy() end, Changed = function() Win.RefreshFooter() end,
    })
    sCtl:CreateKeybind({
        Name = "Notification Center", Default = Enum.KeyCode.N, Flag = "keys.notify",
        Callback = openNotifications, Changed = function() Win.RefreshFooter() end,
    })
    sCtl:CreateButton({
        Name = "Reset Keybinds", ButtonText = "Reset",
        Callback = function()
            for _, flag in ipairs({ "keys.toggle", "keys.close", "keys.notify" }) do
                local c = Win.Flags[flag]
                if c then c:Set(c.Default) end
            end
            Win.RefreshFooter()
        end,
    })
    sCtl:CreateParagraph({
        Title = "How rebinding works",
        Content = "Click a keybind, then press the new key. Escape cancels, Backspace clears it. Keybinds are ignored while you type in chat or a text box.",
    })
    sPerf:CreateSection("Effects")
    sPerf:CreateToggle({
        Name = "Reduce Effects", Default = false, Flag = "perf.reduce",
        Callback = function(v) State.Reduced = v; if RelaxApi.Check then RelaxApi.Check() end end,
    })
    sPerf:CreateToggle({
        Name = "Lightweight UI", Default = false, Flag = "perf.lite",
        Callback = function(v)
            State.Lite = v
            local j = Jobs["music.progress"]
            if j then j.Interval = v and 0.25 or 0.1 end
            if RelaxApi.Check then RelaxApi.Check() end
            Win.RefreshFooter()
        end,
    })
    noAnimToggle = sPerf:CreateToggle({
        Name = "Disable Animations", Default = false,
        Callback = function(v)
            State.Animations = not v
            if animToggle then animToggle:Set(not v, true) end
            if RelaxApi.Check then RelaxApi.Check() end
        end,
    })
    sPerf:CreateSection("UI monitor")
    local monitor = sPerf:CreateParagraph({ Title = "UI update health", Content = "Measuring..." })
    local function updateMonitor()
        local jobs = 0
        for _ in pairs(Jobs) do jobs += 1 end
        local good = Metrics.StepMs < 3 and Metrics.FPS > 20
        monitor:Set(nil, string.format(
            "Update jobs: %d (one shared Heartbeat loop)\nUpdate cost: %.2f ms per frame\nConnections held: %d\nUI instances: %d\nFrame rate: %d fps\nState: %s",
            jobs, Metrics.StepMs, Hub.Maid:Count(), #Gui:GetDescendants(), math.floor(Metrics.FPS + 0.5),
            State.Lite and "Lightweight mode" or (good and "Stable" or "Busy")))
    end
    sPerf.OnShow = updateMonitor
    addJob("perf.monitor", 2, function()
        if Win.Current == tab and sPerf.Active then updateMonitor() end
    end)
    sPerf:CreateParagraph({
        Title = "What these do",
        Content = "These switches only change how RELAX's own window looks and updates. Game graphics live in the Performance and Visuals tabs.",
    })
    sData:CreateSection("Storage")
    sData:CreateParagraph({
        Title = Caps.FileIO and "File storage available" or "File storage not supported",
        Content = Caps.FileIO and ("Settings are saved inside your executor workspace (the " .. CONFIG_DIR .. " folder), one file per profile.")
            or "This executor does not expose writefile / readfile / isfile, so settings cannot be saved to disk. Use Export Configuration to copy them instead.",
    })
    sData:CreateButton({ Name = "Save Settings", ButtonText = "Save", Style = "Primary", Callback = function() Config.Save() end })
    sData:CreateButton({ Name = "Load Settings", ButtonText = "Load", Callback = function() Config.Load(false) end })
    sData:CreateButton({ Name = "Export Configuration", ButtonText = "Export", Callback = function() Config.Export() end })
    sData:CreateButton({
        Name = "Reset Settings", ButtonText = "Reset", Style = "Danger",
        Callback = function()
            Win.Confirm("Reset all settings?", "Every setting goes back to its default and the game visuals are restored. Your saved files stay until the next change is saved.", "Reset", Config.Reset)
        end,
    })
    Hub.BuildDataExtras(sData)
    tab:SelectSubtab("Interface")
end

do
    local tab = Win:CreateTab("Notifications", "bell")
    NotifTab = tab
    tab.IsNotifications = true
    local filter = "All"
    local dirty = true
    tab:CreateSection("Preferences")
    tab:CreateToggle({ Name = "Floating notifications", Default = true, Flag = "notif.floating", Callback = function(v) Notifier.Floating = v end })
    tab:CreateSlider({
        Name = "History limit", Min = 10, Max = 100, Default = 50, Increment = 10, Flag = "notif.limit",
        Callback = function(v) Notifier.SetLimit(v) end,
    })
    tab:CreateSection("History")
    local head = new("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 34), LayoutOrder = tab:_next(), Parent = tab.Container })
    Widgets.Segmented(head, { "All", "Success", "Info", "Warning", "Error" }, "All", function(name)
        filter = name
        dirty = true
        if tab.Active then tab.OnShow() end
    end)
    local clearBtn = Widgets.Button(head, {
        Text = "Clear", Icon = "trash", Style = "Danger", Size = UDim2.fromOffset(84, 30), Callback = function() Notifier.Clear() end,
    })
    clearBtn.Instance.AnchorPoint = Vector2.new(1, 0.5)
    clearBtn.Instance.Position = UDim2.new(1, 0, 0.5, 0)
    local host = new("Frame", {
        BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
        LayoutOrder = tab:_next(), Parent = tab.Container,
    })
    list(host, 6)
    local function rebuild()
        dirty = false
        for _, c in ipairs(host:GetChildren()) do
            if c:IsA("GuiObject") then c:Destroy() end
        end
        local shown = 0
        for _, e in ipairs(Notifier.History) do
            if filter == "All" or e.Type == filter then
                shown += 1
                local style = TYPE_STYLE[e.Type]
                local color = Palette[style.Key]
                local f = new("Frame", { BackgroundColor3 = "Surface", Size = UDim2.new(1, 0, 0, 62), LayoutOrder = shown, Parent = host })
                corner(f, 8)
                local ic = Icons.Create(style.Icon, f, color, 18)
                ic.Root.Position = UDim2.fromOffset(14, 14)
                txt(f, e.Title, 13, "SemiBold", "Text", { Position = UDim2.fromOffset(44, 10), Size = UDim2.new(1, -150, 0, 18), TextTruncate = Enum.TextTruncate.AtEnd })
                txt(f, e.Clock, 11, "Regular", "SubText", {
                    AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -42, 0, 11), Size = UDim2.fromOffset(64, 14), TextXAlignment = Enum.TextXAlignment.Right,
                })
                txt(f, e.Content, 12, "Regular", "SubText", {
                    Position = UDim2.fromOffset(44, 30), Size = UDim2.new(1, -60, 0, 28), TextWrapped = true,
                    TextYAlignment = Enum.TextYAlignment.Top, TextTruncate = Enum.TextTruncate.AtEnd,
                })
                local del = new("TextButton", {
                    AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -8, 0, 7), Size = UDim2.fromOffset(24, 24),
                    BackgroundColor3 = "Error", BackgroundTransparency = 1, Parent = f,
                })
                corner(del, 6)
                local dIcon = Icons.Create("close", del, Palette.Muted, 12):Center()
                del.MouseEnter:Connect(function() tween(del, 0.1, { BackgroundTransparency = 0.8 }); dIcon:SetColor(Palette.Error, true) end)
                del.MouseLeave:Connect(function() tween(del, 0.1, { BackgroundTransparency = 1 }); dIcon:SetColor(Palette.Muted, true) end)
                local id = e.Id
                del.MouseButton1Click:Connect(function() Notifier.Remove(id) end)
                f.BackgroundTransparency = 1
                tween(f, 0.2, { BackgroundTransparency = 0 })
            end
        end
        if shown == 0 then
            txt(host, filter == "All" and "No notifications yet." or ("No " .. filter:lower() .. " notifications."), 12, "Regular", "SubText", {
                Size = UDim2.new(1, 0, 0, 60), TextXAlignment = Enum.TextXAlignment.Center,
            })
        end
    end
    tab.OnShow = function()
        if dirty then rebuild() end
        tab:SetBadge(Notifier.Unread)
    end
    table.insert(Notifier.Listeners, function()
        tab:SetBadge(Notifier.Unread)
        dirty = true
        if tab.Active and Win.Visible then rebuild() end
    end)
end

do
    local tab = Win:CreateTab("About", "info")
    local function yn(v) return v and true or false end
    tab:CreateSection("RELAX")
    tab:CreateParagraph({
        Title = "RELAX Hub  v" .. VERSION,
        Content = "A calm, premium utility hub: live session information, a real music player, relax tools, performance and visual customisation (sky, lighting, effects, fonts, cursor), a server browser and a full notification center. One Luau file with its own UI library.",
    })
    tab:CreateParagraph({ Title = "Developer", Content = DEVELOPER })
    tab:CreateParagraph({
        Title = "Supported environment",
        Content = "Roblox Luau, client side. Tested design target: any executor that can run a LocalScript-style Luau chunk. Detected now: " .. Caps.Executor .. ". UI parent: " .. Hub.MountedOn .. ".",
    })
    tab:CreateParagraph({
        Title = "UI library",
        Content = "RELAX UI 1.0 with 14 building blocks: Section, Paragraph, Button, Toggle, Dropdown, MultiDropdown, Slider, Textbox, Keybind, ColorPicker, Divider, Notification, Tab and Subtab. Each has a name, state, callback, default value and Get/Set where it makes sense.",
    })
    tab:CreateParagraph({
        Title = "Credits",
        Content = "Built on the official Roblox APIs: TweenService, UserInputService, MarketplaceService, ContentProvider, Lighting, TeleportService, Players. All icons are drawn from UI instances. No external libraries and no remote code. Includes everything from the former Cat Settings script.",
    })
    Hub.BuildCommunity(tab)
    tab:CreateSection("Environment capabilities")
    local function mark(v)
        return string.format('<font color="#%s">%s</font>', (v and Palette.Success or Palette.Warning):ToHex(), v and "available" or "not available")
    end
    local caps = tab:CreateParagraph({ Title = "Executor APIs", Content = "", RichText = true })
    local function refreshCaps()
        caps:Set(nil, string.format(
            "Clipboard (setclipboard): %s\nFile storage (writefile/readfile/isfile): %s\nLocal skies and PNG cursor (listfiles/getcustomasset): %s\nHTTP (request): %s\nHidden GUI container (gethui): %s\nGUI protection (protect_gui): %s\nUI mounted on: %s",
            mark(yn(Caps.Clipboard)), mark(Caps.FileIO), mark(yn(Vis.Sky.HasLocal)), mark(yn(Caps.Request)),
            mark(yn(Caps.GetHui)), mark(yn(Caps.Protect)), Hub.MountedOn))
    end
    refreshCaps()
    Theme.Watch(caps.Instance, refreshCaps)
    tab:CreateSection("Diagnostics")
    local resultPara
    local function runCheck()
        local results = {}
        local function record(name, ok, detail) results[#results + 1] = { name, ok, detail } end
        record("Window frame", Win.Main ~= nil and Win.Main.Parent ~= nil)
        record("Tabs registered", #Win.Tabs == 11, #Win.Tabs .. " of 11")
        record("Update scheduler", next(Jobs) ~= nil)
        record("Audio object", Sound.Parent ~= nil)
        record("Notification host", ToastHost.Parent ~= nil)
        local sandbox = new("Frame", { Visible = false, Size = UDim2.fromOffset(300, 300), Parent = Gui })
        list(sandbox, 4)
        local host = setmetatable({ Container = sandbox, Window = Win, _order = 0 }, Host)
        local function test(name, build, verify)
            local ok, res = pcall(function()
                local comp = build(host)
                if comp == Dummy then error("component failed to build") end
                local good = verify(comp)
                comp:Destroy()
                return good
            end)
            record(name, ok and res == true, (not ok) and tostring(res) or nil)
        end
        test("Section", function(h) return h:CreateSection("t") end, function(c) c:Set("abc"); return c:Get() == "ABC" end)
        test("Paragraph", function(h) return h:CreateParagraph({ Title = "t", Content = "c" }) end, function(c) c:Set("x", "y"); local a, b = c:Get(); return a == "x" and b == "y" end)
        test("Button", function(h)
            local flag = { fired = false }
            local c = h:CreateButton({ Name = "t", Callback = function() flag.fired = true end })
            c.flag = flag
            return c
        end, function(c) c:Fire(); return c.flag.fired end)
        test("Toggle", function(h) return h:CreateToggle({ Name = "t" }) end, function(c) c:Set(true, true); return c:Get() == true end)
        test("Dropdown", function(h) return h:CreateDropdown({ Name = "t", Options = { "a", "b" } }) end, function(c) c:Set("b", true); return c:Get() == "b" end)
        test("MultiDropdown", function(h) return h:CreateMultiDropdown({ Name = "t", Options = { "a", "b", "c" } }) end, function(c) c:Set({ "a", "c" }, true); return #c:Get() == 2 end)
        test("Slider", function(h) return h:CreateSlider({ Name = "t", Min = 0, Max = 10, Default = 2 }) end, function(c) c:Set(7, true); return c:Get() == 7 end)
        test("Textbox", function(h) return h:CreateTextbox({ Name = "t" }) end, function(c) c:Set("hello", true); return c:Get() == "hello" end)
        test("Keybind", function(h) return h:CreateKeybind({ Name = "t" }) end, function(c) c:Set(Enum.KeyCode.F13, true); return c:Get() == Enum.KeyCode.F13 end)
        test("ColorPicker", function(h) return h:CreateColorPicker({ Name = "t" }) end, function(c) c:Set(Color3.fromRGB(255, 0, 0), true); return c:Get().R > 0.99 end)
        test("Divider", function(h) return h:CreateDivider({ Name = "t" }) end, function() return true end)
        sandbox:Destroy()
        local lines, failed = {}, 0
        for _, r in ipairs(results) do
            if not r[2] then failed += 1 end
            lines[#lines + 1] = string.format('<font color="#%s">%s</font>   %s%s',
                (r[2] and Palette.Success or Palette.Error):ToHex(), r[2] and "OK  " or "FAIL", r[1], r[3] and ("  (" .. r[3] .. ")") or "")
        end
        resultPara:Set(nil, table.concat(lines, "\n"))
        Notifier.Push({
            Type = failed == 0 and "Success" or "Error", Title = "UI check",
            Content = failed == 0 and (#results .. " checks passed.") or (failed .. " of " .. #results .. " checks failed."),
        })
    end
    tab:CreateButton({ Name = "Check UI components", ButtonText = "Run check", Style = "Primary", Callback = runCheck })
    resultPara = tab:CreateParagraph({ Title = "Check result", Content = "Not run yet.", RichText = true })
end

Hub.Maid:Give(UserInputService.InputBegan:Connect(function(input, gpe)
    if input.UserInputType ~= Enum.UserInputType.Keyboard then return end
    local cap = Win.Capturing
    if cap then
        Win.Capturing = nil
        if input.KeyCode == Enum.KeyCode.Escape then
            cap.Render()
        elseif input.KeyCode == Enum.KeyCode.Backspace then
            cap:Set(nil)
        else
            for _, other in ipairs(Win.Keybinds) do
                if other ~= cap and other:Get() == input.KeyCode then
                    Notifier.Push({ Type = "Warning", Title = "Keybind conflict", Content = input.KeyCode.Name .. " is also used by '" .. other.Name .. "'." })
                end
            end
            cap:Set(input.KeyCode)
        end
        return
    end
    if gpe then return end
    for _, kb in ipairs(table.clone(Win.Keybinds)) do
        if kb:Get() == input.KeyCode then kb:Trigger() end
    end
end))

Hub.Maid:Give(GuiService.ErrorMessageChanged:Connect(function(msg)
    if msg and msg ~= "" then
        Notifier.Push({ Type = "Error", Title = "Connection message", Content = tostring(msg), Duration = 10 })
    end
end))

addJob("footer", 2, function() Win.RefreshFooter() end)

Hub.OnDestroy = function()
    if Config.AutoSave and Caps.FileIO and not Hub.Loading then Config.Save(true) end
end

Win.SelectTab(Win.Tabs[1], true)
Win.UpdateChrome(false)
Win.RefreshFooter()
Hub.Window = Win
Hub.Notify = function(_, o) return Notifier.Push(o) end
Env[ENV_KEY] = Hub

Win.Show()
Win.Splash()

if Caps.FileIO then
    Config.LoadProfiles()
    if Config.OnProfiles then Config.OnProfiles() end
    local ok, exists = pcall(Caps.IsFile, Config.Path())
    if ok and exists then Config.Load(true) end
end

Notifier.Push({ Type = "Success", Title = "RELAX loaded", Content = string.format("Version %s, UI mounted on %s.", VERSION, Hub.MountedOn), Duration = 3 })
Notifier.Push({
    Type = "Info", Title = "Environment", NoToast = true,
    Content = string.format("%s | clipboard: %s | file storage: %s", Caps.Executor, Caps.Clipboard and "yes" or "no", Caps.FileIO and "yes" or "no"),
})
if not Caps.Clipboard then
    Notifier.Push({ Type = "Warning", Title = "No clipboard API", Content = "Copy buttons will open a dialog with selectable text instead.", Duration = 5 })
end
if not Caps.FileIO then
    Notifier.Push({ Type = "Warning", Title = "No file storage", Content = "Save/Load are unavailable here. Export Configuration still works.", Duration = 5 })
end
Notifier.Unread = 0
for _, fn in ipairs(Notifier.Listeners) do pcall(fn) end

return Hub
