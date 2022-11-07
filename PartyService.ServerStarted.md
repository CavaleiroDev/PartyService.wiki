fires when a server started is a party server

## Returns
`PartyService.ServerStarted:Connect(function(PartyData, PartyInfo)`
| Value  | What it does |
| ------------- | ------------- |
| Any | the data of the party |
| Table | the info of the party |

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

PartyService.ServerStarted:Connect(function(Data, Info)
    print("the data os this party/server is", Data)
end)
```