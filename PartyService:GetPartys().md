>  Deprecated, this function is no longer available due to: be spelled wrong (my mistake), have client sided bugs

returns a list of all the active parties.
## Info
`PartyService:GetPartys()`

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

print(PartyService:GetPartys()) -- will print a table with all the parties
```

## Returns
| Value  | What it does |
| ------------- | ------------- |
| Table | a table that contains all active parties |