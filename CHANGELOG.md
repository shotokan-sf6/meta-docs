# Changelog

Notable changes to the meta docs, newest first. Every push adds its changes here.

## 2026-12-30 (obs-0093)
- obs-0093: whiff punishes recounted now that every character has a hitbox file. Set winners convert 31% of chances and losers 26% (42% and 36% before); the winner's edge is unchanged at 58% of sets. Players at 1600 or below convert clearly less than everyone above them, and between two of them the winner's edge is close to even (52% of 599). Revises obs-0083, 0089, 0090 and 0091, which have a note.
- sf6-meta-description: every whiff-punish rate, the band line, the upset numbers and the notable count.

## 2026-12-29 (obs-0092)
- obs-0092: round win chance refitted on 33,884 rounds (17,603 before). Burnout costs about 3.9% of health on top of the empty gauge, not 2.1%; life leads, the corner (7.1%) and accuracy are practically unchanged (revises obs-0085, which now has a note).
- sf6-meta-description: the round win chance numbers and the stronger-player line.

## 2026-12-28 (obs-0091: lethal rates corrected)
- obs-0091 and sf6-meta-description: lethal conversion is 59 / 72 / 75 / 80% by band after a fix to the lethal check and rebuilt route files (T-285). The conclusions stand.

## 2026-12-28 (obs-0091)
- obs-0091: recount on 4,840 decided sets. Upsets recounted on 484 (58 before): they look like ordinary wins, and the favourite's anti-air falls from 47% to 36%, not 44% to 29% (revises obs-0055). A steady anti-air rate goes with winning below 1800 too. Corrections: blind predictions match the higher-MR pick and don't beat it (obs-0064), Defensive is the lowest set style at 2000+ too, lethal conversion is 60 / 71 / 76 / 80% by band (obs-0048), Wall pools at 51%, two damage lenses counted differently since 26 December.
- sf6-meta-description: those numbers, the upsets section, the predictions line and the archetype records.

## 2026-12-28 (obs-0066 corrected)
- obs-0066: the neutral Blanka Ball counts for the two lower-ranked players recounted by move id (1.10 and 1.05 a round); the finding holds.
- sf6-meta-description: the same Blanka Ball counts.

## 2026-12-27 (obs-0090)
- obs-0090: two whiff counting fixes. Pokes whiff 24-28% of the time, not 28-32%; net damage per poke and not getting hit still separate winners (revises obs-0073 and obs-0074). Whiff-punish rates: 1800+ 38%, notables 43%. The underdog out-punishes whiffs in 60% of upsets, not 74% (revises obs-0055, 0056, 0069, 0070, 0083 and 0089).
- sf6-meta-description: the whiff and whiff-punish numbers above.

## 2026-12-26 (obs-0089)
- obs-0089: the set winner lands more throws at every MR band, 1400-1699 included (revises obs-0056); for notables a steady anti-air rate goes with winning (a hint in the lower bands). Corrections to obs-0079: the style labels that respect minus no longer win more in the newer sets (very likely the lower-MR sample, not the patch), and Wall pools win 46% of their sets where every other archetype wins 60-70%. Patch watch with about 1,600 post-patch sets.
- sf6-meta-description: archetype records recounted, the Turn-Taker / Judoka line, throws by band, a new anti-air consistency and low-MR bullet.
- obs-0089: says why the throws table counts 659 of the 748 decided sets at 1400-1699 (level sets are left out).

## 2026-12-24 (README thanks)
- README: thanks to Satorha, Schmiddy, DoYouWannaTaste, Cheez and Exous for their feedback and help testing SHOTOKAN.
- README: one more thank-you, for technical support and resources.

## 2026-12-24 (obs-0088)
- obs-0088: set winners spend more super and Drive, but only in the rounds they win; about a third of lost rounds end with three super bars unspent at every band; winners deal more of their damage from oki. Correction: burnouts average about 12 s, not 16-17. Patch watch on whiff punishes.
- sf6-meta-description: spending bullet and a super row in the clearest-differences table.

