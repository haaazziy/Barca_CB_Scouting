FC BARCELONA CENTRE-BACK SCOUTING DATA
======================================

Files
-----
1. cb_scouting_player_pool.csv
   A compact player-season pool (5,693 rows; 81 selected columns) built from
   the repository's merged scouting data. It retains the top-five-league
   player records so you can screen centre-backs and compare them with Pau
   Cubarsí.

2. pau_cubarsi_benchmark.csv
   The Pau Cubarsí rows extracted from the same player pool, for quick
   reference. The source contains two season records for him (2425 and 2526).

Included metric groups
----------------------
- Identity / eligibility: player, team, league, season, nation, position, age,
  appearances, starts and minutes.
- Defending: tackles, tackles won, interceptions, clearances, blocks, errors,
  challenges won, dribbled past and ball recoveries.
- Aerial / physical: aerial duels won and success percentage, ground duels,
  height, weight, strength, jumping, stamina and speed-related fields.
- Ball-playing: pass completion, long-pass completion, progressive pass and
  carry distance, accurate long balls.
- Recruitment: age, FIFA market value, wage, contract end and potential.

Important interpretation notes
-------------------------------
- This is a player-season dataset, not event-by-event tracking data.
- FBref-style per-90 columns and season totals are different measures; do not
  compare totals without accounting for minutes played.
- SofaScore aerialDuelsWonPercentage is the aerial success percentage field.
- ss_topSpeed is the recorded top-speed field where available. FIFA pace,
  acceleration and sprint_speed are game ratings, NOT measured GPS speed.
- FIFA value/wage/contract fields are game-database estimates and should be
  treated as indicative, not confirmed current transfer-market facts.
- Position labels in the source can be broad (for example DF); they do not
  always distinguish centre-back from full-back. Use fifa_best_position where
  available, then manually validate candidate roles.
- Some fields will be missing. Do not replace missing speed or physical data
  with zero.
- A good tactical partner is not identified by one metric alone. Compare
  aerial ability, defensive actions, recovery/pace indicators, passing and
  progressive play, minutes, age and financial feasibility together.

Source provenance
-----------------
Derived from the user-provided top5-football-dataset-master.zip:
- data/clean/scout_base.csv
- data/master/player_seasons_adj.csv

The selected columns were combined using player, team, season and league.
No new external statistics were added.
