# kafka-exporter for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for kafka-exporter v1.12.0,
packaged unmodified from the official upstream Docker image.
Official site: https://kafka.apache.org/
Help / documentation: https://github.com/danielqsj/kafka_exporter
Publisher: fe2131-art

## Package contents

The submitted package (`kafka-exporter-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `kafka-exporter-fe2131art.lang`, `kafka-exporter-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the exporter connects only to the Kafka brokers in kafka-servers.txt (and to an OAuth token URL or ZooKeeper server only if you configure those flags in extra-flags.txt), sending Kafka metadata/metric requests, any SASL credentials you configure and the NAS source IP; there is no authentication and no basic-auth option, so anyone who can reach the port can read Kafka broker, topic and consumer-group metrics, trusted LAN only. No other third-party API calls, analytics or telemetry. Root-start exemption: the start wrapper must run as root to seed kafka-servers.txt and extra-flags.txt into the TOS data folder, chown it to uid 65534 and supervise the 15-second retry loop (the exporter exits fatally when no broker is reachable), launching each exporter run via setpriv as the unprivileged nobody user uid/gid 65534

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the exporter connects only to the Kafka brokers in kafka-servers.txt (and to an OAuth token URL or ZooKeeper server only if you configure those flags in extra-flags.txt), sending Kafka metadata/metric requests, any SASL credentials you configure and the NAS source IP; there is no authentication and no basic-auth option, so anyone who can reach the port can read Kafka broker, topic and consumer-group metrics, trusted LAN only. No other third-party API calls, analytics or telemetry.
