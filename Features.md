# Vote Map

### Description

> [!Note] 
> The main reason for developing this tool set is, to provide the `map vote function` for console players.

#### Key features
- A random selection of maps will be created and made available as a poll in a Discord channel.
- The current map rotation is saved before the map vote starts and the rotation is restored once the vote stops.
- The random generator can be controlled within limits.
  - You can determine which type of maps should be played (e.g. warfare, control, offensive).
  - You can determine how many day or night maps should be offered
  - You can create a blacklist of maps that should not be offered under any circumstances.
  - You can determine how many maps from a certain pool should always be offered. This is particularly interesting if there is a new map that you would like to play more often.
  - It is also possible to select a number of maps from a wildcard list. (e.g. control or offensive). These are offered in addition to the previously selected cards.
  - It is configurable from what number of players, the vote is available and when with how many players it is deactivated. This hysteresis avoids toggling the vote function.
  - The interval at which a reminder is sent to the players can be set.
- The intermediate vote result is presented as a message in the game
- Discord command `/map_vote` with `pause`, `resume` and `status` actions. This could be usefull, if you are prepare a clan war and you would like to pause the vote function during the cw.

#### Enhanced features

> [!Important] 
> `Player registration` feature might be necessary!

- As a player, you can register so that you do not receive any further reminders in the game after the election.<br> :point_right: `Player registration` is needed :point_left:
- If you need or want to restart the docker container, it has no effect on the existing vote.<br> :information_source: When the container is restarted, the existing vote is evaluated and will be used.
- There is also a Dry Run function that allows you to try out the function without involving all players in the game.
- Audit webhook to log all vote results in a separate Discord channel.
- Schedule feature: You can configure days and times when the map vote should be active or inactive (e.g. only on weekends or at certain hours).
- Multiple map pool profiles can be defined and switched on schedule (e.g. different map pool during seeding hours vs. prime time).

### Screenshot

<div style="display: flex; justify-content: space-around; align-items: center;">
  <img src="https://github.com/Gryhon/hll_discord_utils/blob/public/Assets/discord_vote.png" alt="Logo" width="250">
  <img src="https://github.com/Gryhon/hll_discord_utils/blob/public/Assets/ingame_vote_start.png" alt="Logo" width="250">
  <img src="https://github.com/Gryhon/hll_discord_utils/blob/public/Assets/ingame_vote_now.png" alt="Logo" width="250">
</div>

### Configuration

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately.<br>
> --> _For using enhanced features, `Player registration` feature might be necessary!_ <--

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `Map Vote`. The example shows multiple map pool profiles and a complex schedule with different settings for weekdays, weekends and seeding hours.

