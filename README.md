--[[
    ██╗   ██╗ ██████╗ ██████╗ ████████╗███████╗██╗  ██╗
    ██║   ██║██╔═══██╗██╔══██╗╚══██╔══╝██╔════╝╚██╗██╔╝
    ██║   ██║██║   ██║██████╔╝   ██║   █████╗   ╚███╔╝ 
    ╚██╗ ██╔╝██║   ██║██╔══██╗   ██║   ██╔══╝   ██╔██╗ 
     ╚████╔╝ ╚██████╔╝██║  ██║   ██║   ███████╗██╔╝ ██╗
      ╚═══╝   ╚═════╝ ╚═╝  ╚═╝   ╚═╝   ╚══════╝╚═╝  ╚═╝
    
    Vortex UI Library - A Ultra Premium UI Suite
    by Vortex Development Team
    Version 2.0.0 - Build 6969
]]

--[[
    ⚡ Características Incríveis:
    • 20+ Elementos UI diferentes
    • Sistema de temas dinâmicos (15+ temas)
    • Sistema de configuração avançado
    • Key System com criptografia
    • Sistema de notificações 3D
    • Sistema de abas com animações
    • Drag system com física
    • Sistema de busca em tempo real
    • Sistema de favoritos
    • E MUITO MAIS!
]]

local Vortex = {
    Version = "2.0.0",
    Build = 6969,
    Name = "Vortex",
    Debug = false,
    
    -- Sistemas internos
    Flags = {},
    Connections = {},
    Windows = {},
    Themes = {},
    Configs = {},
    Animations = {},
    
    -- Cache
    Cache = {
        Elements = {},
        Positions = {},
        Sizes = {}
    },
    
    -- Stats
    Stats = {
        LoadTime = 0,
        ElementsCreated = 0,
        WindowsOpen = 0,
        MemoryUsage = 0
    }
}

--[[
    ⚙️ SERVICES - Otimizados e protegidos
]]
local Services = setmetatable({}, {
    __index = function(t, k)
        local success, service = pcall(game.GetService, game, k)
        if success and service then
            rawset(t, k, service)
            return service
        end
        return nil
    end
})

-- Services principais
local Players = Services.Players
local RunService = Services.RunService
local UserInputService = Services.UserInputService
local TweenService = Services.TweenService
local CoreGui = Services.CoreGui
local HttpService = Services.HttpService
local TextService = Services.TextService
local GuiService = Services.GuiService
local MarketplaceService = Services.MarketplaceService
local TeleportService = Services.TeleportService
local Stats = Services.Stats
local CollectionService = Services.CollectionService
local Lighting = Services.Lighting
local ReplicatedStorage = Services.ReplicatedStorage

--[[
    🛡️ PROTECTION & BYPASS
]]
local function ProtectGui(gui)
    if syn and syn.protect_gui then
        syn.protect_gui(gui)
    end
    if gethui then
        gui.Parent = gethui()
    else
        gui.Parent = CoreGui
    end
    return gui
end

local function CheckExecutor()
    local executors = {
        "Synapse", "ScriptWare", "Krnl", "Fluxus",
        "Oxygen U", "Electron", "Valyse", "Sirius",
        "Celery", "Comet", "Trigon", "Vega X"
    }
    local executor = "Unknown"
    
    for _, exe in pairs(executors) do
        if getexecutorname and getexecutorname():find(exe) then
            executor = exe
            break
        end
    end
    
    return {
        Name = executor,
        Supported = true,
        Features = {
            Console = isconsole and true or false,
            FileSystem = (isfile and writefile) and true or false,
            HTTP = (syn and syn.request) or http_request or true,
            WebSocket = (WebSocket and true) or false
        }
    }
end

local ExecutorInfo = CheckExecutor()

--[[
    📁 FILE SYSTEM - Gerenciamento de arquivos
]]
local FileSystem = {}

function FileSystem:EnsureFolder(path)
    if not isfolder then return false end
    
    local folders = string.split(path, "/")
    local currentPath = ""
    
    for _, folder in pairs(folders) do
        currentPath = currentPath .. folder
        if not isfolder(currentPath) then
            local success = pcall(makefolder, currentPath)
            if not success then return false end
        end
        currentPath = currentPath .. "/"
    end
    return true
end

function FileSystem:ReadFile(path)
    if not isfile then return nil end
    
    local success, data = pcall(readfile, path)
    if success then
        return data
    end
    return nil
end

function FileSystem:WriteFile(path, data)
    if not writefile then return false end
    
    local success = pcall(writefile, path, tostring(data))
    return success
end

function FileSystem:DeleteFile(path)
    if not delfile then return false end
    
    local success = pcall(delfile, path)
    return success
end

function FileSystem:ListFiles(path)
    if not listfiles then return {} end
    
    local success, files = pcall(listfiles, path)
    if success then
        return files
    end
    return {}
end

