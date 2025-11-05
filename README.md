--[[
AutoHopX - Smart Auto-Jump for Roblox Parkour, Obbies & Movement Games
Made for mobile & PC, with a simple toggle GUI and keybind support.
]]

local AutoHopX = {}
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local character, humanoid

local enabled = true
local lastJump = 0
local jumpDelay = 0.32 -- seconds between jumps

-- Mobile/PC UI Toggle
local toggleButton
local keybind = Enum.KeyCode.X

local function onHumanoidUpdate()
    if not enabled or not humanoid then return end
    local now = tick()
    -- Check if on ground and not jumping
    if humanoid:GetState() == Enum.HumanoidStateType.Running and (now - lastJump > jumpDelay) then
        humanoid.Jump = true
        lastJump = now
    end
end

function AutoHopX:Toggle()
    enabled = not enabled
    if toggleButton then
        toggleButton.Text = enabled and "AutoHop ON (X)" or "AutoHop OFF (X)"
        toggleButton.BackgroundColor3 = enabled and Color3.fromRGB(70,220,70) or Color3.fromRGB(220,70,70)
    end
end

local function setupKeybind()
    UserInputService.InputBegan:Connect(function(input, gpe)
        if gpe then return end
        if input.UserInputType == Enum.UserInputType.Keyboard and input.KeyCode == keybind then
            AutoHopX:Toggle()
        end
    end)
end

local function setupMobileToggle()
    -- Simple floating button UI
    toggleButton = Instance.new("TextButton")
    toggleButton.Name = "AutoHopXToggle"
    toggleButton.Size = UDim2.new(0, 140, 0, 44)
    toggleButton.Position = UDim2.new(0.5, -70, 0.85, 0)
    toggleButton.AnchorPoint = Vector2.new(0.5, 0)
    toggleButton.BackgroundColor3 = Color3.fromRGB(70,220,70)
    toggleButton.Text = "AutoHop ON (X)"
    toggleButton.Font = Enum.Font.GothamSemibold
    toggleButton.TextSize = 20
    toggleButton.TextColor3 = Color3.new(1,1,1)
    toggleButton.Active = true

    toggleButton.MouseButton1Click:Connect(function()
        AutoHopX:Toggle()
    end)

    toggleButton.Parent = game:GetService("CoreGui")
end

local function setupCharacter(c)
    character = c
    humanoid = character:FindFirstChildOfClass("Humanoid")
    lastJump = tick()
end

function AutoHopX:Init()
    setupKeybind()
    setupMobileToggle()

    local currentCharacter = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
    setupCharacter(currentCharacter)
    LocalPlayer.CharacterAdded:Connect(setupCharacter)

    RunService.RenderStepped:Connect(function()
        if humanoid then onHumanoidUpdate() end
    end)
end

return AutoHopX