```yml
{
    # ...

     "map_vote": [{
        "enabled": false,              # enable this feature true / false
        "dryrun": false,               # run this feature without impact to the game or players
        "activate_vote": 1,            # minimum player count to enforce the map vote
        "dectivate_vote": 0,           # deactivate map vote when player count drops below
        "vote_channel_id": 0,          # You discord channel id where the vote shall happens
        "audit_webhook": "",           # webhook to log vote results
        "reminder": 20,                # Time in Minutes when a reminder shall be displayed in game
        "stealth_vote": false,         # Disable all in game messages, only vote on discord is available
        "duplicate_maps": true,        # allow duplicate maps (different environment) in vote list
        "max_reminders_per_game": 0,   # Setup how many reminder shall be shown in-game
                                       # Your in-game message above the offered maps
        "vote_header": "Vote for the nextmap on <your discord>", 

        # ---------------------------------------------------------------
        # Map Pool profiles - can be referenced by name from the schedule
        # Multiple profiles allow you to switch the random map generator
        # depending on the time of day or weekday.
        # ---------------------------------------------------------------
        "map_pool": [
            {
                "profile": "default",          # default profile for prime time
                "day": 3,                      # 3 day maps in vote
                "night": 1,                    # 1 night map in vote
                "wildcard": 1,                 # 1 wildcard
                "enforce": 1,                  # 1 enforced map (e.g. new map)
                "battle_mode": ["warfare"],    # only warfare in default pool
                "wildcard_mode": ["offensive"],# wildcards from offensive pool
                "enforced_maps": ["stmereeglise_warfare"],
                "blacklist_maps": ["hill400_warfare"],
                "exclude_played_maps": 2       # do not offer maps from last 2 votes
            },
            {
                "profile": "weekend_offensive",# special weekend profile
                "day": 4,                      # 4 day maps
                "night": 1,                    # 1 night map
                "wildcard": 0,                 # no wildcards
                "enforce": 0,                  # no enforced maps
                "battle_mode": ["offensive"],  # offensive maps only
                "wildcard_mode": [],
                "enforced_maps": [],
                "blacklist_maps": [],
                "exclude_played_maps": 1
            },
            {
                "profile": "seeding",          # quiet hours / low player count
                "day": 5,                      # 5 day maps
                "night": 0,                    # no night maps during seeding
                "wildcard": 0,
                "enforce": 0,
                "battle_mode": ["warfare"],    # easy maps for seeding
                "wildcard_mode": [],
                "enforced_maps": [],
                "blacklist_maps": ["kursk_warfare", "stalingrad_warfare"],
                "exclude_played_maps": 0
            }
        ],

        # ---------------------------------------------------------------
        # Schedule - defines when the vote is active and which map pool
        # profile is used. Multiple schedules can overlap on different
        # days/times. Each schedule references a map_pool by name.
        # ---------------------------------------------------------------
        "schedule": [
            {
                # weekdays prime time - use the default profile
                "on":  "17:00",
                "off": "23:30",
                "profile": "default",
                "days": ["mon", "tue", "wed", "thu", "fri"]
            },
            {
                # weekday seeding hours - use the seeding profile
                "on":  "10:00",
                "off": "17:00",
                "profile": "seeding",
                "days": ["mon", "tue", "wed", "thu", "fri"]
            },
            {
                # weekend prime time - switch to the offensive profile
                "on":  "12:00",
                "off": "02:00",
                "profile": "weekend_offensive",
                "days": ["sat", "sun"]
            }
        ]
    }]

    # ...
}
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# Discord User Commands

### Description

> [!Note]
> Players can interact with the game server directly through Discord slash commands. Each command can be enabled/disabled independently and assigned to specific Discord roles.

> [!Important] 
> `Player registration` feature is required for these commands!

#### Key features
- `/switch_me` - Switches the player to the other team. Requires the player to be ingame.
- `/punish_me` - Punishes the player in game to avoid additional cooldown after a respawn. Requires the player to be ingame.
- `/who_killed_me` - Shows the player which players killed him in the current match, including weapon and death statistics.
- `/whom_i_killed` - Shows the player which players he killed in the current match, including weapon and kill statistics.
- `/remove_player_from_squad` - Allows a Squad Leader to remove a player from their squad. (SL only)

#### Enhanced features
- Configurable Discord roles per command - only members of specific roles can use a command.
- Admin override option (`admin_always`) - admins can use all commands regardless of role configuration.
- Dry-Run mode for testing without impact on game or players.
- All commands provide feedback in Discord (success/error messages, ephemeral so only the user sees them).
- `/who_killed_me` and `/whom_i_killed` show live match statistics (K/D ratio, kill streak, kills/min, deaths/min, teamkills) plus the last 7 events with weapon used.

### Screenshot

**ToDo**

### Configuration

> [!TIP]
> Each command runs independently and can be enabled/disabled separately. <br>
> --> _`Player registration` feature is required!_ <--

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `Discord User Commands`.

```yml
{
    # ...

    "discord_commands": [{
        "enabled": false,                  # master switch for all user commands
        "dryrun": false,                   # run without impact to the game or players
        "admin_always": false,             # admins bypass role restrictions
        "groups": [""],                    # default Discord role IDs for command access
        
        "switch_me": [{
            "enabled": false,              # enable this command true / false
            "groups": [""]                 # Discord role IDs allowed to use this command
        }],
        
        "punish_me": [{
            "enabled": false,              # enable this command true / false
            "groups": [""]                 # Discord role IDs allowed to use this command
        }],
        
        "who_killed_me": [{
            "enabled": false,              # enable this command true / false
            "groups": [""]                 # Discord role IDs allowed to use this command
        }],
        
        "whom_i_killed": [{
            "enabled": false,              # enable this command true / false
            "groups": [""]                 # Discord role IDs allowed to use this command
        }],
        
        "remove_player_from_squad": [{
            "enabled": false,              # enable this command true / false
            "groups": [""]                 # Discord role IDs allowed (SL role recommended)
        }]
    }]

    # ...
}
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# VIP Management

### Description

> [!Note]
> Discord commands to view your own VIP status and gift VIP days to other players directly from Discord.

> [!Important] 
> `Player registration` feature is required for these commands!

#### Key features
- `/vip_status` - Check your own VIP status and remaining days.
- `/gift_vip` - Gift one VIP day to another player. The day is deducted from your own VIP account.

#### Enhanced features
- Confirmation dialog before the VIP transfer is executed (60 seconds timeout).
- Configurable option to allow gifting from permanent VIP accounts (`allow_gift_from_permanent`).
- Donor and recipient receive feedback embeds showing the new VIP expiry dates.
- Dry-Run mode for testing without impact on the VIP accounts.

### Screenshot

**ToDo**

### Configuration

> [!TIP]
> VIP management runs independently and can be combined with `Adaptive Level Cap` for VIP exceptions.<br>
> --> _`Player registration` feature is required!_ <--

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `VIP Management`. This is a sub-feature of `discord_commands`.

