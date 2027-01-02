# 📰 Recent Activity

[← Back to the front page](README.md)

A short, dated line whenever the work moved forward, newest first: something that now works, a cause
found, a piece built and proven, a release. Work still waiting for its test stays on the boards. For the full
story of any project, open its repo and read `modding-notes/`.

## 2027-01-02

- 🔧 **It never gets old (Fallout):** KUPOkinz's newest VR mod runs in our list, and two small add-ons of ours repair what it brought along: the game no longer lands on a slow processor core (81 to 90 frames a second at the heaviest spot), and trips away from a crowd no longer crash (4 in 34 before, none in 41 since). Trucks now come apart when a missile hits them.
- 🧰 **Lanes 0.146.3 released:** a session that grows long, or moves to another game, hands its work to a fresh window; big test runs wait until your game is closed; and 21 faults of Lanes itself are fixed. [Release](https://github.com/TefMeister/lanes-plugin/releases/tag/v0.146.3)
- 🔍 **Silent Hill 2:** found why upright stripes show in the mist on head turns: each freshly uncovered strip of mist takes its light from the frame before. A first switchable cure is built; worn, it is not yet good enough.

## 2027-01-01

- 🥽 **The Darkness:** Tefa wore b158 and found the frame rate much better; the next build, b159, draws nothing on the screen while the Darkness speaks and is now the one on the Desktop.
- 🔍 **Silent Hill 2:** the uncover glow (a brighter patch left for seconds where a hand or the picture's edge had just been) has its cause found and a cure that measures right on the real headset: two of the bounce light's pictures were stored too coarsely for a long memory (b267). Worn, the cure makes the street look flat and too bright, so the old depth has to be given back on purpose first.
- 🔍 **The Darkness:** the dark frame shown while the Darkness speaks is now a black tunnel that closes in with barbed tentacles growing out of its rim (b158, now the build on the Desktop, still to be worn); and the game's start now keeps the processor cooler: the fast cores run a little slower while the game is up, 27 watts and 11 degrees less for under 2 percent of frame rate
- ✅ **The Darkness:** while the Darkness speaks, the game's own screen effect is switched off (it cost a seventh of the frame rate in the Chinatown street, 72 to 63 on the pretend headset) and a dark frame with barbed tentacles comes in at the rim of the view instead; grip zones shaped with nodes also run in the port; test copies, still to be worn (b157)
- ✅ **Enhanced VR Presence:** the shared game half now reads the Body tab's and the Spheres tab's settings for every game, proven on the pretend game; a test can no longer start the real robot hands
- ✅ **Resident Evil Village:** grip zones can be shaped freely with nodes, and a second zone round a moving part starts the hand's way onto it early; proven by the robot in the game, still to be worn (b330)
- ✅ **Enhanced VR Presence:** the picture of a zone's shape and the node editor now work for Resident Evil Village too: nodes set in the real window reach the real game
- 🆕 **Gameworld Blueprint:** a new helper, public from its first day: a game's rooms as plain blocks with no game running, a fly camera, and numbered marks (place, move, remove, steps) that cannot sink into a table unless told to; its first reader took one area of Silent Hill 2 out of the running game in 27 seconds. Version 0.1.0 is a download; it passes its own tests and has not been used in earnest yet.
- ✅ **Silent Hill 2:** the held hand now has a set angle on every gun zone, and every shot gives a recoil kick that the Enhanced VR Presence app can hold on a frame; proven on the pretend headset, still to be worn (b263)
- ✅ **Enhanced VR Presence:** three sliders (tip, swing, roll) turn the held hand on each grip zone, and the Timings tab's shot timings work in a real game, Silent Hill 2; proven on the pretend headset
- ✅ **Silent Hill 2:** Enhanced VR Presence runs in the game on the shared game half: grip zones on all six guns, the left hand held on a gun part by the app or by the grip, and a saved hand pose per gun and zone; a held gun or plank pushes doors open like a hand, and the picture goes dark where the head passes through a wall; all proven on the pretend headset (b261)
- ✅ **Enhanced VR Presence:** the shared game half runs in its first real game, Silent Hill 2, and reads and writes its files off the game's own thread; a new live test asks a running game the app's questions
- 🔍 **The Darkness:** the graphics card's time in the heaviest street is measured pass by pass: it is pixel count spread over about fifteen lights; shading the outer picture more coarsely was built and measured, saves about 6 percent, and stays off
- 🔍 **Resident Evil Village:** why the rifle scope's picture is black on the current REFramework is found (a brightness value counted twice, and a lens that kept the headset's near cut; the second is fixed); the mod's clock no longer gets coarse in long sittings
- 🔍 **Silent Hill 2:** the jerk at a window vault is found, recorded frame by frame: the view's place switches back and forth at the vault's start and end (not roomscale); smoothed, with a walk of our own that lets the head lean over a desk; measured on the pretend headset, still to be worn
- ✅ **Silent Hill 2:** the adapting brightness is gone (one brightness everywhere, dark parts lifted) and the dark start after a load is cured; both worn and approved
- ✅ **Enhanced VR Presence:** the app now lists its games and takes in any game built on the shared piece without being told about it, can stay behind the game and be driven by keys, and a zone's nodes are edited in the window; proven on a pretend game so far
- ✅ **Enhanced VR Presence:** the game's side of the app is now one shared piece that every game takes in unchanged, proven against a pretend game with the real window; zones can be shaped with nodes

## 🗂️ Older months

Each month stays on this page while it is happening. When a new month starts, the whole of the
previous month moves to its own page, listed here, newest first.

- [December 2026](activity/2026-12.md): every entry of the month, as it was written
- [November 2026](activity/2026-11.md): every entry of the month, as it was written
- [October 2026](activity/2026-10.md): every entry of the month, as it was written
- [September 2026](activity/2026-09.md): every entry of the month, as it was written
- [August 2026](activity/2026-08.md): the month it all began, with highlights and flops

*January 2027 moves here on 1 February.*