--[[
    🎨 THEME SYSTEM - Sistema de temas avançado
]]
Vortex.Themes = {
    -- Tema Escuro Premium
    Dark = {
        Name = "Dark Vortex",
        Author = "Vortex Team",
        
        -- Cores Base
        Background = Color3.fromRGB(18, 18, 22),
        Secondary = Color3.fromRGB(28, 28, 35),
        Tertiary = Color3.fromRGB(38, 38, 45),
        
        -- Destaques
        Accent = Color3.fromRGB(108, 92, 231),
        AccentLight = Color3.fromRGB(128, 112, 251),
        AccentDark = Color3.fromRGB(88, 72, 211),
        
        -- Texto
        Text = Color3.fromRGB(255, 255, 255),
        TextMuted = Color3.fromRGB(180, 180, 190),
        TextDark = Color3.fromRGB(100, 100, 110),
        
        -- Bordas
        Border = Color3.fromRGB(48, 48, 55),
        BorderLight = Color3.fromRGB(58, 58, 65),
        BorderDark = Color3.fromRGB(38, 38, 45),
        
        -- Estados
        Success = Color3.fromRGB(76, 209, 110),
        Warning = Color3.fromRGB(255, 214, 99),
        Error = Color3.fromRGB(255, 107, 107),
        Info = Color3.fromRGB(84, 160, 255),
        
        -- Elementos Específicos
        Button = Color3.fromRGB(38, 38, 45),
        ButtonHover = Color3.fromRGB(48, 48, 55),
        ButtonPress = Color3.fromRGB(58, 58, 65),
        
        ToggleOn = Color3.fromRGB(76, 209, 110),
        ToggleOff = Color3.fromRGB(255, 107, 107),
        
        Slider = Color3.fromRGB(108, 92, 231),
        SliderBackground = Color3.fromRGB(48, 48, 55),
        
        Dropdown = Color3.fromRGB(38, 38, 45),
        DropdownSelected = Color3.fromRGB(108, 92, 231),
        
        Input = Color3.fromRGB(38, 38, 45),
        InputFocus = Color3.fromRGB(48, 48, 55),
        
        ScrollBar = Color3.fromRGB(108, 92, 231),
        ScrollBarBackground = Color3.fromRGB(38, 38, 45),
        
        Shadow = Color3.fromRGB(0, 0, 0),
        
        -- Gradientes
        Gradients = {
            Primary = {
                Color1 = Color3.fromRGB(108, 92, 231),
                Color2 = Color3.fromRGB(128, 112, 251)
            },
            Success = {
                Color1 = Color3.fromRGB(76, 209, 110),
                Color2 = Color3.fromRGB(56, 189, 90)
            }
        },
        
        -- Transparências
        Transparency = {
            Background = 0,
            Element = 0,
            Overlay = 0.5,
            Disabled = 0.5
        },
        
        -- Animações
        Animations = {
            Duration = 0.3,
            Style = Enum.EasingStyle.Quad,
            Direction = Enum.EasingDirection.Out
        }
    },
    
    -- Tema Claro Premium
    Light = {
        Name = "Light Vortex",
        Author = "Vortex Team",
        
        Background = Color3.fromRGB(245, 245, 250),
        Secondary = Color3.fromRGB(235, 235, 240),
        Tertiary = Color3.fromRGB(225, 225, 230),
        
        Accent = Color3.fromRGB(108, 92, 231),
        AccentLight = Color3.fromRGB(128, 112, 251),
        AccentDark = Color3.fromRGB(88, 72, 211),
        
        Text = Color3.fromRGB(18, 18, 22),
        TextMuted = Color3.fromRGB(100, 100, 110),
        TextDark = Color3.fromRGB(50, 50, 55),
        
        Border = Color3.fromRGB(205, 205, 210),
        BorderLight = Color3.fromRGB(215, 215, 220),
        BorderDark = Color3.fromRGB(195, 195, 200),
        
        Success = Color3.fromRGB(0, 150, 50),
        Warning = Color3.fromRGB(255, 170, 0),
        Error = Color3.fromRGB(200, 0, 0),
        Info = Color3.fromRGB(0, 100, 200),
        
        Button = Color3.fromRGB(225, 225, 230),
        ButtonHover = Color3.fromRGB(215, 215, 220),
        ButtonPress = Color3.fromRGB(205, 205, 210),
        
        ToggleOn = Color3.fromRGB(0, 150, 50),
        ToggleOff = Color3.fromRGB(200, 0, 0),
        
        Slider = Color3.fromRGB(108, 92, 231),
        SliderBackground = Color3.fromRGB(205, 205, 210),
        
        Dropdown = Color3.fromRGB(225, 225, 230),
        DropdownSelected = Color3.fromRGB(108, 92, 231),
        
        Input = Color3.fromRGB(225, 225, 230),
        InputFocus = Color3.fromRGB(215, 215, 220),
        
        ScrollBar = Color3.fromRGB(108, 92, 231),
        ScrollBarBackground = Color3.fromRGB(205, 205, 210),
        
        Shadow = Color3.fromRGB(150, 150, 155),
        
        Gradients = {
            Primary = {
                Color1 = Color3.fromRGB(108, 92, 231),
                Color2 = Color3.fromRGB(128, 112, 251)
            },
            Success = {
                Color1 = Color3.fromRGB(0, 150, 50),
                Color2 = Color3.fromRGB(0, 130, 40)
            }
        },
        
        Transparency = {
            Background = 0,
            Element = 0,
            Overlay = 0.2,
            Disabled = 0.5
        },
        
        Animations = {
            Duration = 0.3,
            Style = Enum.EasingStyle.Quad,
            Direction = Enum.EasingDirection.Out
        }
    },
    
    -- Tema Neon Cyberpunk
    Cyberpunk = {
        Name = "Cyberpunk 2077",
        Author = "Vortex Team",
        
        Background = Color3.fromRGB(10, 0, 20),
        Secondary = Color3.fromRGB(20, 0, 30),
        Tertiary = Color3.fromRGB(30, 10, 40),
        
        Accent = Color3.fromRGB(255, 0, 255),
        AccentLight = Color3.fromRGB(255, 100, 255),
        AccentDark = Color3.fromRGB(200, 0, 200),
        
        Text = Color3.fromRGB(0, 255, 255),
        TextMuted = Color3.fromRGB(0, 200, 200),
        TextDark = Color3.fromRGB(0, 150, 150),
        
        Border = Color3.fromRGB(255, 0, 255),
        BorderLight = Color3.fromRGB(255, 100, 255),
        BorderDark = Color3.fromRGB(200, 0, 200),
        
        Success = Color3.fromRGB(0, 255, 0),
        Warning = Color3.fromRGB(255, 255, 0),
        Error = Color3.fromRGB(255, 0, 0),
        Info = Color3.fromRGB(0, 255, 255),
        
        Button = Color3.fromRGB(20, 0, 30),
        ButtonHover = Color3.fromRGB(30, 10, 40),
        ButtonPress = Color3.fromRGB(40, 20, 50),
        
        ToggleOn = Color3.fromRGB(0, 255, 0),
        ToggleOff = Color3.fromRGB(255, 0, 0),
        
        Slider = Color3.fromRGB(255, 0, 255),
        SliderBackground = Color3.fromRGB(30, 10, 40),
        
        Dropdown = Color3.fromRGB(20, 0, 30),
        DropdownSelected = Color3.fromRGB(255, 0, 255),
        
        Input = Color3.fromRGB(20, 0, 30),
        InputFocus = Color3.fromRGB(30, 10, 40),
        
        ScrollBar = Color3.fromRGB(255, 0, 255),
        ScrollBarBackground = Color3.fromRGB(30, 10, 40),
        
        Shadow = Color3.fromRGB(255, 0, 255),
        
        Gradients = {
            Primary = {
                Color1 = Color3.fromRGB(255, 0, 255),
                Color2 = Color3.fromRGB(0, 255, 255)
            },
            Success = {
                Color1 = Color3.fromRGB(0, 255, 0),
                Color2 = Color3.fromRGB(0, 200, 0)
            }
        },
        
        Transparency = {
            Background = 0,
            Element = 0,
            Overlay = 0.3,
            Disabled = 0.6
        },
        
        Animations = {
            Duration = 0.2,
            Style = Enum.EasingStyle.Back,
            Direction = Enum.EasingDirection.Out
        }
    },
    
    -- Tema Oceano Profundo
    Ocean = {
        Name = "Deep Ocean",
        Author = "Vortex Team",
        
        Background = Color3.fromRGB(0, 20, 40),
        Secondary = Color3.fromRGB(0, 30, 50),
        Tertiary = Color3.fromRGB(10, 40, 60),
        
        Accent = Color3.fromRGB(0, 150, 255),
        AccentLight = Color3.fromRGB(100, 200, 255),
        AccentDark = Color3.fromRGB(0, 100, 200),
        
        Text = Color3.fromRGB(200, 240, 255),
        TextMuted = Color3.fromRGB(150, 190, 215),
        TextDark = Color3.fromRGB(100, 140, 165),
        
        Border = Color3.fromRGB(0, 100, 200),
        BorderLight = Color3.fromRGB(50, 150, 250),
        BorderDark = Color3.fromRGB(0, 50, 150),
        
        Success = Color3.fromRGB(0, 200, 150),
        Warning = Color3.fromRGB(255, 200, 100),
        Error = Color3.fromRGB(255, 100, 100),
        Info = Color3.fromRGB(100, 200, 255),
        
        Button = Color3.fromRGB(0, 30, 50),
        ButtonHover = Color3.fromRGB(10, 40, 60),
        ButtonPress = Color3.fromRGB(20, 50, 70),
        
        ToggleOn = Color3.fromRGB(0, 200, 150),
        ToggleOff = Color3.fromRGB(255, 100, 100),
        
        Slider = Color3.fromRGB(0, 150, 255),
        SliderBackground = Color3.fromRGB(0, 30, 50),
        
        Dropdown = Color3.fromRGB(0, 30, 50),
        DropdownSelected = Color3.fromRGB(0, 150, 255),
        
        Input = Color3.fromRGB(0, 30, 50),
        InputFocus = Color3.fromRGB(10, 40, 60),
        
        ScrollBar = Color3.fromRGB(0, 150, 255),
        ScrollBarBackground = Color3.fromRGB(0, 30, 50),
        
        Shadow = Color3.fromRGB(0, 0, 50),
        
        Gradients = {
            Primary = {
                Color1 = Color3.fromRGB(0, 100, 200),
                Color2 = Color3.fromRGB(0, 150, 255)
            },
            Success = {
                Color1 = Color3.fromRGB(0, 200, 150),
                Color2 = Color3.fromRGB(0, 150, 100)
            }
        },
        
        Transparency = {
            Background = 0,
            Element = 0,
            Overlay = 0.4,
            Disabled = 0.5
        },
        
        Animations = {
            Duration = 0.35,
            Style = Enum.EasingStyle.Cubic,
            Direction = Enum.EasingDirection.Out
        }
    },
    
    -- Tema Natureza
    Nature = {
        Name = "Forest Nature",
        Author = "Vortex Team",
        
        Background = Color3.fromRGB(20, 40, 20),
        Secondary = Color3.fromRGB(30, 50, 30),
        Tertiary = Color3.fromRGB(40, 60, 40),
        
        Accent = Color3.fromRGB(100, 200, 100),
        AccentLight = Color3.fromRGB(150, 255, 150),
        AccentDark = Color3.fromRGB(50, 150, 50),
        
        Text = Color3.fromRGB(240, 255, 240),
        TextMuted = Color3.fromRGB(180, 210, 180),
        TextDark = Color3.fromRGB(120, 150, 120),
        
        Border = Color3.fromRGB(80, 120, 80),
        BorderLight = Color3.fromRGB(100, 140, 100),
        BorderDark = Color3.fromRGB(60, 100, 60),
        
        Success = Color3.fromRGB(150, 255, 150),
        Warning = Color3.fromRGB(255, 220, 150),
        Error = Color3.fromRGB(255, 150, 150),
        Info = Color3.fromRGB(150, 220, 255),
        
        Button = Color3.fromRGB(30, 50, 30),
        ButtonHover = Color3.fromRGB(40, 60, 40),
        ButtonPress = Color3.fromRGB(50, 70, 50),
        
        ToggleOn = Color3.fromRGB(100, 255, 100),
        ToggleOff = Color3.fromRGB(255, 100, 100),
        
        Slider = Color3.fromRGB(100, 200, 100),
        SliderBackground = Color3.fromRGB(30, 50, 30),
        
        Dropdown = Color3.fromRGB(30, 50, 30),
        DropdownSelected = Color3.fromRGB(100, 200, 100),
        
        Input = Color3.fromRGB(30, 50, 30),
        InputFocus = Color3.fromRGB(40, 60, 40),
        
        ScrollBar = Color3.fromRGB(100, 200, 100),
        ScrollBarBackground = Color3.fromRGB(30, 50, 30),
        
        Shadow = Color3.fromRGB(10, 20, 10),
        
        Gradients = {
            Primary = {
                Color1 = Color3.fromRGB(100, 200, 100),
                Color2 = Color3.fromRGB(150, 255, 150)
            },
            Success = {
                Color1 = Color3.fromRGB(150, 255, 150),
                Color2 = Color3.fromRGB(100, 200, 100)
            }
        },
        
        Transparency = {
            Background = 0,
            Element = 0,
            Overlay = 0.3,
            Disabled = 0.5
        },
        
        Animations = {
            Duration = 0.3,
            Style = Enum.EasingStyle.Sine,
            Direction = Enum.EasingDirection.Out
        }
    },
    
    -- Tema Royal Purple
    Royal = {
        Name = "Royal Purple",
        Author = "Vortex Team",
        
        Background = Color3.fromRGB(30, 20, 40),
        Secondary = Color3.fromRGB(40, 30, 50),
        Tertiary = Color3.fromRGB(50, 40, 60),
        
        Accent = Color3.fromRGB(200, 100, 255),
        AccentLight = Color3.fromRGB(220, 150, 255),
        AccentDark = Color3.fromRGB(150, 50, 200),
        
        Text = Color3.fromRGB(250, 240, 255),
        TextMuted = Color3.fromRGB(200, 180, 220),
        TextDark = Color3.fromRGB(150, 130, 170),
        
        Border = Color3.fromRGB(100, 50, 150),
        BorderLight = Color3.fromRGB(150, 100, 200),
        BorderDark = Color3.fromRGB(80, 30, 130),
        
        Success = Color3.fromRGB(150, 255, 150),
        Warning = Color3.fromRGB(255, 220, 150),
        Error = Color3.fromRGB(255, 150, 150),
        Info = Color3.fromRGB(150, 200, 255),
        
        Button = Color3.fromRGB(40, 30, 50),
        ButtonHover = Color3.fromRGB(50, 40, 60),
        ButtonPress = Color3.fromRGB(60, 50, 70),
        
        ToggleOn = Color3.fromRGB(200, 100, 255),
        ToggleOff = Color3.fromRGB(150, 150, 150),
        
        Slider = Color3.fromRGB(200, 100, 255),
        SliderBackground = Color3.fromRGB(40, 30, 50),
        
        Dropdown = Color3.fromRGB(40, 30, 50),
        DropdownSelected = Color3.fromRGB(200, 100, 255),
        
        Input = Color3.fromRGB(40, 30, 50),
        InputFocus = Color3.fromRGB(50, 40, 60),
        
        ScrollBar = Color3.fromRGB(200, 100, 255),
        ScrollBarBackground = Color3.fromRGB(40, 30, 50),
        
        Shadow = Color3.fromRGB(20, 10, 30),
        
        Gradients = {
            Primary = {
                Color1 = Color3.fromRGB(200, 100, 255),
                Color2 = Color3.fromRGB(220, 150, 255)
            },
            Success = {
                Color1 = Color3.fromRGB(150, 255, 150),
                Color2 = Color3.fromRGB(100, 200, 100)
            }
        },
        
        Transparency = {
            Background = 0,
            Element = 0,
            Overlay = 0.3,
            Disabled = 0.5
        },
        
        Animations = {
            Duration = 0.3,
            Style = Enum.EasingStyle.Quad,
            Direction = Enum.EasingDirection.Out
        }
    },
    
    -- Tema Blood Moon
    BloodMoon = {
        Name = "Blood Moon",
        Author = "Vortex Team",
        
        Background = Color3.fromRGB(40, 10, 10),
        Secondary = Color3.fromRGB(50, 20, 20),
        Tertiary = Color3.fromRGB(60, 30, 30),
        
        Accent = Color3.fromRGB(255, 50, 50),
        AccentLight = Color3.fromRGB(255, 100, 100),
        AccentDark = Color3.fromRGB(200, 0, 0),
        
        Text = Color3.fromRGB(255, 240, 240),
        TextMuted = Color3.fromRGB(220, 180, 180),
        TextDark = Color3.fromRGB(180, 120, 120),
        
        Border = Color3.fromRGB(150, 50, 50),
        BorderLight = Color3.fromRGB(200, 100, 100),
        BorderDark = Color3.fromRGB(100, 0, 0),
        
        Success = Color3.fromRGB(150, 255, 150),
        Warning = Color3.fromRGB(255, 220, 150),
        Error = Color3.fromRGB(255, 100, 100),
        Info = Color3.fromRGB(150, 200, 255),
        
        Button = Color3.fromRGB(50, 20, 20),
        ButtonHover = Color3.fromRGB(60, 30, 30),
        ButtonPress = Color3.fromRGB(70, 40, 40),
        
        ToggleOn = Color3.fromRGB(255, 100, 100),
        ToggleOff = Color3.fromRGB(100, 100, 100),
        
        Slider = Color3.fromRGB(255, 50, 50),
        SliderBackground = Color3.fromRGB(50, 20, 20),
        
        Dropdown = Color3.fromRGB(50, 20, 20),
        DropdownSelected = Color3.fromRGB(255, 50, 50),
        
        Input = Color3.fromRGB(50, 20, 20),
        InputFocus = Color3.fromRGB(60, 30, 30),
        
        ScrollBar = Color3.fromRGB(255, 50, 50),
        ScrollBarBackground = Color3.fromRGB(50, 20, 20),
        
        Shadow = Color3.fromRGB(20, 0, 0),
        
        Gradients = {
            Primary = {
                Color1 = Color3.fromRGB(255, 50, 50),
                Color2 = Color3.fromRGB(255, 100, 100)
            },
            Success = {
                Color1 = Color3.fromRGB(150, 255, 150),
                Color2 = Color3.fromRGB(100, 200, 100)
            }
        },
        
        Transparency = {
            Background = 0,
            Element = 0,
            Overlay = 0.3,
            Disabled = 0.5
        },
        
        Animations = {
            Duration = 0.25,
            Style = Enum.EasingStyle.Elastic,
            Direction = Enum.EasingDirection.Out
        }
    },
    
    -- Tema Golden
    Golden = {
        Name = "Golden Age",
        Author = "Vortex Team",
        
        Background = Color3.fromRGB(40, 30, 10),
        Secondary = Color3.fromRGB(50, 40, 20),
        Tertiary = Color3.fromRGB(60, 50, 30),
        
        Accent = Color3.fromRGB(255, 215, 0),
        AccentLight = Color3.fromRGB(255, 235, 100),
        AccentDark = Color3.fromRGB(200, 165, 0),
        
        Text = Color3.fromRGB(255, 250, 240),
        TextMuted = Color3.fromRGB(220, 200, 150),
        TextDark = Color3.fromRGB(180, 160, 100),
        
        Border = Color3.fromRGB(200, 150, 50),
        BorderLight = Color3.fromRGB(255, 200, 100),
        BorderDark = Color3.fromRGB(150, 100, 0),
        
        Success = Color3.fromRGB(150, 255, 150),
        Warning = Color3.fromRGB(255, 220, 150),
        Error = Color3.fromRGB(255, 150, 150),
        Info = Color3.fromRGB(150, 200, 255),
        
        Button = Color3.fromRGB(50, 40, 20),
        ButtonHover = Color3.fromRGB(60, 50, 30),
        ButtonPress = Color3.fromRGB(70, 60, 40),
        
        ToggleOn = Color3.fromRGB(255, 215, 0),
        ToggleOff = Color3.fromRGB(100, 100, 100),
        
        Slider = Color3.fromRGB(255, 215, 0),
        SliderBackground = Color3.fromRGB(50, 40, 20),
        
        Dropdown = Color3.fromRGB(50, 40, 20),
        DropdownSelected = Color3.fromRGB(255, 215, 0),
        
        Input = Color3.fromRGB(50, 40, 20),
        InputFocus = Color3.fromRGB(60, 50, 30),
        
        ScrollBar = Color3.fromRGB(255, 215, 0),
        ScrollBarBackground = Color3.fromRGB(50, 40, 20),
        
        Shadow = Color3.fromRGB(20, 15, 5),
        
        Gradients = {
            Primary = {
                Color1 = Color3.fromRGB(255, 215, 0),
                Color2 = Color3.fromRGB(255, 235, 100)
            },
            Success = {
                Color1 = Color3.fromRGB(150, 255, 150),
                Color2 = Color3.fromRGB(100, 200, 100)
            }
        },
        
        Transparency = {
            Background = 0,
            Element = 0,
            Overlay = 0.3,
            Disabled = 0.5
        },
        
        Animations = {
            Duration = 0.3,
            Style = Enum.EasingStyle.Bounce,
            Direction = Enum.EasingDirection.Out
        }
    }
}

