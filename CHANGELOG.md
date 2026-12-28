# Street Snap changelog

Newest first. The live game is `Street_Snap.html`; every earlier version is kept in `versions/`.

Version numbers: the middle number goes up for a big change, the last number for fixes and tweaks.
Build numbers in brackets are the order the files were made.

## 0.11.0
- Rejoin by name: if someone crashes, closes the tab, or comes back on a different device, joining the same game with the same name gives them their old player back, with their score, submitted photos and votes. No duplicate "ghost" player.
- If someone else is actively playing under that name, the newcomer joins as a separate player instead of taking over.
- Shots are backed up on the device as they're saved. Coming back on the same device mid-round brings back every shot you'd taken, ready to pick from.

## 0.10.4
- iPad crashes: iPads (which call themselves Macs) are now treated as mobile devices. They keep only one extra Street View loaded in the background instead of three, release old screenshots, store photos at a lighter size, and load album photos as needed, which keeps memory down.
- If a page reloads mid-game (a crashed iPad tab, or a refresh), the player rejoins automatically as the same person. No need to tap Join.
- "Loading photo" after rejoining: the final album and results now fetch any earlier-round photos a device is missing.
- Fullscreen: while a tab is being shared, Chrome only fills the window. The game now explains this and gives the key for true fullscreen (Ctrl+Cmd+F on Mac, F11 on Windows). The fullscreen button is hidden on iPads and phones.
- Safari: pressing Capture while in fullscreen now leaves fullscreen first, so Safari's exit-fullscreen notice can't land in your photo.

## 0.10.3
- iPads and phones: the lobby for joining players no longer shows the host's settings panel, so it fits on one screen without scrolling.
- Screenshot auto-crop is stricter about the pink corner markers, so a pinkish street scene can't confuse it.

## 0.10.2
- Bigger stockpile of spots: up to three spots stay fully loaded and waiting on computers (two with a Google key on phones, one without), refilling two at a time, so several quick New Spots in a row are instant.
- Spots confirmed to have Street View are saved per city on each device (up to 60), with Google's exact panorama. If the ready queue runs dry, a saved spot opens instantly with no lookup, while fresh spots keep being found so places don't repeat.
- With a Google key, the "Finding a street…" veil only appears when the game is genuinely still searching.
- New home screen: "Hit the Street. Snap the Shot." with a friendlier description.

## 0.10.1
- Built-in Google Maps key: every spot is checked with Google's Street View service before it's shown, so no more grey "no Street View" screens or long searches. A host can still paste a different key in the lobby.
- Key mode now preloads too: the first spot loads during the vote, and New Spot switches instantly to a panorama that's already loaded.
- Google's address card is hidden in key mode, like in the free viewer.
- If the key ever fails, the game falls back to the free viewer automatically.

