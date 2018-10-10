# Store

* [BuyItem](#buyitem)

## BuyItem

`GET /api/Store/BuyItem` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| item_id | int | + | Item ID of item to purchase |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| offer_id | int | ID of the trade offer sent |
| item_id | int | ID of the item sent |
| credits_remaining | int | Number of credits remaining after the purchase |

#### Output Example

```json
{
    status: 1,
    response: {
        offer_id: 1234,
        item_id: 1234,
        credits_remaining: 1234
    }
}
```

&nbsp;  

---
