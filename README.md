# Legends of Vale — Monster Adventure

A static browser game for GitHub Pages, in the same spirit as the Battleship / soccer / VerySmart games: plain HTML, CSS, and JavaScript, no server and no build step.

Explore a violet-crystal valley of six labeled habitats — Grasslands, Lake & Wetlands, Desert (dunes and cacti), Icy Mountains (snow peaks), Plains, and Crystal Forest — and meet 400 original wild creatures roaming in the open, each in its own habitat — common, uncommon, and rare species, plus 4 legendaries (Solmane, Lunastag, Terralith, Tempestrix) that appear rarely with a gold ring, and 2 mythicals (Prismira, Chronowisp) waiting at the Mythic Shrine in the northeast crystal cave. Battle with type matchups, catch a team of six, track seen/caught in the Creature Dex, level up and evolve partners, heal at the Heal Center, buy Violet Orbs, Potions, Great/Ultra Orbs, Super Potions, Revives, Rare Candies, Repels, Escape Ropes and 8 evolution stones (Fire, Grass, Water, Thunder, Ice, Moon, Earth, Sky) at town stores, visit six towns (Meadowbrook, Lakeside, Savanna, Dunehaven, Crystal Town, Frostpeak), each with a Heal Center and a gym leader with a 3-creature team and a badge to earn, defeat trainers for coins (180–700 for a first win, 40% on rematches; rare/legendary/mythical wins pay bonuses), watch your coin counter in the HUD, and challenge Academy Leader Vera for the Violet Badge. A rare Morphkit fox roams the Grasslands and Plains and evolves 9 ways with evolution stones (including the Fairy Stone into Ribbomane); Petalune also evolves with a Fairy Stone into Bloomfae.

Visuals: smooth follow camera, sunlight and drifting cloud shadows, animated lake water, biome weather particles (snow, sand, sparkles, leaves), shaded trees/buildings/creatures, an animated trainer, and battle backdrops with attack lunges.

The Dex holds 400 species with search, and your trainer wears a violet academy uniform (white shirt, violet tie and blazer trim, grey shorts, hat and backpack) with a walking animation.

Views: Behind-the-person 3D Person view by default, with Side and top-down Map views from the View button. The map is 28800x19200 (each section about 10,000 steps across) with 84+ roaming creatures. Rare outbreaks gather a group of one species in a biome (creature picture with a faint red beast sign on the minimap and whole map); every wild creature has a 1-in-400 chance to be shiny with alternate colors and sparkles.

31 hand-designed valley favorites roam the biomes — Leafmew, Embercroc, Quacklet, Voltil, Grinshade, Sylphine, Prismwing, Bubblebun and legendaries Pyrodrake, Voltisaur and Moonwing — alongside the generated species.

Page two favorites include Violetknight and Emberknight, Serpental, Aurawolf, Illufox, Ragdoll, Arcanemane and Cloudwing.

Final-page legends include Mossnail, Snowleopard, Vesseldeer and Flamefish. At the start you also choose a ride partner, Pyrodrake or Voltisaur, and can mount it anytime with the Ride button for a speed boost.

Story mode: the day before the academy a mysterious dragon loses its powers, eats your mom's sandwich and becomes your ride partner. Principal Cleve starts the adventure, Professor Turo calls your floating phone, and with Aven you defeat seven Titan bosses for the 7 Herba Mystica to restore Sprint, Glide, Climb, Swim, High Jump, Ice Skate and Lightning Dash — then battle the opposite dragon to unlock Battle Mode.

After Principal Cleve's speech you choose to adventure first with Aven (Titan/Herba Mystica story) or Nemo (gym battle story) — both stories stay playable either way.

Battle Mode also grants flying: jump off anywhere and never land, soaring over everything. Each Herba Mystica, Aven makes a sandwich picnic that restores a power and heals your team.

Aven shares every sandwich with his sick partner Bramblefang, who recovers a little with each Herba Mystica and is fully healed after all seven. Nemo asks you for a battle every time you meet her, and her team levels up with your badges.

Your training level starts at 10 and rises by 10 for every gym leader you beat, all the way to 100. A creature above your training level shakes its head and refuses to attack. Max creature level is 100.

Penny, a shy girl with Morphkit and all its evolutions, asks you to raid nine Team Star bases of different types: defeat 20 creatures in 5 minutes at each base, then fight the boss. Beat every boss to learn Penny's secret and battle her.

Every Heal Center has a Nurse Joy: give her your orbs and she heals the creatures inside on her healing machine.

Complete every story (Aven, Nemo and Penny) to unlock Area Zero at the center of the map, where legendaries live that you can only get there. Learn the truth about Professor Turo, then defeat the shiny Psygen at the crater core — it is auto-caught, and you complete the game.

Area Zero legendaries include Originova, Abyssorca, Terradon, Eternadrake and Ozonova.

The game opens in behind-the-person 3D view so you can see your trainer moving; tap View to switch to Side or Map.

