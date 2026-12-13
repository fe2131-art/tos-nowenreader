# nowenreader for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for nowenreader 1.2.6,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/cropflre/nowen-reader
Help / documentation: https://github.com/cropflre/nowen-reader
Source repository: https://github.com/fe2131-art/tos-nowenreader
Publisher: fe2131-art

## Package contents

The submitted package (`nowenreader-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `nowenreader-fe2131art.lang`, `nowenreader-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-nowenreader#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-nowenreader (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: metadata scraping and AI are preset off and no API key is included, so by default this package sends nothing out and works offline. Only if the administrator enables the metadata scraper are search titles/queries sent to the chosen source (AniList graphql.anilist.co, Bangumi api.bgm.tv, MangaDex api.mangadex.org, MangaUpdates api.mangaupdates.com, Kitsu kitsu.io or Google Books www.googleapis.com) to download metadata and covers. Only if the administrator enables cloud AI and enters their own key are prompts and, depending on the feature, book text, metadata or cover images sent to the chosen LLM provider (e.g. OpenAI, Anthropic, Google, DeepSeek) in that provider's region. Registration is preset closed after the first administrator claim on port 19053; keep it on a trusted LAN only.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: metadata scraping and AI are preset off and no API key is included, so by default this package sends nothing out and works offline. Only if the administrator enables the metadata scraper are search titles/queries sent to the chosen source (AniList graphql.anilist.co, Bangumi api.bgm.tv, MangaDex api.mangadex.org, MangaUpdates api.mangaupdates.com, Kitsu kitsu.io or Google Books www.googleapis.com) to download metadata and covers. Only if the administrator enables cloud AI and enters their own key are prompts and, depending on the feature, book text, metadata or cover images sent to the chosen LLM provider (e.g. OpenAI, Anthropic, Google, DeepSeek) in that provider's region. Registration is preset closed after the first administrator claim on port 19053; keep it on a trusted LAN only.
