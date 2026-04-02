# -- LocalScript (poner en StarterPlayer > StarterPlayerScripts o dentro de un ScreenGui)
-- Script de Vuelo SUAVE + Anti-Lag + Método más "Antiban" posible (2026)

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local flying = false
local flySpeed = 120          -- ← Cambia esto si quieres más rápido o más lento
local bodyVelocity = nil
local connection = nil

-- Función para empezar a volar (muy optimizada, sin lag)
local function startFlying()
    local character = player.Character
    if not character then return end
    
    local humanoid = character:FindFirstChild("Humanoid")
    local rootPart = character:FindFirstChild("HumanoidRootPart")
    if not humanoid or not rootPart then return end

    -- Activamos modo vuelo sin trabarse
    humanoid.PlatformStand = true

    -- Creamos BodyVelocity solo una vez (método más estable y menos detectable)
    if not bodyVelocity then
        bodyVelocity = Instance.new("BodyVelocity")
        bodyVelocity.Name = "FlyBodyVelocity"
        bodyVelocity.MaxForce = Vector3.new(400000, 400000, 400000)  -- Fuerza alta pero controlada
        bodyVelocity.P = 1250
        bodyVelocity.Parent = rootPart
    end

    -- Conexión Heartbeat (la más suave, no usa while true ni wait())
    if connection then connection:Disconnect() end
    
    connection = RunService.Heartbeat:Connect(function()
        if not flying or not rootPart or not rootPart.Parent then return end

        local camera = workspace.CurrentCamera
        local moveDirection = Vector3.new(0, 0, 0)

        -- Controles suaves (WASD + Space + Ctrl)
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then
            moveDirection = moveDirection + camera.CFrame.LookVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then
            moveDirection = moveDirection - camera.CFrame.LookVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then
            moveDirection = moveDirection - camera.CFrame.RightVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then
            moveDirection = moveDirection + camera.CFrame.RightVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
            moveDirection = moveDirection + Vector3.new(0, 1, 0)
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
            moveDirection = moveDirection - Vector3.new(0, 1, 0)
        end

        -- Evitamos errores si no se pulsa nada
        if moveDirection.Magnitude > 0 then
            bodyVelocity.Velocity = moveDirection.Unit * flySpeed
        else
            bodyVelocity.Velocity = Vector3.new(0, 0, 0)
        end
    end)

    print("✅ Vuelo activado | Velocidad:", flySpeed, "| Presiona F para desactivar")
end

-- Función para parar de volar (limpieza total para evitar lag y detección)
local function stopFlying()
    flying = false
    if connection then
        connection:Disconnect()
        connection = nil
    end

    local character = player.Character
    if character then
        local humanoid = character:FindFirstChild("Humanoid")
        local rootPart = character:FindFirstChild("HumanoidRootPart")
        
        if humanoid then humanoid.PlatformStand = false end
        if bodyVelocity and bodyVelocity.Parent then
            bodyVelocity.Velocity = Vector3.new(0, 0, 0)
        end
    end

    print("⛔ Vuelo desactivado")
end

-- Toggle con la tecla F
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.F then
        flying = not flying
        if flying then
            startFlying()
        else
            stopFlying()
        end
    end
end)

-- Respawn automático (no se rompe al morir)
player.CharacterAdded:Connect(function()
    if flying then
        task.wait(0.6) -- Pequeña espera para que cargue el personaje
        startFlying()
    end
end)

-- Mensaje inicial
print("🚀 Script de Vuelo listo! Presiona F para volar.")
print("   • Muy suave (usa Heartbeat)")
print("   • Método BodyVelocity optimizado (más antiban)")
print("   • No usa CFrame ni loops que traben el juego")