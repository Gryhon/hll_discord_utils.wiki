# Installation

### Introduction 
> [!Important]
> Currently there are no means in the bot to limit the access to the discord comands by code. YOU HAVE TO LIMIT THE ACCESS BY ROLES AND RULES!

The software is intended to run in a Docker container. I recommend that you run the Docker container alongside the CRCON server on your VSP.

***

### 1. Limitation

> [!Important]
> `hll_discord_utils` is currently supporting only one Server per instance!

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)

***

### 2. Precondition
- You must have access to a CRCON Server
  - You need a bearer Token to access the API of CRCON Server
  - You need basic knowledge about Linux and Docker
- I assume that you are **not** login as `root` and you have to execute all commands as `sudo`!
- I assume that you are using folder `/opt` as indended for proprietary software.
- I assume that you are aware using editors like `vi`, `vim`, `emacs` or `nano`

> [!TIP]
> I observed exceptions due to unresolved urls by using an external DNS.
> I recommend to insert the IP address of you CRCON into your local `/etc/hosts` file

> [!Important]
> For the adaptive level cap function the software needs to read the current level of the player. <br>
> Unfortunetely the CRCON API cannot handle whitespaces at the end of the user name. <br>
> Therefore it is necessary to add the following regular expressions into your `name kicks`: <br><br>
> `"\\s+$"` and `"[A-Za-z0-9]+\\s+$"` <br><br>
> Otherwise this function will not work as intended!

> [!Important]
> If you use the audit/log webhook from CRCON in your Discord, this will inevitably lead to reaching Discord's rate limits, causing connection issues for the bot. Please disable the audit/log webhook from CRCON!

> [!Important]
> Check the access to the discord commands carefully. 
> Ensure that only the people who are supposed to have access to the Discord commands actually have it! 

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)

***

### 3. Discord Setup
*Written assuming you do not know discord bots and are setting this up for private deployment to your server*
- Register yourself at https://discord.com/developers/docs/intro
- Create a new application
- Instalation Settings
  - Instalation Context Uncheck User Installs and Leave Guid Install Checked
    - Install Link  Set to None
- Bot Settings
  - Give Bot a Name
  - Uncheck Public Bots
  - Uncheck *if checked* Require Oauth 2 Code Grant
  - Check: Presense Intent, Server Membrs Intent, Message Contentent Intent
- Reset Token (Scroll Up)
  - Save this token as you will need it later
- Install Bot
  - Go to OAuth2 and Scroll to OAuth2 URL Generator
  - In Scopes Select
    - application.commands (2nd column)
    - bot (3rd column)
  - In Bot Permisions Select
    - View Channels
    - Create Private Threads 
    - Create Polls
    - Send Messages
    - Manage Threads
    - Send Messages in Threads
    - Read Message History
  - Take Generated Link and Open it in a new window to install

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)

***

### 4. Get the hll_discord_utils from GitHub

Change folder to `opt`:
``` shell
cd /opt
```

Use git to clone the repository:
``` shell
sudo git clone https://github.com/Gryhon/hll_discord_utils.git
```

Get in the newly created folder:
``` shell
cd hll_discord_utils
sudo git checkout <last release>
```
[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)

***

### 5. Edit the config file

Copy template file to `config.json`:
``` shell
sudo cp template.json config.json
```

