# Column dictionary: nhl-shots-2025-26.csv

| Column | Type | Description |
|---|---|---|
| `season` | integer | Season id, 20252026. |
| `game_id` | integer | Game id. The same id works in the PuckAPI API. |
| `game_date` | string | Date of the game, YYYY-MM-DD. |
| `game_type` | string | regular or playoff. |
| `home_team` | string | Home team abbreviation. |
| `away_team` | string | Away team abbreviation. |
| `period` | integer | Period number. Overtime starts at 4. |
| `period_type` | string | REG, OT or SO (shootout). |
| `time_in_period` | string | Time elapsed in the period, mm:ss. |
| `team` | string | Team that took the shot (abbreviation). |
| `event` | string | goal, shot-on-goal or missed-shot. |
| `goal` | integer | 1 for a goal, 0 if not. Shootout goals have goal = 1 but do not count in a player's season total: filter period_type = SO. |
| `shooter_id` | integer | Id of the player who took the shot. |
| `shooter` | string | Name of the player who took the shot. |
| `goalie_id` | integer | Id of the goalie in net. Blank when the net was empty. |
| `goalie` | string | Name of the goalie in net. Blank when the net was empty. |
| `strength` | string | Skaters on the ice from the shooting team's side first, for example 5v5 or 5v4. |
| `shot_type` | string | wrist, slap, snap, backhand, tip-in and so on. Blank on 32 rows. |
| `x` | integer | Location in feet from center ice, along the rink. The nets are near x = 89 and x = -89. |
| `y` | integer | Location in feet from center ice, across the rink. |
| `xg` | number | Expected goals from PuckAPI's own model, 0 to 1. Blank for empty-net and shootout attempts (1,865 rows). |
