# Trade

* [GetUserPending](#getuserpending)
* [GetUserItems](#getuseritems)
* [GetSiteItems](#getsiteitems)
* [ItemDeposit](#itemdeposit)
* [ItemWithdraw](#itemwithdraw)

## GetUserPending

`GET /api/Trade/GetUserPending` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| appid | int | - | Defaults to VGO appid (1) |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| items | object | Authenticated users pending withdrawals |

#### Output Example

```json
{
    status: 1,
    response: {
        items: {
            1006404: {
                id: 1006404,
                sku: 108,
                wear: 0.5136393904686,
                pattern_index: 29,
                preview_urls: {
                    thumb_image: "https://files.opskins.media/file/vgo-img/previews/1838191_thumb.jpg",
                    front_image: "https://files.opskins.media/file/vgo-img/previews/1838237_front.jpg",
                    back_image: "https://files.opskins.media/file/vgo-img/previews/1838237_back.jpg",
                    video: "https://files.opskins.media/file/vgo-img/previews/1838237_video.webm"
                },
                eth_inspect: null,
                trade_hold_expires: null,
                internal_app_id: 1,
                inspect: null,
                name: "Tec-9 | Critical (Battle-Scarred)",
                category: "Restricted Pistol",
                rarity: "Restricted",
                type: "Pistol",
                paint_index: null,
                color: "#8847ff",
                image: {
                    300px: "https://files.opskins.media/file/vgo-img/item/tec-9-critical-battle-scarred-300.png",
                    600px: "https://files.opskins.media/file/vgo-img/item/tec-9-critical-battle-scarred-600.png"
                },
                suggested_price: 561,
                suggested_price_floor: 561,
                credits: 561,
                offer: {
                    id: 152580,
                    uid: 4350942,
                    items_deposit: "",
                    items_withdraw: "1006404",
                    time_created: 1534158222,
                    time_expires: 1535367822,
                    status: 1
                }
            }
        }
    }
}
```

&nbsp;  

---

## GetUserItems

`GET /api/Trade/GetUserItems` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| appid | int | - | Defaults to VGO appid (1) |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| items | object | Authenticated users inventory items |

#### Output Example

```json
{
    status: 1,
    response: {
        items: {
            1006392: {
                id: 1006392,
                sku: 124,
                wear: 0.74397969245911,
                pattern_index: 68,
                preview_urls: {
                    thumb_image: "https://files.opskins.media/file/vgo-img/previews/1837648_thumb.jpg",
                    front_image: "https://files.opskins.media/file/vgo-img/previews/1837649_front.jpg",
                    back_image: "https://files.opskins.media/file/vgo-img/previews/1837649_back.jpg",
                    video: "https://files.opskins.media/file/vgo-img/previews/1837649_video.webm",
                },
                eth_inspect: null,
                trade_hold_expires: null,
                internal_app_id: 1,
                inspect: null,
                name: "MAC-10 | Wizardry (Battle-Scarred)",
                category: "Restricted SMG",
                rarity: "Restricted",
                type: "SMG",
                paint_index: null,
                color: "#8847ff",
                image: {
                    300px: "https://files.opskins.media/file/vgo-img/item/mac-10-wizardry-battle-scarred-300.png",
                    600px: "https://files.opskins.media/file/vgo-img/item/mac-10-wizardry-battle-scarred-600.png",
                },
                suggested_price: 316,
                suggested_price_floor: 316,
                credits: 316,
            }
        }
    }
}
```

&nbsp;  

---

## GetSiteItems

`GET /api/Trade/GetSiteItems` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| appid | int | - | Defaults to VGO appid (1) |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| items | object | Sites available inventory items |

#### Output Example

```json
{
    status: 1,
    response: {
        items: {
            1006385: {
                id: 1006385,
                sku: 120,
                wear: 0.33047184348106,
                pattern_index: 690,
                preview_urls: {
                    thumb_image: "https://files.opskins.media/file/vgo-img/previews/1837629_thumb.jpg",
                    front_image: "https://files.opskins.media/file/vgo-img/previews/1837638_front.jpg",
                    back_image: "https://files.opskins.media/file/vgo-img/previews/1837638_back.jpg",
                    video: "https://files.opskins.media/file/vgo-img/previews/1837638_video.webm",
                },
                eth_inspect: null,
                trade_hold_expires: null,
                internal_app_id: 1,
                inspect: null,
                name: "Five-SeveN | Gold Corrosion (Field-Tested)",
                category: "Classified Pistol",
                rarity: "Classified",
                type: "Pistol",
                paint_index: null,
                color: "#d32ee6",
                image: {
                    300px: "https://files.opskins.media/file/vgo-img/item/five-seven-gold-corrosion-field-tested-300.png",
                    600px: "https://files.opskins.media/file/vgo-img/item/five-seven-gold-corrosion-field-tested-600.png",
                },
                suggested_price: 723,
                suggested_price_floor: 723,
                credits: 723,
            }
        }
    }
}
``` 

&nbsp;  

---

## ItemDeposit

`POST /api/Trade/ItemDeposit` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| items | int-csv | + | CSV list of item IDs |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| offerid | int | Offer ID of successful trade offer |

#### Output Example

```json
{
    status: 1,
    response: {
        offerid: 152130
    }
}
```

&nbsp;  

---

## ItemWithdraw

`POST /api/Trade/ItemWithdraw` 

#### Input Descriptions

| Parameter | Type | Required | Description |
| - | - | :-: | - |
| items | int-csv | + | CSV list of item IDs |

#### Output Descriptions

| Parameter | Type | Description |
| - | - | - |
| offerid | int | Offer ID of successful trade offer |

#### Output Example

```json
{
    status: 1,
    response: {
        offerid: 152130
    }
}
```

&nbsp;  

