# Frame API

### api.sgc.se/public_api/frame/generate - POST

With this route, you can generate a custom Gamerbot level frame.

Required JSON:

* userid: string - Save name for frame. All frames get cashed under this name
* frame_id: string - The frame you want to use
* hex_color: string - The background colour for the frame
* username: string - The username you want to be displayed
* level: string - The level you want to be displayed
* xp_percentage: number - the XP percentage you want it to display. range (0-100)

Optional JSON:
* force: boolean - force it to generate, and not take it from the cache.

Example JSON body
```json
    "userid": "249653220534779905",
    "frame_id": "0",
    "hex_color": "#ffffff",
    "username": "lukas",
    "level": "500",
    "xp_percentage": 50
```
Payload:
The payload is going to be a PNG picture