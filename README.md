# RootYar Pro

**Router observability and cautious dynamic Wi-Fi channel selection for OpenWrt.**

RootYar Pro is the higher-resource edition of RootYar, developed around a Google WiFi AC1304 router running OpenWrt. It builds on the router's native services rather than replacing them: LuCI, collectd/RRD, OpenClash/Mihomo, `iw`, `ubus`, and procd. The purpose is to make home-router operations understandable and measurable, with small, auditable scripts and rollback paths.

The companion **RootYar Lite** project targets constrained routers with a different, lightweight architecture. Pro and Lite are separate projects, not upgrade paths for one another.

> **Status:** lab / portfolio release. The public edition is sanitized and includes offline regression checks. It is not a universal firmware image, turnkey VPN setup, or validated production release. The adapted monitor installers still need an end-to-end test on a compatible router.

## Download the complete source

[Download the source archive](rootyar-pro-source.tar.gz) (preserves the directory layout and file modes). SHA-256 is listed in `SHA256SUMS.txt`. Extract to a new directory before running the offline checks described below.


## What it contains

| Component | Purpose | Scope |
| --- | --- | --- |
| Monitor v1 | Native LuCI overview | Existing CPU, memory, WAN, ICMP and proxy process RRD graphs |
| Monitor v2 | Configurable measurements | TCP DNS lookups, end-to-end HTTPS proxy probe, WAN/ISP and router graphs |
| Monitor v2.1 | Connected devices | Current Wi-Fi associations, DHCP lease information and signal quality |
| Dynamic Channel Selection (DCS) v1 | Reactive Wi-Fi channel selection | Single 2.4 GHz HT20 AP, candidate channels 1/6/11 only |
| OpenClash integration | Design/validation notes | Uses an existing local HTTP proxy; no credentials or private route configuration shipped |

## Architecture

```text
                  authenticated local browser
                             |
                           LuCI
                   RootYar Monitor view
                             |
                      collectd / RRD
                         /       \
             existing counters    Exec probe (nobody)
            CPU, RAM, WAN, ICMP    |           |
                              TCP DNS    HTTPS via loopback
                                             |
                                     OpenClash / Mihomo
                                     (existing service)

    iw survey --> DCS service (procd) --> hostapd ubus CSA
                  2.4 GHz only          runtime channel switch
```

The monitor collects or displays aggregate measurements; it does not rewrite routing, DNS policy or firewall configuration. The devices pane consumes read-only LuCI APIs. A DHCP lease alone is **not** evidence that a device is online. The pane distinguishes associated Wi-Fi stations from other known DHCP leases.

### Channel selection policy

DCS reads survey-counter deltas every 15 seconds, subtracts the router's own transmit time from channel congestion, and requires three consecutive samples at or above 55% before investigating alternatives. It performs two fresh passive off-channel scans, scores candidates conservatively using the worse of their two samples, then switches only if the expected reduction is at least 20 percentage points. Failed or incomplete scans back off for 300 seconds; accepted or unverified channel switch requests back off for 900 seconds.

A channel change uses hostapd's Channel Switch Announcement (CSA) through `ubus`. DCS does not reload wireless or modify UCI configuration. Unsupported radio/interface layouts or unavailable data stop the preflight or skip a switch. Off-channel scanning and CSA can still interrupt clients or be rejected by drivers; an Ethernet/local recovery path is required.

## Repository layout

```text
scripts/
  monitor-v1-install.sh              # prerequisite LuCI view
  monitor-v2-install.sh              # configurable probes, RRD graph layout
  monitor-devices-v21-install.sh      # device view upgrade
  rootyar-dcs.sh                     # check / install / uninstall
tests/static-check.py               # offline validation, no live router calls
docs/openclash-integration.md       # architecture and known validation boundary
docs/provenance.md                  # source lineage, public-release adaptations
```

## Compatible environment and prerequisites

The original design used OpenWrt on Google WiFi AC1304, with a single `phy0-ap0` HT20 2.4 GHz AP and a separately configured OpenClash/Mihomo service. Other routers, multiple APs on one radio, 5 GHz, wider channels, alternate interface names and older LuCI/collectd interfaces have not been verified. In particular, Pro is not intended for very low-memory/flash targets.

- Root shell access **on a test router**, reachable over the management LAN. Keep a second local wired recovery path.
- LuCI, `luci-app-statistics`, collectd and existing RRD data. CPU, memory, WAN interface, ping and process plugins must be configured separately to produce the corresponding graphs.
- For v2: `drill`, `curl`, `collectd-mod-exec`, UCI, and an existing running OpenClash instance with a local HTTP proxy port. Install required packages using the package manager appropriate to the exact OpenWrt build; the public v2 installer does not install or upgrade packages itself.
- For v2.1: existing public v2 view and LuCI `network` / `rpc` JavaScript APIs with the appropriate authenticated access.
- For DCS: `iw`, `ubus`, `awk`, `timeout`, `mktemp`, `grep`, `logger`, OpenWrt `/etc/rc.common`, survey TX counters and hostapd `switch_chan` support. A compatible timeout implementation must already be installed.

## Offline validation (recommended first)

