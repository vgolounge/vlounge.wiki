# User

* [GetUser](#getuser)
* [GetBalance](#getbalance)
* [GetTransactions](#gettransactions)
* [GetBets](#getbets)
* [UpdateTradeLink](#updatetradelink)

## GetUser

`GET /api/User/GetUser` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| id | int | - | Defaults to authenticated user |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| user | object | User object |

#### Output Example

```json
{
    status: 1,
    response: {
        user: {
            id: 4350942,
            steam_id: null,
            name: "user",
            avatar: "https://opskins.com/images/opskins-logo-avatar.png",
            credits: 123456,
            inventory_is_private: 0,
            created_at: "2018-08-06 13:18:05",
            first_login_at: "2018-08-06 13:18:05",
            last_login_at: "2018-08-13 10:13:09",
            tradelink: "https://trade.opskins.com/t/1234567/abCDefgh"
        }
    }
}
```

&nbsp;  

---

## GetBalance

`GET /api/User/GetBalance` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| balance | int | Authenticated users current credit balance |

#### Output Example

```json
{
    status: 1,
    response: {
        balance: 1053435
    }
}
```

&nbsp;  

---

## GetTransactions

`GET /api/User/GetTransactions` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| transactions | object | Array of authenticated users transactions |

#### Output Example

```json
{
    status: 1,
    response: {
        transactions: [
            {
                id: 31,
                user_id: 4350942,
                timestamp: "2018-08-13 11:07:38",
                type: 3,
                offer: 152581,
                items: [
                    {
                        id: 4,
                        user_id: 4350942,
                        offer_id: 152581,
                        item_id: 1006423,
                        sku: 145,
                        wear: 0.00009999999747379,
                        pattern_index: 229,
                        name: "PP-Bizon | Cutting Edge (Factory New)",
                        price_at_time: 78
                    }
                ],
                var1: 0,
                var2: 0,
                credits: -78,
            },
            {
                id: 30,
                user_id: 4350942,
                timestamp: "2018-08-13 11:03:42",
                type: 3,
                offer: 152580,
                items: [
                    {
                        id: 3,
                        user_id: 4350942,
                        offer_id: 152580,
                        item_id: 1006404,
                        sku: 108,
                        wear: 0.5136393904686,
                        pattern_index: 29,
                        name: "Tec-9 | Critical (Battle-Scarred)",
                        price_at_time: 561
                    }
                ],
                var1: 0,
                var2: 0,
                credits: -561
            },
            {
                id: 29,
                user_id: 4350942,
                timestamp: "2018-08-13 11:00:27",
                type: 3,
                offer: 152579,
                items: [
                    {
                        id: 2,
                        user_id: 4350942,
                        offer_id: 152579,
                        item_id: 1006415,
                        sku: 145,
                        wear: 0.00009999999747379,
                        pattern_index: 964,
                        name: "PP-Bizon | Cutting Edge (Factory New)",
                        price_at_time: 78
                    }
                ],
                var1: 0,
                var2: 0,
                credits: -78
            }
        ]
    }
}
```

&nbsp;  

---

## GetBets

`GET /api/User/GetBets` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| bets | object | Array of authenticated users bets |

#### Output Example

```json
{
    status: 1,
    response: {
        bets: [
            {
                id: 16,
                match_id: 37281,
                user_id: 4350942,
                amount: 100,
                status: 2,
                created_at: null,
                updated_at: null,
                definition: 36,
                pick: 260
            }
        ]
    }
}
```

&nbsp;  

---

## UpdateTradeLink

`POST /api/User/UpdateTradeLink` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| tradelink | string | + | Trade link URL |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| tradelink | string | Updated trade link URL |

#### Output Example

```json
{
    status: 1,
    response: {
        tradelink: "https://trade.opskins.com/t/1234567/abCDefgh"
    }
}
```

&nbsp;  

---
