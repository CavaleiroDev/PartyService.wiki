checks if the current server is a PartyServer
## Info
`PartyService:IsPartyServer()`

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

print(PartyService:IsPartyServer())
```

## Returns
| Value  | What it does |
| ------------- | ------------- |
| Boolean | true if the current server is a party service otherwise false |