# Match Controller

The controller that handles all the data request for matches in the matches table

* [Match Structure](#match-structure)
* [The Games Object](#the-games-object)
* [The Team Object](#the-team-object)
* [UpcomingMatches](#upcomingmatches)
* [PastMatches](#pastmatches)
* [GetMatchDetails](#getmatchdetails)
* [GetBettingData](#getbettingdata)

## Match Structure

This is a common structure that is present in the other calls. It is returned by almost all calls that need match details to be returned.

| Variable Name | Type | Description |
| - | - | - |
| id | int | the match id  |
| begins_at | datetime | the date and time the match begins |
| draw | boolean | can be 1 or 0, 1 if the match was a draw or 0 if not |
| name | string | the name of the match usually contains the 2 teams that are playing eg: `O2 Vs. Navi` |
| number_of_games | int | the number of games in this match usually is a odd number eg 1,3,5,7 |
| status | string | the status of the match can be `Upcoming`, `Match Over`, `Postponed` | 
| winner | int | the team ID of the winning team | 
| games | object | contains the game object for each game that has been played in this match |
| league | object | the league this match belongs to | 
| score | array | this contains the summary score of the match. If the number_of_games in 1 then it will contain the number of roundes each team won. If not then it contains the number of GAMES each team won. It contains 2 elements with 2 attributes in each element. Id is the team id, value is the score. |
| series | object | contains the series this match belongs to. It contains the name, year of the series | 
| team1 | object | this contains the team object for team1 of the match | 
| team2 | object | this contains the team object for team1 of the match |
| tournament | object | contains the attributes about the tournament being played. The main attribute here is name which is a string and the name of the tournament. Tournaments can be things like Qualifiers, Semi-finals, Quarter-finals, Finals, Grand Finals. |

#### Output Example

```json
{
    status: 1,
    response: {
        id: 38006,
        name: "ALTERNATE aTTaX vs. PLINK",
        number_of_games: 3,
        draw: 1,
        status: "Upcoming",
        match_type: null,
        begins_at: "2018-08-27 18:00:00",
        tournament: {
            id: 11332,
            name: "Round of 16",
            country: "Europe",
            slug: ""
        },
        series: {
            name: "GG.BET Summer CIS + EU",
            year: 2018
        },
        league: {
            name: "GG.BET Summer CIS + EU",
            image_url: "/img/static/event/4.png"
        },
        winner: 0,
        score: [
            {
                id: 127,
                value: 0
            },
            {
                id: 6,
                value: 0
            }
        ],
        is_live: 0,
        games: [
            {
                name: null,
                map_name: "TBA",
                team1: {
                    id: 127,
                    name: "ALTERNATE aTTaX",
                    desc: null,
                    image: "/images/team/logo/4501",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                },
                team2: {
                    id: 6,
                    name: "PLINK",
                    desc: null,
                    image: "/team_logo/6",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                },
            },
            {
                name: null,
                map_name: "TBA",
                team1: {
                    id: 127,
                    name: "ALTERNATE aTTaX",
                    desc: null,
                    image: "/images/team/logo/4501",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                },
                team2: {
                    id: 6,
                    name: "PLINK",
                    desc: null,
                    image: "/team_logo/6",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                }
            }
        ],
        team1: {
            id: 127,
            name: "ALTERNATE aTTaX",
            desc: null,
            image: "/images/team/logo/4501",
            score: 0,
            ct_score: 0,
            t_score: 0,
            winner: 0
        },
        team2: {
            id: 6,
            name: "PLINK",
            desc: null,
            image: "/team_logo/6",
            score: 0,
            ct_score: 0,
            t_score: 0,
            winner: 0
        }
    }
}
```

&nbsp;  

---

## The Games Object

| Variable Name | Type | Description |
| - | - | - |
| map_name | string | the name of the map being played | 
| team1 | object | the team object participating in the game | 
| team2 | object | the team object participating in the game | 

#### Output Example

```json
{
    name: null,
    map_name: "TBA",
    team1: {
        id: 127,
        name: "ALTERNATE aTTaX",
        desc: null,
        image: "/images/team/logo/4501",
        score: 0,
        ct_score: 0,
        t_score: 0,
        winner: 0
    },
    team2: {
        id: 6,
        name: "PLINK",
        desc: null,
        image: "/team_logo/6",
        score: 0,
        ct_score: 0,
        t_score: 0,
        winner: 0
    }
}
```

&nbsp;  

---

## The Team Object 

| Variable Name | Type | Description |
| - | - | - |
| id | int | the ID of the team | 
| name | string | the name of the team | 
| score | int | the final score in the game. This is ct wins + t wins |
| winner | int | if this team won this game it will be 1 or else 0 | 
| ct_score | int | the number of rounds the team won playing the CT side | 
| t_score | int | the number of rounds the team won playing the T side | 
| image | string | the logo URL for this team |

#### Output Example

```json
{
    id: 4084,
    name: "WASD",
    desc: null,
    image: "/team_logo/4084",
    score: 0,
    ct_score: 0,
    t_score: 0,
    winner: 0
}
```

&nbsp;  

---

## UpcomingMatches

Get a list of matches that have a start later than now.

`GET /api/Matches/UpcomingMatches`

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| search | string | - | searches this phrase in the matches.name column and returns the result |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| status | integer | returns the status of the response using the StatusCode::XX response if everything is OK it will return ONE or an error code |
| response | array | this will contain an array of matches structure. If no matches are found or error occurs it will be null |

#### Output Example

```json
{
    status: 1,
    response: {
        matches: [
            {
                id: 38001,
                name: "WASD vs. unknown",
                number_of_games: 3,
                draw: 1,
                status: "Upcoming",
                match_type: null,
                begins_at: "2018-08-27 17:00:00",
                tournament: {
                    id: 11331,
                    name: "Swiss round 2 (teams with a 0-1 record)",
                    country: "Europe",
                    slug: ""
                },
                series: {
                    name: "Thunderpick Invitational #3",
                    year: 2018
                },
                league: {
                    name: "Thunderpick Invitational #3",
                    image_url: "/images/galleries/1693-full/1533331626.286.jpeg"
                },
                winner: 0,
                score: [
                    {
                        id: 4084,
                        value: 0,
                    },
                    {
                        id: 4247,
                        value: 0,
                    }
                ],
                is_live: 0,
                games: [
                    {
                        name: null,
                        map_name: "TBA",
                        team1: {
                            id: 4084,
                            name: "WASD",
                            desc: null,
                            image: "/team_logo/4084",
                            score: 0,
                            ct_score: 0,
                            t_score: 0,
                            winner: 0
                        },
                        team2: {
                            id: 4247,
                            name: "unknown",
                            desc: null,
                            image: "/team_logo/4247",
                            score: 0,
                            ct_score: 0,
                            t_score: 0,
                            winner: 0
                        }
                    },
                    {
                        name: null,
                        map_name: "TBA",
                        team1: {
                            id: 4084,
                            name: "WASD",
                            desc: null,
                            image: "/team_logo/4084",
                            score: 0,
                            ct_score: 0,
                            t_score: 0,
                            winner: 0
                        },
                        team2: {
                            id: 4247,
                            name: "unknown",
                            desc: null,
                            image: "/team_logo/4247",
                            score: 0,
                            ct_score: 0,
                            t_score: 0,
                            winner: 0
                        }
                    }
                ],
                team1: {
                    id: 4084,
                    name: "WASD",
                    desc: null,
                    image: "/team_logo/4084",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                },
                team2: {
                    id: 4247,
                    name: "unknown",
                    desc: null,
                    image: "/team_logo/4247",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                }
            }
        ],
        live_matches: [
            {
                id: 38005,
                name: "Tempo Storm vs. Unique",
                number_of_games: 3,
                draw: 1,
                status: "LIVE",
                match_type: null,
                begins_at: "2018-08-27 15:50:00",
                tournament: {
                    id: 11332,
                    name: "Round of 16",
                    country: "Europe",
                    slug: ""
                },
                series: {
                    name: "GG.BET Summer CIS + EU",
                    year: 2018
                },
                league: {
                    name: "GG.BET Summer CIS + EU",
                    image_url: "/img/static/event/4.png"
                },
                winner: 0,
                score: [
                    {
                        id: 4094,
                        value: 0
                    },
                    {
                        id: 3378,
                        value: 0
                    }
                ],
                is_live: 1,
                games: [
                    {
                        name: null,
                        map_name: "TBA",
                        team1: {
                            id: 4094,
                            name: "Tempo Storm",
                            desc: null,
                            image: "/team_logo/4094",
                            score: 0,
                            ct_score: 0,
                            t_score: 0,
                            winner: 0
                        },
                        team2: {
                            id: 3378,
                            name: "Unique",
                            desc: null,
                            image: "/team_logo/3378",
                            score: 0,
                            ct_score: 0,
                            t_score: 0,
                            winner: 0
                        }
                    },
                    {
                        name: null,
                        map_name: "TBA",
                        team1: {
                            id: 4094,
                            name: "Tempo Storm",
                            desc: null,
                            image: "/team_logo/4094",
                            score: 0,
                            ct_score: 0,
                            t_score: 0,
                            winner: 0
                        },
                        team2: {
                            id: 3378,
                            name: "Unique",
                            desc: null,
                            image: "/team_logo/3378",
                            score: 0,
                            ct_score: 0,
                            t_score: 0,
                            winner: 0
                        }
                    }
                ],
                team1: {
                    id: 4094,
                    name: "Tempo Storm",
                    desc: null,
                    image: "/team_logo/4094",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                },
                team2: {
                    id: 3378,
                    name: "Unique",
                    desc: null,
                    image: "/team_logo/3378",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                },
            }
        ],
        dates: [
            "2018 Aug",
            "2018 Sep"
        ]
    }
}
```

&nbsp;  

---

## PastMatches

Get a list of matches that have a start before now. A list of matches in the past. Results are paginated, response is 10 matches in size. 

`GET /api/Matches/PastMatches`

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| search | string | - | searches this phrase in the matches.name column and returns the result |
| page | int | - | the page number of the results to be fetched. 1 page size is 10 elements. so page number 10 will be the 100th element to 110 |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| status | integer | returns the status of the response using the StatusCode::XX response if everything is OK it will return ONE or an error code |
| response | array | this will contain an array of matches structure. If no matches are found or error occurs it will be null |

#### Output Example

```json
{
    status: 1,
    response: {
        matches: [
            {
                id: 38005,
                name: "Tempo Storm vs. Unique",
                number_of_games: 3,
                draw: 1,
                status: "LIVE",
                match_type: null,
                begins_at: "2018-08-27 15:50:00",
                tournament: {
                    id: 11332,
                    name: "Round of 16",
                    country: "Europe",
                    slug: ""
                },
                series: {
                    name: "GG.BET Summer CIS + EU",
                    year: 2018
                },
                league: {
                    name: "GG.BET Summer CIS + EU",
                    image_url: "/img/static/event/4.png"
                },
                winner: 0,
                score: [
                    {
                        id: 4094,
                        value: 0
                    },
                    {
                        id: 3378,
                        value: 0
                    }
                ],
                is_live: 1,
                games: [
                    {
                        name: null,
                        map_name: "TBA",
                        team1: {
                            id: 4094,
                            name: "Tempo Storm",
                            desc: null,
                            image: "/team_logo/4094",
                            score: 0,
                            ct_score: 0,
                            t_score: 0,
                            winner: 0
                        },
                        team2: {
                            id: 3378,
                            name: "Unique",
                            desc: null,
                            image: "/team_logo/3378",
                            score: 0,
                            ct_score: 0,
                            t_score: 0,
                            winner: 0
                        }
                    },
                    {
                        name: null,
                        map_name: "TBA",
                        team1: {
                            id: 4094,
                            name: "Tempo Storm",
                            desc: null,
                            image: "/team_logo/4094",
                            score: 0,
                            ct_score: 0,
                            t_score: 0,
                            winner: 0
                        },
                        team2: {
                            id: 3378,
                            name: "Unique",
                            desc: null,
                            image: "/team_logo/3378",
                            score: 0,
                            ct_score: 0,
                            t_score: 0,
                            winner: 0
                        }
                    }
                ],
                team1: {
                    id: 4094,
                    name: "Tempo Storm",
                    desc: null,
                    image: "/team_logo/4094",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                },
                team2: {
                    id: 3378,
                    name: "Unique",
                    desc: null,
                    image: "/team_logo/3378",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                }
            }
        ],
        dates: [
            "2018 Aug"
        ],
        total_pages: 3786
    }
}
```

&nbsp;  

---

## GetMatchDetails

Details about a particular match. 

`GET /api/Matches/GetMatchDetails`

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| id | int | Yes | the id for which the match is to be fetched |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| status | integer | returns the status of the response using the StatusCode::XX response if everything is OK it will return ONE or an error code |
| response | object | this will either be null or contain a match object |

#### Output Example

```json
{
    status: 1,
    response: {
        id: 38006,
        name: "ALTERNATE aTTaX vs. PLINK",
        number_of_games: 3,
        draw: 1,
        status: "Upcoming",
        match_type: null,
        begins_at: "2018-08-27 18:00:00",
        tournament: {
            id: 11332,
            name: "Round of 16",
            country: "Europe",
            slug: ""
        },
        series: {
            name: "GG.BET Summer CIS + EU",
            year: 2018
        },
        league: {
            name: "GG.BET Summer CIS + EU",
            image_url: "/img/static/event/4.png"
        },
        winner: 0,
        score: [
            {
                id: 127,
                value: 0
            },
            {
                id: 6,
                value: 0
            }
        ],
        is_live: 0,
        games: [
            {
                name: null,
                map_name: "TBA",
                team1: {
                    id: 127,
                    name: "ALTERNATE aTTaX",
                    desc: null,
                    image: "/images/team/logo/4501",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                },
                team2: {
                    id: 6,
                    name: "PLINK",
                    desc: null,
                    image: "/team_logo/6",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                },
            },
            {
                name: null,
                map_name: "TBA",
                team1: {
                    id: 127,
                    name: "ALTERNATE aTTaX",
                    desc: null,
                    image: "/images/team/logo/4501",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                },
                team2: {
                    id: 6,
                    name: "PLINK",
                    desc: null,
                    image: "/team_logo/6",
                    score: 0,
                    ct_score: 0,
                    t_score: 0,
                    winner: 0
                }
            }
        ],
        team1: {
            id: 127,
            name: "ALTERNATE aTTaX",
            desc: null,
            image: "/images/team/logo/4501",
            score: 0,
            ct_score: 0,
            t_score: 0,
            winner: 0
        },
        team2: {
            id: 6,
            name: "PLINK",
            desc: null,
            image: "/team_logo/6",
            score: 0,
            ct_score: 0,
            t_score: 0,
            winner: 0
        },
        streams: [
            {
                url: "https://player.twitch.tv/?channel=uccleague",
                name: "UCC",
                country: "Russia"
            },
            {
                url: "https://player.twitch.tv/?channel=uccleague2",
                name: "UCC 2",
                country: "Other"
            },
            {
                url: "https://player.twitch.tv/?channel=moreirajc",
                name: "Moreira",
                country: "Portugal"
            }
        ],
        h2h: [ ],
        team1_past_matches: [
            {
                id: 26495,
                name: "ALTERNATE aTTaX vs. Titan",
                number_of_games: 1,
                draw: 0,
                status: "Match over",
                match_type: null,
                begins_at: "2014-09-25 13:45:00",
                tournament: {
                    id: 9014,
                    name: "",
                    country: "Sweden",
                    slug: ""
                },
                series: {
                    name: "DreamHack Stockholm CS:GO Invitational 2014",
                    year: 2014
                },
                league: {
                    name: "DreamHack Stockholm CS:GO Invitational 2014",
                    image_url: "/img/static/event/2.png"
                },
                winner: 2509,
                score: [
                    {
                        id: 127,
                        value: 12
                    },
                    {
                        id: 2509,
                        value: 16
                    },
                ],
                is_live: 0,
                games: [
                    {
                        name: null,
                        map_name: "Cache",
                        team1: {
                            id: 127,
                            name: "ALTERNATE aTTaX",
                            desc: null,
                            image: "/images/team/logo/4501",
                            score: 12,
                            ct_score: 5,
                            t_score: 7,
                            winner: 0
                        },
                        team2: {
                            id: 2509,
                            name: "Titan",
                            desc: null,
                            image: "/team_logo/2509",
                            score: 16,
                            ct_score: 6,
                            t_score: 10,
                            winner: 1
                        }
                    }
                ],
                team1: {
                    id: 127,
                    name: "ALTERNATE aTTaX",
                    desc: null,
                    image: "/images/team/logo/4501",
                    score: 12,
                    ct_score: 5,
                    t_score: 7,
                    winner: 0
                },
                team2: {
                    id: 2509,
                    name: "Titan",
                    desc: null,
                    image: "/team_logo/2509",
                    score: 16,
                    ct_score: 6,
                    t_score: 10,
                    winner: 1
                }
            },
            {
                id: 26498,
                name: "NiP vs. ALTERNATE aTTaX",
                number_of_games: 1,
                draw: 0,
                status: "Match over",
                match_type: null,
                begins_at: "2014-09-25 10:55:00",
                tournament: {
                    id: 9014,
                    name: "",
                    country: "Sweden",
                    slug: ""
                },
                series: {
                    name: "DreamHack Stockholm CS:GO Invitational 2014",
                    year: 2014
                },
                league: {
                    name: "DreamHack Stockholm CS:GO Invitational 2014",
                    image_url: "/img/static/event/2.png"
                },
                winner: 2509,
                score: [
                    {
                        id: 93,
                        value: 16
                    },
                    {
                        id: 127,
                        value: 8
                    },
                ],
                is_live: 0,
                games: [
                    {
                        name: null,
                        map_name: "Inferno",
                        team1: {
                            id: 93,
                            name: "NiP",
                            desc: null,
                            image: "/team_logo/93",
                            score: 16,
                            ct_score: 10,
                            t_score: 6,
                            winner: 1
                        },
                        team2: {
                            id: 127,
                            name: "ALTERNATE aTTaX",
                            desc: null,
                            image: "/images/team/logo/4501",
                            score: 8,
                            ct_score: 3,
                            t_score: 5,
                            winner: 0
                        }
                    }
                ],
                team1: {
                    id: 93,
                    name: "NiP",
                    desc: null,
                    image: "/team_logo/93",
                    score: 16,
                    ct_score: 10,
                    t_score: 6,
                    winner: 1
                },
                team2: {
                    id: 127,
                    name: "ALTERNATE aTTaX",
                    desc: null,
                    image: "/images/team/logo/4501",
                    score: 8,
                    ct_score: 3,
                    t_score: 5,
                    winner: 0
                }
            },
            {
                id: 26534,
                name: "ALTERNATE aTTaX vs. myXMG fe",
                number_of_games: 3,
                draw: 0,
                status: "Match deleted",
                match_type: null,
                begins_at: "2014-09-22 19:15:00",
                tournament: {
                    id: 9021,
                    name: "",
                    country: "World",
                    slug: ""
                },
                series: {
                    name: "Hitbox Arena Championship 3",
                    year: 2014
                },
                league: {
                    name: "Hitbox Arena Championship 3",
                    image_url: "/img/static/event/4.png"
                },
                winner: 2509,
                score: [
                    {
                        id: 127,
                        value: 2
                    },
                    {
                        id: 3021,
                        value: 0
                    }
                ],
                is_live: 0,
                games: [
                    {
                        name: null,
                        map_name: "Inferno",
                        team1: {
                            id: 127,
                            name: "ALTERNATE aTTaX",
                            desc: null,
                            image: "/images/team/logo/4501",
                            score: 16,
                            ct_score: 13,
                            t_score: 3,
                            winner: 1
                        },
                        team2: {
                            id: 3021,
                            name: "myXMG fe",
                            desc: null,
                            image: "/images/team/logo/5770",
                            score: 2,
                            ct_score: 0,
                            t_score: 2,
                            winner: 0
                        }
                    },
                    {
                        name: null,
                        map_name: "Mirage",
                        team1: {
                            id: 127,
                            name: "ALTERNATE aTTaX",
                            desc: null,
                            image: "/images/team/logo/4501",
                            score: 16,
                            ct_score: 11,
                            t_score: 5,
                            winner: 1
                        },
                        team2: {
                            id: 3021,
                            name: "myXMG fe",
                            desc: null,
                            image: "/images/team/logo/5770",
                            score: 5,
                            ct_score: 1,
                            t_score: 4,
                            winner: 0
                        }
                    }
                ],
                team1: {
                    id: 127,
                    name: "ALTERNATE aTTaX",
                    desc: null,
                    image: "/images/team/logo/4501",
                    score: 16,
                    ct_score: 11,
                    t_score: 5,
                    winner: 1
                },
                team2: {
                    id: 3021,
                    name: "myXMG fe",
                    desc: null,
                    image: "/images/team/logo/5770",
                    score: 5,
                    ct_score: 1,
                    t_score: 4,
                    winner: 0
                }
            },
            {
                id: 26623,
                name: "fnatic vs. ALTERNATE aTTaX",
                number_of_games: 3,
                draw: 0,
                status: "Match deleted",
                match_type: null,
                begins_at: "2014-09-17 16:00:00",
                tournament: {
                    id: 9021,
                    name: "",
                    country: "World",
                    slug: ""
                },
                series: {
                    name: "Hitbox Arena Championship 3",
                    year: 2014
                },
                league: {
                    name: "Hitbox Arena Championship 3",
                    image_url: "/img/static/event/4.png"
                },
                winner: 2509,
                score: [
                    {
                        id: 145,
                        value: 2
                    },
                    {
                        id: 127,
                        value: 0
                    }
                ],
                is_live: 0,
                games: [
                    {
                        name: null,
                        map_name: "Cache",
                        team1: {
                            id: 145,
                            name: "fnatic",
                            desc: null,
                            image: "/team_logo/145",
                            score: 16,
                            ct_score: 5,
                            t_score: 11,
                            winner: 1
                        },
                        team2: {
                            id: 127,
                            name: "ALTERNATE aTTaX",
                            desc: null,
                            image: "/images/team/logo/4501",
                            score: 7,
                            ct_score: 4,
                            t_score: 3,
                            winner: 0
                        }
                    },
                    {
                        name: null,
                        map_name: "Inferno",
                        team1: {
                            id: 145,
                            name: "fnatic",
                            desc: null,
                            image: "/team_logo/145",
                            score: 16,
                            ct_score: 12,
                            t_score: 4,
                            winner: 1
                        },
                        team2: {
                            id: 127,
                            name: "ALTERNATE aTTaX",
                            desc: null,
                            image: "/images/team/logo/4501",
                            score: 11,
                            ct_score: 8,
                            t_score: 3,
                            winner: 0
                        }
                    }
                ],
                team1: {
                    id: 145,
                    name: "fnatic",
                    desc: null,
                    image: "/team_logo/145",
                    score: 16,
                    ct_score: 12,
                    t_score: 4,
                    winner: 1,
                },
                team2: {
                    id: 127,
                    name: "ALTERNATE aTTaX",
                    desc: null,
                    image: "/images/team/logo/4501",
                    score: 11,
                    ct_score: 8,
                    t_score: 3,
                    winner: 0,
                }
            },
            {
                id: 26671,
                name: "FiMAGi vs. ALTERNATE aTTaX",
                number_of_games: 1,
                draw: 0,
                status: "Match deleted",
                match_type: null,
                begins_at: "2014-09-14 22:10:00",
                tournament: {
                    id: 9046,
                    name: "Grand final. Winners will qualify for DreamHack Stockholm",
                    country: "World",
                    slug: ""
                },
                series: {
                    name: "DreamHack Stockholm 2014 FACEIT qualifier",
                    year: 2014
                },
                league: {
                    name: "DreamHack Stockholm 2014 FACEIT qualifier",
                    image_url: "/img/static/event/4.png"
                },
                winner: 2509,
                score: [
                    {
                        id: 356,
                        value: 7
                    },
                    {
                        id: 127,
                        value: 16
                    }
                ],
                is_live: 0,
                games: [
                    {
                        name: null,
                        map_name: "Cache",
                        team1: {
                            id: 356,
                            name: "FiMAGi",
                            desc: null,
                            image: "/images/team/logo/5793",
                            score: 7,
                            ct_score: 7,
                            t_score: 0,
                            winner: 0
                        },
                        team2: {
                            id: 127,
                            name: "ALTERNATE aTTaX",
                            desc: null,
                            image: "/images/team/logo/4501",
                            score: 16,
                            ct_score: 8,
                            t_score: 8,
                            winner: 1
                        }
                    }
                ],
                team1: {
                    id: 356,
                    name: "FiMAGi",
                    desc: null,
                    image: "/images/team/logo/5793",
                    score: 7,
                    ct_score: 7,
                    t_score: 0,
                    winner: 0
                },
                team2: {
                    id: 127,
                    name: "ALTERNATE aTTaX",
                    desc: null,
                    image: "/images/team/logo/4501",
                    score: 16,
                    ct_score: 8,
                    t_score: 8,
                    winner: 1
                }
            }
        ],
        team2_past_matches: [
            {
                id: 32622,
                name: "FLuffy Gangsters vs. PLINK",
                number_of_games: 3,
                draw: 0,
                status: "Match over",
                match_type: null,
                begins_at: "2018-06-29 15:00:00",
                tournament: {
                    id: 9628,
                    name: "Lower bracket semi-final",
                    country: "CIS",
                    slug: ""
                },
                series: {
                    name: "Stream.me CIS Challenger League",
                    year: 2018
                },
                league: {
                    name: "Stream.me CIS Challenger League",
                    image_url: "/img/static/event/4.png"
                },
                winner: 2509,
                score: [
                    {
                        id: 257,
                        value: 0
                    },
                    {
                        id: 6,
                        value: 2
                    }
                ],
                is_live: 0,
                games: [
                    {
                        name: null,
                        map_name: "Mirage",
                        team1: {
                            id: 257,
                            name: "FLuffy Gangsters",
                            desc: null,
                            image: "/images/team/logo/6668",
                            score: 4,
                            ct_score: 1,
                            t_score: 3,
                            winner: 0
                        },
                        team2: {
                            id: 6,
                            name: "PLINK",
                            desc: null,
                            image: "/team_logo/6",
                            score: 16,
                            ct_score: 12,
                            t_score: 4,
                            winner: 1
                        }
                    },
                    {
                        name: null,
                        map_name: "Inferno",
                        team1: {
                            id: 257,
                            name: "FLuffy Gangsters",
                            desc: null,
                            image: "/images/team/logo/6668",
                            score: 9,
                            ct_score: 4,
                            t_score: 5,
                            winner: 0
                        },
                        team2: {
                            id: 6,
                            name: "PLINK",
                            desc: null,
                            image: "/team_logo/6",
                            score: 16,
                            ct_score: 10,
                            t_score: 6,
                            winner: 1
                        }
                    }
                ],
                team1: {
                    id: 257,
                    name: "FLuffy Gangsters",
                    desc: null,
                    image: "/images/team/logo/6668",
                    score: 9,
                    ct_score: 4,
                    t_score: 5,
                    winner: 0
                },
                team2: {
                    id: 6,
                    name: "PLINK",
                    desc: null,
                    image: "/team_logo/6",
                    score: 16,
                    ct_score: 10,
                    t_score: 6,
                    winner: 1
                }
            },
            {
                id: 32651,
                name: "PLINK vs. Monolith",
                number_of_games: 3,
                draw: 0,
                status: "Match over",
                match_type: null,
                begins_at: "2018-06-28 15:00:00",
                tournament: {
                    id: 9638,
                    name: "Group B",
                    country: "CIS",
                    slug: ""
                },
                series: {
                    name: "QIWI TEAM PLAY Season 1",
                    year: 2018
                },
                league: {
                    name: "QIWI TEAM PLAY Season 1",
                    image_url: "/img/static/event/4.png"
                },
                winner: 2509,
                score: [
                    {
                        id: 6,
                        value: 2,
                    }
                    {
                        id: 3816,
                        value: 0,
                    }
                ],
                is_live: 0,
                games: [
                    {
                        name: null,
                        map_name: "Nuke",
                        team1: {
                            id: 6,
                            name: "PLINK",
                            desc: null,
                            image: "/team_logo/6",
                            score: 16,
                            ct_score: 11,
                            t_score: 5,
                            winner: 1
                        },
                        team2: {
                            id: 3816,
                            name: "Monolith",
                            desc: null,
                            image: "/team_logo/3816",
                            score: 14,
                            ct_score: 10,
                            t_score: 4,
                            winner: 0
                        },
                    },
                    {
                        name: null,
                        map_name: "Mirage",
                        team1: {
                            id: 6,
                            name: "PLINK",
                            desc: null,
                            image: "/team_logo/6",
                            score: 19,
                            ct_score: 11,
                            t_score: 4,
                            winner: 1
                        },
                        team2: {
                            id: 3816,
                            name: "Monolith",
                            desc: null,
                            image: "/team_logo/3816",
                            score: 15,
                            ct_score: 11,
                            t_score: 4,
                            winner: 0
                        }
                    }
                ],
                team1: {
                    id: 6,
                    name: "PLINK",
                    desc: null,
                    image: "/team_logo/6",
                    score: 19,
                    ct_score: 11,
                    t_score: 4,
                    winner: 1
                },
                team2: {
                    id: 3816,
                    name: "Monolith",
                    desc: null,
                    image: "/team_logo/3816",
                    score: 15,
                    ct_score: 11,
                    t_score: 4,
                    winner: 0
                }
            },
            {
                id: 32688,
                name: "k1ck vs. PLINK",
                number_of_games: 3,
                draw: 0,
                status: "Match over",
                match_type: null,
                begins_at: "2018-06-27 15:05:00",
                tournament: {
                    id: 9651,
                    name: "Swiss round 2 (teams with a 1-0 record)",
                    country: "CIS",
                    slug: ""
                },
                series: {
                    name: "Rivalry CIS Invitational",
                    year: 2018
                },
                league: {
                    name: "Rivalry CIS Invitational",
                    image_url: "/img/static/event/4.png"
                },
                winner: 2509,
                score: [
                    {
                        id: 80,
                        value: 2
                    },
                    {
                        id: 6,
                        value: 0
                    }
                ],
                is_live: 0,
                games: [
                    {
                        name: null,
                        map_name: "Mirage",
                        team1: {
                            id: 80,
                            name: "k1ck",
                            desc: null,
                            image: "/team_logo/80",
                            score: 19,
                            ct_score: 9,
                            t_score: 6,
                            winner: 1
                        },
                        team2: {
                            id: 6,
                            name: "PLINK",
                            desc: null,
                            image: "/team_logo/6",
                            score: 17,
                            ct_score: 9,
                            t_score: 6,
                            winner: 0
                        }
                    },
                    {
                        name: null,
                        map_name: "Inferno",
                        team1: {
                            id: 80,
                            name: "k1ck",
                            desc: null,
                            image: "/team_logo/80",
                            score: 16,
                            ct_score: 4,
                            t_score: 12,
                            winner: 1
                        },
                        team2: {
                            id: 6,
                            name: "PLINK",
                            desc: null,
                            image: "/team_logo/6",
                            score: 11,
                            ct_score: 3,
                            t_score: 8,
                            winner: 0
                        }
                    }
                ],
                team1: {
                    id: 80,
                    name: "k1ck",
                    desc: null,
                    image: "/team_logo/80",
                    score: 16,
                    ct_score: 4,
                    t_score: 12,
                    winner: 1
                },
                team2: {
                    id: 6,
                    name: "PLINK",
                    desc: null,
                    image: "/team_logo/6",
                    score: 11,
                    ct_score: 3,
                    t_score: 8,
                    winner: 0
                }
            },
            {
                id: 32916,
                name: "PLINK vs. k1ck",
                number_of_games: 3,
                draw: 0,
                status: "Match over",
                match_type: null,
                begins_at: "2018-06-21 15:00:00",
                tournament: {
                    id: 9738,
                    name: "Upper bracket semi-final",
                    country: "CIS",
                    slug: ""
                },
                series: {
                    name: "Stream.me CIS Challenger League",
                    year: 2018
                },
                league: {
                    name: "Stream.me CIS Challenger League",
                    image_url: "/img/static/event/4.png"
                },
                winner: 2509,
                score: [
                    {
                        id: 6,
                        value: 0
                    },
                    {
                        id: 80,
                        value: 2
                    }
                ],
                is_live: 0,
                games: [
                    {
                        name: null,
                        map_name: "Dust2",
                        team1: {
                            id: 6,
                            name: "PLINK",
                            desc: null,
                            image: "/team_logo/6",
                            score: 2,
                            ct_score: 2,
                            t_score: 0,
                            winner: 0
                        },
                        team2: {
                            id: 80,
                            name: "k1ck",
                            desc: null,
                            image: "/team_logo/80",
                            score: 16,
                            ct_score: 3,
                            t_score: 13,
                            winner: 1
                        }
                    },
                    {
                        name: null,
                        map_name: "Overpass",
                        team1: {
                            id: 6,
                            name: "PLINK",
                            desc: null,
                            image: "/team_logo/6",
                            score: 13,
                            ct_score: 3,
                            t_score: 10,
                            winner: 0
                        },
                        team2: {
                            id: 80,
                            name: "k1ck",
                            desc: null,
                            image: "/team_logo/80",
                            score: 16,
                            ct_score: 5,
                            t_score: 11,
                            winner: 1
                        }
                    }
                ],
                team1: {
                    id: 6,
                    name: "PLINK",
                    desc: null,
                    image: "/team_logo/6",
                    score: 13,
                    ct_score: 3,
                    t_score: 10,
                    winner: 0
                },
                team2: {
                    id: 80,
                    name: "k1ck",
                    desc: null,
                    image: "/team_logo/80",
                    score: 16,
                    ct_score: 5,
                    t_score: 11,
                    winner: 1
                }
            },
            {
                id: 33110,
                name: "PLINK vs. DreamEaters",
                number_of_games: 3,
                draw: 0,
                status: "Match over",
                match_type: null,
                begins_at: "2018-06-15 16:10:00",
                tournament: {
                    id: 9638,
                    name: "Group B",
                    country: "CIS",
                    slug: ""
                },
                series: {
                    name: "QIWI TEAM PLAY Season 1",
                    year: 2018
                },
                league: {
                    name: "QIWI TEAM PLAY Season 1",
                    image_url: "/img/static/event/4.png"
                },
                winner: 2509,
                score: [
                    {
                        id: 6,
                        value: 2
                    },
                    {
                        id: 115,
                        value: 0
                    }
                ],
                is_live: 0,
                games: [
                    {
                        name: null,
                        map_name: "Mirage",
                        team1: {
                            id: 6,
                            name: "PLINK",
                            desc: null,
                            image: "/team_logo/6",
                            score: 16,
                            ct_score: 9,
                            t_score: 7,
                            winner: 1
                        },
                        team2: {
                            id: 115,
                            name: "DreamEaters",
                            desc: null,
                            image: "/team_logo/115",
                            score: 12,
                            ct_score: 6,
                            t_score: 6,
                            winner: 0
                        }
                    },
                    {
                        name: null,
                        map_name: "Overpass",
                        team1: {
                            id: 6,
                            name: "PLINK",
                            desc: null,
                            image: "/team_logo/6",
                            score: 16,
                            ct_score: 7,
                            t_score: 9,
                            winner: 1
                        },
                        team2: {
                            id: 115,
                            name: "DreamEaters",
                            desc: null,
                            image: "/team_logo/115",
                            score: 9,
                            ct_score: 6,
                            t_score: 3,
                            winner: 0
                        }
                    }
                ],
                team1: {
                    id: 6,
                    name: "PLINK",
                    desc: null,
                    image: "/team_logo/6",
                    score: 16,
                    ct_score: 7,
                    t_score: 9,
                    winner: 1
                },
                team2: {
                    id: 115,
                    name: "DreamEaters",
                    desc: null,
                    image: "/team_logo/115",
                    score: 9,
                    ct_score: 6,
                    t_score: 3,
                    winner: 0
                }
            }
        ]
    }
}
```

&nbsp;  

---

## GetBettingData

Response with details about a betting data, like odds, user pick

`GET /api/Matches/GetBettingData`

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| match_id | int | Yes | the id for which the match is to be fetched |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| status | integer | returns the status of the response using the StatusCode::XX response if everything is OK it will return ONE or an error code |
| response | object | this will either be null or contain a object |
| - definitions | object | Array of bet definitions  | 

#### Output Example

```json
{
    status: 1,
    response: {
        definitions: [
            {
                id: 506,
                match_id: 38006,
                type: 1,
                desc: "Who will win?",
                opens_at: "2018-08-20 18:00:00",
                closes_at: "2018-08-27 18:00:00",
                status: 1,
                order: 0,
                user_bet: [ ],
                user_bets_count: 0,
                user_bets_credits: 0,
                odds: [ ],
                is_active: true,
                bets_count: 0,
                bets_credits: 0,
                bets: [ ],
                options: {
                    6: {
                        pick: 6,
                        desc: "PLINK",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    127: {
                        pick: 127,
                        desc: "ALTERNATE aTTaX",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    }
                }
            },
            {
                id: 507,
                match_id: 38006,
                type: 2,
                desc: "Who will win map 1?",
                opens_at: "2018-08-20 18:00:00",
                closes_at: "2018-08-27 18:00:00",
                status: 1,
                order: 1,
                user_bet: [ ],
                user_bets_count: 0,
                user_bets_credits: 0,
                odds: [ ],
                is_active: true,
                bets_count: 0,
                bets_credits: 0,
                bets: [ ],
                options: {
                    6: {
                        pick: 6,
                        desc: "PLINK",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    127: {
                        pick: 127,
                        desc: "ALTERNATE aTTaX",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    }
                }
            },
            {
                id: 509,
                match_id: 38006,
                type: 3,
                desc: "When will the bomb be planted for the first time on Map 1?",
                opens_at: "2018-08-20 18:00:00",
                closes_at: "2018-08-27 18:00:00",
                status: 1,
                order: 1,
                user_bet: [ ],
                user_bets_count: 0,
                user_bets_credits: 0,
                odds: [ ],
                is_active: true,
                bets_count: 0,
                bets_credits: 0,
                bets: [ ],
                options: {
                    1: {
                        pick: 1,
                        desc: "In the 1st round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    2: {
                        pick: 2,
                        desc: "In the 2nd round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    3: {
                        pick: 3,
                        desc: "In the 3rd round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    4: {
                        pick: 4,
                        desc: "In the 4th round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    5: {
                        pick: 5,
                        desc: "In any of the following rounds.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    }
                }
            },
            {
                id: 511,
                match_id: 38006,
                type: 5,
                desc: "When will the first AWP frag happen on Map 1?",
                opens_at: "2018-08-20 18:00:00",
                closes_at: "2018-08-27 18:00:00",
                status: 1,
                order: 1,
                user_bet: [ ],
                user_bets_count: 0,
                user_bets_credits: 0,
                odds: [ ],
                is_active: true,
                bets_count: 0,
                bets_credits: 0,
                bets: [ ],
                options: {
                    3: {
                        pick: 3,
                        desc: "In the 3rd round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    4: {
                        pick: 4,
                        desc: "In the 4th round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    5: {
                        pick: 5,
                        desc: "In the 5th round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    6: {
                        pick: 6,
                        desc: "In any other round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    }
                }
            },
            {
                id: 512,
                match_id: 38006,
                type: 5,
                desc: "When will the first AWP frag happen on Map 2?",
                opens_at: "2018-08-20 18:00:00",
                closes_at: "2018-08-27 18:00:00",
                status: 1,
                order: 2,
                user_bet: [ ],
                user_bets_count: 0,
                user_bets_credits: 0,
                odds: [ ],
                is_active: true,
                bets_count: 0,
                bets_credits: 0,
                bets: [ ],
                options: {
                    3: {
                        pick: 3,
                        desc: "In the 3rd round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    4: {
                        pick: 4,
                        desc: "In the 4th round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    5: {
                        pick: 5,
                        desc: "In the 5th round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    6: {
                        pick: 6,
                        desc: "In any other round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    }
                }
            },
            {
                id: 508,
                match_id: 38006,
                type: 2,
                desc: "Who will win map 2?",
                opens_at: "2018-08-20 18:00:00",
                closes_at: "2018-08-27 18:00:00",
                status: 1,
                order: 2,
                user_bet: [ ],
                user_bets_count: 0,
                user_bets_credits: 0,
                odds: [ ],
                is_active: true,
                bets_count: 0,
                bets_credits: 0,
                bets: [ ],
                options: {
                    6: {
                        pick: 6,
                        desc: "PLINK",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    127: {
                        pick: 127,
                        desc: "ALTERNATE aTTaX",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    }
                }
            },
            {
                id: 510,
                match_id: 38006,
                type: 3,
                desc: "When will the bomb be planted for the first time on Map 2?",
                opens_at: "2018-08-20 18:00:00",
                closes_at: "2018-08-27 18:00:00",
                status: 1,
                order: 2,
                user_bet: [ ],
                user_bets_count: 0,
                user_bets_credits: 0,
                odds: [ ],
                is_active: true,
                bets_count: 0,
                bets_credits: 0,
                bets: [ ],
                options: {
                    1: {
                        pick: 1,
                        desc: "In the 1st round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    2: {
                        pick: 2,
                        desc: "In the 2nd round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    3: {
                        pick: 3,
                        desc: "In the 3rd round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    4: {
                        pick: 4,
                        desc: "In the 4th round.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    5: {
                        pick: 5,
                        desc: "In any of the following rounds.",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    }
                }
            },
            {
                id: 513,
                match_id: 38006,
                type: 4,
                desc: "Total Maps played",
                opens_at: "2018-08-20 18:00:00",
                closes_at: "2018-08-27 18:00:00",
                status: 1,
                order: 4,
                user_bet: [ ],
                user_bets_count: 0,
                user_bets_credits: 0,
                odds: [ ],
                is_active: true,
                bets_count: 0,
                bets_credits: 0,
                bets: [ ],
                options: {
                    2: {
                        pick: 2,
                        desc: "2",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    3: {
                        pick: 3,
                        desc: "3",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    }
                }
            },
            {
                id: 514,
                match_id: 38006,
                type: 6,
                desc: "Who will be first to get a kill?",
                opens_at: "2018-08-20 18:00:00",
                closes_at: "2018-08-27 18:00:00",
                status: 1,
                order: 4,
                user_bet: [ ],
                user_bets_count: 0,
                user_bets_credits: 0,
                odds: [ ],
                is_active: true,
                bets_count: 0,
                bets_credits: 0,
                bets: [ ],
                options: {
                    26: {
                        pick: 26,
                        desc: "Aleksey \"1uke\" Zimin",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    27: {
                        pick: 27,
                        desc: "Roman \"rommi\" Golubev",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    473: {
                        pick: 473,
                        desc: "Florian \"syrsoN\" Rische",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    474: {
                        pick: 474,
                        desc: "Nicolai \"HUNDEN\" Petersen",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    475: {
                        pick: 475,
                        desc: "Stefan \"stfN\" Seier",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    476: {
                        pick: 476,
                        desc: "Mads \"Console\" Skovby",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    477: {
                        pick: 477,
                        desc: "Nils \"k1to\" Gruhne",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    11631: {
                        pick: 11631,
                        desc: "Mikhail \"moonsh1n3\" Popkov",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    11632: {
                        pick: 11632,
                        desc: "Artur \"DarkS1DE\" Kravchenko",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    11633: {
                        pick: 11633,
                        desc: "Danila \"redhide\" Demidov",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    }
                }
            },
            {
                id: 515,
                match_id: 38006,
                type: 7,
                desc: "Who will be first to die?",
                opens_at: "2018-08-20 18:00:00",
                closes_at: "2018-08-27 18:00:00",
                status: 1,
                order: 4,
                user_bet: [ ],
                user_bets_count: 0,
                user_bets_credits: 0,
                odds: [ ],
                is_active: true,
                bets_count: 0,
                bets_credits: 0,
                bets: [ ],
                options: {
                    26: {
                        pick: 26,
                        desc: "Aleksey \"1uke\" Zimin",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    27: {
                        pick: 27,
                        desc: "Roman \"rommi\" Golubev",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    473: {
                        pick: 473,
                        desc: "Florian \"syrsoN\" Rische",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    474: {
                        pick: 474,
                        desc: "Nicolai \"HUNDEN\" Petersen",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    475: {
                        pick: 475,
                        desc: "Stefan \"stfN\" Seier",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    476: {
                        pick: 476,
                        desc: "Mads \"Console\" Skovby",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    477: {
                        pick: 477,
                        desc: "Nils \"k1to\" Gruhne",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    11631: {
                        pick: 11631,
                        desc: "Mikhail \"moonsh1n3\" Popkov",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    11632: {
                        pick: 11632,
                        desc: "Artur \"DarkS1DE\" Kravchenko",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    },
                    11633: {
                        pick: 11633,
                        desc: "Danila \"redhide\" Demidov",
                        user_bets: [ ],
                        user_bets_count: 0,
                        user_bets_credits: 0,
                        bets_count: 0,
                        bets_credits: 0
                    }
                }
            }
        ]
    }
}
```

&nbsp;  

---
