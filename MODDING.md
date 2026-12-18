# Helpful for modders

Open `data/goal_src/jak3/` in the extracted v1.4.13 download. Search for the symbols below in the `.gc` files. Line numbers differ between development and packaged copies.

**Follow one capture first.** In `pc/conquest/conquest-world.gc`, find `conquest-world-capture`. Follow the sector owner into `conquest-draw-war-map` in `pc/conquest/conquest.gc`, then check `conquest-check-match-over` in the same file. That takes you from a player standing at a post to the map and the win condition.

## War rules and interface

Inside `pc/conquest/`

| Change | File | Search for |
| --- | --- | --- |
| Army, post and unit data | `conquest-h.gc` | `conquest-faction`, `conquest-sector`, `conquest-unit` |
| Start menu and faction choice | `conquest.gc` | `wf-draw-room`, `wf-choose-side` |
| Map and field guide | `conquest.gc` | `conquest-draw-war-map`, `conquest-draw-guide` |
| Army objectives and routes | `conquest-world.gc` | `conquest-world-plan`, `conquest-mesh-routes-update` |
| HQ defense and reassignment | `conquest-world.gc` | `conquest-world-want`, `wf-hq-demand`, `conquest-world-committed?` |
| Freedom League dock priorities | `conquest-world.gc` | `wf-front-area-load`, `conquest-world-pick` |
| Reinforcements and catch-up | `conquest-h.gc`, `conquest.gc` | `start-manpower-fl`, `wf-reserve-strength` |
| Host, join and protocol | `conquest-net.gc` | `conquest-net-host`, `conquest-net-join`, `CONQUEST_NET_VERSION` |

Jak’s Dark meter uses `*conquest-hero-dark-kills*` in `conquest-h.gc`. The drop chances are in `wf-keep-jak-drop?` in `engine/common-obs/collectables.gc`.

## Players and vehicles

Inside `levels/city/common/`

| Change | File | Search for |
| --- | --- | --- |
| Krew’s route between districts | `conquest-krew.gc` | `conquest-krew-travel` |
| Boarding and hit recovery | `conquest-city.gc` | `wf-pilot-transition?`, `wf-recovery-input` |
| Guard Bike drivers | `conquest-city.gc` | `wf-bike-driver-ready?` |
| Jak’s starting ammo | `conquest-hero.gc` | `conquest-hero-fill-ammo` |
| Clone pursuit and detours | `conquest-krew.gc` | `conquest-krew-clone-hunt`, `wf-clone-course?` |
| Neutral post response | `conquest-city.gc` | `wf-blocked-neutral-post`, `conquest-city-defend-sally` |
| Flying Turret exhaust | `conquest-krew.gc` | `wf-turret-exhaust` |
| Deployment and aiming | `conquest-city.gc` | `conquest-city-respawn-input`, `conquest-city-aim-ray` |
| Hero points and eligibility | `conquest-hero.gc` | `conquest-hero-points-frame`, `conquest-hero-ready?` |
| Hero targeting | `conquest-hero-ai.gc` | `wf-hero-foe?` |
| KG and Metal Head attacks | `conquest-krew.gc` | `wf-kg-fire`, `wf-mh-shot` |
| Vehicle assignments | `conquest-hellcat-ai.gc` | `wf-bike-assign`, `conquest-city-hellcat-pick` |
| Guest Jak’s model | `conquest-coop-world.gc` | `conquest-coop-world-take-jak`, `conquest-coop-world-jak-frame` |
| Guest hit detection | `conquest-net.gc`, `conquest-city.gc` | `wf-net-player-gun?`, `conquest-city-net-shooter` |
| Remote vehicle movement | `conquest-coop-vehicles.gc` | `conquest-coop-vpose`, `wf-coop-ride-glide` |
| Guard Bike passenger and Hellcat gunner | `conquest-coop-vehicles.gc` | `conquest-coop-gunseat-ask`, `conquest-coop-gunseat-pos` |

## AI movement

Inside `levels/city/bombbot/`

| Change | File | Search for |
| --- | --- | --- |
| Market route and sight checks | `conquest-bombbot.gc` | `wf-bbot-market-step?`, `wf-bbot-visible?` |

Inside `levels/common/enemy/`

| Change | File | Search for |
| --- | --- | --- |
| Spydroid target recovery | `spydroid.gc` | `wf-spydroid-wait-over?` |
| Flamer hover height and ground checks | `conquest-flamer.gc` | `wf-flamer-hover-y`, `flamer-lava-method-197` |

## Audio

The `wfh-audio` steps in `game.gp` combine the files in `data/custom_assets/jak3/war-audio/` with the original Jak 3 banks. Keep those files with the matching compiler when you rebuild.

Work in a copy and rebuild after edits. For multiplayer, put the same changes on both PCs. If you change the network message format, update the sender, receiver and protocol version together. Test one capture as teammates and another as opponents.

[Back to War For Haven](README.md)
