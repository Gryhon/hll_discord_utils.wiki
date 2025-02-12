### Vote Map

The main reason for developing this tool set is to provide the map vote function for console players. 

- A random selection of maps will be created and made available as a poll in a Discord channel.
- The random generator can be controlled within limits.
  - You can determine which type of cards should be played (e.g. warfare, control, offensive).
  - You can determine how many day or night maps should be offered
  - You can create a blacklist of maps that should not be offered under any circumstances.
  - You can determine how many maps from a certain pool should always be offered. This is particularly interesting if there is a new map that you would like to play more often.
  - It is also possible to select a number of maps from a wildcard list. (e.g. control or offensive). These are offered in addition to the previously selected cards.
  - It is configurable from what number of players, the vote is available and when with how many players it is deactivated. This hysteresis avoids toggling the vote function.
- As a player, you can register so that you do not receive any further reminders in the game after the election.
  - The interval at which a reminder is sent to the players can be set.
- There is also a Dry Run function that allows you to try out the function without involving all players in the game.
- The intermediate vote result is presented as a message in the game
- If you need or want to restart the docker container, it has no effect on the existing choice. When the container is restarted, the existing choice is evaluated and used.
- You can pause and resume the election with a discord command. This could be usefull, if you are prepare a clan ware and you would like to pause the vote function during the cw.

#### Example:

<div style="display: flex; justify-content: space-around; align-items: center;">
  <img src="https://github.com/Gryhon/hll_discord_utils/tree/public/Assets/discord_vote.png" alt="Logo" width="250">
  <img src="https://github.com/Gryhon/hll_discord_utils/tree/public/Assets/ingame_vote_start.png" alt="Logo" width="250">
  <img src="https://github.com/Gryhon/hll_discord_utils/tree/public/Assets/ingame_vote_now.png" alt="Logo" width="250">
</div>

<div style="text-align: left; margin-left: 15px; margin-top: 50px">
  <img src="https://github.com/Gryhon/hll_discord_utils/tree/public/Assets/voter_registration.png" alt="Logo" width="300">
</div>