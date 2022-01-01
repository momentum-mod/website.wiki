So, you have the database running, a backend all spun up, and the front end running on your machine. Now you're ready to get the game using your development backend so you can see the changes you have made in game. You've come to the right wiki page.

All this can be done in game by opening the console using your "open console" key. The default is ~ (tilde) key. Then run these commands in this order.

- mom_api_url_auth http://localhost:3002
- mom_api_url_base http://localhost:3002
- mom_auth_use_encrypted_app_tickets 0
- mom_auth_reauthenticate

Done! You should be ready to use your backend, if not then see us in the `#code` channel in the discord and we'd be happy to help.

## What do these commands do? Are there any others I might need?
Great question editor of this wiki page! Lets break it down.

### `mom_api_log_requests` 
When developing you'll probably want to see the API requests your game client is making. This command shows that.

### `mom_api_url_auth`
This URL is the 'base' URL that the game will use when trying to get a valid JWT or use a refresh token to get a new JWT. If you are testing/developing with the authentication being done by a separate instance of the API then this URL may be different to the `mom_api_url_base`, however that's probably not the case.

### `mom_api_url_base`
This URL is what the game uses for all other API calls. Simply it will use what ever is typed here and append the endpoint it's looking for at on the end. (E.G. `mom_api_url_base` + "/api/submitrun/1337") 

### `mom_auth_use_encrypted_tickets`
This command is a little complicated, but in practise it means the game will use the correct auth endpoint. For the long story, it uses the old web-based authentication that uses a generated secret on Steam's end, and the site requests to Steam to validate the user ticket. Where the argument flipped to 1 will use a shared secret cutting down our API requests for live environments) 

### `mom_auth_reauthenticate`
This command is useful outside of dev too as it reauthenticates with the backend with any changes to those vars or if it failed the first time (site was down or w/e). So we run it in this case because we made changes to the games vars.