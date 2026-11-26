# ServerGuard

Moderation toolkit + CoreProtect-style logging, lookup and rollback for **Paper 26.3** (Java 25).
Single jar, SQLite storage, no other plugins required.

## Build
Requirements: JDK 25 and Gradle 9.1+ (Gradle must be new enough to run on Java 25).

    gradle build

The jar ends up in `build/libs/ServerGuard-1.0.0.jar`. Drop it into `plugins/` and restart.
On first start the server downloads the SQLite driver (declared via `libraries:` in plugin.yml), so it needs internet once.
If the build can't resolve the Paper API, pin an exact version in `build.gradle.kts`
(see https://repo.papermc.io/service/rest/repository/browse/maven-public/io/papermc/paper/paper-api/).

## Logging (everything is stored with time, player, world, x/y/z)
Blocks broken/placed, explosions (TNT credited to the igniter), fire burn, bucket use, signs, mob/player kills,
player deaths (with death message), chat (incl. muted/blocked messages), commands (passwords hidden),
joins/quits (+IP), item drops, optional pickups, container add/remove (chests, barrels, furnaces, hoppers, ...), optional teleports.
Toggle each in `config.yml` -> `logging:`.

## /guard (aliases /sg, /co)
    /guard lookup u:Steve t:3d a:break r:20     search the log
    /guard inspect                              toggle inspector: left-click = block history, right-click = placement side
    /guard rollback u:Griefer t:2h r:50         undo block changes
    /guard restore  u:Griefer t:2h r:50         redo them
    /guard purge t:30d                          delete old data (min 1d)
    /guard page <n> | reload | help

Params: `u:` users (comma list) - `t:` time (30m 2h 7d 1w) - `r:` radius or `global` - `a:` actions - `b:` block/entity/item - `w:` world
Actions: break place explode burn bucket kill death chat command sign session item container teleport block
Click a result line to teleport to it.

## Moderation
    /ban <player> [duration|perm] [reason]     /unban <player>
    /mute <player> [duration|perm] [reason]    /unmute <player>
    /kick <player> [reason]
    /warn <player> <reason>                    auto-ban after N warnings (config)
    /warnings <player>   /punishments <player>
    /freeze <player>     /vanish (/v)          /invsee <player>
    /sc [message] (staff chat, toggle with no args)   /clearchat (/cc)   /alts <player>
Bans/mutes are stored in the DB, survive restarts, and temporary ones expire automatically.
Give `serverguard.exempt` to staff who must not be punishable. Full permission list is in `plugin.yml`.

## Known limitations (be aware before relying on it)
- Rollback/restore covers block changes only (break, place, explode, burn, bucket). It does NOT restore container contents,
  entities, or tile-entity data such as sign text; container and item actions are logged and searchable, not reversible.
- Not tracked: liquid/lava flow, pistons, falling blocks, enderman/ravager block changes, crop growth, hopper transfers.
- Multi-block structures (doors, beds, tall plants) are logged per block the event reports.
- Mutes are held in memory after login; a mute issued while the target is offline applies at their next login.
- This was written against the Paper 26.3 API but not compiled or run on a live server here - test on a staging copy first.
