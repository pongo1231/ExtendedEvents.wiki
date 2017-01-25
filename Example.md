I don't know how to format, so have this.

```AddEventHandler("ee:onPlayerDead", function(prevHealth)
	Citizen.CreateThread(function()
 		TriggerEvent("chatMessage", "", {0, 0, 0}, "You are ded!")
 	end)
end)```