## 2026-12-22 (obs-0086, obs-0087)
- obs-0086: Drive Impact by context (combo, answer, wake-up, committed move, cold read; reads vs likely reactions). Winners throw about as many but theirs land (read Drive Impacts 59.9% vs 42.7%), and they take more near-free chances on a burnt-out opponent (24.0% vs 13.1%). Players at 1600 MR or below throw two to three times as many, from every context, without it deciding sets.
- obs-0087: oki with real timing (first press active within 12 frames of the wake-up; meaty verdicts). The winner's oki edge holds; meaty share doesn't separate winners, and meaty is the safest timing. Corrections: wake-ups not pressed on, reversal economy rescored, defender-aware safe jumps; patch watch on whiff punishes.
- sf6-meta-description: Drive Impact context and near-free bullets, oki timing, safe jumps by band, 22 Dec corrections, clearest-differences table rows, burnout and "What wins" lines.

## 2026-12-20 (obs-0084, obs-0085)
- obs-0084: the 17 Dec patch didn't change what wins (455 post-patch sets); corrections from the 19-20 Dec fixes (reversal lens split, "block punishes" wording, throw damage in press outcomes, patch-era routes).
- obs-0085: round win chance from the game state; what the corner, Drive, burnout and score are worth in health; stronger players beat their states.
- sf6-meta-description: "block punishes" wording with definition, ranged windows internal, reversal lens split, corner value and win-chance bullets.

## 2026-12-18 (obs-0083)
- obs-0083: corrections from the 18 Dec fixes:
  - whiff-punish chances include every punished 15-frame whiff, with a learned reach for whiffers without a box library; rates rise at every band and the band gap shrinks to a step to notables;
  - whiffs counted rise after the split-move fix;
  - punish windows counted with movement (mid +4.6%, none punished; close unchanged);
  - Sagat / Honda / Terry label fixes and Kimberly spray cans, with no visible pooled shift;
  - rekka stop points as a new measure (hints).
- Meta description: whiff-punish definition and numbers, the obs-0070 band rates recounted, per-notable consistency from the 18 Dec recount (39 notables), mid punish with movement, new corrections bullet.

## 2026-12-17 (obs-0079 to obs-0082)
- obs-0079: the reworked spectra (Composure, Adaptability and Variety dropped; Drive spending and Poke volume added; new Temperament ends; Tick-thrower / Judoka / Turn-Stealer / Turn-Taker and Observant / Passive / Button taker / Volume presser labels; archetype confidence). Visible spectra describe players rather than pick set winners. Respects minus, Throws, Grounded and Reactive rise with MR and mark notables. Archetype records are all 60-70%, and the Fundamentalist set-style edge has narrowed.
- obs-0080: light confirms. Counter-hit lights confirmed separate notables from 1800+ non-notables; the punish-counter confirm is learned by 1601 MR.
- obs-0081: 2MK~Drive Rush per set. The winner's cancels combo more, but the combo rate is about half at every band.
- obs-0082: corrections from the 16-17 Dec fixes:
  - counter hits and punish counters count only on flagged captures;
  - Drive Impact armor no longer counts as getting hit;
  - close and mid punish windows re-measured, with mid rates counting stand-still windows only;
  - arc specials out of the anti-air rates (obs-0078 recounted);
  - sub-3-bar Drive Rush cancels are no longer raw Drive Rushes;
  - the Drive Rush / Impact checked lens;
  - route libraries rebuilt (lethal conversion).
- Meta description: Part 1 rewritten for the new spectra, ends and style labels (old spectrum and label names gone), with new archetype records and confidence, set-style records, and every winner-vs-loser number from the 17 Dec recount (2,292 decided sets). Also new bullets for light confirms, 2MK~Drive Rush and level markers, the notable counts recounted (38 notables), the predictions recount, and Part 2's Drive economy and adaptation paragraphs reworded without the dropped spectra.

## 2026-12-16 (obs-0077, obs-0078)
- obs-0077: round starts (first hit in the first 5 s, opening exchange value, corner carry, stopping a repeated opener); the opening exchange's value and corner carry separate set winners and notables more than landing first does.
- obs-0078: jump-ins split by what came right before them; winners anti-air jumps out of their own pressure better, notables anti-air oki and wake-up jumps far better than their opponents. Meta description: new round-start and jump-context bullets, anti-air sub-bullet, a round-start paragraph in Part 2's neutral section.

