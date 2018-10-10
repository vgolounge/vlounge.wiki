# Bet

* [GetBet](#getbet)
* [PlaceBet](#placebet)
* [CancelBet](#cancelbet)
* [EditBet](#editbet)

## GetBet

`GET /api/Bet/GetBet` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| id | int | + | Bet ID |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| bet | object | Bet object |

#### Output Example

```json
{
    status: 1,
    response: {
        bet: {
            id: 41,
            match_id: 37625,
            user_id: 4350942,
            amount: 1000,
            status: 1,
            created_at: null,
            updated_at: null,
            definition: 155,
            pick: 62
        }
    }
}
```

&nbsp;  

---

## PlaceBet

`POST /api/Bet/PlaceBet` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| match_id | int | + | Match ID |
| amount | int | + | Amount of credits to bet |
| type | int | + | Bet type |
| pick | int | - | Bet pick (e.g. team ID) |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| bet | object | Bet object |

#### Output Example

```json
{
    status: 1,
    response: {
        bet: {
            id: 41,
            match_id: 37625,
            user_id: 4350942,
            amount: 1000,
            status: 1,
            created_at: null,
            updated_at: null,
            definition: 155,
            pick: 62
        },
        credits: 1234
    }
}
```

&nbsp;  

---

## CancelBet

`POST /api/Bet/CancelBet` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| match_id | int | + | Bet ID |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| bet | object | Bet object |

#### Output Example

```json
{
    status: 1,
    response: {
        bet: {
            id: 41,
            match_id: 37625,
            user_id: 4350942,
            amount: 1000,
            status: 3,
            created_at: null,
            updated_at: null,
            definition: 155,
            pick: 62
        },
        credits: 1234
    }
}
```

&nbsp;  

---

## EditBet

`POST /api/Bet/EditBet` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| bet_id| int | + | Bet ID |
| amount | int | - | Amount of credits to bet |
| type | int | - | Bet type |
| pick | int | - | Bet pick (e.g. team ID) |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| bet | object | Bet object |

#### Output Example

```json
{
    status: 1,
    response: {
        bet: {
            id: 41,
            match_id: 37625,
            user_id: 4350942,
            amount: 1000,
            status: 1,
            created_at: null,
            updated_at: null,
            definition: 155,
            pick: 62
        }
    }
}
```

&nbsp;  

---
