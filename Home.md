Welcome to the totoz.eu wiki!

# Website Features

Root level:
* Homepage (nsfw & sfw)
* Search
* Create a Totoz
* Create Account

Totoz: 
* Totoz info (image, metadata, tags)
* Add tags on all totozes
* Delete tags on own totozes
* Change image on own totoz (?)

Account:
* Lost Password
* View account age
* View own totozes

Misc.:

* Import new hfr totozes

# API
## Get a totoz
### Request
`GET http[s]://[nsfw.]totoz.eu/img/<totoz name>[.gif]`
### Response
#### `200 OK`

* `Content-Type`

#### `403 Not Safe For Work`

#### `404 Not Found`

## Search
### Request
`GET http[s]://totoz.eu/search.(xml|json)?terms=<search terms>&offset=<results offset>`

### Response
```
{
    "results": 42,
    "totozes": [
        {
            "name": "totoz",
            "username": "hfr",
            "created": "2002-02-12T14:40:17+01:00",
            "changed": "2013-03-02T11:41:33+01:00",
            "nsfw": "0",
            "url": "https:\/\/totoz.eu\/img\/totoz",
            "tags": [
                "craindre",
                "crainte",
                "effroi",
                "flippe",
                "non",
                "peur",
                "shinobu",
                "terreur",
                "totoz"
            ]
        }
    ]
}  
```