## 2026-12-15 (obs-0076)
- obs-0076: reversal economy per wake-up separates set winners and notables; corrections from two throw-counting fixes (whiffed throw techs, teched throws). Meta description: shimmy-punish numbers corrected, new reversal economy bullet.

## 2026-12-14 (obs-0075)
- obs-0075: perfect parries of fireballs flagged from the contact code; notables parry and perfect parry fireballs far more often, but it barely separates set winners. Meta description updated.

## 2026-12-13 (obs-0074)
- obs-0074: neutral presses split into pokes, lights and cancellable normals; revises obs-0073.

## 2026-12-13 (obs-0073)
- obs-0073: pokes (net damage per poke, hit and got-hit shares) separate set winners; pressure-string frame-trap share doesn't (with the medium-reach rule).

## 2026-12-13 (pressing into plus, oki strings)
- New observation obs-0072 from the new after-block and oki-string measurements: getting hit when pressing into plus falls with MR and separates winners, pressing into plus itself doesn't; the oki frame-trap share doesn't decide sets, damage per oki string does. sf6-meta-description: new bullet.

## 2026-12-12 (name scrub)
- Replaced the player's real name with "shog" everywhere in the repo (comments, docs, changelog).

## 2026-12-12 (Blanka-chan doll oki)
- New observation obs-0071: doll setups, now tracked from the projectile log, are most of Blanka's oki and pay about +500 a setup while oki button presses net negative. sf6-meta-description: new Blanka bullet.

## 2026-12-12 (whiff punishes without throws)
- New observation obs-0070: whiff punishes count ground normals only; whiffed throw techs punished (shimmy punishes) as their own stat, a gap from ≤1600 (0.07 a round) to 1601-1799 (0.19). sf6-meta-description: new MR-band bullet; older whiff numbers marked as including throws.

## 2026-12-10 (won vs lost sets by MR band)
- New observation obs-0069: the stats that swing between won and lost sets at every MR band (corner time, combo Drive Rush cancels, damage per press, whiff punishes, own jumps anti-aired, anti-air consistency, net damage per Drive Impact) and the ones that don't.
- sf6-meta-description.md: a line on it under What the data says so far.

## 2026-12-10 (punish windows fixed)
- New observation obs-0068: the analyzer missed punishes that hit on a DP's landing. After recomputing every game, blocked DPs are punished 76% of the time (was 6%), all close windows 71% (was 52%).
- sf6-meta-description.md: close block punishes for set winners vs losers recounted, 74% against 68% (was 56% against 48%).

## 2026-12-10 (three thin-character notables added)
- sf6-meta-description.md: 72 sets of JBJB (Rashid), Hamad (E. Honda) and Lazyboredom (Marisa) added; 254 notables flagged. Per-notable recount: 32 with 5+ sets against non-notables; counter hits 31 of 32, damage per press 31, cornering 30, combo Drive Rush cancels 26, throws 24, anti-airs 22, perfect parries 23; same exceptions as before. Winner-vs-loser recount over 1,596 complete sets unchanged (damage per press 86%). No new observation.

## 2026-12-10 (notables from Buckler rankings)
- sf6-meta-description.md: notable players are now everyone in Buckler's Master top 500 or a character's top 20 (240 flagged, was 76). Per-notable recount: still 29 with 5+ sets against non-notables (sets between two notables drop out); counter hits 28 of 29, damage per press 28, combo Drive Rush cancels 24, anti-airs 19, perfect parries 19. Winner-vs-loser recount over 1,534 complete sets unchanged (damage per press 86%). No new observation.

## 2026-12-09 (obs-0067, top Elenas and Schmiddy)
- obs-0067: the notable and 1,900+ Elenas play mid range and use OD Lynx Song from far; a 1,560 MR Elena (45 Full-reviewed sets) matches them on punishes and counter hits but takes 16% of damage from own whiffs (theirs 7%), anti-airs 23% (36%) and finishes 72% of lethals (87%). Winner-vs-loser recount over 1,521 complete sets holds (damage per press 86%).
- sf6-meta-description.md: new Elena line.

