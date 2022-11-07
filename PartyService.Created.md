fires when a party is created

## Returns
`PartyService.Created:Connect(function(Party)`
| Value  | What it does |
| ------------- | ------------- |
| [PartyTable](https://github.com/CavaleiroDev/PartyService/wiki/PartyTable) | a table that contains all the information of a party |

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

PartyService.Created:Connect(function(Party)
    print(Party)
end)
```