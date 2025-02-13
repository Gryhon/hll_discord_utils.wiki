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
- You can pause and resume the election with a discord command. This could be usefull, if you are prepare a clan ware and you would like to pause the vote function during the cw.

#### Enhanced features

> [!Important] 
> `Player registration` feature might be necessary!

- As a player, you can register so that you do not receive any further reminders in the game after the election.<br> :point_right: `Player registration` is needed :point_left:
- If you need or want to restart the docker container, it has no effect on the existing vote.<br> :information_source: When the container is restarted, the existing vote is evaluated and will be used.
- There is also a Dry Run function that allows you to try out the function without involving all players in the game.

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

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `Map Vote`.

```yml
{
    # ...

     "map_vote": [{
        "enabled": false,              # enable this feature true / false
        "dryrun": false,               # run this feature without impact to the game or players
        "activate_vote": 1,            # minimum player count to enforce the map vote
        "dectivate_vote": 0,           # deactivate map vote when player count drops below
        "vote_channel_id": 0,          # You discord channel id where the vote shall happens
        "reminder": 20,                # Time in Minutes when a reminder shall be displayed in game
        "stealth_vote": false,         # Disable all in game messages, only vote on discord is available
        "max_reminders_per_game": 0,   # Setup how many reminder shall be shown in-game
                                       # Your in-game message above the offered maps
        "vote_header": "Vote for the nextmap on <your discord>", 
        "map_pool": [{
            "day": 0,                  # Number of offered day maps
            "night": 0,                # Number of offered night maps
            "wildcard": 0,             # Number of offered wildcared maps
            "enforce": 0,              # Number of offered enforced maps
            "battle_mode": [],         # List of game mode(s), of the default map pool [control, warfare, offensive]
            "wildcard_mode": [],       # List of game mode(s), from which a certain number 
                                            # can be added as a wild card [control, warfare, offensive]
            "enforced_maps": [],       # List of maps, from which a certain number must always be offered.
            "blacklist_maps": [],      # List of maps that should not be offered under any circumstances.
            "exclude_played_maps": 0   # Number of past votes whose maps must not be offered again.
        }]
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

    # ...
}
```
[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# Server Balance

### Description

#### Key Features
- Display of the balance of both sides.
- Comparison of the players score in relation to level cluster
- Level clusters are configurable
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

    # ...
}
```
[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# Server Status

### Description

With the help of this feature, basic information about your server is displayed

#### Key Features
  - Display of the current map
  - Display of the next map
  - Amount of player on both sides
  - Total amount of player
  - Time Remaining
  - Sector control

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
  - Display of the current map rotation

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

#### Key eatures
  - I would like to address a message to one fraction or both fractions. The existing function is too cumbersome for me.
    - You can send a broadcast message to one or both fractions with predifined messages like `Please balance the server` or `Server will be closed after this game`.
    - Additionally it is possible to send free text.
  - For artillery player I added a mil calculator.

***

### Screenshot

<div style="display: flex; justify-content: center;">
  <img src="https://github.com/Gryhon/hll_discord_utils/blob/public/Assets/broadcast_message.png" alt="Logo" width="400">
</div>

### Configuration

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately.

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `Comfort`.

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***

# Artillery Calculator

### Description

#### Key features
  - provides a discord command to perform a meter to MIL calculation in a discord thread
  - all fractions are supported

#### Enhanced features
  - Presentation o an in-game meter <-> MIL table related to the current entered distance<br> :point_right: `Player registration` is needed :point_left:

> [!Important] 
> `Player registration` feature might be necessary!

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

#### Key Features
  - Connect the Discord user with the T17 account
  - (optional) Generate an in-game message for player validation. 
    - Enter the provided number in Discord to complete the registration.

### Screenshot:

<ToDo>

### Configuration:

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately. <br>

Below you will find an excerpt from the overall configuration, which is reduced to the function of the `Player registration`.

```yml
{
    # ...

        "register_player": [{
            "enabled": false,         # enable this feature true / false
            "verify_ingame": false   # enable the in-game validation
      }]

    # ...
}
```

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***


# Name Change Registration _(under construction)_ :bangbang:

The `name_change_registration` section controls the Discord nickname registration and formatting feature:

- `enabled`: Master switch for the entire feature
- `t17_number`: Controls T17 number requirements and display
- `clan_tag`: Controls clan tag formatting and restrictions
- `emojis`: Controls emoji usage in nicknames
- `roles`: Configure role assignments for registered users
- `notifications`: Configure notification settings for registration events

Make sure to replace the role_id and channel_id values with your Discord server's specific IDs.

***

### Screenshot

ToDo

***

### Configuration

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately.

Below you will find an excerpt from the overall configuration, which is reduced to the function of the server status.

[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

***
