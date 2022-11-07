returns a party with the specified id
## Info
`PartyService:GetPartyById(PartyId)`

| Parameter  | Value | Required | What is | Default |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| PartyId | Number  | **True**  | the party id to be returned  |

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

print(PartyService:GetPartyById(1))
```

## Returns
| Value  | What it does |
| ------------- | ------------- |
| [PartyTable](https://github.com/CavaleiroDev/PartyService/wiki/PartyTable) | a table that contains all the information of a party |