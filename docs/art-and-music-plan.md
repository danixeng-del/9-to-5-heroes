# 9 to 5 Heroes: art and music asset list

Working list of every sprite and song the game needs right now (v0.3 content), with prompts for AI tools.
Written 2026-12-04. Never name MapleStory or any other game or artist in a prompt: describe the look instead.

## 1. Style rules (use for every art prompt)

- Look: cute chibi pixel art, side view, big head and small body (about 2.5 heads tall), soft 2-3 tone shading,
  dark brown outline (not black), bright cheerful pastel palette, cozy slice-of-life city, light from the top left.
- Sizes: characters and normal monsters on a 64x64 canvas (hero about 48 px tall); bosses 128x128;
  item icons 32x32; ground and platform tiles 32x32; backgrounds 384x216 per layer (wider layers tile sideways).
- Transparent background for everything except backgrounds.
- Every animated sprite: same character in every frame, facing right (the game mirrors it for left).
- No text or letters on sprites (the game mirrors sprites, which flips letters).
- Style anchor sentence, start every prompt with it:
  "cute chibi pixel art game sprite, side view, facing right, soft shading, dark brown outline, bright pastel colors, transparent background"

## 2. Characters

| Asset | Prompt (after the style anchor) | Animations (frames) |
|---|---|---|
| Hero, Job Seeker | young adult with messy brown hair, oversized blue-gray hoodie, jeans, flip-flops, hopeful smile | idle 4, walk 8, jump 2, swing attack 3, climb rope 4, hurt 1, knocked out 3 |
| Hero, Waiter | same young adult, crisp black waiter vest over white shirt, red bow tie, black waiter cap, holds a round silver tray | same as above, plus throw 3 (for Plate Toss) and spin 4 (for Tray Spin) |
| Manager Rosa | restaurant manager woman, red blazer, auburn hair bun, clipboard, strict but kind | idle 4, talk 2 |
| Benny, Campus Store | shopkeeper, green apron and green cap, black hair, cheerful, holding a paper bag | idle 4, talk 2 |
| Professor Plum | old professor, purple cardigan, white hair, round glasses, holding a book | idle 4, talk 2 |
| Janitor Joe | janitor, blue overalls, orange cap, brown mustache, holding a mop | idle 4, talk 2 |

Equipment note: AI tools make whole-body sprites, not separate clothing layers. Plan: the body sprite shows the job outfit;
hats are separate small sprites drawn on top of the head; tools (tray, umbrella, newspaper) are separate sprites held in the hand.

## 3. Monsters (64x64 unless noted)

| Monster | Prompt | Animations |
|---|---|---|
| Coffee Cup Slime | a living paper coffee cup slime with a plastic lid, coffee dripping, sleepy eyes, bounces | move 6, hit 1, die 4 |
| Lovesick Pigeon | a chubby gray city pigeon with pink blush and heart-shaped eyes, flapping | fly 6, hit 1, die 4 |
| Overdue Homework | a floating crumpled homework sheet with angry eyes and red pen scribbles, flutters | float 6, hit 1, die 4 |
| Late Library Book | a grumpy old hardcover book that walks on its open pages, bookmark tongue | walk 6, hit 1, die 4 |
| Zombie Intern | a pale green zombie office intern with a loose tie and coffee-stained shirt, shuffling, lanyard badge | walk 6, attack 3, hit 1, die 4 |
| Pizza Box Mimic | a cardboard pizza box monster that opens like a mouth, pizza slice tongue, small legs | walk 6, bite 3, hit 1, die 4 |
| Angry Alarm Clock | a red twin-bell alarm clock with angry face and little legs, ringing and shaking | walk 6, ring attack 3, hit 1, die 4 |
| The Dean of Detention (boss, 128x128) | a huge stern school dean in a dark gown and mortarboard hat, giant ruler, thick eyebrows | idle 4, walk 6, ruler slam 4, summon 4, hit 1, die 6 |

## 4. Effects (64x64, 4 to 6 frames)

