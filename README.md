# bichon for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for bichon 2.4.8,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/rustmailer/bichon
Help / documentation: https://bichon.rustmailer.com/docs/quick-start
Publisher: fe2131-art

## Package contents

The submitted package (`bichon-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `bichon-fe2131art.lang`, `bichon-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default no external service is contacted; Bichon connects to IMAP servers, OAuth providers or S3-compatible backup storage only when an admin configures them, under the admin's control, and mail credentials are then stored in the app data folder. Root-start exemption: the wrapper must start as root to generate the encryption password in the data folder and chown the data folder; it then drops privileges via setpriv and Bichon itself runs as the unprivileged uid 1000.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default no external service is contacted; Bichon connects to IMAP servers, OAuth providers or S3-compatible backup storage only when an admin configures them, under the admin's control, and mail credentials are then stored in the app data folder.
