```lua
AddEventHandler("ee:onPlayerDead", function(prevHealth)
    TriggerEvent("chatMessage", "", {0, 0, 0}, "You are ded!")
end)
```