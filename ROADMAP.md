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
- [ ] Portal (menue.prg) taken apart: how it talks to the WiC64 and loads programs
- [ ] Relay /wic64 route: answers WiC64 requests (legacy "W" and current "R"/"E"), modelled on VICE's WiC64 emulation
- [ ] Relay patches userport code in WiC64 programs as they download (library and hand-written)
- [ ] UCI launcher: checks the Command Interface, fetches the portal through the relay, runs it
- [ ] UCI build of wic64-library (same API), for programs built from source
- [ ] Tested in VICE: WiC64 emulation for expected results, UCI test rig for the UCI build
- [ ] Tested on hardware (C64 Ultimate, U64 Elite II)

## Hub
- [x] README, DEVLOG, ROADMAP
- [ ] Disks in Releases
- [ ] Topics on the hub, relay and forks (fujinet-c64u)

## Later
- [ ] News, Lobby and other apps with C64 clients
- [ ] A general fujinet-lib backend for the Command Interface
