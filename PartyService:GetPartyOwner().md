returns the owner of the specified party
## Info
`PartyService:GetPartyOwner(Party)`

| Parameter  | Value | Required | What is | Default |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Party  | PartyTable | **True**  | a valid [PartyTable](https://github.com/CavaleiroDev/PartyService/wiki/PartyTable)  |

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

print(PartyService:GetPartyOwner(PartyService:GetPartyById(1)))
```

## Returns
| Value  | What it does |
| ------------- | ------------- |
| Instance (player) | the owner of the party |