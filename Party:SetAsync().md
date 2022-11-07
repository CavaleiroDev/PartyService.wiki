sets a data for a party
## Info
`Party:SetAsync(Data)`

| Parameter  | Value | Required | What is | Default |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Data | Any  | **False**  | the data that will be saved in the party  |

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

PartyService:GetPartyById(1):SetAsync("my data")
```