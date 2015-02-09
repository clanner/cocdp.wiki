# EndClientTurn

| type | description
| ---- | ----
| dword | subtick - 1/60 seconds since login
| dword | checksum
| dword | nr of commands

followed by a list of commands.
Note: the checksum must be correct for the command list to be executed.
  * I have not completely figured it out, it seems to be the byte or dword sum of most of the current, and historic game state.
  

## commands

| type | desc
| ---- | ----
| dword | command id, see [[Protocol Commands]]
| ...   | payload


the length of the payload is dependent on the command id.

