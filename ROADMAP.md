# ROADMAP: FujiNet on the C64 Ultimate

## 5 Card Stud
- [x] C64 Ultimate build over the Command Interface's network target
- [x] Startup check for the Command Interface and network, with menu paths
- [x] Tested on a C64 Ultimate (firmware 1.2.1) and a U64 Elite II (firmware 3.15a)
- [x] Public tables through the relay
- [x] Retry when the public relay is waking up (503): all seven programs, up to 5 more tries 3 seconds apart
- [ ] Pull request to FujiNetWIFI/fujinet-apps

## ISS tracker and APOD
- [x] Relay /c64/apod route and C64 program
- [x] Tested on hardware
- [x] Title and key rows on the picture (relay 1.3.4)
- [ ] Confirm stepping back through days on hardware
- [ ] Pull request to FujiNetWIFI/fujinet-apps

## Fujitzee
- [x] C64 port (multicolour text, sprites, SID) with the Ultimate network
- [x] Tested in VICE against the real server
- [x] Fork created (sidchoudhuri/fujinet-fujitzee)
- [x] Branch c64u pushed
- [ ] Tested on hardware
- [ ] Pull request to FujiNetWIFI/fujinet-fujitzee

## Next games
- [x] Texas Hold'em (pushed): the Ultimate network on its existing C64 client (make c64 C64U=1), tested in VICE
- [ ] Texas Hold'em: tested on hardware
- [x] Texas Hold'em: its C64 welcome screen said "5 card stud" (upstream); now "texas holdem"
- [x] Battleship: the Ultimate network, and the Atari's graphics in place of the unfinished C64 ones; tested in VICE (2 and 4 players)
- [ ] Battleship (pushed): tested on hardware; a full game to the end screen
- [x] Blackjack: new C64 port from the Atari client, tested in VICE (2- and 4-bot tables, themes, menu, quit)
- [ ] Blackjack: tested on hardware
- [x] Fujirkle: new C64 port from the Atari client, tested in VICE (2-bot table, keeping, rolling, banking, menu)
- [ ] Fujirkle: tested on hardware

## WiC64
- [x] Fork: sidchoudhuri/wic64-library, branch `uci`
- [x] Launcher (wic-launcher25.prg) taken apart: hand-written legacy "W" protocol, fetches http://x.wic64.net/menue.prg and runs it
- [x] Portal (menue.prg) taken apart: legacy "W" code copied to $C000, the WiC64 library only for a firmware version check; programs load through a receive loop at $0334
- [x] Relay /wic64 route (relay 1.4.0, branch `wic64`): answers WiC64 requests (legacy "W", standard "R", extended "E") as the WiC64 firmware does
- [x] Relay swaps userport code in WiC64 programs as they download (library and hand-written)
- [x] UCI WiC64 KERNAL: jump table at $F72C, HTTP over the network target, LOAD"URL" from device 1
- [x] Tested in VICE: WiC64 test suite (6 of 6), launcher and portal load and start; same results as VICE's own WiC64 emulation
- [x] Relay's `wic64` branch deployed to Heroku (fujinet-relay.m0n.de)
- [x] U64 Elite II: the real portal at x.wic64.net runs (login menu)
- [ ] C64 Ultimate
- [ ] Crunched programs (e.g. the Leisure Suit Larry demo says "No WiC64 found"): patch the unpacker so the KERNAL swaps the userport code in memory before the program starts
- [ ] Speed on hardware, and whether streamed speech (MEX) keeps up through Heroku
- [ ] WiC64 user authentication (%auth, GET_AUTH), then report firmware 2.2.0
- [ ] Programs that switch the KERNAL out: their own patches
- [ ] UCI build of wic64-library (same API), for programs built from source

## Hub
- [x] README, DEVLOG, ROADMAP
- [ ] Disks in Releases
- [ ] Topics on the hub, relay and forks (fujinet-c64u)

## WOPR (planned, not started)

The WarGames games for FujiNet, from the WOPR games in the Lexi Discord bot.

- [ ] New public repo `fujinet-wopr` (GPL v3, credit "Sid Choudhuri (m0nde)"), with the server and the clients
- [ ] `server/`: a small Node server with copies of the WOPR game modules and Joshua's lines, without the Discord, Postgres and room code. HTTP for any FujiNet machine: start a session, send a typed line, get Joshua's new lines and the current board or table
- [ ] Sessions: one per machine, kept 7 days in memory, not shared with Discord
- [ ] Games open to anyone; free chat with Joshua (OpenAI) only with a key from a list in the server's config, asked for once on the C64 and kept on disk; without one, other typing gets a fixed WOPR line. The OpenAI key stays in the server's config
- [ ] Hosting: its own Heroku app (e.g. wopr.m0n.de), reached through the relay; can run on a Mac first
- [ ] `c64/`: C64 Ultimate client, reusing the card games' network code (server prompt, relay, 503 retry, settings on disk). Green capitals on black, Joshua's replies typing out with teletype clicks on the SID; LIST GAMES, HELP, MENU
- [ ] Round 1: tic-tac-toe (drawn board, Joshua plays perfectly, plays himself after three draws) and Global Thermonuclear War (in the terminal)
- [ ] Later rounds: checkers, chess and the card tables (Black Jack, Poker, Gin Rummy, Hearts, Bridge) on drawn screens; Falken's Maze and the war simulations in the terminal
- [ ] Clients for other FujiNet machines
- [ ] Hub row for WOPR

## Internet apps from bbs.m0n.de (planned, not started)

Apps modelled on bbs.m0n.de's internet services, written once against fujinet-lib so they run on FujiNet machines (Atari, Apple II, CoCo, ADAM, Commodore IEC) and on the C64 Ultimate alike. The relay fetches and trims the data (and converts pictures), with caching as the BBS does; the routes live in fujinet-uci-relay, not the BBS. Each app on its own branch of the fujinet-apps fork, in its own folder, like iss-apod. Apps FujiNet already has (Wikipedia, news, weather) are not duplicated.

- [ ] First: a fujinet-lib backend for the Command Interface, so fujinet-lib programs run on the C64 Ultimate through UCI and the relay with no FujiNet adapter
- [ ] Earthquakes and aurora as pages in FujiNet's weather app, not a new app (FujiNet has no earthquake or aurora app):
  - [ ] Fork FujiNetWIFI/fujinet-weather (Sid forks it, like the game repos)
  - [ ] Ask the FujiNet team first: pages in the weather app or a separate app, and whether text-only pages on most machines are fine
  - [ ] Earthquakes page: recent quakes, nearest to you first, magnitude and time (USGS feed, JSON, fetched directly by a FujiNet adapter)
  - [ ] Aurora page: Kp now, storm level, the chance at your location (NOAA, JSON); both pages use the weather app's own location (IP lookup or latitude/longitude)
  - [ ] Shared across the app's platforms (Atari, ADAM, C64, CoCo, Apple II, VIC-20)
  - [ ] Later: the quake world map and NOAA's OVATION aurora map, through a route that converts pictures for each machine
  - [ ] Pull request to FujiNetWIFI/fujinet-weather
  - [ ] On the C64 Ultimate once the Command Interface backend for fujinet-lib is done

## Later

- [ ] News, Lobby and other apps with C64 clients
