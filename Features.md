# 2. Adaptive Level Cap

### Description:

I have noticed that on some servers simply kick players after seeding because they are below a certain level. I didn't like this behavior, so I developed the adaptive level cap. And this is how it works:
  - After reaching a certain number of players, new players below a certain level are no longer allowed to join the server.
  - Players who are already on the server before this limit is reached remain untouched and can continue to play.
  - Players with VIP status are allowed on the server regardless of their level. (per configuration)
  - Players who have the level 1 bug can access the server. (per configuration)

***

### Example Screenshot:

**ToDo**

***

### Configuration:

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately.

Below you will find an excerpt from the overall configuration, which is reduced to the function of the adaptive level cap.

```yml
{
    # ...

    "auto_level": [{
      "enabled": false,          # enable this function true / false
      "dryrun": false,           # run this feature without impact to players
      "min_level": 50,           # min level which is needed when player count is reached
      "allow_vips": true,        # VIPs independently of their level can join
      "player_count": 60,        # adaptive level cap will be enforced when player count is reached
      "levelbug_enabled": true,  # player with with level 1 can join the server
      "kick_message":            # Your message which is displayed to the player -> {min_level} will be replaced by configuered level
                      "Your level is below {min_level} or you don't own a VIP seat. This server has an adaptive level cap."

    # ...
}
```
[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)

# 3. Server Status

### Description:

With the help of this feature, basic information about your server is displayed, such as:
  - Display of the current map
  - Display of the next map
  - Amount of player on both sides
  - Total amount of player
  - Time Remaining
  - Sector control

***

### Example Screenshot:

<div style="display: flex; justify-content: center;">
  <img src="https://github.com/Gryhon/hll_discord_utils/blob/public/Assets/server_status.png" alt="Logo" width="400">
</div>

***

### Configuration:

> [!TIP]
> Even if I repeat myself, each function runs independently and can be used separately.

Below you will find an excerpt from the overall configuration, which is reduced to the function of the server status.

```yml
{
    # ...

    "server_status": [{
      "enabled": false,    # enable this function true / false
      "webhook": ""        # url to your discord webhook
    }]

    # ...
}
```
[Jump to the top](https://github.com/Gryhon/hll_discord_utils/wiki/Features)