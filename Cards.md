# Cards Schema

Oh yeah! Cards! The main way of the game folks. Check out that sweet table below for all the needs-to-know on cards.

Location: **cards/card_name.json**

| Component   |    Desc    |
|-------------|-------------|
| identifier  | String - identifier for this card |
| name        | String - Name of this Card |
| description | String - Description for this card |
| thumbnail   | String (image link) - Main image for this card |
| rarity      | String (rarity) - Rarity of the card |

| stats       | Object - Determines the stats of this card |
|-------------|--------------------------------------------|
| health | Integer - Start health for this card |
| defense | Integer - Defense value of this card |
| attack | Integer - Attack value for this card |
| speed | Integer - Speed value for this card |
| luck | Integer - Luck value of the card |

## Example

```json
{
    "identifier": "oof",
    "thumbnail": "https://cdn.discordapp.com/attachments/894269220509081712/1078144696058118184/oof.png",
    "rarity": "standard",
    "stats": {
        "health": 100,
        "defense": 20,
        "attack": 10,
        "speed": 10,
        "luck": 10
    }
}
```