Press M (or ☰ Menu) for the slide menu: Bag items, Boxes of caught creatures, Pokédex, and your six-creature Battle Team. Catch every creature including Area Zero legendaries to earn the Shiny Charm (shinies 1 in 300 instead of 1 in 400).

Creatures are drawn with bold outlines, cel shading, pattern markings and big colored-iris eyes.

Your character is small, the same size as trainers in the wild. Press 🗺 Map to see the whole map and fly to any Heal Center you have reached.

Battles cover the whole screen, sky-and-grass battlefield with big creatures.

Bump a trainer and they ask if you want to battle; bump a wild creature and battle starts at once. Catch with Violet/Great/Ultra Balls (chance shown on the button); the 100% Master Ball is very rare, given only when you finish the game.

Battle scene: your creature big front-left, enemy across an arena circle, background matches where you met it (desert, snow, lake, crystal, town, Area Zero).

Battle controls: three buttons — Battle (4 moves), Catch (choose a ball; chance depends on ball, level and HP left, chances raised), Run (70% escape). Walking is slow and calm; riding is faster.

XP/levels/evolution: defeating creatures grants XP, level up to 100, evolve at special levels (Voltil -> Raivolt at Lv.50; starters Lv.16; others Lv.30 and Lv.55). At a Heal Center, Buy Moves discs with coins and teach them to your team.

## Play

Open `index.html` in a browser, or serve the folder with any static host (for example GitHub Pages from the `main` branch root).

- Move: WASD / arrow keys / on-screen pad
- Sprint: Shift or the Sprint button
- Talk / battle a nearby trainer: E, Space, or the Talk / Battle button
- Wild battles start by walking into a roaming creature
- Progress saves in the browser's local storage on that device

## Originality note

Violet Vale is an original creature-collecting adventure inspired by open-world monster RPGs. All creature names, art, places, and text in this repo are original. It is not affiliated with or endorsed by Nintendo, Game Freak, Creatures Inc., or The Pokémon Company, and it contains no Pokémon names, artwork, music, or other assets.

## License

MIT — see `LICENSE`.

- **201 TM move discs** (from the player's TM screenshots): most sold for coins at Heal Centers; the strongest (power 80+, up to Giga Impact/Hyper Beam 150) are trainer/ground-only — beat trainers (first win guaranteed, rematches 30%) or pick up 60 shining discs scattered on the ground, then teach free.

- **Recoil + status conditions**: Brave Bird/Flare Blitz/Double-Edge recoil 1/3, Takedown Rush/Wild Charge 1/4. Burn/poison chip HP each turn, paralysis can stop a move, confusion can cause self-hits; Nurse Joy cures all.

- **Academy teacher rooms** (🎓 Classes at Violet Academy): Math (Ms. Digit), Nursing (Ms. Mend), Biology (Dr. Fern), Art (Ms. Palette), Physical Training (Coach Dash), Cooking (Chef Basil), History (Mr. Chronicle), Music (Ms. Melody). Each room has a 3-question test: 40 coins per correct answer, perfect score wins a prize item.

Academy: inside Legends of Vale Academy (🎓 Classes) are eight teacher rooms (Math, Nurse, Biology, Art, Physical Training, Cooking with Chef Basil, History, Music) with 3-question tests paying coins and prizes, an Academy Tournament battling all eight teachers for lots of coins, and — after earning all 6 gym badges — the Elite Four (Rika, Poppy, Larry, Hassel) and Champion Geeta; beat her to be named Champion. Area Zero unlocks only after finishing every story: Aven (7 Titans + Battle Mode), Nemo (Champion), and Penny.

The whole map and minimap are drawn as an island: ocean all around, snowy mountains in the north, a big lake in the northwest, desert in the west, the dark Area Zero crater in the center, and the Academy just south of the crater.

Crystalize: visit Principal Cleve in his room at the Academy to receive the Tera Ball. Once per battle, press Crystalize and your creature becomes a crystal of its own type: +25% HP, higher Attack and Defence, and moves of its crystal type hit 20% harder.

Battle move buttons show the move's type icon and color plus how effective it is against the enemy: Super effective, Effective, Not very effective, or No effect, using the full type weakness chart.

Choose boy or girl at the start (the girl has a braid); your uniform matches your ride: Pyrodrake = orange Scarlet uniform with blue hat, Voltisaur = violet uniform with grey hat. Morphkit's nine evolutions never appear in the wild or in outbreaks: catch Morphkit and use an evolution stone.

Riding: you sit on your ride dragon's back on a saddle, legs bent over its side, holding on while it gallops with dust puffs behind. Pyrodrake has a spinning star wheel; Voltisaur has a glowing energy ring.

Walking and running use a realistic stride cycle: bent knees, lifted feet showing shoe soles, pumping arms, swaying hips and shoulders, bouncing backpack, and dust puffs. Sprint for a faster run with forward lean.

The ride dragon is smooth with no spikes, has two wheels (front and back; star wheels for Pyrodrake, glowing energy rings for Voltisaur) with fenders, and a big saddle with backrest, strap and rein.
