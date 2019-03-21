## Find suitable hosting

This could be your own PC or VPS. 

I personally recommend using **Google Cloud Platform**.
You can get free funds for adding your credit card.
It should be enough for hosting a server for a year.

## Creating bot account

First, head to [Discord's Developer Portal](https://discordapp.com/developers/applications/) and create new application. Save Client ID, it will be useful later.

Go to *Bot* tab and add new bot. Save the token, it will be required to login to our bot account.

Remember that Client ID? Let's create an URL to invite our newly created bot to Discord server:
```https://discordapp.com/oauth2/authorize?client_id=paste_client_id_here&scope=bot```.

Now when you enter this link, you should be able to add bot to your own server.

## Setting up a server

I'll be running Debian 9 and the whole procedure will be based on it. Although it shouldn't be much different on other systems.

### Prerequisites
- git and node installed
- couple of minutes to clone repo and launch bot

First, you need to clone this repository. Type ```git clone https://github.com/sszczep/Glocord.git```. 

After it's done, let's head to our bot's directory: ```cd Glocord/bot```.

Now we need to install all dependencies: ```npm i```.

Let's create our **.env** file storing credentials and server url. You can use your favorite edit, I'll be using nano: ```nano .env```.

*discord_token* is a token we obtained earlier.

File should look like:
```
SERVER_URL=your_server_ip_here
SERVER_PORT=server_port
DISCORD_TOKEN=discord_token
```

**Important note**: If you don't have a domain and are using IP address, you need to add *http://* before IP (eg. http://35.242.223.87)

Finally, we can launch our bot. Type ```sudo node index```. You should see a log like:
```
[10:15:53 PM] [App] › …  awaiting  Starting app...
[10:15:53 PM] [i18next] › …  awaiting  Configuring i18next...
[10:15:53 PM] [i18next] › ℹ  info      Available languages: en, pl
[10:15:53 PM] [i18next] › ✔  success   i18next successfully configured
[10:15:53 PM] [Commands] › …  awaiting  Loading commands...
[10:15:53 PM] [Commands] › ℹ  info      Available commands: index, help, language, list, regenerateSecret, webhooks
[10:15:53 PM] [Commands] › ✔  success   Commands successfully loaded!
[10:15:53 PM] [Discord] › ✔  success   Added events handlers
[10:15:53 PM] [Discord] › …  awaiting  Logging to Discord...
[10:15:54 PM] [Discord] › ✔  success   Successfully logged to Discord as Glocord#4917
[10:15:54 PM] [Express] › …  awaiting  Creating server...
[10:15:54 PM] [Express] › ✔  success   Attached middlewares
[10:15:54 PM] [Express] › ✔  success   Added routes
[10:15:54 PM] [Express] › ✔  success   Listening on port 670
[10:15:54 PM] [App] › ✔  success   App launched successfully!
```

It's all set! Wasn't that hard, was it?

### Using PM2 (optional)
PM2 allows to add our bot to startup and reboot every time it crashes. It may be useful in many situations. Note that this step isn't required and isn't needed for bot to work properly. 

Let's install it first: ```sudo npm i pm2 -g```.

Now we can launch our bot: ```sudo pm2 start index.js```

To launch bot on startup, type ```sudo pm2 startup```.
You may be asked to launch a command, just do it. 

To test if it works, now simply reboot our server: ```sudo reboot```.

Bot should be up and running!
