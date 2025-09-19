local PlayButtonClicked = game:GetService("ReplicatedStorage"):WaitForChild("PlatformEventEvents"):WaitForChild("PlayButtonClicked")

local isRunning = false

-- 创建极简UI
local gui = Instance.new("ScreenGui", game:GetService("CoreGui"))
local button = Instance.new("TextButton")
button.Size = UDim2.new(0, 100, 0, 40)
button.Position = UDim2.new(0.5, -50, 0.5, -20)
button.BackgroundColor3 = Color3.fromRGB(76, 175, 80)
button.Text = "启动"
button.TextColor3 = Color3.fromRGB(255, 255, 255)
button.Font = Enum.Font.GothamBold
button.TextSize = 14
button.Parent = gui

-- 切换执行状态
button.MouseButton1Click:Connect(function()
    isRunning = not isRunning
    button.Text = isRunning and "停止" or "启动"
    button.BackgroundColor3 = isRunning and Color3.fromRGB(244, 67, 54) or Color3.fromRGB(76, 175, 80)
    
    -- 执行循环
    while isRunning do
        PlayButtonClicked:FireServer("3310460039_Easy_1", 1)
        wait(5) -- 5秒间隔
    end
end)
