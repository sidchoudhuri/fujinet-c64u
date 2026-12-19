# ROADMAP: FujiNet on the C64 Ultimate

## 5 Card Stud
- [x] C64 Ultimate build over the Command Interface's network target
- [x] Startup check for the Command Interface and network, with menu paths
- [x] Tested on a C64 Ultimate (firmware 1.2.1) and a U64 Elite II (firmware 3.15a)
- [x] Public tables through the relay
- [ ] Retry when the public relay is waking up (503)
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
- [ ] Texas Hold'em: its C64 welcome screen still says "5 card stud" (upstream)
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

## Later
- [ ] News, Lobby and other apps with C64 clients
- [ ] A general fujinet-lib backend for the Command Interface
