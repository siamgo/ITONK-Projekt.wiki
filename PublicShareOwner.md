### Kort forklaring af API

## GET
// GET: api/shareowners/ -> alle shareowners
#### Respons
    {
    "-KkAh6vr-BGx_76sVZ-d": {
        "name": "Simon",
        "shareHolderId": 1,
            "shares": [
            {
            "name": "ITONK",
            "shareId": 1
            }
            ],
    },
    "-KkAhDvm61fSpp8_PUqu": {
        "name": "Amir",
        "shareHolderId": 1,
            "shares": [
             {
             "name": "ITONK",
             "shareId": 1
             }
           ],
         }
    }

De der mærkelige ID'er er fra firebase, se bort fra dem
## POST 
// POST: api/shareowners/ -> TBD

## Search
// GET: api/shareowners/search?name=<name of shareowner> -> returnerer en shareowner tilsvarerne navnet samt alle ejede shares

## PUT / Update
TBD
