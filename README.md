
--==================================================
--          PAINEL ADMIN PITER
--              WINDUI V2
--==================================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer

-- CONFIGURAÇÕES
local CONFIG = {
    Title = "PAINEL ADMIN PITER",
    Owner = "Torradinhosdeleite",
    Model = "gemini-3.1-flash-lite-preview"
}

-- 20 IDIOMAS
local Languages = {
    "Português",
    "English",
    "Español",
    "Français",
    "Deutsch",
    "Italiano",
    "日本語",
    "한국어",
    "中文",
    "Русский",
    "العربية",
    "हिन्दी",
    "Türkçe",
    "Polski",
    "Nederlands",
    "Svenska",
    "Norsk",
    "Dansk",
    "ไทย",
    "Bahasa Indonesia"
}

local SelectedLanguage = "Português"

-- TRADUÇÕES
local Translations = {
    ["Português"] = {
        Commands = "Comandos",
        Settings = "Configurações",
        Players = "Selecionar jogador",
        Language = "Idioma",
        Protected = "Jogador protegido",
        Owner = "DONO"
    },

    ["English"] = {
        Commands = "Commands",
        Settings = "Settings",
        Players = "Select player",
        Language = "Language",
        Protected = "Protected player",
        Owner = "OWNER"
    },

    ["Español"] = {
        Commands = "Comandos",
        Settings = "Configuración",
        Players = "Seleccionar jugador",
        Language = "Idioma",
        Protected = "Jugador protegido",
        Owner = "DUEÑO"
    },

    ["Français"] = {
        Commands = "Commandes",
        Settings = "Paramètres",
        Players = "Choisir joueur",
        Language = "Langue",
        Protected = "Joueur protégé",
        Owner = "PROPRIÉTAIRE"
    },

    ["Deutsch"] = {
        Commands = "Befehle",
        Settings = "Einstellungen",
        Players = "Spieler auswählen",
        Language = "Sprache",
        Protected = "Geschützter Spieler",
        Owner = "BESITZER"
    }
}

local function Translate(key)
    local language = Translations[SelectedLanguage]
        or Translations["English"]

    return language[key] or key
end

-- WINDUI
local WindUI = loadstring(game:HttpGet(
    "https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"
))()

local Window = WindUI:CreateWindow({
    Title = CONFIG.Title,
    Icon = "star",
    Author = "",
    Folder = "PiterAdmin",
    Size = UDim2.fromOffset(580, 460),
    Transparent = true,
    Theme = nil,
    Resizable = false,
    SideBarWidth = 200,
    BackgroundImageTransparency = 0.42,
    HideSearchBar = true,
    ScrollBarEnabled = true,
})

local function CreateTab(name, icon)
    return Window:Tab({
        Title = name,
        Icon = icon,
        Locked = false
    })
end

--==================================================
-- COMANDOS
--==================================================

local Commands = CreateTab("Comandos", "terminal")

local CommandSection = Commands:Section({
    Title = "Admin",
    Icon = "shield",
    Opened = true
})

local TargetName = nil

local function GetPlayers()
    local list = {}

    for _, player in ipairs(Players:GetPlayers()) do
        table.insert(list, player.Name)
    end

    return list
end

CommandSection:Dropdown({
    Title = "Selecionar jogador",
    Values = GetPlayers(),
    Value = "",
    Callback = function(value)
        TargetName = value
    end
})

local function CommandButton(name)
    CommandSection:Button({
        Title = name,
        Desc = "Requer integração administrativa autorizada",
        Callback = function()
            if not TargetName then
                warn("Selecione um jogador.")
                return
            end

            if TargetName:lower() == CONFIG.Owner:lower() then
                warn("Este jogador está protegido.")
                return
            end

            warn("Comando aguardando autorização do servidor:", name)
        end
    })
end

CommandButton("Kick")
CommandButton("Kill")
CommandButton("Jail")
CommandButton("Unjail")
CommandButton("Explode")
CommandButton("Fling")

Players.PlayerAdded:Connect(function()
    -- Atualização da lista requer atualizar o Dropdown
end)

--==================================================
-- PROTEÇÃO DO DONO
--==================================================

local function IsOwner(player)
    return player.Name:lower() == CONFIG.Owner:lower()
end

--==================================================
-- TAG DONO ARCO-ÍRIS
--==================================================

