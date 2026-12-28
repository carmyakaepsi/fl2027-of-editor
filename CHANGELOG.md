# Epsi Football Editor (formerly FL2027 OF Editor By Epsi) — Changelog

## Beta 1.0.64
- **Scout DB by Epsi:** new description of the database on its page, and one name for it everywhere. The import from the text of a player page is now **⬇ Import → Paste a player page…**, the one for a manager **Paste a staff page**; they work as before.
  - The database holds only Epsi's converted values. The five PES 6 estimates and the Offensive Awareness are the same as before for all 141,965 players.
- **Kits:** the name over the number has been seen in the game, where the preview puts it (within about 1 cm).
- **☕ Support Epsi**, at the end of the menu: a link to ko-fi.com/epsiedits. The editor stays free and complete; nothing is opened without a click.

## Beta 1.0.63
- **Stadium Builder, after the first match video** (engine 0.5.0, not seen in a match yet): the benches are always there, under the staff of the base stadium; the trees no longer flicker; no empty strip round the pitch; sharper pictures (atlas 2048); walls, backs of the stands, railings, press box, dressing-room exit, road, gates, cars, lamps and hills.
  - New choices: advertising boards (club and local firms, or club only), scoreboard, flags on the stands.
  - The stadiums made before are listed again under **🔁 Make again**: they have to be made anew.
- **Kits, fix: the name was written over the number in a match.** The editor had the heights upside down: the game counts both the name and the number from the hem **up**. Measured on in-game pictures of one team with three different config.txt.
  - The 3D preview now puts name and back number where the game does, also with values out of range, and as narrow as the game writes them.
  - New buttons **Name over the number**, **Name under the number**, **Over, on all the kits**; a warning when the two overlap or end at the edge of the shorts.
  - New kit sets start with the name over the number (before: at the hem).

## Beta 1.0.62
- **Stadium Builder, fix:** the first stadium tried in a match had the right shape and crowd, but white ground, boards of other stadiums and no words in the seats: the game could not open its pictures. They are now written as the game expects (engine 0.4.1, not seen in a match yet). The waved flags are now in the stand, no longer where the base stadium has them.
  - **🔁 Make again:** stadiums made by an earlier version are listed; one click brings their settings back, and the new stadium can take the place of the old one for the same team. The old folder is not deleted.
  - The picture in the menu of the game is the one of the new stadium.
  - Oval running track, words in the seats no longer cut by the stairs, hills around the ground.

## Beta 1.0.61
- **🎨 Skin for the face and the body** (Face Creator › Real 3D face, also for a face of your own): from 1 (lightest) to 6 (darkest). It colours the face, the ears and the neck; when the face is written, the arms and legs get the same skin.
  - The body is changed in the `PlayerAppearance.bin` that Sider gives to the game (the first folder of `sider.ini` that has it), also in option file mode; only that number changes and the original is kept as `.bak`. The face is **not** marked as edited, so the 3D face goes on showing.
  - Left on **As the photo**, the nearest skin is worked out, and the body is changed only after asking. **Arms and legs too** can be switched off.
  - Not tried in the game yet.

## Beta 1.0.60
- **⭐ Face of your own, into the game** (not tried in the game yet): the button **Make it a 3D face for the game** lays the face you have drawn on the head of a real face of your game, chosen by itself for the skin and without a beard, and gives it the nearest haircut. From there it is a Real 3D face: change the base, the haircut and the colour, then write it to a player.
- **💇 Haircuts** (Real 3D face and Face of your own): up to 30 haircuts, the most different ones among the faces you have, in groups (very short, short, full, medium, long), on a plain head and in the colour you choose: 12 ready colours or your own. **🎲 Others** looks among other players. They are read from your files: the editor has no haircut of the game inside.
- **🖼 Miniface from the photo** (same places): the photo used for the face becomes the miniface. If it is cut out already it is used as it is, otherwise the background is taken away on your computer; drag on the picture to rub out what is left.
- **✨ Find the base for me** (Real 3D face): the base with the skin nearest to the photo, without a beard.
- Shaved with a light colour no longer looks like a cap.
- **The faces of Football Life 2027 are read by themselves:** with the SiderAddons path in the profile, 3D Faces and Real 3D face find the `.cpk` files with faces in the `download` and `Data` folders of the game (`01_smkdb_fa1.cpk` to `fa6`, `dt36_g4.cpk`). They are only read, a piece at a time. Without the path, choose them all together.
- **🖼 Gallery** (3D Faces): every face as a picture, by pack, name or strength; a click opens it in 3D.
- **⬇ Import minifaces** (3D Faces): one or many, from a `.zip`, a `.rar`, a folder or pictures (`.dds`, `.png`, `.jpg`). A file named with an ID goes to that player.
- **🖼 Minifaces** (3D Faces): the minifaces of every pack; a click gives one to another player.
- **🖼 Miniface from this face** (3D viewer and Real 3D face): a miniface taken from the 3D face, on a plain shirt in the colours of the team.
- A 3D face written in `livecpk\Faces` has been **seen in the game**.

