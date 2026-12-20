<img src="https://elytrium.net/src/img/elytrium.webp" alt="Elytrium" align="right">

# LimboFilter

[![Join our Discord](https://img.shields.io/discord/775778822334709780.svg?logo=discord&label=Discord)](https://ely.su/discord)
![Modrinth Game Versions](https://img.shields.io/modrinth/game-versions/6zIy0zBK?logo=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAAIkAAAA8CAMAAABl%2FWk9AAABAlBMVEUAAAAApcwAqM4Apc4Ap88Apc4Apc4AqM0Aps0Ap84Apc0ApswApc4Aps0Ap80Aps4Ap80Aps0Ap84Aps0Aps4Aps0EqdAHrNMKrtQNsdcRtNoVttwWtt0buuAbuuAbuuAauuAbuuEauuAbu%2BAbuuAbuuEbu%2BAbuuEau%2BAbuuAbuuEau%2BEauuAbuuAbueAbuuAau%2BEbuuAauuAauuAbuuEauuEau%2BAbuuAau%2BEbu%2BAWtt0bvOAau%2BEZuOEYt94cvOEUtt8YudsVsdYAn90A%2F%2F8CqM8Ap84Bp84Aps0Ap80Aps0Aps0Aps0auuAauuAbuuAbuuAauuAauuAbuuAAps0buuCTPBtaAAAAVHRSTlMAIhwzOj5ESk1aZnB3f4iTnKWqrrW7xMDCxdDa3%2BDc2tbMxcC8uLOvp6KflpCHgXl1b15ZVE5EQDovKSQhHRcRDAgFAgHL1Nne5e30%2FPj08e3q5vwu6%2BLEAAADTUlEQVR42sXXhXLDPAzAcY2ZGcrMzAzjYhK9%2F6N8YA8zW62Xwu9gvOp6yt8JTKmSjXnHA18Jlqn63xAj5IbLGqWWi%2FvH%2BJ2jufwh3oUXPYSGMmlYjFLcN0aRkc%2BJzKACi5DUUSzQBMj22aeuNsxfUTaIjS1qBJkozF3XRS9HBrkczFsGJVwd9vMEcqMazFfLhhIF9vO2Hd%2B5T05n4GAVJJIoEQAmhZ%2BujFl4lYxSH6KYXmY%2Fb4y%2BfevBmIVDEIqiRFTw8%2FGrMQMnIFLuo9iwzg%2FCnz%2B%2F7RnW7YFIACWSwASRm%2BGqXLZAoIASthaPHprojwbh7Xh%2Fkr3NtlrUMsC40UwjVuW1DH%2BVlkaty36exd9uDKn9OUStyKPmQBN6VbbgrxIToybSf5rle0JHrV%2F5iJrQ%2FZtsT1bgbyJTRU1lVd6OdoV23kdc2dnoqkRNa3xETebSUNRjNdvrGcaFoCZ%2BFBsVP6ImNXhRHmUVYKVnWiYyarozVgemioRrQ9U2wA775BxMOr%2Bj5gimCk34kELCnaFqDWCdfXJER80eTLIhvokh4dZQwt%2BJ7jm%2FvoRR40PkG3R%2F6ZXtPV5McrbXZqXcOz1aEUdtGONDiNQHKHXPdo97WQPOStSGJeUCcw%2BzSPz3aEXgt2atBVzHO82W9NpgCX8ATpiGKKaCDh37%2FjIwdQ2F9B8HTx0s4Tvg%2Bz5EyKnjuyFvWzevTxH7Q7DEh0yyYx6C0%2BrAxKYJ7PHGyh%2B1AKDUR8bm5UOYefnjX9tN3J9Y1ztpAiSRlgCmNkKz8ZsxO0cAXT%2BS9CIwOSpq1r3wC4NkawATIaJm3TM7i3Uk%2Bbt8VVzyqFl38H5h0FLAVIaSqFn3fNDmDfUgqV8CJiOJGu14pQNTq42QZG8CE5JEjXIKXVCQQ1oQmKZN%2Fa5xU%2FkgpKWBSapHbQPUtF1IGpT5pqhH7QgUVYZIcrZ4U5Sj1ttvgZo00vxN6KZ1ZO6UotZ7NnvYbwMhjLSBxza7qJ0AoelEwqyjVgdCaYAEMmrqykBJ4VRuZpH3DpACOIXB6wwGWQNaw4YT9dOblq21YJJiH0maP1GDxUigzMgdy9VhcTo%2B%2FG3ojqbLsGh1jRhisQp95Ma%2BWK4Gy1T0DLQlDPEv1X2Xr4VYWO8AAAAASUVORK5CYII%3D)
![Modrinth Downloads](https://img.shields.io/modrinth/dt/6zIy0zBK?logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB3aWR0aD0iNTEyIiBoZWlnaHQ9IjUxNCIgdmlld0JveD0iMCAwIDUxMiA1MTQiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI%2BCiAgPHBhdGggZmlsbC1ydWxlPSJldmVub2RkIiBjbGlwLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik01MDMuMTYgMzIzLjU2QzUxNC41NSAyODEuNDcgNTE1LjMyIDIzNS45MSA1MDMuMiAxOTAuNzZDNDY2LjU3IDU0LjIyOTkgMzI2LjA0IC0yNi44MDAxIDE4OS4zMyA5Ljc3OTkxQzgzLjgxMDEgMzguMDE5OSAxMS4zODk5IDEyOC4wNyAwLjY4OTk0MSAyMzAuNDdINDMuOTlDNTQuMjkgMTQ3LjMzIDExMy43NCA3NC43Mjk4IDE5OS43NSA1MS43MDk4QzMwNi4wNSAyMy4yNTk4IDQxNS4xMyA4MC42Njk5IDQ1My4xNyAxODEuMzhMNDExLjAzIDE5Mi42NUMzOTEuNjQgMTQ1LjggMzUyLjU3IDExMS40NSAzMDYuMyA5Ni44MTk4TDI5OC41NiAxNDAuNjZDMzM1LjA5IDE1NC4xMyAzNjQuNzIgMTg0LjUgMzc1LjU2IDIyNC45MUMzOTEuMzYgMjgzLjggMzYxLjk0IDM0NC4xNCAzMDguNTYgMzY5LjE3TDMyMC4wOSA0MTIuMTZDMzkwLjI1IDM4My4yMSA0MzIuNCAzMTAuMyA0MjIuNDMgMjM1LjE0TDQ2NC40MSAyMjMuOTFDNDY4LjkxIDI1Mi42MiA0NjcuMzUgMjgxLjE2IDQ2MC41NSAzMDguMDdMNTAzLjE2IDMyMy41NloiIGZpbGw9IiMxYmQ5NmEiLz4KICA8cGF0aCBkPSJNMzIxLjk5IDUwNC4yMkMxODUuMjcgNTQwLjggNDQuNzUwMSA0NTkuNzcgOC4xMTAxMSAzMjMuMjRDMy44NDAxMSAzMDcuMzEgMS4xNyAyOTEuMzMgMCAyNzUuNDZINDMuMjdDNDQuMzYgMjg3LjM3IDQ2LjQ2OTkgMjk5LjM1IDQ5LjY3OTkgMzExLjI5QzUzLjAzOTkgMzIzLjggNTcuNDUgMzM1Ljc1IDYyLjc5IDM0Ny4wN0wxMDEuMzggMzIzLjkyQzk4LjEyOTkgMzE2LjQyIDk1LjM5IDMwOC42IDkzLjIxIDMwMC40N0M2OS4xNyAyMTAuODcgMTIyLjQxIDExOC43NyAyMTIuMTMgOTQuNzYwMUMyMjkuMTMgOTAuMjEwMSAyNDYuMjMgODguNDQwMSAyNjIuOTMgODkuMTUwMUwyNTUuMTkgMTMzQzI0NC43MyAxMzMuMDUgMjM0LjExIDEzNC40MiAyMjMuNTMgMTM3LjI1QzE1Ny4zMSAxNTQuOTggMTE4LjAxIDIyMi45NSAxMzUuNzUgMjg5LjA5QzEzNi44NSAyOTMuMTYgMTM4LjEzIDI5Ny4xMyAxMzkuNTkgMzAwLjk5TDE4OC45NCAyNzEuMzhMMTc0LjA3IDIzMS45NUwyMjAuNjcgMTg0LjA4TDI3OS41NyAxNzEuMzlMMjk2LjYyIDE5Mi4zOEwyNjkuNDcgMjE5Ljg4TDI0NS43OSAyMjcuMzNMMjI4Ljg3IDI0NC43MkwyMzcuMTYgMjY3Ljc5QzIzNy4xNiAyNjcuNzkgMjUzLjk1IDI4NS42MyAyNTMuOTggMjg1LjY0TDI3Ny43IDI3OS4zM0wyOTQuNTggMjYwLjc5TDMzMS40NCAyNDkuMTJMMzQyLjQyIDI3My44MkwzMDQuMzkgMzIwLjQ1TDI0MC42NiAzNDAuNjNMMjEyLjA4IDMwOC44MUwxNjIuMjYgMzM4LjdDMTg3LjggMzY3Ljc4IDIyNi4yIDM4My45MyAyNjYuMDEgMzgwLjU2TDI3Ny41NCA0MjMuNTVDMjE4LjEzIDQzMS40MSAxNjAuMSA0MDYuODIgMTI0LjA1IDM2MS42NEw4NS42Mzk5IDM4NC42OEMxMzYuMjUgNDUxLjE3IDIyMy44NCA0ODQuMTEgMzA5LjYxIDQ2MS4xNkMzNzEuMzUgNDQ0LjY0IDQxOS40IDQwMi41NiA0NDUuNDIgMzQ5LjM4TDQ4OC4wNiAzNjQuODhDNDU3LjE3IDQzMS4xNiAzOTguMjIgNDgzLjgyIDMyMS45OSA1MDQuMjJaIiBmaWxsPSIjMWJkOTZhIi8%2BCjwvc3ZnPg%3D%3D)
[![Proxy Stats](https://img.shields.io/bstats/servers/13699?logo=minecraft&label=Servers)](https://bstats.org/plugin/velocity/LimboFilter/13699)
[![Proxy Stats](https://img.shields.io/bstats/players/13699?logo=minecraft&label=Players)](https://bstats.org/plugin/velocity/LimboFilter/13699)

Most powerful bot filtering solution for Minecraft proxies. Built with LimboAPI. \
[Modrinth](https://modrinth.com/plugin/limbofilter) \
[Описание и обсуждение на русском языке (spigotmc.ru)](https://spigotmc.ru/resources/limboapi-limboauth-limbofilter-virtualnye-servera-dlja-velocity.715/) \
[Описание и обсуждение на русском языке (rubukkit.org)](http://rubukkit.org/threads/limboapi-limboauth-limbofilter-virtualnye-servera-dlja-velocity.177904/)

Test server: [``ely.su``](https://hotmc.ru/minecraft-server-203216)

## RusCrafting hardened fork

Version `1.2.0-ruscrafting.24` keeps the fork aligned with upstream Minecraft
26.3 / Velocity 4.x support and adds two independent checks on top of upstream
LimboFilter:

- per-session randomized physics programs with teleport nonces, bounded
  skipped-tick envelopes, randomized collision platforms, and optional
  horizontal/vertical impulse checks on Minecraft 1.21.2+;
- single-use map CAPTCHAs from `TEXT`, `ARITHMETIC`, `MARKED_GLYPHS`,
  `ITEM_SEQUENCE`, and `MEMORY_GRID` families, generated asynchronously into a bounded heap-backed
  pool. `ITEM_SEQUENCE` shows three ordered targets above six randomized
  objects on a 3x3 item-frame wall and validates real entity interaction
  packets instead of chat text. `MEMORY_GRID` shows a numbered route on the
  same wall, then teleports the player to a matching colored 3x3 floor and
  validates grounded movement through the remembered cells.

The adaptive verifier has three modes:

- `OFF`: use the upstream falling check only;
- `SHADOW`: run the randomized program, record its terminal result when debug
  logging is enabled, then preserve the upstream falling-check decision;
- `ENFORCE`: require the randomized program to pass.

`SHADOW` is the default. Geyser connections always keep the legacy/CAPTCHA
path because Bedrock movement is not evaluated with Java physics. Before using
`ENFORCE`, test the real client and ViaVersion matrix used by the proxy.

The generated configuration contains:

```yaml
adaptive-verification:
  mode: SHADOW
  # These Java usernames use ENFORCE while everyone else keeps mode above.
  test-usernames: [YourTestPlayer]
  # These Java usernames use ENFORCE and must then solve a CAPTCHA.
  full-test-usernames: [YourFullPipelineTestPlayer]
  # Bounded packet/check tracing for explicitly allowlisted test players.
  packet-debug: false
  packet-debug-usernames: []
  packet-debug-max-events: 256
  packet-debug-max-millis: 600000
  max-packet-gap-ticks: 4
  max-samples-per-phase: 160
  max-session-millis: 12000
  phases-per-session: 3
  impulse-enabled: true
  position-tolerance: 0.035
  collision-tolerance: 0.0625

one-time-captcha:
  enabled: true
  pool-size: 128
  refill-low-water-mark: 32
  generator-threads: 1
  memory-grid-preview-millis: 8000
  memory-grid-test-usernames: [YourMemoryGridTestPlayer]
  memory-grid-test-pool-size: 16
  families: [TEXT, ARITHMETIC, MARKED_GLYPHS, ITEM_SEQUENCE]
```

`test-usernames` is case-insensitive. It is intended for a real-client pilot:
with global `mode: OFF` or `mode: SHADOW`, only the listed Java usernames are
forced through `ENFORCE`. An empty list disables the override. Geyser and
`ONLY_CAPTCHA` connections still stay on their compatibility paths.

`full-test-usernames` is also case-insensitive and is intended for an isolated
end-to-end pilot. A listed Java username is forced through adaptive `ENFORCE`
and then `CAPTCHA_POSITION`, including when the current CPS-selected Java check
would normally omit CAPTCHA. The full-pipeline override also bypasses the
verified-player cache and CPS/online-mode bypasses so every Java connection can
be tested repeatedly. Geyser connections retain their compatibility path.

`packet-debug` records every decoded client↔proxy packet event after Velocity
knows the username, plus Limbo callbacks, state transitions, and adaptive
matcher decisions, only for `packet-debug-usernames`. It follows the same
client connection through auth, Limbo, and backend handoffs. The initial
handshake and login-name packet happen before the username is available and
are therefore not included. Event and time budgets prevent unbounded log
growth. Reloading with `packet-debug: false` or removing the username stops the
connection trace on its next packet. Packet payloads, chat contents, commands,
passwords, tokens, UUIDs, IP addresses, and CAPTCHA answers are never logged;
the connection trace records only direction, timing, protocol state, Java
packet type, and a readable byte count when available.

Captcha family names are normalized after YAML loading so the generated string
list is validated and converted before the captcha pool consumes it.

`ITEM_SEQUENCE` uses the existing `framed-captcha.coords` as the anchor for its
fixed 3x3 wall even when normal framed CAPTCHA mode is disabled. The top row is
instruction-only; the six lower frames are selectable. Duplicate packets for
the last selected frame are ignored to tolerate main/off-hand client echoes,
while another selectable frame fails the current attempt immediately.

`MEMORY_GRID` puts the player directly on a frozen start pad in front of a real
colored-wool grid, with the numbered route visible above its far edge. After the
bounded reading delay, normal walking abilities are restored and the player is
reset to the start position. The challenge
requires the teleport nonce and grounded movement through the three adjacent
cells in order; chat, item-frame clicks, duplicate positions, and movement
outside the grid cannot complete it. Its dedicated bounded pool is served only
to `memory-grid-test-usernames`, so an experimental physical CAPTCHA can be
piloted without changing the CAPTCHA family used for other players.

Adaptive sessions preload the real collision-platform chunks before waiting
for movement. Minecraft 1.20.3+ first receives a temporary out-of-height anchor
so the vanilla `WaitingForPlayerChunk` tracker can close without its 30-second
fallback, then starts the real randomized challenge. A bounded startup window
accepts the duplicate initial-position echoes
that vanilla sends before its first physics tick, without allowing a client to
remain frozen past the configured packet-gap bound. The first impulse tick
applies the server-provided delta before gravity and drag, matching the vanilla
client update order. That first impulse response remains strict; subsequent
ticks use a bounded horizontal-control envelope and rebase accepted single-tick
motion so normal player input and small client drift do not accumulate into a
false rejection.

The loading anchor also has a separate bounded movement tail before the first
challenge teleport confirmation. This absorbs vanilla movement already queued
for the out-of-height anchor without weakening the nonce or trajectory checks;
sessions that do not use the loading anchor remain strict.

Keep `captcha-generator.prepare-captcha-packets: false` while the one-time pool
is enabled. Reload fails fast if this invariant or any resource bound is
invalid; this prevents the prepared Netty-buffer memory amplification that the
fork is specifically designed to avoid.

The regression suite compares 10,000 deterministic randomized programs with a
fixed Sonar-style fall-only responder and requires at least 99% rejection. This
is a defined replay baseline, not a claim about 99% of all real attacks.

Build and verify on Java 25.

```bash
./gradlew check shadowJar
```

CI starts the packaged plugin on Velocity with LimboAPI. It checks Minecraft 26.3
status responses and the reload command before and after a clean restart.
The smoke test does not log in a player.

The detailed independent design and rollout boundaries are documented in
[`docs/superpowers/specs/2026-08-21-adaptive-verification-design.md`](docs/superpowers/specs/2026-08-21-adaptive-verification-design.md).

## See also

- [LimboAuth](https://github.com/Elytrium/LimboAuth) - Auth System built in virtual server (Limbo). Uses [BCrypt](https://en.wikipedia.org/wiki/Bcrypt), has [TOTP](https://en.wikipedia.org/wiki/Time-based_one-time_password) [2FA](https://en.wikipedia.org/wiki/Help:Two-factor_authentication) feature. Supports literally any database due to [OrmLite](https://ormlite.com).
- [LimboAPI](https://github.com/Elytrium/LimboAPI) - Library for sending players to virtual servers (called limbo)

## Features of LimboFilter

- Highly customizable [CAPTCHA's](https://en.wikipedia.org/wiki/CAPTCHA) - change fonts, backplates, colors, alphabet-pattern, length;
- Client settings and [brand](https://wiki.vg/Plugin_channels#minecraft:brand) checking;
- Highly customisable config - you can change all the messages the plugin sends;
- Ability to partially disable protection on low-loads of [proxy](https://en.wikipedia.org/wiki/Proxy_server);
- Ability to prepare [raw packets](https://en.wikipedia.org/wiki/Network_packet) to reduce [CPU](https://en.wikipedia.org/wiki/Central_processing_unit) usage;
- Fast [MCEdit](https://www.mcedit.net/about.html)/[StructureBlock](https://minecraft.fandom.com/wiki/Structure_Block) schematic world loading for [CAPTCHA](https://en.wikipedia.org/wiki/CAPTCHA) checking;
- And more...

## Commands and permissions

### Admin

- ***limbofilter.commands.sendfilter* | /sendfilter** - Send Player to Filter Command
- ***limbofilter.admin.stats* | /lfilter stats** - Plugin Statistics Command
- ***limbofilter.admin.reload* | /lfilter reload** - Reload Plugin Command
- ***limbofilter.admin.***\* - Gives All Admin Permissions

## LimboFilter /vs/ popular antibot solutions:

Test server: i7-3770 (4c/8t 3.4GHz) Dedicated server, Ubuntu Server 20.04, OpenJDK 11, 16GB DDR3 1600MHz RAM, 4GB RAM is allocated to proxy. \
Attack: Motd + Join bot attack (100k joins per seconds, 1.17 Protocol)

| Proxy server                            | Info                                        | Boot time | % CPU on attack |
|-----------------------------------------|---------------------------------------------|-----------|-----------------|
| Velocity                                | LimboFilter + LimboAuth Online/Offline Mode | 2 sec     | 20%             |
| Velocity                                | LimboFilter + Offline Mode                  | 2 sec     | 20%             |
| Leymooo's BungeeCord BotFilter          | JPremium Online/Offline Mode                | 8 sec     | 95%             |
| Leymooo's BungeeCord BotFilter          | Offline Mode                                | 8 sec     | 40%             |
| yooniks' BungeeCord Aegis Escanor 1.3.1 | Offline Mode                                | 10 sec    | 20%             |
| yooniks' BungeeCord Aegis 9.2.1         | Offline Mode                                | 10 sec    | 100% (xd)       |
| Velocity                                | JPremium Online/Offline Mode                | 2 sec     | 95%             |
| Velocity                                | BotSentry 9.2 + Online Mode                 | 2 sec     | 70%             |
| Velocity                                | Online Mode                                 | 2 sec     | 70%             |
| Velocity                                | Offline Mode                                | 2 sec     | 55%             |

## Donation

Your donations are really appreciated. Donations wallets/links/cards:

- MasterCard Debit Card (Tinkoff Bank): ``5536 9140 0599 1975``
- Qiwi Wallet: ``PFORG`` or [this link](https://my.qiwi.com/form/Petr-YSpyiLt9c6)
- YooMoney Wallet: ``4100 1721 8467 044`` or [this link](https://yoomoney.ru/quickpay/shop-widget?writer=seller&targets=Donation&targets-hint=&default-sum=&button-text=11&payment-type-choice=on&mobile-payment-type-choice=on&hint=&successURL=&quickpay=shop&account=410017218467044)
- Monero (XMR): 86VQyCz68ApebfFgrzRFAuYLdvd3qG8iT9RHcru9moQkJR9W2Q89Gt3ecFQcFu6wncGwGJsMS9E8Bfr9brztBNbX7Q2rfYS