Plate toss (spinning white plate), tray spin (silver swoosh circle), hit spark (yellow star burst), critical hit (bigger orange burst),
level up (golden light column with stars), coin pickup sparkle, item drop glow, portal swirl (blue), dust puff (landing).

## 5. Item icons (32x32)

Coin, Coffee, Energy Drink, Basic Voucher, Premium Voucher, Golden Voucher, Bus Ticket,
Rolled-up Newspaper, Broken Umbrella, Plastic Tray, Silver Serving Tray, Paper Party Hat, Backwards Cap, Waiter's Cap,
Old Hoodie, Thrift-Store Blazer, Crisp Waiter Vest, Flip-Flops, Squeaky Sneakers, Non-Slip Work Shoes.

## 6. Maps: tiles and backgrounds

Each map: ground tileset (32x32, grass or floor top + dirt or wall below), floating platform (left end, middle, right end),
and 3 background layers (far, middle, near).

| Map | Ground and platforms | Background layers |
|---|---|---|
| Campus Square (town) | stone plaza tiles, wooden bench platforms | far: soft blue sky with clouds; middle: university buildings with clock tower; near: lamp posts, trees, café awning |
| Quad Lawn | green grass on brown soil, hedge platforms | far: sky and distant city skyline; middle: rolling hills with campus buildings; near: big trees and flower beds |
| Library Stacks | dark wood floor, bookshelf-top platforms | far: tall arched windows with warm light; middle: endless bookshelves; near: reading lamps and stacked books |
| Dorm Hallway | worn carpet, laundry-basket and bunk-bed platforms | far: hallway wall with posters (no words); middle: doors with doorknob signs; near: pizza boxes, sneakers, sock piles |
| Detention Room (boss) | classroom tiles, school-desk platforms | far: big chalkboard (scribbles, no words); middle: rows of desks; near: hanging lamps |

Shared: rope (vertical, 32 px wide tile), portal arch, sign post.

## 7. Music (instrumental, about 90 to 120 seconds, made to loop)

Prompts are tool-neutral (work in ElevenLabs Music or Suno). Ask for "instrumental, no vocals".

| Track | Prompt |
|---|---|
| Title screen | Hopeful, sparkly opening theme for a cute 2D RPG about everyday jobs. Glockenspiel and piano melody, warm strings, light drums building up, major key, 100 BPM, instrumental, no vocals, loops smoothly. |
| Campus Square (town) | Cozy, cheerful town theme. Bouncy pizzicato strings, glockenspiel, acoustic guitar, soft shaker, a whistle-like flute hook, relaxed and welcoming, major key, 105 BPM, instrumental, no vocals, loops smoothly. |
| Quad Lawn | Sunny, adventurous field theme. Playful flute melody, ukulele strumming, light marching snare, handclaps, bright and energetic, major key, 120 BPM, instrumental, no vocals, loops smoothly. |
| Library Stacks | Mysterious but cute library theme. Music box and celesta melody, soft harp, pizzicato bass, a sneaky bassoon, a little spooky and playful, minor key turning hopeful, 92 BPM, instrumental, no vocals, loops smoothly. |
| Dorm Hallway | Funky, late-night dorm theme. Slap bass, electric piano, brushed drums, a lazy saxophone hook, fun and chill, 104 BPM, instrumental, no vocals, loops smoothly. |
| Detention Room (boss) | Comedic, dramatic boss battle. Fast staccato strings, brass stabs, timpani, a school-bell motif, tense but silly, minor key, 150 BPM, instrumental, no vocals, loops smoothly. |

Short jingles (2 to 6 seconds, no loop): level up (bright rising chime), job advancement (short triumphant fanfare),
quest complete (cheerful "ta-da"), knocked out (sad trombone wah-wah, gentle), item upgrade success (sparkle), upgrade fail (soft "bonk").

## 8. How it goes into the game

Sprite sheets load with Phaser's spritesheet loader instead of the canvas drawings (one file per character or monster).
Songs are MP3 or OGG files that loop; jingles play over the song. Files live next to index.html in the repository.
