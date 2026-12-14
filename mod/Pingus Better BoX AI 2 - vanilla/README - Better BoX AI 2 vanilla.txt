Pingus Better BoX AI 2 - vanilla (stock IL-2 Great Battles, no Jungle Hawks)
Update 14 Dec 2026 (2.1.1): planes keep their stock names next to The 8th Airforce (a Fw 190 was labelled A6M2 Zero:
  the 8th's flight model plugin was taken for Jungle Hawks). bbai.ini jungle_hawks = 0; AI unchanged. Multiplayer: hosts
  and players need the same files.
Update 2 Dec 2026 (evening): dogfight AI round 2. The AI no longer gives orders to a player's own flight (no
  "disengage" calls to the player's wingman); a wingman keeps its attack target while it is within 2.5 km of it, in
  place of a re-order every few seconds (bbai.ini key reassign_keep_m, 0 = the old behaviour). Multiplayer: hosts and
  players need the same files.
Update 2 Dec 2026: bbai.dll = the Jungle Hawks v2.7.3 build (WT v27.3.30). Wingmen keep clear of terrain in formation
  and break off when a player leader lands (no more belly landings beside him); a flight climbs before a steep terrain leg;
  no attack / cover / rejoin orders on the ground or in the climb-out; disengage waits while an enemy is on one of us;
  steadier attack hand-offs; bbai_log.txt over 1 MB kept as bbai_log.old.txt. bbai.ini: the new keys added, each with
  its own switch (0 = the old behaviour). Multiplayer: hosts and players need the same files.
Update 9 Dec 2026: updated for the IL-2 game update of 9 Dec (game build 20261204): bbai.dll and GBML.dll moved to the new build, AI unchanged.
Update 25 Nov 2026: updated for the IL-2 game update of 25 Nov (game build 20261124): bbai.dll rebuilt for the new build
  (same AI Repair 2 plugin plus the 18 Nov fire aim fix: AI that held fire now shoots), GB Mod Loader = Dusty's GBML 1.6.0
  (GBML.dll + winmm.dll). The old files refuse to start on the new game build.
bbai.dll = the Jungle Hawks AI Repair 2 build (AI Repair 1 gunnery, wingman cover/handoff, chase exits, attack
sequences, sun glare + the 150 s egress lock). bbai.ini: jungle_hawks = 0 (the JH aircraft rows, top speeds and
flight names are off: stock names and rules). The JH career air starts are NOT in
this folder (JH campaign files). Faction timings: countries 200-299 use the faster spread/setup set
(in the stock game that is the Axis side), the others the slower one.
Settings: bin\game\gbml\bbai.ini ([WT19] switches, [Flight] egress keys). Combat CSV and bbai_log.txt in gbml\.
JSGME: enable on the stock game. With 'Pingu's Impact FX 2.5 - vanilla' too: enable both, then
'Pingu's vanilla AI + FX - loader list' last.
Not flown.
