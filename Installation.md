## Installation

> [!Important]
> Currently there are no means in the bot to limit the access to the discord comands by code. YOU HAVE TO LIMIT THE ACCESS BY ROLES AND RULES!

The software is intended to run in a Docker container. I recommend that you run the Docker container alongside the CRCON server on your VSP.

### 1. Limitaion

> [!Important]
> `hll_discord_utils` is currently supporting only one Server per instance!

[Jump to the top](#content)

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

#### Discord Setup
*Written assuming you do not know discord bots and are setting this up for private deployment to your server*
1. Register yourself at https://discord.com/developers/docs/intro
2. Create a new application
3. Instalation Settings
  * Instalation Context Uncheck User Installs and Leave Guid Install Checked
  * Install Link  Set to None
4. Bot Settings
  * Give Bot a Name
  * Uncheck Public Bots
  * Uncheck *if checked* Require Oauth 2 Code Grant
  * Check: Presense Intent, Server Membrs Intent, Message Contentent Intent
5. Reset Token (Scroll Up)
  * Save this token as you will need it later
6. Install Bot
  * Go to OAuth2 and Scroll to OAuth2 URL Generator
  * In Scopes Select
    * application.commands (2nd column)
    * bot (3rd column)
  * In Bot Permisions Slect
    * View Channels
    * Create Private Threads 
    * Create Polls
    * Send Messages
    * Manage Threads
    * Send Messages in Threads
    * Read Message History
  * Take Generated Link and Open it in a new window to install

[Jump to the top](#content)

### 3. Get the hll_discord_utils from GitHub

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
[Jump to the top](#content)

### 4. Edit the config file

Copy template file to `config.json`:
``` shell
sudo cp template.json config.json
```

edit the `config.json`file due to your needs:
``` shell
sudo vi config.json
```

[Jump to the top](#content)

### 4.1 Basic setup

*(Optional but **highly** recommended):*<br>
Create a seperate CRCON user. All messages send by the Bot will be in the audit trial of the corresponding user!

```yml
{
    "rcon": [
        {
        "server_number": 1,                 // Currently space holder for multiple server support
        "api_url": "",                      // Base URL to your CRCON server e.g. https://best.clan.ever or http://127.0.0.1:8010
        "stats_url": "",                    // URL to your CRCON status page
        "bearer_token": "",                 // Bearer token (Django API Key) you can create at e.g. https://best.clan.ever/admin
        "discord_token": "",                // Your discord developer token for this bot -> https://discord.com/developers/docs/intro
        "log_level": "INFO",                // I recommend not to change this. 

        "name_change_registration": {
            "enabled": true,                // Enable/disable the name registration feature
            "t17_number": {
                "required": false,          // Whether T17 number is required for registration
                "show": true               // Whether to display T17 number in nickname
            },
            "clan_tag": {
                "show": true,              // Whether to allow clan tags
                "position": "prefix",      // Where to place clan tag ("prefix" or "suffix")
                "blocked_tags": [],        // List of disallowed clan tags
                "max_length": 4           // Maximum length of clan tags
            },
            "emojis": {
                "show": true,             // Whether to allow emojis in nicknames
                "max_count": 3            // Maximum number of emojis allowed
            },
            "roles": {
                "registered": {
                    "enabled": true,      // Whether to assign role on registration
                    "role_id": ""         // Discord role ID for registered users
                },
                "name_changed": {
                    "enabled": true,      // Whether to assign role on name change
                    "role_id": ""         // Discord role ID for name changed users
                }
            },
            "notifications": {
                "enabled": true,          // Whether to send notifications
                "channel_id": ""          // Discord channel ID for notifications
            }
        },

        "comfort_functions":[{
                "enabled": false,           // enabling the comfort functions (discord commands) You have to ensure that the access is limited!
                "dryrun": false
            }],

        "map_rotation":[{
                "enabled": false,           // enable the display of the current map rotation (if map vote is enabled only the next map will be displayed)
                "webhook": ""               // Webhook URL you want to show your map rotation
            }],

        "server_status": [{
                "enabled": false,           // enable the display of additional information see chapter "Server status"
                "webhook": ""               // Webhook URL you want to show your map rotation
            }],

        "server_balance": [{
                "enabled": false,           // enable the display of the current server balance.
                "level_categories": [10, 25, 50, 100, 150, 200, 250],       // seperate the level into cluster 
                "combat_weights": [0.1, 0.25, 0.25, 0.5, 1, 1, 1, 1.25],    // define the combat weigth for the coresponding cluster. Be aware you need one more item than in the cluster!!
                "webhook": ""               // Webhook URL you want to show your server balance
            }],
        "auto_level":[{
                "enabled": false,           // enable the adaptive level cap
                "dryrun": false,
                "min_level": 50,            // minimum level of the player
                "allow_vips": true,         // allows player with VIP independently of ther level.
                "player_count": 60,         // amount of player on the server when the rule sould be enforced
                "levelbug_enabled": true,   // allow level 1 player on the server. We all hate the lvl 1 bug.
                "kick_message": "Your level is below {min_level} or you don't own a VIP seat. This server has an adaptive level cap."
            }],
        "map_vote": [{
                "enabled": false,           // enables the map vote
                "dryrun": false,
                "activate_vote": 55,         // minimum amount of playwer to activate the map vote function
                "dectivate_vote": 50,        // minimum amount of playeer to deactivate the map vote function
                "vote_channel_id": 0,        // discord channel id where the vote should happens
                "reminder": 20,              // time in minutes to remind the player to vote 
                "stealth_vote": false,       // if true a message will only be sent to discord and not in game
                "max_reminders_per_game": 0, // You can limit the number of reminders shown in game. Set to 0 for unlimited.
                "vote_header": "Vote for the nextmap on <your discord>", // add here your header for the vote window ingame
                "default_map_filter":[{      // map names and enviroment can be found here https://gist.github.com/timraay/5634d85eab552b5dfafb9fd61273dc52
                                             // ensure that all items are !! lower case !!  
                    "enviroment": [],        // enviroment filter e.g "day"
                    "game_mode": []          // game mode filter e.g "warfare"
                }],
                "map_pool":[{
                    "day": 0,                     // Amount of day maps in the vote
                    "night": 0,                   // Amount of night maps in the vote
                    "wildcard": 0,                // Amount of wildcard maps in the vote
                    "enforce": 0,                 // Amount of enforced maps in the vote.
                                                  // Important, this are not additional maps. They will replace maps from day and night selection! 
                    "battle_mode":[],             // Pool from which the random maps are to be drawn.
                                                  // e.g ["warefare", "control"]
                    "wildcard_mode":[],           // Pool from which the wildcards maps are to be drawn.
                                                  // e.g ["offensive"]
                    "enforced_maps":[],           // Pool of maps that should be used at every map. Normal usage when new maps are available
                                                  // e.g ["elsenbornridge_warfare_day", "elsenbornridge_warfare_night", "elsenbornridge_warfare_morning"]
                    "blacklist_maps":[],          // Pool of maps that should be used at every map. Normal usage when new maps are available
                                                  // e.g ["kursk_warfare_night", "remagen_warfare", "remagen_warfare_night"]
                    "exclude_played_maps": 0      // Number of maps that may not be reused over n votes.
                }]
            }]
    }]
}
```

[Jump to the top](#content)