# SF6 Meta Agent Description

## Part 1: Profile of a consistent winner

This is the player I'd expect to win most of their sets over time, against many opponents and characters. It isn't the most exciting player in any one game. It's the player whose bad nights still look like wins.

**Four ways to describe a player (names in `tools/docs/GLOSSARY.md` of shotokan-sf6/tools; reworked 17 Dec 2026, obs-0079):**
- **Set style:** how someone played one set (Aggressive, Balanced, Defensive or Fundamentalist). It moves from set to set. Since 8 Dec 2026 (v2) it is built from choices only: aggression (pressing on defense, Drive Rush pressure, jumps against the character) and fundamentals (few whiffs per press, anti-air rate); it no longer uses counter hits, which mostly recorded who won (obs-0065).
- **Player archetype:** pooled over 10+ sets on one character, measured against that character's average and the player's MR band (v2, 8 Dec 2026). The archetypes are Rushdown and Observer (two ends of one axis), Counter-puncher and Wall (two ends of another), Maniac, Footsies Enjoyer, Space controller, Zoner, Grappler (command-grab characters) or Throw-heavy, and Balanced. A player between two shows as "A / B". Since 17 Dec every archetype carries a confidence word from how often it wins the resamples of the player's sets: High (70%+), Medium (50-69%) or Low.
- **Spectra:** 1-5 scores between two named opposite ends, measured against the player's character; 14 visible (on profiles) and 2 internal (set pages only). See the table below.
- **Style labels:** names for pairs of spectra when both lean clearly (e.g. Herder, Turn-Taker, Converter). A profile shows a label only when it held in most of the player's sets, and the profile line gives the archetype and the player's 2-3 most extreme visible spectra in words.

**Expected player archetype:** no single one. The 97 player-character pools with 10+ sets all win 60-70% of their sets: Space controller 70% (12 players), Zoner 69% (9), Observer 68% (7), Rushdown 68% (6), Maniac 67% (5), Counter-puncher 64% (12), Wall 64% (7), Footsies Enjoyer 64% (4), Grappler 64% (2), Throw-heavy 63% (17), Balanced 60% (16). Confidence: 41 High, 39 Medium, 17 Low, and 51 pools are "A / B" (17 Dec 2026, obs-0079).
- Pools with 10+ sets are mostly the stronger players, so these records are hints. On 8 Dec (52 pools) Maniac had the lowest record (60%); with 97 pools it doesn't, and no archetype stands out. Space controller and Counter-puncher still lean on measures that come with winning (holding the screen, counter hits).

**Expected set style in most sets:** **Fundamentalist** (few whiffs, anti-airs, middling aggression), though its edge has narrowed. In ranked, without .shog's sets, it wins 59% of its player-sets (of 660), against 51% for Aggressive (968), 46% for Balanced (1,029) and 45% for Defensive (1,140) (17 Dec; on 8 Dec it was 69%, 52%, 47% and 42% over 2,368 player-sets). At 2000+ every style won more on 8 Dec, and **Defensive** won 56%: waiting paid at the top, not below 2000 (23-37%; not recounted since).

### Spectra (1-5)
Every spectrum is scored against the player's character (a Cammy's jumps against other Cammys'). Composure, Adaptability and Variety were dropped on 17 Dec 2026: the first two were noise as player traits and leaned toward the winner, and Variety added little to telling players apart. Resource use and Cash-in became one internal spectrum, Drive spending, with Cash-in as its qualifier. Press value became the qualifier of Button economy. Poke volume is new.

Figures, unless marked, are from the 17 Dec recount and obs-0079:
- **W:** winner vs loser of the same set (2,292 decided sets; "%" is the share of sets with a difference where the winner scored higher).
- **MR:** the mean by MR band (1600 or below, 1601-1799, 1800+, notables).
- **N:** notables against their non-notable opponents in the same set (688 sets).

