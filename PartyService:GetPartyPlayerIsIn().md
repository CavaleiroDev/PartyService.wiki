> made by @keirahela [github]

returns the party a player is in
## Info
`PartyService:GetPartyPlayerIsIn(Player)`

| Parameter  | Value | Required | What is | Default |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Player | Instance (Player)  | **True**  | the instance of the player to be checked  |

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

print(PartyService:GetPartyPlayerIsIn(game.Players.CavaleiroDev))
```

## Returns
| Value  | What it does |
| ------------- | ------------- |
| [PartyTable](https://github.com/CavaleiroDev/PartyService/wiki/PartyTable) | a table that contains all the information of a party |