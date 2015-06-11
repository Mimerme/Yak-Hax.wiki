###Day 1
Set up HTTPS proxy tunneling tools with my Android device, discovered the base URL, and discovered that the API still communicates with REST.

- Tokens serve as passwords, rather than actaul auth-tokens, they remain the same the entire time
simialr to the username:password combo, Yik-yak uses the device_id:token

- Similar to before, User-Agents MUST come from either "Android" or "iOS" a.K.a as long as the header contains the string itself ex. 'blahblahblah_Android_blahblah' the request will still be made, otherwise a 500 error code will be thrown

- For some reason the app sends different hashes and salts every request, however requests can still be made with the same hashes and salts which raises some questions...

###Day 2
It appears that Yik-Yak has made its app even more annoying than usual to reverse engineer. The app appears to logEvent request to register a SALT value, required in the params. Stated in the Android app (despite obfuscation), it appears that Yik-Yak generates its SALT value with the following line of code in zY.java

    String.valueOf(System.currentTimeMillis() / 1000L);

However logEvent appears to be called before any other action (in this case getMessages) to the server to make sure the SALT is valid. Honestly seems pointless at the moment, and is only there to steer hackers away.