## 0.10.0 · Photo showcase
- New showcase between picking and voting: a "The shots are in" title card (it waits a few seconds for everyone's photos to arrive), then every photo full screen, one at a time, on every device in sync: big number, caption, shutter flash, slow zoom, a blurred backdrop from the photo, and a progress bar. About 5 seconds per photo, shorter when there are lots. Voting opens when it ends. The host or VIP can skip to voting.
- New results reveal: a full-screen countdown from last place to the winner. Each photo shows the photographer's name and points counting up, then 3rd and 2nd place, a drumroll ("And the winner is…"), and the winner with fanfare and confetti. Then it settles into the podium and scores. Anyone can skip it on their own screen.

## 0.9.0
- "Game starting" countdown: when the host presses Start, every screen (TV included) shows "The host started the game · Get ready!" and a 3-2-1 countdown with sounds before the first vote. Start greys out during it.
- Desktop players are asked to share their tab with a "Share this tab to play" pop-up as soon as they reach the lobby. "Not now" closes it, but it returns at each prompt or city vote until they share. Phones and the TV never see it.
- New "Suggestions between rounds" toggle (on by default, in Prompts): the results screen between rounds has prompt and city suggestion boxes, and new suggestions go into the next rounds' votes. Everyone sees a note when someone suggests something.

## 0.8.0 · Reliable photos
- Fixed photos sometimes showing as broken or arriving too late to vote, especially for players far away or on the backup connection.
  - Photos are sent one at a time instead of all in one huge message, and start sending as soon as each player locks in (during the pick phase).
  - The copies sent to other players are about a quarter of the size (1600 px), still sharp on a TV. Unsubmitted shots are smaller too.
  - Any photo that doesn't arrive is requested again automatically, and partly received photos are completed rather than restarted.
  - The vote timer waits until everyone has the photos (up to 20 seconds), so nobody loses voting time. The status line shows the loading progress.
  - Photos still loading show a "Loading photo…" placeholder instead of a broken image, and appear as soon as they arrive.
  - The backup relay now confirms delivery of every message.
- "Turn on Capture now" button in the lobby and on the vote screens, so desktop players can share their tab before the round instead of mid-seek.
- Pick time options are now 15 s, 30 s (the new default), 45 s and 1 min.

## 0.7.2
- TV lobby: the join address is split over two lines (site, then Street_Snap in gradient), without the trailing slash.
- Fixed a thin strip where gradient buttons and toggles restarted at their edges.

## 0.7.1
- TV mode: the TV lobby now shows the full settings (presets, timing, regions, prompts), scaled up for a big screen, with the join address, room code and a large QR code.
- Settings and Start work from the TV itself (if you can click on it) and from the VIP's phone; both stay in sync. Settings stay locked once the game starts.
- Small version number in the corner of the home screen, lobby and final results on every device.
- Fullscreen button in the lobby.

## 0.7.0 · TV mode
- New "Host on a TV" option: the TV runs the room and shows the game, and everyone plays on their phone (like Jackbox).
- TV lobby: big room code, QR code, join address and player list.
- VIP: the first player to join gets the host controls on their phone (settings, Start, pause, end seek, kick, next round). The VIP can pass the crown, and it moves to the next player automatically if the VIP leaves.
- TV seek screen: prompt, city and a big timer, live shot counts for each player, and a blurred teaser of everyone's shots.
- TV pick screen shows who has locked in.
- TV voting shows every photo at full size with big numbers; photos on phones are numbered to match.
- Time-save, "1 minute" and "time's up" alerts play on the TV.
- Results and the final podium play on the TV.

## 0.6.1 (build 18)
- Phones: auto-crop now finds the game area even when Safari tints its bars pink.
- Street lookups can no longer freeze loading: a slow map service is skipped after 2.5 seconds.
- Street spots are stockpiled ahead of time, and the first spot loads during the prompt vote.
- City votes pre-fetch spots for all four candidate cities.
- "Options" button on the phone crop screen fits properly.
- Version number shown at the bottom of Settings.

## 0.6.0 (build 17)
- Spots land on real mapped streets (OpenStreetMap), so far fewer grey "no Street View" screens.
- New Spot is instant: the next spot is preloaded in the background.
- First spot loads during the countdown so nobody starts behind.
- Swapped out cities with little Google coverage: Hanoi, Ho Chi Minh City, Doha, Windhoek became Hiroshima, Busan, Abu Dhabi, Gaborone.

## 0.5.2 (between builds 16 and 17)
- Phone lobby: QR code next to the room code.
- Phone voting: prompts and cities in a two-column grid, no scrolling.
- Phone crop screen: the photo fills the screen, with filters and aspect ratios in an "Edit options" drawer.
- Host menu: even text sizes, no wrapping.

## 0.5.1 (build 16)
- Host "End vote" now works on the city vote too.
- Removed the gentle pulsing on vote cards (caused shimmer on city photos).
- Fixed cut-off letters (like the bottom of "g") in gradient titles.
- Faster joining on phones: the backup connection starts warming up immediately and takes over after 3 seconds.
- Phone screenshot mode: Capture hides the controls and marks the screen edges, then the editor auto-crops your screenshot.
- Simpler phone lobby for non-hosts (code, players, suggestions only).
- Crop screen redesigned for phones.

## 0.5.0 (build 15) · Mobile support
- Phones can join: when a direct connection fails, the game switches to a free backup relay.
- Countdown background now fills the whole screen in fullscreen.
- Better city photos: uses each city's official Wikidata image and skips maps, flags and seals.
- First phone layout pass: compact controls, "Add screenshot" on phones.

## 0.4.4 (build 14)
- City photos load more reliably (standard image sizes with fallbacks).

## 0.4.3 (builds 12 and 13, identical)
- Suggest any city in the world, not just the built-in list (free geocoding lookup).
- City photos load in one request with redirects resolved (fixed most cards showing no photo).

## 0.4.2 (build 11)
- Much calmer text animations (no more big zoom-ins).
- Smarter city-suggestion matching ("Saint Louis", "sao paulo", typos).
- Host can end the game and return everyone to the lobby.
- Real city photos from Wikipedia on the city vote cards.

## 0.4.1 (build 10)
- Fullscreen button (also hides Chrome's sharing bar).
- Different sounds for "1 minute left" and "30 seconds".
- Google's address card hidden in the viewer.
- Time save button moved to the top right.
- City suggestions are matched to the city list.

## 0.4.0 (build 9) · Rebrand
- New purple, pink and orange look; top bar replaced by corner controls.
- USA mode: top 100 US cities, with US regions.
- Rebalanced world city list (86 cities) and a Regions card.
- Pitch phase removed; prompt suggestions now happen in the lobby, with a "View suggestions" window and "+1" pop.
- One-screen lobby with presets and Start at the top.
- Floating vote cards with skyline art.
- Honk at the host while paused.
- Loading veil hides grey Street View flashes; "hunt" renamed to "seek".

## 0.3.0 (build 8) · Game modes
- Presets: Classic (3 rounds, 3 min, 1 save), Marathon (10 rounds, 3 min, 2 saves), Speed (10 rounds, 90 s, 1 save of +10 s).
- Optional city vote each round; prompt vote every round; option to pick the prompt after the city.
- Players can suggest prompts and cities in the lobby.
- Fullscreen seek screen: players and shot counts, prompt and timer at the top, shots tile with stars, New Spot and Capture.
- Host menu: end seek, pause and resume, kick player.
- Settings panel: theme, sound, volume, screen effects, player list.
- Podium reveal and new standard prompt list.

## 0.2.4 (build 7)
- Unsubmitted gallery: see everyone's other shots after each round.
- Time save label above the button.
- Shorter, clearer wording throughout.

## 0.2.3 (build 6)
- Top-3 voting: 1st = 3 points, 2nd = 2, 3rd = 1.

## 0.2.2 (build 5)
- Imperial units (miles).
- Live voter icons on what people are voting for.
- Unlimited shots, with a reminder of how many to submit.

## 0.2.1 (build 4)
- Take as many shots as you like, then pick your best (20-second pick phase with lock-in).
- Standard prompt list with your own custom prompts (replaced prompt packs).
- Fixed the crop editor cutting off the bottom of the image.

## 0.2.0 (build 3) · Prompts
- Players pitch prompts, then everyone votes.
- Presets (Classic, Quick, Marathon), photos per round and time saves per player.
- Dark and light themes.
- Freeform crop, shot tray, shutter effect.

## 0.1.1 (build 2)
- 4-digit room codes (were 5 letters).
- Top 120 cities by size.
- One-click capture of your view, plus a crop and filter editor.
- Countdown, "time's up", confetti and sound effects.
- Time save button to extend the round.

## 0.1.0 (build 1)
- First playable version: random city, Street View, submit a screenshot, vote on the best photo.