```yml
{
    # ...

    "discord_commands": [{
        # ...

        "vip_management": [{
            "enabled": false,                   # enable this feature true / false
            "dryrun": false,                    # run without impact
            "allow_gift_from_permanent": false, # allow gifting from permanent VIP accounts
            "groups": [""]                      # Discord role IDs allowed to use this command
        }]
    }]

    # ...
}
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# Inappropriate Name Detection

### Description

> [!Note]
> Automatically detects and moderates players with inappropriate names using fuzzy matching algorithms with high accuracy and low false positive rates.

#### Key features
- Fuzzy matching of player names against a configurable blacklist.
- Uses Damerau-Levenshtein distance, Soundex and Leetspeak normalization to catch variations like `H1tler`, `Htlr`, `Hi.tler` etc.
- A configurable threshold determines how strict the matching is (e.g. `0.85`).
- Whitelist support for names that should not be flagged.
- Multiple actions available: kick, temporary ban, permanent ban, or watch-only mode.

#### Enhanced features
- Persistent Discord views - flagged names are presented in a Discord channel where admins can decide the action via buttons.
- Buttons survive bot restarts (persistent custom_ids per player_id).
- Optional history check on first start - all currently registered names are checked against the blacklist once.
- Dry-Run mode for testing without impact on players.
- Configurable kick, temp ban, perma ban, and watch messages.
- Audit logging into a dedicated Discord blacklist channel.

### Screenshot

**ToDo**

### Configuration

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately.

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `Inappropriate Name Detection`.

```yml
{
    # ...

    "inappropriate_name": [{
        "enabled": false,                   # enable this feature true / false
        "dryrun": false,                    # run without impact to players
        "channel_id": 0,                    # Discord channel for admin notifications
        "blacklist_id": 0,                  # Discord channel id for blacklist log messages
        "check_history_once": false,        # check all registered names once on startup
        "threshold": 0.85,                  # matching threshold (0.0 - 1.0)
        "temp_ban_duration": 0,             # temp ban duration in hours (0 = no temp ban)
        "kick_message": "Your name violates server rules. Please change it before rejoining.",
        "temp_ban_message": "Your name violates server rules (temp ban).",
        "perma_ban_message": "Your name violates server rules (permanent ban).",
        "watch_message": "Watchlist message",
        "blacklist": [],                    # list of flagged names/patterns
        "whitelist": []                     # list of names that shall not be flagged
    }]

    # ...
}
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# Adaptive Level Cap

### Description

I have noticed that on some servers simply kick players after seeding because they are below a certain level. I didn't like this behavior, so I developed the adaptive level cap.

#### Key Features
  - After reaching a certain number of players, new players below a certain level are no longer allowed to join the server.
  - Players who are already on the server before this limit is reached remain untouched and can continue to play.
  - Players with VIP status are allowed on the server regardless of their level. (per configuration)
  - Players who have the level 1 bug can access the server. (per configuration)

### Screenshot

**ToDo**

### Configuration

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately.

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `Adaptive Level Cap`.