## 2026-12-09 (obs-0066, top Blankas and recount)
- obs-0066: two notable Japanese Blankas (Shigematsu, ACQUA) hardly use Blanka Ball in neutral, play mid range with buttons and use 3HP from far as a read; Blanka's neutral 3HP nets more at 1800+ (+603 a press) than below Master (+355). With 29 notables the damage-per-press edge holds for 28 and the counter-hit edge for 27; the winner-vs-loser recount over 1,479 complete sets keeps its shares; blind predictions 68% of 1,310, the same as the higher-MR pick.
- sf6-meta-description.md: new Blanka line; notable-player, Space, combo Drive Rush cancel, burnout, throw and prediction lines recounted (76 notables flagged).

## 2026-12-08 (thanks)
- README: a thank-you note from .shog (AZFGC training partners, Newbie Fight Club beta testers, E.X. Dojo).

## 2026-12-08 (obs-0065, archetypes v2)
- obs-0065: the old set styles mostly recorded who won (Fundamentalist was built on counter hits; Defensive won 20%), and player archetypes flipped between halves of a player's sets; v2 measures choices against the character and the MR band, needs 10+ sets, and shows a close second as "A / B". Below 1600 players Drive Impact, whiff and press on defense more than others on their character; 2000+ players jump and gamble less.
- sf6-meta-description.md: set style and player archetype definitions rewritten for v2; expected archetype and set style, and the data lines, recounted.

## 2026-12-08 (obs-0064, sub-1800 swing and recount)
- obs-0064: three training-group players below 1800 MR (Akuma, Blanka, Juri; 113 sets, Full reviews) all swing on close punishes and anti-airs between the sets that went their way and the others, with combo Drive Rush cancels nearly doubling; with 27 notables (PhenomTheMoose's and Coosco's new sets) the counter-hit and damage-per-press edges hold for 26; the winner-vs-loser recount over 1,355 complete sets keeps its order; blind predictions (68% of 1,182) no longer beat picking the higher-MR player (68%), though High-confidence calls still do.
- sf6-meta-description.md: new line on the sub-1800 swing; the combo Drive Rush cancel, burnout, throw, damage-per-press, Space, predictions and notable-player lines updated (74 notables flagged).

## 2026-12-06 (obs-0062 and obs-0063, reversals and oki)
- obs-0062: every Drive Reversal and wake-up in 3,107 games. Drive Reversal in blockstun against pressure Drive Rush cancels and blocked specials hits 93-94%; the wake-up Drive Reversal is the losing player's habit (blockstun is even between winner and loser). Notables use invincible reversals on about 5% of wake-ups and rarely repeat one that was baited. Invulnerability from the SuperCombo wiki for all 32 characters.
- obs-0063: oki after every Cammy and Mai knockdown. Notables lose fewer oki exchanges: more meaty throws, fewer meaty lights, a stop after a blocked meaty, the throw after a wake-up parry, Mai's 4HK meaty and fan setups. Variety doesn't separate them.
- sf6-meta-description.md: the Drive Reversal and defense lines revised, a new oki line.

## 2026-12-06 (obs-0061, four more notable batches)
- obs-0061: Quick reviews of 392 ranked games (noahtheprodigy, Dogura, SpaceBoy, Punk; 174 sets). Dogura and SpaceBoy flagged notable. With 25 notables of 5+ sets the counter-hit and damage-per-press edges hold for 24; Dogura is the second notable (after 3Dolla) not to out-corner the opponents; the recount over 1,105 sets keeps its order.
- sf6-meta-description.md: the burnout, Space and notable-player lines updated.

