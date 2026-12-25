# OpenClash / Mihomo integration notes

RootYar Pro works with an **already configured OpenClash/Mihomo instance**. It is not a proxy provider, subscription manager, or complete route configuration. The repository includes no executable OpenClash policy rewrite and ships no credentials, provider URLs, private resolver IPs, real upstream gateway, API tokens, private YAML, device snapshots or router backups.

## Design principles

1. Prefer the standard OpenWrt firewall, routing and service machinery. Avoid keeping multiple competing control planes or directly modifying the proxy engine from monitoring code.
2. Use a known, operator-configured loopback HTTP proxy listener. The v2 probe connects only to that listener, with bounded connect/total timeouts, for an HTTPS HEAD to a public OpenWrt resource. This tests that particular end-to-end path rather than assuming a healthy process implies working connectivity.
3. Keep DNS measurements separate from DNS policy. The v2 probe sends explicit TCP/53 lookups to two operator-specified resolvers. It does not change the router, DHCP, Mihomo, or client DNS settings, nor establish that a resolver is actually used by all clients.
4. Treat an absent or failed probe as unavailable data, not a latency of zero. Inspect underlying collectd data and real client paths when investigating problems.
5. Route/DNS policy changes are a separate operation: prepare a candidate, validate syntax without activation, preserve a private backup, design a time-limited recovery/rollback path, test from a local management connection, and validate actual client traffic before declaring success. Such policy changes are out of scope of the published installers.

## Original lab validation, with sensitive details omitted

- Existing OpenClash/Mihomo service was running on the Google WiFi OpenWrt test target. Three HTTPS requests through the configured proxy to an existing public package download site returned HTTP 200; package-index update succeeded.
- A firewall forward guard was tested for a specified LAN-to-internet path; software and hardware flow offloading were disabled, and three ICMP attempts to a public IP were rejected with matching increases in the observed reject counter.
- During a controlled proxy-process stop, a selected IPv4 direct HTTPS attempt timed out; the corresponding WAN-side capture recorded no matching TCP/443 packets. The process was resumed and normal service/API availability returned.
- A router configuration backup was created, its archive structure checked and the file transferred off the router for private retention. Full restore was not tested.

These are historical observations for **specific tested paths only**, not a universal traffic-policy guarantee. UDP, IPv6, traffic originated on the router, persistence after reboot, other targets, recovery during all failure modes and complete restore were not verified in these checks. Do not infer universal leak prevention or censorship-resistance claims from them. The original deployment-specific DNS trial is intentionally not published; its custom hooks, exact resolver/provider/node/gateway assumptions and runtime rollback behavior were designed for one router.