edit the `config.json`file due to your needs:
``` shell
sudo vi config.json
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)

***

### 5.1 Basic setup

*(Optional but **highly** recommended):*<br>
Create a seperate CRCON user. All messages send by the Bot will be in the audit trial of the corresponding user!

```yml
{
    {
    "rcon": [
        {
            "server_number": 1,                 # Currently space holder for multiple server support
            "api_url": "",                      # Base URL to your CRCON server e.g. https://best.clan.ever or http://127.0.0.1:8010
            "stats_url": "",                    # URL to your CRCON status page
            "bearer_token": "",                 # Bearer token (Django API Key) you can create at e.g. https://best.clan.ever/admin
            "discord_token": "",                # Your discord developer token for this bot -> https://discord.com/developers/docs/intro
            "log_level": "INFO",                # I recommend not to change this. 
            
            "register_player": [{
                "enabled": false,               # enable this feature true / false
                "verify_ingame": false          # enable the in-game validation
            }],
            "comfort_functions": [{
                "enabled": false,               # enable this feature true / false
                "dryrun": false                 # enable test mode without impact to game or player
            }],
            "map_rotation": [{
                "enabled": false,               # enable this feature true / false
                "webhook": ""                   # Webhook URL you want to show your map rotation
            }],
            "server_status": [{
                "enabled": false,               # enable this feature true / false
                "webhook": ""                   # Webhook URL you want to show your map rotation
            }],
            "artillery_calculator": [{
                "enabled": false,               # enable this feature true / false
                "interval": 100,                # Interval to be used for calculating the in-game table. 
                "in_game_messages": true        # enable in-game messages (showing the calculated table)
            }],
            "server_balance": [{
                "enabled": false,                                           # enable this feature true / false
                "level_categories": [10, 25, 50, 100, 150, 200, 250],       # A group of related levels that should be evaluated with a combat value 
                "combat_weights": [0.1, 0.25, 0.25, 0.5, 1, 1, 1, 1.25],    # combat score of the corresponding goups
                "webhook": ""                                               # url to your discord webhook
            }],
            "auto_level": [{
                "enabled": false,               # enable this feature true / false
                "dryrun": false,                # run this feature without impact to players
                "min_level": 50,                # min level which is needed when player count is reached
                "allow_vips": true,             # VIPs independently of their level can join
                "player_count": 60,             # adaptive level cap will be enforced when player count is reached
                "levelbug_enabled": true,       # player with with level 1 can join the server
                                                # Your message which is displayed to the player -> {min_level} will be replaced by configuered level
                "kick_message": "Your level is below {min_level} or you don't own a VIP seat. This server has an adaptive level cap."
            }],
            "map_vote": [{
                "enabled": false,               # enable this feature true / false
                "dryrun": false,                # run this feature without impact to the game or players
                "activate_vote": 1,             # minimum player count to enforce the map vote
                "dectivate_vote": 0,            # deactivate map vote when player count drops below
                "vote_channel_id": 0,           # You discord channel id where the vote shall happens
                "reminder": 20,                 # Time in Minutes when a reminder shall be displayed in game
                "stealth_vote": false,          # Disable all in game messages, only vote on discord is available
                "max_reminders_per_game": 0,    # Setup how many reminder shall be shown in-game
                                                # Your in-game message above the offered maps
                "vote_header": "Vote for the nextmap on <your discord>",
                "map_pool": [{
                    "day": 0,                   # Number of offered day maps
                    "night": 0,                 # Number of offered night maps
                    "wildcard": 0,              # Number of offered wildcared maps
                    "enforce": 0,               # Number of offered enforced maps
                    "battle_mode": [],          # List of game mode(s), of the default map pool [control, warfare, offensive]
                    "wildcard_mode": [],        # List of game mode(s), from which a certain number 
                                                #  can be added as a wild card [control, warfare, offensive]
                    "enforced_maps": [],        # List of maps, from which a certain number must always be offered.
                    "blacklist_maps": [],       # List of maps that should not be offered under any circumstances.
                    "exclude_played_maps": 0    # Number of past votes whose maps must not be offered again.
                }]
            }]            
        }
    ]
}
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)

***

### 5. Start the docker container

> [!Note]
> To make it easier to track software errors, this log information is not only displayed in the docker console,
> but also written to the folder as a log file. A maximum of seven days is recorded. One log file is created per day.

To run this command you have to be in the corresponding folder
``` shell
sudo docker compose up -d # starts the container as daemon
```
[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)

***

### 6. Update the the repository

Stop the docker container. To run this command you have to be in the corresponding folder
``` shell
sudo docker compose down
```

Get the new software and checkput the current release version
```shell
sudo git pull
sudo git fetch --tags
sudo git checkout <version>
sudo git branch               # verify that you are on the correct branch 
```

``` shell
sudo docker compose up -d # starts the container as deamon
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)

***

### 7. Useful commands

Show log information in docker:
``` shell
sudo docker compose logs -f
```
The following command used to remove unused Docker resources and free up disk space.
- removes all stopped containers
- removes all unused networks
- removes all dangling images
- removes all build caches

``` shell
sudo docker system prune -a
```

Show log information from current log file:
``` shell
sudo tail -n 100 -f <logfile>

# or more enhanced

tail -n 2000 -F <logfile> | grep --color=always -E 'Level: [1-4][0-9] |Level: [1-9] |Level: None |VIP: True|session has been invalidated|RESUMED|ERROR|$' 
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)