```yml
{
    # ...

    "auto_level": [{
        "enabled": false,          # enable this feature true / false
        "dryrun": false,           # run this feature without impact to players
        "min_level": 50,           # min level which is needed when player count is reached
        "allow_vips": true,        # VIPs independently of their level can join
        "player_count": 60,        # adaptive level cap will be enforced when player count is reached
        "levelbug_enabled": true,  # player with with level 1 can join the server
                                   # Your message which is displayed to the player -> {min_level} will be replaced by configuered level
        "kick_message": "Your level is below {min_level} or you don't own a VIP seat. This server has an adaptive level cap."
    }]

    # ...
}
```
[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# Server Balance

### Description

This function is intended to show how balanced a game is by comparing player levels and combat scores between both sides.

#### Key Features
- Display of the balance of both sides as a Discord embed via webhook.
- Comparison of the players score in relation to level clusters.
- Level clusters are configurable.
- A level cluster receives a certain combat value, which is included in a higher-level balance calculation.

#### Screenshot

<div style="display: flex; justify-content: center;">
  <img src="https://github.com/Gryhon/hll_discord_utils/blob/public/Assets/serer_balance.png" alt="Server Balance" width="400">
</div>

### Configuration:

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately.

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `Server Balance`.

```yml
{
    # ...

   "server_balance": [{
        "enabled": false,                                           # enable this feature true / false
        "level_categories": [10, 25, 50, 100, 150, 200, 250],       # A group of related levels that should be evaluated with a combat value 
        "combat_weights": [0.1, 0.25, 0.25, 0.5, 1, 1, 1, 1.25],    # combat score of the corresponding goups
        "webhook": ""                                               # url to your discord webhook
    }]

    # ...
}
```
[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# Server Status

### Description

With the help of this feature, basic information about your server is displayed in a Discord channel via webhook. The message is updated in-place, so it stays at the same position.

#### Key Features
  - Display of the current map
  - Display of the next map
  - Amount of player on both sides
  - Total amount of player
  - Time Remaining
  - Sector control

#### Enhanced Features
  - Non-blocking async updates - the bot stays responsive even during webhook updates.
  - Automatic retry logic for failed API calls.
  - In-place message updates via webhook (message stays at the same position in Discord).

### Screenshot

<div style="display: flex; justify-content: center;">
  <img src="https://github.com/Gryhon/hll_discord_utils/blob/public/Assets/server_status.png" alt="Server Startus" width="400">
</div>

### Configuration

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately.

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `server status`.

```yml
{
    # ...

    "server_status": [{
        "enabled": false,    # enable this feature true / false
        "webhook": ""        # url to your discord webhook
    }]

    # ...
}
```
[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# Map Rotation

### Description

#### Keyfeatures
  - Display of the current map rotation in a Discord channel via webhook.
  - The message is updated in-place whenever the rotation changes.

### Screenshot

<div style="display: flex; justify-content: center;">
  <img src="https://github.com/Gryhon/hll_discord_utils/blob/public/Assets/map_rotation.png" alt="Map Rotation" width="250">
</div>

### Configuration

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately.

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `Map Rotation`.

```yml
{
    # ...

    "map_rotation": [{
        "enabled": false,    # enable this feature true / false
        "webhook": ""        # url to your discord webhook
    }]

    # ...
}
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# Comfort

### Description

Comfort functions provide three independent sub-features for administrators: broadcast messages, after-game messages and auto-unban.

#### Key features
  - `/broadcast_message` Discord command - send a message to one or both fractions:
    - Predefined messages like `Please balance the server` or `Server will be closed after this game`.
    - Free text input.
    - Choice of fraction (Allies, Axis, or both).
  - **After-game messages**: A configurable list of message groups. After each game, one group is randomly selected and broadcasted in game.
  - **Auto-unban**: Automatically unbans VIP players and/or clan members after temporary bans.
    - Configurable to unban VIPs only, clan members only, or both.
    - Configurable list of clan tags for the auto-unban.

### Screenshot

<div style="display: flex; justify-content: center;">
  <img src="https://github.com/Gryhon/hll_discord_utils/blob/public/Assets/broadcast_message.png" alt="Logo" width="400">
</div>

### Configuration

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately. Each sub-feature (broadcast_message, after_game_message, auto_unban) can be enabled individually.

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `Comfort`.

```yml
{
    # ...

    "comfort_functions": [{
        "enabled": false,                       # master switch for all comfort functions
        "dryrun": false,                        # run without impact
        
        "after_game_message": [{
            "enabled": false,                   # enable after game message
            "messages": [                       # list of message groups, randomly selected
                ["After game message here", "Or second message here"]
            ]
        }],
        
        "auto_unban": [{
            "enabled": false,                   # enable auto-unban
            "VIP": true,                        # auto-unban VIP players
            "Clan": false,                      # auto-unban clan members
            "Clans": [""]                       # list of clan tags
        }],
        
        "broadcast_message": [{
            "enabled": false                    # enable /broadcast_message command
        }]
    }]

    # ...
}
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# Artillery Calculator

### Description

#### Key features
  - `/mil_calculator` Discord command - calculate mils from distance in meters in a Discord thread.
  - All fractions are supported.

#### Enhanced features
  - Presentation of an in-game meter <-> MIL table related to the current entered distance.<br> :point_right: `Player registration` is needed :point_left:

> [!Important] 
> `Player registration` feature might be necessary for the in-game table!

### Screenshot

<ToDo>

### Configuration:

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately. <br>
> --> _For using enhanced features, `Player registration` feature might be necessary!_ <--

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `Artillery Calculator`.

```yml
{
    # ...

    "artillery_calculator": [{
        "enabled": false,            # enable this feature true / false
        "interval": 100,             # Interval to be used for calculating the in-game table. 
        "in_game_messages": true     # enable in-game messages (showing the calculated table)
    }]

    # ...
}
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# Player Registration

### Description

The base feature for connecting Discord users to their T17 in-game account. Required for most other features (Discord User Commands, VIP Management, Vote Map reminder mute, Artillery Calculator in-game table).

#### Key Features
  - `/link_t17_user` - Connect the Discord user with the T17 account.
  - `/unlink_me` - Each player can remove his own registration.
  - `/unlink_user` (admin only) - Admins can remove the registration of any user.
  - Optional in-game validation:
    - On registration, a random number is shown to the player in game.
    - The player must enter this number in Discord to complete the registration.
    - Prevents registration with foreign T17 accounts.

### Screenshot:

<ToDo>

## Configuration

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately.


[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***