-- Tema padrão
Vortex.CurrentTheme = Vortex.Themes.Dark

--[[
    🎯 UTILITY FUNCTIONS - Funções utilitárias
]]
local Utility = {}

function Utility:DeepCopy(t)
    if type(t) ~= "table" then return t end
    local copy = {}
    for k, v in pairs(t) do
        if type(v) == "table" then
            copy[k] = self:DeepCopy(v)
        else
            copy[k] = v
        end
    end
    return copy
end

function Utility:Merge(t1, t2)
    local merged = self:DeepCopy(t1)
    for k, v in pairs(t2) do
        if type(v) == "table" and type(merged[k]) == "table" then
            merged[k] = self:Merge(merged[k], v)
        else
            merged[k] = v
        end
    end
    return merged
end

function Utility:Round(num, decimals)
    if not decimals then decimals = 0 end
    local mult = 10^decimals
    return math.floor(num * mult + 0.5) / mult
end

function Utility:Clamp(value, min, max)
    return math.max(min, math.min(max, value))
end

function Utility:Lerp(a, b, t)
    return a + (b - a) * t
end

function Utility:Map(value, inMin, inMax, outMin, outMax)
    return outMin + (outMax - outMin) * ((value - inMin) / (inMax - inMin))
end

function Utility:GenerateGUID()
    local template ='xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'
    return string.gsub(template, '[xy]', function(c)
        local v = (c == 'x') and math.random(0, 0xf) or math.random(8, 0xb)
        return string.format('%x', v)
    end)
end

function Utility:GetMousePosition()
    return UserInputService:GetMouseLocation()
end

function Utility:IsKeyDown(key)
    return UserInputService:IsKeyDown(key)
end

function Utility:IsMouseOverGui()
    return UserInputService:IsMouseOverGui()
end

--[[
    🎨 ANIMATION SYSTEM - Sistema de animações avançado
]]
local AnimationSystem = {}
AnimationSystem.ActiveAnimations = {}

