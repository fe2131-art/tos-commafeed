# commafeed for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for commafeed 7.6.2-1,
packaged unmodified from the official upstream Docker image.
Official site: https://www.commafeed.com
Help / documentation: https://github.com/Athou/commafeed
Source repository: https://github.com/fe2131-art/tos-commafeed
Publisher: fe2131-art

## Package contents

The submitted package (`commafeed-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `commafeed-fe2131art.lang`, `commafeed-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-commafeed#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-commafeed (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: fetches the RSS/Atom feeds the user subscribes to, plus each feed site's favicon (and graph.facebook.com for Facebook feeds); the browser loads entry images directly from their original hosts. No telemetry, update checks, or user data are sent anywhere else; push notifications are off unless a user configures their own ntfy/Gotify/Pushover server.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: fetches the RSS/Atom feeds the user subscribes to, plus each feed site's favicon (and graph.facebook.com for Facebook feeds); the browser loads entry images directly from their original hosts. No telemetry, update checks, or user data are sent anywhere else; push notifications are off unless a user configures their own ntfy/Gotify/Pushover server.