Clone or download the repository on a development machine with POSIX `sh`, Python 3 and Node.js. Then, from the repository root:

```sh
python3 tests/static-check.py
```

The checks compile shell, LuCI JavaScript and JSON payloads; verify RRD metric ID consistency and input validation; test the probe output with mocked DNS/HTTP commands; and test DCS scoring functions against fixtures. No router is contacted, no services are started, and no real network probes are sent.

## Staged installation on a compatible lab router

**Do not run installers on your PC, or on an internet-facing/production router without backups.** Review the source and verify its prerequisites first. Keep a copy of the router configuration offline and private; router backups may contain passwords, keys, Wi-Fi credentials or subscription information. Never commit them to Git.

Transfer only the relevant scripts to the router over an existing local management connection. Run them from that directory as root, one stage at a time.

1. Run `sh monitor-v1-install.sh`. This installs a custom authenticated LuCI view/menu backed by existing RRD data; confirm the displayed `BACKUP_DIRECTORY` before proceeding. Inspect the built-in LuCI Statistics graphs if data is missing.
2. For v2, select two **real IPv4 DNS resolvers you are authorized to query** and verify their TCP/53 capability. Confirm that the local HTTP proxy is already running on the intended port. Set `DNS_A`, `DNS_B`, `PROXY_PORT` locally using your own values, then run:

   ```sh
   sh monitor-v2-install.sh "$DNS_A" "$DNS_B" "$PROXY_PORT"
   ```

   This stage backs up the LuCI/collectd configuration, installs a probe, configures collectd Exec, and restarts LuCI Statistics. It sends a bounded DNS lookup of `example.com` to each resolver and an HTTPS HEAD request to the OpenWrt downloads site through the configured loopback proxy. An optional fourth argument appends an explicitly selected IPv4 ping target to the existing settings. No ICMP destination is added by default. Keep the printed `BACKUP` and `RESTORE` values.
3. Check `PROBE_RRD_READY=1`, wait for the local data to accrue and inspect RootYar → Monitor. A zero probe latency indicates failure, not zero elapsed time; unavailable graphs mean the expected RRD series is absent. A reported installation success alone does not establish that the metrics work on your target.
4. Run `sh monitor-devices-v21-install.sh` only after public v2 is installed and graphs are working. This updates only the view, retains the four metric groups and does not restart collectd or OpenClash. The installer refuses an incompatible v2 view. Verify that Wi-Fi and DHCP rows load in authenticated LuCI.
5. For DCS, run a separate read-only `sh rootyar-dcs.sh check`. Install it only if the preflight succeeds and a short maintenance window is available:

   ```sh
   sh rootyar-dcs.sh install
   /etc/init.d/rootyar-dcs status
   logread -e rootyar-dcs
   ```

   These commands install/enable a procd service and observe its status and logs. They do not prove that a scan or channel switch has occurred; absence of DCS events during low congestion is normal.

Open RootYar → Monitor in **local authenticated LuCI** (`/cgi-bin/luci/admin/rootyar/monitor`). Never expose it publicly or publish device tables/graphs that reveal your network topology or client identifiers.

## Rollback

- **DCS:** `sh rootyar-dcs.sh uninstall` stops/disables the service and removes its two installed files. It does not automatically restore the previous runtime radio channel; if required, change the channel using the normal router interface with a wired recovery connection.
- **v2.1:** use the exact backup path printed by the updater to restore `monitor.js.before` to `/www/luci-static/resources/view/rootyar/monitor.js`, then remove `/tmp/luci-indexcache` for the next LuCI load. The updater does not change underlying services or graph settings.
- **v2:** use the exact `restore.sh` path printed by the installer. This restores the saved LuCI view, menu, collectd configuration, graph definition and probe files (removing newly created files if necessary), and restarts LuCI Statistics. A failed install attempts this automatically. Review any later configuration edits before using an old full-config backup, so you do not overwrite unrelated changes.
- **v1:** review the printed backup directory and restore any previous RootYar view/menu files from it. On a fresh v1 install with no previous files, uninstall only the two RootYar-owned files using the printed uninstall instruction. Do not remove unrelated LuCI files. Clear `/tmp/luci-indexcache` afterward.

All rollback steps apply to the matching records from your run. These are local-only backup files, not project assets.

## Validation and limitations

- **Public release offline tests:** all local checks above passed. The mock probes test formatting and classification, not live upstream reliability or latency. The generated LuCI modules were syntax-checked, not rendered against a running router.
- **Original DCS lab evidence:** on-device preflight and procd start were confirmed on the target router; in-use survey counters showed low non-local TX congestion. An actual congestion-triggered scan/CSA switch was not observed, so runtime switching and client impact remain unverified.
- **Original OpenClash lab evidence:** see [integration notes](openclash-integration.md). Limited traffic-path checks and rollback/recovery observations do not prove fail-closed behavior for all protocols or configurations.
- No sustained multi-router test, reboot regression, hardware compatibility matrix, production support promise, or speed improvement benchmark is claimed.

See [source provenance and release adaptations](provenance.md) for what was preserved, changed and intentionally omitted. Third-party components are external dependencies, not redistributed here.
