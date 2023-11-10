Various game data constants and variables.

# Awarness
_Keeps a record how long the game has elapsed, how long a mission has elapsed or how long a player has been at a floor._
* StartTime [DateTime]
* StopTime [DateTime]
* Total [Timespan] DD.hh\:mm\:ss\.fffffff
***
# GameData
_Keeps a record of base game data, such as difficult level and mode._
* DifficultLevel: [Enun] Easy, Medium & Hard
* Mode: [Enum] Normal or SpeedRun
* Awarness [Awarness]
***
# Mission
_Keeps a record of a mission data, such as game data, floors and tasks._
* GameData [Reference]
* Floors [List]
* CurrentFloor [int]
* Awarness [Awarness]
* Tasks [List]
***
# Floor
_Keeps a record of a floor, such as the game data, rooms and player position._
* GameData [Reference]
* Awarness [Awarness]
* Rooms [int][int]
* PlayerPosition [int][int]
***
# Room
_Keeps a record of a room, such as _
* IsStart [bool]
* IsStop [bool]