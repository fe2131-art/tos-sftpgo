# sftpgo for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for sftpgo v2.8.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/drakkan/sftpgo
Help / documentation: https://github.com/drakkan/sftpgo
Publisher: fe2131-art

## Package contents

The submitted package (`sftpgo-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `sftpgo-fe2131art.lang`, `sftpgo-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: SFTPGo connects out only to storage an administrator configures per user or virtual folder, for example S3-compatible object storage, Google Cloud Storage (GCS), Azure Blob Storage or another SFTP server. Nothing is sent until such storage is configured; local files stay on the NAS. No analytics or telemetry. There is no default account: create the administrator at /web/admin immediately after installing. Plain HTTP, trusted LAN only. Only the web port is published; the SFTP listener on container port 2022 and the optional FTP and WebDAV services are not published.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: SFTPGo connects out only to storage an administrator configures per user or virtual folder, for example S3-compatible object storage, Google Cloud Storage (GCS), Azure Blob Storage or another SFTP server. Nothing is sent until such storage is configured; local files stay on the NAS. No analytics or telemetry. There is no default account: create the administrator at /web/admin immediately after installing. Plain HTTP, trusted LAN only. Only the web port is published; the SFTP listener on container port 2022 and the optional FTP and WebDAV services are not published.
