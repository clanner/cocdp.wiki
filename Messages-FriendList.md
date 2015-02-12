| type | description
| ---- | -----------
| dword | ?
| dword | count
| friend(s) | list of friend entries 

Each friend has this structure:

| type | description
| ---- | -----------
| qword | userid
| qword | userid
| string | username
| string | facebook numeric id
| string | gamecenter id  "G:nnnnnn"
| dword |
| dword |
| dword |
| dword |
| bool | hasclan

optional clan info:

| type | description
| ---- | -----------
| qword | clanid
| dword | ?
| string | clanname
| dword | ?
