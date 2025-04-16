The Minecraft side of Bankconomy is not very big. It only contains a few listeners and commands. However, we will still cover them on this page!

## Listeners
An overview for the registered Bukkit listeners for Minecraft - Bankconomy.

#### `OnPlayerJoinEvent`
When a player joins the server, try to fetch player balance from cache - only if it contains that specific key. If not, send a request to the mainframe. It will first try to return balance, but if even the mainframe does not have that key, a new player account is created, based on the given UUID. Then the mainframe will either return balance, or a boolean if account creation was successful.

## Commands
An overview for the registered commands for Minecraft - Bankconomy.

#### `/balance`
Fetches player balance from cache - if cache does not have key --> fetch from mainframe. Then responds with balance in chat.

#### `/bankgui`
In the old ages we used to have the user interface on Minecraft's side. But now it will generate a link so the user can manage and view their Bankconomy online. The link will contain an OTP Code parameter for easy and secure access to the web interface.