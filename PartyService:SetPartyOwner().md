sets a owner to a specific party
## Info
`PartyService:SetPartyOwner(NewOwner, Party)`

| Parameter  | Value | Required | What is | Default |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| NewOwner | Instance (Player) | **True**  | the new owner of the party  |
| Party  | PartyTable | **True**  | a valid [PartyTable](https://github.com/CavaleiroDev/PartyService/wiki/PartyTable)  |

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

PartyService:SetPartyOwner(game.Players.CavaleiroDev, PartyService:GetPartyById(1))
```