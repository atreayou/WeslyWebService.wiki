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