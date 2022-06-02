# PartyService:Create()
creates a new party

```
local PartyService = require(game.ReplicatedStorage.PartyService)

local event = game.ReplicatedStorage.CreateEvent

event.OnServerEvent:Connect(function(Owner)
	local PartyInfo = PartyService:Create(Owner, 9743022048, "Test Party", 10) -- PartyOwner, PlaceId, PartyName (optional), MaxPlayers (optional)
end)
```

returns: table