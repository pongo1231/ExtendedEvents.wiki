`AddEventHandler("ee:onPlayerDead", function(a)`
	`Citizen.CreateThread(function()`
		`TriggerEvent("chatMessage", "", {0, 0, 0}, "You are ded!")`
	`end)`
`end)`