## 2026-12-06 (obs-0060, new notables and recount)
- obs-0060: Psycho (Kimberly, US), LeShar (Luke / Ed, South Korea) and KT_DakCorgi (C. Viper, South Korea) flagged notable after 100-game Quick-review batches; with 21 notables of 5+ sets the counter-hit edge holds for 20 (HAITANI the exception); KT_DakCorgi wins with almost no combo Drive Rush cancels; the winner-vs-loser recount over 946 sets keeps its order and burnouts now separate (winner higher in 42%).
- sf6-meta-description.md: the burnout line and the notable-player counts updated.

## 2026-12-04 (obs-0059, 2MK Drive Rush cancels updated)
- obs-0059: the 2MK~Drive Rush break-even numbers rerun on 3,273 cancels (393 more, mostly Chun-Li); Chun-Li's break-even rises to 64% and stays below it; set win rate by combo rate 65% / 59% / 44%.
- sf6-meta-description.md: the 2MK~Drive Rush line updated.

## 2026-12-04 (obs-0058, 2MK Drive Rush cancels)
- obs-0058: 2MK~Drive Rush break-even combo rates for the 15 characters with a cancellable 2MK; most clear it, Juri and Chun-Li players don't; player-sets above break-even win 67% of sets, below it 43%.
- sf6-meta-description.md: the 2MK~Drive Rush finding under Drive.

## 2026-12-04 (movement spectra, style labels)
- obs-0057: movement style (five new movement spectra) doesn't separate set winners from losers (48-53%); what matters is whether the movement wins the corner (Herder 69% vs Walks into trouble 10%). Labels built on damage per press, cash-in or space carry the result.
- sf6-meta-description.md: Initiative redefined (share of neutral exchanges started); new Press value and movement spectra rows; style labels for the consistent winner.

## 2026-12-03 (meta description regenerated)
- sf6-meta-description.md Part 1 regenerated from the 711-set recount after spectra v2 (work/meta-2026-12-03/recount.py): set styles vs player archetypes, Footsies Enjoyer as the expected player archetype and Fundamentalist as the expected set style, a spectra table with the four new spectra (Neutral, Offense mix, Defense method, Button economy), Composure, Adaptability and Variety marked set-only, character-adjusted scores, refreshed per-game numbers and prediction accuracy, and the MR-band and upset findings (obs-0055, obs-0056) folded in. Part 2 (How Street Fighter plays) rewritten from scratch: turns, neutral, offense and defense, punishing and conversion, the Drive economy, reads and conditioning, adaptation, and what wins in order, tied to the data.

## 2026-12-03 (obs-0056, share and raw)
- obs-0056 (winning): what predicts the set winner, overall and per MR band, without .shog's sets, with share (% of sets the winner is higher) and raw (winner / loser) numbers.
- obs-0055: added share numbers (underdog vs favourite in the same upset sets) next to the raw ones.
- sf6-meta-description.md: Set winner by MR band line; upsets line gets the shares.

## 2026-12-03 (obs-0055)
- obs-0055 (winning): MR upsets without .shog's sets. The underdog wins on damage per press, punishes and counter hits; the favourite's anti-air and punishing collapse. Jumps are the neutral skip that matters; pressure Drive Rush cancels don't help.
- sf6-meta-description.md: Upsets line under What the data says so far.

## 2026-12-03 (getting started)
- getting-started.md (new): setting up Claude Code and the SHOTOKAN plugin, REFramework capture, batch recording, reviews, a local Docker MCP server over your own sf6.db, and connecting to the site's MCP server with a token. Linked from the README.

## 2026-12-03 (obs-0054)
- obs-0054 (winning): RiddlesMK (Canada) flagged notable, revising obs-0053. 16 notables with 5+ sets: all land more counter hits; 15 of 16 out-damage per press and out-corner (3Dolla the exception).
- sf6-meta-description.md: notable-player and Space lines recounted with 16 players; 49 flagged notables (RiddlesMK, kincho, Bloo, Bjr. and AmyDARC added).

## 2026-12-03 (obs-0053)
- obs-0053 (winning): 115 new Quick-reviewed sets (LeviHakai., 3Dolla, RiddlesMK). All three lose with more mid-range counter hits taken and more throws from the opponent, as 2BASSA and Shuto did; 3Dolla (Alex) is the first notable cornered more than cornering.
- sf6-meta-description.md: recounted at 709 complete sets: archetype win rates, prediction accuracy (68% of 557), higher-MR baseline (67% of 546), Resource use / Cash-in / Space, Adaptability; notable-player line now covers 15 players and the Space line has the 3Dolla exception. The per-game winner-vs-loser differences (damage per press, counter hits, throws...) weren't recounted.

