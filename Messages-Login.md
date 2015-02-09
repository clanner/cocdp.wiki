# Login

| tyoe | description
| ---- | -----------
| dword | uid0
| dword | uid1
| string | uid2
| dword | major version
| dword | 0
| dword | minor version
| string | masterhash ( of fingerprint.json )
| string |
| string | openudid
| string | mac
| string | phone model
| dword | locale key
| string | language
| string | advertising guid
| string | os version
| byte  | 
| string |
| string | android deviceid
| string | facebook attribution id
| byte | isAdvertisingTrackingEnabled
| string | vendor uuid
| dword |  client seed


When logging in for the first time, you set uid0=uid1 = 0, and uid2 to an empty string.
Then the server will assign you a userid, composed of the uid0, uid1 and uid2 fields.
The userid is transmitted to the client in the [[LoginOk|Messages/LoginOk]] message.

A userid looks something like this:

    0x00000037,0x00626a4d, "rg3kj7dz2pjs8bgbt7a2as4mc49tsc3kshm2bzra"

