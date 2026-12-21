# Viral India: CrazyGames submission kit

## Files to upload
- **Game build:** `viral-india-crazygames.zip` (HTML5; `index.html` at the root of the zip).
- **Cover, landscape 1920x1080:** `cover-landscape-1920x1080.png`
- **Cover, portrait 800x1200:** `cover-portrait-800x1200.png`
- **Cover, square 800x800:** `cover-square-800x800.png`

## Game details
- **Title:** Viral India
- **Engine:** HTML5 (plain JavaScript, no engine)
- **Orientation:** Landscape
- **Mobile support:** Yes (touch controls)
- **Suggested category:** Casual. Alternatives: Action, Sports.
- **Suggested tags:** Casual, Funny, Open World, Minigames, Sports, Rhythm, Driving, Parkour, 2D, Mouse, Keyboard

## Short description
Grow from village kid to King of the Fair by joining the wildest viral stunts at an Indian village fair.

## Description
Welcome to Bhaironpur, where the village fair never ends and every stunt becomes a reel. Roam the village on foot, by motorcycle or by rickshaw, then sign up for ten absurd acts:

- Circle Kabaddi
- Daredevil Circus
- Rope Pull
- Hammer Hero
- Rooftop Run
- Water Touch
- Street Food Stall
- Wedding Dance
- Rickshaw Rush
- Team Showdown

Each act has its own rival creator to beat, three stars to earn and levels that get harder. Every reel earns followers and rupees. Spend them in the market on upgrades and Legend levels, join one of four teams for the fair trophy, and complete missions. Reach 1,000,000 followers to become King of the Fair.

## Controls
**Keyboard**
- WASD or the arrow keys: move
- E or Space: join an act, ride the motorcycle, shop or act
- X: second action (shove, slide)
- Z and X: alternate in Rope Pull and Team Showdown
- Arrow keys: Wedding Dance, Pani Puri and kabaddi grab combos
- P: phone (profile, missions, rickshaw travel)
- M: music on or off

**Touch**
- Drag on the left side of the screen to move
- The on-screen buttons handle everything else: Act and the act-specific buttons, plus the arrow pad

## CrazyGames SDK integration
- SDK v3 loads and initializes before the game starts (with a 5 second fallback, so the game runs anywhere).
- `loadingStart` / `loadingStop` around startup.
- `gameplayStart` when the player is in the world or in an act. `gameplayStop` while any menu, results screen or ad is open.
- A midgame ad is requested only at a natural break: after an act ends, before the results screen. While the ad is requested or showing, the game is paused and blocked. Audio is muted only once the ad starts, and comes back when it finishes or errors. An ad error (including cooldown or an ad blocker) just shows the results. Nothing is ever withheld from players with ad blockers.
- `happytime` on a viral reel, a level up, a new rank, 3 stars or a new trophy.
- The Data module stores progress (`melaMayhem1`) and the music setting (`melaMusic`), falling back to localStorage off CrazyGames.
- Respects the `muteAudio` setting and listens for changes.
- Touch controls appear based on the SDK's `systemInfo.device.type` (mobile or tablet), not touch detection.
- No rewarded ads or banners.

## Compliance notes
- **No external requests:** fonts are bundled in `fonts/`, and the only outside script is the CrazyGames SDK.
- **Size:** about 0.37 MB in 14 files (0.23 MB zipped), well under the 20 MB mobile homepage limit.
- **Start:** players land in the game. New players get one click (pick a team). Returning players go straight into the village with no clicks.
- **Other rules:**
  - No custom fullscreen button.
  - No external links or cross-promotion.
  - No login.
  - Doesn't collect any personal data.
- **Keyboard and timing:**
  - Letter keys read the physical key position, so WASD works on AZERTY keyboards too.
  - Escape is not used.
  - Physics use frame time, so speed is the same at 60, 144 and 165 Hz.
- **Content:** original cartoon characters and a fictional village. Slapstick stunt humor with no blood or gore, aimed at PEGI 12.
- **Language:** English only.
