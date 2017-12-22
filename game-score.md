FORMAT: 1A

# Theory Game Score

## endpoint [/v2/games/bastien/score]

### To post new game score [POST]
#### REFERENCE
* This endpoint is used to register new score point gained playing game.
* Return error if  
   - gain_point is under 0

+ Request (application/json)
    + Headers

            X-Auth: (string, required) - user or student key-auth
            X-Tag:  (string, optional) - student key-tag
            Accept: application/json

    + Attributes  
    
            game_id: integer - required
            gain_point: integer - required

+ Response 200 (application/json)

    + Attributes

            {
                "meta": {
                    "requesturi": "/v2/games/bastien/score",
                    "method": "POST",
                    "time": "2017-12-22T16:56:57.564571+09:00",
                    "extra": null
                },
                "data": {
                    "id": 2,
                    "customer_id": 0,
                    "user_qid": "h0oclo13whzvuzgnhgls8akdctj8mskl",
                    "game_id": 5,
                    "score": 12,
                    "coin": 11,
                    "device_name": "PostmanRuntime/7.1.1",
                    "created": "2017-12-22T16:56:57.562402+09:00",
                    "modified": "2017-12-22T16:56:57.562403+09:00"
                },
                "links": null
            }
