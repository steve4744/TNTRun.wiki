Each sign is created as in the picture below left. If the join sign and leaderboard signs are created correctly they should appear like the signs in the picture below right.

The join sign colours are configurable in _config.yml_, and the leaderboard sign colours and text in _messages.yml_. The leaderboard sign will automatically refresh at the end of each game.

The leave and vote signs have largely been superseded by using inventory items but can still be used if required.

If a join sign is placed on a STAINED_GLASS block, the glass colour can be configured to reflect the status of the arena, for example GREEN/waiting, RED/in-game, BLACK/disabled.
```
signs:
  blockcolour:
    disabled: BLACK
    ingame: RED
    starting: ''
    waiting: GREEN
```

![image](https://user-images.githubusercontent.com/6975392/99962569-50d6f900-2d88-11eb-890f-0cee740de617.png)   ![image](https://user-images.githubusercontent.com/6975392/99962719-972c5800-2d88-11eb-80c9-c3d02fcc8dc0.png)
