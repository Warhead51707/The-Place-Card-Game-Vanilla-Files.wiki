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
|             |             |
| Subtable    |             |
|-------------|-------------|
| Attribute 1 | Number - The value of attribute 1 |
| Attribute 2 | Number - The value of attribute 2 |
| Attribute 3 | Number - The value of attribute 3 |

Example:

```json
{
  "name": "Noob",
  "description": "A classic Roblox character",
  "thumbnail": "https://cdn.discordapp.com/attachments/894269220509081712/1077808567748415570/noob.png" //Image link
}
```