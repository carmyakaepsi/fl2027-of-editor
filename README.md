# Epsi Football Editor — Beta 1.0.64

*Formerly "FL2027 OF Editor By Epsi".* A full editor for **PES 2021** and **SP Football Life 2027**, and for patches built on them such as the FL Mod Studio gigapack. It works on:
- the option file (`EDIT00000000`);
- the game database files: `Player.bin`, `Team.bin`, `Coach.bin`, `PlayerAssignment.bin`, `Tactics.bin`, `TacticsFormation.bin`, `Competition.bin` and `CompetitionEntry.bin`;
- the Master League (`ML00000000`) and League (`LG00000000`) saves.

Everything runs on your own PC. No installation, no account, nothing is uploaded.

**[⬇ Download the latest version](../../releases/latest)** (Windows and Linux in one zip) · [Changelog](CHANGELOG.md) · [Report a problem](../../issues) · [☕ Support Epsi](https://ko-fi.com/epsiedits)

| Kits | Stadium Builder | Scout DB |
|---|---|---|
| ![Kits](docs/img/kits.png) | ![Stadium Builder](docs/img/stadium-builder.png) | ![Scout DB](docs/img/scout-db.png) |

Not affiliated with or endorsed by Konami, the SmokePatch team or FL Mod Studio. "PES" and "Football Life" are used only to say which games it works with.

> **Beta.** Every file the editor writes is checked by reading it back. How the game reacts has been confirmed for the option-file tools and for most of the Master League tools. Features marked **EXPERIMENTAL** in the program have not been confirmed in the game yet: the database modes, database league swaps, and the season change after matches written by the editor. **Keep copies of your files**, and try new things on one team, a few players or a test career first. The list is in [What is confirmed in the game](#what-is-confirmed-in-the-game).

---

## Quick start

1. Run `Epsi Football Editor Beta 1.0.64.exe`.
2. Click **Load files** and select your files together, or drag them onto the window:

   | File | Where it is | Needed for |
   |---|---|---|
   | `EDIT00000000` | `Documents\KONAMI\eFootball PES 2021 SEASON UPDATE\<id>\save\` | the option-file tools (not needed in *game database only* mode) |
   | `Player.bin` | the patch's database folder (see below) | reading every player in the game |
   | `PlayerAppearance.bin` | same place as `Player.bin`, if your patch has it | keeping a player's look when you start editing them |
   | `ML00000000` | same folder as the EDIT file | Master League |

3. Make your changes. Every change is listed in the **Log** tab.
4. Save:
   - **Save as…** for the option file;
   - **💾 Save ML** for a career;
   - **🗄 Save database files** for the database.

**Link save folder** (📁): pick the game's save folder once, also before opening anything. The editor opens the `EDIT00000000` in it, then writes there directly and keeps backups for you (see [Backups](#backups)). With the exe, you can instead type the folder's path in **Profiles…**: the exe then opens it by itself at every start, without asking for permission again.

**Profiles** (👤, top bar): a profile remembers the game, the mode, the start tab, the theme and the folders (with the exe: their paths, kept in `%APPDATA%\Epsi Football Editor\profiles.json`). **▶ Resume** opens them all at once. The mode a profile starts in changes only in **Profiles…**, not when you pick another mode in the menu. Profiles can be exported and imported.

**Themes** (top bar): Dark, Light, Dark & gold, and **▶ Classic (edit menu)** — the sections in a menu down the left, the name of the section in a strip, a help line at the bottom, in the style of the edit menus of the 2000s football games (an original look).

The save keys of FL2027 and PES 2021 are built in and the game is detected automatically. Use the **Game** selector next to *Load files* to force one, or to load a custom 64-byte key file for another patch.

**First launch on Windows:** the program is not code-signed, so SmartScreen may show "Windows protected your PC". Choose *More info → Run anyway*. Some antivirus programs flag unsigned programs too. The window closes the program automatically about 20 seconds after you close it.

---

## Linux (experimental, not tested on a real Linux desktop yet)
The same zip holds `epsi-football-editor-<version>` for Linux (x86-64, no dependencies) next to the Windows exe. It is the same editor as the Windows exe; only the small program that serves it differs.
1. Make it executable once:
   `chmod +x epsi-football-editor-<version>`
2. Run it from a terminal:
   `./epsi-football-editor-<version>`
   It opens the editor in the default browser (`xdg-open`). If no browser opens, open `http://127.0.0.1:27622` yourself.
3. The game runs under Proton/Wine, so its folders are inside the Steam prefix, for example `~/.steam/steam/steamapps/compatdata/<game id>/pfx/drive_c/users/steamuser/Documents/…` for the save folder. Paste those paths in **Profiles › Paths**.
4. Profiles are kept in `~/.config/Epsi Football Editor/profiles.json`.

Please report what does not work on Linux, with the distribution and the browser you use.

## Three modes (Mode menu, top right)

| Mode | What changes |
|---|---|
| **Option file** | Everything goes into `EDIT00000000`. This is the classic way, and the game uses the option file first. |
| **Option file + game database** *(experimental)* | The database files are written too, for what the option file cannot hold: database-only teams, more than 30,000 players, line-ups of teams that are not in the option file. |
| **Game database only** *(experimental)* | No option file at all. Every change goes straight into the database files. The option-file tools (Plan Library, Call-ups, Managers, Match Sim, League mode) are hidden. |

### The database folder
**📂 Database folder** reads every database file of a folder at once. **🗄 Save database files** then writes back into that same folder:
- the first time a file is written, its original is kept as `<name>.bak`;
- the list of what changed (players, teams, coaches, with what and when) is written to `Epsi_Football_Editor_changes.json`.

**Sider users:** open the addon's `common` folder, `SiderAddons\livecpk\<addon>\common`. The editor reads the database files from `etc\pesdb` and PlayerAppearance.bin from `character0\model\character\appearance`; the `pesdb` folder itself works too, without the appearance. For each file, Sider uses the first `cpk.root` of `sider.ini` that holds it, so open that addon's folder. A patch update overwrites these files, and with them your changes.

**📦 Patch rebuilds (FL Mod Studio).** A tool that rebuilds the patch writes its own database files over the editor's changes. At every save the editor also writes `Epsi_Football_Editor_patch.json`, which holds only what it changed. When the folder is opened after a rebuild, the editor offers to apply those changes again on top of the new files; the rebuild's own updates stay. Keep a copy of that file outside the folder too.

**What changed (DB ✎).** The database files have no "modified" mark of their own. When a folder is opened, the editor reads its change list and compares every file with its `.bak`. Every player or team that differs is marked **DB ✎**, and the reason shows on hover. In the Database tab, the filter *Changed in the database files* lists them, and **Export list** saves them. To compare with any older copy of a file, use **🔍 Compare with older files…**.

---

## What you can do

### Squads
There are two sections: **Option file** and **Database**.

**Option file**
- Browse **Clubs → league → team**, **National** teams, **Other** teams, and the **Ladder**. The Ladder ranks teams by Team / DEF / MID / ATK rating.
- Edit the team name, short name, stadium name, manager, three rival teams, two team colours and four banner texts.
- Sign, transfer and release players, and change shirt numbers.
- **Injured / Out of squad** flag. **Adjust squad %**, **Manager effect**, **⚽ Scout DB for this squad**.

**📋 Real players from Transfermarkt** is on every team page, in both sections. It is meant for patch teams with invented players. Paste the real club's Transfermarkt squad page, and each real player takes the place of one squad player: name, shirt name, age, nationality, registered position and number. The pairs are chosen so that the abilities fit the real roles, and you can change them by hand. Optionally, a first indicative **overall from the market value and age** is set. For players with no market value, it comes from a **level** you choose for the squad (Serie A 78 … Promozione 49). Players found in the Scout DB can bring their own abilities. Squad places left over can get made-up names of the team's country.

**Database**
- Every team of `Team.bin`, by country and by league.
- The same layout as the option file:
  - team name, short name and manager (change or rename it in `Coach.bin`);
  - the squad with role (starter, bench, reserve, captain C, penalty taker PK), numbers, sign, transfer and release;
  - Adjust %, Scout DB and ⚡ Auto line-up.
- **Home stadium** and **country** of the team. The list shows the game's stadiums, with the teams that play in each. Colours, rivals and banners are not in `Team.bin`.
- **＋ New player** *(experimental)*: a new player in `Player.bin` with the ID you choose. Use a facepack's ID to get that player's face.
- **⚡ Auto line-up · all database teams** picks the best eleven, bench, captain and penalty taker for every database squad, each on its own formation.

### Game Plan
There are two sections: **Option file** and **Database**.

**Option file**
- A virtual pitch with ratings shown in the role each player plays. Substitutions by clicking.
- Three presets, fluid formation, team instructions.
- 21 formations and 34 historical game plans.
- `.PES2021_tactics` import and export.
- **Auto line-up**, for one team or for all teams at once, and **set pieces & captain**.

**Database**
- The team's formation from `TacticsFormation.bin` (three phases, two tactics) and its eleven from `PlayerAssignment.bin`. Places 1–11 are the starters, on the slots of the formation; 12–23 are the bench.
- Swap players by clicking. Change a place's role and position, or set a whole formation.
- Captain, penalty taker and four set-piece flags. Which flag is which free kick or corner is not settled yet: *experimental*.
- The team instructions of `Tactics.bin`.

### Transfers
- Two teams side by side: move a player either way, swap two players, release, or sign a free agent.
- **Write transfers to** chooses *Option file*, *Database* or *Both*. *Both* changes each side where the team exists, so the option file and the database stay in step.
- **📋 From Transfermarkt** reads a pasted Transfermarkt transfers page.

### Database (all players)
- Every player in the game, with filters by name, position, nationality, league, free agents, *changed in the database files*, and any ability value.
- **Ladders** by any field. **Potential** is the editor's estimate of the best rating a player will reach.
- **Create player** (experimental). **⋯ More › Export as paste text** saves the list as paste text.

### Player page
- **Option-file players:** everything is editable:
  - names, nationality, body and foot;
  - positions on a clickable map;
  - the 25 abilities, weak foot, form and injury resistance;
  - reputation, playing style, skills and COM styles;
  - attitude, commentary, motions and celebrations;
  - the look, if `PlayerAppearance.bin` is loaded.
- **Database players:** everything read from `Player.bin` is shown: abilities, skills, COM styles, weak foot, form, injury resistance, attitude, reputation, style and playable positions. In a database mode the same fields are editable **straight in Player.bin**. **Edit in the option file instead** makes a modified copy in the EDIT file.
- **Quick adjust %**, **Forecast** (five seasons), **⬇ Import** (Scout DB, Transfermarkt, the text of a player page, or stats pasted from the clipboard).

### Scout DB by Epsi
About 142,000 players rated on the scale of PES with **Epsi's own conversion**:
- abilities, positions, weak foot, form, injury resistance, reputation and an estimated playing style;
- all on **one ladder**, from the fifth tier to the top, so clubs of any league can be compared.

Players are matched to the game **by name only**. *Automatic* imports the unique exact names. *Manual* lets you check every match.

You can import one player, a filtered list, a team, a league or everything. In the database modes, players can go **straight into Player.bin**, with no 30,000-player limit.

The ratings are estimates, not values of PES or Football Life. The playing style and the B positions are the least certain.

### Call-ups, Global Adjust, Managers
- **Call-ups:** national team squads, auto call-up by position quota.
- **Global Adjust:** change abilities for many players at once. Choose who, what and how, with a preview before anything is written. It works on database leagues and teams too, straight into Player.bin.
- **Managers:** names, nationality and manager attributes. The attributes are the editor's own data, used by the manager effect and the Match Sim.

### Leagues and Competitions
- **Leagues, option file:** swap two teams between leagues.
- **Leagues, database** *(experimental)*: the leagues of the database, grouped as a league slot plus a country (the way the patch uses its slots). Swapping two teams of different league slots writes `CompetitionEntry.bin`.
- **Competitions & Stadiums:**
  - option file: rename the competitions and stadiums stored in the EDIT file;
  - database: read-only list of the `Competition.bin` slots, with their internal names, teams entered and the countries using them. The names shown on screen are not in that file.

### Master League
Load a career save (`ML00000000`) together with the other files, or on its own.

**Overview**
- A dashboard of your club and the season: standings, results, top scorers, assists and ratings of every competition.
- The ML page opens on your club.

**Sections:** 🏠 Overview, 👥 Squads, 📊 Season stats, 🏟 Clubs, 🏆 Competitions, 📅 Calendar, 🔁 Transfers, 👔 Managers, 🔎 Market & scouting. Club names lead to the club, player names to the player.
- **Match view:** click a score to see the match as stored in the save: the two line-ups with goals, assists, minutes and match ratings, scorers, best rating. CPU matches too (the game keeps their eleven starters only); your club's matches also have the substitutes when the game stored them.
- **Transfers:** the moves of the career (transfers, loans, free signings, released, new players; renewals on request) with filters and CSV. They are worked out from your club now against the club in the game database, dated by the contract start: **fees are not known**, and the database must be loaded for the clubs the players came from.
- **New transfer:** fee, salary and contract end; salary and contract are written to the save, the fee is kept by the editor (the budget of your club is read, not changed).
- **Transfer windows:** 1 July – 31 August and 1 – 31 January; a player moves at most once a window. Summer is for rebuilding: 4–6 signings per club (Elite 5–6). January is for strengthening: 1–2 signings, no big moves (a fifth of the budget at most, no player well above the squad, no bets on young talents, regulars rarely sold); clubs doing worse than their strength says get 2 and may reach a bit further, the leaders 0–1. Signings are measured against the buying club's level (average OVR of its best 18, shown next to the player's): each window a club makes one or two marquee signings (4+ above its level; Elite 2–3; in January only clubs in trouble), a couple of regular ones, a young prospect, and the rest are squad fillers; each move is labelled Marquee, Regular, Prospect, Squad filler, Replacement (in the line of a player the club loses) or Disappointing (4+ below the player who left). Performance counts (players with 8+ rated matches, against the rating expected for their OVR): an overperformer is bought even below a club's level (type Overperformer), an underperformer is let go by his club at a lower price. A player who joined his club in the last window stays at least one more, and nobody goes back to a club he left in the last two years (the history is the editor's transfer book plus the moves of the game found in the save, with the database loaded). Clubs do not strengthen a direct rival: strong players rarely move between clubs of the same league and level (never out of an Elite club), and players of 90+ go only to Elite clubs. A club holds at most 40 players under contract (loans out included): a full club first sells its weakest players to clubs where they fit, or releases them, then signs. Proposals are applied only with the window open; moves by hand outside it ask first.
- **🤖 Proposed transfers** (Market): moves between CPU clubs proposed by the editor's rules — rich clubs and the Premier League buy the best and the young talents, small clubs take free agents and cheap experienced players — to tick and apply. Wealth and budgets are estimates.
  **Fluidity** sets how much players change tier (both ways); in **Club ladder** you flag the tier of any club yourself, by league, and export or import the flags.
