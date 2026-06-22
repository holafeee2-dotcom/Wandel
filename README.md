local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")
local HttpService = game:GetService("HttpService")

local KEY_API = "https://key-system--manchido609.replit.app/check?key="
local KEY_VALIDATED = false

-- Función para validar key
local function ValidateKey(key)
    local success, response = pcall(function()
        local data = HttpService:GetAsync(KEY_API .. key)
        return HttpService:JSONDecode(data)
    end)
    
    if success and response and response.valid then
        KEY_VALIDATED = true
        return true
    end
    return false
end

if not game:IsLoaded() then game.Loaded:Wait() end
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

if PlayerGui:FindFirstChild("BEJANHUB") then
    PlayerGui.BEJANHUB:Destroy()
end

local sg = Instance.new("ScreenGui", PlayerGui)
sg.Name = "BEJANHUB"
sg.ResetOnSpawn = false

-- VARIABLES
local Hitbox_Size = 15
local Hitbox_Enabled = false
local ESP_Enabled = false

-- FUNCIÓN ARRASTRE
local function MakeDraggable(gui)
    local dragging, dragInput, dragStart, startPos

    gui.InputBegan:Connect(function(input)  
        if input.UserInputType == Enum.UserInputType.MouseButton1 then  
            dragging = true  
            dragStart = input.Position  
            startPos = gui.Position  
        end  
    end)  

    game:GetService("UserInputService").InputChanged:Connect(function(input)  
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then  
            local delta = input.Position - dragStart  
            gui.Position = UDim2.new(  
                startPos.X.Scale,  
                startPos.X.Offset + delta.X,  
                startPos.Y.Scale,  
                startPos.Y.Offset + delta.Y  
            )  
        end  
    end)  

    gui.InputEnded:Connect(function(input)  
        if input.UserInputType == Enum.UserInputType.MouseButton1 then  
            dragging = false  
        end  
    end)
end

-- HITBOX
local function ManageHitbox()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild("Head") then
            local head = p.Character.Head
            local hum = p.Character:FindFirstChild("Humanoid")

            if Hitbox_Enabled and hum and hum.Health > 0 then  
                head.Size = Vector3.new(Hitbox_Size, Hitbox_Size, Hitbox_Size)  
                head.Transparency = 0.7  
                head.CanCollide = false  
                head.Massless = true  
            else  
                head.Size = Vector3.new(1.2, 1, 1)  
                head.Transparency = 0  
                head.CanCollide = true  
            end  
        end  
    end
end

RunService.Heartbeat:Connect(ManageHitbox)

-- ESP
local function ApplyESP()
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character then
            local char = p.Character
            local highlight = char:FindFirstChild("BEJANCHAMS")

            if ESP_Enabled then  
                if not highlight then  
                    highlight = Instance.new("Highlight", char)  
                    highlight.Name = "BEJANCHAMS"  
                    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop  
                    highlight.FillTransparency = 0.5  
                    highlight.OutlineTransparency = 0  
                end  

                highlight.FillColor = Color3.fromHSV(tick() % 5 / 5, 1, 1)  
                highlight.OutlineColor = Color3.new(1, 1, 1)  
            else  
                if highlight then  
                    highlight:Destroy()  
                end  
            end  
        end  
    end
end

RunService.RenderStepped:Connect(ApplyESP)

-- INTERFAZ
local function AbrirMenu()
    -- BOTÓN WANDEL  
    local OpenBtn = Instance.new("TextButton", sg)  
    OpenBtn.Size = UDim2.new(0, 60, 0, 60)  
    OpenBtn.Position = UDim2.new(0, 20, 0.5, 0)  
    OpenBtn.BackgroundColor3 = Color3.fromRGB(0, 120, 255)  
    OpenBtn.Text = "WANDEL"  
    OpenBtn.TextColor3 = Color3.new(1,1,1)  
    OpenBtn.TextScaled = true  

    Instance.new("UICorner", OpenBtn).CornerRadius = UDim.new(1, 0)  

    MakeDraggable(OpenBtn)  

    -- MENU  
    local main = Instance.new("Frame", sg)  
    main.Size = UDim2.new(0, 190, 0, 300)  
    main.Position = UDim2.new(0.5, -95, 0.5, -150)  
    main.BackgroundColor3 = Color3.fromRGB(20, 20, 20)  
    main.Visible = false  

    Instance.new("UICorner", main)  

    MakeDraggable(main)  

    OpenBtn.MouseButton1Click:Connect(function()  
        main.Visible = not main.Visible  
    end)  

    -- TITULO  
    local titulo = Instance.new("TextLabel", main)  
    titulo.Size = UDim2.new(1, 0, 0, 35)  
    titulo.BackgroundTransparency = 1  
    titulo.Text = "BEJAN HUB"  
    titulo.TextColor3 = Color3.new(1,1,1)  
    titulo.TextScaled = true  

    local function CreateBtn(txt, pos, color, func)  
        local b = Instance.new("TextButton", main)  
        b.Text = txt  
        b.Size = UDim2.new(0, 160, 0, 35)  
        b.Position = pos  
        b.BackgroundColor3 = color  
        b.TextColor3 = Color3.new(1,1,1)  

        Instance.new("UICorner", b)  

        b.MouseButton1Click:Connect(func)  

        return b  
    end  

    CreateBtn(  
        "ESP Chams: ON/OFF",  
        UDim2.new(0.5, -80, 0, 45),  
        Color3.fromRGB(40,40,40),  
        function()  
            ESP_Enabled = not ESP_Enabled  
        end  
    )  

    CreateBtn(  
        "Hitbox: ON/OFF",  
        UDim2.new(0.5, -80, 0, 90),  
        Color3.fromRGB(40,40,40),  
        function()  
            Hitbox_Enabled = not Hitbox_Enabled  
        end  
    )  

    local boxS = Instance.new("TextBox", main)  
    boxS.Text = "15"  
    boxS.Size = UDim2.new(0, 100, 0, 30)  
    boxS.Position = UDim2.new(0.5, -50, 0, 135)  
    boxS.BackgroundColor3 = Color3.fromRGB(50,50,50)  
    boxS.TextColor3 = Color3.new(1,1,1)  

    boxS.FocusLost:Connect(function()  
        Hitbox_Size = tonumber(boxS.Text) or 15  
    end)  

    CreateBtn(  
        "Delete Tool",  
        UDim2.new(0.5, -80, 0, 180),  
        Color3.fromRGB(150,0,0),  
        function()  
            local t = Instance.new("Tool")  
            t.Name = "Delete"  
            t.RequiresHandle = true  

            local h = Instance.new("Part", t)  
            h.Name = "Handle"  
            h.Transparency = 1  

            t.Activated:Connect(function()  
                local m = LocalPlayer:GetMouse()  

                if m.Target and m.Target.Name ~= "Baseplate" then  
                    m.Target:Destroy()  
                end  
            end)  

            t.Parent = LocalPlayer.Backpack  
        end  
    )  

    CreateBtn(  
        "Cargar AutoMS",  
        UDim2.new(0.5, -80, 0, 225),  
        Color3.fromRGB(0, 80, 200),  
        function()  
            loadstring(game:HttpGet("https://raw.githubusercontent.com/rexxymayor-ai/SCRIPTtt/refs/heads/main/script%20automs", true))()  
        end  
    )
