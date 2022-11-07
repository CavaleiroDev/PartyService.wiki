returns a list of all the active parties.
## Info
`PartyService:GetParties()`

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

print(PartyService:GetParties()) -- will print a table with all the parties
```

## Returns
| Value  | What it does |
| ------------- | ------------- |
| Table | a table that contains all active parties |