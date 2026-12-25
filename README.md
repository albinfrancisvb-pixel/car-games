# Car Games

Open-world car games made with Godot 4: Tag, Capture the Flag, Rampage and Team Rampage, on a
Hills map or a City map with jumps and rooftop runs.

**Play:** https://albinfrancisvb-pixel.github.io/car-games/

Works in a desktop browser (keyboard) and on phones (touch buttons, hold the phone sideways). On
iPhone, open the link in Safari and tap Share -> Add to Home Screen to get an app icon.

## Controls

| | Keyboard | Phone |
|---|---|---|
| Drive | W A S D or arrow keys | arrows, GAS, BRAKE |
| Drift | Space | DRIFT |
| Nitrous | Shift | N2O |
| Reset the car | H | round arrow |
| Pause | Esc | II |

## The games

- **Rampage** - ram the other cars until they explode. Most destroyed in 5 minutes wins.
- **Team Rampage** - the same, two against two.
- **Tag** - touch a car to pass on IT. Whoever is IT when a round ends is out.
- **Capture the Flag** - hold the flag longest. Touch the holder to steal it.

## How it works

**When the page opens**, the browser downloads the engine (`index.wasm`) and the game (`index.pck`),
then the game builds the map from maths: hills from noise, or a grid of streets and buildings.
The map is kept, so a restart is almost instant.

**Playing alone**, everything runs on your device. Three AI cars pick targets, steer around trees
and walls, and chase or run away depending on the game.

**Playing online:**

1. PLAY ONLINE contacts a small matchmaking server, which puts players into a room of 2 to 4.
2. When the room is full, the browsers connect straight to each other where they can. Otherwise
   the server passes the messages on.
3. Each player drives their own car with no delay, and sends its position 20 to 30 times a second.
   Other cars are drawn slightly in the past, so their movement stays smooth.
4. One player is the host: their game runs the AI cars and the rules, and sends the scores.
5. If a connection drops, it reconnects. If the host leaves, the next player becomes the host.

**On slow devices**, the game lowers the 3D sharpness by itself to keep the picture moving.

This repository holds the exported game. Licences: see `LICENSES.txt`.