## 2026-12-02 (obs-0052)
- obs-0052 (winning): Shuto's 34 sets (100 games, Quick reviews). Lost sets took 5,921 mid-range counter-hit damage a game against 3,841 in wins, the same split as 2BASSA (obs-0045); Shuto has the narrowest counter-hit edge of the 13 notables with 5+ sets and wins on damage per press and the corner.
- sf6-meta-description.md: recounted at 588 complete sets: archetype win rates, prediction accuracy (70% of 424), higher-MR baseline (67% of 438), clearest differences, Adaptability; notable-player line now covers 13 players (44 flagged).

## 2026-12-02 (recount at 549)
- sf6-meta-description.md: recounted at 549 complete sets (47 new from Enzo): archetype win rates, prediction accuracy, higher-MR baseline, Adaptability, Resource use, Cash-in, Space. No new observation: the shifts are small and in the same direction.

## 2026-12-01 (obs-0051)
- obs-0051 (model change): combo carry measured to the wall behind the victim (28% of combos changed), command grabs count as throws (264 hits), and the combo efficiency model (damage, carry, oki and net per Drive and super spent). No winner-vs-loser recount: no new sets since obs-0050.

## 2026-12-01 (obs-0050)
- obs-0050 (model change): neutral skips get their own damage lens (teleports are no longer jump-ins); the lethal check no longer suggests Critical Arts the attacker couldn't use. Lethal conversion 83.7% (was 83.3%). No winner-vs-loser recount: only 4 new sets since the last one.

## 2026-11-30 (lethal conversion)
- obs-0048: lethal conversion across the database (87% from 1800 MR up vs 79-80% below; counter hits dropped most; nearly half the misses meterless). obs-0049: .shog converts 73%, mostly unconfirmed counter-hit 5LP / 2MP. Meta description: new **Lethals** line.

## 2026-11-30 (burnout recount)
- obs-0047: burnouts recounted after two analyzer fixes (end-of-game burnouts now counted; combos ending in a lethal super no longer counted as burnouts). Winners 0.58 vs losers 0.66 a game; the meta description no longer lists burnouts under "no difference".

## 2026-11-30 (observation obs-0046, meta recount on 480 sets)
- obs-0046: Paladin (Ryu, flagged notable) over 40 sets: lost sets are the ones where the opponent pressed, threw and jumped more; blocking-opened-up damage nearly doubles in losses; counter hits at mid range stay the main lens, as for 2BASSA; most rematches didn't turn.
- `sf6-meta-description.md` recounted on 480 complete sets (was 400): archetype win rates, clearest differences (damage per press 732 vs 499, 85%), prediction accuracy (69% of 344; Medium 75%, High 43 of 45), notable-player summary (twelve players, Paladin and Crushing Fists added).

## 2026-11-29 (observations obs-0044 and obs-0045, meta recount on 400 sets)
- obs-0044: recount on 400 finished sets: the same gaps hold (damage per press 86%, counter hits 74%); Adaptability 64%; Fundamentalist wins 72% of player-sets; predictions 69% of 259 against 66% for the higher-MR player; the confidence split from obs-0042 recounted (High 38 of 40); all ten notable players land more counter hits and corner more.
- obs-0045: 2BASSA (Cammy / Juri, flagged notable) over 41 sets: wins came with fewer mid-range counter hits taken and twice the anti-airs; Elena on Cammy 1 of 5; the loser of a set won the rematch in 6 of 9.
- `sf6-meta-description.md` recounted on 400 complete sets (was 341): spectra notes, archetype win rates, clearest differences, prediction accuracy, notable-player summary (ten players, 2BASSA added).

