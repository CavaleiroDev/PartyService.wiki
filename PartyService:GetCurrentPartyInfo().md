returns the party info of the party in a party server
## Info
`PartyService:GetCurrentPartyInfo()`

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

print(PartyService:GetCurrentPartyInfo())
```

## Returns
| Value  | What it does |
| ------------- | ------------- |
| Table | a table containing the party info |