# Changelog

***English** · [Deutsch](CHANGELOG.de.md)*

What has changed in SkyRelay, newest first. The numbers refer to the pull
requests on GitHub.

## Unreleased

### New

- **`skyrelay-heartbeat.py --status` names instaloader too**, below neonize: `instaloader 4.16.1  ·  PyPI: instaloader 4.16.1`. If a state from git is installed, its origin is shown as in the feed's log (`instaloader 4.16 from https://github.com/… @ 3e4d5ac0ec`). Feed and heartbeat now read that from the same function in `skyrelay_health.py`.

## 30 November 2026

### Fixed

- **The Instagram feed logs in without a workaround.** Since 2 November 2026 Instagram answers logged-in sessions on `graphql/query` with `feedback_required`, instaloader 4.16 included ([instaloader#2792](https://github.com/instaloader/instaloader/issues/2792)). instaloader 4.16.1 of 29 November 2026 contains the fix from [instaloader#2795](https://github.com/instaloader/instaloader/pull/2795): post and profile queries go to `api/graphql`, and the login check is repaired. `requirements.txt` now pins `instaloader==4.16.1`.
  - For a logged-in session the code is the same as on `beta` (commit `3e4d5ac0ec`). That one also had a new query for reels, which 4.16.1 lacks. SkyRelay does not need it: the feed reads the ordinary stream of posts, and reels still arrive in it.
  - New in 4.16.1 is fetching posts without logging in. SkyRelay does not use it.
  - The feed now warns that the version is too old below 4.16.1 rather than below 4.16.
- So `beta` needs no workaround any more. Tested on the Pi via `develop` (see below), then `develop` merged into `beta`; the git pin and `BETA.md`/`BETA.de.md` are gone from there.

### New

- **`SKYRELAY_REPLAY=N` in the feed too**, as in the ticker: it processes the latest N posts, including those already on Bluesky. Together with `SKYRELAY_DRY_RUN=1` that checks the whole way from Instagram without publishing anything, even when nothing new has appeared: `SKYRELAY_REPLAY=5 SKYRELAY_DRY_RUN=1 venv/bin/python skyrelay-feed.py`. Without a dry run the posts really are published again; the list of posts carried over only gains what it lacks. The log then reads `[REPLAY] Processing: …` and at the end `REPLAY finished: N post(s) processed.`
  - Checked against a fake Instagram and Bluesky: a dry run publishes nothing and leaves the list alone; a real run publishes again, adds only what is missing, and the following normal run posts nothing twice; an invalid value stops with a hint.
  - One test tool for ticker and feed (searching for a video or a carousel on purpose, as `skyrelay-testlauf.py` does for the channel) needs the feed taken apart into functions and comes later as a project of its own.

### Docs

- **Branches** (`CONTRIBUTING.md`): `develop` → `beta` → `main`. `develop` is development and internal testing (the Pi runs it), `beta` the pre-release for the community, `main` the final version. The Pi switches as needed and can always go back to the stable version with `git checkout main && ./update.sh`. A workaround for an unreleased fix is tried on `develop`; whether it goes to `beta` depends on how severe the problem is, and it never goes to `main`. After a release, `develop` and `beta` are fast-forwarded to `main`.
- READMEs: pinned posts count towards `posts_to_check` and `SKYRELAY_REPLAY`, because Instagram returns them first. On the Pi, `posts_to_check = 5` with two pinned posts checked only the three newest.

### Checked (30 November 2026, without an Instagram session)

- The code of 4.16.1 compared with the beta state `3e4d5ac0ec` and with PR #2795: identical when logged in, differences only for reels and without logging in (see above).
- Everything the feed calls in instaloader exists in 4.16.1 with an unchanged signature.
- The feed starts with 4.16.1 in a dry run, says `Using instaloader 4.16.1.` and does not warn. With 4.16 from PyPI it warns.
- Switching as `update.sh` does: from the git state to 4.16.1, and back to the git state with the `requirements.txt` of `beta`.
- `tools/check_language.py` and `tools/pruefe_aufrufe.py` find nothing.

### Checked on the Pi (30 November 2026, via `develop`)

- `Using instaloader 4.16.1.`, session loaded, profile fetched, no `feedback_required`.
- `SKYRELAY_REPLAY=5 SKYRELAY_DRY_RUN=1`: a single image and four carousels of 4, 10, 11 and 4 images downloaded, with caption, split into up to 4 posts.

### Open

- A video or reel; none was among the five posts. The next real post shows it, or `SKYRELAY_REPLAY=12 SKYRELAY_DRY_RUN=1`.

### Notes on updating

1. On the Pi, switch from `beta` to `develop`: `git fetch origin && git checkout develop && ./update.sh`. pip replaces the git state by itself, because 4.16.1 has a higher number.
2. Check before cron asks again: at start the log reads `Using instaloader 4.16.1.` Then `SKYRELAY_REPLAY=5 SKYRELAY_DRY_RUN=1 venv/bin/python skyrelay-feed.py` (with `~/.skyrelay.env` loaded) must find and download the posts.
3. If `feedback_required` comes back: `git checkout beta && ./update.sh`. `tools/pakete_angleichen.py` brings the git state back on the way.
4. On success, merge `develop` into `beta`; the Pi stays on `develop`. Done on 30 November.

## 21 November 2026

### Changed

- **neonize 0.12.4 instead of 0.5.2.** It brings whatsmeow from 16.11.2026 (client 2.3000.1054751086 instead of 2.3000.1047769893). That is a precaution: WhatsApp turns old client versions away after a few months, as it did with 0.4.3.post0 on 7 November. The interfaces the ticker uses are unchanged. 0.11.0 to 0.12.4 all carry the same whatsmeow.
  - `protobuf>=7.36.0`: the wheels of 0.12.4 are built against it, an older protobuf fails at import with a `VersionError`.
  - New dependencies are `cryptography` and `pycryptodome`; pip installs them by itself.
  - The session's database schema goes from v15 to v16. Back up `skyrelay_session.sqlite3` before switching. According to whatsmeow, 0.5.2 can still read the new schema.
- **Replay and catch-up skip empty messages straight away.** An edited or deleted channel post leaves an invisible message without content behind. Since neonize 0.5.2 a history fetch returns it as an empty entry instead of crashing (neonize#210/#211). The ticker now skips it before logging in to Bluesky, so `SKYRELAY_REPLAY=N` can play through fewer than `N` posts.
- **`skyrelay-testlauf.py`** searches from the newest message by default; `--before` is no longer needed.
- **The ticker's log is English throughout now**, like those of the feed and the heartbeat. About 45 lines were still German, such as `Würde posten`, `Video geladen`, `Kanal-Nachricht mit ServerID` or `Fehler beim Reposten`. Searching the log for them now finds `Would post`, `Video downloaded`, `Channel message with server ID` and `Reposting failed`. Posts and the bio's status line stay as configured.
- **The raw preview in the log only for the unknown.** An image, video, sticker or voice message without a caption wrote the whole message into the log as bytes, checksums and `mediaKey` included. Now the preview comes only when a message has neither text nor a known kind of medium, a poll for instance.
- **The setup assistant in English without German leftovers.** With `language = en`, a good 20 texts stayed German because they bypassed the translation: headings such as "Zusammenfassung" and "Ohne Spielplan", questions such as "Statuszeile verwenden?", messages such as `✗ Abruf fehlgeschlagen` and `✓ Geschrieben`, the closing overview, the example handles and `[J/n]` (now `[Y/n]`).
- **The suggested leagues appear in the configured language.** The list was translated at import, before the language was set, and so always stayed German although the catalogue had the translations.

### New

- **`tools/check_language.py`** finds what bypasses the translation: German text in code, comments and logs (A), interface text of the assistant without `_()` (B), and `_()` that runs at import (C). Exit code 0 as long as nothing is found. Intentional German is marked with `# lang: de`. It reports 43 spots in the ticker as it was before [#44](https://github.com/Vijabei/SkyRelay/pull/44), and 79 in the assistant as it was before these changes. The tool is English, as all scripts are to be.

### Removed

- **The second download of voice messages without the `mediaKey`.** whatsmeow tried to decrypt channel voice messages because of their `mediaKey` and failed with `invalid media hmac`; SkyRelay then downloaded once more without the key. Since whatsmeow#1229 (in neonize 0.5.2 and later) whatsmeow ignores such a key itself. If a voice message now fails with `invalid media hmac` after all, please report it.
- The issue drafts `ISSUE-DRAFT-neonize-newsletter-panic.md` and `ISSUE-DRAFT-whatsmeow-newsletter-audio-hmac.md`. Both were filed, and both bugs are fixed upstream: neonize#210/#211 and whatsmeow#1229.

### Docs

- READMEs and cheat sheets: no more warning about the crash in replay and catch-up, the pin is now 0.12.4, and after a failed switch restore the backed-up session file first.
- `UPGRADE-TEST.md` is now the checklist for this switch. The result of 8 August is kept in it.
- **Branches** (`CONTRIBUTING.md`): `develop` is the development branch, and pull requests go there. `beta` is the workaround branch: `develop` plus workarounds for dependencies whose fix is not released yet, instaloader at the moment. The Pi runs it; what has proved itself goes from `develop` to `main`. A new workaround is one more commit on `beta`, not a new branch.
- Comments and docstrings in the setup assistant are English.

### Notes on updating

1. Tried on the Pi first through the short-lived branch `develop` (`beta` plus this switch), checklist and result in `UPGRADE-TEST.md`: everything passed on 21 November, the voice message included. Do not update right before a matchday.
2. Before switching: `cp ~/SkyRelay/skyrelay_session.sqlite3 ~/skyrelay_session_052.sqlite3.bak`
3. After the merge `beta` is brought up to `main`, the Pi goes back to `beta` with `git checkout beta && git pull && ./update.sh`, and `develop` is deleted.

## 9 November 2026

### Fixed

- **False alarms during the feed's night rest** ([#41](https://github.com/Vijabei/SkyRelay/pull/41)). If the feed runs only by day (say `3 7-23 * * *`), the heartbeat reported "has not run for 3 hours" at 2 a.m. and the all-clear at 7. The resting hours no longer count towards `feed_stale_hours`. They come from `[heartbeat] feed_hours` or, when that is empty, from your own crontab entry for `skyrelay-feed.py`. Only a gap of at least three hours counts as rest, so a schedule like `*/2` does not invent one. `--status` shows what applies. A real outage is still reported: if the feed last ran at 23:03, the message comes at about 9:06.

### Notes

- **If the heartbeat itself rests at night,** the pings to healthchecks.io stop, and the false alarm comes from there. SkyRelay cannot catch that: set the check on healthchecks.io to the schedule type "Cron", with the expression from the crontab and the time zone `Europe/Berlin`. If the heartbeat runs around the clock (`*/15 * * * *`), there is nothing to do.
- **The `beta` branch is on the state of `main`** and still differs only by the instaloader fix (see 8 November).

## 8 November 2026

### Fixed

- **Posts over 300 graphemes** ([#39](https://github.com/Vijabei/SkyRelay/pull/39)). Splitting a long text could swing between one post and two. A text that fits as the first of two posts but not as the only one (the hashtags go on that one) ended up as a single post measured with the budget of the two-post thread. Bluesky refused it, on 30 October an Instagram post of 313 graphemes. This affected ticker and feed.
  - The last part is now also measured as the post it really becomes.
  - At the end every part is checked once more against its actual post. If something does not fit, the text is split more cautiously.
- **Feed with more media than text** ([#39](https://github.com/Vijabei/SkyRelay/pull/39)). When every video gets a post of its own, the thread is longer than the text. The caption is now measured for that thread (`split_body(..., min_total=...)`); before, the counter could push a post over the limit.

### New

- **`tools/pruefe_aufteilung.py`** checks the splitting with the borderline case of 30 October and random texts across different `[layout]` settings: every post within the limits, no text lost. Exit status 0 as long as nothing is found. With the old code: 332 findings, with the new one: none.
- **`tools/pakete_angleichen.py`** ([#40](https://github.com/Vijabei/SkyRelay/pull/40)), called by `update.sh` after `pip install -r requirements.txt`. pip compares version numbers only; a state straight from git that calls itself like the last release would never arrive and never leave again. The tool reads where each installed package came from (`direct_url.json`) and reinstalls only those whose source differs from `requirements.txt`. With PyPI packages only, it changes nothing.
- **The feed names its instaloader at startup** ([#40](https://github.com/Vijabei/SkyRelay/pull/40)): `Using instaloader 4.16.` or `… from https://github.com/ppdms/instaloader @ 3e4d5ac0ec.`

### Beta branch `beta`: the Instagram feed with the fix from instaloader#2795

Since 2 November 2026 Instagram answers logged-in sessions on `graphql/query` with `feedback_required`, with instaloader 4.16 too ([instaloader/instaloader#2792](https://github.com/instaloader/instaloader/issues/2792)). The fix in [instaloader/instaloader#2795](https://github.com/instaloader/instaloader/pull/2795) moves the queries to `api/graphql` but is not released yet.

- The `beta` branch is `main` plus this fix, pinned to commit `3e4d5ac0ec545a771a3a4b0b82cb313f32acb29f`.
- Switch with `git checkout beta && ./update.sh`, go back with `git checkout main && ./update.sh`. Instructions in [BETA.md](https://github.com/Vijabei/SkyRelay/blob/ba89e97/BETA.md) (German: [BETA.de.md](https://github.com/Vijabei/SkyRelay/blob/ba89e97/BETA.de.md)).
- Checked on the Pi: with the fix the feed finds the posts again.
- As soon as instaloader publishes a newer version, the heartbeat reports it. `main` then raises its pin, and the branch is deleted.

## 7–8 November 2026

### Fixed

- **WhatsApp lets the ticker in again** ([#31](https://github.com/Vijabei/SkyRelay/pull/31)). Since 7 November WhatsApp refused the connection with `Client outdated (405)`. The ticker now uses `neonize==0.5.2` with the whatsmeow of 21.09.2026 instead of 0.4.3.post0 with the whatsmeow of 09.07. The interfaces the ticker calls are unchanged. The session's database schema has changed, so back up `skyrelay_session.sqlite3` before switching.
- **The ticker starts again without a fixture list** ([#36](https://github.com/Vijabei/SkyRelay/pull/36)). With an empty `[team] openligadb_filter`, which the template offers for sports OpenLigaDB does not carry, the ticker ended with "still missing". The search term is no longer required.
- **Without a fixture list the bio stayed on "Bot ist an"** ([#36](https://github.com/Vijabei/SkyRelay/pull/36)). `get_next_matches()` queried OpenLigaDB with an empty search term, failed, and the status line was not put back. Without a fixture list (`WITHOUT_SCHEDULE`) OpenLigaDB is no longer asked at all, and `line_off_no_match` applies.

### New: the heartbeat (`skyrelay-heartbeat.py`)

Introduced in [#32](https://github.com/Vijabei/SkyRelay/pull/32), extended in [#33](https://github.com/Vijabei/SkyRelay/pull/33) to [#35](https://github.com/Vijabei/SkyRelay/pull/35).

#### Status files

New module `skyrelay_health.py`. Ticker and feed write their state to `skyrelay_health.json` and `skyrelay_feed_health.json`:

- for each check (`whatsapp`, `instagram`, `bluesky`, `openligadb`, `posting`) the result with the kind of error, since when it has been so, and when it last worked;
- while the ticker listens, a sign of life, written at most once a minute.

Files are written atomically through a `.tmp` file. A failure to write never stops a bot. If a second, living process of the same bot is already running, a further run leaves the file alone.

#### The ticker listens for refusals from WhatsApp

It registers the neonize events `ClientOutdatedEv`, `ConnectFailureEv` (evaluating `ConnectFailureReason`), `LoggedOutEv`, `TemporaryBanEv`, `StreamReplacedEv`, `KeepAliveTimeoutEv`, `KeepAliveRestoredEv` and `DisconnectedEv`. The events are looked up by name, so a different neonize version that lacks one of them does not fail.

- On a final refusal (outdated client, logged out, banned, pushed out) it writes what to do into the log straight away and ends. Until now it waited 5 minutes for a timeout.
- If the refusal only comes while it is listening, the loop ends as well.

#### Daily WhatsApp probe

`skyrelay-matchday.py --probe` connects once, resolves the channel and leaves again. Nothing is posted, the bio is left alone.

- With `[heartbeat] enabled` and `whatsapp_probe`, the probe runs by itself on days without a match, as part of the daily cron run.
- If there is no pairing, the probe does not wait for a QR scan but reports it.

#### Session lock

An `flock` lock on `skyrelay_session.sqlite3.lock` keeps two processes from being connected with the same WhatsApp session at the same time. The probe skips itself while a ticker runs. A ticker waits at most 120 s for a running probe and then ends with a hint.

#### The heartbeat itself

Runs from cron every 15 minutes. It evaluates the status files and reports changes only: a new problem, a reminder every `reminder_hours`, the all-clear.

| What | Condition |
|---|---|
| ticker crashed | process gone |
| ticker hangs | no sign of life for `2 × video_job_timeout + 5 min` |
| WhatsApp connection disrupted | for longer than `ticker_stale_minutes` |
| WhatsApp refuses | outdated client, logged out, banned, not paired, channel not found |
| OpenLigaDB unreachable | the fetch failed |
| Instagram blocks | block by Instagram, with the end of the pause |
| feed without success | for `feed_stale_hours` |
| Bluesky login / post | failed |
| cron not running | ticker for 36 h, feed for `feed_stale_hours` without a start |
| disk space | below `disk_min_mb` |
| ticker ends with an error | safety net when none of the checks above applies |

A single failed post is reported once, without reminders and without an all-clear.

#### Channels

- **Bluesky direct message** from the bot account (`bluesky_sender`, the ticker account by default) to `bluesky_recipient`.
  - Long messages are split into parts under 1000 characters.
  - After a failure it tries again only after 1 h, then at growing intervals up to 6 h. That spares the bot account's login limit.
  - If the recipient is the sending account itself, this is reported clearly ([#35](https://github.com/Vijabei/SkyRelay/pull/35)).
- **Outside watcher** through `ping_url` ([#34](https://github.com/Vijabei/SkyRelay/pull/34)). The service is recognised by the URL:
  - healthchecks.io: `POST <url>` or `<url>/fail`, with the description of the problem as the body;
  - Uptime Kuma: `/api/push/` with `status` and `msg`.
  - `ping_mode` is `problems` (failure ping while a problem lasts) or `alive` (signs of life only).
  - The old names `kuma_push_url` and `kuma_mode` are still read and reported as out of use by the configuration check.

#### New versions on PyPI

Once a day the heartbeat checks `neonize` and `instaloader`. For neonize, what counts is the bundled whatsmeow, not the version number ([#33](https://github.com/Vijabei/SkyRelay/pull/33)):

- It downloads each new version once (about 20 MB) and reads the whatsmeow version from the Go build info of the library. The result is cached per version.
- Notices, and the message on a 405, only name a new neonize as a way out when its whatsmeow really is newer.
- Finding: neonize 0.6.1 to 0.10.0 carry the same whatsmeow as 0.5.2 and do not help against another 405.

#### Manual calls and language

- `--status` shows what it would report right now and sends nothing.
- `--test` sends a test message through every channel set up.
- Also `--check-config` and `--show-config`.
- The messages follow `[general] language` (de/en). The log `skyrelay-heartbeat.log` is in English.

### Changed

- **Configuration:** new section `[heartbeat]`, switched off by default, plus `[files] health` and `[feed] health`. `./update.sh` adds the keys together with their explanations. Whoever switches nothing on notices no difference.
- **Setup assistant:** new section "7 · Heartbeat" with a test button; "Check and top up" is now item 8. A switch whose key is missing shows the program's default instead of always "on".
- **Feed:** writes Instagram blocks (with the end of the pause), session errors, the Bluesky login and posting errors into its status file.
- **Documentation:** both READMEs with a section on the heartbeat, both cheat sheets with `--probe`, the new files and remedies for trouble. `requirements.txt` records the neonize findings. The English translation is complete (403/403).
- **`.gitignore`:** status files, the heartbeat's state and the session lock.

### Notes for updating

1. Run `./update.sh`.
2. Switch the heartbeat on under `./config.sh` → "7 · Heartbeat".
3. For direct messages the sending bot account needs an app password with "Allow access to your direct messages", either in place of its existing password or as `BLUESKY_HEARTBEAT_APP_PASSWORD`. It goes into `~/.skyrelay.env`. Follow the bot with your own account.
4. Add the cron entry:

   ```cron
   */15 * * * * set -a && . $HOME/.skyrelay.env && set +a && /path/to/SkyRelay/venv/bin/python3 /path/to/SkyRelay/skyrelay-heartbeat.py >/dev/null 2>&1
   ```

5. The ticker still has to start daily, or the daily probe is missing.

### Not checked in the test environment

The WhatsApp events, the probe and the pings were only tested against simulated counterparts, because the test environment could not reach WhatsApp, bsky.social or hc-ping.com. The Bluesky direct message and the ping to healthchecks.io have since been checked with `--test` on the Pi.
