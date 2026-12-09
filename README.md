# Storm Chaser

Tornadoes, trucks and bad decisions. Play solo, or make a room for up to eight people.

**Play:** https://ghengis-gort.github.io/storm-chaser/

## Games

| Game | How it works |
| --- | --- |
| Chase | Film the tornado for points and drive back out to save them. Hit other trucks to steal theirs. Drop probes in the storm's path for more. |
| Storm Ball | Car soccer on Rocket League's physics and Rocket League's field, with its Rumble power-ups. |
| Eyewall | Everyone's trapped in the eye, and it's closing. Three lives each. Last one left wins. |
| Outrun | A race through the gates with an EF4 chasing you. |

Whoever makes the room picks the game and the place: wheat country, desert, snow or night.

## Storm Ball

Storm Ball runs on Rocket League's physics, built from the real game's numbers.

- **The field** is Rocket League's, line for line: the same eight-sided shape, curved walls you can drive up, a ceiling, the same goals and all 34 boost pads in the same spots. It's scaled so a truck is the size of a Rocket League car.
- **Trucks** drive like Rocket League cars: the same top speed, supersonic, turning, powerslide, jump heights, double jumps, dodges and air control.
- **Boost** only comes from pads. Small pads give 12 and come back after 4 seconds, big ones fill you to 100 and come back after 10. Everyone starts each kickoff with 33.
- **The ball** bounces, rolls and spins like Rocket League's, and hits send it where Rocket League would.
- **Kickoffs** start from Rocket League's kickoff spots after a 3-second countdown.
- **Demos:** hit an opponent at supersonic (the speed sign turns orange) and they're wrecked. They come back at their own end a few seconds later.
- **Ball cam** (C) keeps the ball in view, up the walls too.

## Garage

Eleven vehicles. Each one drives differently and is good at something. Points from every game unlock more of them. Roof toppers come from doing things, like winning at Storm Ball or getting thrown 500 feet.

## Controls

| Key | What it does |
| --- | --- |
| W A S D or arrows | Drive |
| Space or right click | Jump. Hold it to go higher. Press it again in the air to dodge whichever way you're holding, diagonals included, or to jump again if you aren't holding anything. It works on hills and ramps too |
| Shift or left click | Boost. It pushes wherever the nose points, so tip the nose up with S and boost to fly |
| W A S D in the air | Tip the nose down and up, turn left and right. Nothing levels you out: you stay at whatever angle you leave it |
| E | Use your ability or power-up |
| F | Drop a probe (in Chase) |
| Q | Drift. In the air, hold it and steer to air roll |
| C | Storm cam, or ball cam in Storm Ball |
| H, 1 to 4 | Horn, quick chat |
| M, N, P | Sound, music, pause |
| Controller | Laid out like Rocket League: RT gas, LT brake, left stick steers and tips the nose, A jump, B boost, X drift and air roll, RB power-up, Y camera, LB probe, d-pad quick chat, Start pause |

Like Rocket League, a dodge spins you once round and keeps you in the air while it does. Pull the other way partway through to cancel it. Touch the ball with your wheels to get your dodge back. Land on your roof and you stay there until you jump.

## Abilities

In Chase, Eyewall and Outrun, one charges up every few seconds. Going fast enough to turn the speed sign orange also lets you wreck whoever you ram.

| Ability | What it does |
| --- | --- |
| Cow cannon | Fires a cow |
| Firework | Chases the closest truck ahead |
| Thunderclap | Blasts everyone near you |
| Tow cable | Drags the closest truck toward you |
| Dust devil | Chases the closest truck and throws it |
| Lightning | Strikes whoever's ahead, after a second's warning |
| Mud pit | Drops behind you and spins out whoever hits it |
| Cold front | Freezes everyone in front of you |
| Shrink ray | Shrinks the closest truck |
| Super-size | Makes you huge |
| Jet stream | Free boost |
| Swap places | Trades spots with the closest truck |
| Storm anchor | Wind and hits can't move you |

## Storm Ball power-ups

Storm Ball uses Rocket League's Rumble set instead. You get one every 10 seconds. The timer starts again at each kickoff and after the last one wears off, and both teams get the same power-ups in the same order. The ones that need a target only work with one in range, shown by a yellow ring.

| Power-up | What it does |
| --- | --- |
| The Boot | Kicks an opponent's truck |
| Disruptor | An opponent boosts out of control for a few seconds |
| Freezer | Freezes the ball where it is until somebody hits it |
| Grappling Hook | Reels you in to the ball for a big hit |
| Haymaker | Punches the ball away from you |
| Magnetizer | Pulls the ball toward you |
| Plunger | Yanks the ball back to you |
| Power Hitter | You hit harder, and wreck any opponent you touch |
| Spike | The ball sticks to your truck. A big enough hit knocks it loose |
| Swapper | Trade places, and speed, with an opponent |
| Tornado | Spins the ball and opponents up around you |

## The storm

Wind speeds follow the real EF scale. Each storm touches down weak, builds to its own peak somewhere from EF2 to EF5, then starts to fade. What the wind does to a truck depends on how strong it is right where the truck is:

| Wind | What it does |
| --- | --- |
| EF0, EF1 | Shoves it around |
| EF2 | Rolls it over |
| EF3 | Throws it along the ground, a few feet up |
| EF4 | Picks it up, 30 to 150 feet |
| EF5 | Takes it up as high as 300 feet and throws it about 1,000 |

Their looks follow their strength too. The weak ones are thin ropes, EF2 and EF3 are cones, and the most violent are wedges wider than they are tall, with smaller vortices whipping round the edge. The damaging core grows from about 60 feet across at EF0 to 600 feet or more at EF5.

Wind hits hardest side-on. Point your nose into it, or drive along with it, and you can hold on in wind that would roll you otherwise. Heavier vehicles hold on longer.

## What's in here

| File | What it does |
| --- | --- |
| `index.html` | The whole game. The numbers worth tweaking, including every vehicle, are at the top of the script. |
| `rooms.js` | Online rooms with codes. It works in other games too: copy the file and change `PREFIX`. |
| `three.min.js` | Three.js r128, the 3D library (MIT license). |

Rooms run on a free Supabase project. Players connect straight to each other when their networks allow it, and through Supabase when they don't. After an update that changes the rules, raise `VER` in `index.html` by one so the lobby can tell people with an old copy to refresh.
