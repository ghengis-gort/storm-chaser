# Storm Chaser

Get as close to the tornado as you dare, then get out before it takes your truck. Play solo, or make a room and chase with up to seven friends.

**Play:** https://ghengis-gort.github.io/storm-chaser/

## What's in here

| File | What it does |
| --- | --- |
| `index.html` | The whole game. The numbers worth tweaking (round length, storm speed, truck speed, scoring rings) are at the top of the script. |
| `rooms.js` | Online rooms with codes. It works in other games too: copy the file and change `PREFIX`. |
| `three.min.js` | Three.js r128, the 3D library (MIT license). |

Rooms run on a free Supabase project. Players connect straight to each other when their networks allow it, and through Supabase when they don't.