- **Season stats:** every player who played, with OVR, matches, goals, assists, average rating and **Form** (his average rating minus the average of players with the same OVR and position group in the save); filters, sorting, CSV.
- **Market & scouting:** every player of the save, free agents too, with OVR, season numbers, salary and contract end; filters by position, age, OVR, rating, club and contract end.
  - Estimates of the editor next to them: **market value** as the game shows it (fitted on values read in the game from OVR, age, reputation and position: about ±20%, rough under 23), **salary** a player of that OVR and age earns in your save, **💰 your budget** (typed by you: the save's is not read yet) and the **chance of a deal, 0–3 stars** (budget, salary, strength of his club against yours, his place in it, contract, age). The game stores no market value and its transfer rule is not known. The player page also shows whether the contract has a **release clause** (read from the save) and an estimated release cost.
- **🔬 Match analysis**: the game's own statistics of your club (possession, shots, passes, goals by minute, numbers of each player) and its money (transfer and wage budget). Read only; worked out on one career, and shown only when the numbers agree with the rest of the save.
- **🎭 Vary motions** (Database tab › ⋯ More, database modes): gives the players of the current list who move and celebrate like thousands of others the motions of real players of the same position and height.
- **Second nationality and caps** of the players of Player.bin: on the player's page, in the filters and ladders of Database and in the CSV. The players the patch made from a model player are recognised and left out.
- **Marks of the game** in the squads, the market and the player's page: retired players (kept out of the free agents and of the proposed transfers), players who may leave in July, how involved each player is, the competitions he is registered for. Read only; worked out on one career.
- **📖 Story**: the season of your club told from the save, in Italian or English, with charts, eleven of the season, players and matches. The game deletes the results of a season when the next one starts: the editor keeps a copy in the browser each time you open a save (open one at least at the end of the league), and **➕ Add from an old save** brings back the seasons already gone. **📖 Export the almanac** makes one web page of the whole career. The save is never written.
- **👔 Managers** (experimental): the manager of every club as the save has it, with the club's league points a match against what its squad should give (the points a match of the club with the same squad rank in its league). The game plan (formations, instructions) belongs to the manager and goes with him; the club keeps its line-up order. **⇄ Swap** two clubs' managers, **Replace** one with a manager without a club, or **🤖 Propose manager changes**: clubs 0.5+ points a match under their squad after 10+ league matches get the manager of a smaller club of the same country doing well above its squad, and that club takes the sacked one (or a manager without a club). Not your club, not a club that changed manager in the last 120 days, not a manager hired in the last 200 days. The game itself changes very few managers, and in its own simulation of CPU matches the manager has no measurable effect: he matters in your matches (the opponent plays his game plan) and in ⏩ Simulate next days. **Try one swap first**, save to another slot and check in the game that both managers are at their new clubs and the line-ups look normal. **Your manager:** rename him (written in the three places the save keeps the name), see your contract and the clubs you coached; the offers of other clubs are not shown yet (they are kept elsewhere in the save: being decoded).
- **Calendar:** a club's matches by month in a grid of weeks × days, played (W/D/L and score) and still to play.
- CPU clubs store only their starting eleven in each match: their appearances are starts, minutes are not known.

**Players and squads**
- Every squad of the career, free agents and search.
- Each player's page shows the database, option-file and career values side by side, plus his **📊 Season stats**.
- Abilities, position, reputation, age, style and playable positions can be edited in the save.

**Bring to ML** carries option-file changes into the career and keeps what the player gained or lost during it.

**Transfers inside the career** work between CPU clubs. Moving a player into the club you control does not work: sign him in the game.

**⏩ Simulate next days** plays the coming matchdays with the editor's simulator and writes them into the save:
- league matches, plus cups if you tick them (with extra time and penalties);
- your own matches if you tick them;
- the career date, the game's table screens, the round pointers, and the top scorers and top assists lists.

The date is never moved past the last matchday of your league, nor past 30 June: **the game must play the season end and start the new season itself.**

The simulator is calibrated on real football, measured on the squads of a gigapack career (the same 6,000 league fixtures the game had played): home/draw/away 43/27/30, 2.6 goals a match (2.5–2.7 at every level of the pyramid), 0-0 7%, 1-1, 1-0 and 2-1 the commonest scores, a four-goal margin 5%, the stronger side by OVR winning about half its matches. No tactic wins by itself: counter-attack and possession, high and low lines are even with equal squads. CPU clubs play their best eleven for their formation (the game picks its own eleven too); your club plays the eleven of its game plan. The game's own quick results for CPU matches are much cruder: 24 possible scores only (no 2-1, 1-2, 3-2 or 3-3), 1-0 and 0-1 a third of all matches, almost no home advantage (39/23/38), 2.4 goals. Writing the CPU matches with ⏩ (without your own matches) replaces them with the editor's.

**🛠 Tools › 🧮 Repair league tables** rebuilds the game's tables and scorer lists from the results in the save.

**🛠 Tools › 🩺 Diagnostics** and **🔬 Compare saves** export a `.mldiff` file. Send one with a bug report: it holds only the bytes that changed between two saves, not the whole save.

Save while the career is not open in the game.

### Match Sim and League mode
- **Match Sim:** one match minute by minute, or 1000 simulations with odds. **📋 Paste SofaScore** reads a match page. There are also matchdays and whole league seasons. It is a statistical model of this editor, not the game's engine.
- **League mode** (`LG00000000`): standings, transfers, squads and game plans from the option file, and *Save LG*.

### Stadium Builder — new, experimental
The **Stadium Builder** tab designs a generic stadium: surroundings, four stands set one by one, floodlights, team colours, with a 3D preview. It writes the stadium in a new folder of `content\stadiums`, starting from one of your own stadiums of the same family (the others are refused); an existing stadium is never changed. In a match the first one had the right shape and crowd but pictures the game could not open: corrected in Beta 1.0.62. Benches, trees and details were redone in Beta 1.0.63, not seen in a match yet. **🔁 Make again** makes the stadiums of earlier versions anew with the same settings.

### 3D Faces (Sider) — new, experimental
The **3D Faces** tab reads the face folders of all the packs switched on in `sider.ini`: who has a face, who is without, faces in more than one pack, faces not linked to their player. It can give a player the face of another one, or repair a face not linked. **👁 View** shows a face in 3D, also from a folder not installed yet (eyes and teeth are often textures of the game: read its `.cpk` files to see the real ones); the light is not the one of the game. The packs are only read; new faces go into `SiderAddons\livecpk\Faces`. To undo one, delete its folder there. Restart the game after a change.

**⬇ Import a face…** brings in a face downloaded from a site (`.zip`, `.rar` or its folder) for its own player or another one. **⬇ Import minifaces…** does the same for minifaces, many together. **🖼 Gallery** and **🖼 Minifaces** show those of all the packs, those of Football Life 2027 in the `download` folder of the game included. **🖼 Miniface from this face** makes one from the 3D face. **🔎 Not seen in the game?** says what stops a 3D face or a miniface from showing.

### Face Creator — prototype
Open the **Face Creator** tab and choose `dt00_x64.cpk` (in the `Data` folder of the game): the common head, the skins and the eyes are read from there, and nothing is changed in it. Start from a player or from the middle, move the sliders, then **Use as the miniface** to give the portrait to a player. 

**Real 3D face** (seen in the game with the haircut of the base): choose `dt36_g4.cpk` (same folder), pick as a base a player with the right haircut and a similar skin, then a photo from the front. A beard in relief of the base is removed unless you keep it, and its tattooed arms are not copied. The face is written for Sider in `livecpk\Faces`; to undo, delete the folder with the ID of the player there (or, when a face of a pack was replaced, put its `.bak` files back). The faces of the game and the photos belong to their owners: keep the result for yourself. What is known of `face_diff.bin` comes from [PES_Face_Hair_Modifier](https://github.com/MjTs140914/PES_Face_Hair_Modifier) (MIT).

There are two kinds of face:
- **Face of the Edit mode:** the game's own sliders. **Write this face to…** puts it in the player, in the option file or in PlayerAppearance.bin. The 3D picture is indicative: the direction and the middle of the sliders are not compared with the game yet, and the types and haircuts are not drawn.
- **Face of your own:** a free shape. **Make it a 3D face for the game** lays it on a real face of your game (not tried in the game yet).
- **Skin** (Real 3D face): 1 to 6, for the face and, when it is written, for the arms and legs (`PlayerAppearance.bin` of the addon, with a `.bak`).
- **💇 Haircuts:** up to 30 different ones, found among the faces you have, in the colour you want. **🖼 Miniface from the photo** takes the background away and makes the miniface.

**From a photo…** works for both. Use a photo from the front, well lit, with a closed mouth and the face at least 300 pixels wide. It is a start to finish by hand: a photo from the front does not show the depths, and the haircut is chosen by you. The photo is read on your computer and is not sent anywhere. Use photos you are allowed to use.

### Kits (Sider) — new, experimental
The **Kits** tab opens the kit folder of a team in Sider (the one with `order.ini` and the folders `p1`, `p2`, `p3`, `g1`), a kit `.zip`, or makes a new set. It needs no other file.
- **Unlicensed kits** (every parameter in `config.txt`) and **licensed kits** (only `KitFile=`, everything else from the game) are both read; the tab says which one it is.
- **Layers:** put a crest, a sponsor, a kit maker logo or a patch on the shirt from a PNG, at positions measured on kits that work in the game, then drag it. On a licensed kit this is how a patch or a sponsor is added.
- **Colours:** the main colours of the texture are listed; change one and its shades follow, so the fabric and folds stay.
- **Start again from:** a texture already laid out like the game's (PNG, JPG, DDS or FTEX); a **photo of the shirt**, from which the editor takes the colours and the pattern (plain, stripes, hoops, halves) for a preset; a **preset** (plain, stripes, pinstripes, hoops, halves, sash, chevron); or the **calibration kit**, every zone in its own colour with a labelled grid.
- **Kit from a picture (mockup) of the shirt, the shorts or the socks:** one picture for each piece; paste it (Ctrl+V), drop it on the texture or choose it with 👕. It needs the whole front of the shirt on a plain or transparent background (a render, a drawing, a shop picture). The editor finds the outline and puts guide points on it (collar, shoulders, armpits, hem, end of the sleeves), which you can drag; then the front of the picture goes on the front of the texture, the collar colour on the collar band, the bands of the sleeves (read from the shoulder to the cuff) round both sleeves, the shirt colour on the back; the folds and the light of the picture become the flat colour, and every logo on the body becomes a layer of its own, to move it or to put a sharper picture in its place (🖼). With a picture of the shorts (front, both legs): the waistband and hem bands and the stripe on the outer side go round both legs, the front of each leg on the front of that leg, the crest, number and sponsors become layers, ShortsColor is set. With a picture of the socks (front, standing): the bands from the top to the ankle go round both socks, the front of the sock on the front of both, the logos become layers, SocksColor is set. The editor tells the piece from the picture; you can change it. Limits: the back is not in the picture (shirt colour only); the shoulder stripes are taken only where the front shows them; from the front the side of the shorts is only a thin edge, so a wide side panel comes out as a stripe; the back of shorts and socks is their bands and colour only; a small picture is enlarged, so its logos come out soft; where each part goes on the texture is an estimate until checked in the game with the calibration kit.
- **Numbers and name font:** made again with any font installed on the PC, with colour and outline.
- **3D preview:** the kit on a grey mannequin of about 1.80 m with human proportions (eight heads tall, shoulders 40 cm apart, the arms hanging from the shoulders and joined to the trunk, the legs from the hips): one smooth body, with the kit worn over it (shirt with collar and short sleeves, shorts, socks, boots) and its hems cut like fabric. Turned with the mouse, close-up or whole player; it follows every change; it is built once when first shown (a second or two). A name and a number of your choice are drawn with the kit's own number and name textures where config.txt puts them (a plain font stands in on licensed kits, whose numbers are in the game). It is the editor's own body, not the game's model: where each part of the texture lands, and the units of config.txt for name and numbers, are estimates until checked with the calibration kit.
- **Elements:** stripes, bands and panels in a colour of your choice, on any kit (a preset, one made from a picture, a texture of the game): stripes over the shoulders, down the sleeves, down the side of the shorts; bands at the cuffs, across the chest, at the hem and the waist of the shorts, round the socks (top and ankle); side panels; the collar. Each has how many, width, gap and offset; they are drawn on both sides where the template puts each part, under the picture layers, and saved into the texture with them.
- **Paint:** pen, rectangle, colour picker, eraser and undo (Ctrl+Z) on the shirt texture, one side or both; the paint lies over the picture, the elements and the layers (to cover a number left by a photo, for example) and is saved into the texture.
- **Name and numbers:** sliders for where the game puts the name on the back, the back number, the chest number and the shorts number (and on which leg), with the 3D preview following them (heights checked in the game; the space between two digits is an estimate), and one button for the name over or under the number. Unlicensed kits only: a licensed kit has only KitFile in config.txt.
- **Kit colours:** the colours of config.txt that are not in the picture — shirt (main and second), undershirt (sleeves under the shirt), shorts, socks and the team colours (fans, flags, menus) — editable at any time, or read from the picture with 🎨.
- **＋ kit / ＋ GK kit** copies the kit shown under new file names and adds it to `order.ini` or `gk_order.ini`.
- **💾 Save to the folder** writes only what changed (the `.ftex` textures, `config.txt`, `order.ini`); every file is first copied as *name*`.epsi.bak`. **⬇ Save as .zip** gives the whole team folder.

A photo can give the colours and the pattern, not the shirt itself: folds, light and perspective cannot be turned into the flat texture. The positions of the layers and the zones come from two kits and are not confirmed for every shirt model: check a new kit in the game once.

---

## Backups

| File | With **Link save folder** | Without |
|---|---|---|
| `EDIT00000000` | `EDIT00000000.backup` (the previous file) **and** `EDIT00000000.YYYY-MM-DD.backup`, one per day, never overwritten | you choose the file to write: keep your own copy |
| `ML00000000` | `ML00000000.backup` and `ML00000000.YYYY-MM-DD.backup`, one per day | the editor warns that it cannot keep a copy |
| `LG00000000` | `LG00000000.backup` and a dated copy | your own copy |
| database files (📂 folder) | `<name>.bak`: the original, kept the first time the file is written | your own copy |

To go back, close the game, rename the backup to the original name, and load it again.

---

## What is confirmed in the game

| Confirmed | Not confirmed yet |
|---|---|
| Option file: squads, transfers, numbers, line-ups, game plans, player edits, names, call-ups, Global Adjust | Database modes: Player.bin direct edits, database squads and line-ups, Team.bin / Coach.bin names, tactics |
| Master League: ability edits, transfers between CPU clubs | Database league swaps (`CompetitionEntry.bin`) |
| Master League ⏩: matches written by the editor are accepted and never replayed; the date moves on; standings correct after the round pointers and table screens | Master League ⏩: **the change of season after matches written by the editor**; the rewritten top scorers lists |
| Player.bin fields: located with players edited in the game (skills, COM styles, weak foot, form, injury resistance and more) | Created players (an ID that is not in the database) |
| | PES 2021 original files (only the key handling was tested) |
| | Kits tab: textures written by the editor (read back and checked by the editor; not yet seen in the game) |

Please report what you find, confirmed or broken, together with the version.

---

## The paste format

Players can be imported and exported as plain text. Only the lines that are present are applied, so a partial paste changes only those values. Several players can be pasted one after another; each starts with `Name:`.

```
PES 2021
Name: Luis Milla
Shirt Name: LUIS MILLA
Nationality: Spain
Player Styles: Box-to-Box
Height: 175 cm
Weight: 71
Foot: R
Age: 32
Registered Position: CMF
Playable Positions: DMF, AMF(B)
Reputation: 5
Ability Settings
Offensive Awareness: 68
Ball Control: 81
...
Weak Foot Usage: 3
Weak Foot Acc: 3
Form: 6
Injury Resistance: 3
<Player Skills>
19 - First-time Shot
20 - One-touch Pass
<COM Playing Styles>
05 - Long Ball Expert
```

- **ID:** the FL player ID, written by the editor's exports. When present, it decides which player the block is for.
- **Club** and **Date of Birth** (`YYYY-MM-DD`, also `DD/MM/YYYY`): used to find the right player when there is no ID.
- **Playable positions:** no suffix = A, `(B)` = B, not listed = C. `-` means none.
- **Nationality:** a country name or a numeric ID.
- **Optional lines:** `Reputation`, `Commentary`, `Attitude`, `Goal Celebration 1/2`, `Free Kick`, `Penalty Kick`, `Corner Kick`, the hunching and arm-movement motions, `Dribbling Motion`.
- An empty `<Player Skills>` or `<COM Playing Styles>` section leaves the current ones untouched.

---

## Known limits — please read

- **The game uses the option file first.** For a team or a player that is in the option file, its database copy only matters if it is later removed from the option file.
- **Player.bin:** its format is not publicly documented and was worked out for this tool. Weight is the least reliable value.
- **Team.bin:** only the name, short name, coach, country and home stadium are decoded. Colours, rivals and banners are not in `Team.bin` (they are in the option file).
- **Competition structure** (rounds, groups, promotion) is not decoded. The editor does not create new leagues, competitions or teams. Tools such as FL Mod Studio do that.
- **Patch rebuilds:** if a patch is rebuilt with new IDs, changes made to its database files, the DB ✎ marks and option-file changes tied to those IDs no longer match.
- **Master League:**
  - salary and contract end are written only together with a **New transfer**;
  - transfers into the club you control are experimental: the new player takes the place of one of yours in the other tables of the save;
  - ⏩ never crosses the season end: play it in the game.
- **Rating** is the in-game overall, rebuilt from 249 test players. It matches the game exactly on them; on real players a difference of 1 can remain for right-side roles.
- **Not in the EDIT file:** contract and loan dates, owner club, market value.

---

## Support

The editor is free, with every feature for everyone. If it is useful to you, you can support Epsi's work: [ko-fi.com/epsiedits](https://ko-fi.com/epsiedits). A donation buys nothing extra. The ☕ link in the program opens that page in the browser only when you click it.

---

## Credits

- Save encryption: algorithm from **pesXdecrypter** (public domain), the4chancup.
- Look record of the player: layout from **pes-photo-to-face** (MIT licence), checked against the game's files.
- Points of the face in a photo, and its background taken away: **MediaPipe** (Google, Apache License 2.0), included in the program and run on your computer.
- EDIT file layout: based on **4ccEditor** (zlib licence), the4chancup, checked against FL2027 files.
- **Scout DB** and the conversion of player pages: Epsi.
- SP Football Life is the work of the SmokePatch team; the gigapack is the work of FL Mod Studio. This tool is unofficial and not affiliated with them or with Konami.

### RAR reader
The `.rar` archives are read with [rardecode](https://github.com/nwaples/rardecode):

```text
Copyright (c) 2015, Nicholas Waples
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice, this
  list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