end

-- LOGIN CON KEY SYSTEM
local login = Instance.new("Frame", sg)
login.Size = UDim2.new(0, 300, 0, 200)
login.Position = UDim2.new(0.5, -150, 0.5, -100)
login.BackgroundColor3 = Color3.fromRGB(30,30,30)

Instance.new("UICorner", login)

MakeDraggable(login)

-- Título del login
local loginTitle = Instance.new("TextLabel", login)
loginTitle.Size = UDim2.new(1, 0, 0, 35)
loginTitle.Position = UDim2.new(0, 0, 0, 10)
loginTitle.Text = "BEJAN HUB - KEY SYSTEM"
loginTitle.BackgroundTransparency = 1
loginTitle.TextColor3 = Color3.new(1,1,1)
loginTitle.TextScaled = true
loginTitle.Font = Enum.Font.GothamBold

-- Input de key
local tin = Instance.new("TextBox", login)
tin.PlaceholderText = "Ingresa tu Key"
tin.Size = UDim2.new(0, 220, 0, 35)
tin.Position = UDim2.new(0.5, -110, 0, 55)
tin.BackgroundColor3 = Color3.fromRGB(50,50,50)
tin.TextColor3 = Color3.new(1,1,1)
tin.Font = Enum.Font.Gotham

Instance.new("UICorner", tin)

-- Estado de verificación
local statusLabel = Instance.new("TextLabel", login)
statusLabel.Size = UDim2.new(1, 0, 0, 25)
statusLabel.Position = UDim2.new(0, 0, 0, 100)
statusLabel.Text = ""
statusLabel.BackgroundTransparency = 1
statusLabel.TextColor3 = Color3.new(1,1,1)
statusLabel.TextScaled = true
statusLabel.Font = Enum.Font.Gotham

-- Botón de verificar
local bin = Instance.new("TextButton", login)
bin.Text = "VERIFICAR KEY"
bin.Size = UDim2.new(0, 160, 0, 35)
bin.Position = UDim2.new(0.5, -80, 0, 135)
bin.BackgroundColor3 = Color3.fromRGB(0, 120, 255)
bin.TextColor3 = Color3.new(1,1,1)
bin.Font = Enum.Font.GothamBold

Instance.new("UICorner", bin)

-- Botón para obtener key
local getKeyBtn = Instance.new("TextButton", login)
getKeyBtn.Text = "¿No tienes Key? Obtén una"
getKeyBtn.Size = UDim2.new(0, 220, 0, 25)
getKeyBtn.Position = UDim2.new(0.5, -110, 0, 175)
getKeyBtn.BackgroundTransparency = 1
getKeyBtn.TextColor3 = Color3.fromRGB(0, 150, 255)
getKeyBtn.TextScaled = true
getKeyBtn.Font = Enum.Font.Gotham

bin.MouseButton1Click:Connect(function()
    local key = tin.Text
    if key and key ~= "" then
        statusLabel.Text = "Verificando key..."
        statusLabel.TextColor3 = Color3.fromRGB(255, 255, 0)
        
        local validated = ValidateKey(key)
        if validated then
            statusLabel.Text = "✓ Key verificada correctamente"
            statusLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
            
            -- Cerrar login y abrir menú
            wait(0.5)
            login:Destroy()
            AbrirMenu()
        else
            statusLabel.Text = "✗ Key inválida o expirada"
            statusLabel.TextColor3 = Color3.fromRGB(255, 0, 0)
        end
    else
        statusLabel.Text = "Por favor ingresa una key"
        statusLabel.TextColor3 = Color3.fromRGB(255, 255, 0)
    end
end)

getKeyBtn.MouseButton1Click:Connect(function()
    setclipboard("https://key-system--manchido609.replit.app/")
    statusLabel.Text = "Link copiado al portapapeles"
    statusLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
end)