## 2026-11-28 (later: obs-0043)
- obs-0043: Kilzyou (Mai, flagged notable) against Broski: the throw count decided all five sets; Kilzyou has the highest damage per decision press of the nine notable players with five or more sets.
- `sf6-meta-description.md`: notable-player summary updated to nine players.

## 2026-11-28 (observations obs-0040 to obs-0042, meta recount on 341 sets)
- obs-0040: anti-airing when free and converting whiff punishes; winners have fewer of their own whiffs punished, and 2000+ players are the ones who stop jumps.
- obs-0041: notable players recheck with Lord JAK and Betty added (eight with five or more sets): counter hits and corner control hold for all eight, throws for seven, perfect parries, super spent and damage per press for six.
- obs-0042: recount on 341 finished sets: Adaptability (redefined in obs-0036) now separates winners (66%); Fundamentalist wins 74% of player-sets; blind predictions 69% of 210, against 65% for the higher-MR player.
- `sf6-meta-description.md` recounted on 341 complete sets (was 215): spectra notes, per-game numbers, archetype win rates, prediction accuracy; new Space bullet and notable-player summary; Adaptability no longer listed as a measure to fix.

## 2026-11-27 (observations obs-0035 to obs-0039)
- obs-0035: Space spectrum: the set winner takes more ground in 76% of sets.
- obs-0036: Adaptability redefined (did the opponent's best first-half weapon keep working); revises obs-0008.
- obs-0037: Cash-in spectrum: the share of Drive and super spent in combos that landed; winner higher in 68% of sets.
- obs-0038: generated archetype reads recalibrated against the pool (four reads; Fundamentalist 75% won in ranked, with caveats).
- obs-0039: what notable players do that their opponents don't (counter hits and corner control held for all six with enough sets).

## 2026-11-27 (obs-0031 corrected)
- obs-0031 retitled "Jumping out of Broski's throw loop didn't pay". It had said a throw on the wake-up frame catches a jump; a jump held on wake-up always beats a throw, so jumping out is a read (it can't be done on reaction), and the likely reason opponents stopped is that the jump got hit 15 times out of 17.

## 2026-11-27 (observations obs-0029 to obs-0034)
- obs-0029: corner time is measured from every capture (definition, first numbers).
- obs-0030: A.K.I. has two fireballs (light 52f, OD 44f), not light / medium / heavy; corrects the advice behind obs-0027.
- obs-0031: a meaty throw loop doesn't get jumped (Broski vs Zastorial: 5% vs 14% wake-up jumps).
- obs-0032: Zastorial a day after his written report: fireball and Drive habits changed, throws and jumping didn't.
- obs-0033: a top Mai (ll Moke ll, 43 sets) stays on the ground: low pokes, punishes, OD specials.
- obs-0034: `DRD` victim states mean the victim was already hit; `HOLD` is the being-grabbed animation.

## 2026-11-26 (later)
- `sf6-meta-description.md` recounted on 215 complete sets (was 122), winner vs loser of the same set, unweighted. Updated:
    - spectra notes and per-game numbers (resource use 4.0 vs 2.5; throws 2.1 vs 1.4; punish counters 0.8 vs 0.4; Drive Reversal 0.15 vs 0.21);
    - archetype win rates;
    - prediction accuracy: 74% of 182, against 67% for the higher-MR player.
- New in it: damage per decision press as the clearest single difference (720 vs 491, winner higher in 86%), the A.K.I. throw-loop example (obs-0026) and fireball Drive Rush value (obs-0027).

## 2026-11-26
- Added `observations/`: the 28 dated notes (obs-0001 to obs-0028, 2026-11-22 to 2026-11-26) shown on the site's Observations page. Newest: obs-0026 (high-level A.K.I. wins on the throw loop), obs-0027 (fireball Drive Rush value depends on the follow-up), obs-0028 (A.K.I., Jamie, Alex and Elena moves renamed from the SuperCombo wiki). README lists the folder.

## 2026-11-24 (later)
- The decision-press tool is now `tools/full_review_decision_presses.py`.

## 2026-11-24
- Moved `sf6-meta-description.md` here from shotokan-sf6/tools (unchanged; last version there was 084b10b, 122 compared sets). Added README.
