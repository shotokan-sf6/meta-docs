# SF6 Meta Agent Description

## Part 1: Profile of a consistent winner

This is the player I'd expect to win most of their sets over time, against many opponents and characters. It isn't the most exciting player in any one game. It's the player whose bad nights still look like wins.

**Three labels (since 3-4 Dec 2026):**
- **Set style:** how someone played one set (Aggressive, Balanced, Defensive or Fundamentalist). It moves from set to set. Since 8 Dec 2026 (v2) it is built from choices only: aggression (pressing on defense, Drive Rush pressure, jumps against the character) and fundamentals (few whiffs per press, anti-air rate); it no longer uses counter hits, which mostly recorded who won (obs-0065).
- **Player archetype:** pooled over 10+ sets on one character, measured against that character's average and the player's MR band (v2, 8 Dec 2026). The archetypes are Rushdown and Observer (two ends of one axis), Counter-puncher and Wall (two ends of another), Maniac, Footsies Enjoyer, Space controller, Zoner, Grappler (command-grab characters) or Throw-heavy, and Balanced. A player between two shows as "A / B".
- **Style labels (4 Dec):** names for pairs of spectra when both lean clearly (e.g. Herder, Converter, Gun-shy); see the table below.

**Expected player archetype:** no single one. With v2, archetypes with 4+ players win 60-72% of their sets: Observer and Space controller 72%, Counter-puncher 70%, Balanced 65%, Wall 63%, Throw-heavy 62%, Maniac 60%. Zoner (84%) and Footsies Enjoyer (73%) have two players each. The consistent winner is **not a Maniac**: taking more risk than players at the same MR has the lowest record.
- Only 52 players have 10+ sets on one character, and they are mostly the stronger ones, so these records are hints. Space controller and Counter-puncher still lean on measures that come with winning (holding the screen, counter hits).

**Expected set style in most sets:** **Fundamentalist** (few whiffs, anti-airs, middling aggression). In ranked it wins 69% of its player-sets (222 of 322), against 52% for Aggressive (358 of 687), 47% for Balanced (345 of 739) and 42% for Defensive (255 of 612). At 2000+ every style wins more and **Defensive** wins 56%: waiting pays at the top, not below 2000 (23-37%).

### Spectra (1-5)
Since 3 Dec 2026, every spectrum except Composure, Adaptability and Variety is scored against the player's character (a Cammy's jumps against other Cammys'). Those three describe one set, so they don't go into a player's profile. Figures are winner vs loser of the same set (711 complete sets, winner higher in X% of sets with a difference). Leaving .shog's sets out changes them by a point or two.

