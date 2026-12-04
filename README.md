# 9 to 5 Heroes

A cozy, slightly ironic 2D side-scrolling RPG for iPhone where your class is your day job.
Start as a Job Seeker in Grindstone City, fight everyday annoyances that came to life
(coffee-cup slimes, overdue homework, zombie interns), and climb your career ladder.

## Status

Version 0.3, a playable test build:

- Campus Quarter: Campus Square (town), Quad Lawn, Library Stacks, Dorm Hallway, Detention Room boss
- Levels 1 to 15+, Job Seeker to Waiter at level 10 (first step of the Actor career)
- Skills with skill points, stat points, gear with rarities, Upgrade Vouchers with a Loyalty Card
- Quests from NPCs, ropes to climb, Bus Tickets to return to town, background music
- Saves progress in the browser (localStorage)

## Tech

- One file: `index.html`, using [Phaser 3.90](https://phaser.io) from the jsDelivr CDN
- Art is drawn in code (canvas) and baked into sprite sheets at start-up, so there are no image files yet
- Game logic (stats, combat, quests, menus) is plain JavaScript. Phaser handles rendering,
  animation, camera, particles and tweens. Menus and the HUD are HTML on top of the game.

## Run it

Open `index.html` in a browser, or serve the folder (for example `npx serve .`) and open it on a phone.
Controls: on-screen buttons on touch screens; arrows, Space (jump), Z (attack), A/S/D (skills),
Q/W (drinks), Up (talk, doors, ropes), I/K/J (bag, skills, stats) on a keyboard.

## Roadmap

1. Downtown district and the level 30 path choice (Screen Actor or Stage Actor)
2. The Sportsman job, then the other 4 jobs one per update
3. Real art from an artist, before release
4. Shop, boosts and the App Store release (wrapped as an iOS app)
5. Online features: player market, chat, trading
