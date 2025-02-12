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