# Storm Chaser

Get as close to the tornado as you dare, then get out before it takes your truck, and fight the other chasers for their points on the way. Play solo, or make a room for up to eight people.

**Play:** https://ghengis-gort.github.io/storm-chaser/

## Controls

| Key | What it does |
| --- | --- |
| W A S D or arrows | Drive |
| Space or right click | Jump. Press it again in the air to flip whichever way you're holding, or to jump higher if you aren't holding anything |
| Shift or left click | Boost. In the air, hold S to lift the nose and boost to fly |
| E | Use your ability |
| Q | Drift. In the air, hold it and steer to roll |
| C | Storm cam, which keeps the tornado in view |
| M, P | Sound, pause |

## Fighting

Go fast enough for the speed sign to turn orange and you wreck whoever you ram. An ability charges up every nine seconds, or faster while you're filming:

| Ability | What it does |
| --- | --- |
| Cow cannon | Fires a cow |
| Thunderclap | Blasts everyone near you |
| Tow cable | Drags the closest truck toward you |
| Dust devil | Chases the closest truck and throws it |
| Lightning | Strikes whoever has the most points, after a second's warning |
| Swap places | Trades spots with the closest truck |
| Storm anchor | Wind and hits can't move you for six seconds |

Hitting somebody steals part of the points they haven't saved. If the tornado picks them up within six seconds of your hit, you get 300.

## The storm

Wind speeds follow the real EF scale. Each storm touches down weak, builds to its own peak somewhere from EF2 to EF5, then starts to fade. The rings on the ground are where the wind crosses 65, 86, 111, 136, 166 and 201 mph.

What the wind does to a truck depends on how strong it is right where the truck is:

| Wind | What it does |
| --- | --- |
| EF0, EF1 | Shoves it around |
| EF2 | Rolls it over |
| EF3 | Throws it along the ground, a few feet up |
| EF4 | Picks it up, 30 to 150 feet |
| EF5 | Takes it up as high as 300 feet and throws it about 1,000 |

Wind hits hardest side-on. Point your nose into it, or drive along with it, and you can hold on in wind that would roll you otherwise.

## What's in here

| File | What it does |
| --- | --- |
| `index.html` | The whole game. The numbers worth tweaking are at the top of the script. |
| `rooms.js` | Online rooms with codes. It works in other games too: copy the file and change `PREFIX`. |
| `three.min.js` | Three.js r128, the 3D library (MIT license). |

Rooms run on a free Supabase project. Players connect straight to each other when their networks allow it, and through Supabase when they don't. After an update that changes the rules, raise `VER` in `index.html` by one so the lobby can tell people with an old copy to refresh.
