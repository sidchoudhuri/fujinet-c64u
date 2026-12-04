# DEVLOG: FujiNet on the C64 Ultimate

## 2026-12-02
- Fork: sidchoudhuri/fujinet-apps, branch `c64u` (pushed).
- 5 Card Stud: C64U build (`make TARGETS=c64 C64U=1`) with no FujiNet. HTTP is a plain HTTP/1.0 GET over the UCI network target; the url's host is replaced by the server set at startup.
- Startup check: $DF1D ID ($C9/$49) x8, network identify, GET_IPADDR. Messages for Command Interface off (with the C64U and U64/U2+ menu paths), no network target, no IP.
- Server setting (`fcs-server`) and app keys (`*.key`) are files on the boot drive (reuses the upstream emulator-mode app key code).
- Normal C64 build is byte-identical. Needs cc65 from git (2.19 fails on `drawCards`).
- Tested in VICE 3.10.0 with an emulated Command Interface against a local copy of the Go server: tables, join, full hands vs bots, Command Interface off screen. Not yet on real hardware.

## 2026-12-03
- First real-hardware test on a C64 Ultimate (firmware 1.2.1), against the Go server on a Mac: table list, joined AI Room (2 bots), raise/check/bet/call all sent, full hands played and won. Polling about twice a second.
- Relay: sidchoudhuri/fujinet-uci-relay 1.0.0 (Go, stdlib only), forward-proxy style, allowlist of FujiNet hosts. C64U build now sends the full URL + real Host, works direct to a local server and through the relay (both tested in VICE; relay tested against a stand-in HTTPS server for 5card.carr-designs.com).
- Real hardware through the relay on the Mac: C64U at the public server (5card.carr-designs.com), AI Room 4 bots, bets and state all 200, about 60-170 ms per request. (One 400 first: the old disk, which sent only the path.)
- U64 Elite II (firmware 3.15a): works too. Command Interface off screen, menu path (F2 > C64 and Cartridge Settings > Command Interface, confirmed in the open-source firmware's io/c64/c64.cc), try-again after turning it on, and play through the relay.
- Relay 1.1.0 (Docker, Mac launch agent) pushed. Relay 1.2.0 + game: server "host/r" sends /r/scheme/host/path with the relay's Host, for Heroku (routes by Host). Tested in VICE: path form, full-URL form, direct. Not yet deployed to Heroku. Eco hours are shared with Lexi's always-on worker (~744 h of the 1000).
- Heroku relay live at fujinet-relay.m0n.de (CNAME to the Heroku app, DNS only), tested with curl over plain HTTP. Heroku routes a full-URL request line by the URL's host ("No such app"), so the game now sends the path form first and falls back to the full URL on a 404 (direct to a game server). Server field up to 80 chars. Tested in VICE: long Heroku name (path form, played), direct to local server (one 404, then full URL). Relay 1.2.1 + game committed locally.
- Hardware bug found: the Ultimate doesn't answer "00,OK" on a READ_SOCKET with no data yet; stopping on any non-00 status lost every reply (test builds). Fixed: stop only on "01,CONNECTION CLOSED" or Content-Length. 512-byte reads, 400/404 fallback, C64U_DEBUG status line. Works on the U64 through fujinet-relay.m0n.de (Heroku). Heroku Eco: the request that wakes the dyno gets a 503 (H99), and the table screen doesn't retry; R after that sometimes did nothing until restart.
- ISS tracker + APOD: fujinet-apps branch c64u-iss-apod, folder iss-apod/ (ISS tracker C64 code by Thomas Cherryhomes + c64u.c with a streaming sink). Relay 1.3.0 adds /c64/apod (multicolour Koala, Colodore palette, ordered dither) and /c64/apod/text. Tested in VICE with stand-ins for NASA and open-notify. Needs NASA_API_KEY on Heroku.
- ISS tracker and APOD on hardware: map, ISS position, the picture and its text page. Relay 1.3.3 fixes stepping back through days (science.nasa.gov day pages). Relay 1.3.4 fits the picture between a title row and a key row, which the C64 shows in hi-res text above and below the multicolour picture (a raster split). The reverse J before UTC on the map was ctime()'s line feed; removed.
- Fujitzee: new C64 port (it had none), fork of FujiNetWIFI/fujinet-fujitzee, branch c64u. The board is the Atari client's character set in multicolour text mode (its ANTIC mode 4 characters are the C64's multicolour ones) on the MS-DOS 25-row layout; sprites stand in for the Atari's player/missile graphics (the active player's column, the dice cursor). The Atari's sounds on the SID. Network and app keys through the Ultimate (CUSTOM_FUJINET_CALLS). Tested in VICE against the Fujitzee server built from FujiNetWIFI/servers: setup, help, tables, a full turn, bots' turns, menu, quit.
- Hub repo sidchoudhuri/fujinet-c64u: this README, DEVLOG and ROADMAP (moved out of the forks), disks in Releases. Next: Texas Hold'em, Battleship, Blackjack and Fujirkle, each as a fork.

## 2026-12-04
- Forks created: fujinet-fujitzee, fujinet-texasholdem, fujinet-battleship, fujinet-blackjack, fujinet-fujirkle (all level with FujiNet's main). Hub README links them.
