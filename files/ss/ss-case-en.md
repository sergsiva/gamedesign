## i
**Spaceship** is a session-based space adventure for 2–4 players in the Bridge Team Work genre, where players control a ship from a physical bridge room.
::space 8

![](ss-room1.jpg)![](ss-room2.jpg)

## My Role

Game Designer / Systems & UX Designer. I handled gameplay audits, reference and playtest analysis, and the design of role mechanics and their interaction logic.

## Task

Make each role's gameplay meaningful, readable, and replayable.

The game features 4 asymmetric roles that heavily depend on each other. Initially, their mechanics were not deeply thought out: there was a lack of understanding of exactly how the player makes decisions, what tools they need, and how those tools should feel in the game.

The goal was to rethink the core gameplay of each role (from action logic to controls), conduct a UX audit, and propose solutions that would make the game understandable for casual players, preserve asymmetry, and improve retention metrics (Retention, NPS, CSAT).

## What I Did
::space 24
**Analytics and Research**

- Analyzed genre references (Star Trek: Bridge Crew, Homeworld, Star Citizen, Eve Echoes, etc.) to understand how the problem of 3D space orientation is solved and how to implement these reference solutions into the mechanics and gameplay between roles.
- Conducted target audience analysis (casual vs. midcore players), justifying that mechanics should be intuitive but provide enough depth for midcore players.
- Formulated hypotheses on metric impact (NPS, Retention, CSAT, Churn rate) and verification methods (prototype testing, A/B testing).
::space 32

**Role "Scout"**

- Designed the 3D space orientation mechanic: initially, the 2D map did not convey the height of objects. I designed the logic of a spherical map with zoom and clickable objects to get information.
- Reworked the tool system: split the overloaded widget into 2 distinct mechanics (Scanning and Hacking) so the player clearly understands the difference between them.
- Formulated the complete User Flow: from requesting energy from the Coordinator to applying the invisibility field.

![Before: 2D map](ss-scout1.jpg)
![After: isometric 3D](ss-scout2.jpg)
*The flat map did not convey object height, the player saw a cluster of diamonds and lost orientation. First I thought about just adding zoom, but then realized that Homeworld (my favorite game) already has a great map mechanic with height lines to the plane. I replaced all diamonds with simplified 3D models of objects so the ship type could be read at a glance, without extra clicks.*
::space 32

**Role "Pilot"**

- Based on playtests, identified an ergonomics issue: controlling with the left hand was inconvenient since it is mostly occupied with the joystick. I designed a new logic for distributing micro-tasks and simplified controls.
- Designed a reduced spherical 3D map for navigation (its logic was later scaled to other roles).
- Reworked the navigation mechanic: replaced non-working 2D rulers with a vector cursor (showing direction and rotation force) and target marker arrows at the screen edges (ref — Everspace 2, No Man's Sky).
- Reworked the boost and hyperspace jump mechanic, moving it to a separate event at the end of the level so it wouldn't distract from piloting.

![Before](ss-pilot1.jpg)
![After](ss-pilot2.jpg)
![Playtest](ss-pilot3.jpg)
*First I wanted to keep only the arrows, but in the playtest players didn't understand how strongly they were rotating the ship. Later, a vector cursor was added. We bound a rotation weaken/strengthen button on the joystick. Subsequently, playtests showed the need to add auto-control. So under the hood, auto-aim was added for simplified controls and casualness, slightly scripted within the story line, which gave predictable game session results.*
*The third screenshot is from playtests.*
::space 32

**Role "Tactician"**

- Reworked the logic of using tools (Thermal Drill, Rockets, Turrets, Gravity Beam) and designed a draft energy visualization for each so the player understands exactly what they are controlling.
- Based on playtests, identified a disorientation issue: players were losing their target. I designed an auto-target lock mechanic (ref — Rebel Galaxy), where the cursor "sticks" to the target when aimed and detaches on sharp movement. 3 activation options were proposed for testing. The choice fell on...
- Added target navigation and turret visibility zone display on the map.
![Before](ss-tactic1.jpg)
![After](ss-tactic2.jpg)
![Playtest](ss-tactic3.jpg)
*Joystick aiming turned out to be too precise and slow. As with the Pilot, the same configs were applied, plus auto-target lock with cursor sticking and lead prediction. Additionally, I added turret visibility zones directly on the map and crosshair so the Tactician can see if they can reach the target.*
*The third screenshot is from playtests.*
::space 32

**Role "Coordinator"**

- Reworked the role's core mechanic — energy distribution. The initial widget was overloaded, and the "expand" button covered the screen during combat.
- Designed new logic: moved all important information to the main widget, replaced the "expand" button with an interactive element featuring an energy request log, and added quick access to emergency repair.
- Designed a full-screen tactical map for coordinating team actions (with zoom gestures and clickable objects).
![Before](ss-coordinator1.jpg)
![After: Dashboard](ss-coordinator2.jpg)
![After: Map](ss-coordinator3.jpg)
![Playtests](ss-coordinator4.jpg)
*First I thought about just increasing the energy control UI, but in the playtest I realized the problem wasn't size but hierarchy and mechanic metaphors. The player simply didn't understand where to click. So together with the UI designer, we developed a system of visual elements for each mechanic that immediately forms a readable image of the tool, so the player understands where to click.*
*The entire visual was duplicated, which simplified players' understanding of the game mechanics.*

*The third screenshot is from playtests.*
::space 32

## Result

- **Mechanics of all 4 roles reworked:** gameplay is no longer overloaded or a set of incomprehensible buttons; each role now has a clear decision-making and team interaction logic.
- **Lower entry barrier:** by moving key tools to the main widgets and improving visual hierarchy, players find it easier to understand their tasks. Onboarding time has been reduced.
- **Enhanced team interaction:** new mechanics (3D map, auto-target lock, energy request log) help players read the ship's state and coordinate faster.
- **Product metrics justified:** proposals are aimed at growing NPS, Retention, and CSAT and reducing Churn rate, with established verification methods (prototyping, A/B testing).

*NPS (Net Promoter Score) — Consumer loyalty index. How likely are players to recommend the game to a friend?*
*CSAT (Customer Satisfaction Score) — Customer satisfaction rating. How satisfied are players with the game/update?*