# Storm Chaser

Tornadoes, trucks and bad decisions. Play solo, or make a room for up to eight people.

**Play:** https://ghengis-gort.github.io/storm-chaser/

## Games

| Game | How it works |
| --- | --- |
| Chase | Film the tornado for points and drive back out to save them. Hit other trucks to steal theirs. Drop probes in the storm's path for more. |
| Storm Ball | Car soccer in the eye of the storm. |
| Eyewall | Everyone's trapped in the eye, and it's closing. Three lives each. Last one left wins. |
| Outrun | A race through the gates with an EF4 chasing you. |

Whoever makes the room picks the game and the place: wheat country, desert, snow or night.

## Garage

Eleven vehicles. Each one drives differently and is good at something. Points from every game unlock more of them. Roof toppers come from doing things, like winning at Storm Ball or getting thrown 500 feet.

## Controls

| Key | What it does |
| --- | --- |
| W A S D or arrows | Drive |
| Space or right click | Jump. Press it again in the air to flip whichever way you're holding, or to jump higher if you aren't holding anything |
| Shift or left click | Boost. In the air, hold S to lift the nose and boost to fly |
| E | Use your ability |
| F | Drop a probe (in Chase) |
| Q | Drift. In the air, hold it and steer to roll |
| C | Storm cam, or ball cam in Storm Ball |
| H, 1 to 4 | Horn, quick chat |
| M, N, P | Sound, music, pause |

## Abilities

One charges up every few seconds. Going fast enough to turn the speed sign orange also lets you wreck whoever you ram.

| Ability | What it does |
| --- | --- |
| Cow cannon | Fires a cow |
| Firework | Chases the closest truck ahead |
| Thunderclap | Blasts everyone near you |
| Tow cable | Drags the closest truck toward you. In Storm Ball, it grabs the ball |
| Dust devil | Chases the closest truck and throws it |
| Lightning | Strikes whoever's ahead, after a second's warning |
| Mud pit | Drops behind you and spins out whoever hits it |
| Cold front | Freezes everyone in front of you |
| Shrink ray | Shrinks the closest truck |
| Super-size | Makes you huge |
| Jet stream | Free boost |
| Swap places | Trades spots with the closest truck |
| Storm anchor | Wind and hits can't move you |

## The storm

Wind speeds follow the real EF scale. Each storm touches down weak, builds to its own peak somewhere from EF2 to EF5, then starts to fade. What the wind does to a truck depends on how strong it is right where the truck is:

| Wind | What it does |
| --- | --- |
| EF0, EF1 | Shoves it around |
| EF2 | Rolls it over |
| EF3 | Throws it along the ground, a few feet up |
| EF4 | Picks it up, 30 to 150 feet |
| EF5 | Takes it up as high as 300 feet and throws it about 1,000 |

Wind hits hardest side-on. Point your nose into it, or drive along with it, and you can hold on in wind that would roll you otherwise. Heavier vehicles hold on longer.

## What's in here

| File | What it does |
| --- | --- |
| `index.html` | The whole game. The numbers worth tweaking, including every vehicle, are at the top of the script. |
| `rooms.js` | Online rooms with codes. It works in other games too: copy the file and change `PREFIX`. |
| `three.min.js` | Three.js r128, the 3D library (MIT license). |

Rooms run on a free Supabase project. Players connect straight to each other when their networks allow it, and through Supabase when they don't. After an update that changes the rules, raise `VER` in `index.html` by one so the lobby can tell people with an old copy to refresh.
