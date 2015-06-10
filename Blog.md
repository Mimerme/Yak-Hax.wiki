###Day 1
Set up HTTPS proxy tunneling tools with my Android device, discovered the base URL, and discovered that the API still communicates with REST.

- Tokens serve as passwords, rather than actaul auth-tokens, they remain the same the entire time
simialr to the username:password combo, Yik-yak uses the device_id:token

- Similar to before, User-Agents MUST come from either "Android" or "iOS" a.K.a as long as the header contains the string itself ex. 'blahblahblah_Android_blahblah' the request will still be made, otherwise a 500 error code will be thrown

- For some reason the app sends different hashes and salts every request, however requests can still be made with the same hashes and salts which raises some questions...