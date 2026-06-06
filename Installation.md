# Installation

### Introduction 
> [!Important]
> Access to Discord slash commands can be restricted per feature using the `groups` configuration (Discord role names). Additionally, you should restrict command visibility in Discord's server settings under *Integrations*.
> Always verify that only authorised people can execute commands!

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
- I assume that you are using folder `/opt` as intended for proprietary software.
- I assume that you are aware using editors like `vi`, `vim`, `emacs` or `nano`

> [!TIP]
> I observed exceptions due to unresolved urls by using an external DNS.
> I recommend to insert the IP address of you CRCON into your local `/etc/hosts` file

> [!Important]
> For the adaptive level cap function the software needs to read the current level of the player. <br>
> Unfortunately the CRCON API cannot handle whitespaces at the end of the user name. <br>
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
- Installation Settings
  - Installation Context: Uncheck User Installs and leave Guild Install checked
    - Install Link: Set to None
- Bot Settings
  - Give Bot a Name
  - Uncheck Public Bot
  - Uncheck *if checked* Require OAuth2 Code Grant
  - Check: Presence Intent, Server Members Intent, Message Content Intent
- Reset Token (Scroll Up)
  - Save this token as you will need it later
- Install Bot
  - Go to OAuth2 and scroll to OAuth2 URL Generator
  - In Scopes select
    - `application.commands` (2nd column)
    - `bot` (3rd column)
  - In Bot Permissions select
    - View Channels
    - Create Private Threads
    - Create Polls
    - Send Messages
    - Manage Threads
    - Send Messages in Threads
    - Read Message History
    - Embedded Links **_(new)_**
    - Attach Files **_(new)_**
  - Take the generated link and open it in a new window to install
- Get your Guild ID (Discord Server ID)
  - In Discord go to *Settings → Advanced* and enable **Developer Mode**
  - Right-click your Discord server icon and select **Copy Server ID**
  - This value goes into `guild_id` in `config.json`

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

