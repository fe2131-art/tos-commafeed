# CommaFeed for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[CommaFeed](https://github.com/Athou/commafeed)
— a personal RSS reader — for TerraMaster NAS
devices running TOS 7.0+.

Single container, no external database: accounts,
subscriptions and entries stay in the app data
folder (embedded H2, for small instances). Packaged
from the official CommaFeed container image,
`athou/commafeed:7.6.2-h2-jvm` (amd64 + arm64).

## License

CommaFeed is released under the **Apache-2.0**
license; see `upstream-LICENSE.txt`.

## First run

There is no default admin: the first visitor
creates the admin account in the setup wizard, so
open the app immediately after installing.
Self-registration is off by default. It serves
plain HTTP and fetches feeds from the internet;
local/LAN feed addresses are blocked by default.
Use it only on a trusted LAN and never expose it
to the internet. The first download is about
218 MB.

## Package contents

The submitted package
(`commafeed-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `commafeed-fe2131art.lang`
and `commafeed-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
