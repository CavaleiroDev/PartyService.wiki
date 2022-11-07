fires when a party is deleted

## Returns
`PartyService.Deleted:Connect(function()`

## Sample code
```
local PartyService = require(game.ReplicatedStorage.PartyService)

PartyService.Deleted:Connect(function()
    print("a party was deleted")
end)
```