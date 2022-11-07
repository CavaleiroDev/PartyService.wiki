returns a table of all the players in a specific party.
## Info
`PartyService:GetPlayersInParty(Party)`

| Parameter  | Value | Required | What is | Default |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Party  | PartyTable | **True**  | a valid [PartyTable](https://github.com/CavaleiroDev/PartyService/wiki/PartyTable)  |

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

print(PartyService:GetPlayersInParty(PartyService:GetPartyById(1)))
```

## Returns
| Value  | What it does |
| ------------- | ------------- |
| Table | a table that contains all the players in a party |