a table that contains all the information of a party, such as players, name, owner, etc. you will need this value to do various things like start a party

the structure of a PartyTable:
| Index  | Value |
| ------------- | ------------- |
| Id  | number  |
| Name  | string  |
| Players  | table  |
| PlayerAdded  | RBXScriptConnection  |
| PlayerRemoved  | RBXScriptConnection  |
| PlayerKicked  | RBXScriptConnection  |
| PartyOwnerChanged  | RBXScriptConnection  |
| OwnerId  | number  |
| PlaceId  | number  |
| Data  | nil  |
| MaxPlayers  | number  |
| :SetAsync  | Function()  |
| :GetAsync  | Function()  |
| InviteCode  | Content Cell  |