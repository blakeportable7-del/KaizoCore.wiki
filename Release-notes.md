# Release notes

Short, newest first. The full list for each build is on its GitHub release.

## 1.0.0-rc32 (the next build, in testing)

**New**
- A Home screen: Play any game, Kaizo IronMON, Nuzlocke and ROM Hacks, and a Continue card.
- Nuzlocke mode on every game the tracker reads, with a ledger that tracks encounters, catches, deaths and level caps.
- Build your own: a custom randomized game with any starter. It is labeled custom everywhere.
- Stream to OBS over Wi-Fi: the game, the tracker and the attempt counter as browser sources.
- Tracker themes, playing as your lead Pokémon, custom game-over lines, and Your stats.

**IronMON rules**
- The game-over screen, Retry and New game appear only in Kaizo IronMON runs. Rewind and cheats are off in runs.
- The tracker and the stream show only what the PC trackers show. Randomizer data opens when the run is over.
- Attempts count per settings file, as the PC tracker counts per profile.
- A run's record says when it went back in time (state loads, retries, restores, restarts) and when it ran
  without what its rules add.
- Gold, Silver and Crystal default to the growth patch the rules require for Crystal.
- DS game over follows the mode. Red, Blue and Yellow Survival allow the HM friend. HeartGold and SoulSilver
  Survival add the 7 Kanto heals when the Johto League is beaten.

**Fixed**
- The app no longer freezes ("isn't responding") when the game's picture stalls, for example when it moves to the
  other screen of a dual-screen handheld.
- A new run starts from a clean in-game save, and loading a save state never changes your in-game save.
- Coming back to a game opens it where you left off.
- Catching tutorials no longer count as your encounter.

## 1.0.0-rc31

- The app says when a new build is out, and Update installs it over the old one.
- Crash reports can be sent straight to the developer. Nothing about your games or files is in them.

## 1.0.0-rc30

- NEW RUN is ready in seconds: the next run is made while you play.
- The game saves itself every 3 minutes, and after a crash it opens where you were.
- The game-over popup says what beat you, your badges and time, and your best run.
