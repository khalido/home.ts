# Handover

2026-11-14. Read `AGENTS.md` first, then this.

## Where things stand

- **0.2.4 is live on npm as `latest`** (2026-11-14): cast `launch`, `send` and `CastError` (a refusal's `reply` and `reason`, asked by chota). chota and jaldi told. 0.2.3 brought `houseSummary`, `ventilation`, `home summary`, `--say --wav`.
- **The TV:** chota builds its own Cast receiver for the Living Room Google TV Streamer; home.ts is only the plumbing (decisions, "A page on the TV"). Its registered app answered `LAUNCH_ERROR` `NOT_FOUND` (unpublished, not yet visible to the device, 2026-11-14); the Default Media Receiver launched and stopped there. Our `launch` of an app of our own is untried live.
- **Issues posted 2026-11-12:** [#1](https://github.com/khalido/home.ts/issues/1) Soloist upstream tracking, [#2](https://github.com/khalido/home.ts/issues/2) Spotify account, [#3](https://github.com/khalido/home.ts/issues/3) draw-home; [#4](https://github.com/khalido/home.ts/issues/4) Matter server (2026-11-18): KO ordered a Tapo L535E (Matter over Wi-Fi), to pair in Google Home and share to matterjs-server on the Pi; the server starts under Bun on the Mac. The "untried on a real device" draft is in `drafts/issues.md`, not posted; the Enphase one was dropped (the gateway had moved address).
- **Addresses:** Eero reservations (2026-11-12) for the gateway, Hue bridge, Daikin and printer; `IQ_GATEWAY_HOST` in `~/.zshrc.local` names the reserved address.
- **Releases:** a GitHub release runs `publish.yml`, which stages; KO approves (`docs/publishing.md`, the `release` skill).

## Live on KO's devices (2026-11-11 and 12, Bun 1.4.4)

- **Hue:** paired; reads; light, room and scene writes on two rooms, each put back; dry runs of a room, a scene and all off. `allOff` has not run live.
- **Daikin:** on; dry to cool at 25; dry runs of cool and heat. Untried: off, heat, auto, fan mode, fan speed.
- **Cast:** an announce to a Nest Hub from the Mac; `castFreeSpeakers` read 8 devices and groups, gave one free group, and skipped two TVs plus one device whose model wasn't reported (as `form`). `home cast volume` printed the speaker's line live (2026-11-12); `mute` and `stop` untried.
- **Printers (2026-11-12, Mac):** identify, validate, and two one-page A4 prints on the Brother (one macOS-made raster, one from `home printers print`); KO saw both come out right. Cancel, several pages, and the Pi are untried; the Pi needs `apt install poppler-utils`.
- **Spotify `elsewhere`** and `spotifyElsewhere` are tested on built snapshots only: they need music playing on a phone and on a Cast speaker.

## chota-bot

On Bun on a Pi 5, one long-lived `loadHome`; four chat tools planned: `home_status`, `lights`, `aircon`, `home_connect`. Its six asks of 2026-11-12 are all in 0.2.0 except Cast and Spotify dry run. Pairing from chat: `pairWhenPressed`, then `loadHome` again with the key in `env` and `home.add` the Hue integration (`docs/using.md`). That second `loadHome` keeps its own copy of the address cache; last writer wins.

## Next, each KO's call

0. **Ideas from the Gemini pass** (2026-11-13) are in `docs/devices.md` under consideration and future: ESPHome over HTTP first.

1. **Spotify volume: hold the level, not a cap** (proposed 2026-11-10, not agreed). Remember the last level set or reported while steadily playing, and put it back when it moves during a start, a resume or going active. A resume while already active is never capped.
2. **chota prints to the Brother through CUPS on the Pi** (KO, 2026-11-12): a driverless queue, Chromium PDF then `lp`; it needs neither `pwgRaster` nor `printJob`, so the duplex back-page ask is dropped. home.ts keeps reading the printer.
3. **Spotify account** (#2): KO wants playlists and library; it reverses part of the 2026-11-08 call that search lives in chota-bot, so decide that first. Live testing needs KO's sign-in.
4. **Auth leftovers:** an `auth` detail that names the env variable to fix; the `use-home` skill saying to `home.add` again after a re-key.
5. **`fx.yml`:** the gate is who triggers, not whose text is read; put a spend cap on the gateway key. Private: never a public issue.
6. **Printing from a long-running app:** the writes are one-shot calls on an address; put them on the integration with a lane (slot per job) when chota prints.
7. **Small:** `withSpotify` and `withCast` in the CLI are near-copies; no CLI write verb has a test against a fake device; the cast `home … volume` line waits 2 s with no test.

Decided, don't reopen: the four poll loops stay separate; no `build()` on `Manifest`; search lives in chota-bot.

## Waiting on KO

- npm: "Require two-factor authentication and disallow tokens" under Publishing access.
- Four old agent worktrees under `.claude/worktrees/`, clean and merged; keep `pre-squash`.

## To see the current state

`bun run check && bun test`; `home`, `home devices`; `npm pack` and install the tarball into an empty folder to check what ships.
