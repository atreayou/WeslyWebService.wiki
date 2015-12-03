Welcome to the WeslyWebService wiki!

This wiki will describe the endpoints on the WeslyWebService API!
This API has the following endpoints
   * POST `/api/signup`
   * POST `/api/audio`
   * POST `/api/command`
   * GET `/api/command`
   * GET `/api/accountinfo`

https://github.com/atreayou/WeslyWebService/wiki/Home/_edit#

# POST `/api/signup`

This endpoint is used to register a user with the WeslyWebService. It is called using a post. The Keys would be as follows
 * firstName: "John"
 * lastName: "Doe"
 * email: "test@email"
 * password: "12345"

The API will then return a JSON object that will describe if a User was created, and the API key for that user. Please save that Key because it is your personal key.

# POST `/api/audio`

This endpoint is used to pass audio to the VoCoNoMo. Requires the users API key in order to access. The file key must be passed as a binary string. Keys are as follows
 * apiKey: "8e6htyJ=="
 * fileName: "audio.wav"
 * file: (audio file converted to binary)*

# POST `/api/command`

This endpoint is used to pass in and save a user's commands. Requires the users API key in order to access. If a user has no commands it will create an object, otherwise it will completely overwrite any previous stored commands. Keys are as follows
 * apiKey: "8e6htyJ=="
 * commands: [object defined at $$]
 
# GET `/api/command`

This endpoint is get endpoint where you pass the API key in a header with a key of apiKey. It will return a list of commands for the user. If there are no commands for the user then there will be a response saying there are no commands registered for the user.

# GET `/api/accountinfo`

This endpoint is a GET endpoint where you pass the API key in a header with a key of apiKey. It will return information about the user in a JSON format.

 