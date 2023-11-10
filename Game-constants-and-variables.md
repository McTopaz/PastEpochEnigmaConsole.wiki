Various game data constants and variables.

# Awarness
* StartTime [DateTime]
* StopTime [DateTime]
* Total [Timespan] DD.hh\:mm\:ss\.fffffff
***
# GameData
* DifficultLevel: [Enun] Easy, Medium & Hard
* Mode: [Enum] Normal or SpeedRun
* Awarness [Awarness]
***
# Mission
* Floors [List]
* Awarness [Awarness]
***
# Floor
* GameData [Reference]
* Awarness [Awarness]
* Rooms [][]
***
# Room
* IsStart [bool]
* IsStop [bool]