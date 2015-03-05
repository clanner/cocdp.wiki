# Login

| tyoe | description | comments
| ---- | ----------- | ----
| qword | userid
| string | usertoken  |  this is basically your password
| dword | major version
| dword | 0
| dword | minor version
| string | masterhash | of fingerprint.json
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


When logging in for the first time, you set userid = 0, and usertoken to an NULL ( 0xFFFFFFFF ) string.
Then the server will assign you a userid, and usertoken.
The userid+token are transmitted to the client in the [[LoginOk|Messages/LoginOk]] message.

A userid looks something like this:

    0x3700626a4d, "rg3kj7dz2pjs8bgbt7a2as4mc49tsc3kshm2bzra"