| Spectrum | Expected score | Why |
|---|---|---|
| Temperament (defense): Impulsive ↔ Mindful | **3-4** | Blocks first after blockstrings and on wake-up, and acts on a delay (about a 6-frame throw tech, or ~12f against staggers) instead of pressing on reversal timing. Still challenges with a fast button often enough that frame traps are a real risk for the attacker. (Data: no difference, 2.94 vs 2.97, 48%. What separates on wake-up is the result, not how often they block.) |
| Temperament (offense): Impulsive ↔ Mindful | **3-4** | Uses plus frames on purpose: frame traps when the defender mashes, staggers when they delay, a throw when they just block. Rarely presses again into a minus situation. (Data: 3.15 vs 3.03, 53%.) |
| Adaptability: Inelastic ↔ Elastic *(set only)* | **5 in the sets they win** | Anything that got counter-hit or punished in game 1 shows up less in game 2, and gets re-tested later rather than dropped forever. (Data: winners 3.39 vs 2.92, 63%. It describes the set: only 6% of its spread is between players.) |
| Risk tolerance: Low ↔ High | **3** | Wake-up reversals mainly when they kill or swing the round, and Drive Impact as a punish or a read rather than a habit. Takes the throw midscreen, and gambles when losing and the gamble wins the round. (Data: 3.22 vs 2.96, 59%. The extra risk is mostly Drive spent on hits; see Resource use.) |
| Initiative: Reactive ↔ Proactive | **3** | Lets the opponent make the first mistake at the edge of their range, then punishes it; doesn't need to start every exchange. (Redefined 4 Dec as the share of neutral exchanges they start; forward walking moved to Direction. Data: 2.76 vs 2.93, winner higher in only 47%. Who starts exchanges doesn't decide sets; what each press earns does.) |
| Composure: Steady ↔ Tilts *(set only)* | **1** | Plays the same after a 3,000 combo or a lost round. (Data reads the wrong way: winners 3.13 vs 2.87, likely because they have more to do after landing a big combo. A measure to fix.) |
| Variety: Scripted ↔ Mixed *(set only)* | **3-4** | Has a default for each common situation (a "checkpoint") and mixes it when the opponent shows they've learned it. (Redefined 3 Dec as spread within a kind of choice: which button after blocking, which non-risky wake-up option. Data: 3.10 vs 2.96, 54%. Only 7% of its spread is between players, so it's read per set.) |
| Resource use: Conservative ↔ Spendthrift | **4** | Spends Drive where it pays (a hit-confirmed Drive Rush cancel, a corner carry, a burnout that ends the round) and keeps enough back to defend. Rarely ends a round with a full super gauge. (Data: 3.81 vs 2.60, 81%, the widest gap of any spectrum.) |
| Cash-in: Speculative ↔ Cashes in | **4** | The Drive and super they spend goes into combos that landed, not into rushes and cancels that get blocked. (Data: 3.75 vs 2.62, 77%.) |
| Space: Gives ground ↔ Takes ground | **4** | Spends more of the round cornering than cornered. (Data: 4.07 vs 2.52, 77%. Winners corner the opponent for 22% of live time against 13%.) |
| Neutral: Grounded ↔ Airborne | **3** | Jumps about as much as their character usually does. (New 3 Dec. Data: no difference, 3.06 vs 3.02, 52%. How often a player jumps doesn't decide sets; whether the jumps get anti-aired does, see Upsets.) |
| Offense mix: Strikes ↔ Throws | **3-4** | A throw is part of the default offense once the opponent respects strikes. (New 3 Dec. Data: 3.43 vs 3.24, 55%, over 283 sets with enough openings. Raw throws separate more: 2.06 vs 1.52 a game, 65%.) |
| Defense method: Blocks ↔ Parries | **3** | Blocks by default. Parries and Drive Reversals are tools, not the defense. (New 3 Dec. Data: 2.84 vs 2.97, winner higher in only 47%: losers lean a little more on parry and Drive Reversal; see Drive Reversals below.) |
| Button economy: Patient ↔ Busy | **3** | Presses about as much as anyone. What matters is what each press earns. (New 3 Dec, Theory #4. Data: 3.12 vs 2.97, 58%. Decision presses per round are almost even, 12.7 vs 12.4, while damage per press is 726 vs 508.) |
| Press value: Low ↔ High | **4-5** | Each decision press earns damage: whiff punishes, counter hits and conversions, not buttons into blocks. (New 4 Dec: damage per decision press. Data: 3.98 vs 2.44, 88%, but it is close to the result itself, so read it as where the winning shows, not why.) |
| Footwork rhythm: Stutter-stepper ↔ Glider | **any** | Moves however suits the character and the player. (New 4 Dec, from neutral movement in the captures. Data: 2.66 vs 2.72, 49%.) |
| Direction: Advancer ↔ Retreater | **any, as long as it wins the corner** | Walking forward pays only when the threat behind it pushes the opponent back. (New 4 Dec. Data: 2.83 vs 2.88, 49%. Paired with Space, the Herder who advances and takes ground wins 69% of sets and the advancer who still gets cornered 10%; obs-0057.) |
| Neutral posture: Crouched ↔ Upright | **any** | (New 4 Dec. Data: 3.23 vs 3.05, 53%. Rarely crouching is a tell for lows, not a weakness by itself.) |
| Gap-closing: Walks in ↔ Dashes / rushes in | **any** | (New 4 Dec: forward dashes and raw Drive Rushes. Data: 2.97 vs 2.89, 51%.) |
| Escape: Holds ground ↔ Back-dasher | **any** | (New 4 Dec: back dashes. Data: 3.17 vs 3.12, 51%. Movement style describes a player; it doesn't separate winners from losers, obs-0057.) |

**Style labels (since 4 Dec 2026)** name pairs of spectra when both lean clearly. The consistent winner's likely labels are **Converter** (spends a lot and it lands: 87% of sets won without .shog's), **Bully** or **Observer-sniper** (presses that pay, busy or patient: 92% and 66%) and **Herder** or **Controller** (takes the corner walking forward or back: 69% and 77%). Labels that use Press value, Cash-in or Space carry part of the result. The movement labels on their own (Slippery, Fencer, Bailer, Planted, Rusher, Footsie player...) win 44-57%. Small edges: Stagger player 64% and Shimmy player 59% against Throw-looper 53%; Reversal gambler 59% against Gun-shy 44% (obs-0057).

### What their games look like
Per game, winner vs loser over 711 sets unless marked; "%" is the share of sets where the winner was higher.
- **Damage taken** comes mostly from honest 50/50s and lost neutral exchanges, not from pressing in pressure, jumping into anti-airs or blocked reversals. The loser takes more mid-range counter-hit damage in 68% of sets (obs-0056).
- **Damage dealt** comes from whiff punishes, punish counters on unsafe moves, and conversions from checkpoints (Drive Rush jab, plus-on-block strings, knockdowns).
  - Punish counters: 0.83 vs 0.45 a game, 69%.
  - Counter hits: 5.53 vs 4.23, 74%.
  - Whiff punishes: 54% of chances converted against 39%, 65% (counted with whiffed throws, before obs-0070).
  - Close block punishes: 74% against 68% (recounted 10 Dec after the analyzer fix in obs-0068; it was 56% against 48% when punishes on a DP's landing weren't counted). Winners punish more often, but the bigger gap is the size of the punish.
- **Anti-airs:** close to every jump in their reach, and opponents learn to stop jumping by game 2.
  - Across sets it separates less than expected: 1.18 vs 0.95 a game (60%); 41% vs 36% of free jump-ins (54%). It depends on how much the matchup jumps.
  - In a matchup built on jumps it can decide the set: Cheez's Juri landed 33 Tensenrin anti-airs to the opponents' 9 over ten sets.
  - In upsets, the favourite's anti-air collapses from 44% to 29% (obs-0055).
  - Where it shows most is the jump that comes right out of their own pressure (anti-aired 45.9% vs 38.7%, winner higher in 57% of 384 sets) and, for notables, oki and wake-up jumps (39.1% vs 23.4% for their opponents; obs-0078).
- **Drive:** spent on hits and kept out of gapped blockstrings.
  - Combo Drive Rush cancels: 1.69 vs 0.91 a game, 74% (1,479 sets, 9 Dec).
  - Raw Drive Rush: 3.83 vs 3.16, 60%.
  - Pressure cancels on block: even, 0.98 vs 0.97.
  - 2MK~Drive Rush (characters with a cancellable 2MK): it pays when about half the cancels become combos (from 1 in 8 for Cammy on damage alone to about 60% for Juri, whose Drive buys more elsewhere). Chun-Li's break-even is higher still (64%: its Drive buys a lot from confirmed hits). Player-sets above their character's break-even win 65% of sets, below it 44% (obs-0058, updated in obs-0059 with 3,273 cancels).
  - Burnouts lean to the loser: 0.55 vs 0.63 a game, and the winner burns out more in only 44% of sets (1,479 sets, 9 Dec; it was 47% on 3 Dec). The gap grew with high-MR sets, where winners burn out much less. A burnout spent on a combo that kills isn't counted (obs-0047, obs-0060, obs-0061).
  - Drive Reversals: 0.21 vs 0.26 a game, though most sets have none. The difference is all on wake-up (losers 0.051 a round vs 0.030; the winner is higher in only 117 of 315 sets). In blockstun it's even (0.059 vs 0.057), and aimed at a pressure Drive Rush cancel or a blocked special it hits 93-94% of the time; against lights and mediums about half get blocked (obs-0062).
- **Lethals:** they finish the round when they can. Lethal chances (a combo where a route their character has landed would kill) convert 87% of the time from 1800 MR up, against 79-80% below. The drops are mostly unconfirmed counter hits, and nearly half needed no meter (obs-0048). Within a set, conversion barely separates winner and loser: 89% vs 87%.
- **Below 1800, punishing and anti-air swing a player's sets:** three training-group players on different characters (Akuma about 1,700 MR, Blanka and Juri in Diamond, 113 sets) punished 49-58% of close block punish windows in the sets that went their way against 31-36% in the others, anti-aired 35-54% against 22-37%, and nearly doubled their combo Drive Rush cancels. Raw Drive Rush didn't move. Small sample, but the same split on all three (obs-0064).
- **Throws:** part of the default offense. Winners throw 2.11 times a game to the loser's 1.51 (67%; 1,479 sets, 9 Dec). Throws matter most below 1400 MR and from 1700 up, not at 1400-1699 (obs-0056).
  - When a throw-led player stops throwing, their offense shrinks to whatever the opponent is ready for. AZ_Young02 vs PepsiHeart: 15 throws in games 1-4 went 3-1, none in games 5-7 went 0-3, and 5 in games 8-9 went 2-0.
  - Within a character it can be the gap between levels. Broski's A.K.I. (about 2,000 MR) threw 1.6 times a round and looped the throw after knockdowns 80 times in 20 sets. Zastorial's (about 1,530 MR) threw 0.7 times and looped it 13 times in 15 (obs-0026).
- **Defense:** they hold block only a little more than losers: 22% vs 21% after a blocked string, 22% vs 19% on wake-up. But they take less of their damage on wake-up (11% of damage taken vs 12%). The difference is the wake-up option they pick, not how often they block.
  - Invincible reversals (OD DPs and invincible supers) don't separate winners from losers: about 5.7% of wake-ups for both. Notables use them on about 5% of wake-ups (median 4.8%, none above 11%), a little more when the attacker has committed (a meaty started, a Drive Rush spent, cornered), and after a baited one they reverse again on 22% of the next wake-ups, against 5-6% after one that landed (obs-0062).
- **Matchup rules:** some characters change what defense costs. Arjun's blocked pressure leaves white (recoverable) health that his next hit cashes in: 24-36% of his damage came that way in every reviewed Arjun set. Damage in the data counts that white health (since 23 Nov 2026).
- **Space:** the set winner takes more ground in 76% of sets. 27 of the 29 notable players with enough sets corner more than they're cornered (obs-0041, obs-0061, obs-0064); the exceptions are 3Dolla's command-grab Alex, cornered more even in wins (obs-0053), and Dogura's Akuma, even on the corner against evenly matched Japanese ranked opponents. In upsets the corner matters less: the underdog out-corners the favourite in only 55% (obs-0055).
- **Adaptation:** when they lose a game, the next game shows a specific change (e.g. "stopped teching, started back-jumping in the corner"), tagged *New* or *Improved*.
- **Comebacks:** they come back from 0-1 often, because they treat the first game as information.

### What the data says so far
From 711 complete reviewed sets (winner vs loser of the same set, unweighted, as of 3 Dec 2026, after the spectra v2 recalibration). Earlier counts: 709 earlier on 3 Dec, 588 on 2 Dec, 400 on 29 Nov, 341 on 28 Nov, 215 on 26 Nov, and earlier versions were MR-weighted at 122 sets. 559 of the 711 sets don't include .shog, and the figures without them move by a point or two at most.
- **Set styles** (v2, ranked, 2,368 decided player-sets, 8 Dec 2026): Fundamentalist 69%, Aggressive 52%, Balanced 47%, Defensive 42%. Generated reads alone: 44-66%. Before v2, Fundamentalist (counter hits) won 73% and Defensive 25%, because the style recorded the result (obs-0065).
- **Player archetypes** (v2, 52 players with 10+ sets on one character): Zoner 84% (2 players), Footsies Enjoyer 73% (2), Observer 72%, Space controller 72%, Counter-puncher 70%, Rushdown 68%, Balanced 65%, Wall 63%, Throw-heavy 62%, Maniac 60%. Players with that many sets are mostly the stronger ones.
- **Clearest differences:**

  | Measure | Winner higher in |
  |---|---|
  | Damage per decision press (726 vs 508) | 84% |
  | Resource use | 81% |
  | Cash-in, Space | 77% |
  | Cornering share of live time | 75% |
  | Counter hits | 74% |
  | Combo Drive Rush cancels | 73% |
  | Punish counters | 69% |
  | Throws, whiff punish rate | 65% |
  | Adaptability | 63% |
  | Anti-airs, raw Drive Rush | 60% |

  Winners also take less damage on wake-up and use fewer wake-up Drive Reversals (in blockstun it's even; obs-0062).
- **No difference:**
  - Pressure Drive Rush cancels.
  - Throw techs.
  - Holding block after a string or on wake-up.
  - Temperament (defense).
  - Neutral (jumps against the character), Variety and Initiative.
  - Lethal conversion within a set.
  - Decision presses per round (12.7 vs 12.4).

  Perfect parries lean slightly to winners (53%), though notable players parry clearly more than their opponents (0.29 vs 0.18 a round, obs-0041). Defense method (blocks vs parries) and Initiative lean slightly to the loser.
- **Set winner by MR band** (without .shog's sets, 556 sets): these predict the winner in every band (obs-0056):
  - Damage per press: 84%, 735 vs 510.
  - Cornering: 74%, 22% vs 13% of live time.
  - Counter hits: 72%, 2.19 vs 1.65 a round.
  - Combo Drive Rush cancels: 71%, 0.60 vs 0.34.
  - Less mid-range counter-hit damage taken: the loser took more in 68%, 2,284 vs 1,640.

  Throws matter below 1400 and from 1700 up but not at 1400-1699. Anti-air (55%), lethal conversion (47%), burnouts, pressure Drive Rush cancels and defensive choices barely separate winners from losers.
- **Upsets** (the lower-MR player wins; without .shog's sets: 58 of 258 sets with a 50+ MR gap, 28 of 155 at 100+; obs-0055):
  - **The underdog** does more damage per press (607 vs 474 in its losses), punishes more (close 59% vs 48%, whiff 42% vs 33%) and lands more counter hits (2.10 vs 1.55 a round).
  - **The favourite's** anti-air drops from 44% to 29%, and its punishing collapses: close punishes 59% to 43%, and 63% to 29% at a 100 MR gap.
  - **Jumps are the neutral skip that matters.** Underdog jump-ins get anti-aired 19% of the time against 32%, and do 662 vs 382 damage a round.
  - **Same-set comparison:** in the upset sets, the underdog beat the favourite on damage per press and whiff punishes in 74%, and on anti-air in 61%, but on cornering in only 55%.
  - Skip specials and Drive Impact add a little; pressure Drive Rush cancels add nothing. Lethal conversion, burnouts and defensive choices don't change.
- **Decision presses** (where players press, with what, and what happens; `tools/full_review_decision_presses.py`): about a third of decision presses land, and about one in six gets the presser hit, for every player measured so far. Players differ in where they press, not in how well. Among three Cammy players (.shog ~1700, Coosco ~1880, RobTV ~1940):
  - 2MP as a mid-range check got .shog hit 28% of the time.
  - Pressing on the first free frame after blocking: 17% for .shog against 8% for RobTV.
  - Oki throws landed 90% for RobTV and Coosco, who throw on 11-19% of oki presses to .shog's 6%.
- **Economy of buttons:** every player measured takes 45-50% of a set's decision presses, so the share alone doesn't predict much. What separates them:
  - Damage per decision press against the opponent's: .shog 650 vs 494; Cheez 695 vs 490; jueks 601 vs 392; across all 1,355 complete sets (8 Dec), 754 vs 509 for the winner, higher in 86%. The Button economy spectrum says the same: busy or patient barely matters (58%).
  - Who wins the Drive war: Heretic had 0 burnouts, the opponents 0.21 a round.
- **Predictions:** blind pre-set predictions picked the winner in 68% of 1,310 graded blind sets: Low confidence 57% (366 of 643), Medium 72% (280 of 390), High 90% (235 of 262). Picking the higher-MR player was right in 68% of the 1,156 sets where both MRs are known, so overall the predictions no longer beat MR alone (they did at 69% vs 67% on 539 sets); the High-confidence calls still do (obs-0064, obs-0066). Many recent sets are strangers on Buckler with only MR to go on, and Low-confidence calls are not much better than a coin flip. So the predictions help most with the deciding factors (obs-0042, obs-0044).
- **Fireball Drive Rush:** across the fireball characters, a fireball into Drive Rush netted +156 damage per use for 1.3 Drive bars, against +224 for a raw Drive Rush at about 1 bar. Rounds where a player's fireball rushes netted positive were won 60.5% of the time (obs-0027). What decides it is the button after the first blocked one: a low or a throw, not a second mid strike.
- **Measure to fix:** Composure reads the wrong way: winners score as tilting more, 3.13 vs 2.87.
- **Notable players** (254 flagged since 2026-12-10: everyone in Buckler's Master top 500 or a character's top 20, plus the hand-flagged players; median MR about 2040 vs 1920 for their opponents in paired sets; obs-0041, obs-0043, obs-0044, obs-0054, obs-0060, obs-0061, obs-0064, obs-0066, obs-0067, recounted 2026-12-10 with the wider definition: sets between two notables now drop out of the comparison, so sample sizes shrank a little; recounted again the same day with JBJB's Rashid, Hamad's E. Honda and Lazyboredom's Marisa added). Of the thirty-two with five or more sets against non-notable opponents:
  - Thirty-one land more counter hits (Shuto is the exception, winning on damage per press) and thirty-one do more damage per press (Broski is the exception).
  - Thirty corner more than they're cornered (3Dolla and Dogura are the exceptions) and spend more super.
  - Twenty-four throw more (Hamad's E. Honda throws about half as often as the opponents: 0.37 a round vs 0.80), twenty-six use more combo Drive Rush cancels (KT_DakCorgi's C. Viper wins with almost none: 0.04 a round vs 0.35) and twenty-three perfect parry more.
  - Twenty-two anti-air more (JBJB's Rashid by the widest margin: 0.93 a round vs 0.22 over 21 sets); PhenomTheMoose has the clearest edge of the large samples (0.46 a round vs 0.23 over 68 sets). Only six burn out more than their opponents.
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
- **Whiff punishes without throws (obs-0070, 12 Dec 2026):** whiffed throws now count apart from whiff punishes. On buttons alone the rates are about a third lower (≤1600 19%, 1601-1799 27%, 1800+ 26%, notables 33%); whiff-punish numbers elsewhere on this page are from before the split and include throws. Punishing a whiffed throw tech (a shimmy punish) is its own stat: 0.05 a round at ≤1600, 0.08 at 1601-1799, 0.07 at 1800+ and 0.08 for notables (corrected 15 Dec 2026: a player being thrown had been read as a whiffed tech, which had doubled these and made the ≤1600 to 1601-1799 jump look real; obs-0076), and the winner does it more in 66% of top-level sets.
- **Reversal economy (obs-0076, 15 Dec 2026):** scoring each wake-up where the defender could reversal from the attacker's side (punish or damage taken, plus the defender's spent bars and burnout at measured values), the winner scores higher in 69% of 2,166 sets and notables out-do their opponents 33 of 38. Winners don't cover more wake-ups; they press meaty and the reversals they face land less often (59.5% vs 69.7%).
- **Round starts (obs-0077, 16 Dec 2026):** the round start is the first 5 timer seconds; the opening exchange is every hit within 6 s of the round's first hit (the combo and its oki). Landing first is a small edge: the opening hitter wins 59.6% of rounds, and the winner lands first more often in 59% of 1,857 sets. What the opening is worth separates more: net damage of the opening exchange is +414 a round for the winner, higher in 67% of 2,247 sets, and 32 of 38 notables out-do their opponents. Most of that is the corner: an opening hit that leaves the victim cornered wins the round 74.0% of the time, against 52.2% when it doesn't, and winners carry 39.1% of their opening hits to the corner against 28.1% (62% of 1,495 sets). Winners also stop an opener that already worked on them more often: it lands again 34.6% of the time against 40.2% (469 sets, a hint).
- **Jump-ins by context (obs-0078, 16 Dec 2026):** each jump now says what came right before it (out of the defender's pressure, in the jumper's own pressure, around a knockdown, after a throw or tech, or neutral; about half are neutral). Winners anti-air the jumps that come right out of their own pressure more often (45.9% vs 38.7%, 57% of 384 sets). Notables stop 39.1% of oki and wake-up jumps against 23.4% for their opponents (27 of 37), though that barely decides sets yet (52% of 208). How often a player jumps from each context doesn't separate winners.
- **Round openers:** in ranked, .shog's opponents land the first hit in 61% of rounds (49% across all of .shog's sets). The first hit alone isn't decisive; the expensive openers are counter hits on a mid-range button, and the opening exchange is worth most when it ends with the opponent in the corner (obs-0077).

The live numbers are on SHOTOKAN Web's What winning players do page; this section is updated as the data grows (`work/meta-2026-12-03/recount.py`).

### Their weaknesses (none are huge)
- Can be slow to start, giving away the first round while they collect information.
- A very fast-paced opponent with a strong, unusual gimmick can steal a game before the adjustment comes.
- Mindful defense can be farmed by an opponent who throws more than average, until they adjust (and they do).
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

The data says this is where sets are decided. The loser takes more counter-hit damage at mid range in two sets out of three. The winner lands more counter hits (74% of sets) and more whiff punishes (65%). A counter hit on a pressed button is the most common way a round turns: it doesn't just do damage, it hands the other player the next turn too.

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

Throws stay part of a winner's offense at every level (winners throw more in about two sets in three), because a player who never throws lets the defender block forever.

### Punishing and conversion: making each turn count
Both players get roughly the same number of chances. Every player measured takes 45-50% of a set's decision presses. What separates winners is what each press earns: 726 damage per decision press for the winner against 508 for the loser, and the winner is higher in 84% of sets. That's the strongest single measure of who wins, in every MR band.

The damage comes from:
- **Punishing everything that's unsafe.** A blocked DP, a heavy special, or a whiffed button gets the best punish the character has, not just a jab. Winners land almost twice the punish counters.
- **Confirming before spending.** A hit-confirmed Drive Rush cancel turns a light hit into a full combo and a corner carry. An unconfirmed one turns a blocked button into a lost turn and three bars gone. Winners use nearly twice the combo Drive Rush cancels; pressure cancels on block don't separate winners from losers at all.
- **Ending combos where the next turn is best:** a knockdown with good okizeme, or the corner. The winner corners the loser for 22% of live time against 13%, and that time is worth more than the damage, because a cornered player's every option gets worse.
- **Closing rounds.** When a combo would kill, it has to kill. Lethal chances are converted about 87% of the time from 1800 MR up, and most of the drops are unconfirmed counter hits.

### Resources: the Drive economy
SF6 puts a shared budget on top of the turns.
- **The Drive gauge** has six bars, regenerating. It funds Drive Rush, Drive Parry, Drive Impact, Drive Reversal and OD specials, and blocking and getting hit drain it.
- **Running out (burnout)** takes away every Drive tool, adds chip damage, and lets a blocked Drive Impact in the corner stun.
- **The super gauge** (three bars) ends rounds, punishes moves that would otherwise be safe, and goes through fireballs.

The economy isn't won by saving. Set winners spend more: Resource use is the widest gap of any spectrum (winner higher in 81% of sets). But they spend it on hits (Cash-in, 77%): combo cancels, corner carries, supers that finish the round. The player who loses the economy is the one whose Drive goes into blocked pressure, unconfirmed cancels and parries that bought nothing. Burnouts only lean slightly to the loser. What the Drive bought matters more than how much was left.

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
- In the data, the opponent's best weapon in the first half of a set works less in the second half for the winner (Adaptability, winner higher in 63% of sets).
- That's a property of the set, not a fixed trait. The same player adapts in one set and doesn't in the next.

### What wins, in order
1. **Make each press count.** Press at ranges where your button wins, confirm before spending, and convert every hit into damage, corner and a good next turn.
2. **Punish everything.** Blocked unsafe moves, whiffs, and jumps that should be anti-aired. In upsets, it's the favourite who stops doing this.
3. **Don't get counter-hit at mid range.** It's the most expensive habit in the data, and the clearest difference between a notable player's won and lost sets.
4. **Own the corner.** Take ground with hits and throws, and get out of the corner before it costs a round.
5. **Spend Drive on hits.** Keep enough back to defend and escape, and burn the opponent out, not yourself.
6. **Defend by cost.** Block by default, take the cheap losses, and pick reversals and techs by what the opponent has shown, not by fear.
7. **Learn the opponent faster than they learn you.** Gather information early, change before they adjust, and harvest what you've taught them when it ends the round.

How much a player presses, jumps, parries or blocks barely separates winners from losers once their character is accounted for. What does separate them is what those choices earn. Consistency beats flash over a set: remove the gambles that don't pay, play your character's win condition, and make your losses cheap. The player who does that while learning faster across the set is the one who keeps winning.