local function CreateOwnerTag(player)
    if not IsOwner(player) then return end

    local function Apply(character)
        local head = character:WaitForChild("Head", 10)
        if not head then return end

        local old = head:FindFirstChild("PiterOwnerTag")
        if old then old:Destroy() end

        local Billboard = Instance.new("BillboardGui")
        Billboard.Name = "PiterOwnerTag"
        Billboard.Size = UDim2.fromOffset(180, 48)
        Billboard.StudsOffset = Vector3.new(0, 3, 0)
        Billboard.AlwaysOnTop = true
        Billboard.Adornee = head
        Billboard.Parent = head

        local Label = Instance.new("TextLabel")
        Label.Size = UDim2.fromScale(1, 1)
        Label.BackgroundTransparency = 1
        Label.Text = "DONO"
        Label.TextColor3 = Color3.new(1, 1, 1)
        Label.TextStrokeTransparency = 0
        Label.TextStrokeColor3 = Color3.new(0, 0, 0)
        Label.Font = Enum.Font.GothamBlack
        Label.TextScaled = true
        Label.Parent = Billboard

        local Stroke = Instance.new("UIStroke")
        Stroke.Thickness = 2
        Stroke.Parent = Label

        task.spawn(function()
            local hue = 0

            while Billboard.Parent do
                hue = (hue + 0.005) % 1

                local color = Color3.fromHSV(hue, 1, 1)
                Label.TextColor3 = color
                Stroke.Color = color

                RunService.RenderStepped:Wait()
            end
        end)
    end

    if player.Character then
        task.spawn(Apply, player.Character)
    end

    player.CharacterAdded:Connect(Apply)
end

for _, player in ipairs(Players:GetPlayers()) do
    CreateOwnerTag(player)
end

Players.PlayerAdded:Connect(CreateOwnerTag)

--==================================================
-- SERVIDORES ADMIN
--==================================================

local Servers = CreateTab("Servidores Admin", "server")

local ServerSection = Servers:Section({
    Title = "Usuários",
    Icon = "users",
    Opened = true
})

ServerSection:Paragraph({
    Title = "Servidores",
    Desc = "Aguardando conexão com o serviço global."
})

ServerSection:Paragraph({
    Title = "Usuários online",
    Desc = "0 identificados"
})

--==================================================
-- MENSAGENS
--==================================================

local Messages = CreateTab("Mensagens", "message-square")

local MessageSection = Messages:Section({
    Title = "Mensagens",
    Icon = "messages-square",
    Opened = true
})

MessageSection:Paragraph({
    Title = "Histórico",
    Desc = "As mensagens recebidas aparecerão aqui."
})

local MessageText = ""

MessageSection:Input({
    Title = "Mensagem",
    Placeholder = "Digite sua mensagem...",
    Callback = function(value)
        MessageText = value
    end
})

MessageSection:Button({
    Title = "Enviar",
    Callback = function()
        if MessageText == "" then return end
        warn("Configure o serviço de mensagens.")
    end
})

--==================================================
-- VERIFICAÇÃO
--==================================================

local Verify = CreateTab("Verificação", "shield-check")

local VerifySection = Verify:Section({
    Title = "Identificação",
    Opened = true
})

VerifySection:Button({
    Title = "Verificar usuários",
    Callback = function()
        warn("Aguardando serviço de identificação.")
    end
})

--==================================================
-- PITER AI
--==================================================

local AI = CreateTab("Piter AI", "bot")

local AISection = AI:Section({
    Title = "Gemini AI",
    Icon = "sparkles",
    Opened = true
})

local AIText = ""

AISection:Paragraph({
    Title = "Modelo",
    Desc = CONFIG.Model
})

AISection:Input({
    Title = "Mensagem",
    Placeholder = "Peça um script...",
    Callback = function(value)
        AIText = value
    end
})

AISection:Button({
    Title = "Enviar",
    Callback = function()
        if AIText == "" then return end
        warn("Configure o backend Gemini.")
    end
})

--==================================================
-- PESQUISA
--==================================================

local Search = CreateTab("Pesquisa", "search")

local SearchSection = Search:Section({
    Title = "Pesquisar scripts",
    Opened = true
})

local SearchText = ""

SearchSection:Input({
    Title = "Pesquisar",
    Placeholder = "Nome do script...",
    Callback = function(value)
        SearchText = value
    end
})

SearchSection:Button({
    Title = "Pesquisar",
    Callback = function()
        if SearchText == "" then return end
        warn("Configure o serviço de pesquisa.")
    end
})

SearchSection:Paragraph({
    Title = "Resultados",
    Desc = "Os resultados aparecerão aqui."
})

--==================================================
-- EDITOR LUA
--==================================================

local Editor = CreateTab("Editor Lua", "code")

local EditorSection = Editor:Section({
    Title = "Código Lua",
    Opened = true
})

local CodeText = ""

EditorSection:Input({
    Title = "Código",
    Placeholder = "Cole seu código aqui...",
    Callback = function(value)
        CodeText = value
    end
})

EditorSection:Button({
    Title = "Copiar código",
    Callback = function()
        if setclipboard then
            setclipboard(CodeText)
        end
    end
})

--==================================================
-- CONFIGURAÇÕES
--==================================================

local Settings = CreateTab("Configurações", "settings")

local SettingsSection = Settings:Section({
    Title = "Personalização",
    Icon = "settings",
    Opened = true
})

SettingsSection:Dropdown({
    Title = "Selecionar idioma",
    Values = Languages,
    Value = SelectedLanguage,
    Callback = function(value)
        SelectedLanguage = value

        print("Idioma selecionado:", value)
        print("Comandos:", Translate("Commands"))
        print("Configurações:", Translate("Settings"))
    end
})

SettingsSection:Paragraph({
    Title = "Versão",
    Desc = "PAINEL ADMIN PITER V2"
})

print("PAINEL ADMIN PITER CARREGADO")