function AnimationSystem:Create(target, properties, duration, easing, direction)
    local id = Utility:GenerateGUID()
    
    local animation = {
        Id = id,
        Target = target,
        Properties = properties,
        Duration = duration or 0.3,
        Easing = easing or Enum.EasingStyle.Quad,
        Direction = direction or Enum.EasingDirection.Out,
        StartTime = tick(),
        Complete = false,
        StartValues = {}
    }
    
    -- Salvar valores iniciais
    for prop, targetValue in pairs(properties) do
        if target[prop] ~= nil then
            animation.StartValues[prop] = target[prop]
        end
    end
    
    self.ActiveAnimations[id] = animation
    
    -- Conectar ao RenderStepped
    local connection
    connection = RunService.RenderStepped:Connect(function(dt)
        local anim = self.ActiveAnimations[id]
        if not anim then
            connection:Disconnect()
            return
        end
        
        local elapsed = tick() - anim.StartTime
        local progress = math.min(elapsed / anim.Duration, 1)
        
        -- Aplicar easing
        progress = self:ApplyEasing(progress, anim.Easing, anim.Direction)
        
        -- Atualizar propriedades
        for prop, targetValue in pairs(anim.Properties) do
            local startValue = anim.StartValues[prop]
            if startValue and target[prop] then
                if typeof(startValue) == "number" and typeof(targetValue) == "number" then
                    target[prop] = Utility:Lerp(startValue, targetValue, progress)
                elseif typeof(startValue) == "Color3" and typeof(targetValue) == "Color3" then
                    target[prop] = Color3.new(
                        Utility:Lerp(startValue.R, targetValue.R, progress),
                        Utility:Lerp(startValue.G, targetValue.G, progress),
                        Utility:Lerp(startValue.B, targetValue.B, progress)
                    )
                elseif typeof(startValue) == "UDim2" and typeof(targetValue) == "UDim2" then
                    target[prop] = UDim2.new(
                        Utility:Lerp(startValue.X.Scale, targetValue.X.Scale, progress),
                        Utility:Lerp(startValue.X.Offset, targetValue.X.Offset, progress),
                        Utility:Lerp(startValue.Y.Scale, targetValue.Y.Scale, progress),
                        Utility:Lerp(startValue.Y.Offset, targetValue.Y.Offset, progress)
                    )
                end
            end
        end
        
        if progress >= 1 then
            anim.Complete = true
            self.ActiveAnimations[id] = nil
            connection:Disconnect()
            
            if anim.Callback then
                anim.Callback()
            end
        end
    end)
    
    return id
end

function AnimationSystem:ApplyEasing(t, style, direction)
    if direction == Enum.EasingDirection.In then
        return self:EaseIn(t, style)
    elseif direction == Enum.EasingDirection.Out then
        return self:EaseOut(t, style)
    elseif direction == Enum.EasingDirection.InOut then
        return self:EaseInOut(t, style)
    end
    return t
end

function AnimationSystem:EaseIn(t, style)
    if style == Enum.EasingStyle.Quad then
        return t * t
    elseif style == Enum.EasingStyle.Cubic then
        return t * t * t
    elseif style == Enum.EasingStyle.Quart then
        return t * t * t * t
    elseif style == Enum.EasingStyle.Quint then
        return t * t * t * t * t
    elseif style == Enum.EasingStyle.Sine then
        return 1 - math.cos(t * math.pi / 2)
    elseif style == Enum.EasingStyle.Circular then
        return 1 - math.sqrt(1 - t * t)
    elseif style == Enum.EasingStyle.Back then
        local c1 = 1.70158
        local c3 = c1 + 1
        return c3 * t * t * t - c1 * t * t
    elseif style == Enum.EasingStyle.Elastic then
        if t == 0 then return 0 end
        if t == 1 then return 1 end
        return -math.pow(2, 10 * t - 10) * math.sin((t * 10 - 10.75) * ((2 * math.pi) / 3))
    elseif style == Enum.EasingStyle.Bounce then
        local n1 = 7.5625
        local d1 = 2.75
        if t < 1 / d1 then
            return n1 * t * t
        elseif t < 2 / d1 then
            t = t - 1.5 / d1
            return n1 * t * t + 0.75
        elseif t < 2.5 / d1 then
            t = t - 2.25 / d1
            return n1 * t * t + 0.9375
        else
            t = t - 2.625 / d1
            return n1 * t * t + 0.984375
        end
    end
    return t
end

function AnimationSystem:EaseOut(t, style)
    return 1 - self:EaseIn(1 - t, style)
end

function AnimationSystem:EaseInOut(t, style)
    return t < 0.5 and self:EaseIn(t * 2, style) / 2 or 1 - self:EaseIn((1 - t) * 2, style) / 2
end

function AnimationSystem:Cancel(id)
    if self.ActiveAnimations[id] then
        self.ActiveAnimations[id] = nil
        return true
    end
    return false
end

function AnimationSystem:CancelAll(target)
    for id, anim in pairs(self.ActiveAnimations) do
        if anim.Target == target then
            self.ActiveAnimations[id] = nil
        end
    end
end

--[[
    🖼️ ROUNDED CORNERS SYSTEM - Sistema de cantos arredondados
]]
local RoundedCorners = {}

function RoundedCorners:Create(parent, radius)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, radius)
    corner.Parent = parent
    return corner
end

function RoundedCorners:CreateCustom(parent, topLeft, topRight, bottomRight, bottomLeft)
    -- Criar cantos separados para controle individual
    local corners = {}
    
    if topLeft and topLeft > 0 then
        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, topLeft)
        corner.Parent = parent
        table.insert(corners, corner)
    end
    
    -- Nota: Para cantos diferentes precisaríamos de um sistema mais complexo
    -- Usando máscaras ou múltiplos frames
    
    return corners
end

--[[
    📦 OBJECT POOL - Sistema de pool de objetos
]]
local ObjectPool = {}
ObjectPool.Pools = {}

function ObjectPool:CreatePool(name, template, initialSize)
    local pool = {
        Name = name,
        Template = template,
        Available = {},
        InUse = {}
    }
    
    for i = 1, initialSize do
        local obj = template:Clone()
        obj.Parent = nil
        obj.Name = name .. "_" .. i
        table.insert(pool.Available, obj)
    end
    
    self.Pools[name] = pool
    return pool
end

function ObjectPool:Get(name)
    local pool = self.Pools[name]
    if not pool then return nil end
    
    local obj
    if #pool.Available > 0 then
        obj = table.remove(pool.Available)
    else
        obj = pool.Template:Clone()
    end
    
    table.insert(pool.InUse, obj)
    return obj
end

function ObjectPool:Return(obj)
    for name, pool in pairs(self.Pools) do
        for i, used in ipairs(pool.InUse) do
            if used == obj then
                table.remove(pool.InUse, i)
                table.insert(pool.Available, obj)
                obj.Parent = nil
                return true
            end
        end
    end
    return false
end

function ObjectPool:ClearPool(name)
    local pool = self.Pools[name]
    if not pool then return end
    
    for _, obj in ipairs(pool.InUse) do
        obj:Destroy()
    end
    
    for _, obj in ipairs(pool.Available) do
        obj:Destroy()
    end
    
    pool.InUse = {}
    pool.Available = {}
end

--[[
    🔧 ELEMENT BUILDER - Construtor de elementos
]]
local ElementBuilder = {}

function ElementBuilder:CreateBase(parent, theme)
    local frame = Instance.new("Frame")
    frame.BackgroundColor3 = theme.Background
    frame.BorderSizePixel = 0
    frame.Parent = parent
    
    -- Sombra
    local shadow = Instance.new("ImageLabel")
    shadow.Name = "Shadow"
    shadow.BackgroundTransparency = 1
    shadow.Image = "rbxassetid://6015897843"
    shadow.ImageColor3 = theme.Shadow
    shadow.ImageTransparency = 0.7
    shadow.ScaleType = Enum.ScaleType.Slice
    shadow.SliceCenter = Rect.new(10, 10, 10, 10)
    shadow.Size = UDim2.new(1, 10, 1, 10)
    shadow.Position = UDim2.new(0, -5, 0, -5)
    shadow.Parent = frame
    
    -- Cantos arredondados
    RoundedCorners:Create(frame, 8)
    
    return frame, shadow
end

function ElementBuilder:CreateText(parent, text, size, font, color, alignment)
    local label = Instance.new("TextLabel")
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextSize = size or 14
    label.Font = font or Enum.Font.Gotham
    label.TextColor3 = color or Color3.new(1, 1, 1)
    label.TextXAlignment = alignment or Enum.TextXAlignment.Left
    label.Size = UDim2.new(1, -20, 0, 20)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.Parent = parent
    
    return label
end

function ElementBuilder:CreateButton(parent, text, theme, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -20, 0, 35)
    button.Position = UDim2.new(0, 10, 0, 0)
    button.BackgroundColor3 = theme.Button
    button.Text = text
    button.TextColor3 = theme.Text
    button.Font = Enum.Font.Gotham
    button.TextSize = 14
    button.AutoButtonColor = false
    button.Parent = parent
    
    RoundedCorners:Create(button, 6)
    
    -- Hover effect
    button.MouseEnter:Connect(function()
        AnimationSystem:Create(button, {BackgroundColor3 = theme.ButtonHover}, 0.2)
    end)
    
    button.MouseLeave:Connect(function()
        AnimationSystem:Create(button, {BackgroundColor3 = theme.Button}, 0.2)
    end)
    
    button.MouseButton1Click:Connect(function()
        AnimationSystem:Create(button, {
            BackgroundColor3 = theme.ButtonPress,
            Size = UDim2.new(1, -24, 0, 31)
        }, 0.1)
        
        task.wait(0.1)
        
        AnimationSystem:Create(button, {
            BackgroundColor3 = theme.Button,
            Size = UDim2.new(1, -20, 0, 35)
        }, 0.1)
        
        if callback then
            pcall(callback)
        end
    end)
    
    return button
end