Edit the `config.json` file according to your needs:
``` shell
sudo vi config.json
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)

***

### 5.1 Basic setup

*(Optional but **highly** recommended):*<br>
Create a separate CRCON user. All messages sent by the Bot will be in the audit trail of the corresponding user!

```json
{
    "config_version": 2,
    "rcon": [
        {
            "server_number": 1,                 
            "api_url": "",                       
            "stats_url": "",                     
            "bearer_token": "",                  
            "discord_token": "",                 
            "guild_id": 0,                       
            "log_level": "INFO",                 

            "register_player": [{
                "enabled": false,               
                "verify_ingame": false          
            }],
            "comfort_functions": [{
                "enabled": false,               
                "dryrun": false,                
                "after_game_message": [{
                    "enabled": false,           
                    "messages": [["After game message here", "Or second message here"]]
                }],
                "auto_unban": [{
                    "enabled": false,           
                    "VIP": true,                
                    "Clan": false,              
                    "Clans": [""]               
                }],
                "broadcast_message": [{
                    "enabled": false            
                }]
            }],
            "map_rotation": [{
                "enabled": false,               
                "webhook": ""                   
            }],
            "server_status": [{
                "enabled": false,               
                "webhook": ""                   
            }],
            "artillery_calculator": [{
                "enabled": false,               
                "interval": 100,                
                "in_game_messages": true        
            }],
            "server_balance": [{
                "enabled": false,                                          
                "level_categories": [10, 25, 50, 100, 150, 200, 250],     
                "combat_weights": [0.1, 0.25, 0.25, 0.5, 1, 1, 1, 1.25], 
                "webhook": ""                                              
            }],
            "auto_level": [{
                "enabled": false,               
                "dryrun": false,                
                "min_level": 50,                
                "allow_vips": true,             
                "player_count": 60,             
                "levelbug_enabled": true,       
                "kick_message": "Your level is below {min_level} or you don't own a VIP seat. This server has an adaptive level cap."
            }],
            "map_vote": [{
                "enabled": false,               
                "dryrun": false,                
                "activate_vote": 1,             
                "dectivate_vote": 0,            
                "vote_channel_id": 0,           
                "reminder": 20,                 
                "stealth_vote": false,          
                "max_reminders_per_game": 0,    
                "duplicate_maps": true,         
                "audit_webhook": "",            
                "vote_header": "Vote for the nextmap on <your discord>",
                "map_pool": [{
                    "profile": "default",       
                    "day": 0,                   
                    "night": 0,                 
                    "wildcard": 0,              
                    "enforce": 0,               
                    "battle_mode": [],          
                    "wildcard_mode": [],        
                    "enforced_maps": [],        
                    "blacklist_maps": [],       
                    "exclude_played_maps": 0    
                }],
                "schedule": [{
                    "profile": "default",       
                    "on": "14:00",              
                    "off": "00:30",             
                    "days": ["mon", "tue", "wed", "thu", "fri", "sat", "sun"]
                }]
            }],
            "inappropriate_name": [{
                "enabled": false,               
                "dryrun": false,                
                "threshold": 0.85,              
                "channel_id": 0,                
                "blacklist_id": 0,              
                "check_history_once": false,    
                "temp_ban_duration": 0,         
                "kick_message": "Your name violates server rules. Please change it before rejoining.",
                "temp_ban_message": "Your name violates server rules (temp ban).",
                "perma_ban_message": "Your name violates server rules (permanent ban).",
                "watch_message": "Watchlist message",
                "blacklist": [],                
                "whitelist": []                 
            }],
            "discord_commands": [{
                "enabled": false,               
                "dryrun": false,                
                "admin_always": false,          
                "groups": [""],                 
                "punish_me": [{
                    "enabled": false,
                    "groups": [""]              
                }],
                "switch_me": [{
                    "enabled": false,
                    "groups": [""]              
                }],
                "remove_player_from_squad": [{
                    "enabled": false,
                    "groups": [""]              
                }],
                "who_killed_me": [{
                    "enabled": false,
                    "groups": [""]              
                }],
                "whom_i_killed": [{
                    "enabled": false,
                    "groups": [""]              
                }],
                "vip_management": [{
                    "enabled": false,
                    "dryrun": false,
                    "allow_gift_from_permanent": false,
                    "groups": [""]              
                }]
            }]
        }
    ]
}
```

**Field reference:**

| Field | Description |
|---|---|
| `server_number` | Placeholder for future multi-server support |
| `api_url` | Base URL to your CRCON server, e.g. `https://best.clan.ever` or `http://127.0.0.1:8010` |
| `stats_url` | URL to your CRCON status page |
| `bearer_token` | Bearer token (Django API Key), create at e.g. `https://best.clan.ever/admin` |
| `discord_token` | Your Discord bot token → https://discord.com/developers/docs/intro |
| `guild_id` | Your Discord Server ID (right-click server → Copy Server ID, requires Developer Mode) |
| `log_level` | Logging verbosity, `INFO` recommended |
| `dryrun` | When `true`, runs the feature without any impact on the game or players |
| `groups` | List of Discord role names that are allowed to use the command |
| `admin_always` | When `true`, server admins can always use commands regardless of `groups` |

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)

***

### 6. Start the docker container

> [!Note]
> To make it easier to track software errors, this log information is not only displayed in the docker console,
> but also written to the folder as a log file. A maximum of seven days is recorded. One log file is created per day.

To run this command you have to be in the corresponding folder
``` shell
sudo docker compose up -d # starts the container as daemon
```
[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)

***

### 7. Update the repository

Stop the docker container. To run this command you have to be in the corresponding folder
``` shell
sudo docker compose down
```

Get the new software and checkout the current release version
```shell
sudo git pull
sudo git fetch --tags
sudo git checkout <version>
sudo git branch               # verify that you are on the correct branch 
```

``` shell
sudo docker compose up -d # starts the container as daemon
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Installation)

***

### 8. Useful commands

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
