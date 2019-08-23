# VTM GO API Description

This API documentation is based on reverse engineering of the Android app. You can use a tool like [mitmproxy](https://mitmproxy.org/) to intercept the HTTPS traffic.

## Authentication API

The Authentication API returns a JSON Web Token that the user can use to communicate with the VTM GO API. 

## VTM GO API

The VTM GO API contains the data you need to browse the catalog and keeps track of what you've watched. 

It has two endpoints you can use: `https://api.vtmgo.be/vtmgo` and `https://api.vtmgo.be/vtmgo-kids`.

### Config

GET `https://api.vtmgo.be/config`

### Dashboard

GET `https://api.vtmgo.be/{endpoint}/main`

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
