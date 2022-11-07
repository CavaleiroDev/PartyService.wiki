gets the data of a party
## Info
`Party:GetAsync()`

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

print(PartyService:GetPartyById(1):GetAsync())
```

## Returns
| Value  | What it does |
| ------------- | ------------- |
| Any | the saved data from a party |