# VTM GO API Description

This API documentation is based on reverse engineering of the Android app. You can use a tool like [mitmproxy](https://mitmproxy.org/) to intercept the HTTPS traffic.

## Authentication API

The Authentication API returns a JSON Web Token that the user can use to communicate with the VTM GO API. 

## VTM GO API

The VTM GO API contains the data you need to browse the catalog and keeps track of what you've watched. 

It has two endpoints you can use: `https://api.vtmgo.be/vtmgo` and `https://api.vtmgo.be/vtmgo-kids`.

It is important to specify the right HTTP headers, or the API will not give a correct reply.

| Header                  | Value       |
|-------------------------|-------------|
|x-app-version            | 5           |
|x-persgroep-mobile-app   | true        |
|x-persgroep-os           | android     |
|x-persgroep-os-version   | 23          |
|x-dpp-jwt                | *jwt token* |

### Config
The config is used by the Mobile App to fetch some settings, we don't need this.

GET `https://api.vtmgo.be/config`

<details>
  <summary>Example JSON</summary>

```
{
    "liveRefreshMinutes": 60,
    "minimumVersion": {
        "major": 5,
        "minor": 0
    },
    "player": {
        "updateIntervalSeconds": 10
    },
    "siteSectionId": {
        "android_phone": "mdl_vtmgo_phone_android_default",
        "android_phone_kids": "mdl_vtmgokids_phone_android_default",
        "android_tablet": "mdl_vtmgo_tablet_android_default",
        "android_tablet_kids": "mdl_vtmgokids_tablet_android_default",
        "ios_phone": "mdl_vtmgo_phone_ios_default",
        "ios_phone_kids": "mdl_vtmgokids_phone_ios_default",
        "ios_tablet": "mdl_vtmgo_tablet_ios_default",
        "ios_tablet_kids": "mdl_vtmgokids_tablet_ios_default"
    }
}
```
</details>

### Dashboard
The main panel is constructed from highlighted content. These are used to personalize your suggestions.

GET `https://api.vtmgo.be/{endpoint}/main`

<details>
  <summary>Example JSON</summary>

```
{
    "abroad": false,
    "accountInfo": {
        "familyName": "***",
        "givenName": "***",
        "name": "***"
    },
    "rows": [
        {
            "id": "carousel",
            "rowType": "CAROUSEL",
            "teasers": [
                {
                    "bannerAltText": null,
                    "largeImageUrl": "https://images0.persgroep.net/rcs/WPWy963bSv-_Fvqj7zS2-wP_ibE/diocontent/151900468/_fitwidth/2400?appId=038a353bad43ac27fd436dc5419c256b&quality=0.9",
                    "mediumImageUrl": "https://images4.persgroep.net/rcs/4kI4pGtTmf13WwIUBEcjFynLqBc/diocontent/151900467/_fitwidth/1440?appId=038a353bad43ac27fd436dc5419c256b&quality=0.9",
                    "mobileImageUrl": "https://images2.persgroep.net/rcs/GPBUYSdaNtEDIufoTAAcF2mxN0g/diocontent/151900469/_fitwidth/768?appId=038a353bad43ac27fd436dc5419c256b&quality=0.9",
                    "primaryImageUrl": "https://images0.persgroep.net/rcs/WPWy963bSv-_Fvqj7zS2-wP_ibE/diocontent/151900468/_fitwidth/2400?appId=038a353bad43ac27fd436dc5419c256b&quality=0.9",
                    "tagline": null,
                    "target": {
                        "id": "7c4a0659-7fde-4fd9-a745-64b1861cc8ce",
                        "name": "Vikings",
                        "type": "PROGRAM"
                    },
                    "title": "vikings",
                    "visualOnly": true
                }
                /* ... */
            ]
        },
        {
            "id": "3",
            "logoUrl": null,
            "metaData": {
                "abGroup": "4",
                "provider": "avidci",
                "requestId": "46c54665-3b23-4741-a1b8-c27a77040c4a",
                "routingGroup": "5"
            },
            "rowType": "SWIMLANE_DEFAULT",
            "teasers": [
                {
                    "geoBlocked": false,
                    "imageUrl": "https://images4.persgroep.net/rcs/wrfNUDSaSv7CTm2uM51DEfAffic/diocontent/150279314/_fitwidth/426?appId=038a353bad43ac27fd436dc5419c256b&quality=0.8",
                    "primaryImageUrl": "https://images4.persgroep.net/rcs/wrfNUDSaSv7CTm2uM51DEfAffic/diocontent/150279314/_fitwidth/426?appId=038a353bad43ac27fd436dc5419c256b&quality=0.8",
                    "target": {
                        "id": "5311df7c-60e5-459d-b768-acdf269a7196",
                        "name": "Lili en Marleen",
                        "type": "PROGRAM"
                    },
                    "title": "Lili en Marleen",
                    "type": "SCREEN"
                }
                /* ... */
            ],
            "title": "Aanbevolen voor jou"
        },
        {
            "id": "790c3d91-b04b-4459-a177-55983efcdf09",
            "logoUrl": null,
            "metaData": {
                "abGroup": "4",
                "provider": "marketing",
                "requestId": "46c54665-3b23-4741-a1b8-c27a77040c4a",
                "routingGroup": "5"
            },
            "rowType": "SWIMLANE_DEFAULT",
            "teasers": [
                {
                    "geoBlocked": false,
                    "imageUrl": "https://images4.persgroep.net/rcs/sW83PV5vBmBWHeI9v9ylA2J1Cco/diocontent/147689313/_fitwidth/426?appId=038a353bad43ac27fd436dc5419c256b&quality=0.8",
                    "primaryImageUrl": "https://images4.persgroep.net/rcs/sW83PV5vBmBWHeI9v9ylA2J1Cco/diocontent/147689313/_fitwidth/426?appId=038a353bad43ac27fd436dc5419c256b&quality=0.8",
                    "target": {
                        "id": "5b0164b8-e851-46fc-b9f0-959d2eae08ce",
                        "name": "Blind Getrouwd - Australië",
                        "type": "PROGRAM"
                    },
                    "title": "Blind Getrouwd - Australië",
                    "type": "SCREEN"
                }
                /* ... */
            ],
            "title": "Te warm? Bingen maar! "
        },
        {
            "id": "12",
            "logoUrl": null,
            "metaData": {
                "abGroup": "4",
                "provider": "avidci",
                "requestId": "46c54665-3b23-4741-a1b8-c27a77040c4a",
                "routingGroup": "5"
            },
            "rowType": "SWIMLANE_DEFAULT",
            "teasers": [
                {
                    "geoBlocked": false,
                    "imageUrl": "https://images4.persgroep.net/rcs/wrfNUDSaSv7CTm2uM51DEfAffic/diocontent/150279314/_fitwidth/426?appId=038a353bad43ac27fd436dc5419c256b&quality=0.8",
                    "primaryImageUrl": "https://images4.persgroep.net/rcs/wrfNUDSaSv7CTm2uM51DEfAffic/diocontent/150279314/_fitwidth/426?appId=038a353bad43ac27fd436dc5419c256b&quality=0.8",
                    "target": {
                        "id": "5311df7c-60e5-459d-b768-acdf269a7196",
                        "name": "Lili en Marleen",
                        "type": "PROGRAM"
                    },
                    "title": "Lili en Marleen",
                    "type": "SCREEN"
                }
                /* ... */
            ],
            "title": "Vlaamse Series"
        },
        {
            "id": "13",
            "logoUrl": "https://api.vtmgo.be/static/images/logos/walter-presents-d432b68d456ff9457b261fb393653af9.png",
            "metaData": {
                "abGroup": "4",
                "provider": "avidci",
                "requestId": "46c54665-3b23-4741-a1b8-c27a77040c4a",
                "routingGroup": "5"
            },
            "rowType": "SWIMLANE_DEFAULT",
            "teasers": [
                {
                    "geoBlocked": false,
                    "imageUrl": "https://images0.persgroep.net/rcs/n_XD5Nv9T3m0f7-Jc06YaujUKrg/diocontent/151620188/_fitwidth/426?appId=038a353bad43ac27fd436dc5419c256b&quality=0.8",
                    "primaryImageUrl": "https://images0.persgroep.net/rcs/n_XD5Nv9T3m0f7-Jc06YaujUKrg/diocontent/151620188/_fitwidth/426?appId=038a353bad43ac27fd436dc5419c256b&quality=0.8",
                    "target": {
                        "id": "2e1b7d82-7a94-46f3-b33b-0a97755fca80",
                        "name": "Fugitives",
                        "type": "PROGRAM"
                    },
                    "title": "Fugitives",
                    "type": "SCREEN"
                }
                /* ... */
            ],
            "title": "Exclusief: Walter Presents"
        }
        /* ... */
    ]
}
```
</details>

### Catalog

GET `https://api.vtmgo.be/{endpoint}/catalog`

### Movies

TODO

### Programs

TODO

### Episodes

TODO

## Anvato Streaming API

The Anvato Streaming API is used to request a stream to watch. You need a stream type and a stream id to select the stream you want. You can get this information from the VTM GO API. 

See [vtmgostream.py](https://github.com/michaelarnauts/plugin.video.vtm.go/blob/master/resources/lib/vtmgostream.py) for an implementation.
