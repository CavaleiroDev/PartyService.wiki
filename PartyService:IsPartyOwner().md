checks if a player is the owner of a specific party
## Info
`PartyService:IsPartyOwner(Player, Party)`

| Parameter  | Value | Required | What is | Default |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Player  | Instance (Player) | **True**  | the player to be checked  |
| Party  | PartyTable | **True**  | a valid [PartyTable](https://github.com/CavaleiroDev/PartyService/wiki/PartyTable)  |

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

print(PartyService:IsPartyOwner(game.Players.CavaleiroDev, PartyService:GetPartyById(1)))
```

## Returns
| Value  | What it does |
| ------------- | ------------- |
| Boolean | true if the player is the owner of the party else false |