| Spectrum | Expected score | Why |
|---|---|---|
| Temperament (defense): Reversal timing ↔ Delay timing | **3-4** | Blocks first after blockstrings and on wake-up, and acts on a delay (about a 6-frame throw tech, or ~12f against staggers) instead of pressing on reversal timing. Still challenges with a fast button often enough that frame traps are a real risk for the attacker. (W: 3.03 vs 3.09, 48% of 2,271. MR: flat, 2.83-3.16. N: even, 49%. What separates on wake-up is the result, not how often they wait.) |
| Temperament (offense): Presses when minus ↔ Respects minus | **4** | After their own attack is blocked and leaves them minus, waits instead of pressing into the defender's faster buttons, and uses plus frames on purpose: frame traps when the defender mashes, staggers when they delay, a throw when they just block. (W: 3.17 vs 3.13, 52% of 1,478. MR: 2.30, 2.90, 3.23, notables 3.40. N: notables respect minus more in 55% of 331 sets, and 58% of 59 even when the notable lost. A level marker more than a set decider.) |
| Risk tolerance: Low ↔ High | **3** | Wake-up reversals mainly when they kill or swing the round, and Drive Impact as a punish or a read rather than a habit. Takes the throw midscreen, and gambles when losing and the gamble wins the round. Forward jumps are no longer in it (see Jumping). (W: 3.08 vs 2.90, 55% of 2,292. MR: highest at 1600 or below, 3.25, against 2.89-2.97 above.) |
| Initiative: Reactive ↔ Proactive | **2-3** | Lets the opponent make the first mistake at the edge of their range, then punishes it; doesn't need to start every exchange. (W: 2.71 vs 2.87, winner higher in only 48% of 2,031. N: notables 2.48 vs 3.05, more reactive in 60% of 527 sets, the same in their wins and losses. Who starts exchanges doesn't decide sets; what each press earns does.) |
| Jumping: Grounded ↔ Airborne | **2-3** | Jumps about as much as their character usually does, or a little less. (Was "Neutral" until 17 Dec. W: 2.95 vs 2.88, 53% of 2,292. MR: 3.48 at 1600 or below, then 2.77-2.98. How often a player jumps doesn't decide sets; whether the jumps get anti-aired does, see Upsets.) |
| Offense mix: Strikes ↔ Throws | **3-4** | A throw is part of the default offense once the opponent respects strikes. (Throws as a share of the hits that opened the opponent up in pressure and oki. W: 3.07 vs 3.06, 51% of 1,445. MR: 2.64, 2.73, 3.06, notables 3.28. Throws landed separate more: 0.83 vs 0.63 a round, 66% of 2,036.) |
| Defense method: Blocks ↔ Parries | **3** | Blocks by default. Parries and Drive Reversals are tools, not the defense. (W: 2.92 vs 2.94, 50% of 2,276. N: notables 3.10 vs 2.92, 54% of 542: notables parry a little more, see the fireball parries below.) |
| Button economy: Patient ↔ Busy, qualifier observant / passive | **3, observant** | Presses about as much as anyone. What matters is what each press earns (the qualifier: damage per decision press against the character, observant when high). (Theory #4. W: 3.09 vs 2.97, 57% of 2,287. MR: busiest at 1600 or below, 3.53, against 2.86-2.97. Decision presses per round are almost even, 12.41 vs 12.23, while damage per press is 689 vs 497, higher for the winner in 85% of sets. The qualifier is close to the result itself, so read it as where the winning shows, not why.) |
| Poke volume: Few pokes ↔ Poke-heavy | **any** | Pokes as much as suits the character and the player. A poke is a medium or heavy normal pressed in neutral that can't be cancelled; a lone cancellable 2MK is counted apart (Uncancelled 2MK). (New 17 Dec. W: 3.06 vs 2.98, 53% of 2,287. MR: flat, 3.00-3.12. N: 55% of 515. It describes a player without saying who is better. What separates winners is what the pokes earn: net damage per poke, 66% of 1,615; obs-0073.) |
| Footwork rhythm: Stutter-stepper ↔ Glider | **any** | Moves however suits the character and the player. (From neutral movement in the captures. W: 2.81 vs 2.84, 50% of 1,753. MR: stutter-steps more higher up, 3.45 at 1600 or below to 2.63 for notables.) |
| Direction: Advancer ↔ Retreater | **any, as long as it wins the corner** | Walking forward pays only when the threat behind it pushes the opponent back. (W: 2.84 vs 2.84, 50% of 1,753. MR: 3.48 at 1600 or below to 2.64 for notables. Paired with Space, the Herder who advances and takes ground wins 68% of player-sets and the Cornered advancer 14%; obs-0057, obs-0079.) |
| Neutral posture: Crouched ↔ Upright | **any** | (W: 3.20 vs 2.98, 56% of 1,753. Rarely crouching is a tell for lows, not a weakness by itself; it is also the single best fingerprint of a player's style.) |
| Gap-closing: Walks in ↔ Dashes / rushes in | **any** | (Forward dashes and raw Drive Rushes. W: 2.88 vs 2.98, 48% of 1,753.) |
| Escape: Holds ground ↔ Back-dasher | **any** | (Back dashes. W: 3.05 vs 3.01, 51% of 1,753. MR: back-dashes more higher up, 2.60 at 1600 or below to 3.15 for notables. Movement style describes a player; it doesn't separate winners from losers, obs-0057.) |
| Drive spending: Saves ↔ Spends, qualifier Cash-in *(internal)* | **4, cashing in** | Spends Drive and super where it pays (a hit-confirmed Drive Rush cancel, a corner carry, a burnout that ends the round, a super that kills) and keeps enough back to defend. The Cash-in qualifier is the share of the spend that went into combos that landed. (Drive bars, plus half a point per super bar and 1 per burnout, per round. W: 3.79 vs 2.58, 81% of 2,049, the widest gap of any spectrum. It mostly records who won: notables score higher in 82% of the sets they won and 23% of those they lost. Set pages only.) |
| Space: Gives ground ↔ Takes ground *(internal)* | **4** | Spends more of the round cornering than cornered. (W: 4.01 vs 2.48, 78% of 2,290; winners corner the opponent for 21.6% of live time against 13.7%. Partly the result of winning; set pages only.) |

**Style labels** name pairs of spectra when both lean clearly. Records below are for player-sets in decided sets, without .shog's (17 Dec, obs-0079):
- **Offense mix × Temperament (offense):** Turn-Taker (strikes, respects minus) 60% and Judoka (throws, from plus frames and oki) 57%, against Tick-thrower (throws, also while minus) 53% and Turn-Stealer (strikes while minus) 50%. The consistent winner is a **Turn-Taker or a Judoka**: the labels that respect minus win more, whether the offense leans to strikes or throws.
- **Labels that carry the result:** Converter (spends and it lands) 86%, Button taker (busy, observant) 94%, Observant (patient, observant) 66%, Herder (advances, takes ground) 68% and Controller (retreats, takes ground) 78%. Their opposites are Hoarder 8%, Passive 0%, Volume presser 22%, Pushed back 23% and Cornered advancer 14%. These use Cash-in, Press value or Space, so they describe where the winning showed more than why.
- **Near even, except Grinder:** Reversal gambler 55%, Gambler 50%, Cautious 47% and Grinder 40%. Early presser 52%, Early parrier 51%, Reader 48% and Holder 46%. The movement labels (Slippery, Fencer, Bailer, Planted, Rusher, Footsie player, Air-skipper, Neutral skipper) win 44-51%.

### What their games look like
Per round, winner vs loser over the 2,292 decided sets of the 17 Dec recount unless marked; "%" is the share of sets where the winner was higher.
- **Damage taken** comes mostly from honest 50/50s and lost neutral exchanges, not from pressing in pressure, jumping into anti-airs or blocked reversals. The loser takes more mid-range counter-hit damage in 66% of 2,282 sets (3,660 vs 2,729 a game). That count is from after Drive Rush hits moved to their own lens; it was 68% on 556 sets in obs-0056 (obs-0082). Being beaten on offense by the defender's wake-up is a small share at every band: 2% of damage taken from invincible reversals (Drive Reversal, and moves invincible, armored or counter from frame 1) and 1% from wake-up buttons (normals, throws, specials that aren't invincible, supers). Neither separates winners (51% and 49% of sets; split 20 Dec, obs-0084).
- **Damage dealt** comes from whiff punishes, punish counters on unsafe moves, and conversions from checkpoints (Drive Rush jab, plus-on-block strings, knockdowns).
  - Punish counters: 1.44 vs 1.03, 74% of 1,362 sets. Counter hits: 2.08 vs 1.68, 72% of 1,379. Since 16 Dec both are counted only in games whose capture carries the game's counter flags (obs-0082).
  - Whiff punishes (ground normals only): a chance is an opponent's whiffed ground normal with 15+ frames of recovery while the player was free and in reach, and every such whiff the player punished counts as a chance (18 Dec, obs-0083). 44.1% of chances converted against 34.7%, 61% of 1,160 sets. Before 18 Dec, punishes the reach estimate called out of reach dropped out of the chances (33.2% vs 20.8%, 65% of 517).
  - Block punishes: punishing a blocked move that is unsafe on block, with the defender still next to the attacker. Whiff punishes are the other kind: punishing the recovery of a move that missed. 80.6% of block punish windows punished against 70.9%, 59% of 407 sets (20 Dec, obs-0084). Windows no starter could reach are left out (16 Dec); before that fix (obs-0068) it read 56% against 48%. Winners punish more often, but the bigger gap is the size of the punish. By MR band: 70% at 1600 or below, 78% at 1601-1799, 77% at 1800+, 81% for notables.
  - A blocked unsafe move at range, where only a Drive Rush or a long button would reach, is rarely punished at any level (obs-0082, obs-0083). It is an internal measure, and reviews raise it only as a leak.
  - Light confirms: winners turn 44.1% of their counter-hit lights into combos against 34.7% (57% of 780 sets), and notables 47.5% against 34.8% for their opponents (obs-0080).
- **Anti-airs:** close to every jump in their reach, and opponents learn to stop jumping by game 2.
  - Across sets it separates less than expected: 0.47 vs 0.38 a round (59% of 1,940 sets); 42.7% vs 36.5% of free jump-ins (56% of 1,676). Dive kicks and other arc specials are counted apart since 16 Dec (with them it reads 39.2% vs 32.5%; obs-0082). It depends on how much the matchup jumps.
  - In a matchup built on jumps it can decide the set: Cheez's Juri landed 33 Tensenrin anti-airs to the opponents' 9 over ten sets.
  - In upsets, the favourite's anti-air collapses from 44% to 29% (obs-0055).
  - Where it shows most is the jump that comes right out of their own pressure (anti-aired 49.1% vs 43.1%, winner higher in 56% of 314 sets) and, for notables, oki and wake-up jumps (41.2% vs 26.7% for their opponents; obs-0078, recounted in obs-0082).
- **Drive:** spent on hits and kept out of gapped blockstrings.
  - Combo Drive Rush cancels: 0.84 vs 0.44, 76% of 2,073 sets.
  - Raw Drive Rush: 1.30 vs 1.26, 53% of 2,124. It no longer separates winners: cancels made with under 3 bars had been counted as raw Drive Rushes until 16 Dec (obs-0082).
  - Pressure cancels on block: even, 0.42 vs 0.41 (51% of 1,922).
  - 2MK~Drive Rush (characters with a cancellable 2MK): it pays when about half the cancels become combos (from 1 in 8 for Cammy on damage alone to about 60% for Juri, whose Drive buys more elsewhere). Chun-Li's break-even is higher still (64%: its Drive buys a lot from confirmed hits). Player-sets above their character's break-even win 65% of sets, below it 44% (obs-0058, updated in obs-0059 with 3,273 cancels). Per set (obs-0081), the winner's cancels combo more (57.1% vs 45.1%, 64% of 500 sets), but the combo rate is about half at every MR band: a set-to-set swing, not a level marker.
  - Burnouts lean to the loser: 0.22 vs 0.26, and the winner burns out more in only 44% of 1,658 sets. A burnout spent on a combo that kills isn't counted (obs-0047, obs-0060, obs-0061).
  - Drive Reversals: 0.10 vs 0.11 (45% of 1,147 sets), though most sets have none. On 6 Dec the difference was all on wake-up (losers 0.051 a round vs 0.030); in blockstun it was even, and aimed at a pressure Drive Rush cancel or a blocked special it hits 93-94% of the time, while against lights and mediums about half get blocked (obs-0062).
  - Drive Impact: +604 vs +160 net damage per Drive Impact (58% of 671 sets); 15.8% of the winner's get hit against 25.4% (armor absorbs no longer counted as getting hit; obs-0082).
  - Drive Impact by context (22 Dec, obs-0086): each Drive Impact is a combo, an answer to the opponent's Drive Impact, a wake-up, one against a committed move (the opponent in a move, in the air, in a Drive Rush, a dash or a Drive Parry; a likely reaction when started 15+ frames in) or a cold read. Winners throw about as many (0.20 vs 0.17 a round, 58% of 1,745 sets; cold reads 54%, against committed moves 50%), but theirs land: read Drive Impacts 59.9% vs 42.7% (65% of 385), against committed moves 54.5% vs 39.0% (62% of 200), nets of 1,198 vs 125 per read Drive Impact (62% of 519).
  - Near-free Drive Impacts: a near-free chance is the opponent burnt out, or cornered at 1 bar or less, while the player holds a bar. Winners take 16.5% of them against 11.0% (62% of 1,042 sets) and 24.0% against 13.1% when the opponent is burnt out (64% of 927); 32 of 44 notables take more of the burnout ones than their opponents. A Drive Impact on a burnt-out opponent lands 58.1% and nets 1,275 (2,135 Drive Impacts). The rate is flat across MR bands (11-16%), so it decides sets rather than marking a level.
  - Below 1600 MR players throw two to three times as many Drive Impacts (0.36 a round, against 0.13-0.17 above), as cold reads and against committed moves alike. The volume doesn't pick the winner inside any band (52-54%).
- **Lethals:** they finish the round when they can. Lethal chances (a combo where a route their character has landed would kill) convert 87% of the time from 1800 MR up, against 79-80% below. The drops are mostly unconfirmed counter hits, and nearly half needed no meter (obs-0048). Within a set, conversion separates winner and loser a little: 77.9% vs 68.9%, 57% of 1,376 sets (route libraries rebuilt from flagged captures, 16 Dec).
- **Below 1800, punishing and anti-air swing a player's sets:** three training-group players on different characters (Akuma about 1,700 MR, Blanka and Juri in Diamond, 113 sets) punished 49-58% of block punish windows in the sets that went their way against 31-36% in the others, anti-aired 35-54% against 22-37%, and nearly doubled their combo Drive Rush cancels. Raw Drive Rush didn't move. Small sample, but the same split on all three (obs-0064).
- **Throws:** part of the default offense. Winners land 0.83 throws a round to the loser's 0.63 (66% of 2,036 sets), and the share of openings that are throws rises with MR (Offense mix, above). Throws mattered most below 1400 MR and from 1700 up, not at 1400-1699 (obs-0056).
  - When a throw-led player stops throwing, their offense shrinks to whatever the opponent is ready for. AZ_Young02 vs PepsiHeart: 15 throws in games 1-4 went 3-1, none in games 5-7 went 0-3, and 5 in games 8-9 went 2-0.
  - Within a character it can be the gap between levels. Broski's A.K.I. (about 2,000 MR) threw 1.6 times a round and looped the throw after knockdowns 80 times in 20 sets. Zastorial's (about 1,530 MR) threw 0.7 times and looped it 13 times in 15 (obs-0026).
- **Defense:** they hold block only a little more than losers: 21.4% vs 20.7% after a blocked string (52% of 2,278 sets), 21.2% vs 19.5% on wake-up (54% of 2,241). But they took less of their damage on wake-up (11% of damage taken vs 12%, 3 Dec), and their wake-ups cost less: -215 net per wake-up against -492 (77% of 2,292 sets). The difference is the wake-up option they pick, not how often they block.
  - Invincible reversals (OD DPs and invincible supers) don't separate winners from losers: about 5.7% of wake-ups for both. Notables use them on about 5% of wake-ups (median 4.8%, none above 11%), a little more when the attacker has committed (a meaty started, a Drive Rush spent, cornered), and after a baited one they reverse again on 22% of the next wake-ups, against 5-6% after one that landed (obs-0062).
- **Matchup rules:** some characters change what defense costs. Arjun's blocked pressure leaves white (recoverable) health that his next hit cashes in: 24-36% of his damage came that way in every reviewed Arjun set. Damage in the data counts that white health (since 23 Nov 2026).
- **Space:** the set winner takes more ground in 78% of 2,290 sets (Space) and corners the opponent for 21.6% of live time against 13.7% (75%). In round win chance (obs-0085), being cornered mid-round costs as much as 7.4% of health (742 damage on a 10,000-health character), more than being six Drive bars down. 34 of the 38 notables with 5+ sets against non-notable opponents corner more than their opponents (17 Dec). On 10 Dec the exceptions were 3Dolla's command-grab Alex, cornered more even in wins (obs-0053), and Dogura's Akuma, even on the corner against evenly matched Japanese ranked opponents (obs-0061, obs-0064). In upsets the corner matters less: the underdog out-corners the favourite in only 55% (obs-0055).
- **Adaptation:** when they lose a game, the next game shows a specific change (e.g. "stopped teching, started back-jumping in the corner"), tagged *New* or *Improved*. This is the reviewer's call (Elastic vs Inelastic), not a stored score. The closest measure: an opponent's round opener that already worked lands again 34.3% of the time against the winner and 40.0% against the loser (winner lower in 56% of 477 sets, a hint; obs-0077).
- **Comebacks:** they come back from 0-1 often, because they treat the first game as information.
- **They win more than their state says.** From the game state alone (health, Drive, burnout, super, corner, timer, score), a 300+ MR favourite's rounds average a 62.0% win chance, but that player wins 80.5% of them (1,248 rounds; 58.2% against 70.2% at a 150-299 gap). The stronger player gets better states, but mostly wins by doing more with the same state: converting, punishing and defending it (obs-0085).

### What the data says so far
From 2,292 decided sets (winner vs loser of the same set, unweighted, excluded sets left out; recount of 17 Dec 2026, after the full re-analysis of 16 Dec, the punish-window and lens fixes and the spectra rework of 17 Dec; `py tools\cli.py findings recount`; checked again on 20 Dec with 2,747 decided sets, obs-0084: the headline figures moved by a point or less; and on 22 Dec with 2,839, obs-0086 and obs-0087, after the oki timing fix). Earlier counts: 711 complete sets on 3 Dec, 588 on 2 Dec, 400 on 29 Nov, 341 on 28 Nov, 215 on 26 Nov, and earlier versions were MR-weighted at 122 sets. Bullets marked with an older date or observation keep the numbers of that count.
- **Set styles** (v2, ranked, decided player-sets without .shog's, 17 Dec 2026): Fundamentalist 59% (660), Aggressive 51% (968), Balanced 46% (1,029), Defensive 45% (1,140). On 8 Dec (2,368 player-sets) it was 69%, 52%, 47% and 42%; the Fundamentalist edge narrowed with the bigger pool and the re-analysis (likely; the cause isn't isolated; obs-0079). Before v2, Fundamentalist (counter hits) won 73% and Defensive 25%, because the style recorded the result (obs-0065).
- **Player archetypes** (v2, 97 player-character pools with 10+ sets, 17 Dec): every archetype wins 60-70% of its sets, from Space controller 70% (12 players) to Balanced 60% (16); see Part 1. Players with that many sets are mostly the stronger ones.
- **Clearest differences:**

  | Measure | Winner higher in |
  |---|---|
  | Damage per decision press (689 vs 497) | 85% |
  | Drive spending (internal spectrum) | 81% |
  | Super bars spent (0.90 vs 0.51 a round; 24 Dec, comes with winning the round) | 81% |
  | Space (internal spectrum) | 78% |
  | Combo Drive Rush cancels (0.84 vs 0.44 a round) | 76% |
  | Cornering share of live time (21.6% vs 13.7%) | 75% |
  | Punish counters (flagged captures) | 74% |
  | Counter hits (flagged captures), net damage per cancellable normal in neutral | 72-74% |
  | Oki strings that landed (0.85 vs 0.54 a round; 22 Dec, oki within 12 frames of the wake-up) | 74% |
  | Reversal economy per wake-up (rescored 22 Dec; 70% before) | 66% |
  | Read Drive Impacts that landed (59.9% vs 42.7%; 22 Dec) | 65% |
  | Net damage of the round's opening exchange | 67% |
  | Throws landed, net damage per poke | 66% |
  | 2MK Drive Rush cancels that comboed | 64% |
  | Clean lights confirmed, block punish rate, whiff punish rate (ground normals) | 59-61% |
  | Anti-airs | 58% |

  Winners also lose less per wake-up (-215 vs -492, 77%) and use fewer wake-up Drive Reversals (in blockstun it's even; obs-0062).
- **No difference** (winner higher in 48-57% of sets):
  - Pressure Drive Rush cancels (51%) and raw Drive Rushes (53%).
  - Throw techs (50%).
  - Holding block after a string or on wake-up (52-54%).
  - Decision presses per round (12.41 vs 12.23, 54%) and neutral pokes per round (52%).
  - Every visible spectrum: Temperament (defense) 48%, Temperament (offense) 52%, Initiative 48%, Jumping and Poke volume 53%, Button economy 57%, Risk tolerance 55%, Defense method 50%, Offense mix 51%, the movement spectra 48-56% (obs-0079).
  - Perfect parries (55%).

  Perfect parries lean slightly to winners (0.20 vs 0.17 a round), though notable players parry clearly more than their opponents (0.29 vs 0.18 a round, obs-0041). Initiative leans slightly to the loser.
- **Level markers that don't decide sets (obs-0079):** four spectra move with MR and separate notables from their opponents in wins and losses alike, but barely pick the set winner. They are Temperament (offense) toward Respects minus, Offense mix toward Throws, Jumping toward Grounded, and Initiative toward Reactive. Read them as what the climb looks like, not as what wins tonight.
- **Light confirms (obs-0080, 17 Dec 2026):** a ground light that lands with a combo available is a confirm chance. Winners confirm more of every kind: counter-hit lights 44.1% vs 34.7% (57% of 780 sets), clean 40.7% vs 29.9%, punish counters 75.2% vs 68.2%. Punish-counter lights are confirmed 49% of the time at 1600 or below and about 76% from 1601 up. Counter-hit lights split the top: about 36% for 1601-1799 and 1800+ non-notables, 46.6% for notables (19 of 26 out-do their opponents).
- **2MK~Drive Rush per set (obs-0081, 17 Dec 2026):** the winner's 2MK cancels combo more (57.1% vs 45.1%, 64% of 500 sets) and go into blocked pressure less, but the combo rate is about half at every band (47-52%), so it is a set-to-set swing rather than a level marker.
- **Set winner by MR band** (without .shog's sets, 556 sets): these predict the winner in every band (obs-0056):
  - Damage per press: 84%, 735 vs 510.
  - Cornering: 74%, 22% vs 13% of live time.
  - Counter hits: 72%, 2.19 vs 1.65 a round.
  - Combo Drive Rush cancels: 71%, 0.60 vs 0.34.
  - Less mid-range counter-hit damage taken: the loser took more in 68%, 2,284 vs 1,640.

  Throws matter below 1400 and from 1700 up but not at 1400-1699. Anti-air (55%), lethal conversion (47%), burnouts, pressure Drive Rush cancels and defensive choices barely separate winners from losers.
- **Upsets** (the lower-MR player wins; without .shog's sets: 58 of 258 sets with a 50+ MR gap, 28 of 155 at 100+; obs-0055):
  - **The underdog** does more damage per press (607 vs 474 in its losses), punishes more (block punishes 59% vs 48%, whiff punishes 42% vs 33%) and lands more counter hits (2.10 vs 1.55 a round).
  - **The favourite's** anti-air drops from 44% to 29%, and its punishing collapses: block punishes 59% to 43%, and 63% to 29% at a 100 MR gap.
  - **Jumps are the neutral skip that matters.** Underdog jump-ins get anti-aired 19% of the time against 32%, and do 662 vs 382 damage a round.
  - **Same-set comparison:** in the upset sets, the underdog beat the favourite on damage per press and whiff punishes in 74%, and on anti-air in 61%, but on cornering in only 55%.
  - Skip specials and Drive Impact add a little; pressure Drive Rush cancels add nothing. Lethal conversion, burnouts and defensive choices don't change.
- **Decision presses** (where players press, with what, and what happens; `tools/full_review_decision_presses.py`): about a third of decision presses land, and about one in six gets the presser hit, for every player measured so far. Players differ in where they press, not in how well. Among three Cammy players (.shog ~1700, Coosco ~1880, RobTV ~1940):
  - 2MP as a mid-range check got .shog hit 28% of the time.
  - Pressing on the first free frame after blocking: 17% for .shog against 8% for RobTV.
  - Oki throws landed 90% for RobTV and Coosco, who throw on 11-19% of oki presses to .shog's 6%.
- **Economy of buttons:** every player measured takes 45-50% of a set's decision presses, so the share alone doesn't predict much. What separates them:
  - Damage per decision press against the opponent's: .shog 650 vs 494; Cheez 695 vs 490; jueks 601 vs 392; across all 1,355 complete sets (8 Dec), 754 vs 509 for the winner, higher in 86% (17 Dec: 689 vs 497, 85% of 2,287). The Button economy spectrum says the same: busy or patient barely matters (57% of 2,287); its observant / passive qualifier is where the winning shows.
  - Who wins the Drive war: Heretic had 0 burnouts, the opponents 0.21 a round.
- **Predictions:** blind pre-set predictions picked the winner in 66% of 2,131 graded blind sets (17 Dec), and the higher-MR player won 69% of the 2,123 decided sets where both MRs are known, so overall the predictions don't beat MR alone (they did at 69% vs 67% on 539 sets). By confidence, at 1,310 graded sets: Low 57% (366 of 643), Medium 72% (280 of 390), High 90% (235 of 262); the High-confidence calls beat MR (obs-0064, obs-0066; not recounted by confidence since). Many recent sets are strangers on Buckler with only MR to go on, and Low-confidence calls are not much better than a coin flip. So the predictions help most with the deciding factors (obs-0042, obs-0044).
- **Fireball Drive Rush:** across the fireball characters, a fireball into Drive Rush netted +156 damage per use for 1.3 Drive bars, against +224 for a raw Drive Rush at about 1 bar. Rounds where a player's fireball rushes netted positive were won 60.5% of the time (obs-0027). What decides it is the button after the first blocked one: a low or a throw, not a second mid strike.
- **Notable players** (445 flagged: everyone in Buckler's Master top 500 or a character's top 20, plus the hand-flagged players; sets between two notables drop out of the comparison; obs-0041, obs-0043, obs-0044, obs-0054, obs-0060, obs-0061, obs-0064, obs-0066, obs-0067). Of the 39 with five or more sets against non-notable opponents (18 Dec 2026):
  - 37 of 39 do more damage per press, 35 of 39 corner more and 33 of 37 use more combo Drive Rush cancels.
  - 24 of 28 land more counter hits and 23 of 28 more punish counters. Since 16 Dec these count only on captures with the game's counter flags, so fewer notables qualify (obs-0082).
  - 34 of 39 score higher on reversal economy per wake-up, 32 of 39 win the round's opening exchange, 31 of 38 perfect parry more and 30 of 37 land more throws.
  - 26 of 37 anti-air more, and 27 of 39 convert more whiff-punish chances (obs-0083). Only 10 of 38 burn out more than their opponents.
  - Named cases from the 10 Dec count: Shuto was the one notable not landing more counter hits (winning on damage per press), Broski the one not doing more damage per press, and 3Dolla and Dogura the ones not out-cornering. Hamad's E. Honda threw about half as often as the opponents (0.37 a round vs 0.80), and KT_DakCorgi's C. Viper won with almost no combo Drive Rush cancels (0.04 a round vs 0.35). JBJB's Rashid had the widest anti-air edge (0.93 a round vs 0.22 over 21 sets), and PhenomTheMoose the clearest of the large samples (0.46 a round vs 0.23 over 68 sets).
  - noahtheprodigy's Luke has the biggest cornering gap (35% of the round vs 8%) and throws almost three times as often as the opponents. Dogura (20 of 40 sets, even MR) shows the edges shrinking to almost nothing between evenly matched high-MR players (obs-0061).
- **How notable players lose sets:**
  - LeviHakai., 3Dolla and RiddlesMK lose the way 2BASSA and Shuto do: more mid-range counter hits taken (about 5,200-5,500 a game in losses against 4,000-4,700 in wins) and more throws from the opponent (obs-0053).
  - Shuto (Ryu / Akuma, about 2,240 MR) has the narrowest counter-hit edge (1.65 vs 1.62 a round), and anti-airs and parries less than the opponents. Shuto wins on damage per press and the corner. Shuto's lost sets took 5,921 mid-range counter-hit damage a game to 3,841 in wins, the same split as 2BASSA's (obs-0052).
  - Betty (11-11) kept the habits but not the damage per press, which is the measure that tracks winning.
  - Kilzyou's five sets against Broski went to whoever's throw game showed up: 8-9 throws won, 1-3 lost (obs-0043).
  - 2BASSA (24-16 over 41 sets) won when taking fewer mid-range counter hits (3,880 a game against 6,156 in losses) and anti-airing twice as often. 2BASSA's throw count barely moved; the opponent's did (obs-0045).
  - Paladin (Ryu, 22-16 over 40 sets) is one of the two who don't out-throw their opponents. Paladin's lost sets are the ones where the opponent pressed, threw and jumped more, and Paladin was opened up on block almost twice as much (obs-0046).
- **Blanka at the top (obs-0066):** the two notable Japanese Blankas (Shigematsu, ACQUA, about 2,030-2,150 MR) hardly use Blanka Ball in neutral (0.09-0.18 a round, against 1.2-1.4 for Diamond and 1,200 MR Blankas) and play mid range with 2MP, 2HP and 5MP. From far they use 3HP as a read, and at 1800+ Blanka's neutral 3HP nets +603 a press (90 presses), more than below Master (+355). They punish whiffs, throw, Drive Reversal after blocking and Drive Parry more than a Diamond Blanka, and few jump-ins get through on them.
- **Blanka's oki is the doll (obs-0071, 12 Dec 2026):** Blanka-chan dolls are now tracked from the capture's projectile log. 70% go out on a knockdown, and doll oki nets about +500 damage a setup (opponent hit first 49%, Blanka hit first 33%), while Blanka oki button presses net about -100. The 1800+ and notable Blankas put a doll out on about 1 knockdown in 14.
- **Pressing into plus, and oki strings (obs-0072, 13 Dec 2026):** after blocking a plus move, players press about as often at every level (22-26%), but lower-MR players get hit more when they do (31% at 1600 or below, 25% for notables), and set winners get hit less doing it. About 60% of oki follow-ups are frame traps at every level, and that share doesn't decide sets; net damage per oki string does. 40-53% of missed lethals in every group left the super unspent.
- **Pokes and pressure strings (obs-0073, 13 Dec 2026):** a poke is a ground normal in neutral outside an oki or pressure string; pressure starts only when the attacker's longest medium would reach. Net damage per poke (2 s window) is higher for the set winner in about 80% of sets, and winners' pokes get hit less (22-26% got hit). Whiffing pokes and the pressure frame-trap share (55-57% everywhere) don't decide sets. Split three ways (obs-0074): pokes are uncancellable mediums and heavies, with lights and cancellable normals apart; cancellable normals separate winners most steadily (72%), and in every class winners get hit less.
- **Fireball parries and perfect parries (obs-0075, 14 Dec 2026):** a parried projectile now says whether the parry was perfect (from its contact code, checked against the game's own perfect-parry counter). Of fireballs faced, notables parry 31% (everyone else 22%) and perfect parry 10.5% (4.5%); a third of notables' fireball parries are perfect against a fifth for others, and 19 of 23 notables out-do their non-notable opponents. It barely separates set winners (53%): the winner's edge against fireballs is losing less to them (net damage per fireball faced about -8 against -116, winner higher in 59% of sets), so perfect parrying reads as a skill marker more than a set-winning habit.
- **Elena at the top (obs-0067):** the notable and 1,900+ MR Elenas (15 players, mostly LeviHakai.) play mid range with 5MP, 2MK, 5HK and 6HP (4.95 presses a round there, 0.74 from far), use OD Lynx Song rather than plain Lynx Song from far (+1,105 a use), anti-air with Scratch Wheel and 2HP (36%), finish 87% of lethal chances and spend Drive on combo rather than pressure Drive Rush cancels. A 1,560 MR Elena matched them on punish counters and counter hits but took 16% of damage from whiffed buttons (theirs 7%).
- **Oki (Cammy and Mai, obs-0063):** notable Cammys and Mais lose fewer oki exchanges than other players of the character (13% vs 17% for Cammy, 10% vs 15% for Mai) with about the same success. They meaty-throw more and meaty-light less, stop after a blocked meaty about a quarter of the time, throw after a wake-up Drive Parry, and (Mai) start with 4HK and cover the wake-up with a fan after throws and SA1. They aren't more varied: everyone repeats an oki option on the next knockdown only 11-23% of the time.
- **Won vs lost sets at every MR band (obs-0069):** corner time swings the most (cornered 13-17% of the round in wins, 19-23% in losses), then combo Drive Rush cancels, damage per decision press, whiff punishes, and the player's own jumps getting anti-aired (20-22% against 26-29%). Anti-air rate barely moves between bands but drops in lost sets; Drive Impact nets 400-800 damage each in won sets against 40-290 in lost ones. Pressure Drive Rush cancels, after-block choices and burnouts don't swing.
- **Whiff punishes without throws (obs-0070, 12 Dec 2026; band rates recounted 18 Dec, obs-0083):** whiffed throws count apart from whiff punishes. Since 18 Dec, every whiff the player punished counts as a chance, so the band rates rose and the gap between bands mostly went away: ≤1600 37%, 1601-1799 39%, 1800+ 38%, notables 44% (12 Dec: 19%, 27%, 26%, 33%). Whiff punishing is a step to notables and a set decider (the winner converts more in 61% of 1,160 sets; 69% of 72 sets between two ≤1600 players), not a climb through the bands. The share of damage taken from whiff punishes is 12-14% at every band. Whiff-punish numbers on this page dated before 12 Dec (the upsets bullet) include throws. Punishing a whiffed throw tech (a shimmy punish) is its own stat: 0.05 a round at ≤1600, 0.08 at 1601-1799, 0.07 at 1800+ and 0.08 for notables (corrected 15 Dec 2026: a player being thrown had been read as a whiffed tech, which had doubled these and made the ≤1600 to 1601-1799 jump look real; obs-0076), and the winner does it more in 66% of top-level sets.
- **Reversal economy (obs-0076, 15 Dec 2026):** scoring each wake-up where the defender could reversal from the attacker's side (punish or damage taken, plus the defender's spent bars and burnout at measured values), the winner scores higher in 69% of 2,166 sets and notables out-do their opponents 33 of 38. Winners don't cover more wake-ups; they press on the wake-up and the reversals they face land less often (59.5% vs 69.7%). Rescored on 22 Dec with the new oki window (obs-0087): 218 vs 89 points per wake-up, winner higher in 66% of 2,835 sets, and 39 of 46 notables out-do their opponents.
- **Round starts (obs-0077, 16 Dec 2026):** the round start is the first 5 timer seconds; the opening exchange is every hit within 6 s of the round's first hit (the combo and its oki). Landing first is a small edge: the opening hitter wins 59.6% of rounds, and the winner lands first more often in 59% of 1,857 sets. What the opening is worth separates more: net damage of the opening exchange is +414 a round for the winner, higher in 67% of 2,247 sets, and 32 of 38 notables out-do their opponents. Most of that is the corner: an opening hit that leaves the victim cornered wins the round 74.0% of the time, against 52.2% when it doesn't, and winners carry 39.1% of their opening hits to the corner against 28.1% (62% of 1,495 sets). Winners also stop an opener that already worked on them more often: it lands again 34.6% of the time against 40.2% (469 sets, a hint).
- **Jump-ins by context (obs-0078, 16 Dec 2026):** each jump now says what came right before it (out of the defender's pressure, in the jumper's own pressure, around a knockdown, after a throw or tech, or neutral; about half are neutral). Winners anti-air the jumps that come right out of their own pressure more often (45.9% vs 38.7%, 57% of 384 sets). Notables stop 39.1% of oki and wake-up jumps against 23.4% for their opponents (27 of 37), though that barely decides sets yet (52% of 208). How often a player jumps from each context doesn't separate winners. Recounted on 17 Dec with arc specials apart (obs-0082): winners 49.1% vs 43.1% on jumps out of their own pressure (56% of 314 sets); notables 41.2% of 296 oki and wake-up jumps against 26.7% of 311 for their opponents.
- **Corrections, 17 Dec 2026 (obs-0082):** counter hits and punish counters count only on captures with the game's counter flags, and Drive Impact armor no longer counts as getting hit. Punish windows were re-measured, with mid rates counting stand-still windows only. Dive kicks and other arc specials are out of the anti-air rates. Drive Rush cancels under 3 bars are no longer raw Drive Rushes, and hits on a Drive Rush have their own lens. The numbers above use the corrected counts where they carry the 17 Dec date or no date.
- **Corrections, 18 Dec 2026 (obs-0083):** whiff-punish chances now include every punished 15-frame whiff, and whiffers without a box library get a learned reach. Whiff-punish rates rose at every band (see above), and whiffs counted rose about 8% after a split-move fix. Punish windows are also counted with movement (walk, dash or Drive Rush in first): close windows don't change, mid windows grow 4.6% and none of the added ones were punished. Sagat, Honda and Terry move names were fixed and Kimberly's spray cans are tracked; neither moved the pooled numbers.
- **The 17 Dec patch (obs-0084, 20 Dec 2026):** over 455 post-patch decided sets the winner's edges hold. Of 233 measures with 100+ sets on both sides of the patch, 3 move by 8+ points in the share where the winner is higher, and none is a headline edge. Damage per decision press is 671 vs 497 after the patch (82% of 454) against 689 vs 497 before (85% of 2,287), and the higher-MR player won 67% of 432 sets after against 69% of 2,123 before. Whiff-punish and block-punish edges look narrower so far (55% of 222 and 54% of 87); recheck as sets build up.
- **Spending and lost rounds (obs-0088, 24 Dec 2026):** set winners spend more super (0.90 vs 0.51 bars a round, 81% of 3,015 sets) and Drive (7.55 vs 6.16, 76%), but the gap belongs to the rounds they win. In lost rounds, set winners and losers spend about the same (super 0.31 vs 0.36, Drive 5.54 vs 5.28), and about a third of lost rounds end with three super bars unspent at every MR band. Winners deal more of their damage from oki (15.8% vs 13.3%) and less from neutral (38.6% vs 41.8%). Burnouts average about 12 s.
- **Round win chance (obs-0085, 20 Dec 2026):** each moment of a round has a win chance from the game state only (health, Drive bars, burnout, super, corner, timer, round and game point; not the players or characters). It matches what happened for health leads within a point. Health decides most of it, and a lead counts for more late: a 20% health lead is a 66.4% chance at @99 and 77.5% at @0. Mid-round, in health terms: cornered -7.4%, round point +5.9%, game point +6.4%, burnout -2.1% on top of the empty gauge, each Drive bar +1.0% (likely understated: the player behind on health often holds Drive). Super meter alone adds about nothing (unclear: the weight moved between fits).
- **Corrections, 20 Dec 2026 (obs-0084):** the reversal damage lens is split into invincible reversals and wake-up buttons (neither separates winners). "Close punishes" are now "block punishes", with the same numbers. Throw damage now counts in press outcomes, and the lethal check reads each patch's own routes; neither moved the pooled recount by more than a point.
- **Oki with real timing (obs-0087, 22 Dec 2026):** an oki string counts only when its first press is active within 12 frames of the defender's first free frame, and a timed first press (a strike with a known startup) is meaty when it is active on or before that frame and still active on it. The winner's edge holds: 0.85 vs 0.54 oki strings landed a round (74% of 2,549 sets), 0.33 vs 0.20 landed by the first press (69%), and 39 of 44 notables land more than their opponents. Meaty timing itself doesn't separate winners (37.6% vs 35.7% of first presses, 53% of 2,673 sets; notables 37.4% vs 37.2%), and 34-38% of first presses are meaty at every band. It is the safest timing: meaty first presses get hit 9.0% of the time, against 10.5% one to three frames late and 17.2% eight to twelve frames late (59,557 presses). Late presses land a little more often (18-21% against 15.2%), likely because they catch a defender who acted on wake-up.
- **Safe jumps (T-164, 22 Dec 2026):** the safe-jump number follows the defender's fastest usable reversal instead of assuming a 5-frame one. Safe jumps stay rare (0.03 vs 0.02 a round) and players take them more as MR rises: 2.8% of the knockdowns where one was available at 1600 or below, 6.2% at 1601-1799, 9.1% at 1800+ and 7.0% for notables (a hint; winners 6.7% vs 4.9%, 60% of 427 sets).
- **Corrections, 22 Dec 2026 (obs-0087):** late first presses (13+ frames after the wake-up) are no longer oki, so wake-ups not pressed on rise from about 14% to 31.6% (still even between winner and loser, 50% of 2,788 sets) and reversal economy is rescored (see above). Whiff-punish conversion keeps narrowing on the 17 Dec patch (54% of 252 post-patch sets, against 61% of 1,103 before; a hint). The Drive Impact edge looks wider after it (read Drive Impacts landed, 67% of 102 sets against 64% of 283; a hint, obs-0086).
- **Round openers:** in ranked, .shog's opponents land the first hit in 61% of rounds (49% across all of .shog's sets). The first hit alone isn't decisive; the expensive openers are counter hits on a mid-range button, and the opening exchange is worth most when it ends with the opponent in the corner (obs-0077).

The live numbers are on SHOTOKAN Web's What winning players do page; this section is updated as the data grows (`py tools\cli.py findings recount`, at every publish).

### Their weaknesses (none are huge)
- Can be slow to start, giving away the first round while they collect information.
- A very fast-paced opponent with a strong, unusual gimmick can steal a game before the adjustment comes.
- Delay-timing defense (blocking first, acting late) can be farmed by an opponent who throws more than average, until they adjust (and they do).
- When they're the favourite, their own anti-air and punishing are what slip in an upset, not their offense (obs-0055).

### How to beat them
Don't try to out-guess them; they want to play the guessing game. Change what you do before they adjust. Take the round leads early, keep your own Drive high, and play the matchup's fundamentals well enough that their extra information doesn't matter. The upsets in the data show the route: make each press count, punish every whiff and blocked mistake, and jump when they stop anti-airing.

---

## Part 2: How Street Fighter plays

### A game of turns, space and information
Street Fighter 6 is two players on a line, taking turns. Each move has startup (frames before it can hit), active frames and recovery (frames before you can act again), and the frame advantage after a hit or block decides whose turn it is next. A player who is plus acts first. A player who is minus should usually wait.

Almost every exchange comes down to three questions:
- Whose turn is it?
- How far apart are the players?
- What does each player know about the other's habits?

The rest of the game is learning to answer those three quickly and to make the opponent answer them wrong.

### Neutral: the fight for the first hit
Neutral is the space between turns, usually at the range just outside where the best pokes hit. Each player walks forward and back, sticks out buttons, and waits for the other to commit.
- **The basic triangle:**
  - Walking forward beats a player waiting to whiff punish.
  - A poke beats a player walking forward.
  - A whiff punish beats a player who pokes at the wrong range.
- **Jumping** is the gamble on top of the triangle. It beats a poke, but an anti-air beats it outright.
- **Raw Drive Rush** is the cheap way to skip the triangle: one bar, and a clean or counter hit if it gets checked.

The data says this is where sets are decided. The loser takes more counter-hit damage at mid range in two sets out of three (66% of 2,282). The winner lands more counter hits (72% of sets) and converts more whiff punishes (61%). A counter hit on a pressed button is the most common way a round turns: it doesn't just do damage, it hands the other player the next turn too.

The round start is the first neutral of every round. The first hit there is only a small edge (its owner wins about 60% of those rounds); the opening exchange decides more when its combo and oki leave the opponent in the corner (74% of those rounds won, against 52% when not; obs-0077). A good opener is one that ends near the opponent's wall, and an opener that worked once should be stopped the next time it comes.

Neutral rewards patience and spacing more than speed. Press at the range where your button wins and theirs doesn't, and stop just outside the range where theirs wins. Don't push the same button at the same distance twice in a row. When the opponent starts jumping, the anti-air has to come out every time. In upsets, the favourite's anti-air collapsing (44% to 29% of free jump-ins) is one of the clearest signs of who loses.

### The turn: offense and defense
After a hit, a knockdown, or a blocked move that leaves the attacker plus, the game becomes offense against defense.

**The attacker** has four things to choose from:
- **Strike:** a low, an overhead, or a frame trap that catches a button.
- **Throw:** beats blocking.
- **Wait (a shimmy):** step back to bait a throw tech or a button, then punish it.
- **Move:** reposition, or keep the turn going with a Drive Rush.

**The defender** has their own set:
- block;
- tech the throw;
- jump out;
- press a fast button;
- use an invincible reversal;
- spend Drive on a Drive Parry or a Drive Reversal.

Every option on both sides loses to something. Neither player can react to the other in time up close, so offense and okizeme are reads, like a hand of poker: each side picks the option that beats what the other has been doing.

**Defense is about the cost of being wrong.** Blocking loses only to throws and mixups. Teching a throw that turns out to be a shimmy can cost a third of your life. Pressing on a reversal frame against a frame trap can cost half of it. So the right defensive choice is the one whose worst case you can afford, given health, Drive, super, screen position and the score.
- Taking a throw midscreen is often correct.
- Holding block isn't what separates winners (they hold about as often as losers); choosing the right moment not to hold block is.

**Offense is about structure.**
- Start with the option that covers the most and risks the least, usually a throw or a safe string.
- Watch how the opponent answers it.
- Only then call that answer out: shimmy the teching player, frame-trap the masher, throw the blocker.

Throws stay part of a winner's offense at every level (winners land more throws in about two sets in three), because a player who never throws lets the defender block forever. The share of openings that are throws rises with MR, and so does respecting minus: higher players wait for their turn after a blocked attack instead of pressing into the defender's faster buttons (obs-0079).

### Punishing and conversion: making each turn count
Both players get roughly the same number of chances. Every player measured takes 45-50% of a set's decision presses. What separates winners is what each press earns: 689 damage per decision press for the winner against 497 for the loser, and the winner is higher in 85% of 2,287 sets. That's the strongest single measure of who wins, in every MR band.

The damage comes from:
- **Punishing everything that's unsafe.** A blocked DP, a heavy special, or a whiffed button gets the best punish the character has, not just a jab. Winners land about 40% more punish counters (1.44 vs 1.03 a round) and punish 81% of block punish windows against 71%.
- **Confirming before spending.** A hit-confirmed Drive Rush cancel turns a light hit into a full combo and a corner carry. An unconfirmed one turns a blocked button into a lost turn and three bars gone. Winners use nearly twice the combo Drive Rush cancels; pressure cancels on block don't separate winners from losers at all. The confirm itself is a skill that keeps growing at the top: a counter-hit light becomes a combo 47% of the time for notables, against about 36% for 1601-1799 and 1800+ non-notables (obs-0080).
- **Ending combos where the next turn is best:** a knockdown with good okizeme, or the corner. The winner corners the loser for 21.6% of live time against 13.7%. Mid-round, being cornered costs about as much win chance as 7.4% of health (obs-0085), because a cornered player's every option gets worse. So a route that carries to the corner can be worth more than one that does a little more damage.
- **Closing rounds.** When a combo would kill, it has to kill. Lethal chances are converted about 87% of the time from 1800 MR up, and most of the drops are unconfirmed counter hits.

### Resources: the Drive economy
SF6 puts a shared budget on top of the turns.
- **The Drive gauge** has six bars, regenerating. It funds Drive Rush, Drive Parry, Drive Impact, Drive Reversal and OD specials, and blocking and getting hit drain it.
- **Running out (burnout)** takes away every Drive tool, adds chip damage, and lets a blocked Drive Impact in the corner stun. A Drive Impact on a burnt-out opponent lands more often (58.1% against 52.7%) and nets nearly twice as much (1,275 against 691) as other Drive Impacts outside combos (obs-0086).
- **The super gauge** (three bars) ends rounds, punishes moves that would otherwise be safe, and goes through fireballs.

The economy isn't won by saving. Set winners spend more: Drive spending is the widest gap of any spectrum (winner higher in 81% of 2,049 sets). But they spend it on hits (its Cash-in qualifier): combo cancels, corner carries, supers that finish the round. Player-sets labelled Converter (spends, and it lands) won 86% of the time, against 8% for Hoarder (saves, and what little was spent didn't land). The player who loses the economy is the one whose Drive goes into blocked pressure, unconfirmed cancels and parries that bought nothing. Burnouts only lean slightly to the loser. What the Drive bought matters more than how much was left. In round win chance, health outweighs every resource: a full six-bar Drive lead is worth about as much as 6% of health, and a burnout costs about 2% more on top of the empty gauge (obs-0085). Resources matter for what they let a player do next, not as a score of their own.

### Reads, reactions and conditioning
Reactions are slower than the game. Seeing something takes about 12-15 frames, and most up-close options are faster. So:
- Okizeme and pressure are reads.
- Neutral is a mix of reads and spacing.
- Real reactions happen mostly when a player is uncommitted (walking, blocking, shimmying back) and watching for one specific thing: a jump, a Drive Rush, a Drive Impact, a whiffed throw tech.

A player juggling several threats reacts slower than one who has narrowed down what to look for. That is why stacking options works on offense.

Because so much is a read, every repeated action teaches the opponent something. A player who reverses on wake-up twice teaches the opponent to block and bait. A player who techs every throw teaches them to shimmy.
- **Good players condition on purpose.** They show one option early so a different one works later, and they cash the conditioned response in when it pays the most: when the hit kills, or takes the opponent's last Drive bar.
- **Weaker players condition by accident**, and the opponent cashes it in for them.
- **Some spots exist mainly because one player understands them better than the other.** A move that's technically minus, but spaced so the defender isn't sure what reaches, wins exchanges it shouldn't on paper. The defender hesitates instead of taking the turn.

### Across a set: adaptation
Characters and frame data give everyone the same options. The player decides how often to use each one, and changes it as the set goes.
- Sets are first to two or three games because the first game is information: what does this player do on wake-up, after a blocked string, when they're cornered, when they're losing?
- Winners show a specific change after a lost game.
- In the data, an opponent's round opener that already worked lands again less often against the winner (34.3% vs 40.0%, 477 sets, a hint; obs-0077).
- Adapting is a property of the set, not a fixed trait: the same player adapts in one set and doesn't in the next. That's why the Adaptability score was dropped (17 Dec); the reviewer judges it from the games (Elastic vs Inelastic).

### What wins, in order
1. **Make each press count.** Press at ranges where your button wins, confirm before spending, and convert every hit into damage, corner and a good next turn.
2. **Punish everything.** Blocked unsafe moves, whiffs, and jumps that should be anti-aired. In upsets, it's the favourite who stops doing this.
3. **Don't get counter-hit at mid range.** It's the most expensive habit in the data, and the clearest difference between a notable player's won and lost sets.
4. **Own the corner.** Take ground with hits and throws, and get out of the corner before it costs a round.
5. **Spend Drive on hits.** Keep enough back to defend and escape, and burn the opponent out, not yourself. When the opponent is burnt out or cornered with a bar of Drive or less, a Drive Impact is nearly free: winners take that chance almost twice as often when the opponent is burnt out (obs-0086).
6. **Defend by cost.** Block by default, take the cheap losses, and pick reversals and techs by what the opponent has shown, not by fear.
7. **Learn the opponent faster than they learn you.** Gather information early, change before they adjust, and harvest what you've taught them when it ends the round.

How much a player presses, pokes, jumps, parries or blocks barely separates winners from losers once their character is accounted for. Some of it changes as players climb (fewer jumps, more throws, more waiting when minus), but within a set it's what those choices earn that decides. What does separate them is what those choices earn. Consistency beats flash over a set: remove the gambles that don't pay, play your character's win condition, and make your losses cheap. The player who does that while learning faster across the set is the one who keeps winning.
