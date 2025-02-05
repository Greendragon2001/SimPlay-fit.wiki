# Unity Player Accounts
This project uses Unity's player accounts system in cooperation with our physical server to manage user accounts. Unity Player Accounts is Unity’s comprehensive sign-in solution that supports persistence across games, as well as signing anonymous and social sign in options.


## Configuration
By default, when you start up the game, Unity Player Accounts creates a guest account (if you don't already have one) that will track progress locally but is not persistent across devices. The token is held locally and is used automatically if the user starts the app again. Unity Authenticator will create a token that is sent and then authenticated by the server. The players account details are returned when the token is authenticated where the server can now communicate back and forth to retrieves and write data that will be saved with the player account.


## Account Upgrade
Once a user is equipped with their own guest account, they will have the option to switch to a permanent account found in the setting. All of the progress from the guest account will be transferred to the new account that is signed into (sign in with socials or username and password). This new permanent account will have its own token that will replace the guest account token. This new account will then be signed into whenever the app is started up again instead of the guest account


