# Source provenance and public-release adaptations

The Pro edition draws from the later OpenWrt / Google WiFi branch. It does not bundle the earlier low-resource RootYar implementation. Source scripts are preserved as the basis for this public release, rather than fabricated from a description of the system.

| Original source | Published file | Changes in this release |
| --- | --- | --- |
| `rootyar-dcs.sh` | `scripts/rootyar-dcs.sh` | Byte-for-byte source content retained. The target interface/radio assumptions are documented. |
| `rootyar_monitor_v1_install.sh` | `scripts/monitor-v1-install.sh` | Generic labels and relative LuCI path replace environment-specific addresses/names; explicit root guard, unique backup directory. |
| `rootyar_monitor_v2_install.sh` | `scripts/monitor-v2-install.sh` | DNS resolver IPv4 addresses, local proxy port and optional ping target are operator parameters with validation. Generic metric IDs and labels are used; dependency installation is manual rather than automatically changing packages. Existing backup/restore and service verification logic retained. |
| `rootyar_monitor_devices_v21_install.sh` | `scripts/monitor-devices-v21-install.sh` | Consistent generic metric IDs/labels and root guard; preflight requires the public v2 metric IDs to prevent applying the changed view to an incompatible installation. |
| `rootyar_dns_trial_v3.sh` | Omitted | Deployment-specific hooks, resolver/provider/node assumptions, sensitive configuration handling and live proxy restarts make it unsuitable for a general-purpose public installer without a separate redesign and device validation. |

Documentation and offline regression tests were added during public-release preparation. No live router or configuration was changed by preparing this repository. Hardware behavior of the adapted monitor scripts is still unverified. In particular, the public metric IDs differ from original personal deployment IDs; this project is not a tested in-place migration of that deployment.

This tree excludes all actual router configurations, secret values, credentials, subscription or provider data, private device identifiers, real network addresses, raw logs, backups and private handoff notes. The public OpenWrt downloads resource, `example.com`, the loopback address and protocol/port numbers are generic technical dependencies; the resolver addresses in test fixtures are documentation-reserved addresses. No OpenWrt/LuCI/Mihomo binaries or upstream project code distributions are bundled. Users must install the relevant software separately and respect its licensing requirements.