function ElementBuilder:CreateToggle(parent, text, theme, default, callback)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, -20, 0, 35)
    frame.Position = UDim2.new(0, 10, 0, 0)
    frame.BackgroundColor3 = theme.Tertiary
    frame.Parent = parent
    
    RoundedCorners:Create(frame, 6)
    
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -50, 1, 0)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = theme.Text
    label.Font = Enum.Font.Gotham
    label.TextSize = 14
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame
    
    local toggleFrame = Instance.new("Frame")
    toggleFrame.Size = UDim2.new(0, 40, 0, 20)
    toggleFrame.Position = UDim2.new(1, -50, 0.5, -10)
    toggleFrame.BackgroundColor3 = theme.Tertiary
    toggleFrame.Parent = frame
    
    RoundedCorners:Create(toggleFrame, 10)
    
    local indicator = Instance.new("Frame")
    indicator.Size = UDim2.new(0, 16, 0, 16)
    indicator.Position = default and UDim2.new(1, -21, 0.5, -8) or UDim2.new(0, 5, 0.5, -8)
    indicator.BackgroundColor3 = default and theme.ToggleOn or theme.ToggleOff
    indicator.Parent = toggleFrame
    
    RoundedCorners:Create(indicator, 8)
    
    local value = default or false
    
    frame.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            value = not value
            
            AnimationSystem:Create(indicator, {
                Position = value and UDim2.new(1, -21, 0.5, -8) or UDim2.new(0, 5, 0.5, -8),
                BackgroundColor3 = value and theme.ToggleOn or theme.ToggleOff
            }, 0.2, Enum.EasingStyle.Back)
            
            if callback then
                pcall(callback, value)
            end
        end
    end)
    
    return {
        Set = function(_, newValue)
            value = newValue
            indicator.Position = value and UDim2.new(1, -21, 0.5, -8) or UDim2.new(0, 5, 0.5, -8)
            indicator.BackgroundColor3 = value and theme.ToggleOn or theme.ToggleOff
        end,
        Get = function() return value end
    }
end

function ElementBuilder:CreateSlider(parent, text, theme, min, max, default, suffix, callback)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, -20, 0, 45)
    frame.Position = UDim2.new(0, 10, 0, 0)
    frame.BackgroundColor3 = theme.Tertiary
    frame.Parent = parent
    
    RoundedCorners:Create(frame, 6)
    
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -100, 0, 20)
    label.Position = UDim2.new(0, 10, 0, 5)
    label.BackgroundTransparency = 1
    label.Text = text
    label.TextColor3 = theme.Text
    label.Font = Enum.Font.Gotham
    label.TextSize = 14
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame
    
    local valueLabel = Instance.new("TextLabel")
    valueLabel.Size = UDim2.new(0, 50, 0, 20)
    valueLabel.Position = UDim2.new(1, -60, 0, 5)
    valueLabel.BackgroundTransparency = 1
    valueLabel.Text = tostring(default) .. (suffix or "")
    valueLabel.TextColor3 = theme.Accent
    valueLabel.Font = Enum.Font.GothamBold
    valueLabel.TextSize = 14
    valueLabel.TextXAlignment = Enum.TextXAlignment.Right
    valueLabel.Parent = frame
    
    local sliderBg = Instance.new("Frame")
    sliderBg.Size = UDim2.new(1, -20, 0, 6)
    sliderBg.Position = UDim2.new(0, 10, 0, 30)
    sliderBg.BackgroundColor3 = theme.SliderBackground
    sliderBg.Parent = frame
    
    RoundedCorners:Create(sliderBg, 3)
    
    local sliderFill = Instance.new("Frame")
    sliderFill.Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    sliderFill.BackgroundColor3 = theme.Slider
    sliderFill.Parent = sliderBg
    
    RoundedCorners:Create(sliderFill, 3)
    
    local dragButton = Instance.new("ImageButton")
    dragButton.Size = UDim2.new(0, 20, 0, 20)
    dragButton.Position = UDim2.new((default - min) / (max - min), -10, 0.5, -10)
    dragButton.BackgroundColor3 = theme.Slider
    dragButton.Image = "rbxassetid://3570695787"
    dragButton.ImageColor3 = Color3.new(1, 1, 1)
    dragButton.ScaleType = Enum.ScaleType.Fit
    dragButton.Parent = sliderBg
    
    RoundedCorners:Create(dragButton, 10)
    
    local value = default
    local dragging = false
    
    dragButton.MouseButton1Down:Connect(function()
        dragging = true
    end)
    
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    
    local function updateSlider(input)
        if not dragging then return end
        
        local mousePos = UserInputService:GetMouseLocation()
        local sliderPos = sliderBg.AbsolutePosition.X
        local sliderSize = sliderBg.AbsoluteSize.X
        
        local percent = (mousePos - sliderPos) / sliderSize
        percent = Utility:Clamp(percent, 0, 1)
        
        local newValue = min + (max - min) * percent
        newValue = Utility:Round(newValue, 2)
        
        if newValue ~= value then
            value = newValue
            valueLabel.Text = tostring(value) .. (suffix or "")
            sliderFill.Size = UDim2.new(percent, 0, 1, 0)
            dragButton.Position = UDim2.new(percent, -10, 0.5, -10)
            
            if callback then
                pcall(callback, value)
            end
        end
    end
    
    UserInputService.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement then
            updateSlider(input)
        end
    end)
    
    return {
        Set = function(_, newValue)
            value = Utility:Clamp(newValue, min, max)
            local percent = (value - min) / (max - min)
            valueLabel.Text = tostring(value) .. (suffix or "")
            sliderFill.Size = UDim2.new(percent, 0, 1, 0)
            dragButton.Position = UDim2.new(percent, -10, 0.5, -10)
        end,
        Get = function() return value end
    }
end

--[[
    🪟 WINDOW MANAGER - Gerenciador de janelas
]]
local WindowManager = {}
WindowManager.Windows = {}

