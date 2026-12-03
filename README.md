end
start
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Debris = game:GetService("Debris")
local TweenService = game:GetService("TweenService")

-- CHANGE THESE TO YOUR ROBLOX USER IDS
local ADMINS = {
    [123456789] = true,
    -- Add more: [987654321] = true,
}

local MAX_SPEED = 100
local MAX_JUMP = 200
local MAX_COINS = 1000000

-- Create announcement RemoteEvent
local announcement = ReplicatedStorage:FindFirstChild("AdminAnnouncement")

if not announcement then
    announcement = Instance.new("RemoteEvent")
    announcement.Name = "AdminAnnouncement"
    announcement.Parent = ReplicatedStorage
end

local function isAdmin(player)
    return ADMINS[player.UserId] == true
end

-- Simulator coins
local function setupPlayer(player)
    local leaderstats = player:FindFirstChild("leaderstats")

    if not leaderstats then
        leaderstats = Instance.new("Folder")
        leaderstats.Name = "leaderstats"
        leaderstats.Parent = player
    end

    if not leaderstats:FindFirstChild("Coins") then
        local coins = Instance.new("IntValue")
        coins.Name = "Coins"
        coins.Value = 0
        coins.Parent = leaderstats
    end
end

Players.PlayerAdded:Connect(setupPlayer)

for _, player in ipairs(Players:GetPlayers()) do
    setupPlayer(player)
end

local function getCharacter(player)
    return player.Character
end

local function getTarget(name)
    if not name then return nil end

    name = string.lower(name)

    for _, player in ipairs(Players:GetPlayers()) do
        if string.sub(string.lower(player.Name), 1, #name) == name then
            return player
        end
    end

    return nil
end

-- Cool sparkle effect
local function sparkleEffect(player)
    local character = getCharacter(player)
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if not root then return end

    local attachment = Instance.new("Attachment")
    attachment.Parent = root

    local particles = Instance.new("ParticleEmitter")
    particles.Texture = "rbxasset://textures/particles/sparkles_main.dds"
    particles.Rate = 0
    particles.Lifetime = NumberRange.new(1, 2)
    particles.Speed = NumberRange.new(5, 10)
    particles.SpreadAngle = Vector2.new(180, 180)
    particles.LightEmission = 1
    particles.Parent = attachment

    particles:Emit(50)
    Debris:AddItem(attachment, 3)

    -- Glowing outline
    local highlight = Instance.new("Highlight")
    highlight.FillColor = Color3.fromRGB(0, 255, 255)
    highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
    highlight.FillTransparency = 0.3
    highlight.Parent = character

    TweenService:Create(
        highlight,
        TweenInfo.new(2),
        {FillTransparency = 1, OutlineTransparency = 1}
    ):Play()

    Debris:AddItem(highlight, 2.5)
end

local function findHumanoid(player)
    local character = getCharacter(player)
    return character and character:FindFirstChildOfClass("Humanoid")
end

-- Admin commands
local function runCommand(player, message)
    if not isAdmin(player) then return end

    local args = string.split(message, " ")
    local command = string.lower(args[1] or "")

    if command == "!help" then
        announcement:FireClient(player,
            "ADMIN COMMANDS: !speed, !jump, !coins, !heal, !sparkles, !bring, !goto, !announce")

    elseif command == "!speed" then
        local amount = math.clamp(tonumber(args[2]) or 32, 0, MAX_SPEED)
        local humanoid = findHumanoid(player)

        if humanoid then
            humanoid.WalkSpeed = amount
            sparkleEffect(player)
        end

    elseif command == "!jump" then
        local amount = math.clamp(tonumber(args[2]) or 100, 0, MAX_JUMP)
        local humanoid = findHumanoid(player)

        if humanoid then
            humanoid.UseJumpPower = true
            humanoid.JumpPower = amount
            sparkleEffect(player)
        end

    elseif command == "!coins" then
        local target = getTarget(args[2])
        local amount = math.clamp(
            math.floor(tonumber(args[3]) or 0),
            0,
            MAX_COINS
        )

        if target then
            local stats = target:FindFirstChild("leaderstats")
            local coins = stats and stats:FindFirstChild("Coins")

            if coins then
                coins.Value = coins.Value + amount
                sparkleEffect(target)
                announcement:FireClient(target,
                    "+" .. amount .. " COINS!")
            end
        end

    elseif command == "!heal" then
        local humanoid = findHumanoid(player)

        if humanoid then
            humanoid.Health = humanoid.MaxHealth
            sparkleEffect(player)
        end

    elseif command == "!sparkles" then
        sparkleEffect(player)

    elseif command == "!bring" then
        local target = getTarget(args[2])
        local character = getCharacter(player)
        local targetCharacter = target and getCharacter(target)

        if character and targetCharacter then
            local root = character:FindFirstChild("HumanoidRootPart")
            local targetRoot = targetCharacter:FindFirstChild("HumanoidRootPart")

            if root and targetRoot then
                targetRoot.CFrame = root.CFrame * CFrame.new(3, 0, 0)
                sparkleEffect(target)
            end
        end

    elseif command == "!goto" then
        local target = getTarget(args[2])
        local character = getCharacter(player)
        local targetCharacter = target and getCharacter(target)

        if character and targetCharacter then
            local root = character:FindFirstChild("HumanoidRootPart")
            local targetRoot = targetCharacter:FindFirstChild("HumanoidRootPart")

            if root and targetRoot then
                root.CFrame = targetRoot.CFrame * CFrame.new(3, 0, 0)
                sparkleEffect(player)
            end
        end

    elseif command == "!announce" then
        local text = table.concat(args, " ", 2)

        if text ~= "" then
            announcement:FireAllClients(
                "👑 ADMIN: " .. text
            )
        end
    end
end

Players.PlayerAdded:Connect(function(player)
    player.Chatted:Connect(function(message)
        runCommand(player, message)
    end)
end)

for _, player in ipairs(Players:GetPlayers()) do
    player.Chatted:Connect(function(message)
        runCommand(player, message)
    end)
end

print("👑 Simulator Admin System Loaded!")