## Beta 1.0.59
- **3D faces and minifaces now go in `livecpk\Faces`**, with `cpk.root = ".\livecpk\Faces"`, as the instructions of the facepacks say (before: a folder of the editor's own, `_EpsiFaces`).
  - What was in `_EpsiFaces` is copied there at the first write and its line is switched off; the old folder stays on the disk.
  - **Fix:** the line in `sider.ini` was checked only once. If it was missing, switched off with `;` or had curly quotes, the editor went on saying "saved" while the game saw nothing. Now it is checked, corrected and read back at every write.
  - If a folder that comes before has the same player, the editor offers to put `Faces` first. A file of a pack that is replaced is kept as `.bak`.
- After a 3D face is written, the editor offers to take off what can hide it: a choice of FL Mod Studio for that player, or a face made in the Edit mode in the option file.
- **⬇ Import a face** (Face Creator › Real 3D face, and 3D Faces): a 3D face downloaded from a site, from its `.zip` or `.rar` as it is or from its folder, with a preview, for its own player or another one. It is linked to the player and written in `livecpk\Faces`. A face brought in this way can be a base for Real 3D face. (`.7z`: extract it first.)
- **🔎 Not seen in the game?** (same places): for a player, checks what stands between the files and the game: `sider.ini` (order, folder on, curly quotes), which pack wins, the 3D face and its links, the miniface and its format next to one of your packs, FL Mod Studio's lists, players with the same name, and what `sider.log` says Sider read the last time. The answer can be copied.
- **Face Creator › Real 3D face**: choosing a `.cpk` without faces (for example `dt00_x64.cpk`) seemed to do nothing, because the answer was written below the picture, often out of the window. It is now next to the button and says what each file holds; the other messages (photo, writing) are above the picture.

## Beta 1.0.58
- **Face Creator, new: Real 3D face** (prototype, **not tried in the game yet**). A 3D face like those of the licensed players, from a photo: the head, the haircut, the eyelids, the bones and the materials come from a face you choose in your own game (`Data\dt36_g4.cpk`, only read) or in a face pack; its shape is moved onto the photo and the skin of the photo is laid on its texture. Sliders for skin, colour, light and shape, and the colour of the hair. It is written for Sider in `livecpk\_EpsiFaces`, under the ID of the player. In the models only the places and directions of the points change; the edge of the neck does not move. What the photo does not show (ears, neck, back) stays the one of the base.
- **Real 3D face, hair**: the haircut can be the one of another player, brought to the shape of the new head with its own textures; volume on top and on the sides, higher or lower hairline; very short or shaved hair, drawn on the skin (it needs a base with skin under the hair: the editor says when there is none). The faces can be chosen from small pictures.
- **Real 3D face, checked on a real face of a pack** (still not in the game): the relief of the skin of many packs was read the wrong way and gave dark stains, here and in 3D Faces › View; the skull under the hair was drawn see-through and kept the colour of the base; hair painted on the skull goes away when the head is shaved. The beard in relief of the base is removed (the one of the photo is in the skin already), or kept if you choose so. The skin that comes with the haircut of another player takes the colour of the new face. The tattooed arms of the base (`arm_*.ftex`) are no longer given to the new player.
- **Call-ups**: calling up or dropping a player takes a twentieth of a second instead of almost one; the same for tactics, managers and league swaps in database mode.
- Fixed: after changing a player, the Database list lost his caps and his second nationality until the next full reading. Leaving the Match Sim while the 100 seasons or the whole season were being played stopped the calculation with an error; the window also answers better meanwhile.
- **Faster**: the first matching of the Scout DB with the game players takes about half the time (same result), shows how far it is and leaves the window usable meanwhile (short stops of about a second remain). The Managers page opens much lighter (the list of nationalities of each row is filled when it is used).
- **Lighter**: with Player.bin and every page opened the editor holds less than half of the memory it did (the players and the Scout DB take much less room; nothing is lost). A Master League save of 150 MB takes about 200 MB less: the copy for "Discard ML changes" is kept compressed, and the matches of a player are read when his page is opened. Opening a second career save now lets the first one go.
- **Players** opens without freezing the window, and a Master League save opens faster (your club is found about five times quicker).
- **Tidier**: less used buttons are in three short menus: **🛠 Tools** in the Master League (repairs, compare saves, diagnostics), **⬇ Import** in the player page, **⋯ More** in the Database tab. Two buttons with similar names say what they work on now: "Option file: undo edits" and "Player.bin: original values". Removed: "🧪 Write next matchday" (⏩ Simulate next days does the same) and a second Season stats button.
- **Master League › Repair league tables** takes about a second on the table screens instead of half a minute or more, and asks before writing anything: it used to write the game's table screens and top scorers even when you answered no. "Simulate next days" is quicker for the same reason.
- **Menu on the left**: its last buttons were covered by the bar at the bottom, and the first ones by the header, on small windows. It now fits between them and scrolls.
- **.cpk files**: the packed files inside them (CRILAYLA) are read too.
- **Kits, 3D preview**: shorts and socks now follow the game's own models (texture coordinates read from `dt00_x64.cpk`) instead of estimates. The logos and bands of the socks were 2 to 5 cm too low (more toward the ankle), the inner back of the shorts was cut. The last 10 cm of the shorts, the shirt, its name and numbers are still estimated.
- **Kit from a photo**: a thin strip at the inner back of the shorts kept the old colour; it is painted now.
- New tab **Face Creator** (prototype): a head of your own in 3D. Shape with 33 sliders (head, eyes, nose, mouth, cheeks and jaw, ears and neck), six skins, signs of age, freckles, eleven eye colours, eleven haircuts, hairline, eyebrows, beards, shirt in the team's colours. It can start from a player (skin, eyes, hair, beard, age, team colours), make one at random, keep your faces.
- **Face Creator, the face of the Edit mode:** all the sliders, types and colours of the face and hair that the game keeps with the player, read from him, changed and written back, in the option file or in PlayerAppearance.bin. No Sider needed. Which way each slider goes, and how a face with every slider on 0 looks, are not compared with the game yet, so the 3D picture is indicative; the types and the haircuts are written but not drawn. Without PlayerAppearance.bin the size of the head is left out for a player who has no look in the option file.
- **Face Creator, from a photo:** a photo from the front sets the sliders it can tell, and proposes skin, eyes, hair colour and beard; or, for a face of your own, a free shape with the skin of the photo (miniface only for now). The photo stays on your computer. What a photo from the front does not tell (depths, upper eyelids, cheekbones, nose and chin width, ears, haircut) is left as it was.
- Fixed: the types of cheeks and forehead were swapped in the player page; facial hair goes up to 19 (it stopped at 15); writing a hair, eyebrow or beard colour touched one bit next to it, which for the hair belongs to the type of the lower lip.
  - **Miniface**: a 128×128 portrait is made from the head and can be given to a player (written as the other minifaces, in the editor's own folder), or saved as `.dds` or `.png`.
  - The head is the common one of the game, read from your own `dt00_x64.cpk`: the editor does not contain it. The 3D face is only a preview for now: it is not written in the game.
- 3D Faces › **👁 View**: a face in 3D without starting the game, with its hair and textures. Turn it, move the light, look at the shape alone or at the mesh, hide a part, go through the faces with the arrows, compare the same player in more than one pack, save a picture with a transparent background. **View a face from the disk** shows a face, or a whole pack, before you install it. It says when a texture is missing or looked for under another ID. It only reads. Not tried yet on a face of a real pack.
- New tab **🏟 Stadium Builder** (experimental): design a generic stadium. Surroundings (city, small town, countryside, by the sea), then the **four stands one by one**: none, standing terrace or seats, rows, length, steepness, open or covered, seats in the team's colours (plain, stripes, bands, central block, mixed, or with a word). 3D preview from outside, from the pitch and as the TV camera sees it in a match. Colours and name are taken from a team; designs can be kept.
  - **Create the stadium** writes it in a new folder of `content\stadiums`, starting from one of your stadiums made with the same tools, and can give it to the team in `map_teams.txt`. Never tried in a match yet.
- Master League › **📖 Story**: the season of your club told from the save, in Italian or English: how it went, highs and lows, matches to remember, the players, the verdict against the strength of the squad; league position and results chart, eleven of the season, points won by each player's goals, every match and player.
- **The seasons are kept.** At the start of a season the game deletes the results of the one before. The editor now keeps a copy of your club's season in the browser each time a save is opened, and **➕ Add from an old save** brings back the seasons already gone. **Career** puts them together: seasons, appearances, goals, assists, records.
- Master League › **🔬 Match analysis**: the statistics the game keeps for your club, never read before: possession, shots, passes, goals scored and conceded by quarter of an hour, and for each player rating, shots and completed passes; last month, this month, season. With notes on what the numbers say and on how much they can be trusted. The game seems to count only the matches played on the pitch, not the simulated ones.
- **💰 The money of your club is read from the save**: transfer budget (also after the deals already agreed), wage budget, wages still free. In Overview and Match analysis; Market & scouting uses it instead of asking you for the budget.
- **Retired players are recognised.** The save keeps them without a club, so they looked like free agents: they are now out of the free agents list, Market & scouting and Proposed transfers, and signing one by hand asks first (in the August 2027 save 47 of the 742 free agents with OVR 70 or more had retired).
- **"May leave in July"**: a mark the game puts on some players in January, shown in the squads, the market and the player's page. In the career checked, 4 in 10 of the players with it left their club in July, more than half of those by retiring; nobody without it was left without a club.
- Master League › Match analysis: **Involvement of the players**, a number from 0 to 100 the game keeps for each player, which follows how much he plays. What it does in the game is not known.
- Player's page (Master League): the competitions he is registered for.
- One move a window: the editor also uses the game's own mark on the players who have already moved.
- **New section: 3D Faces.** Reads the face folders (`Asset\model\character\face\real\<player ID>`) of every pack switched on in sider.ini, and of the .cpk files read:
  - who has a 3D face and from which pack, who is without one (the strongest first), how many in every team, faces in more than one pack, faces for IDs with no player; CSV of the list.
  - **🩺 Check** opens the archive of each face shown and finds the ones not linked to their player, without a model or without textures. **🔧 Repair** writes a linked copy.
  - **Give to… / Take from…:** a player gets the 3D face of another one. The ID is changed everywhere it is written (texture folders inside the models, paths of the archive and their checksums), also when the new ID is longer or shorter.
  - The packs are only read: what the editor writes goes into `livecpk\_EpsiFaces`. Not tried in the game yet.
- **🎭 Vary motions** (Database, database modes): in FL2027 76,256 of 90,351 players share a few ways of running, taking free kicks and celebrating. The players of the current list get those of real players of the same position and height. Abilities do not change; the originals can be restored.
- **Player.bin: second nationality and caps for the national team**, never read before (Zanetti Argentina / Italy, Dybala, Zidane; Neuer 117 caps, Müller 128). On the player's page, editable in database mode; in Database a filter and ladder by caps, **+ second** next to the nationality (everyone who could play for Italy, for example) and both in the CSV. New players no longer inherit them from the template player. In FL2027 half of the players (45,792) carry the values of 21 model players: the editor recognises them and leaves them out of lists and filters.
- **Fix: hair colour.** The game keeps a number and, next to it, the colour itself; the editor changed only the number, so the hair could stay as it was. Now both are written. A player changed with an earlier version shows a warning on his page and a button that writes the colour too.
- **Colour of the facial hair** and a **second colour** (most likely the eyebrows, to be checked in the game) can be chosen on their own, and the drawn face uses the colours of the file.
- **Boots and goalkeeper gloves are chosen from a list by brand** (100 boots, 30 gloves: the IDs that exist in FL2027), instead of a number from 0 to 16383.
- **📖 Export the almanac**: the whole career as one web page to keep or print. **Back up / Restore** for the archive. Nothing of this writes into the save.

## Beta 1.0.57
- Master League › Transfers › Offers in the save: **Accept…** on an offer for one of your players, or on one of yours: it opens ➕ New transfer filled in with the club and the fee, and the editor moves the player as any of its transfers. The offer itself stays in the save (the game clears it). No "Reject": to refuse, do it in the game.
- Master League: **writing offers withdrawn** (added in 1.0.56). Tried in the game: the game deletes the player offers written by the editor when it loads the save, and keeps an offer to your manager without showing it. Reading the offers stays.

## Beta 1.0.56
- Master League: **write an offer** (experimental): yours for a player of another club, another club's for one of your players (Transfers › Offers in the save), and a club's to your manager (Managers › Your manager). Written as the game keeps its offers in the save, without the news and the contract talks: the game may show it, ignore it or drop it. Try it on a copy of the save.
- Master League: **loans read right**. A player is on loan only when the save gives a loan end; before, every player the game had transferred showed as on loan from his old club (Gideon, Perrotta and Sedig, bought in July 2027, showed as loans). This also changes squad counts with loans, the transfer book and the proposed transfers.
- Master League › offers: amounts in euros (the save keeps hundreds of euros: 903 = €90.3K, checked in the game).
- Master League › Transfers: **the offers kept in the save**, read only and experimental: the offers of other clubs for your players (club, date, amounts, state) and your offers for players of other clubs. Amounts in the game's units: which is the fee is still to be checked against the game.
- Master League › Managers › Your manager: **the offers to your manager** (your own club's too, near the end of the contract). Which one you accepted is not read yet.
- Kits › Name and numbers: **the sliders stop at the game's range** (NameY 0–39, NameSize 0–20, BackNumberY 0–29, BackNumberSize 0–28, BackNumberSpacing 0–14, NameStretch 0–3), and a kit with values out of range gets a warning and a **Bring into range** button. Before, the sliders went to 40: the game does not stop at its maximum, and a kit with BackNumberY 40, BackNumberSize 40 and BackNumberSpacing 20 showed a small number half way down the back.
- ML › Managers › Your manager: the line "Offers from other clubs" is gone. The list it read is not where the game keeps the offers (a save with a real offer has it empty): it said "none" while an offer was there.

## Beta 1.0.55
- ML › Managers › **Your manager:** rename your manager (the save keeps the name in three places: all are written). The box also shows what the save keeps of your career: the contract (club, start, end) and the clubs coached with matches, wins and defeats.
- ML › Managers: **offers from other clubs**, read from the list of the career section that probably holds them (empty in every save seen so far, so not confirmed). Writing an offer needs a save in which the game has made one: save before answering it and send that save.

## Beta 1.0.54
- ML › **👔 Managers** (experimental): the manager of every club read from the save, with the club's points a match against what its squad should give. **Swap** two clubs' managers, **replace** one with a manager without a club, or apply the **proposed manager changes** (clubs far under their squad take the manager of a smaller club of the same country doing well above it). Each manager takes his game plan with him; the club keeps its line-up order. Changes are listed under the career. Try one swap first and check it in the game.
- **Fixed: the game plan of your club was read from the wrong record.** The save keeps the game plans by manager, not by club: the club you control points to your own record, and a club whose manager the game changed points to its new manager's. The editor took the record in the order of the clubs, so for your club it showed (and changed) the stale plan of the club's original manager, and ⏩ Simulate next days fielded that line-up for your club. Now the editor follows the manager of each club.
- ⏩ Simulate next days: the manager of a club is the one in the save (his attributes kept by the editor), not the one of the option file.

## Beta 1.0.53
- **Simulator recalibrated** on the squads of a real career (the 6,000 league fixtures a gigapack Master League save had played, from the fifth tier to the top). Attack against defence is now weighed as a difference, not a ratio: the same OVR gap counts the same in every league (before, gaps between weak sides weighed far more: 3.6 goals a match and many blowouts in the lower leagues, 2.8 at the top). Now: home/draw/away 45/25/30 (was 46/21/33), 2.6 goals a match at every level (was 3.3), 0-0 8% (was 4%), a four-goal margin 5% (was 13%), 1-1, 1-0 and 2-1 the commonest scores, the stronger side wins about 52% (was 60%). For comparison, the game's own results of the CPU matches: 24 possible scores, no 2-1 / 1-2 / 3-2, 1-0 and 0-1 a third of the matches, almost no home advantage (39/23/38), 2.4 goals.
- **Tactics balanced.** With equal squads on a neutral pitch, counter-attack lost 0.29 points a match against possession (less of the ball and fewer chances, too little in return): now it has fewer but more and better chances and is even (±0.03); half the CPU clubs play it. A high or low defensive line was already near even. After this the figures above are 43/27/30 and 2.63 goals.
- **⏩ Simulate next days: CPU clubs play their best eleven** for their formation. The order stored in a CPU club's game plan can be stale, with players out of position (the game picks its own eleven for every match); your club still plays the eleven of its game plan.
- **Fixed: the manager's man management, the team's recent form and the motivation had no effect on the simulated matches** since Beta 1.0.33 (the line applying them had ended up inside a comment). Now, with equal squads on a neutral pitch: managers 99 against 40 win 43% against 27% (about half a point a match), 80 against 60 about 0.17 points a match.

## Beta 1.0.52
- ML › **Match view.** Click a score (club results, a player's season, the last match on the overview) to open the match as stored in the save: score (extra time, penalties), the two line-ups with OVR, goals, assists, minutes and match rating, the scorers and assisters, the best rating of the match (★) and each side's average. CPU matches too: the game keeps their eleven starters (90' each), not the substitutes; the matches of your club also have the substitutes and real minutes, when the game stored them. Click a player for his season, and back.
- ML › Proposed transfers: **transfer history.** The proposals read every move the editor knows of: the transfer book (moves made with the editor, now releases too) and the moves of the game found in the save (transfers, loans, free signings; with the database loaded). A player who joined his club in the last window stays at least one more (no more moves every six months), and nobody goes back to a club he left in the last two years. A full club making room does not sell its new signings nor send a player back to a former club. The window note says how many players were left out.
- ML › Transfers by hand: a player who joined his club in the last window asks before moving again.
- ML › Proposed transfers: **signings measured against the buying club.** A new *Club OVR* column shows the buyer's level (average of its best 18) next to the player's OVR, with the gap. Each window a club makes few **marquee** signings (4+ above its level: 1, sometimes 2; Top 1–2; Elite 2–3; in January only a club in trouble, 1), up to 2 **regular** signings (in line or a little above; Elite 3), 1 young **prospect** (Elite/Top 2; none in January), and the rest **squad fillers** (below its level, cheap, for depth). A new *Type* column labels every move: Marquee, Regular, Prospect, Squad filler, **Replacement** (a marquee or regular signing in the line of a player the club loses in the window) and **Disappointing** (a replacement 4+ below the player who left); the summary counts them.
- ML › Proposed transfers: **performance counts.** A player with 8+ rated matches is measured against his rating: his average match rating minus the one expected for his OVR (the Form of the Scout page), in standard deviations of all players. An **overperformer** (1+ above) is worth up to 4 OVR more to the buyers: a club buys him even below its own level (new type *Overperformer*: 1 a window, sometimes 2; 1 in January). An **underperformer** (1+ below) is let go by his club (unless he is one of its best three), at a lower price (value −15%, then −15%), and buyers see him as a bargain; the move says "sold: plays below his rating". A new *Form* column shows it (▲/▼), with the averages in the tooltip.
- ML › Proposed transfers: the position filter works again (broken by the transfer-history change, never built).

## Beta 1.0.51
- ML › Proposed transfers: **no strengthening a direct rival.** A strong player (80+ OVR, or a regular of his club) does not move to a club of his own league of about the same level (both Elite/Top, or squads within 4 OVR); only with his contract ending, rarely, and never out of an Elite club. To a clearly bigger club of the same league: half as likely as before.
- ML › Proposed transfers: **players of 90+ go only to Elite clubs**; 87–89 below the Top tier only rarely (with Fluidity).

## Beta 1.0.50
- **Kits 3D preview matched to the game** (measured on in-game screenshots of the same kit and its config.txt):
  - proportions: the shirt ends at the hips (about 1.00 m on a 1.80 m player, not 0.82) and more of the shorts shows, the socks reach just under the knee;
  - shorts number: **ShortsNumberSide 0 is the player's left leg**, as in the game (the preview had it on the right), about 8 cm high just over the hem, toward the outer side;
  - back number: smaller and higher, about 11.5 cm high with its top 8.5 cm under the collar, no longer stretched; the name above it.
  The units of config.txt are measured on one real kit (BackNumberY 25, BackNumberSize 30, ShortsNumberY 4, ShortsNumberSize 16, ShortsNumberX 12) and scaled linearly for other values; the name is not checked (not shown in that game screen).

## Beta 1.0.49
- ML › Proposed transfers, **January window**: 1–2 signings per club to strengthen the squad, not 2–3. No big moves: the fee at most a fifth of the budget (Elite 1.5% of the squad value), no player more than 2 OVR above the squad, no bets on young talents, only where there is a gap or a short position; selling clubs keep their regulars more often. Clubs doing worse than their strength says (lower third of the table, or a quarter of the table below their place by strength, 5+ matches) get 2 signings and may reach a bit further (30% of the budget, +5 OVR); the leaders 0–1. The summer window is unchanged (4–6, the squad is rebuilt).

## Beta 1.0.48
- **Fixed: Master League moves that the game did not take.** Each club stores how many players its squad list holds (team record byte 0x426) and the game shows only that many: the editor wrote the list but not the count, so a player added past it was not in the club for the game (he showed among the "other" players, the ones with a national team only, or was released). Found by comparing the save written by the editor with the one saved by the game: the count matched the list for all 3,228 teams of an untouched career and was wrong exactly for the 34 clubs touched by moves. Every move now writes it. League saves: the count is updated only where it already matched the list (not checked on a real League save).
- **🔧 Repair the counts:** a career already written by an earlier version shows a warning on the Master League page, with the clubs whose count is wrong; the button sets each count to its list, so the players moved in come back into their club. Save the ML file afterwards.
- ML › Proposed transfers: the **40-player limit** (loans out included) is now respected. Before, a full club simply did not buy. Now it first makes room: its weakest players (never below the minimum per position) are **sold** at a discount to a club where they fit (a free place, the budget, a level close to theirs, the same league or country first) or, when no club wants them, **released**. These moves are listed **before** the signing, marked *to make room*; unticking one also unticks the signing it makes room for. When applying, a move into a full club is refused with the names of the moves to apply first.

## Beta 1.0.47
- ML market value: a new estimate fitted on values read in the game (OVR, age, reputation, goalkeeper or not, young good players worth more). Median error about ±17%; marked as rough under 23. The old one was 2–9 times too low, so club values, AI budgets and AI fees are now higher too.
- ML player page: **market value**, **release clause** yes/no (read from the save, right for 38 of 38 checked players) and an estimated **release cost** when there is one.
- Classic theme: the track behind the stat bars is dark, like the value box (the light grey was hard to read).

## Beta 1.0.46
- ML › ⏩ Simulate the next days is faster: each player is read once for the whole simulation, not once a match (on a test calendar the player reads went from 17,978 to 960; the results are the same).
- The simulation goes day by day with a progress line (day 3/7 · 812 matches, then the writing) and the page no longer freezes.
- The result shows where the time went (reading, simulation, writing, tables, page), also in the log. The log line now shows the right first day.

## Beta 1.0.45
- ML › Proposed transfers: changing a club's tier in **Club ladder** is now instant. Only that club is updated (no new pass over every squad, the page is not drawn again); a note asks to press *Propose again* to use the new tiers.
- Signings per club depend on the window: **summer 4–6** (squad rebuilt; Elite 5–6), **January 2–3**. Each club gets its own number, less the players it has already signed in that window. With the market closed, the proposals follow the next window.

## Beta 1.0.44
- Classic theme: the colours of the positions on the player's pitch (A green, B yellow, C dark) were lost — back.
- Master League › Proposed transfers: **Fluidity** (0–100%, 30% by default). The ladder rules become chances: bench players of big clubs go down to play, players of small clubs step up, a few regulars move sideways or down, in every direction between the tiers; at 0 the ladder is strict. Stars between Elite clubs stay rare (1–4 a window). Every "Propose again" draws new moves; the table shows the tier of the selling club and the direction (↗ up, → same, ↘ down).
- Master League › Proposed transfers › Club ladder: flag the tier of any club by hand. Clubs listed by league of the game database (country, strength, the tier of the rules, ★ for the named ones), filters by league, tier and name, "set all the clubs listed to…" for a whole league, export and import of the flags (JSON). The flags are kept on this computer by team id and win over the rules.
- Every OVR, POT and team rating box of the tool (squads, database, scout, market, Master League, team DEF/MID/ATK, coaches…) is coloured like the player cards, with the colours of the PES 2021 stats view: green 90+, light green 80+, yellow 70+, orange 60+, red below. In every theme.

## Beta 1.0.43
- One package for Windows and Linux: the zip holds the Windows exe and the Linux program (experimental).
- Master League: transfer windows, 1 July – 31 August and 1 – 31 January, and at most one move per player in a window. Proposed transfers can be applied only while a window is open and leave out the players who have already moved in it (moves made with the editor, and new clubs whose contract started inside the window). A move made by hand outside a window, or a second move in the same window, asks first. The Transfers section shows whether the market is open and can list only the moves of the current window.
- Classic theme: the stats of the player page are readable — PES 2021 values on dark boxes (also the editable ones, which were white on white), PES 6 panel in the style of the old edit screen (teal header, grey rows, outlined coloured numbers).
- Player cards coloured by OVR with the colours of the PES 2021 stats view: green 90+, light green 80+, yellow 70+, orange 60+, red below.
- Master League › Proposed transfers: a ladder of six tiers. Elite (Man City, Real Madrid, Barcelona, PSG, Chelsea, Liverpool, Arsenal, Bayern) spend without limit and take the best, also beyond their needs; Top (Aston Villa, Man Utd, Juventus, Inter, Milan, Roma, Atlético, Leverkusen, Dortmund, Al Hilal) buy 1–2 top players for their gaps and rule their own market; Strong (the rest of the Premier League, Fiorentina, Sporting, Benfica, Napoli, Como, Stuttgart, Fenerbahçe, Beşiktaş, Galatasaray, Leipzig, Hoffenheim, Paris FC) buy good players of their league and a few internationals; Medium (Championship, upper Serie A, LaLiga and Bundesliga, the best of Ligue 1, of the other European leagues and of the Saudi league) one good player and then young bets, free agents and experience; Average and Low the rest, by league and level. A club sells one of its best eleven only to a higher tier, the Elite keep their best 18. The ladder is shown with the named clubs the save does not have.

## Beta 1.0.42
- Linux build (experimental), in a separate zip: see "Linux" in the README.
- Classic theme redrawn after the edit menus of the mid-2000s games: warm amber background with a band of light, pale blue-grey rounded menu bars with the chosen one yellow, light panels with dark text, dark teal list headers with a coloured underline, white outlined section titles, OVR numbers in outlined colours, a pale help strip at the bottom. Made only with CSS: no logo, font or picture of any game.
- Fixed: Master League › Market & scouting did not open ("Cannot access 'mk' before initialization"), a bug of 1.0.41.

## Beta 1.0.41
- Master League › 🔁 Transfers › ➕ New transfer: any player to any club with **fee, yearly salary and contract end**. Squads, contract club, salary and contract end are written to the save; into the club you control the player takes the place of one of yours (released, or sent the other way as an exchange). The fee is kept in the editor's transfer book (this computer), because the save's budgets are not decoded; the Transfers table shows it (✎) and can list only the moves made with the editor.
- Master League › Market › 🤖 Proposed transfers: the editor proposes sensible moves between CPU clubs and you apply the ones you tick. Clubs are ranked by an estimated wealth (strength of the club and of its league, plus the top English league): Elite clubs take young players with a high peak and already a good OVR, or a clear upgrade; Rich clubs take good players in their prime; Mid clubs buy value; Small clubs take free agents, expiring contracts and experienced players at a low price. A player must improve the buyer where it needs him, nobody steps down without a reason, every club keeps 18 players and two goalkeepers, and the fee stays within the estimated budget. Filters: buyer tier, league of the buyers, position, minimum OVR, number of moves; CSV export. Your club is left out.
- Master League › 🔁 Transfers: the moves of the career (transfers, loans, free signings, released players, new players, renewals on request) with the usual filters (my club in/out, club, position, age, OVR, name) and CSV export. The moves are worked out by comparing each player's club now with his club in the game database (PlayerAssignment.bin), dated by the start of his contract: the fees are not known (the value shown is the editor's estimate). Without the database loaded only the contracts signed during the career are listed.
- **Master League: 📅 Calendar.** A club's matches a month at a time, in a grid of weeks × days (Monday first): played matches with W/D/L, score, extra time and penalties; matches still to play dashed, home 🏠 or away ✈, with the competition. The career date is marked TODAY; ◀ ▶, a strip of the months with their number of matches, any club of the save (yours first), and optionally the number of matches of every club on each day. Clubs lead to their page.
- **Kits: kit colours always at hand** (new box "Kit colours", unlicensed kits): main and second shirt colour, undershirt (the sleeves worn under the shirt), shorts, socks, team colours 1 and 2 (UniColor: fans, flags and banners in the stand, menus), each with what the game uses it for. **🎨 From the picture** reads them from the texture as shown, layers and paint included (shirt body, collar, shorts, socks; the second colour from the collar, since the second colour of the body is often a sponsor's lettering); **⇄** sets undershirt and team colours to the shirt's. Before, they were set only when a picture was imported, or by hand in the Parameters table.
  - Licensed kits (only KitFile): a button adds the colour keys anyway — EXPERIMENTAL, whether the game reads them for a licensed kit is not known.
- **Master League › Market & scouting: 🌟 Biggest talents.** A second view of the market: players up to 23 (change it) with the OVR the editor expects in 3 seasons and at their peak (about 27, goalkeepers 29), sorted by the peak, with three lists on top: highest peak, biggest rise (peak minus OVR now) and "ready soon" (75+ within 3 seasons). Filter "Peak ≥". The forecast is the development measured on a real FL2027 career for an average player (the same as the growth chart of the player card): playing time and training move it. The columns "In 3y" and "Peak" are in the market view too, for players up to 24.

## Beta 1.0.40
- **Fix: Master League › Overview** stopped with "clink is not defined" (the links to the clubs in the top scorers of the overview). The page is now checked for names used and never defined.
- **Fix: Market & scouting, the competition filter:** choosing a league now lists only the players of the clubs in it (before it changed only the season columns, so Real Madrid players showed up under Serie A).
- **Market & scouting: value, salary, budget and chance of a deal** (estimates of the editor: the save stores no market value, and the budget is not read from it yet).
  - **Value est.:** from OVR (about 1.8M at 70, 12M at 80, 31M at 85, 80M at 90), age (young players worth more, from 28 less), years of contract left, position (goalkeepers less, forwards more) and Form.
  - **Salary est.:** what a player of that OVR and age earns in YOUR save — a fit over every contract in it — next to his real salary: what he would ask.
  - **💰 Our budget:** written by you (remembered in the browser, one per club), with your wage bill, top salary and squad level (OVR of the best 18) next to it; filter "fee within the budget".
  - **Chance, 0–3 stars:** fee against the budget, salary against your top salary, his club's strength against yours, whether he is one of the three best of his club, contract ending within a year, age 31+, free agent. Point at the stars for the reasons. It is not the game's rule, which is not known.
- **Filters easier to read:** the values in use are written in the boxes (OVR 70 in the market, 5 matches in Season stats) and a line "Filters on: …" lists them; the empty boxes say "any". Before, the hints in the empty boxes (6.5, 2027) looked like filters in use.

## Beta 1.0.39
- **New theme: ▶ Classic (edit menu)** (Theme menu at the top, or in the profile): the feel of the edit menus of the football games of the 2000s, an original look — the sections in a menu down the left with a yellow bar on the one open, the name of the section in a slanted strip, a help line at the bottom, square corners, condensed capitals. The other themes are unchanged.
- **Master League: sections** — 🏠 Overview, 👥 Squads, 📊 Season stats, 🏟 Clubs, 🏆 Competitions, 🔎 Market & scouting — in the page itself instead of a window over it. Every club name leads to its page, every player name to his card. (NOT YET CHECKED ON A SAVE.)
  - **Season stats:** every player who played, in one table: club, position, age, OVR, matches, goals, assists, goals + assists per match, average rating and **Form**. Filters: competition, position, age, OVR, matches, rating, name; sort by any column; ⬇ CSV.
  - **Form:** the average rating minus what players with the same OVR and position group average in this save (a straight line through the players with 5+ rated matches). Above 0 a player plays better than his OVR says. Few matches make it noisy; CPU clubs store only their starting eleven.
  - **Market & scouting:** every player of the save, free agents too, with OVR, season, salary and contract end; filters as above plus every club / not my club / free agents / my club and "contract ends by".
  - **Clubs:** the whole squad with position, age and OVR next to the season (also who has not played), and buttons to its squad and game plan.

## Beta 1.0.38
- **Kits 3D preview: a new mannequin.** One smooth body with human proportions (1.80 m, eight heads, shoulders 40 cm apart): the arms grow out of the shoulders and the legs out of the hips instead of being separate pieces; the kit is worn over it (shirt, collar, sleeves, shorts, socks, boots), with hems cut like fabric. The top of the shoulders takes the top of the back of the texture (where the template puts the shoulder stripes), and the stripes of the shirt stay upright up to the collar. Built once when the 3D view is first shown (about a second and a half).
- **Elements placed as on a real adidas kit:** the three stripes over the shoulders, down the sleeves and down the side of the shorts are drawn where the licensed Juventus kit (adidas) has them on its texture (18 px wide, 11 px apart: shoulders y 927–1002, sleeves y 367–442 from x 43 to 459, shorts y 1507–1582). The 3D preview now reads the sleeve and the top of the shoulders the same way, so the Juventus stripes, and any added with the elements, run unbroken from the collar over the shoulder and down the sleeve.
- **Kits 3D preview: the shorts at their real scale.** The texture has about the same pixels per cm everywhere (the adidas stripes of Juventus are 18 px on shoulders, sleeves and shorts): about 12.3 px/cm. So the shorts in the texture are 50 cm from hem to waist, and the preview now shows them so (the waist under the shirt) instead of squeezing the whole leg of the texture into the part below the shirt: crests and numbers on the shorts keep their proportions.
- **New: elements on the kit** (Kits tab): stripes over the shoulders, down the sleeves and down the side of the shorts; bands at the cuffs, across the chest, at the hem and waist of the shorts, round the top and the ankle of the socks; side panels; the collar. Any colour, how many, width, gap and offset; on both sides, on any kit (preset, from a picture, from the game).
- **New: paint on the kit** (Kits tab, under the texture): ✏ pen, ▭ rectangle, 💧 colour from the picture, 🧽 eraser, ↶ undo (Ctrl+Z, 30 steps), size and an option to paint both sides at once (the texture is symmetric). The paint lies over everything (picture, elements, layers), so it also hides a number or a mark left by a photo; the eraser takes away only the paint. Saved into the texture with the layers.
- **New: name and numbers, where the game puts them** (unlicensed kits): sliders for the keys of config.txt — name on the back (height, size), back number (height, size, spacing), chest number (across, height, size), shorts number (leg, across, height, size). The 3D preview follows them while you move them; the scale of the units in the preview is an estimate. Licensed kits have no such keys: the game decides.

## Beta 1.0.37
- **Kit from a picture: also the shorts and the socks** (EXPERIMENTAL), one picture for each piece. The editor tells the piece from the picture (shirt, shorts or socks; you can change it) and puts its guide points: waist, crotch and hem corners of the shorts; top edge and ankle of one sock.
  - **Shorts:** the bands along the leg (waistband, hem bands) and the stripe on the outer side round both legs; the front of each leg seen in the picture on the front half of that leg in the texture (the right leg turned half round, as the template wants it); its logos (crest, number, sponsor, kit maker) as layers; ShortsColor in config.txt.
  - **Socks:** the bands from the top to the ankle round both socks; the front of the sock in the picture on the front of both socks; its logos as layers; SocksColor in config.txt.
  - The folds and the dark shadows of a black piece become its flat colour; the soft edge of the outline is left out.
- **Kits 3D preview:** the socks show their texture (bands and logos); the shorts read the texture as the template lays it out (front half and back half of each leg, side line at y 1545), and stop just under the hem of the shirt.

## Beta 1.0.36
- **New: a kit from a picture of the shirt (Kits tab, EXPERIMENTAL).** Paste a picture of the front of a shirt (Ctrl+V), drop it on the texture or choose it: the editor finds the shirt and its collar, shoulders, armpits, hem and sleeves (points you can drag), then makes the kit: the front of the picture on the front, the collar colour on the collar band, the sleeve bands round the sleeves, the shirt colour on the back, folds and light of the picture flattened, every logo a layer of its own (🖼 puts a sharper picture in its place). Shorts and socks are not touched. Tested on a picture of 600×600: the logos come out soft, as the picture is enlarged about twice.
- **Kits: a layer's picture can be replaced** (🖼), keeping its place and width.
- **Kits 3D preview:** the collar takes the colour of the collar band of the texture; sleeves read from the band of the texture they use (y 130–620); the shorts no longer come through the shirt.

## Beta 1.0.35
- **New: Kits tab, for the kit folders of Sider (EXPERIMENTAL).** Opens a team's kit folder (order.ini, p1/p2/p3/g1, config.txt, .ftex) or a kit .zip, unlicensed or licensed, or makes a new set. Layers from PNG (crest, sponsors, kit maker logo, patches) at measured positions, dragged on the picture; recolouring of the main colours with their shades; a new base from a kit texture (PNG/JPG/DDS/FTEX), from a photo of the shirt (colours and pattern found by the editor), from a preset or from a calibration kit; numbers and name font made again from any installed font; new player and goalkeeper kits copied from the one shown; a 3D preview (WebGL: a grey mannequin of about 1.80 m built on human anatomy, with the name and the number drawn from the kit's own textures where config.txt puts them; approximate) that follows every change. Saves into the folder (only what changed, each old file kept as .epsi.bak) or as a .zip. The FTEX textures are read and written by the editor itself (DXT5, zlib chunks, mipmaps as in the original file); every texture written is read back in the tests and matches the picture.
- **Fixed: changing the mode did not show or hide 📂 Database folder and 🗄 Save database files** (since 1.0.34). A note added in 1.0.34 turned the rest of that line into a comment, so the buttons kept the state they had at start; the database-folder label and the "load the database files" message were not updated either.

## Beta 1.0.34
- **📁 Link save folder works at any time, also before an option file is open.** Linking the folder opens its EDIT00000000 at once; in "game database only" the editor moves to "option file + game database" to do it. Before, the button stayed grey until an EDIT file was loaded, so a profile in "game database only" could never reach the option file.
- **A profile changes its mode only in Profiles….** Choosing another mode in the bar used to rewrite the profile's mode silently: after one session in "game database only", ▶ Resume no longer opened the option file. Now the profile keeps its mode, and a note says so the first time the bar's mode differs from it.
- **README:** profiles described; Link save folder; Team.bin limits brought up to date (the home stadium is decoded too).

## Beta 1.0.33
- **Scout DB: Offensive Awareness recalibrated on Epsi's ratings of 131 Serie A players** (new option "Offensive Awareness: creativity", on by default). Measured against what is usual for each role: wingers and box-to-box midfielders whose runs (off the ball) bring few goals (Finishing) go down (Pedro Gonçalves 88→85, Ekkelenkamp 81→78, Fabbian 78→75, Frendrup 75→72), players rated too high for their level go down (Bayo and Gueye 78→75), playmakers go up (De Bruyne 79→81, Nico Paz 78→80, Çalhanoğlu 76→77), elite finishers go up (Kane 96→98, Mbappé 93→95, Lautaro 88→89). Average error to his ratings: 2.04 → 1.65 points. Only midfielders and forwards of OVR about 70 or more (full effect from 74), at most 6 points: about 3,000 players change, the lower leagues are not touched.
- **Scout DB: Defensive Awareness recalibrated on Epsi's ratings of 112 Serie A defenders and midfielders.** Central midfielders never reach 80 and fewer reach 70 (Ferguson 82→78, Rabiot 81→77, Kessié 79→72; Barella 68, Kanté 72); full-backs never reach 80 (Marušić 81→73, Olivera and Çelik 79→76). The top-end spread of Defensive Awareness now follows the player's level (fully from OVR 88, nothing at 80 or less): a little-known defender keeps the converter's value (Heggem 90→86, Rafa Marín 88→86, Lucumí 86→84) while Saliba (93) and Van Dijk (91) stay on top; 4 players reach 90 instead of about 15. Average error to his ratings: 2.64 → 1.68 points (central midfielders 5.4 → 2.5, centre-backs 1.1 → 0.9). Full-backs stay at 3.8: the converter cannot tell an offensive full-back from a defensive one.
- **Scout DB: Finishing by role, and the top opened.** Defenders and central midfielders finish worse than the converter says: each point above 75 counts 0.6 (McTominay 88→83, Frattesi 85→81, Rodri 85→81, Ekkelenkamp 84→80), side midfielders 0.8. The best forwards spread out, as for the other abilities: Kane 93→96, Mbappé and Haaland 92→93, Isak and Messi 88→90, about 6 players at 90 or more (not after 39 years of age). With "Awareness by role" and "Top-end spread" on.
- **Scout DB: Stamina by role** (Epsi's ratings of 59 Serie A players, error 2.21 → 0.95 points). Centre-backs and centre forwards need less of it: −4 (Lautaro 96→92, Ramos 89→85, Tomori 88→84, Gabbia 85→81), at most 88 for a centre-back and 92 for a centre forward or second striker (same rule as centre forwards); central midfielders +1 (Barella and McKennie 94→95, Kessié 89→90). Full from 82, fading to nothing at 74: low values stay. Full-backs, defensive midfielders and wingers are unchanged. With "Awareness by role" on.
- **Scout DB: 98 at most.** No value of the conversion goes above 98; 99 is left to your own edits.
- **Scout DB: Jump by height.** In PES a tall player needs less jump to win headers, so very tall players lose some: −0.6 a cm above 185 cm, at most −8 (Haaland 87→81, Van Dijk 89→83, Lucca 85→77, McTominay 85→80). Short players who jump better than the usual for their height gain up to +0.5 a cm under 180 cm, at most +6 and never over 82 (Lautaro 76→79, Messi 63→68). Outfield players only, with "Awareness by role" on.
- **PES 6 view: goalkeepers.** Defence shows the average of GK Catching, GK Clearing and GK Reach (grey: not a game value, the three stay editable under "Not in PES 6"); Response is GK Reflexes, editable.
- **The program no longer closes by itself while you use it.** It closed after 20 seconds without news from the page: a window in the background (browsers slow it down) or a long job (Scout DB matching, a sync) was enough, and the next action failed with "Failed to fetch". Now the page reports from a background worker that is never slowed down, the program quits a few seconds after the window is closed, and only after 5 minutes of total silence otherwise. If the program is not running any more, the message says so and that nothing was written.

## Beta 1.0.32
- **CSV / Excel export: only the columns of the table.** The CSV now holds what the list shows: ID, name, position, age, nationality, team, OVR, potential and the abilities of the ladder and of the filters (sort by Offensive Awareness → one ability column), then Note and Expected value. The "all stats" box next to the button gives the full table as before (25 abilities, height, weight, PES 6 values, Scout DB match).

## Beta 1.0.31
- **Database tab: ⬇ CSV / Excel.** Saves the players of the current list (with every filter and the ladder) as a table that Excel opens with a double click: ID, name, position, age, nationality, team, OVR, potential, height, weight, the 25 abilities, the PES 6 values PES 2021 does not have (pass speeds, Response, Shot Technique, Aggression, Mentality, Team Work), whether the player is matched in the Scout DB, and two empty columns for your remarks: Note (what is wrong) and Expected value (what it should be).
- **PES 6 view:** the values that are not stored in the game look like the others (same colours and weight, no italic, aligned); only their names stay grey.
- **Fix: Scout DB matched some legends of the "… Classics" teams to a player of today with the same name** (11 sure matches: Adriano with a namesake, Cavani, Falcao, Parejo, Albiol… with their present-day selves): applying the Scout DB could give the legend the values of today. The legends are no longer matched.

## Beta 1.0.30
- **Scout DB top-end spread: also Low Pass and Ball Winning.** Low Pass 90+ for about 23 players, 85+ for about 99 (Messi 95, Bruno Fernandes and De Bruyne 94, Kimmich 91, Modrić 90); Ball Winning 90+ for about 16, 85+ for about 79 (Palhinha 95, Saliba 94, Rodri and Caicedo 92). Forwards get no raise, an attacking midfielder half of it; and with Awareness by role on, a forward's Ball Winning now follows the same table as his Defensive Awareness (about 9% of forwards at 50 or more instead of 34%: Saka 69→58, Kane 65→62, Kvaratskhelia 66→56). With the five abilities, the overall moves by +1 or +2 for 281 players rated 75 or more.
- **PES 6 view: editable, and the missing stats estimated.** The PES 6 stats that come from a PES 2021 ability are edited right there, as in the PES 2021 view. Response, Shot Technique, Aggression, Mentality, Team Work and the two pass speeds, which PES 2021 does not have, are estimated from the player's Scout DB row (when he is surely matched): Response = Anticipation, Shot Technique = Technique + Finishing + Flair, Aggression = Off the Ball (counted twice) + Aggression, Mentality = Determination + Composure, Team Work = Teamwork; Short and Long Pass Speed are the average of Low Pass or Lofted Pass and Kicking Power. They are shown in italic and are not stored in the game. The other PES 2021 abilities follow under "Not in PES 6".

## Beta 1.0.29
- **Sync to FL Mod Studio: report of what was written.** After writing, the editor reads the world file again from the disk and shows how many values changed in how many clubs, with the list club › player › value before → after. If the file on the disk is not the one just written (FL Mod Studio still open and saving over it), it says so.
- **Sync: clear message for the game's own leagues.** The project of FL Mod Studio holds only the squads of the leagues Mod Studio adds or manages (Serie C, League One, 3. Liga…); Serie A, Premier League, LaLiga, Bundesliga, Ligue 1 and the other leagues of the game are not in it, so their players cannot be synced: the window now lists them apart, by club, instead of the old "not found in the project".
- **Player page: PES 6 view.** A PES 2021 / PES 6 switch over the stats shows them as PES 6 listed them (Attack, Defence, Body Balance… Team Work), coloured red 95-99, orange 90-94, yellow 80-89, green 75-79, white below. Each PES 6 stat takes the PES 2021 ability that matches it (Body Balance = Physical Contact, Agility = Balance, Dribble Accuracy = Tight Possession, Dribble Speed = Dribbling, Technique = Ball Control…); the ones PES 2021 does not have (Response, Short and Long Pass Speed, Shot Technique, Aggression, Mentality, Team Work) stay empty, and the PES 2021 abilities with no place in PES 6 (Ball Winning, Aggression, the goalkeeper ones) are listed under it. Read only; the choice is remembered.

## Beta 1.0.28
- **Fix: Sync to FL Mod Studio said "Not written: no "players" in this file"** when the world folder held another .json bigger than the world (a copy, a backup): since 1.0.25 the editor took that file, and remembered it. Now the world file is the one that carries its own name ("world": "_FL26Megapack" in _FL26Megapack.json), whatever was remembered; the file's name is in the Sync window and in any error. Writing also follows any layout of the file (indent of 1, 2 spaces or tabs, Windows or Unix line ends, one line).
- **Scout DB: top-end spread (PES scale).** The conversion squeezed the best values together: only about 19 players reached 85 in Lofted Pass, 67 in Tight Possession, 34 in Defensive Awareness (FL2027's own current players: 62, 103, 78). A new option, on by default, opens the top of these three abilities by rank: Lofted Pass 85+ for about 75 players and 90+ for 17 (Dimarco 91, Alexander-Arnold 92, Yamal 92, Kimmich 93), Tight Possession 90+ for 67 (Yamal and Messi 96, Bellingham 93, Kane 90), Defensive Awareness 90+ for 15 before the limits by role (Van Dijk 91, Saliba 92). Only values of 80 or more are raised, nothing is lowered; a centre forward keeps his Lofted Pass (Kane 87), a second striker gets half the raise. Effect on the overall: +1 at most, for 187 players rated 75 or more.

## Beta 1.0.27
- **Database tab: League and Team filters.** In database mode, pick one league of the game database (from Competition.bin and CompetitionEntry.bin), then one of its clubs, to see only their players; they work together with the other filters and the ladder. Leagues are named by country and division ("Italy · Division 1"): the division comes from the league's internal name where it has one (…_D1_…), otherwise it is estimated from the strength of the squads and marked with ~; leagues of the same strength are shown as groups of one division ("Italy · ~Division 3 · group A"). The internal name and the squad strength are in the tooltip. The League simulator uses the same names. With the option file, the Team menu appears after a league is chosen in the scope menu.
- The "Load Player.bin" warning no longer shows in database-only mode, where Player.bin is already loaded.

## Beta 1.0.26
- **Fix: in 1.0.25 the editor did not work at all** (folders could not be chosen, buttons did nothing): a mistake in the page's code, added at the last change before the build, stopped the whole page. The build now checks the page's code and stops on such a mistake.

## Beta 1.0.25
- **Fix: Sync to FL Mod Studio stopped with "object is not iterable"** when the world folder holds other .json files bigger than the world (a settings file, another project's file…): the editor took the biggest .json for the world. Now it reads the .json files from the biggest down and takes the first one that really is a world of FL Mod Studio (the one used last time first); if none is, it says so and lists the files it found.
- **Database › players: ☐ Hide classic players** next to the list filter: leaves out the legends of the "… Classics" teams (players who play only for them), so the ladders show today's players only.
- **💶 Transfermarkt for single players and free agents**: the Scout DB where it has the player, otherwise his overall from his market value.
  - Player page › **💶 Transfermarkt**: paste his Transfermarkt page (or just type the value). Market value, age, main position and citizenship are read; the overall is the first estimate from value and age, and can be changed. If the Scout DB has him, a button offers its abilities instead. His abilities are moved up or down together until they reach that overall, so his profile stays his.
  - Database › players › **💶 Transfermarkt list…**: paste a list page (free agents, or a league's players). The game's free agents (or else the players of the current list) are found by name, with the value, age and role written next to them; for each one: Scout DB, from value, or leave. Two game players with the same name are told apart by age, or left out.
- The error message now also says **where** it happened (the editor's functions), so a screenshot is enough to find the cause.
- **Scout DB: Offensive and Defensive Awareness by role** (new option, on by default: *Awareness by role (PES scale)* next to *Lower-rated players*). The converter gave too many players good defensive values, and too many forwards top attacking values. Now each role follows a table of competence:
  - Defence: few players defend well, and only in central roles. Full-backs: 70 is already a strong defender, 80 and more only a handful (85 at most). DMFs and CMFs: 70 good and held by few, 80 only the very best (85 at most). Centre-backs go up to 90 and more. Forwards: 50 is already a good defender for a forward, 60 very few, 65 at most.
  - Attack: the strongest forwards keep their values (90 and more: Haaland, Kane, Mbappé…), the good ones (80–89) lose a point at most, the average ones below them (60–79) 1–3 points, so the gap between good and average grows (WF, SS and CF ranked together). In the roles in between (full-backs, DMF, CMF, SMF, AMF) 80 and more is held by the best of the role, 85 at most.
  - Versatile players: a player of OVR 80 or more who is A in two other roles or more (for example Kimmich, Bellingham) gets back half of what the most generous of those roles would give him.
  - It only lowers values (nobody goes up), keeps the order the converter gives within each role, and leaves the lower and middle values as they are. Goalkeepers are not touched.
  - The overall drops a little for the players lowered: on average under half a point for defenders and midfielders, about half a point for forwards (1 at most).

## Beta 1.0.24
- **Fix: "nothing happens"** with 🧩 Sync to FL Mod Studio and 📄 Export CSV for Mod Studio. Both asked a question (a confirmation box) and then opened the folder or file window; the browser opens such a window only within a few seconds of a click, so after reading the question for a while the window silently did not open. Now the explanation is in a window of the editor and the folder / file window opens from its own button:
  - Sync: when the world folder is not known yet (or the browser wants its permission again after a restart), a window with **📂 Choose the folder…** / **✔ Allow <folder>**; with the world folder written in 👤 Profile › Paths (exe) it is not asked at all.
  - Export CSV: a window with the three steps and **📄 Choose the exported CSV…**.
- **No silent failures**: an error nobody caught is now shown in a message (a cancelled window is not an error).

## Beta 1.0.23
- **👤 Profiles** (header button): your preferences and folders are remembered, one profile per setup (for example "FL 2027" and "PES 2021", or one per patch).
  - Each profile keeps: theme, game, mode (option file / + database / database only), the page at the start (or the last one used), and its folders: save folder, database folder, faces folder, SiderAddons, FL Mod Studio world, .cpk files.
  - **▶ Resume** at the start: one click opens the profile's folders, the EDIT file of the save folder and the database, in its mode and page.
  - The exe keeps the profiles in `%APPDATA%\Epsi Football Editor\profiles.json` (outside the browser: a new browser or cleared browser data does not lose them; the file before each change is kept as `.bak`). Without the exe they are kept by the browser. Export / import of the profiles in the profile window.
  - Switching profile restarts the page; deleting one forgets its folders and touches no file.
- **📁 Paths opened by the exe** (profile window › Paths): write the full path of the database folder, the save folder, SiderAddons and the FL Mod Studio world folder (pasted from the address bar of Windows Explorer) and the exe opens and saves those folders itself — **no folder window and no permission question** any more, Resume included. sider.ini and the faces folder come from the SiderAddons path.
  - The exe opens only the folders written in your profiles and what is inside them (a path outside, or with `..`, is refused), and answers only to the editor's own page. Files are written to a temporary file first, then put in place.
  - Each path is checked in the window (✔ found / ✖ not found). Without a path, or without the exe, the folders are chosen in the browser as before.
- **🎨 Themes**: 🌙 Dark (as before), ☀ Light, ✦ Dark & gold — header menu, kept in the profile.
- **🧩 Sync to FL Mod Studio** (Players tab, Database mode — replaces "Send to FL Mod Studio"): every change you made in the database goes into the world project of FL Mod Studio (for example `_FL26Megapack.json`), so that Mod Studio shows it and its next pack keeps it. **It can be run again at any time**, after an update of the world too: it works out your changes from the original files of the folder (.bak) and writes them again.
  - Values of the players (abilities, positions, body, nationality, foot, weak foot, form, injury, playing style — all 22 styles now —, skills, COM styles, name, age with the year of birth) and shirt numbers.
  - **Transfers**: a player who leaves a club is taken off it (`remove` of his place, or out of the `join` list), a player who comes is added (`join`, with Mod Studio's own data of the player carried with him); a player back at his club gets his place back.
  - A club with no entry in the project yet gets one.
  - Only the clubs that change are written again: the rest of the file stays byte for byte as it was; a dated copy of the world file is kept before writing. The world folder is remembered.
  - Listed, not synced: players created in the editor (Mod Studio gives its new players its own ids at the build); players whose place in Mod Studio's squad has no name in the project (a squad Mod Studio generates: import its CSV once from the team page); a name found twice in one club.
  - A warning when more than 3,000 players differ from the .bak files (old .bak files of another world would be written as your changes).
  - Checked on the FL26 Megapack world: values, a transfer between two A-League clubs, a player leaving a `join`, a new club entry; outside the clubs written the file is identical.

## Beta 1.0.22
- **Fix: Export CSV for Mod Studio put players on the wrong player** (found on the Messina: Kragl's values went on ID 159841). FL Mod Studio's CSV import puts each row on the player at the place `player` of its squad and ignores `player_id`; those places are Mod Studio's own order and are not in the game files. Now the button asks for **the CSV of the same club exported from Mod Studio**, and writes your squad into it: every player on his own place (found by his ID), with his values from Player.bin; rows of players no longer in the squad stay as Mod Studio had them. Saved as `<team> (Epsi).csv`.
  - Players of the squad that Mod Studio's squad does not have (created or moved in the editor) cannot go in through its CSV import: they are listed.
  - Checked: places kept by ID on a shuffled file, all values equal to Player.bin.

## Beta 1.0.21
- **📄 Export CSV for Mod Studio, on the squad page** (Squads › Database, the team's page) — replaces "Send to FL Mod Studio" there: one click saves `<team>.csv` in FL Mod Studio's own club format (the same 102 columns as its export, BOM, CRLF), with the squad as it is now in Player.bin / PlayerAssignment: names, numbers, order, positions, body, abilities, skills, COM styles, weak foot, form, injury, playing style. Import it in Mod Studio with its CSV import. No world file or Mod Studio export is needed.
  - Checked on Adelaide United against Mod Studio's own data: header identical, values equal (the few differences are players changed outside Mod Studio).
  - The `player` column (the place in Mod Studio's squad) cannot be read from the game files: the squad order is used. Mod Studio's import is expected to match players by `player_id`: to be checked in Mod Studio.
- **Fix: stronger foot in Player.bin was read and written on the wrong bit** (509 instead of 514). Checked against FL Mod Studio on 5,997 players: bit 514 matches all of them, 509 only 62%. Before this version the foot shown in Database mode was wrong for about a third of the players, and a foot changed in Database mode (player page, Scout DB and pasted imports, new players) changed bit 509, which the game does not use as the foot: those players keep the foot they had in the game. Set the foot again where it matters.
- Send to FL Mod Studio (Database tab) now also sends the stronger foot.

## Beta 1.0.20
- **🧩 Send to FL Mod Studio on the squad page** (Squads › Database, the team's page): the players of that squad you changed go to FL Mod Studio, the right way for the club:
  - a club **in the world file** (a real club Mod Studio keeps changes for): written into its places there, after a list of the players and values (a dated copy of the file is kept);
  - a club **Mod Studio generates** (for example an Eccellenza club): export the club's CSV in Mod Studio and choose it; the editor fills it with your changes and saves `<club>.epsi.csv` to import in Mod Studio. Players of the squad not in Mod Studio's file (created in the editor, or joined in the editor) are listed.
  - The world file is read once and its folder remembered between sessions.
  - The button of the Database tab stays, to send every changed player at once.

## Beta 1.0.19
- **🧩 Send to FL Mod Studio › club CSV files: the squads Mod Studio generates.** Export the CSV of each club you want in FL Mod Studio (for example the Eccellenza clubs), all in one folder, and choose that folder: the editor fills each file with your changes and writes it next to it as `<club>.epsi.csv`, to import in Mod Studio (its CSV import).
  - Each player is found by his ID (the `player_id` of the file; `player` is his place in Mod Studio's squad); only the values you changed in Player.bin go in (name, age, positions, abilities, skills, COM styles, weak foot, form, injury resistance, playing style), the rest of the row stays as Mod Studio exported it.
  - The exported files are not changed; a file with nothing to change is not written; the file's own format (BOM, line ends, quotes) is kept — checked: with nothing to change the file comes out byte for byte the same, with one player changed only his line changes.
  - Players created in the editor, and players who joined a club in the editor, have no place in Mod Studio's file: they are not in it.

## Beta 1.0.18
- **Fix: sider.ini could not be opened** ("Name is not allowed"). Edge and Chrome do not let a web page open `.ini` files, and hide them from folder lists: the Sider tab, the faces folder and the record-limit check could not read or change sider.ini. Now **the exe reads and writes it itself**: the first time, paste the full path of your SiderAddons folder (from the address bar of Windows Explorer); it is remembered.
  - The exe touches only a file named `sider.ini` that is already in that folder, keeps a dated copy before every save, and answers only to the editor's own page (a key made at every start; other web pages, or a request from another address, are refused).
  - In a browser without the exe, sider.ini is picked by hand and the changed file is saved for you to put in its place.
  - The SiderAddons folder is recognised by its livecpk / modules folders as well, since the browser hides sider.ini.

## Beta 1.0.17
- **🧩 Send to FL Mod Studio…** (Database tab). FL Mod Studio shows, and builds its pack from, its own project — the **world file** (for example `_FL26Megapack.json`) — not the database files the editor changes: that is why it did not show them, and why a pack wrote over them. Now the players you changed in Player.bin are written into the world file:
  - each player at **his own place** in the world, found by the name Mod Studio has for him (his name in Player.bin before your change) or, for a player who joined a club, by his ID;
  - the fields you changed: name, age (and the year of birth with it), height, weight, nationality, registered and playable positions, the 25 abilities, weak foot, form, injury resistance, skills, COM styles and playing style. The rules of every field were checked on 6,000 players of the gigapack (the same values in the world and in Player.bin);
  - **only the lines of those fields change**: the rest of the file stays byte for byte as it was (checked on a 245 MB world: the project read back equals the old one plus the changes); a dated copy of the old file is kept (`<world>.json.YYYY-MM-DD.epsi.bak`);
  - before writing, the dialog lists every player and value to write, the players not found and the ones left out.
  - **Not sent yet:** players of squads that Mod Studio **generates** (for example an Eccellenza club it has no changes for: their places are numbered by an order the editor does not know yet), players created in the editor, transfers, the stronger foot, the playing styles not seen in the world. Close FL Mod Studio before sending.

## Beta 1.0.16
- **Fix: the Master League page was very slow in a database mode** (1.0.14–1.0.15). With many players marked DB ✎ (for example a whole import into Player.bin), the list of changed players was built again for every player of the page, and every changed player was decoded in full only to be counted: with 26,000 marked players, drawing the page took 74 s and choosing another team 25 s. Now the list is built once and counting does not decode: 0.6 s and 0.08 s.
- **Master League › ⏩ Simulate next days › …and set their result by hand.** With *Also my own matches*, every match of your club stops before it is written and shows the two line-ups with the editor's simulated result, to change:
  - the **score** (90 minutes; extra time and penalties for a cup tie), the **goals**, **assists**, **rating** and **minutes** of each player and his **line** (defence, midfield, attack), and a player of the line-up **swapped** with one of the squad;
  - **⚽ Goals to the players from the score** spreads a score you typed over the players (scorers and assists by line, as the simulation does); **↺ Simulated result** goes back to the editor's result;
  - **✔ Write this result** checks that the players' goals add up to the score and that no side has more assists than goals; **Leave it to the game** (or closing the window) does not write the match: the game plays it.
  - Written as every simulated match (fixture, the 11 players of each side with goals, assists, rating and minutes, the clubs' tables, scorer lists). Checked by reading the save back: score, scorers, assists and ratings as set.

## Beta 1.0.15
- **Much faster loading**, most of all with a patch such as the gigapack (135,000 players):
  - **Pages are drawn when first opened.** Loading used to draw all 12 pages at once although one is on the screen; Global Adjust and Managers go through every player. Now only Squads and the page in view are drawn, the others the first time you open them.
  - **Player.bin is read faster:** for the list of players only abilities, position, age and names are decoded (the rest when a player is opened); the list is identical to before (checked on all 135,094 players).
  - **Bits are read a byte at a time** instead of one bit at a time (option file, Player.bin, Master League; checked identical on 2 million reads).
  - Measured: opening the database folder of the gigapack 6.9 s → 1.2 s (the longest freeze 4.5 s → 0.7 s); EDIT + Player.bin + PlayerAppearance.bin 2.1 s → 0.55 s.
- **Fix: "no sider.ini" with the SiderAddons folder chosen.** The editor looked only for the exact name `sider.ini`. Now it also finds it whatever the letter case and with an extension that Windows may hide (`sider.ini.ini`, `sider.ini.txt`), and when it still cannot open it the message tells the browser's own reason and the `.ini` / `.txt` files it sees in the folder. The same for `map_teams.txt` and `fl26world.txt`.

## Beta 1.0.14
- **Bring to ML from the game database.** Players changed straight in **Player.bin** (database modes) can be brought into a Master League save like the option file's: in the Master League tab they show *modified in DB*, have the ➜ button, count in **Bring all modified players**, and the player page offers Bring to ML.
  - *Keep career development* adds (Player.bin now − Player.bin as it was) to the value of the save, the original being **Player.bin.bak** of the database folder (kept by the editor before its first save), or the file as it was read in this session; without either, the values are copied (*Overwrite*).
  - A player modified in both the option file and Player.bin is taken from the option file, which the game uses first.
- **Fix: the look of database players was not written by 🗄 Save database files** (1.0.13): only the yellow *💾 Save PlayerAppearance.bin* button of the Appearance section wrote it, and the changes were lost on closing. Now 🗄 Save database files lists PlayerAppearance.bin and writes it too, the save button shows as soon as a look changes, and the first change says that it is in memory until saved.
- **Fix: fl26world.txt was checked only when the faces folder had been set up**, so a player added by a patch kept FL Mod Studio's pack face over the look you gave him, without a word. Now the SiderAddons folder of the Sider tab is used as well, and when the editor does not know it, the first change of such a look asks for it.
- **Sider › Stadiums:** the stadiums of StadiumServer (`SiderAddons\content\stadiums`) are read from their folders, **your downloaded ones included**, and the teams of `map_teams.txt` are listed with their stadium.
  - Change a team's stadium from the list of folders, take a team's line out, or **＋ Give a stadium to a team…** (search by name with the database or option file loaded, or type the team ID).
  - The stadiums not given to any team yet are listed. The game stadium number of a line is kept (009 for a stadium you add, as the file's own added stadiums; the number of the stadium's other lines when it already has some).
  - **💾 Save** writes only the lines touched (new teams under *#Addons Stadiums*), keeps a dated copy (`map_teams.txt.YYYY-MM-DD.epsi.bak`) and asks first if another program changed the file. Restart Sider and the game.
- **New tab: Sider.** Reads `sider.ini` from the SiderAddons folder (the same one chosen for the faces folder, or chosen here, and remembered):
  - **cpk.root** folders and **Lua modules** listed in their order, each switched **on / off** (a switched-off line keeps its place with a `;` in front, as Sider ignores it) and moved **up / down**; whether its folder or `.lua` file is there is shown;
  - the `*.enabled` settings (livecpk, lua, luajit.ext, overlay…) switched on / off;
  - the **FL26 Mod Studio** block is marked: switching off or moving one of its modules is asked first (Mod Studio writes the block again when it installs its modules); a warning when `fl26appcap.lua` does not come before `fl26regen.lua`, or `luajit.ext.enabled` is missing;
  - **💾 Save sider.ini** changes only the lines touched (tabs, other lines and Windows line ends as they were), keeps a dated copy (`sider.ini.YYYY-MM-DD.epsi.bak`) and asks first if another program changed the file since it was read. Sider reads it when it starts: restart Sider and the game.

## Beta 1.0.13
- **📦 .cpk… — the game's packages are read, never changed.** Choose the `.cpk` files of the `Download` folder (of the game or of a patch): the editor reads only their table of contents, then the files it needs from inside.
  - **Minifaces** of the `.cpk` files are shown on the player page (they are WESYS-compressed DDS: unpacked by the editor) and can be the start for ✎ Edit and ⧉ From player… (the result goes to the editor's own folder, unpacked).
  - **PlayerAppearance.bin** is read from the last `.cpk` that has it when none was loaded from the addon.
  - Among several `.cpk` files the one whose name sorts last wins (`data_s26272` over `data_s26271`), as later updates do; folders come first. The files are remembered: next time **📦 .cpk…** offers to read them again.
- **FL Mod Studio's faces (`SiderAddons\modules\fl26world.txt`, read by fl26regen.lua):** a new player of the world listed in `newfaces` gets a face of Mod Studio's pack in the game, his portrait request is sent to the pack's, and the pack face is written over his look, so a miniface or a look of yours would not show.
  - The player page says so (*FL Mod Studio gives him a face of its pack…*) with **Use his own look and portrait**.
  - After you save a miniface, the editor offers to let him show his own portrait (he goes to `newfaces3d`: the pack's 3D face, his own portrait); after you change or create his look, to let him keep his own look (taken out of `newfaces`, `newfaces3d` and `faceapp`).
  - Only his ID is taken out (a range is split around it); the old file is kept as `fl26world.txt.epsi.bak`. A rebuild of FL Mod Studio writes the file again.
  - Read from the SiderAddons folder chosen for the faces folder.
- **Record limit of PlayerAppearance.bin:** the game holds 30,023 records, 64,999 with `fl26appcap.lua` in sider.ini (more crashed Edit). Creating a record past the limit is refused (64,999) or asked first (30,023, when sider.ini has no fl26appcap.lua).
- **The look of database players can be changed and created** (database modes), straight in **PlayerAppearance.bin**:
  - a player **without a record** (most of those added by a patch such as the gigapack): **＋ Create his record** with a neutral look (the most common value of every field among the game's players) or **＋ Create it from another player's look…**;
  - a player **with a record**: every decoded field can be changed (skin, eye colour, forehead, cheeks, eyelid, nose, lips, chin, ears, facial hair, hairstyle, length and colour, the 14 body sliders), and **👤 Copy look from another player…**;
  - **💾 Save PlayerAppearance.bin** writes it, compressed like the game's own, into `common\character0\model\character\appearance` of the addon opened with 📂 Database folder (created if missing); the original is kept as `PlayerAppearance.bin.bak`. New records are kept in ID order; the other records are not touched.
  - Without PlayerAppearance.bin loaded, the editor starts a new one with the first record created.
- **Fix: ⬆ Replace did nothing after the faces-folder message** (1.0.12). The browser opens a folder window only right after a click, and the editor asked for the SiderAddons folder only after the picture had been chosen, when that moment had passed; the error was not shown. Now the faces folder is set up (or connected again after a restart) **before** the picture is chosen, then the editor asks you to press the button again; the same for ⧉ From player… and ✎ Edit. A window blocked by the browser is now told, not hidden.

## Beta 1.0.12
- **One minifaces folder of the editor, the same for everyone:** `SiderAddons\livecpk\_EpsiFaces\common\render\symbol\player`.
  - Every miniface the editor writes (⬆ Replace, ⧉ From player…, ✎ Edit, Copy look) goes there and **nowhere else**: the minifaces of the patch, of FL Mod Studio and of facepacks are never changed.
  - The first time, the editor asks for the SiderAddons folder, creates the folder and puts `cpk.root = ".\livecpk\_EpsiFaces"` **first** in `sider.ini` (the old one kept as `sider.ini.epsi.bak`), so the game shows these minifaces instead of the patch's.
  - The folder is remembered: after a restart, **🔌 Connect faces folder** (one click, the browser asks for permission again).
  - It is looked in first; then the other folders, which are only read: the addon opened with 📂 Database folder and any added with **🖼 Read from…** (the addon, `common` or `player` itself).
- **Fix:** with 1.0.11 a miniface could not be saved when no folder had been set up ("No minifaces folder the editor can write into"): now the editor sets up its own folder.

## Beta 1.0.11
- **New face settings decoded** from a player edited in the game (Alessandro Nunziante, Arezzo). They are editable on option-file players and shown on database players:
  - **sure:** chin height, upper eyelid type, upper lip type, facial hair (0 = none, 1–15);
  - **eye colour:** 6 is grey and 7 is light blue;
  - **to be confirmed (marked \*):** forehead type and cheeks type may be the other way round, and so may nose height and ear length.
- **Hair decoded** from two players edited in the game (Nunziante and Illanes, Arezzo): **style** (1 normal, 2 dry, 3 mohawk, 4 afro, 5–6 braids, 7 special), **length** (1 shaved … 5 long) and **colour** (the game's numbers; stored as 8 minus the number: 2 blond and 6 black checked, the other names are guesses). Editable on option-file players (a new *Hair* row), shown on database players.
- **Real minifaces on the player page.** The editor reads the game's portraits (`common\render\symbol\player\<player ID>.dds`, DXT1/DXT3/DXT5 or uncompressed) and shows the player's own miniface in the Appearance section, of option-file and database players, also those without a PlayerAppearance.bin record.
  - Found by itself in the addon opened with 📂 Database folder (its `common\render\symbol\player`).
  - **🖼 Minifaces folder…** adds other folders (the game's, a facepack's, another Sider addon's): they are looked in in the order you add them, like Sider's cpk.root. The folder picked can be the addon, `common` or `player` itself.
  - When a player has no miniface, the drawing below is shown; with one, *Show the drawing* still shows it.
  - **⬆ Replace:** an image (PNG, JPG…, cropped to a centred square) or a DDS becomes the player's miniface, saved as a 128×128 DXT5 DDS like the game's own, as `<player ID>.dds`. The old file is kept as `.bak` once.
  - **⧉ From player…:** the player gets the miniface of another one (for example a classic version of the same player, such as Ronaldinho 96898 → 1631).
  - **Copy look from another player** (option-file players) offers to copy his miniface too.
  - **✎ Edit:** changes the real miniface, with *before* and *after* side by side: zoom and position, brightness, contrast, saturation, warm / cold, **skin darker or lighter**, **hair colour** (black, browns, blonds, red, grey, white, with strength) and darker / lighter, **stubble or a short beard** added. Skin and hair are found by colour and by place (*show skin / hair areas* shows what will change). Saved as DXT5, the old file kept as `.bak`. Hairstyle and face shape cannot be changed on a flat 128×128 picture.
  - Minifaces are written into the first folder of the list the editor can write into; if an earlier folder already has that player's file, the editor asks first (Sider would keep showing that one).
- **Face preview** on the player page, redrawn from scratch in the style of the game's minifaces: head and shoulders, grey shirt with white collar, the form made with soft light and shade (no outlines), skin texture, eyes with iris and highlight, coloured lips, facial hair as stubble or beard. It follows skin and eye colour, head shape, chin, nose, ears, eyelids, lips, facial hair, and now hairstyle, hair length and hair colour. An idea of the look, not the game's model.
  - **Option-file players:** next to the Appearance fields; it changes as soon as a value is changed.
  - **Database players:** a new **Appearance** section, read from PlayerAppearance.bin (read only for now).

## Beta 1.0.10
- **📂 Database folder opens the addon's `common` folder** (for Sider: `SiderAddons\livecpk\<addon>\common`). The editor finds the database files in `etc\pesdb` and **PlayerAppearance.bin in `character0\model\character\appearance`**, where the game reads it from. The addon folder and the `pesdb` folder itself work too (from `pesdb` the appearance is not reached: the log says so). The changed files are still written into `etc\pesdb`; PlayerAppearance.bin is only read.
- **Database: the option file's remaining tools.**
  - **Call-ups › Database › 📋 From Transfermarkt:** paste a national team's squad page; the players are matched by name, age and nationality, the squad is replaced and the line-up picked. A **nationality** button on squad players of another country changes it in Player.bin.
  - **Transfers › 📋 From Transfermarkt** follows *Write transfers to*: database or both, not only the option file.
  - **Manager effect** on database squads (apply / remove, straight in Player.bin), and **manager attributes** for every Coach.bin manager (Managers › Database: average and Attributes).
  - **Game Plan › Database:** the whole **Plan Library** (formations, historical plans, your own; positions and instructions), *＋ To library*, *Copy to the other tactic*, *Copy phase to all*, and **⬆ Tactics file** (`.PES2021_tactics`, its first preset). Plan Library › *Apply to a team* reaches database teams too, and the Plan Library is shown in game-database-only mode.
  - **Global Adjust › Shorten names** writes database players straight into Player.bin in the database modes.
  - **↺ Restore originals** (Database tab): the players of the current list get their values back from `Player.bin.bak`, or from another copy of Player.bin you pick.
- **Fix: Transfermarkt matching picked the legends of the "… Classics" teams** for some real players (call-ups and transfers): legends are left out now.
- **Fix: called-up players showed their national team as club** (players list, call-ups): the club comes first now.

## Beta 1.0.9
- **Player page: the coloured ability rows are the editing fields.** Type the new value straight in the row. The separate grid of ability fields is gone. This applies to option-file players, and to database players in a database mode.
- **Playable positions on a smaller pitch to the right of the abilities** (A → B → C; Shift+click to register), on every player page: option file, database (instead of a list of menus) and Master League.
- **Much faster editing.** Every change used to redraw every page and rebuild the list of all players (135,000 in a gigapack). Now only the player's own row and his teams' ratings are refreshed, and the other pages are redrawn once, when the player page is closed. A change takes about 0.1 s instead of about 0.8 s.
- **The same editing everywhere.**
  - **Option-file mode:** a database player's ability rows can be edited too; the first change makes him a modified player of the option file.
  - **Master League player page:** a card (overall in the career, role, playing style, age, nationality) and the abilities as coloured, editable rows. The table that compares with the database and the option file is folded underneath.
- **Faster everywhere, most of all with a gigapack.**
  - **Potential** is computed only for the players shown: building the list of 135,000 players took about 4 s, and took about 2 s once only this was changed.
  - **Squad changes** (transfer, release, sign, call-up) refresh only the clubs of the players instead of rebuilding the list: the first search after one takes 0.2 s instead of 2–4 s.
  - **After a change only the page in view is redrawn;** the other pages are redrawn when opened. Closing a player page after a change takes 0.15 s instead of about 4 s.
  - **Master League edits** redraw the career page once, when the player page is closed.
## Beta 1.0.8
- **Warning for the game's placeholder Player.bin.** The Player.bin inside PES 2021's base archive (`dt10_x64.cpk`) calls every player "name", with blank abilities. A patch such as Football Life 2025 loads its own Player.bin after it. Loading the placeholder made every squad show "name" and 40s. The editor now recognises it and says where the patch's real Player.bin is usually found. The FL2025 option file itself opens normally, with the PES 2021 key.
- **Player page: abilities in one column** (name, bar and value on one line) and the **playing style on the card**, under the name, next to overall and potential.

## Beta 1.0.7
- **Master League: nationality.** It is decoded in the career save: byte 144 of each player's record, where it equals Player.bin on 25,865 of 25,866 players of a FL career. It can be changed on the Master League player page. **Bring to ML** now carries a nationality changed in the option file too. A career keeps its own copy of the players, so a nationality changed only in the option file or in Player.bin did not reach an existing career.
- **🎯 Set overall** on every player page: option file, Player.bin and Master League. Type the overall you want: every ability is moved by the same number of points until the overall in his registered position is that one, so the profile stays.
- **Database teams: stadium names always shown.** The names come from the option file's stadium list, also in game-database-only mode (the EDIT kept aside is read), or from a built-in list of the 34 stadium names of FL2027, which covers every stadium the gigapack's teams use except 0 and 19. The team card also shows the stadium name the option file gives that team.
- **Any stadium ID** ("Other stadium ID…"), to try the game's stadiums that no team uses, such as the training ground. Its ID is not known: test it in the game.
- **Fix: database leagues mixed different competitions** (Juventus and Milan in a gigapack league they do not play in). A competition's ID takes two bytes: byte 5 + byte 7 in Competition.bin, byte 8 + byte 11 in CompetitionEntry.bin, where byte 9 is the team's place. Only the first byte was read, so competitions sharing it were merged. With both bytes, all 704 entered competitions are found in Competition.bin. Italy now shows Serie A, Serie B and the Serie C groups with their own teams. Squads › Database, Leagues › Database and the league swaps use the right competitions.
- **Scout DB matching: ages of an older season.** A patch database can hold ages two years old (the gigapack does). The editor now measures that offset on the players with one same name in both files, separately for Player.bin and the option file, and takes it off before comparing ages. Name, club, nationality and position keep their weight. On the gigapack's Serie C: 552 sure matches instead of 334, and 5 doubtful instead of 223.
- **Database mode: more of the option file's tools.**
  - **🏆 Ladder** (Squads › Database): the teams of the selection (country, league, national teams or all) ranked by Team / DEF / MID / ATK rating.
  - **National teams** filter in Squads › Database.
  - **Managers › Database:** every manager of Coach.bin with his teams. Names and **nationality** can be changed: nationality is decoded at bit 32, equal to the option file's on 745 of 745.
  - **Match Sim with database teams:** squad, starters, bench, captain and penalty taker from PlayerAssignment.bin, formation from TacticsFormation.bin. Match Sim and Managers are now shown in game-database-only mode too.
  - Database squad rows: **⚡ Paste & apply** straight into Player.bin, **⚽ Scout DB** and **✚ injured / out of squad**.
- **Fix: renamed managers kept the old name in the game.** Coach.bin holds the name twice, at bytes 8 and 54 (equal on all 5,474 managers), and only the first copy was written. Both are written now, and managers renamed by earlier versions get the second copy fixed at the next save.
- **📦 Database patch: your changes survive a rebuild of the patch.** FL Mod Studio and similar tools rebuild the database files from their own project, writing over the editor's changes.
  - At every save into the database folder, the editor writes `Epsi_Football_Editor_patch.json`. It holds only what the editor changed compared with the `.bak` originals: records by ID, bit by bit (players, teams, managers), new players, squads, competition places and tactics. It also holds a fingerprint of every file.
  - When the folder is opened again and the files no longer match their fingerprints, the editor offers to **apply the patch again on top of the rebuilt files**. The rebuild's own updates stay; where both changed the same value, the editor's is kept; squads changed by the editor replace the rebuilt ones. Then the rebuilt files become the new `.bak` originals.
  - **📦 Apply patch file…** (Squads › Database) applies a patch kept elsewhere.
  - Tested by rebuilding the files from the originals with a change of their own: the editor's team name, manager, squad and new player came back, and the rebuild's change stayed.
- **League season with database leagues** (Match Sim › League season): every league of the game database is in the list, by country.
- **Call-ups › Database:** the national teams of the game database, with call up, replace, drop and ⚡ auto call-up (best 26 by quota, then the line-up on the team's formation). Players stay in their clubs. The legends of the "… Classics" teams are left out unless ticked.
- **Team ratings on the game's scale.** DEF / MID / ATK were the plain averages of the best eleven, too high for weaker squads: Messina showed 54 / 57 / 54 against 39 / 51 / 48 in the game. The game stretches them below the top, most of all in defence. Each line is now calibrated on five teams read in the game (Inter, Monza, Arezzo, AlbinoLeffe, Messina): DEF within about 1 point, MID within 2, ATK within 5. Ladder and team pages, option file and database.

## Beta 1.0.6
- **＋ New player in Player.bin** *(experimental, database modes)*: Database tab and every database team page. A new record is added to Player.bin with the **ID you choose**: use the ID a facepack uses for a player, and his face should be found by that ID. The new player starts as a copy of a player of the same position (for every value the editor does not know), then gets name, shirt name, nationality, position, age, foot and an overall (abilities moved together). The editor checks that the ID is free in Player.bin and in the option file; it cannot see other Sider addons.
- **📋 Real players from Transfermarkt: create the real players left without a place** as new players in Player.bin in that squad (new IDs, up to 40 players), with Scout DB abilities or the overall from value / level.
- **Database teams: home stadium and country** (Team.bin). The stadium is decoded at byte 60, where it equals the option file's stadium on 687 of 745 teams: the list shows each of the game's stadiums with its name, when the option file has one, and the teams that play there. A stadium added with Sider's stadium server is assigned in Sider's own map file.
- **Team colours are not in Team.bin.** Compared with the option file on 745 teams, no field matches them, so they cannot be changed in the database (the option file still holds them for its own teams). Rivals and banners are not in Team.bin either.

## Beta 1.0.5
- **Fix: 📋 Real players from Transfermarkt, "Abilities from the Scout DB" seemed not to work.** The players were imported from the Scout DB, but the option "Overall from the market value" (on by default) then moved them to the overall from their value. Players found in the Scout DB now keep the Scout DB overall. A separate tick moves them to the value / level overall too.
- **More players found in the Scout DB.** The match used to need the same name and the same year of birth. It now also accepts a year apart, or the same initial + surname with the same year. Several candidates are told apart by nationality; players still impossible to tell apart are left out.
- **📋 Real players from Transfermarkt: made-up players for the places left over.** When the Transfermarkt squad is shorter than the team's, the squad players left over can get a made-up name and nationality from the team's country, and the level set for players without a value. The first names and surnames come from the real players of that nationality in Player.bin, as often as they occur. A made-up name is never the name of a real player in the file, and is used once only. Abilities are moved together to the level, so each player's role and profile stay.

## Beta 1.0.4
- **📋 Real players from Transfermarkt: overall from the market value and age.** The value is the baseline and the age corrects it, as a first indicative value.
  - At 25–29: 25 k → 53, 100 k → 55, 300 k → 60, 1 M → 66, 10 M → 77, 40 M → 84, 100 M → 88, 200 M → 91.
  - Young players are valued above their level: up to −7 at 19 (19 years and 10 M → 70). This fades out at the very top (18 years and 200 M → 91).
  - Old players are valued below their level: up to +18 at 40 (40 years and 1 M → 84).
  - Both age corrections shrink at the lowest values, where values bunch up near the floor.
- **Players with no market value** (lower divisions, shown "-" on Transfermarkt) get a **level** you choose for the squad, with presets Serie A 78, Serie B 71, Serie C 64, Serie D 58, Eccellenza 53, Promozione 49. Inside the squad their order follows the patch's own ratings, with a small age correction. Left empty, they keep their abilities.
- **How the overall is reached.** The player's abilities are moved together to reach the overall in his real role, so the profile is kept. With the Scout DB option, the Scout DB profile is used instead and moved to that overall. Every value can be changed in the preview.
- **"Keep this squad's level"** uses the values only to rank the players, for when the rest of the league keeps the patch's ratings.
- Market values are read in €m / €k and in the Italian, German and Spanish formats.

## Beta 1.0.3
- **📋 Real players from Transfermarkt** (Squads, on every team page: option file and database). For patch teams with invented players, such as those of FL Mod Studio: paste the real club's Transfermarkt squad page (English, Italian, German or Spanish) and each real player takes the place of one squad player.
  - What changes: name, shirt name, age, nationality, registered position and shirt number.
  - The pairs are chosen so that the invented players' abilities fit the real roles best (goalkeepers only with goalkeepers), and each pair can be changed by hand.
  - Players found in the Scout DB (same name and year of birth) can bring their own abilities. The option is off when the Scout DB scale is far from the squad's.
  - Optional: release the squad players left over, and run an auto line-up afterwards.
  - Database teams are written to Player.bin and PlayerAssignment.bin, option-file teams to the EDIT file.

## Beta 1.0.2
- **Player page of a database player: Quick adjust %** (database modes), as for option-file players: all abilities or one group (attacking, technical, physical, defending, goalkeeping) by a percentage, kept within 40–99, straight in Player.bin.

## Beta 1.0.1
- **Fix: names changed in Player.bin did not show in the game** (database modes). Each Player.bin record holds the player's name twice (they are equal on 26,393 of 26,395 FL players), and only the first copy was written: the game kept showing the old name while the new abilities worked. Both copies are written now. 🗄 Save database files also fixes the players renamed by earlier versions: automatically for the players marked DB ✎, and for all the others with a tick in the save dialog (for files saved without the database folder).

## Beta 1.0
First public version since Alpha 0.97. **New name: Epsi Football Editor** (formerly FL2027 OF Editor By Epsi). The full list of changes is in the Alpha 0.98 – 0.99.26 entries below. In short:

**New in this version**
- **Dated backups.** With *Link save folder*, a copy of `EDIT00000000`, `ML00000000` and `LG00000000` is kept once per day as `<name>.YYYY-MM-DD.backup` and never overwritten, next to the usual `.backup`. Without a linked folder, the editor warns before writing a Master League save it cannot back up.
- **EXPERIMENTAL labels** on what is not confirmed in the game yet: the database modes, database league swaps, the set-piece flags of database line-ups, and the season change after matches written by ⏩.
- The README has been rewritten: the three modes, the database folder, backups, and what is confirmed in the game.

**Since 0.97**
- **Three modes:** option file; option file + game database; game database only. Database files: Player.bin, Team.bin, Coach.bin, PlayerAssignment.bin, Tactics.bin, TacticsFormation.bin, Competition.bin and CompetitionEntry.bin, read from and written back to the patch's database folder (📂), with `.bak` originals.
- **Database sections** next to the option-file ones in Squads, Game Plan, Transfers, Leagues and Competitions. Database players are shown and edited straight in Player.bin, including skills, COM styles, weak foot, form and injury resistance. There is an auto line-up for every database squad, and DB ✎ marks with a change list.
- **Master League:**
  - ⏩ Simulate next days writes matches, the career date, the game's tables and scorer lists, with cups, extra time and penalties, and stops at the season end;
  - 🧮 Repair tables;
  - 🏠 Overview and 📊 season stats of every competition;
  - 🩺 Diagnostics and 🔬 Compare saves (.mldiff);
  - Bring to ML fixes and 🩹 Repair.
- **Scout DB:** about 142,000 players rated by Epsi's converter, with a skills / COM model calibrated on the game. It can be imported straight into Player.bin, with no 30,000 limit.
- **Overall rating** rebuilt from 249 test players read in the game.
- **Call-ups and Transfers from Transfermarkt.** National teams are grouped by region. Reset edits, Create player with a chosen ID, the Appearance section, and many fixes.

## Alpha 0.99.26
- **New name: Epsi Football Editor** (formerly FL2027 OF Editor By Epsi): it now edits the option file, the game database files and the Master League / League saves of PES 2021 and Football Life. Saved data (manager data, preferences) are kept. The database change list is now `Epsi_Football_Editor_changes.json`; the old `FL2027_Editor_changes.json` is still read.
- **New mode: game database only.** Mode menu › "game database only": works without an option file, on the database files alone (📂 Database folder opens right away). Squads, Game Plan, Transfers, Leagues and Competitions show only their Database section; player changes (player page, Scout DB, Global Adjust, paste) go straight into Player.bin; Plan Library, Call-ups, Managers, Match Sim and League mode (option-file tools) are hidden, and the option file cannot be saved. An EDIT loaded before is kept aside and comes back when you switch to another mode.

## Alpha 0.99.25
- **Player page: database players show everything read from Player.bin.** Skills, COM playing styles, weak foot, form, injury resistance, attitude, reputation, playing style and playable positions (the old "not decoded yet" note is gone). In database mode the same fields as an option-file player can be changed straight in Player.bin from the player page: names, body, nationality, foot, position, reputation, the 25 abilities, weak foot, form, injury resistance, attitude, style, playable positions, skills and COM styles ("Edit in the option file instead" is still offered).
- **Squads: two sections, Option file and Database.** The Database section (Team.bin, Coach.bin, PlayerAssignment.bin) now has the option file's layout: team card (name, short name, manager: change / rename), squad table with the same columns (No, Pos, Player, OVR, Pot, Age, Role, Also in) and actions (edit, transfer, release, sign, adjust %, Scout DB, auto line-up, open in Transfers / Game Plan). In database mode teams that are also in the option file can be changed too (their database copy). Not in the database section: stadium, rivals, colours and banners (not decoded in Team.bin).
- **Game Plan: Database section.** Pitch with the team's formation (TacticsFormation.bin, three phases, two tactics) and its eleven from PlayerAssignment.bin: swap starters, bench and reserves by clicking, change a place's role and position, set a formation, auto line-up, captain / penalty taker / the four set-piece flags, and the Tactics.bin instructions.
- **Transfers: write to the option file, the database or both.** Move, swap, release and sign work on PlayerAssignment.bin too; "Both" changes each side where the team exists. A club move in the database takes the player out of his database club even when it differs from the option file's.
- **Leagues and Competitions: Database sections.** Leagues: the leagues of the database (league slot + country, as the patch uses them) with ⇄ swaps between two leagues, written to CompetitionEntry.bin (only between different league slots: within one slot a swap changes nothing). Competitions: the slots of Competition.bin with their internal names, teams entered and the countries using them (read only: the names on screen are not in Competition.bin).

## Alpha 0.99.24
- **Database mode: what changed is now marked (DB ✎).** The database files have no "modified" flag of their own, so the editor keeps it:
  - 🗄 Save database files writes `FL2027_Editor_changes.json` into the database folder: every player, team and coach changed, with what (Scout DB, Global Adjust, squad / line-up, tactics, name…) and the date;
  - 📂 Database folder reads it back and also compares every file with its `.bak` original: every record that differs is marked, so changes saved before this version are found too (e.g. the players of a big Scout DB import into Player.bin);
  - 🔍 Compare with older files… (Players list and Database teams) marks the differences with any older copy you pick (a `.bak`, the patch's own file);
  - Players list: new filter "Changed in the database files" (⧉ Export list saves them); DB ✎ tag with the reason on players, teams and the player page.
- **Database mode: ⚡ Auto line-up for database squads.** In PlayerAssignment.bin places 1-11 are the starting eleven on the slots of the team's formation (TacticsFormation.bin), and six flags hold captain, penalty taker and the free-kick / corner takers (one player each). "⚡ Auto line-up · all database teams" (Teams › Database) picks the best eleven for each team's own formation, 12 on the bench (a goalkeeper among them), the captain and the penalty taker; takers who still start are kept. One team: ⚡ Auto line-up in its page. The squad list now shows XI / Bench / C / PK. Teams also in the option file are left out (the game uses the option file's line-up for them).
- **ML: the game's top scorers and top assists lists are rewritten.** The game keeps its own scorer and assist lists per league (40 players each) and adds only the matches it plays itself, so after ⏩ the game showed fewer goals than the editor (e.g. 21 vs 31). ⏩ Simulate next days (with "write the game's table screens") and 🧮 Repair tables now rebuild both lists from the results of the current season. Checked on three careers: rebuilt from untouched saves, the lists match the game's values and ranks; only the order between players level on goals can differ.
- **⏩ Simulate next days never moves the career date past the season end.** A gigapack career moved by the editor to the last days of June went on into July without a new season: the game makes the season end (last matchday, end-of-season events, change of season) only by going through those days itself. The date is now never moved past the last matchday of your league (and never past 30 June of that season); the dialog shows that date, and the report says when it stopped there. Matches up to the end can still be written.

## Alpha 0.99.23
- **⏩ Simulate next days writes the game's table screen too.** Each league has a block of 20-byte records that the game shows as its table: team, position, points, wins / losses / draws (6 bits each), a 6-bit value (away wins in most leagues, kept as the game had it), goals for and against (12 bits each), matches, previous position (for the up / down arrows); a second block holds the table of the round before. The game rebuilds them only when the round pointer moves: after a second ⏩ that wrote only matches of rounds already counted (your own matches), the table on screen did not change. Now the editor rewrites the current block from the results (clubs by points, goal difference, goals scored; equal positions when all three are equal) and moves the old one to the previous block. Checked on three FL careers by rewriting the blocks of careers never touched: the statistics of every club come out identical to the game's own (100%, 100%, 94.5%), positions 75-88% (the game breaks some ties another way, probably head to head; it rewrites them itself at its next matchday).
- **🧮 Repair tables** rewrites these table screens too.

## Alpha 0.99.22
- **Fix: Master League, wrong user club on a gigapack career** ("SC YF Juventus" instead of Union Brescia). The club was guessed from the save's tables (the club whose squad appears in most of them), which went wrong on a gigapack career after many written matchdays. It is now read from the save's description, where the game writes it ("Union Brescia / Serie C Girone A"); the guess is kept only when there is no description. With the wrong club, ⏩ Simulate next days treated that club's matches as yours (so your own matches were written by the editor even when not ticked, and the date stopped on that club's matches), and the Overview, the Master League page and the stats showed that club. On four FL careers the club found does not change.

## Alpha 0.99.21
- **⏩ Simulate next days: the game's league table screen is right straight away.** The game's table screen counts the matches up to a round pointer of each league (a header with the number of clubs, the competition and the last round played, 0-based, 55 before the start), which the game moves only when it plays a matchday itself: after the editor had written matchdays, the game showed every club on its old number of matches until its next matchday (found with a gigapack .mldiff of one matchday: pointer 6 → 22, screen 7 → 23 matches). The editor now moves the pointer of every league it writes to the last round played. Checked on four FL careers: the header of the current season is found for every league (28 of 28, 18 of 18), never changes on a career not touched; on an FL2026 career, 14 days written moved 23 pointers, all equal to the last round played.
- **🧮 Repair tables** also moves on the pointers left behind by earlier versions (below the last round played).
- Also found: the game's table screen is worked out from the match results, not from the table rows of the team records (a gigapack career showed Treviso 17-1-5, 52 points on screen while its row held 16-2-5, 50 points after matches written twice by older versions).

## Alpha 0.99.20
- **📂 Database folder** (database mode): open the game database folder of a patch, for Sider `SiderAddons\livecpk\<addon>\common\etc\pesdb`. Every database file in it is read at once (Player, Team, Coach, PlayerAssignment, Competition, CompetitionEntry, Tactics, TacticsFormation, PlayerAppearance if present), and 🗄 Save database files writes back into the same folder, keeping the original of each file as `.bak` the first time. Sider takes each file from the first `cpk.root` of sider.ini that holds it: open that addon's folder.
- **Tactics of database teams** (Tactics.bin + TacticsFormation.bin, decoded on a gigapack and checked against the option file on 749 teams): in the Database list, a team page shows its two tactics with a pitch of the formation, the seven settings (attacking style, build up, attacking area, positioning, defensive style, containment area, pressuring) and support range, defensive line and compactness. For database-only teams in database mode they can be changed, and the formation can be replaced by any formation of the Plan Library (all three phases). Only the records of the teams changed are written.
- **Fix: ⏩ Simulate next days of 0.99.19 wrote no scorers and assists** in the player blocks (a code comment swallowed that line): scores and tables were right, but season stats showed no goals for those matches. Fixed. **🧮 Repair tables** now also finds played matches with goals but no scorer stored and, if you agree, gives their goals to players of the two sides (forwards first, then midfielders, assists to team-mates): the scorers are invented, the scores do not change. Game saves have almost none (0 of 6,187 and 1 of 3,916 matches: an own goal).
- **Season stats also read matches written by 0.99.15-0.99.18** (their player blocks start with 0xFFFF, which the stats skipped).
- **Master League page opens on your club** (★ your club, first in the list) instead of the first team of the save.
- **Master League page: season columns** Apps, G, A and average rating for every player (all competitions), sortable.
- **Master League player page: 📊 Season stats** button: his season, every competition and every match.
- **Fix: 🧮 Repair tables of 0.99.19 could lower correct tables** on gigapack careers: it worked out the tables from the matches the editor could read, and the editor did not read the whole calendar there, so rows with all their matches looked "inflated" and were cut down. Two fixes:
  - **The whole calendar is read**: the fixture table is found segment by segment anywhere in the save, also when segments are far apart or off the 596-byte grid. FL2027 career: 10,176 → 10,249 fixtures; a fresh FL2027 career: 5,593 → 9,697 (the leagues that follow the calendar year were partly missed).
  - **Repair tables touches only leagues whose whole calendar is read** (every club with the same number of fixtures, at least a full round) and sets each row to the results, up or down: rows counted twice go down, rows lowered by the 0.99.19 Repair go back up. Cups are left alone. On four careers never touched by the editor nothing changes (1,948 rows of 102 leagues); on a test with rows both inflated and lowered, all 21 come back.

## Alpha 0.99.19
- **Fix: ⏩ Simulate next days wrote some matches again and again on gigapack careers, adding points every time, and the career date never moved.** For players the editor could not find in their club's squad list it wrote 0xFFFF in the first 4 bytes of the player block, and it read a block starting with 0xFFFF as empty: those matches never counted as played, so every new run played them again and added them to the tables once more, and the first one stopped the date. Now a match counts as played by its players' id, minutes and rating, and 0xFFFF is never written (0 instead).
- **🧮 Repair tables** (Master League tab): rebuilds the table rows that count more matches than the results stored in the save (points, played, W/D/L, goals; away wins and away goals where the competition keeps them), from the results, with the game's own rules (extra time counts, penalties decide W/L). Only those rows change: on four careers never touched by the editor it finds nothing to change; on a test with matches counted three times it brings the 20 rows involved back.

## Alpha 0.99.18
- **Fix: ⏩ Simulate next days did not move the career date** on a gigapack career with everything ticked. A club whose squad was too short once its injured or suspended players were out (fewer than 11) had its match left unwritten, and the date stops at the first match left to the game. Now such a squad plays with its absent players. The report also says which match stopped the date and why (your own match not ticked, a cup not ticked, a squad not usable), with the count of matches left to the game in the period. The date block is also looked up more strictly (the place whose second block holds the same date).
- **📊 Season stats: every competition of the save.** Leagues and cups are read from the calendar itself (not only the leagues the option file knows): on an FL2027 career 98 competitions, 28 of them leagues, instead of a handful. League tables are the ones stored in the save (team records); cups show records worked out from the results, with extra time and penalties. Names: the option file's league, else the game database's competition (load Competition.bin and Team.bin of the game or patch), else "Cup / other · country".
  - Competitions grouped as Leagues / Cups and other; clubs can be searched by name; players can be searched by name.
  - **🏠 Overview** (opens first): your club at a glance: league position, points and record, form of the last 5 matches (W/D/L), next and last match, a chart of the league position through the season (matchday by matchday, top and bottom zones shaded), the table around your club, the club's top scorer, most assists, best rating and most matches, and the league's top scorers with bars. Clubs and players open with a click.
  - **Click a player** (squad lists, top scorers, assists, ratings, search) for his season: totals, a line per competition, and every match (date, competition, opponent, score with extra time / penalties, goals, assists, minutes, rating).

## Alpha 0.99.17
- **⏩ Simulate next days moves the career date too** ("Also move the career date", on by default). The date is in three places, found with four gigapack .mldiff files and checked on four FL careers: a block with the day of the year, the year, the days in the year and the date; a block with the previous stop and the date (193,972 bytes after the first on FL and gigapack saves alike); the save description shown by the game's load menu. The new date is the first day of the period that still has a match not written (your own match, or a cup match not ticked), otherwise the day after the period: the game never skips a match. Checked on an FL2026 career: 14 days, date moved from 24/1 to 7/2, the reopened save reads 7/2 everywhere and the first unplayed match is on 7/2. Moving the date skips the game's daily routine for those days (training, recovery, events in between): try a short period in the game first.
- **⏩ Simulate next days: cup ties with extra time and penalties.** Read from a gigapack .mldiff (a month, 6,369 matches played by the game, 255 with extra time or penalties): fixture +29 / +32 extra-time goals, +30 / +33 shoot-out; player blocks include extra-time goals (255 of 255); table rows count extra-time goals and a tie decided on penalties as a win / defeat. With "Also cup and other matches" ticked, a knockout tie level after 90 minutes (single match, or second leg level on aggregate) gets extra time and, if still level, a shoot-out; group stages (clubs with 3+ opponents in the competition) keep draws. Checked on an FL2026 career: 30 days, 1,121 matches, 7 ties to extra time, 3 shoot-outs, goals in the player blocks equal to 90 minutes + extra time in every match.
- Confirmed in the game on a gigapack career (14 days written by the editor): moving on, the game skipped every written match and stopped as usual at the international call-ups.

## Alpha 0.99.16
- **Master League: ⏩ Simulate next days.** The editor plays the league matches of the next 1-90 days with its own engine and writes them into the save the way the game does (fixtures, the 11 players of each side, the clubs' tables, match experience). In the game, moving on skips them and plays only the rest.
  - Your own matches are left for you unless you tick them; cup and other matches are left to the game (knockout ties need extra time / penalties) unless you tick them.
  - League competitions are recognised from the calendar: 6+ clubs and at least a full single round of fixtures.
  - Players injured or sent off in the editor's matches miss the next ones within the period. Not written: injuries and suspensions for the game, player condition, the top-scorer tables; the career date is moved on by the game.
  - Checked on an FL2026 career: 14 days, 550 matches written in 4 seconds; after saving, every table row still equals the table worked out from all results.
- **Removed: "⏭ Simulate next week" and "🔮 Simulate season…"** of the Master League tab: they only showed a report without changing the save, and are replaced by ⏩ Simulate next days.
- **🧪 Write next matchday: confirmed in the game.** On a gigapack career (Union Brescia, Serie C) the matchday written by the editor was taken by the game: reloading the save shows it played, and moving on from 6 to 9 September the game played the 614 matches of 7 September itself and did not touch a single byte of the matches written by the editor.
- Each player of a written match now also gets +1 on the running count at +146 of his player record, as the game does for every match (probably match experience, used for growth).

## Alpha 0.99.15
- **Master League: 🧪 Write next matchday (experiment).** The editor simulates the next matchday of your league (or every match of that day) with its own engine and writes the results into the save the way the game writes them, as seen in two gigapack .mldiff files:
  - the fixture: played flag (+7 |= 0x40) and goals (+28 / +31);
  - the 11 players of each side: the squad entry, player id, goals, assists, 90 minutes, rating × 10 and line (defence / midfield / attack);
  - both clubs' table rows: points, played, W/D/L, away wins, goals for and against, away goals (checked: 620 of 620 team sides of 310 matches change exactly so).
  - Your own match is left for you unless you tick it. The career date, player condition, statistics and top-scorer tables are not touched.
  - Checked on an FL2026 career: after writing and saving, the 9 matches read back as played, goals add up to the scores, and every table row still equals the table worked out from all results. **Untested in the game**: whether the game takes these results and moves on is what the experiment is for. Save to another slot.
- **Master League: the whole calendar is read.** The fixture table has gaps (empty records, teams the save does not list) and the editor stopped at the first one: it saw only the main block. Now it reads on: European group stages, national cups, national teams and leagues that follow the calendar year are included. On an FL2027 career: 5,464 → 10,176 fixtures, 1,740 → 6,115 played; no duplicates. Season stats, diagnostics and the week simulation see them.
- **Master League: the career date is the save's own.** The game writes it as text in the save's description (the load menu: "Juventus FC / Serie A TIM / 28/11/2027"); the editor reads it there. Before: last played match or contracts (an FL2026 career read 19 September instead of 23 September).
- **Master League research (second gigapack .mldiff, 30 Aug → 4 Sep):** for the 310 matches played, all 620 team sides have their table row changed exactly by that result (points, played, W/D/L, goals). At the 1 September window close a table of transfer negotiations (48-byte records) is cleared. Player records change daily (condition byte 150 on 129,000 players). Bytes 48-79 of the save are a 32-byte value that changes at every save (hash or salt): Master League saves written by the editor have loaded in the game without updating it.
- **🔬 Compare saves** also stores the save descriptions (career date as the game shows it).

## Alpha 0.99.14
- **Master League: played matches and the career date read right.** A match counts as played when the game has filled its player blocks (player, minutes and a match rating); future fixtures can hold names but no rating. The career date is the latest of the contracts' start and the last played match. Before, the date came from the contracts only and stayed at the season start: a gigapack career a week later read "1 July, 0 matches", and an FL2027 career in November read "August, 0 matches" instead of 1,740 matches. Season stats, diagnostics and the week simulation see all of them now.
- **Master League research (from a gigapack .mldiff):** each team record holds its tables, up to 8 competitions × 20 bytes at +748: competition, points, played, won, drawn, lost, ?, goals for, goals against, ?. Checked on two careers: 340 of 350 rows equal to the tables worked out from the results (the others are cup ties decided on penalties). Played matches fill the fixture's player blocks (player, minutes, rating), and each team's list of upcoming fixtures (+668) moves on by one.
- **🔬 Compare saves**: each change is exported with 48 bytes around it, so ids, dates and teams next to a change can be read without the saves (about 1.7× the size).

## Alpha 0.99.13
- **Scout DB: skills and COM styles rebuilt** with a model calibrated on FL's Player.bin instead of the converter's fixed rules alone. Measured on 3,403 players the model had not seen, against the game's own skills:
  - skills: F1 8% → 37% (precision 27% → 34%, recall 5% → 40%); COM styles: F1 10% → 48%;
  - skills per player now follow the level as in the game (OVR 70-74: 2.5 in the game, 3.1 now, 0.2 before; OVR 80+: 5.8 / 6.1 / 3.4);
  - hybrid: for Flip Flap, Sombrero and Rabona the converter's rule is kept (it did better there). GK skills now exist for goalkeepers; Captaincy, Super-sub and Fighting Spirit no longer come together.
  - Still far from Konami's own choices (about two skills in three differ): rare tricks and "flavour" skills cannot be read from the attributes.
- **Scout DB and Global Adjust straight into Player.bin: no 30,000 limit.** When the database players to change do not fit in the option file (or in database mode), the editor asks where to write: straight into Player.bin, or into the option file as before. Players already in the option file stay there.
  - Changes go into Player.bin in memory and are written with 🗄 Save database files (database mode is switched on).
  - Not taken back by Undo all; the save dialog has "Discard" to drop them, or reload Player.bin.
  - Option-file players whose skills / COM styles were never edited now show the database ones (the game uses those).
- **Master League: 🔬 Compare saves.** With two saves of the same career (before and after a week, for example) the editor exports only the bytes that changed, compressed: a file of a few MB instead of two encrypted saves of up to 150 MB, which zip cannot shrink. Read only.
- **Master League research**: the top scorers and top assists tables of every competition (40 places, 20-byte records) are located in the save.

## Alpha 0.99.12
- **Database mode: more of what the option file can do, on the teams that exist only in the game database** (gigapack and similar).
  - **Team.bin**: rename a team (name and short name) and give it another coach. **Coach.bin**: rename a coach. Written with 🗄 Save database files; only the changed records change (checked: 1 team record, 1 coach record).
  - **⚽ Scout DB for this squad** and **⚽ Scout DB for this league** on database teams and database leagues (Competition.bin).
  - **📈 Adjust this squad / this league**: Global Adjust on the players of a database team or league. Global Adjust also gets a "Database league…" scope, and its "One team…" picker lists database teams.
  - **Player.bin only**: when saving the database files, the players written to Player.bin can be taken out of the option file, so the game reads them from Player.bin and the option file stays small. Their skills, COM styles, weak foot, form and injury resistance then stay as in Player.bin (see below).
- **Player.bin: skills, COM styles, weak foot, form, injury resistance, attitude and dribbling motion decoded.** Located with 23 players edited in the game, whose whole database record the game copies into the EDIT: 1,932 of 1,932 values match. Each of the 41 skills and 7 COM styles has its own bit. Through Passing, the four GK skills and Early Cross were settled on the whole database (135,094 players: GK skills held only by goalkeepers, Early Cross mostly by full-backs).
  - The editor now reads them for every database player: the player page, the paste and the Scout DB see them.
  - A database player that becomes a modified player now gets his real values. Before, he got fixed ones: form 3, weak foot 1/1, injury 1 and no skills. The game ignored those while the sections were not marked as edited. Checked against the game's own copy: the 23 records are the same apart from the weight changed in the game.
  - Database mode writes them to Player.bin. Skills and COM styles are written only when they were edited.
- **Fix: goal celebration in Player.bin was read 2 bits too early, over the nationality.** Writing Player.bin in database mode could change the nationality of players whose nationality code is 256 or more, and the celebration was read wrong. Now read at the right place (checked on the 23 players). The second celebration slot is left at 0, as the game writes it.
- **Master League diagnostics**: the game plan table is searched in the whole save (on a gigapack career it was not found in the first 400 KB after the teams). The report says where it is.

## Alpha 0.99.11
- **🩺 Master League diagnostics** (Master League tab). It only reads the save and changes nothing. It gives a text report to copy and send, so a big career (for example a gigapack one) can be checked without sending the 150 MB save. The report has no personal data.
  - Save: size, key and version, open time, player records, career date, your club.
  - Squads: number of teams and clubs, smallest and largest squad, empty squads, players in no squad.
  - Game plans found and plausible.
  - Calendar: fixtures and dates, clubs recognised, matches played, and the share where the goals add up to the score.
  - With the option file: leagues found and incomplete leagues.
  - With Player.bin: share of the save's players in the database, average distance of the abilities and values at 99. A large distance is flagged: the abilities are read in the wrong place, or they were spoiled by repeated Bring to ML (use 🩹 Repair).
  - With PlayerAssignment.bin (gigapack): ML squads compared with the game database.
  - Season stats read.

## Alpha 0.99.10
- **Game database leagues** (Teams › Database, with Competition.bin and CompetitionEntry.bin loaded): country → league → teams, leagues ordered by strength (average overall of each squad's best 14 players) plus "Not in a league".
  - The gigapack reuses each competition slot for several leagues of different countries, so a league is a slot + country group. Slots named LEAGUE come first, then play-off / super slots, then cup slots.
  - Leagues taken from non-league slots are marked "~" and are less sure.
  - On the gigapack: 336 leagues covering 4,945 of 5,239 teams.
- **Fix: Bring to ML could add the same change again and again.** In delta mode the save value becomes "value in the save + (option file − database)". The editor remembered earlier imports only in its own storage, so on another PC, with another version or after reloading, every new Bring to ML added the difference again and the abilities drifted towards 40 and 99. A save sent in showed it: 21,600 players far off, 34,000 values at 99, changes 2.5 times too large on average. Now the save itself is checked: if a player's values have already moved by the option file's change, nothing is added. Verified: with the old version a second import pushed Lautaro's aggression from 95 to 99 and defence from 47 to 40; now nothing changes.
- **🩹 Repair…** (Master League tab), for saves spoiled that way. Players of the option file get its values exactly; the other players far from the game database get the database values back. Their career growth is lost, so it fits a career that has just started. On the save sent in: average distance from the database 13.5 → 0.13, values at 99 34,625 → 4.
- **Season stats: match ratings.** Each player's average rating, and the best average rating among players with 10+ matches. Ratings are read from the match records (rating × 10, it follows goals and results). Cards are not stored there: they need another table of the save.
- **Master League: 📊 Season stats** (Master League tab), read from the career save.
  - Clubs: record (played, won, drawn, lost, goals, clean sheets, away wins), every result, and each player's appearances, goals and assists. For your club also starts, substitute appearances and minutes.
  - Leagues: table with form, top scorers and assists of each league.
  - Players: top scorers and assists of the whole career, by competition or all together.
  - How it is read: every played match stores up to 16 players per side (11 starters, then substitutes) with goals, assists and minutes. On a career save the goals add up to the score in 99.6% of the matches; the rest are probably own goals.
  - The game keeps substitutes and real minutes only for the user's own matches: for CPU clubs, appearances count the starting elevens only. Cards and ratings are not read yet.

## Alpha 0.99.9
- **Master League: ⏭ Simulate next week** (Master League tab). Every match of the next 7 days in the career calendar is played by the editor's engine with the career squads: leagues and the cup or European matches already drawn. The save is not changed.
  - Report: matches day by day with the scorers (your club highlighted), league tables after the week with the places gained or lost, injuries, red cards and suspensions for five yellow cards, and the best players of the week.
  - ⏭ Next week carries on: injuries, suspensions, yellow cards, form and tables go on from week to week until ↺ Back to the save.
  - The calendar is the career's own, so international breaks are empty weeks.
- **Master League: 🔮 Simulate season** (Master League tab). From the career date to a date you choose (end of season by default), every remaining league match of the save is played by the editor's engine, with the squads, game plans and abilities of the career. The save is not changed.
  - Report per league: final or dated table with the places gained or lost, results by matchday, top scorers and assists, injuries and red cards.
  - Your squad's expected development: the Master League model by age, in proportion to the months simulated; minutes played are not counted.
  - ↻ Simulate again for another story. 📊 Odds of this league opens the League sim: 1000 seasons from today's table, with the career squads.
  - Results already played are read from the save. A match counts as played only before the career date.
  - Leagues follow the option file's league groups. A league whose matches do not add up to a full season is marked "incomplete": the option file probably belongs to another patch version than the career.
  - It is a plausible forecast by the editor's engine, not the game's own engine. Cups are not simulated (their draws are not decoded).

## Alpha 0.99.8
- **Database mode** (Mode menu, top right: "option file + game database"), for patches with more teams than the option file can hold, such as FL Mod Studio's gigapack. Untested in the game: try one team first and keep copies of the original files.
  - The option file keeps working as always. On top of it the editor writes the game database files with 🗄 Save database files: Player.bin and PlayerAssignment.bin, to put back into the patch (cpk repack, or Sider / LiveCPK).
  - Per category you choose where changes go. Player data: option file only, or option file + Player.bin. Squads of teams in the option file: option file only, or option file + PlayerAssignment.bin. Squads of teams that exist only in the database always go to PlayerAssignment.bin.
  - Teams › Database, in database mode: shirt numbers, Release, Move… (to any club, option file or database) and ＋ Sign a player for database-only squads.
  - Transfermarkt transfers to and from database-only clubs work in database mode. A player leaving a database-only club for an option-file club is also taken out of the database squad.
  - Safety: created players (not in Player.bin) never enter a database squad; both files are verified by reading them back before saving.
  - PlayerAssignment.bin format: shirt number and squad slot decoded and checked against the option file. Rewritten without changes, the file is identical byte for byte. In a test, only the three squads touched changed.
  - Not written to Player.bin yet: skills, COM styles, weak foot, form and injury resistance (their place in the file is not known). They stay in the option file.
- **PlayerAssignment slot order** read correctly (bits 10–15).

## Alpha 0.99.7
- **Game database teams, read only** (Teams › Database). Load Team.bin, PlayerAssignment.bin and Coach.bin together with the other files (from the game or from a patch such as FL Mod Studio's gigapack) to browse every team of the game database by country: squad with numbers, positions, ages, nationalities and overall, the coach and a team rating.
  - Teams that are also in the option file are marked "OF", with a button to open their option-file version, which is the one the game uses.
  - The other teams can be viewed but not changed yet: changing them means writing the game database files.
  - Tested on the gigapack: 5,239 teams in 196 countries, 135,372 squad places, 5,474 coaches; loaded in about 5 seconds together with a 135,000-player Player.bin. The 747 squads of the option file match the database exactly.
- **Clubs of the game database everywhere** (with Team.bin and PlayerAssignment.bin loaded).
  - A player of a club that exists only in the database (e.g. a gigapack club) now shows that club in the player list, on his page (marked "game database") and in searches, instead of "free agent". Free-agent searches leave him out.
  - The Scout DB and Transfermarkt matching use those clubs as evidence too.
  - Transfermarkt transfers: club names are matched exactly first (option file, then database), so "Chattogram City FC" is no longer taken for Manchester City.
  - A move to a club that is only in the database is shown as not possible yet. A move from such a club to an option-file club is allowed, with the note that the player also stays in the database squad.
- **Fix: clubs listed as national teams.** In option files where some clubs are left outside the league groups (Salzburg, Young Boys, Peñarol, El Ahly, the Dhaka clubs…), small squads were taken for national teams (179 instead of 143). FL2027's national teams are now recognised by their fixed ids; other teams count as national teams only if most of their players also belong to a club squad.
- **Faster lists**: the club / national team split is computed once and reused until a squad changes.

## Alpha 0.99.6
- **National teams: region drop-down** (Teams › National and Call-ups) instead of the region headers: All regions, Europe, South America, North & Central America, Africa, Asia, Oceania, each with its number of teams.

## Alpha 0.99.5
- **National teams grouped by region** (Teams › National and Call-ups): Europe, South America, North & Central America, Africa, Asia and Oceania, following the federations (Australia and Uzbekistan in Asia, Israel and Kazakhstan in Europe).
- **Nationality of the national team for players called up with another one.**
  - In Call-ups, a player with another nationality shows it, with a button to change it to the national team's one.
  - In the Transfermarkt call-up, one tick changes it for all the ticked players. Example: in Italy's squad, Ahanor, Palma, Romano and Doumbia have another nationality in the game.
  - The other basic data stay as the game has them.
- **Global Adjust: all players, only already modified, or only not yet modified** (it was an "only modified" tick).
- **Injured / out of squad: abilities are left as they are by default** (lowering them to 40 or 50 is still offered).
- **Transfers from Transfermarkt** (Transfers tab, 📋 From Transfermarkt).
  - Paste a transfers page (latest transfers, a club's or a league's): each line is read with player, age, selling and buying club; the rumours box is ignored.
  - Players are matched by name and age, confirmed by their current club in the game.
  - A buying club that is in the game gets the player (loans count as transfers: the option file has no loans).
  - "Without club" releases him, and so can a move to a club that is not in the game (unticked by default).
  - Everything is reviewed before applying (change player or club, untick). Players join the new club among the reserves.

## Alpha 0.99.4
- **Call-ups from Transfermarkt** (Call-ups tab, 📋 From Transfermarkt). Paste the national team's squad page (Italian or English): every player is read with role, date of birth and club, and matched to the game by name, age, nationality and club, also when the game uses a longer name ("Pio Esposito" → "F. Pio Esposito").
  - The list can be reviewed: untick, change the match, or search by hand the players not found.
  - With more than 26 players you choose whom to leave out before going on.
  - The squad is then replaced and the line-up rebuilt; clubs are not affected.
  - Test on Italy's squad: 27 of 27 found.
- **Scout DB import with personal data** (one player at a time, from the player page: Scout DB / Search Scout DB). A new "Also personal data" tick, remembered, also writes:
  - name and shirt names, nationality, age, height, weight, stronger foot and registered position;
  - in this mode the goalkeeper / outfield check is skipped: the player becomes the Scout DB one.
  - It turns a created player, or one you do not use, into a real one. Mass imports never change personal data.
- **Scout DB now has a weight**: the converter's estimate, corrected with height and physical contact (the raw estimate was about 3 kg heavy, 6 kg over 190 cm; average error against FL 4.9 → 3.6 kg).
- **Fix: a player made goalkeeper by an old wrong import stayed goalkeeper** (Giovanni Leoni). The Scout DB matching and the goalkeeper / outfield guard used the registered position stored in the option file, which an earlier import had spoiled, so they kept choosing the goalkeeper Leoni of Grosseto. They now use the position of the game database (Player.bin). When the option file and the database disagree on goalkeeper / outfield, the database position is restored on import.

## Alpha 0.99.3
- **Scout DB positions read straight from the source ratings.**
  - A positions are the natural and accomplished ones (rating 15–20); B positions are those rated 10–14. Before, A were only the rating-20 positions and B came from an estimate based on the abilities.
  - The converter now receives every natural position (rating 18–20, not only 20), with the best-rated one first; it becomes the registered position.
- **Player skills and COM playing styles from the converter.** It computed them but the Scout DB did not keep them: now they are stored and imported (two new ticks in the Scout DB tab). A player for whom it gives none keeps his own.
- **A goalkeeper is never matched to an outfield player, or the other way round.** Such candidates are left out of the matching, and an import of that kind is blocked with a notice. Example: there are two Giovanni Leoni born in 2006, the Liverpool centre back and a Grosseto goalkeeper.

## Alpha 0.99.2
- **Overall rating rebuilt from the game.** Three rounds of created test players (249 values read in PES 2021 / FL2027) give the game's own rule:
  - only the 25 abilities count;
  - every role has its own weights (e.g. CF: offensive awareness and finishing; DMF: ball control and passing, defence only a little; CB: heading, jump, physical contact, defence, ball winning);
  - outfield players follow a curve that is steepest between 55 and 80 and goes past 99; goalkeepers follow a straight line.
  - The editor now gives the game's value for all 249 test players (before: 2 points too low on average, with height wrongly counted).
- **Scout DB recalculated** with the new rating, so the agreed CA anchors now mean the overall shown in the game.
- **Create player warns above 150 created players**: in a test the game kept only 160 of 169.

## Alpha 0.99.1
- **Scout DB, review of the converted profiles** (outfield players, applied before the overall level is set, so OVR follows the same rule):
  - **Aggression** was too high, above all in attack: the part above 72 is compressed and attacking roles get a further offset (forwards and wingers −4, attacking midfielders −3, wide midfielders −2, central midfielders −1). Difference from FL in attack: +7.3 → +2.2.
  - **Ball control** was too low except for very technical players: values under 80 recover 30% of the gap to 80. Average difference from FL: −5.2 → −1.8.
  - **Balance** was too high for tall players: −0.7 per cm over 182 cm, halved for very agile players. Players of 188 cm and more: +6.0 → 0.

## Alpha 0.99
- **Scout DB made with Epsi's converter.** All 142,000 players now go through it, the same engine as for a pasted player page: abilities, registered and A positions, weak foot, form, injury resistance and reputation keep its ratios. Then:
  - the overall level follows the agreed rule (80% from the level in the source through the anchors, 20% the converter's own level), with all abilities moved together, so the profile stays the same;
  - B positions are suggested as for a pasted page;
  - the playing style still comes from the separate estimate, because the converter reads it from role scores the database does not have;
  - defensive and central midfielders get a light touch on possession (ball control and tight possession +3, dribbling +1, before the overall level is set).
- **Scout DB import keeps the game's registered position** by default. The Scout DB often rates two positions the same (DM 20 and MC 20 for Locatelli, Tonali, Lobotka, Çalhanoğlu; ST 20 above AM for Zaniolo), and in those cases even FL splits about half and half, so the editor cannot tell from its data which one FL would choose. The game's registered position stays, and the Scout DB's best position becomes an A position. Tick "Registered position from the Scout DB" to use that one as before.

## Alpha 0.98
- **Scout DB: about 142,000 players** (was 126,300): Croatia, Serbia, Hungary, Romania, Uruguay, Peru and the United Arab Emirates added; FL's European group of clubs is now covered 69% (was 57%), the Latin American group 52%.
- **⚙ Apply changes to Player.bin** (Database tab, experimental): writes the option file's modified players into a new Player.bin — names, nationality, height, weight, age, stronger foot, reputation, registered and playable positions, playing style, motions and the 25 abilities; skills, weak foot, form, injury resistance and every other byte of the record stay as they are, and all other players stay byte-for-byte identical. Meant for patches whose teams do not all fit in the option file (it holds at most 750 teams and 30,000 modified players).
  - **Permanent**: the file is changed for good. To use it in the game it has to be put back into the game files (repacked into the patch's .cpk, or loaded with Sider / LiveCPK); to go back to the original Football Life or PES data the original Player.bin must be downloaded or extracted again. A patch update overwrites it.
  - The written file is checked by re-reading it before it is offered; players created in the option file (not in Player.bin) are not added.
- **↺ Reset edits** (Players tab): gives the game database back to many modified players at once — all modified players or those of one team. Either choose the parts (abilities, basic data, positions, skills, styles, motions, face, hair, body, boots, names) or remove the players from the option file altogether. Opening a player's stats in the game's Edit mode stores him in the option file, and from then on later Player.bin changes (PES Editor, CSV, patch updates) do not show for him: this undoes that. Players you created are never touched.
- **Create player: choose the player ID** within the range of players created in Edit mode (2147483648 and up), for example to match a face made for that ID. IDs outside that range are refused: the game rejects the whole option file when it finds a player that is neither in its database nor in that range.
- **Players added to the option file keep their goal celebration** (read from Player.bin and written in both slots, as the game does); they were 0 before.
- **Appearance section** in the player page (needs PlayerAppearance.bin):
  - **Face:** skin colour (1 lightest to 6 darkest, as in the game database) and eye colour.
  - **Body:** the 14 sliders from neck length to head depth, −7 to +7.
  - **Accessories and strip style:** shirt tail, sleeves, undershirt, under-shorts, socks, ankle tape, wrist tape, wristbands, outfield gloves, spectacles, boots ID and GK gloves ID.
  - **👤 Copy look from another player** (face, hair, body) and **↺ Look back to game database**.
  - Each part is marked as edited only when touched; the rest of the player's look stays as the database has it. A face file of a facepack is drawn over the face settings. Hair cannot be edited one setting at a time yet (only copied).
  - The numbered options (sleeves, undershirt, colours…) are shown by value, as their names are not verified one by one.
  - Boots and GK gloves IDs are not in PlayerAppearance.bin: set them when editing accessories.
- **SofaScore reader fixed**: it now takes from the page only who starts, who is on the bench and who is out, plus the formation. The roles of the formation are given to the starters by their ratings and positions in the game (best assignment), no longer by the order of the names on the page, which put players in odd positions. A player out of his registered position shows it in brackets.

## Alpha 0.97
- **Scout DB: about 126,300 players** (was 109,900): Czech Republic, Austria, Ukraine, Norway and Sweden added; FL's European group of clubs is now covered 57% (was 37%). Sure matches about 17,800 game players.
- **Master League: the 40-player limit counts loans** — a club can hold at most 40 players under contract, including those out on loan at other clubs; a move into a club already at 40 does not register and the player ends up a free agent (that was the whole mystery of the moves into Inter and into your club: Inter 36 + 6 on loan, Juventus 29 + 19). The club list and the deal window now show *squad + on loan = total/40*, plain moves into a full club are blocked with the reason, and an exchange (or releasing someone) is proposed instead.
- The 0.96 rule "your club: exchanges only" is lifted: plain moves into and out of the club you control are allowed again (within the limit). Exchanges and signings in place of one of its players still also update the club's other tables.
- **Match Sim: broken saved line-ups are replaced** — a team whose saved eleven has several goalkeepers (or three or more players far out of position) plays with the best available eleven instead. In the FL2027 option file this concerns Lazio, Lecce and Hearts (4 goalkeepers in the saved eleven), Wydad (2) and two selections with none: use *Auto line-up* on them if you want the game to have a proper eleven too.
- Master League saves of **SP Football Life 2026** (PES 2021 key) open too: squads, contracts, loans, game plans and fixtures read the same way.
- **League mode (new tab, experimental)** for league-mode saves (LG00000000):
  - every league of the save with its **standings** (computed from the results in the save), the last results and the next matchday; the career date range;
  - **squads**: move a player to another club (his squad entry moves with him), exchange when the destination has 40;
  - **⇩ squads from the option file** (one club, one league or all): squads and shirt numbers become those of the option file, optionally the three game-plan presets too; players new to the league take the place of players who left the squad;
  - **📐 game plans** of every club, with the same window as the Master League;
  - **🏆 Simulate the rest in the Match Sim**: the League season starts from the real standings of the save and plays only its remaining matchdays (also the 100-season odds);
  - *Save LG* (verified by re-opening). Fixtures, results and standings are only read; player abilities in league mode come from the option file and the database.

## Alpha 0.96
- **Scout DB matching rebuilt**: each Scout DB player is compared with the game players of the same name, initial + surname or similar name of about the same age, and every pair is scored on **age, club, position and nationality first, the name after**; then the pairs are assigned best first, one to one. A pair is sure only when age, club or nationality and role agree and no other candidate comes close. Examples fixed: Ben White (Arsenal) now gets Benjamin White of Arsenal (82), not a 19-year-old Ben White (47); Alessandro Romano gets the Cagliari one, Giovanni Leoni the Liverpool centre-back instead of a goalkeeper with the same name; the two Vitinhas (PSG, Genoa) each get their own. Sure matches about 17,500 game players (were about 16,500 by name), Serie A 639 sure and 6 doubtful (were 613 and 33).
- The matching is computed once per session (a few seconds, with a message) and kept after imports.
- The doubtful-case screen also shows whether the role agrees.
- **Match Sim line-ups: stands and two clicks** — under the bench each side now lists the **stands** (the rest of the squad, best first). Click a player, then another: two starters swap places, and any starter, bench or stands player can swap with one of the other groups.
- **Managers: no team is left without one** (Squads → Change manager): choosing a manager who already leads a team swaps the two teams' managers (taking him away alone would leave his team without a manager and crash the game); a manager without a team simply replaces the current one. The list shows each manager's team.
- **Master League: game plans (experimental)** — *📐 Game plan* next to the team in the Master League tab: the team's three presets read from the save, a formation from the Plan Library on any preset, the twelve instructions, the presets copied from the option file, and starters / bench / stands with two clicks. The save keeps the presets in a tactics table and preset 1's formations also in the team record: both are written. CPU clubs probably pick their eleven by themselves before each match — to be confirmed in the game.
- **Master League: moves with the club you control (experimental)** — the editor finds the club you control (its players are listed in about ten more tables of the save: season data, morale, development…; a player added only to its squad was dropped by the game, which is why moves into your club ended with a free agent). Moves into or out of your club are now **exchanges only**: the incoming player takes the outgoing one's squad slot, shirt number, contract club and his place in all those tables (17–18 places per player in the test save). A free agent can be signed in place of one of your players (who becomes a free agent). Plain transfers into your club and releases from it are blocked with an explanation.
- Club finances: each team record holds two money values (+1604, +1608: about the club's funds and a round budget figure). They are not a wage cap — most clubs pay more in wages than either value — so the editor does not touch them.
- **Master League: career dates** — the Master League tab shows the career date range (from the most recent signing to the next match of your club: the exact day is not stored where the editor can read it yet), the club you control and its next match, read from the save's fixture list.
- **Master League moves keep the game plans consistent**: after a transfer, exchange or release, the starters / bench order and the set-piece takers of both clubs are remapped to the new squad (before, they kept pointing at the old squad slots).
- **Game Plan, two clicks to move anybody**: click a player, then another one — two starters swap places, a starter and a bench or reserve player swap in and out, two bench / reserve players swap. With a bench or reserve player selected, click the *Bench* or *Reserves* heading to move him there.

## Alpha 0.95
- **Scout DB: about 109,900 players** (was about 39,700 in 0.85). Covered like the big leagues (70–95% of the FL players of each league): England 1–2, France 1–2, Spain 1–2, Italy A–B, Germany, Netherlands, Belgium, Portugal, Scotland, Turkey, Denmark, Greece, Russia, Argentina, Chile, Colombia, China, Saudi Arabia, Japan, the MLS. Brazil A–B about one player in two (many nicknames end among the proposals), FL's Asian, European and Latin American groups 37–47%. Mexico, Canada, Switzerland, Poland, South Korea and more added. Nationalities completed for 35 more countries.
- One power scale as before: the four top leagues within about 1 point of FL's own level, smaller leagues stricter (second divisions, Netherlands, Portugal, Belgium −3 to −4; Scotland, MLS, Greece, Brazil B −5 to −6; Chile −7; China −10 on the 11 best players of each team).
- **🔍 Search Scout DB** on the player page: type a name, choose the Scout DB player and import him. It also opens by itself when *Scout DB* (player page or squad row) finds nobody with the player's name.
- Among namesakes in the Scout DB, the one with the player's age (±1) is now chosen directly (e.g. Lautaro Martínez of Inter, not the 19-year-old of Racing).
- **The player page closes with a click outside it** (also the Master League player page and the match reports).
- Doubtful-match screen faster with the bigger database (about 3 seconds for a league or the whole database).

## Alpha 0.9
- **League season** in the Match Sim tab (new "🏆 League season" mode): choose a league and play the whole season **matchday by matchday** (every match of the round at once) or straight to the end. Standings with form and top / relegation zones, the fixtures and results of every matchday (click a result for the full match report), top scorers, assists, average rating and cards.
  - Every team plays with its own game plan (preset 1). Injured players miss 1–5 matchdays, a red card one (two for a straight red), five yellow cards one; the best available eleven replaces them.
  - Matches against one of the team's three rivals are played as derbies. Home and away, injuries and derbies can be switched off.
  - **Season odds**: 100 whole seasons from the start (about 20 seconds) for title, top places and relegation percentages and average points.
- **Matchday** mode in the Match Sim tab: build your own matchday with any matches between any teams (add them one by one, or add a random round of a league), choose for each the kind of match (league, derby, decider, cup tie, final) and neutral ground, swap home and away; then **play them all at once** (scorers shown, click a result for the report) or get the **odds of each** (1000 simulations: 1 / X / 2, or who goes through in cup ties).
- **Most likely scorers** in every 1000× simulation: for each player the chance to score at least once, to score the first goal of the match and to score two or more (Single match: top six per side; Matchday: the four most likely in each match).
- **📋 Paste SofaScore** (Single match and Matchday): paste the text of a SofaScore match page (Ctrl+A, Ctrl+C, Line-ups tab open, Italian or English) and the editor reads:
  - the two teams (matched to the game's teams, changeable) and the **line-ups with formation** (probable or official): every player is matched by name and shirt number to the game squad, or to any game player when he is not in the squad; roles come from the formation; the bench comes from the substitutes when the official line-ups are pasted, otherwise from the game squad;
  - the **injured and suspended** players, left out (doubtful ones are kept);
  - the **recent results** of both teams (W/D/L of the last five) as a small team form effect (±0.5 rating points at most);
  - the **referee**'s cards per match, as a multiplier of the cards in the match;
  - the **bookmakers' odds**, turned into percentages without the margin and shown next to the simulator's.
  - Nothing is downloaded: only the text you paste is read. Player ratings are not in the copied text and are not used.
- **Form mode** in all three sims: *Random every match* (↓ 5% · ↘ 20% · → 50% · ↗ 20% · ↑ 5%, drawn again in every one of the 1000 simulations), *Arrows set by you*, or *Neutral*. In League season the random form persists from one matchday to the next (it stays about 6 times in 10, otherwise moves one step) and good or bad match ratings push it up or down; the players at ↑ are listed.
- **Match engine recalibrated** so that a season looks like a real one: the stronger side now gets clearly more chances (strength ratio exponent 0.5 → 2.5, normalised so that the total number of chances stays the same). Over many seasons the best team averages about 76–78 points (Inter, Arsenal, Bayern; Bayern wins the title about 8 times in 10), the weakest 19–34, with 2.7–3.1 goals per match. A single match between unequal teams is now less of a coin toss.
- Manager effects rescaled to the new engine (man management ±0.65 rating points, tactical knowledge ±0.8%): best against worst manager with the same squads about 48% against 25% wins.

## Alpha 0.85
- **Scout DB extended to about 39,700 players** (from about 15,700): England, Spain, France and Germany down to the second division, plus Scotland, now covered like Italy (86–96% of the FL players of those leagues). Women's football and the players generated at random by each source save are left out; a person present in several sources is kept once.
- Nationalities of the Scout DB completed for 28 more countries.
- **Doubtful matches in mass imports** (team, league, players shown, whole Scout DB): after the sure matches the editor shows how many cases are doubtful and lets you choose:
  1. **resolve them one by one** — the Scout DB player against the candidates in the game, with age, nationality, club, position, OVR and how close the name is; Back, skip, "accept the remaining likely ones", stop and import the choices so far;
  2. **accept all the proposals** (risky) — the best free candidate of every likely case, optionally also the possible ones;
  3. **import only the sure matches**.
- **Better matching**: besides the exact name, players are found by similar name (Kiernan / Kierman Dewsbury-Hall, Kang-In Lee / Lee Kang-In), initial ("F. Bernardeschi"), short or long form (Wesley / Wesley França, Max / Maximilian Kilman), with the same age (±1) and the same nationality or club. Nationalities and clubs are learnt from the sure matches. Several players with the same name are now resolved automatically when only one fits age and nationality / club.
- Names with ı, ø, æ, ß, ł, đ, ð, þ, œ are now compared correctly (Kenan Yıldız, Hörður, Đorđe…).
- One game player is never given to two Scout DB players.

## Alpha 0.8.1
- **Position map** on the player page and in the Master League player editor (replaces the 13 drop-downs): the positions on a pitch, green A / yellow B / grey C. Click a position to cycle it, Shift+click to make it the registered position (always A).
- **Second strikers from the Scout DB**: a forward rated A both as AMF and as CF becomes **SS** when his profile is more technical than physical (Dybala, Raspadori, Nkunku, Lookman, De Ketelaere…; about 1.7% of the DB, FL2027 has about 1%). Strikers such as Lautaro or Kane stay CF.
- **Three new manager attributes** with their own effects (they do not change abilities, nor the manager average or the squad effect):
  - **Man management** — Match Sim: motivation (about ±1 rating point between 40 and 99) and discipline (cards about ±20%).
  - **Tactical knowledge** — Match Sim: how well the chosen plan is played (attack, creation and defence about ±2.5%).
  - **Youth development** — Forecast, growth chart and Potential: growth of the club's players up to age 22 about ×0.8 (40) to ×1.2 (99). In practice 0–2 OVR points over five seasons.
  - Same squads, best possible manager (99) against the worst (40) on neutral ground: about 45% wins against 26% in 4,000 simulations (48% against 25% with the engine of the next version). These sizes are design choices of the editor, not measurements from the game.
  - Filled from the Scout DB; the Match Sim panels show each side's manager with the two values.

## Alpha 0.8

### New
- **Scout DB** (new tab): about 15,700 players with PES-scale ratings estimated by the editor's own conversion model, calibrated on FL2027 (about 3 points of average difference per ability, 2 for goalkeepers). Abilities, registered position and A / B positions, reputation, form, injury resistance, weak foot and an estimated playing style.
  - Import one player, the players shown, a team, a league or everything; players are matched **by name only**, automatically (unique exact names) or manually (review and choose).
  - Each group (abilities, positions, style, reputation, weak foot, form, injury) can be switched off before importing.
  - **Lower-rated players** setting: lowers the abilities of players rated 65 or less by up to 8 points, fading out to nothing at 78; the best players are never touched.
  - Also in the Squads tab: *Scout* on every player row, *⚽ Scout DB* on the player page, *⚽ Scout DB for this squad* above the squad.
- **Managers from the Scout DB** (Managers tab): the manager attributes for the managers found by name, estimated on the editor scale (70 = the median manager).
- **Player.bin: playable positions, playing style and corner-kick motion are now read** for every player in the game (located against a Master League save: exact on all 25,858 players present in both). Line-ups, team ratings, call-ups and the Match Sim now know who is A or B in each role; *Edit this player* copies them, and editing one position keeps the others.
- **Auto line-up · all teams** (Game Plan): best eleven, bench, set-piece takers and captain for every team at once, each keeping its own formation; teams with fewer than 11 available players are skipped and listed.
- **Goalkeeper development**: forecast and potential now use a standard model for goalkeeping abilities (the measured curve shifted three years later: growth until about 28–29).

### Changed
- **Scout DB power scale**: the overall level of each player now follows a fixed scale of source ability levels (from about 58 for the lowest professional levels to 90+ for the world's best), weighted 80% against the model's own estimate so that each player keeps some individuality; the ability profile is kept and moved as a block. Serie A starters average about 79, Serie B starters about 71.
- Reputation of imported players in bands of 10 of the source potential: under 120 → 1, 120 → 2, 130 → 3, 140 → 4, 150 → 5, 160 → 6, 170 → 7, 180 or more → 8.

## Alpha 0.7

### New
- **Match Sim** (new tab): Team 1 against Team 2 with each side's game plan (one of the team's three presets, or any formation), starters and bench (swap by clicking), style, defensive line, stakes (must win / normal / a draw is fine) and motivation. Every player has a **form** of five arrows (↓ ↘ → ↗ ↑), kept by the editor. Match types: friendly, league, derby, title / relegation decider, cup tie and cup final (extra time and penalties). *Play match* shows the match minute by minute (goals, assists, cards, injuries, substitutions), then the statistics, player ratings and man of the match; *Simulate 1000×* gives win / draw / loss chances and the most likely scores. It is a statistical model calibrated on real football averages, not the game's engine.
- **Match Sim reads more abilities**: crosses from the wide players (Lofted Pass, Curl) to the players in the box, chosen and winning the duel by Heading, Jump, Physical Contact and height against the opposing centre backs; corners and wide free kicks bring the centre backs forward; shots from distance by Kicking Power and Curl; injuries depend on Injury Resistance and Physical Contact. Aggression decides who commits fouls and gets booked, Finishing who scores in the box.
- **Master League moves update the contract club.** Until now a transfer changed only the squads, so the player stayed under contract with his old club: the game treats that as a loan and could put him back or release him. Transfer, exchange, signing and release now also set (or clear) the contract club and the contract dates. Not confirmed in the game yet.
- **Exchange in Master League**: after choosing the destination club the editor shows the player's salary, both clubs' wage bills before and after, and the destination players with the closest salary (same role first) to exchange him with; a free agent can be signed by releasing one of them.
- Salary shown in bold on every Master League row, with a **loan** tag when the contract belongs to another club.
- **Save ML** next to Save in the top bar (it pulses while the career has unsaved changes).
- **Reload OF / Reload ML**: read EDIT00000000 or the Master League save again from disk, for example after playing and saving in the game. They use the linked save folder, or the file as it was opened or saved (Edge / Chrome); unsaved changes are discarded after a confirmation.

## Alpha 0.65

### Changed
- OVR recalibrated on 44 in-game values (36 within ±1, 43 within ±2).

### New
- **Paste format v1**: new lines `ID`, `Club` and `Date of Birth`. The editor writes ID and club in every export.
- **Bulk import matching**: by ID, or by name / shirt name / surname checked against nationality, age and position. Only sure matches are pre-selected; the dialog shows how each player was matched.
- **Export list** in the Database tab: all players of the current list in one paste file.
- **Forecast** on every player page: each ability and the OVR season by season for the next five seasons of a Master League.
- **Delete created players**: players created by the user (in the game or in the editor, ID 2147483648 and up) can be deleted from the squad table or their page; they leave every squad first. Database players cannot be deleted.
- **Paste & apply** on every row of the squad table and on every player page: reads the stats from the clipboard and applies them to that player in one click (asks first if the paste is for someone else, and then keeps the player's name).
- **Suggested B positions** in the conversion of a pasted page (it gives only the natural positions). The model was learnt from the positions of 23,000 players in a FL2027 career: 71% of its suggestions match the game.

## Alpha 0.6

### New
- **Master League editor (experimental).** Load a Master League save (`ML00000000`) next to the EDIT file.
  - Browse every squad and the free agents as they are in the career, search any player, compare the rating in the career with the option file, see salary and contract end.
  - Player page with database / option file / Master League values side by side; abilities, registered position, reputation, age, playing style and playable positions are editable in the save.
  - **Bring to ML**: carry a player modified in the option file into the career, keeping the development he already had (*value in the save + option file − original database*), or overwriting it. One player at a time or all modified players at once; repeating it never adds the change twice.
  - **Transfers inside the career**: move to another club, release, sign a free agent. Confirmed in the game between CPU clubs; it does **not** work towards the club you control (the player becomes a free agent).
  - Ability changes are confirmed in the game.
  - **Save to folder**: with *Link save folder* active the Master League save is overwritten in place, like the EDIT file (previous file kept as `.backup`).
- **Growth chart** on every player page: expected rating now, in 3 and in 5 seasons of a Master League.
- **Formation families and historical game plans.** 21 shapes grouped by family and 34 historical plans (teams and managers of different eras), each with its own player positions and team instructions.
- **Plan Library.** All built-in and historical plans in one place; edit, duplicate, create custom plans, apply them to any team, and exchange them as text.
- **Tactics files.** Import and export `.PES2021_tactics` files (nkei's format on Evo-Web).

### Changed
- **Potential** is now simulated season by season with the development measured on a real Master League save (22,000 players): growth until about 25–26, almost the same for everyone, a little faster for reputation 6–8; goalkeeping abilities do not develop.
- **Pasted player page**: only the text paste is left; fetching the page from a link was removed because browsers block it.

### Fixed
- **Goalkeepers read from Player.bin**: GK Catching and GK Reflexes were swapped. Goalkeepers converted to modified players with earlier versions have the two values exchanged in the EDIT file and should be checked. OVR recalibrated accordingly (37 of 41 reference values within ±1).
- Position level **B** is confirmed as the middle value (it is used throughout the Master League data).

## Alpha 0.5

### New
- **Injured / Out of squad.** A player can be flagged as unavailable from the squad table or from his page, with a free note. He is sent to the reserves of every team he is in (a starter is replaced by the best available player for that role, and takers / captain are reassigned), he cannot be picked in Game Plan, and auto line-up, auto call-up, Global Adjust and the manager effect skip him. Optionally his abilities are lowered to 40 or 50 in the EDIT file so that the CPU does not pick him either. **Recover** makes him available again and restores the abilities.
  - The flag is kept by the editor (with the manager data), not in the EDIT file: the game has no "injured" state in the option file.
  - New Database filter: *Unavailable (injured / out)*.

### Changed
- "Rtg" is now called **OVR** everywhere.
- **Potential** always shows a number (equal to the OVR when there is no growth left).
- **OVR** recalibrated on 41 in-game values (37 within ±1); centre backs and midfielders were about one point too high.

## Alpha 0.4

### New
- **Potential.** Every player gets an estimated potential rating (the rating he could reach at 27). Players aged 27 or more have no growth left. Before that, growth depends on the years left, on the current rating and on reputation, and it flattens as the rating gets high. Shown on the player card, in the squad table and in the Database, where it can be filtered and ranked like any other value. It is an estimate of this editor and is not stored in the game.
- **Rating on the pitch.** In Game Plan each starter shows his rating in the role of the slot he occupies. A player out of position is recalculated for that role, lowered, and flagged in orange (related role) or red (wrong role).

### Changed
- **Team ratings** are based on the squad's best eleven in a 4-4-2 instead of the current starters, with a small weight (10%) for the next best players, so they no longer drop when the line-up is changed.
- **Name shortening** added to Global Adjust (`N. Surname`).

## Alpha 0.3

### New
- **Team ratings and ladder.** Every team gets a Team / DEF / MID / ATK rating from the best eleven of its squad in a 4-4-2 (each rated in the role of his slot; DEF includes the goalkeeper), whatever the current line-up. The team value also gives a small weight (10%) to the next best players. Shown at the top of the team page and in the new **Ladder** view in Squads, which can be filtered by league and sorted by any column.
- **Formation presets** in Game Plan: 4-3-3, 4-4-2, 4-2-3-1, 4-2-1-3, 3-5-2, 5-3-2, 4-3-2-1, 4-2-fantasia, 4-3-3 false nine. After setting one you can pick the best eleven for it straight away.
- **Save location.** *Save as…* asks where to write the file every time. *Link save folder* lets you choose the game's save folder once: Save then overwrites `EDIT00000000` there and keeps the previous file as `EDIT00000000.backup`.
- **Manager filters**: by nationality, by league, with or without a team, national teams.
- **Name shortening** in Global Adjust: turn the names of the filtered players into the short form `N. Surname` (Korean and Chinese names can be skipped).

### Changed
- **Created players** now use the ID range of players created in the game (from 2147483648). IDs outside that range made the option file fail to load.
- **Auto line-up** also sets the set-piece takers and the captain, and orders bench and reserves from goalkeeper to attack.
- After a manual substitution, a taker or captain who left the eleven is replaced automatically.
- **Overall rating** recalibrated on 31 in-game values from 62 to 89 (29 within ±1).

### Known limits
- Created players are still unconfirmed in the game with the new ID range.
- Choosing where to save and writing into a folder need Edge or Chrome (the exe uses them); the folder link has to be chosen again at every start.

## Alpha 0.2

### New
- **PES 2021 support.** A game selector next to *Load files*: auto-detect (default), Football Life 2027, PES 2021, or a custom 64-byte key file for other patches. The file is saved back with the key it was opened with.
- **Create player.** New players get a brand-new ID (the next one after the highest in use) and copy their look from any existing player. *Experimental: not yet confirmed in the game.*
- **Global Adjust page.** Change abilities for many players at once: filter by league, team, national squads, free agents, position, nationality, age, rating or any stat; adjust a group or a single ability by percent, by points, or set a fixed value. Preview before applying.
- **Manager attributes.** Nine staff attributes per manager (Goalkeeping, Attacking, Defending, Fitness, Possession, Technical, Tactical, Set pieces, Determination), 40–99 with 70 as neutral. They are kept by the editor, not in the EDIT file.
  - **Manager effect** on a squad: raises or lowers the players' abilities according to the manager; can be removed again, and re-applying never stacks.
  - Manager database tools: export / import as CSV, read a pasted staff page, generate a baseline from squad strength, export / import the whole managers file.
- **Application icon** and window icon.

### Changed
- **Overall rating** now uses a per-position regression model, calibrated on 25 in-game values (all within ±1, 15 exact). Ratings below about 80 are not yet verified against the game.
- **Set pieces & captain** moved from Squads to **Game Plan**; only the eleven starters can be chosen. A taker who is no longer in the XI is flagged.
- **Playable positions** format: `LWF, SS(B)` — no suffix = A, `(B)` = B. The two-line form (`Playable Positions B:`) is also accepted.
- **The conversion of a pasted page** now also outputs reputation and playable positions in the shared format.
- An empty `<Player Skills>` or `<COM Playing Styles>` section in a paste no longer clears the existing ones.
- Converting many players at once is much faster (thousands per second).
- The program now uses a fixed local address so that manager data is remembered between sessions; only one instance runs at a time.

### Known limits
- Most features are still **not confirmed inside the game**. Keep a backup of your EDIT file.
- PES 2021 support was tested on the key handling only, not on an original PES 2021 EDIT file.
- Created players exist only in the EDIT file; whether the game accepts IDs that are not in its database is untested.
- Mass changes and the manager effect turn database players into modified players, which relies on the same untested assumption as "Edit this player".

## Alpha 0.1
- First release: squads, game plan with virtual pitch and auto line-up, transfers, database with filters and ladders, national call-ups with auto call-up, player editor, paste import / export, conversion of a pasted page, leagues, managers, competition and stadium names.