function WindowManager:CreateWindow(config)
    config = config or {}
    
    local window = {
        Id = Utility:GenerateGUID(),
        Title = config.Title or "Vortex",
        Size = config.Size or UDim2.new(0, 600, 0, 400),
        Theme = Vortex.Themes[config.Theme] or Vortex.CurrentTheme,
        Config = config,
        Tabs = {},
        Elements = {},
        Connections = {},
        Destroyed = false
    }
    
    -- Criar ScreenGui
    window.Gui = Instance.new("ScreenGui")
    window.Gui.Name = "Vortex_" .. window.Id
    window.Gui.DisplayOrder = 100
    window.Gui.ResetOnSpawn = false
    ProtectGui(window.Gui)
    
    -- Frame principal
    window.Main, window.Shadow = ElementBuilder:CreateBase(window.Gui, window.Theme)
    window.Main.Size = window.Size
    window.Main.Position = config.Position or UDim2.new(0.5, -window.Size.X.Offset/2, 0.5, -window.Size.Y.Offset/2)
    
    -- Barra de título
    window.TitleBar = Instance.new("Frame")
    window.TitleBar.Size = UDim2.new(1, 0, 0, 35)
    window.TitleBar.BackgroundColor3 = window.Theme.Secondary
    window.TitleBar.BorderSizePixel = 0
    window.TitleBar.Parent = window.Main
    
    RoundedCorners:Create(window.TitleBar, 8)
    
    -- Título
    window.TitleLabel = Instance.new("TextLabel")
    window.TitleLabel.Size = UDim2.new(1, -100, 1, 0)
    window.TitleLabel.Position = UDim2.new(0, 15, 0, 0)
    window.TitleLabel.BackgroundTransparency = 1
    window.TitleLabel.Text = window.Title
    window.TitleLabel.TextColor3 = window.Theme.Text
    window.TitleLabel.Font = Enum.Font.GothamBold
    window.TitleLabel.TextSize = 16
    window.TitleLabel.TextXAlignment = Enum.TextXAlignment.Left
    window.TitleLabel.Parent = window.TitleBar
    
    -- Botões da janela
    local buttonSize = 25
    local buttonSpacing = 5
    
    -- Botão minimizar
    window.MinimizeBtn = Instance.new("ImageButton")
    window.MinimizeBtn.Size = UDim2.new(0, buttonSize, 0, buttonSize)
    window.MinimizeBtn.Position = UDim2.new(1, -(buttonSize * 3 + buttonSpacing * 3), 0.5, -buttonSize/2)
    window.MinimizeBtn.BackgroundTransparency = 1
    window.MinimizeBtn.Image = "rbxassetid://3570695787"
    window.MinimizeBtn.ImageColor3 = window.Theme.Text
    window.MinimizeBtn.ImageRectOffset = Vector2.new(0, 0)
    window.MinimizeBtn.ImageRectSize = Vector2.new(50, 50)
    window.MinimizeBtn.Parent = window.TitleBar
    
    -- Botão maximizar
    window.MaximizeBtn = Instance.new("ImageButton")
    window.MaximizeBtn.Size = UDim2.new(0, buttonSize, 0, buttonSize)
    window.MaximizeBtn.Position = UDim2.new(1, -(buttonSize * 2 + buttonSpacing * 2), 0.5, -buttonSize/2)
    window.MaximizeBtn.BackgroundTransparency = 1
    window.MaximizeBtn.Image = "rbxassetid://3570695787"
    window.MaximizeBtn.ImageColor3 = window.Theme.Text
    window.MaximizeBtn.ImageRectOffset = Vector2.new(50, 0)
    window.MaximizeBtn.ImageRectSize = Vector2.new(50, 50)
    window.MaximizeBtn.Parent = window.TitleBar
    
    -- Botão fechar
    window.CloseBtn = Instance.new("ImageButton")
    window.CloseBtn.Size = UDim2.new(0, buttonSize, 0, buttonSize)
    window.CloseBtn.Position = UDim2.new(1, -(buttonSize + buttonSpacing), 0.5, -buttonSize/2)
    window.CloseBtn.BackgroundTransparency = 1
    window.CloseBtn.Image = "rbxassetid://3570695787"
    window.CloseBtn.ImageColor3 = window.Theme.Text
    window.CloseBtn.ImageRectOffset = Vector2.new(100, 0)
    window.CloseBtn.ImageRectSize = Vector2.new(50, 50)
    window.CloseBtn.Parent = window.TitleBar
    
    -- Container para abas
    window.TabContainer = Instance.new("Frame")
    window.TabContainer.Size = UDim2.new(1, 0, 1, -35)
    window.TabContainer.Position = UDim2.new(0, 0, 0, 35)
    window.TabContainer.BackgroundTransparency = 1
    window.TabContainer.Parent = window.Main
    
    -- Sidebar para abas
    window.Sidebar = Instance.new("Frame")
    window.Sidebar.Size = UDim2.new(0, 150, 1, 0)
    window.Sidebar.BackgroundColor3 = window.Theme.Secondary
    window.Sidebar.BorderSizePixel = 0
    window.Sidebar.Parent = window.TabContainer
    
    -- Lista de abas
    window.TabList = Instance.new("ScrollingFrame")
    window.TabList.Size = UDim2.new(1, -10, 1, -10)
    window.TabList.Position = UDim2.new(0, 5, 0, 5)
    window.TabList.BackgroundTransparency = 1
    window.TabList.ScrollBarThickness = 4
    window.TabList.ScrollBarImageColor3 = window.Theme.ScrollBar
    window.TabList.CanvasSize = UDim2.new(0, 0, 0, 0)
    window.TabList.Parent = window.Sidebar
    
    local tabLayout = Instance.new("UIListLayout")
    tabLayout.Parent = window.TabList
    tabLayout.Padding = UDim.new(0, 5)
    tabLayout.SortOrder = Enum.SortOrder.LayoutOrder
    
    tabLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        window.TabList.CanvasSize = UDim2.new(0, 0, 0, tabLayout.AbsoluteContentSize.Y + 10)
    end)
    
    -- Container de conteúdo
    window.Content = Instance.new("Frame")
    window.Content.Size = UDim2.new(1, -150, 1, 0)
    window.Content.Position = UDim2.new(0, 150, 0, 0)
    window.Content.BackgroundTransparency = 1
    window.Content.Parent = window.TabContainer
    
    -- Sistema de abas
    function window:CreateTab(name, icon)
        local tab = {
            Name = name,
            Icon = icon,
            Elements = {},
            Window = window
        }
        
        -- Botão da aba
        tab.Button = Instance.new("TextButton")
        tab.Button.Size = UDim2.new(1, -10, 0, 35)
        tab.Button.Position = UDim2.new(0, 5, 0, 0)
        tab.Button.BackgroundColor3 = window.Theme.Tertiary
        tab.Button.Text = ""
        tab.Button.AutoButtonColor = false
        tab.Button.Parent = window.TabList
        
        RoundedCorners:Create(tab.Button, 6)
        
        -- Ícone da aba
        if icon then
            tab.IconLabel = Instance.new("ImageLabel")
            tab.IconLabel.Size = UDim2.new(0, 20, 0, 20)
            tab.IconLabel.Position = UDim2.new(0, 8, 0.5, -10)
            tab.IconLabel.BackgroundTransparency = 1
            tab.IconLabel.Image = icon
            tab.IconLabel.ImageColor3 = window.Theme.Text
            tab.IconLabel.Parent = tab.Button
        end
        
        -- Texto da aba
        tab.Label = Instance.new("TextLabel")
        tab.Label.Size = UDim2.new(1, -(icon and 36 or 20), 1, 0)
        tab.Label.Position = UDim2.new(0, (icon and 36 or 15), 0, 0)
        tab.Label.BackgroundTransparency = 1
        tab.Label.Text = name
        tab.Label.TextColor3 = window.Theme.Text
        tab.Label.Font = Enum.Font.Gotham
        tab.Label.TextSize = 14
        tab.Label.TextXAlignment = Enum.TextXAlignment.Left
        tab.Label.Parent = tab.Button
        
        -- Frame de conteúdo da aba
        tab.Content = Instance.new("ScrollingFrame")
        tab.Content.Size = UDim2.new(1, -20, 1, -20)
        tab.Content.Position = UDim2.new(0, 10, 0, 10)
        tab.Content.BackgroundTransparency = 1
        tab.Content.ScrollBarThickness = 4
        tab.Content.ScrollBarImageColor3 = window.Theme.ScrollBar
        tab.Content.Visible = false
        tab.Content.Parent = window.Content
        tab.Content.CanvasSize = UDim2.new(0, 0, 0, 0)
        
        local contentLayout = Instance.new("UIListLayout")
        contentLayout.Parent = tab.Content
        contentLayout.Padding = UDim.new(0, 8)
        contentLayout.SortOrder = Enum.SortOrder.LayoutOrder
        
        contentLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
            tab.Content.CanvasSize = UDim2.new(0, 0, 0, contentLayout.AbsoluteContentSize.Y + 20)
        end)
        
        -- Selecionar aba
        function tab:Select()
            if window.CurrentTab then
                window.CurrentTab.Button.BackgroundColor3 = window.Theme.Tertiary
                window.CurrentTab.Content.Visible = false
            end
            
            window.CurrentTab = tab
            tab.Button.BackgroundColor3 = window.Theme.Accent
            tab.Content.Visible = true
            
            -- Animar seleção
            AnimationSystem:Create(tab.Button, {
                BackgroundColor3 = window.Theme.Accent,
                Size = UDim2.new(1, -6, 0, 35)
            }, 0.2, Enum.EasingStyle.Back)
            
            task.wait(0.1)
            
            AnimationSystem:Create(tab.Button, {
                Size = UDim2.new(1, -10, 0, 35)
            }, 0.1)
        end
        
        tab.Button.MouseButton1Click:Connect(function()
            tab:Select()
        end)
        
        -- Elementos da aba
        function tab:CreateSection(name)
            local section = Instance.new("Frame")
            section.Size = UDim2.new(1, 0, 0, 30)
            section.BackgroundTransparency = 1
            section.Parent = tab.Content
            
            local line = Instance.new("Frame")
            line.Size = UDim2.new(1, -20, 0, 1)
            line.Position = UDim2.new(0, 10, 0, 20)
            line.BackgroundColor3 = window.Theme.Border
            line.Parent = section
            
            local label = Instance.new("TextLabel")
            label.Size = UDim2.new(1, -40, 0, 20)
            label.Position = UDim2.new(0, 20, 0, 0)
            label.BackgroundTransparency = 1
            label.Text = name
            label.TextColor3 = window.Theme.Accent
            label.Font = Enum.Font.GothamBold
            label.TextSize = 16
            label.TextXAlignment = Enum.TextXAlignment.Left
            label.Parent = section
            
            return section
        end
        
        function tab:CreateButton(config)
            local btn = ElementBuilder:CreateButton(tab.Content, config.Text, window.Theme, config.Callback)
            return btn
        end
        
        function tab:CreateToggle(config)
            local toggle = ElementBuilder:CreateToggle(tab.Content, config.Text, window.Theme, config.Default, config.Callback)
            return toggle
        end
        
        function tab:CreateSlider(config)
            local slider = ElementBuilder:CreateSlider(tab.Content, config.Text, window.Theme, config.Min, config.Max, config.Default, config.Suffix, config.Callback)
            return slider
        end
        
        function tab:CreateLabel(config)
            local label = Instance.new("TextLabel")
            label.Size = UDim2.new(1, -20, 0, 20)
            label.Position = UDim2.new(0, 10, 0, 0)
            label.BackgroundTransparency = 1
            label.Text = config.Text
            label.TextColor3 = config.Color or window.Theme.Text
            label.Font = config.Bold and Enum.Font.GothamBold or Enum.Font.Gotham
            label.TextSize = config.Size or 14
            label.TextXAlignment = Enum.TextXAlignment.Left
            label.Parent = tab.Content
            
            return label
        end
        
        function tab:CreateParagraph(config)
            local frame = Instance.new("Frame")
            frame.Size = UDim2.new(1, -20, 0, 0)
            frame.Position = UDim2.new(0, 10, 0, 0)
            frame.BackgroundColor3 = window.Theme.Tertiary
            frame.Parent = tab.Content
            
            RoundedCorners:Create(frame, 8)
            
            local title = Instance.new("TextLabel")
            title.Size = UDim2.new(1, -20, 0, 25)
            title.Position = UDim2.new(0, 10, 0, 10)
            title.BackgroundTransparency = 1
            title.Text = config.Title
            title.TextColor3 = window.Theme.Accent
            title.Font = Enum.Font.GothamBold
            title.TextSize = 16
            title.TextXAlignment = Enum.TextXAlignment.Left
            title.Parent = frame
            
            local content = Instance.new("TextLabel")
            content.Size = UDim2.new(1, -20, 0, 0)
            content.Position = UDim2.new(0, 10, 0, 40)
            content.BackgroundTransparency = 1
            content.Text = config.Content
            content.TextColor3 = window.Theme.Text
            content.Font = Enum.Font.Gotham
            content.TextSize = 14
            content.TextWrapped = true
            content.TextXAlignment = Enum.TextXAlignment.Left
            content.Parent = frame
            
            -- Ajustar altura baseado no conteúdo
            task.wait()
            content.Size = UDim2.new(1, -20, 0, content.TextBounds.Y)
            frame.Size = UDim2.new(1, -20, 0, content.TextBounds.Y + 50)
            
            return frame
        end
        
        table.insert(window.Tabs, tab)
        
        -- Selecionar primeira aba automaticamente
        if #window.Tabs == 1 then
            tab:Select()
        end
        
        return tab
    end
    
    -- Sistema de arrastar
    local dragging = false
    local dragOffset = Vector2.new()
    
    window.TitleBar.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            dragOffset = input.Position - window.Main.AbsolutePosition
        end
    end)
    
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            local pos = input.Position - dragOffset
            window.Main.Position = UDim2.fromOffset(pos.X, pos.Y)
        end
    end)
    
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    
    -- Eventos dos botões
    window.CloseBtn.MouseButton1Click:Connect(function()
        window:Destroy()
    end)
    
    window.MinimizeBtn.MouseButton1Click:Connect(function()
        if window.Minimized then
            -- Restaurar
            AnimationSystem:Create(window.Main, {
                Size = window.Size
            }, 0.3, Enum.EasingStyle.Back)
            window.Minimized = false
        else
            -- Minimizar
            AnimationSystem:Create(window.Main, {
                Size = UDim2.new(0, window.Size.X.Offset, 0, 35)
            }, 0.3, Enum.EasingStyle.Back)
            window.Minimized = true
        end
    end)
    
    window.MaximizeBtn.MouseButton1Click:Connect(function()
        if window.Maximized then
            -- Restaurar
            AnimationSystem:Create(window.Main, {
                Size = window.Size,
                Position = window.OldPosition or UDim2.new(0.5, -window.Size.X.Offset/2, 0.5, -window.Size.Y.Offset/2)
            }, 0.3)
            window.Maximized = false
        else
            -- Maximizar
            window.OldPosition = window.Main.Position
            AnimationSystem:Create(window.Main, {
                Size = UDim2.new(1, 0, 1, 0),
                Position = UDim2.new(0, 0, 0, 0)
            }, 0.3)
            window.Maximized = true
        end
    end)
    
    -- Métodos da janela
    function window:SetTheme(themeName)
        local newTheme = Vortex.Themes[themeName]
        if newTheme then
            self.Theme = newTheme
            
            -- Atualizar cores
            self.Main.BackgroundColor3 = newTheme.Background
            self.Shadow.ImageColor3 = newTheme.Shadow
            self.TitleBar.BackgroundColor3 = newTheme.Secondary
            self.TitleLabel.TextColor3 = newTheme.Text
            self.Sidebar.BackgroundColor3 = newTheme.Secondary
            
            self.MinimizeBtn.ImageColor3 = newTheme.Text
            self.MaximizeBtn.ImageColor3 = newTheme.Text
            self.CloseBtn.ImageColor3 = newTheme.Text
            
            -- Atualizar abas
            for _, tab in ipairs(self.Tabs) do
                if self.CurrentTab == tab then
                    tab.Button.BackgroundColor3 = newTheme.Accent
                else
                    tab.Button.BackgroundColor3 = newTheme.Tertiary
                end
                tab.Label.TextColor3 = newTheme.Text
            end
        end
    end
    
    function window:Destroy()
        if self.Destroyed then return end
        self.Destroyed = true
        
        -- Cancelar todas animações
        AnimationSystem:CancelAll(self.Main)
        
        -- Desconectar eventos
        for _, conn in ipairs(self.Connections) do
            conn:Disconnect()
        end
        
        -- Destruir GUI
        self.Gui:Destroy()
        
        -- Remover da lista
        for i, w in ipairs(WindowManager.Windows) do
            if w.Id == self.Id then
                table.remove(WindowManager.Windows, i)
                break
            end
        end
    end
    
    table.insert(WindowManager.Windows, window)
    Vortex.Stats.WindowsOpen = Vortex.Stats.WindowsOpen + 1
    
    return window
