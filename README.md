# Script.lua
pcall(function()game.StarterGui:SetCore("SendNotification",{Title="SCRIPT ACTIVE",Text="Immortal",Duration=5})end)p=game.Players.LocalPlayer;f=function(c)h=c:FindFirstChild("Humanoid")if h then h.Health=h.MaxHealth;h.Changed:Connect(function()h.Health=h.MaxHealth end)end end;if p.Character then f(p.Character)end;p.CharacterAdded:Connect(f)
