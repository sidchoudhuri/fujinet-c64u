# FujiNet on the C64 Ultimate

FujiNet games and apps for the **Commodore 64 Ultimate** and the
**Ultimate 64** (and a C64 with an Ultimate-II+), with **no FujiNet
hardware**. They go online through the Ultimate's own network, using the
Ultimate Command Interface.

This repo is the hub: what's available, where to get the disks, and how to
set up. The code lives in forks of FujiNet's own repos, so each port can go
back to the FujiNet team as a pull request.

## The programs

| Program | What it is | Code | Disk | Tested |
|---|---|---|---|---|
| **5 Card Stud** | Poker against people and bots | [fujinet-apps](https://github.com/sidchoudhuri/fujinet-apps/tree/c64u/5cardstud) (`c64u`) | `fcs-c64u.d64` | C64 Ultimate, U64 Elite II |
| **ISS tracker and APOD** | Where the International Space Station is now, and NASA's Astronomy Picture of the Day | [fujinet-apps](https://github.com/sidchoudhuri/fujinet-apps/tree/c64u-iss-apod/iss-apod) (`c64u-iss-apod`) | `iss-apod.d64` | Hardware |
| **Fujitzee** | The FujiNet dice game, against people and bots | [fujinet-fujitzee](https://github.com/sidchoudhuri/fujinet-fujitzee/tree/c64u) (`c64u`) | `fujitzee-c64u.d64` | VICE only |
| **Texas Hold'em** | Poker | [fujinet-texasholdem](https://github.com/sidchoudhuri/fujinet-texasholdem/tree/c64u) (`c64u`) | `texasholdem-c64u.d64` | VICE only |
| **Battleship** | Fuji Battleship, up to four players | [fujinet-battleship](https://github.com/sidchoudhuri/fujinet-battleship/tree/c64u) (`c64u`) | `battleship-c64u.d64` | VICE only |
| **Blackjack** | Blackjack against the dealer, up to five players | [fujinet-blackjack](https://github.com/sidchoudhuri/fujinet-blackjack/tree/c64u) (`c64u`) | `blackjack-c64u.d64` | VICE only |
| **Fujirkle** | A push-your-luck dice game, against people and bots | [fujinet-fujirkle](https://github.com/sidchoudhuri/fujinet-fujirkle/tree/c64u) (`c64u`) | `fujirkle-c64u.d64` | VICE only |

The disks are in [Releases](https://github.com/sidchoudhuri/fujinet-c64u/releases).

## WiC64 (in progress)

The same idea for the **WiC64**: running WiC64 programs and the WiC64 portal
on the Ultimate with no WiC64 and no firmware changes. A custom KERNAL (the
UCI WiC64 KERNAL) sends each WiC64 request through the Command Interface to
the relay, which answers it as a WiC64 would. The relay also swaps the
userport code in WiC64 programs for calls into that KERNAL as they download,
so the portal and the programs it loads run as they are. `LOAD"URL"` loads
straight from the web, as on the WiC64 team's KERNAL.

The WiC64 portal from x.wic64.net runs on an Ultimate 64 Elite II this way,
through the relay on Heroku. Crunched (packed) programs aren't patched yet;
see [ROADMAP.md](ROADMAP.md).
Code: the KERNAL in [wic64-library](https://github.com/sidchoudhuri/wic64-library/tree/uci/uci)
(`uci`), a fork of the WiC64 team's library, and the relay's `/wic64` route in
[fujinet-uci-relay](https://github.com/sidchoudhuri/fujinet-uci-relay/tree/wic64) (`wic64`).

## What you need

- A **Commodore 64 Ultimate**, an **Ultimate 64**, or a C64 with an
  **Ultimate-II+**, with its network connected.
- The **Command Interface** turned on:
  - C64 Ultimate: *Memory & ROMs > Command Interface*
  - Ultimate 64 / Ultimate-II+: *F2 > C64 and Cartridge Settings > Command Interface*

  Each program checks for it at startup and shows you where to turn it on.

## The relay

The game servers only take HTTPS, which a C64 can't do, so the programs go
through a small relay that makes the HTTPS request for them.

On first start, each program asks for the server. Type:

```
fujinet-relay.m0n.de
```

It's saved on the disk, so you only type it once. Press **S** at the startup
screen to change it.

The public relay sleeps when nobody uses it, and answers the first request
after a while with 503 while it wakes up. Every program asks again, up to 5
more times, 3 seconds apart, so the first screen may take a few seconds
longer.

You can also run your own relay on a Mac, in Docker or on Heroku:
[fujinet-uci-relay](https://github.com/sidchoudhuri/fujinet-uci-relay).

## How it works

A C64 with a FujiNet gets online through the FujiNet. On the Ultimate, the
Command Interface's network target does that job instead: it opens TCP
connections for the C64 through registers at `$DF1C`-`$DF1F`. The ports
replace each program's FujiNet calls with plain HTTP over that connection,
and keep their settings in small files on the disk they were loaded from.
The game code itself stays the FujiNet team's.

## Repos

- [fujinet-uci-relay](https://github.com/sidchoudhuri/fujinet-uci-relay): the relay
- [fujinet-apps](https://github.com/sidchoudhuri/fujinet-apps): 5 Card Stud, ISS tracker and APOD
- [fujinet-fujitzee](https://github.com/sidchoudhuri/fujinet-fujitzee), [fujinet-texasholdem](https://github.com/sidchoudhuri/fujinet-texasholdem),
  [fujinet-battleship](https://github.com/sidchoudhuri/fujinet-battleship), [fujinet-blackjack](https://github.com/sidchoudhuri/fujinet-blackjack),
  [fujinet-fujirkle](https://github.com/sidchoudhuri/fujinet-fujirkle): forks of FujiNet's game repos, each
  with its work on a `c64u` branch
- [wic64-library](https://github.com/sidchoudhuri/wic64-library): fork of the
  WiC64 team's library, with the UCI WiC64 KERNAL on a `uci` branch

See [DEVLOG.md](DEVLOG.md) for what's been done and [ROADMAP.md](ROADMAP.md)
for what's next.

## Credits

The games and apps are by the [FujiNet](https://fujinet.online) team
([FujiNetWIFI](https://github.com/FujiNetWIFI)) and its contributors,
including 5 Card Stud by Eric Carr, which the other card and dice games build
on, Blackjack by Rich Stephens, and the ISS tracker by Thomas Cherryhomes. Each fork's README has its
full credits. The WiC64 library and portal are by the
[WiC64 team](https://github.com/WiC64-Team). The C64
Ultimate ports, the APOD viewer and the relay are by Sid Choudhuri (m0nde).

## License

GNU GPL v3, like FujiNet's code. See [LICENSE](LICENSE).
