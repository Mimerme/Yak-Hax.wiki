# Stuff to know

Here is some stuff to know before using this library

- YikYakApi.java and ParseClient.java communicate with a REST API

- The endpoint of the YikYak API is https://us-central-api.yikyakapi.net

- The endpoint of the Parse API is https://api.parse.com/2/

- https://yakhax-encoder.herokuapp.com/?message=[ENCODED_MESSAGE] encodes the incoming message with the API Key

- https://yakhax-encoder.herokuapp.com/parse?message=[ENCODED_MESSAGE] encodes the incoming message with the Parse Key

- The Yik Yak messages look like _/api/<request path>?queryParameter=queryValue&<etc..><salt>_

- The Parse messages are basic Open Auth signatures with the Parse Client key

- Sensitive information such as the API key and Parse Client key is hidden from the repository 

# Summary of files

- APIUtils.java does things like generate the user agent, UUIDs and build JSONs from Maps

- Main.java used for unit testing the API and methods, serves no purpose

- PostRequest.java submits specific post requests, OAuth requests and JSON body requests (Both not supported by JSoup)

- YikYakAPI.java - maintains methods needed to interact with the YikYakAPI

- YikYakProfile.java - contains static variables used as global values used when sending requests to the Yik Yak API