end

--[[
    🔔 NOTIFICATION SYSTEM - Sistema de notificações
]]
local NotificationSystem = {}
NotificationSystem.Notifications = {}
NotificationSystem.Container = nil

function NotificationSystem:Init()
    if self.Container then return end
    
    self.Container = Instance.new("ScreenGui")
    self.Container.Name = "Vortex_Notifications"
    self.Container.DisplayOrder = 200
    self.Container.ResetOnSpawn = false
    ProtectGui(self.Container)
    
    local holder = Instance.new("Frame")
    holder.Size = UDim2.new(0, 350, 1, 0)
    holder.Position = UDim2.new(1, -360, 0, 10)
    holder.BackgroundTransparency = 1
    holder.Parent = self.Container
    
    local layout = Instance.new("UIListLayout")
    layout.Parent = holder
    layout.Padding = UDim.new(0, 10)
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.VerticalAlignment = Enum.VerticalAlignment.Bottom
    
    self.Layout = layout
    self.Holder = holder
end

function NotificationSystem:Notify(config)
    self:Init()
    
    config = config or {}
    
    local notification = Instance.new("Frame")
    notification.Size = UDim2.new(1, 0, 0, 0)
    notification.BackgroundColor3 = Vortex.CurrentTheme.Secondary
    notification.BorderSizePixel = 0
    notification.Parent = self.Holder
    notification.ClipsDescendants = true
    
    RoundedCorners:Create(notification, 8)
    
    -- Sombra
    local shadow = Instance.new("ImageLabel")
    shadow.Name = "Shadow"
    shadow.BackgroundTransparency = 1
    shadow.Image = "rbxassetid://6015897843"
    shadow.ImageColor3 = Vortex.CurrentTheme.Shadow
    shadow.ImageTransparency = 0.7
    shadow.ScaleType = Enum.ScaleType.Slice
    shadow.SliceCenter = Rect.new(10, 10, 10, 10)
    shadow.Size = UDim2.new(1, 10, 1, 10)
    shadow.Position = UDim2.new(0, -5, 0, -5)
    shadow.Parent = notification
    
    -- Ícone
    if config.Icon then
        local icon = Instance.new("ImageLabel")
        icon.Size = UDim2.new(0, 30, 0, 30)
        icon.Position = UDim2.new(0, 15, 0, 15)
        icon.BackgroundTransparency = 1
        icon.Image = config.Icon
        icon.ImageColor3 = config.IconColor or Vortex.CurrentTheme.Accent
        icon.Parent = notification
    end
    
    -- Título
    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, -(config.Icon and 60 or 30), 0, 20)
    title.Position = UDim2.new(0, (config.Icon and 55 or 15), 0, 10)
    title.BackgroundTransparency = 1
    title.Text = config.Title or "Notificação"
    title.TextColor3 = Vortex.CurrentTheme.Text
    title.Font = Enum.Font.GothamBold
    title.TextSize = 16
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Parent = notification
    
    -- Mensagem
    local message = Instance.new("TextLabel")
    message.Size = UDim2.new(1, -(config.Icon and 60 or 30), 0, 0)
    message.Position = UDim2.new(0, (config.Icon and 55 or 15), 0, 35)
    message.BackgroundTransparency = 1
    message.Text = config.Message or ""
    message.TextColor3 = Vortex.CurrentTheme.TextMuted
    message.Font = Enum.Font.Gotham
    message.TextSize = 14
    message.TextWrapped = true
    message.TextXAlignment = Enum.TextXAlignment.Left
    message.Parent = notification
    
    -- Ajustar altura
    task.wait()
    message.Size = UDim2.new(1, -(config.Icon and 60 or 30), 0, message.TextBounds.Y)
    notification.Size = UDim2.new(1, 0, 0, message.TextBounds.Y + 60)
    
    -- Botão fechar
    local closeBtn = Instance.new("ImageButton")
    closeBtn.Size = UDim2.new(0, 20, 0, 20)
    closeBtn.Position = UDim2.new(1, -30, 0, 15)
    closeBtn.BackgroundTransparency = 1
    closeBtn.Image = "rbxassetid://3570695787"
    closeBtn.ImageColor3 = Vortex.CurrentTheme.Text
    closeBtn.ImageRectOffset = Vector2.new(100, 0)
    closeBtn.ImageRectSize = Vector2.new(50, 50)
    closeBtn.Parent = notification
    
    closeBtn.MouseButton1Click:Connect(function()
        self:Remove(notification)
    end)
    
    -- Animação de entrada
    notification.Size = UDim2.new(1, 0, 0, 0)
    AnimationSystem:Create(notification, {
        Size = UDim2.new(1, 0, 0, message.TextBounds.Y + 60)
    }, 0.3, Enum.EasingStyle.Back)
    
    -- Auto remover após duração
    if config.Duration then
        task.wait(config.Duration)
        if notification and notification.Parent then
            self:Remove(notification)
        end
    end
    
    return notification
end

