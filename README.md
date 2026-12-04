# 9 to 5 Heroes

A cozy, slightly ironic 2D side-scrolling RPG for iPhone where your class is your day job.
Start as a Job Seeker in Grindstone City, fight everyday annoyances that came to life
(coffee-cup slimes, overdue homework, zombie interns), and climb your career ladder.

## Status

Version 0.4, a playable test build:

- Campus Quarter: Campus Square (town), Quad Lawn, Library Stacks, Dorm Hallway, Detention Room boss
- Choose your hero (Alex or Sam), levels 1 to 15+, Job Seeker to Waiter at level 10 (first step of the Actor career)
- Skills with skill points, stat points, gear with rarities, Upgrade Vouchers with a Loyalty Card
- Quests from NPCs, ropes to climb, Bus Tickets to return to town
- A music track for every map and a level-up jingle
- Saves progress in the browser (localStorage)

## Tech

- `index.html` holds the whole game, using [Phaser 3.90](https://phaser.io) from the jsDelivr CDN
- `assets/chars/` holds the character sprite sheets. The game recolors them for outfits and draws hats,
  tools and accessories on top. Monsters, buildings and backgrounds are still drawn in code.
- `assets/music/` holds the soundtrack (MP3). If it can't load, the game falls back to its built-in synth music.
- Game logic (stats, combat, quests, menus) is plain JavaScript. Phaser handles rendering,
  animation, camera, particles and tweens. Menus and the HUD are HTML on top of the game.

## Run it

Serve the folder (for example `npx serve .` or `python3 -m http.server`) and open it in a browser or on a phone.
Opening `index.html` straight from disk works too, but the music may stay silent.
Controls: on-screen buttons on touch screens; arrows, Space (jump), Z (attack), A/S/D (skills),
Q/W (drinks), Up (talk, doors, ropes), I/K/J (bag, skills, stats) on a keyboard.

## Roadmap

1. Downtown district and the level 30 path choice (Screen Actor or Stage Actor)
2. The Sportsman job, then the other 4 jobs one per update
3. Real art from an artist, before release
4. Shop, boosts and the App Store release (wrapped as an iOS app)
5. Online features: player market, chat, trading

## Credits

- Characters: [Toon Characters 1](https://kenney.nl/assets/toon-characters-1) by Kenney, CC0
- Music: Komiku, CC0, from the [Free Music Archive](https://freemusicarchive.org/music/Komiku)

Details per file are in `assets/CREDITS.txt`.
