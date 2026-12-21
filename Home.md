# AniWorld-Downloader Plus – Overview

**Deutsch:** [Zur deutschen Übersicht](Startseite)

AniWorld-Downloader Plus is a download manager for anime, series and movies. You search on the supported sites, pick episodes, and Plus downloads them into a clean folder structure that Jellyfin, Plex, Sonarr and Radarr understand. Beyond single downloads it keeps your library complete: it checks which episodes you are missing, fetches new ones on a schedule, waits for the German dub of series you starred, and tells you when something needs your attention.

<p align="center"><img src="https://raw.githubusercontent.com/darksoon/AniWorld-Downloader-Plus/main/docs/images/en/home.webp" alt="Home page" width="820"></p>

## Pages

1. **[Installation](Installation)** – pip, pipx, Docker, updating, running next to the original.
2. **[First setup](First-setup)** – the first start, accounts, download folder, languages, the settings that matter.
3. **[Web UI tour](Web-UI-tour)** – search, download dialog, queue, captchas, history, notifications, phone.
4. **[Library & completeness check](Library)** – how folders are read, what "missing" means, broken files, manual matching.
5. **[Auto-Sync & watch list](Auto-Sync-and-watch-list)** – new episodes on a schedule, series that wait for the German dub.
6. **[Users & requests](Users-and-requests)** – optional: accounts, Jellyfin sign-in, approving downloads.
7. **[Notifications & integrations](Notifications-and-integrations)** – Telegram, Jellyfin/Plex webhook, Discord bot, API keys.
8. **[CLI](CLI)** – the `aniworldplus` command and its sub-commands.
9. **[Configuration](Configuration)** – every option in `~/.aniworld/.env`.
10. **[Troubleshooting & FAQ](Troubleshooting)** – captchas, hosters, languages, reverse proxy.

## In one minute

```bash
python -m pip install -U "git+https://github.com/darksoon/AniWorld-Downloader-Plus.git"
aniworldplus -w
```

Open <http://localhost:8080>, search a series, tick the episodes and press **Download**. Files land in `~/Downloads` unless you choose another folder in **Settings → Downloads**.

## Words used in this wiki

| Word | Meaning |
| --- | --- |
| **Site** | Where titles are listed, e.g. AniWorld or SerienStream. |
| **Hoster** | Where the video file actually comes from, e.g. VOE, Filemoon, Doodstream. A site offers several hosters per episode. |
| **Language** | German Dub, German Sub, English Sub, … Each episode can exist in several. |
| **Library** | One or more download folders that Plus reads back to see what you already have. |
| **Completeness check** | Compares your library with the episode lists online. |
| **Auto-Sync** | Regular run that queues new episodes of series you follow. |
| **Watch list** | Series you starred; they are downloaded as soon as a German dub exists. |
| **Parked** | An episode set aside (e.g. a captcha nobody solved) so the rest of the queue keeps going. |

> Plus is a fork of [AniWorld-Downloader](https://github.com/phoenixthrush/AniWorld-Downloader). Everything that works there works here; this wiki focuses on how to use the whole thing day to day.