function NotificationSystem:Remove(notification)
    if not notification or not notification.Parent then return end
    
    AnimationSystem:Create(notification, {
        Size = UDim2.new(1, 0, 0, 0),
        BackgroundTransparency = 1
    }, 0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
    
    task.wait(0.2)
    
    if notification and notification.Parent then
        notification:Destroy()
    end
end

--[[
    🗂️ CONFIG SYSTEM - Sistema de configurações
]]
local ConfigSystem = {}
ConfigSystem.Configs = {}

function ConfigSystem:SaveConfig(name, data)
    if not FileSystem:EnsureFolder("Vortex/Configs") then
        return false
    end
    
    local path = "Vortex/Configs/" .. name .. ".json"
    local json = HttpService:JSONEncode(data)
    
    return FileSystem:WriteFile(path, json)
end

function ConfigSystem:LoadConfig(name)
    local path = "Vortex/Configs/" .. name .. ".json"
    local data = FileSystem:ReadFile(path)
    
    if data then
        local success, decoded = pcall(HttpService.JSONDecode, HttpService, data)
        if success then
            return decoded
        end
    end
    
    return nil
end

function ConfigSystem:ListConfigs()
    if not FileSystem:EnsureFolder("Vortex/Configs") then
        return {}
    end
    
    local files = FileSystem:ListFiles("Vortex/Configs")
    local configs = {}
    
    for _, file in ipairs(files) do
        if file:match("%.json$") then
            local name = file:match("([^/\\]+)%.json$")
            table.insert(configs, name)
        end
    end
    
    return configs
end

function ConfigSystem:DeleteConfig(name)
    local path = "Vortex/Configs/" .. name .. ".json"
    return FileSystem:DeleteFile(path)
end

--[[
    🔑 KEY SYSTEM - Sistema de chaves
]]
local KeySystem = {}

function KeySystem:Show(config)
    config = config or {}
    
    local gui = Instance.new("ScreenGui")
    gui.Name = "Vortex_KeySystem"
    gui.DisplayOrder = 300
    gui.ResetOnSpawn = false
    ProtectGui(gui)
    
    local blur = Instance.new("Frame")
    blur.Size = UDim2.new(1, 0, 1, 0)
    blur.BackgroundColor3 = Color3.new(0, 0, 0)
    blur.BackgroundTransparency = 0.5
    blur.Parent = gui
    
    local window = Instance.new("Frame")
    window.Size = UDim2.new(0, 400, 0, 250)
    window.Position = UDim2.new(0.5, -200, 0.5, -125)
    window.BackgroundColor3 = Vortex.CurrentTheme.Background
    window.BorderSizePixel = 0
    window.Parent = gui
    
    RoundedCorners:Create(window, 12)
    
    -- Sombra
    local shadow = Instance.new("ImageLabel")
    shadow.Name = "Shadow"
    shadow.BackgroundTransparency = 1
    shadow.Image = "rbxassetid://6015897843"
    shadow.ImageColor3 = Vortex.CurrentTheme.Shadow
    shadow.ImageTransparency = 0.5
    shadow.ScaleType = Enum.ScaleType.Slice
    shadow.SliceCenter = Rect.new(10, 10, 10, 10)
    shadow.Size = UDim2.new(1, 10, 1, 10)
    shadow.Position = UDim2.new(0, -5, 0, -5)
    shadow.Parent = window
    
    -- Título
    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, 0, 0, 50)
    title.BackgroundTransparency = 1
    title.Text = config.Title or "Key System"
    title.TextColor3 = Vortex.CurrentTheme.Text
    title.Font = Enum.Font.GothamBold
    title.TextSize = 24
    title.Parent = window
    
    -- Subtítulo
    local subtitle = Instance.new("TextLabel")
    subtitle.Size = UDim2.new(1, -40, 0, 30)
    subtitle.Position = UDim2.new(0, 20, 0, 50)
    subtitle.BackgroundTransparency = 1
    subtitle.Text = config.Subtitle or "Insira a chave para continuar"
    subtitle.TextColor3 = Vortex.CurrentTheme.TextMuted
    subtitle.Font = Enum.Font.Gotham
    subtitle.TextSize = 14
    subtitle.TextWrapped = true
    subtitle.Parent = window
    
    -- Input
    local inputBg = Instance.new("Frame")
    inputBg.Size = UDim2.new(1, -40, 0, 40)
    inputBg.Position = UDim2.new(0, 20, 0, 90)
    inputBg.BackgroundColor3 = Vortex.CurrentTheme.Input
    inputBg.Parent = window
    
    RoundedCorners:Create(inputBg, 8)
    
    local input = Instance.new("TextBox")
    input.Size = UDim2.new(1, -20, 1, 0)
    input.Position = UDim2.new(0, 10, 0, 0)
    input.BackgroundTransparency = 1
    input.PlaceholderText = "Chave..."
    input.PlaceholderColor3 = Vortex.CurrentTheme.TextMuted
    input.Text = ""
    input.TextColor3 = Vortex.CurrentTheme.Text
    input.Font = Enum.Font.Gotham
    input.TextSize = 16
    input.ClearTextOnFocus = false
    input.Parent = inputBg
    
    -- Botão
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -40, 0, 40)
    button.Position = UDim2.new(0, 20, 0, 140)
    button.BackgroundColor3 = Vortex.CurrentTheme.Accent
    button.Text = "Verificar"
    button.TextColor3 = Vortex.CurrentTheme.Text
    button.Font = Enum.Font.GothamBold
    button.TextSize = 16
    button.AutoButtonColor = false
    button.Parent = window
    
    RoundedCorners:Create(button, 8)
    
    local attempts = config.Attempts or 3
    
    button.MouseButton1Click:Connect(function()
        local key = input.Text
        
        if key == config.Key then
            -- Chave correta
            AnimationSystem:Create(window, {
                BackgroundColor3 = Vortex.CurrentTheme.Success,
                Size = UDim2.new(0, 380, 0, 230)
            }, 0.2)
            
            task.wait(0.2)
            
            gui:Destroy()
            
            if config.Callback then
                pcall(config.Callback, true)
            end
        else
            -- Chave errada
            attempts = attempts - 1
            
            AnimationSystem:Create(window, {
                Position = UDim2.new(0.5, -220, 0.5, -125)
            }, 0.05)
            
            task.wait(0.05)
            
            AnimationSystem:Create(window, {
                Position = UDim2.new(0.5, -180, 0.5, -125)
            }, 0.05)
            
            task.wait(0.05)
            
            AnimationSystem:Create(window, {
                Position = UDim2.new(0.5, -200, 0.5, -125)
            }, 0.05)
            
            if attempts <= 0 then
                button.Text = "Sem tentativas"
                button.BackgroundColor3 = Vortex.CurrentTheme.Error
                button.Active = false
                
                task.wait(1)
                
                if config.OnFail then
                    pcall(config.OnFail)
                end
            end
        end
    end)
    
    return gui
end

--[[
    🌟 VORTEX MAIN API - API principal
]]
function Vortex:CreateWindow(config)
    return WindowManager:CreateWindow(config)
end

function Vortex:Notify(config)
    return NotificationSystem:Notify(config)
end

function Vortex:ShowKeySystem(config)
    return KeySystem:Show(config)
end

function Vortex:SetTheme(themeName)
    if self.Themes[themeName] then
        self.CurrentTheme = self.Themes[themeName]
        return true
    end
    return false
end

function Vortex:GetThemes()
    local themes = {}
    for name, theme in pairs(self.Themes) do
        table.insert(themes, name)
    end
    return themes
end

function Vortex:GetExecutorInfo()
    return ExecutorInfo
end

function Vortex:GetStats()
    return self.Stats
end

function Vortex:DestroyAll()
    for _, window in ipairs(WindowManager.Windows) do
        window:Destroy()
    end
    
    if NotificationSystem.Container then
        NotificationSystem.Container:Destroy()
        NotificationSystem.Container = nil
    end
    
    self.Windows = {}
    self.Stats.WindowsOpen = 0
end

--[[
    📊 LOADING SCREEN - Tela de carregamento
]]
function Vortex:ShowLoadingScreen(text)
    local gui = Instance.new("ScreenGui")
    gui.Name = "Vortex_Loading"
    gui.DisplayOrder = 1000
    gui.ResetOnSpawn = false
    ProtectGui(gui)
    
    local blur = Instance.new("Frame")
    blur.Size = UDim2.new(1, 0, 1, 0)
    blur.BackgroundColor3 = Color3.new(0, 0, 0)
    blur.BackgroundTransparency = 0.7
    blur.Parent = gui
    
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0, 300, 0, 150)
    frame.Position = UDim2.new(0.5, -150, 0.5, -75)
    frame.BackgroundColor3 = self.CurrentTheme.Background
    frame.BorderSizePixel = 0
    frame.Parent = gui
    
    RoundedCorners:Create(frame, 12)
    
    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, 0, 0, 50)
    title.BackgroundTransparency = 1
    title.Text = "Vortex"
    title.TextColor3 = self.CurrentTheme.Accent
    title.Font = Enum.Font.GothamBold
    title.TextSize = 32
    title.Parent = frame
    
    local loading = Instance.new("TextLabel")
    loading.Size = UDim2.new(1, -40, 0, 30)
    loading.Position = UDim2.new(0, 20, 0, 60)
    loading.BackgroundTransparency = 1
    loading.Text = text or "Carregando..."
    loading.TextColor3 = self.CurrentTheme.Text
    loading.Font = Enum.Font.Gotham
    loading.TextSize = 16
    loading.Parent = frame
    
    -- Spinner
    local spinner = Instance.new("ImageLabel")
    spinner.Size = UDim2.new(0, 30, 0, 30)
    spinner.Position = UDim2.new(0.5, -15, 0, 100)
    spinner.BackgroundTransparency = 1
    spinner.Image = "rbxassetid://6023426926"
    spinner.ImageColor3 = self.CurrentTheme.Accent
    spinner.Parent = frame
    
    -- Animação do spinner
    local angle = 0
    local connection
    connection = RunService.RenderStepped:Connect(function()
        angle = angle + 5
        spinner.Rotation = angle
    end)
    
    return {
        Gui = gui,
        Connection = connection,
        Close = function()
            connection:Disconnect()
            gui:Destroy()
        end
    }
end

--[[
    🚀 INITIALIZATION - Inicialização
]]
local startTime = tick()

-- Criar pasta Vortex
FileSystem:EnsureFolder("Vortex")
FileSystem:EnsureFolder("Vortex/Configs")
FileSystem:EnsureFolder("Vortex/Themes")
FileSystem:EnsureFolder("Vortex/Logs")

-- Registrar stats
Vortex.Stats.LoadTime = tick() - startTime

-- Log
if Vortex.Debug then
    print(string.format("Vortex UI Library loaded in %.2fs", Vortex.Stats.LoadTime))
    print("Executor:", ExecutorInfo.Name)
    print("Features:", ExecutorInfo.Features)
end

--[[
    📝 DOCUMENTATION - Documentação
]]
Vortex.Documentation = {
    Version = "2.0.0",
    Author = "Vortex Development Team",
    
    Methods = {
        CreateWindow = "Cria uma nova janela",
        Notify = "Mostra uma notificação",
        ShowKeySystem = "Mostra o sistema de chaves",
        SetTheme = "Muda o tema atual",
        GetThemes = "Retorna lista de temas disponíveis",
        GetExecutorInfo = "Retorna informações do executor",
        GetStats = "Retorna estatísticas da library",
        DestroyAll = "Destroi todas as janelas",
        ShowLoadingScreen = "Mostra tela de carregamento"
    },
    
    WindowMethods = {
        CreateTab = "Cria uma nova aba",
        SetTheme = "Muda o tema da janela",
        Destroy = "Destroi a janela"
    },
    
    TabMethods = {
        CreateSection = "Cria uma seção",
        CreateButton = "Cria um botão",
        CreateToggle = "Cria um toggle",
        CreateSlider = "Cria um slider",
        CreateLabel = "Cria um label",
        CreateParagraph = "Cria um parágrafo",
        Select = "Seleciona a aba"
    }
}

-- Retornar API
return Vortex
