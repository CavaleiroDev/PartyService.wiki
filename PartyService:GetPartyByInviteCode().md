returns a party with the specified invite code
## Info
`PartyService:GetPartyByInviteCode(Code)`

| Parameter  | Value | Required | What is | Default |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Code | Number  | **True**  | the party invite code  |

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

print(PartyService:GetPartyByInviteCode("auwc-562"))
```

## Returns
| Value  | What it does |
| ------------- | ------------- |
| [PartyTable](https://github.com/CavaleiroDev/PartyService/wiki/PartyTable) | a table that contains all the information of a party |