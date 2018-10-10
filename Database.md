# Database

* [item_index](#item_index)
* [leagues](#leagues)
* [series](#series)
* [series_games](#series_games)
* [tournaments](#tournaments)
* [matches](#matches)
* [csgo_match_odds](#csgo_match_odds)
* [games](#games)
* [games_opponents](#games_opponents)
* [teams](#teams)
* [players](#players)
* [players_teams_history](#players_teams_history)
* [csgo_game](#csgo_game)
* [csgo_player_game ](#csgo_player_game )
* [wear_index](#wear_index)
* [type_index](#type_index)
* [rarity_index](#rarity_index)
* [category_index](#category_index)
* [users](#users)
* [settings](#settings)
* [bets](#bets)
* [bet_definition](#bet_definition)
* [bet_definition_opts](#bet_definition_opts)
* [bet_templates](#bet_templates)
* [trade_offer_log](#trade_offer_log)
* [trade_deposit](#trade_deposit)
* [trade_withdraw](#trade_withdraw)
* [trade_withdraw_reserve](#trade_withdraw_reserve)
* [transaction_log](#transaction_log)
* [store_purchase](#store_purchase)

## item_index
Index of all items from opskins VGO api. Api url used for the list is https://api-trade.opskins.com/IItem/GetItems/v1/?key=

|Column Name | Type | Description|
|------------|------|------------|
| Id | int AUTO INCREMENT | id of database generated item |
| name | string | same as hashname for now |
| hashname | string | the complete hashname of the vgo item eg: `AK-47 Overdrive (Factory New)` |
| app_id| int | FK for videogame_index table |
| category_id| int | FK category_index page should result in something like : `Covert Rifle` |
| wear_id | int | fk for wear_index should result in something like `Factory New`, `Minimal Wear` |
| rarity_id | int | fk for rarity_index should result something like `Covert` | 
| type_id | int | fk for type_index should result something like `Knife`,`Key` |
| image_300 | string | the URL for 300x300px image for the item |
| image_600 | string | the URL for the 600x600px image for the item |
| market_url| string | will point to the market url of the item, will mostly point to VGO market page |
| color | string | the html color of the item `#eb4b4b` |
| suggested_price | double | the value of the item picked from market updated every 15 mins right now |

&nbsp;  

---

## leagues
A list of esport leagues. parsed from hltv.org

|Column Name | Type | Description|
|------------|------|------------|
| Id | int AUTO INCREMENT | id of database generated item |
| url | string | the official website for this particular website eg: `https://www.eslgaming.com/` |
| name | string | the name of the league eg : `ESL Gaming` |
| slug | string | the slug name of the website eg: `esl-gaming` | 
| created_at | datetime | created date time |
| modified_at | datetime | modified date time |
| image_url | string | Can be local URL or remote URL if hotlinking is allowed |
| live_supported | tinyint | means the league will give us a live feed or not |

&nbsp;  

---

## series
the series for a particular league eg : `ESL 2017` `ESL 2018`

|Column Name | Type | Description|
|------------|------|------------|
| Id | int AUTO INCREMENT | id of database generated item |
| name | string | name of the series eg : `ESL 2018` |
| slug | string | the url slug of the eg : `esl-2018` |
| winner_type | string | can be either `player` or `team` |
| winner_id | int | the id of the winner team or player | 
| begins_at | datetime | the datetime this tournament will start, if only date is provided keep time as 00:00:00 | 
| desc | text | the description of the series where is it being held |
| prize_pool | double | the total price pool of the series eg `24000` |
| league_id | int | FK leagues -> id cloumn | 
| year | int | what year is it being held in `2017`, `2018` | 
| end_at | datetime | the datetime when the series will end |

&nbsp;  

---

## series_games
the video games that are in this particular series

|Column Name | Type | Description|
|------------|------|------------|
| series_id | int | FK to series table |
| videogame_id | int | FK to videogame index table |

&nbsp;  

---

## tournaments
the tournament in a series eg `playoffs asia`, `qualifiers`

|Column Name | Type | Description|
|------------|------|------------|
| Id | int AUTO INCREMENT | id of database generated item |
| name | string | the name of tournament in this specific series |
| slug | string | the slug of the tournament | 
| winner_type | string | can be `player` or `team` | 
| winner_id | int | can be the id for the player or team depends on the winner_type |
| begins_at | datetime | the datetime when it will start |
| ends_at | datetime | the datetime when the tournament will stop |
| series_id | int | FK for series->id |
| league_id | int | FK for leagues->id |
| country | string | the country where this tournament is being help use `US`, `UK`, `CN` |

&nbsp;  

---

## matches
the matches that are played in this particular tournament. Matches are a collection of games, eg a best of 3 will MATCH will have 3 games under it

|Column Name | Type | Description|
|------------|------|------------|
| Id | int AUTO INCREMENT | id of database generated item |
| name | string | the name of match eg : `EHOME vs Navi` |
| begins_at | datetime | the datetime when the match starts | 
| number_of_games | int | how many games will be played in this match BO1 = 1 BO3 = 3 BO5 = 5 matches |
| draw | boolean | is this match a draw? |
| status | string | status of the match can be `PENDING`, `STARTED` , `MATCH_OVER`, `CANCELLED` |
| modified_at | datetime | datetime modified at |
| tournament_id | int | FK for tournament -> id | 
| series_id | int | FK for series ->id | 
| match_type | string | BO1 BO3 BO5 BO7 Best of X | 
| videogame_id | int | FK for videogames_index |
| stub | string | the stub of the match will be hltv match_id |

&nbsp;  

---

## csgo_match_odds
|Column Name | Type | Description|
|------------|------|------------|
| match_id | int PK | FK to matches- id table|
| source | string PK | this is the class that hltv assigns to each bet odd provider eg: `geoprovider_egb`, `geoprovider_betway` |
| team_1_id | int | FK to teams-> id  table for team 1 |
| team_2_id | int | FK to teams -> id table for team 2 |
| team1_odd | double | the odd the team 1 will win |
| team2_odd | double | the odd the team 2 will win the match |

&nbsp;  

---

## games
The games for a particular match. Difference between matches and games is that a match can have multiple games, so a match is BO3 can have 3 games or 2 games

|Column Name | Type | Description|
|------------|------|------------|
| Id | int AUTO INCREMENT | id of database generated item |
| position | int | position of the match 0, 1, 2 or 3 use this to order the games |
| length | int | the length of the matches in seconds | 
| begin_at | datetime | the datetime when the game starts |
| end_at | datetime | the datetime when the game ends | 
| match_id | int | FK for matches -> id | 
| finished | boolean | is the match complete or not ? |
| winner_id | int | the id of the winner team or player | 
| winner_type | string | the winner type `team` or `player` |
| map_name | string | the name of the map that is being played |
| videogame_id | int | FK for videogame_index | 
| draw | boolean | is this game a draw? |

&nbsp;  

---

## games_opponents
the opponents who are playing in this game, this will be the player index or team index

|Column Name | Type | Description|
|------------|------|------------|
| game_id | int | FK to game_index table |
| type_id | int | the type of entity being represented |
| type | string | can be `team` or `player` |
| teamid | int | FK to teams -> id table |

&nbsp;  

---

## teams
the teams index of all participating teams

|Column Name | Type | Description|
|------------|------|------------|
| id | int AUTO INCREMENT | database id generated for each |
| name | string | the name of the team |
| desc | text | any bio or description or history of this team | 
| abvr | string | the short name of the team |
| added_at | datetime | the date and time the team was created |
| image_url | string | the url for the logo can be local url |
| videogame_id | int | FK to videogame_index table | 

&nbsp;  

---

## players
the players table will be the index of the players that are associated with teams

|Column Name | Type | Description|
|------------|------|------------|
| id | int AUTO INCREMENT | database id generated for each player|
| url | string | the url of the player can be official or hltv.org |
| name | string | the screen name |
| first_name | string | the first name of the player |
| last_name | string | the last name of the player |
| slug | string | this will be the hltv.org id |
| bio | text | the bio of the player can be empty right now | 
| role | string | the role of the player in the team only for some games |
| hometown | string | the home town of the person |
| image_url | string | the url of photo for the player |
| current_team | int | fk to teams for id |
| current_videogame | int | fk to videogame_index id column | 

&nbsp;  

---

## players_teams_history 
the players history on teams

|Column Name | Type | Description|
|------------|------|------------|
| player_id | int | FK for players id column |
| team_id | int | FK for teams id column | 
| joined_on | date | date the player joined the table | 
| left_on | date | date the player left the table |

&nbsp;  

---

## csgo_game
CSGO game is a table, that will only collect csgo game specific

|Column Name | Type | Description|
|------------|------|------------|
| Id | int AUTO INCREMENT | id of database generated item |
| game_id | int | FK to games table |
| match_id | int | FK to matches table | 
| team_1_id | int | FK to first team record |
| team_2_id | int | FK to second team record | 
| team_1_ct_score | int | counter terrorist team 1 score |
| team_2_ct_score | int | counter terrorist team 2 score |
| team_1_t_score | int | terrorist team 1 score |
| team_2_t_score | int | terrorist team 2 score |

&nbsp;  

---

## csgo_player_game 
a table that collects CSGO stats for players in a particular game for each player

|Column Name | Type | Description|
|------------|------|------------|
| csgo_game_id | int | FK To csgo_game table |
| player_id | int | FK to players table |
| kills | int | kills for the player | 
| assists | int | assist kills | 
| flash_assists | int | flash assists | 
| deaths | int | deaths for this player |
| kast | double | percentage of rounds in which the player either had a kill, assist, survived or was traded |
| kd_diff | double | difference between kills and deaths |
| adr | double | Average Damage per Round | 
| fk_diff | int | first kill difference | 
| rating | double | rating of the player rating from 0 to 2.0 | 
| team_id | int | FK to teams |

&nbsp;  

---

## wear_index
the wear table contains the wear of VGO items

|Column Name | Type | Description|
|------------|------|------------|
| Id | int AUTO INCREMENT | id of database generated item |
| name | string | the name of the wear eg : `Factory New`, `Minimal Wear` |
| min | double | the minimal float |
| max | double | the maximum float |

&nbsp;  

---

## type_index
the type of vgo item

|Column Name | Type | Description|
|------------|------|------------|
| Id | int AUTO INCREMENT | id of database generated item |
| name | string | the name of the type of vgo item eg : `Rifle` |

&nbsp;  

---

## rarity_index
the rarity of the vgo item 

|Column Name | Type | Description|
|------------|------|------------|
| Id | int AUTO INCREMENT | id of database generated item |
| name | string | the name of the rarity of vgo item eg : `Classified`,`Covert` |

&nbsp;  

---

## category_index
the category of items for VGO items

|Column Name | Type | Description|
|------------|------|------------|
| Id | int AUTO INCREMENT | id of database generated item |
| name | string | the name of the category eg : `Covert Rifle`,`Classified Rifle` |

&nbsp;  

---

## users
Users

|Column Name | Type | Description|
|------------|------|------------|
| id | int PRIMARY | OPSkins.com user ID |
| steam_id | string NULLABLE | |
| name | string |  |
| avatar | string |  |
| tradelink | string | Wax ExpressTrade url |
| credits | int |  |
| twofactor_enabled | int |  |
| inventory_is_private | int |  |
| token | string | OAuth refresh token |
| ip_address | string | Last login IP |
| created_at | timestamp |  |
| first_login_at | timestamp |  |
| last_login_at | timestamp |  |
| is_admin | boolean | Allow access to [Admin dashboard](admin-dashboard) |

&nbsp;  

---
## settings
Site wide settings are stored in this table.

|Column Name | Type | Description|
|------------|------|------------|
| key| string PRIMARY | this is the settings name or KEY |
| value | string | this is the value for the setting KEY specified above |
| type | string | (boolean, number, text, textarea) Affects how input will displayed in [Admin dashboard](admin-dashboard) |
| updated_at| timestamp |  |

&nbsp;  

---

## bets
Bets placed by the user. All the bets placed by users on the site will be stored here. 

|Column Name | Type | Description|
|------------|------|------------|
| id | int AUTO INCREMENT |  |
| definition | int | Definition of bet type |
| match_id | int | ID of match the bet was placed against |
| user_id | int | ID of user who placed bet |
| pick | int | ID of the pick wagered against |
| amount | int | Amount of credits wagered |
| status | tinyint | Status of the bet |
| created_at | timestamp |  
| updated_at | timestamp |  

&nbsp;  

---

## bet_definition
These are bets that are created for each match using a bet_template. 

|Column Name | Type | Description|
|------------|------|------------|
| id | int AUTO INCREMENT |  |
| match_id | int | ID of match the definition belongs to |
| type | int | Type of bet |
| opens_at | timestamp | When the bet is allowed to be placed from |
| closes_at | timestamp | When the bet is allowed to be placed until |
| status | tinyint | Status of the bet definition |

&nbsp;  

---

## bet_definition_opts
The options that are available for each bet for a particular match

|Column Name | Type | Description|
|------------|------|------------|
| id | int AUTO INCREMENT |  |
| def_id | int | ID of bet definition belongs to |
| pick | int | ID of the pick wagered against |
| desc | string | Pick description |

&nbsp;  

---

## bet_templates
Templates for creating Bet definitions for each match. This template is used for each match and the bets are created. Eg : make 3 bets for each csgo match, 1 for who wins the over all round, one for first kill, 1 for who will win the first run

|Column Name | Type | Description|
|------------|------|------------|
| id | int AUTO INCREMENT |  |
| videogame_id | int | ID of video game belongs to |
| type | int | ID of bet definition type |
| permap | boolean |  |
| minmaps | boolean |  |
| opens_before | string | Example: `7d` - Start accepting bets 7 days before match begins (**d** - day, **h** - hour, **w** -week)  |
| created_at | timestamp |  |
| updated_at| timestamp |  |

&nbsp;  

---

## trade_offer_log
Log of all trade offers sent

|Column Name | Type | Description|
|------------|------|------------|
| id | int | ID of the trade offer |
| uid | int | ID of user this offer was sent to |
| items_deposit | text | CSV list of items being deposited |
| items_withdraw | text | CSV list of items being withdrawn |
| time_created | int | UNIX timestamp of when the offer was created |
| time_expires | int | UNIX timestamp of when the offer expires |
| status | int | Status of the offer |

&nbsp;  

---

## trade_deposit
All items that have been deposited

|Column Name | Type | Description|
|------------|------|------------|
| id | int AUTO INCREMENT |  |
| user_id | int | ID of user who deposited this item |
| offer_id | int | ID of the offer this item was deposited in |
| item_id | int | ID of the item deposited |
| sku | int |  |
| wear | double |  |
| pattern_index | int |  |
| name | string | Item name |
| price_at_time | double | Price of the item at time of deposit |

&nbsp;  

---

## trade_withdraw
All items that have been withdrawn

| Column Name | Type | Description|
|------------|------|------------|
| id | int AUTO INCREMENT |  |
| user_id | int | ID of user who withdrew this item |
| offer_id | int | ID of the offer this item was withdrawn in |
| item_id | int | ID of the item withdrawn |
| sku | int |  |
| wear | double |  |
| pattern_index | int |  |
| name | string | Item name |
| price_at_time | double | Price of the item at time of withdraw |

&nbsp;  

---

## trade_withdraw_reserve
Items which are reserved for withdraw

| Column Name | Type | Description|
|------------|------|------------|
| id | int | ID of the item reserved |
| user_id | int | ID of user this item is reserved for |

&nbsp;  

---

## transaction_log
Log of transactions made by a user

| Column Name | Type | Description|
|------------|------|------------|
| id | int AUTO INCREMENT |  |
| user_id | int | ID of user |
| timestamp | timestamp | timestamp of transaction |
| type | int | type of transaction |
| offer | int | Trade offer ID if applicable |
| items | string | CSV list of items |
| var1 | int | integer variable used for certain types |
| var2 | int | integer variable used for certain types |
| credits | int | credits adjustment applied |

&nbsp;  

---

## store_purchase
Log of store purchases made

| Column Name | Type | Description|
|------------|------|------------|
| id | int AUTO INCREMENT |  |
| user_id | int | ID of user who purchased this item |
| offer_id | int | ID of the offer this item was sent in |
| item_id | int | ID of the item purchased |
| sku | int |  |
| wear | double |  |
| pattern_index | int |  |
| name | string | Item name |
| price_at_time | double | Price of the item at time of purchase |

&nbsp;  

---