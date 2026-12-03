# Xray Configuration Verification

This document describes the current generated server configuration. The baseline verification below dates to 2026-09-26; the Cloudflare sniffing verification dates to 2026-12-03. The earlier v26.2.6 dual-topology verification is historical and no longer describes this product.

## Managed configuration

A fresh install renders one VLESS inbound with the Vision flow (`xtls-rprx-vision`), `decryption: none`, `streamSettings.network: raw`, and `security: reality`. REALITY settings use `target`, `serverNames`, `privateKey`, and a shortId pool. No separate TLS inbound, certificate, Caddy fallback, plugin, template, or optional VLESS-encryption mode is generated. The client URI contains the corresponding Vision flow, public key, selected shortId, SNI, fingerprint and address.

`XRAY_SNI` is required and has no built-in site default. If `XRAY_REALITY_DEST` is omitted, target is `<XRAY_SNI>:443`. Before installation, operators should probe the intended host:port and SNI for TLS 1.3, HTTP/2 and no redirect using `xrf test-sni`. The probe is advisory because external reachability can change. Installation hard-validates input and the candidate Xray configuration.

Xray access/error output uses stdout/stderr and systemd journald. Config and service files are readable by the Xray service user; complete connection credentials remain in root-private state (directory 0700, file 0600). The service user successfully ran the Xray `-test` check in the isolated Ubuntu lifecycle smoke.

## Version and source evidence

The shared `latest` resolver selects the newest published non-draft official Xray-core release by publication time, including prereleases. The newest release verified for this work was [v26.9.9](https://github.com/XTLS/Xray-core/releases/tag/v26.9.9), a prerelease. Product defaults do not pin that tag. Official [REALITY examples](https://github.com/XTLS/REALITY/blob/main/README.md#vless-xtls-utls-reality-example-for-xray-core) and the [v26.9.9 transport parser](https://github.com/XTLS/Xray-core/blob/v26.9.9/infra/conf/transport_internet.go#L14-L81) support the selected raw transport and Vision flow. The [Xray log reference](https://xtls.github.io/en/config/log.html) documents stdout behavior when access/error paths are empty or omitted.

## Verification completed for this change

- Local unit suite: 978 passed, 16 skipped.
- Local integration suite: 33 passed, 1 skipped.
- Fresh Ubuntu Docker lifecycle: five scenarios passed using the actual official v26.9.9 binary, including Xray configuration testing as the xray service user, reinstall refusal, backup/restore, and custom paths. The lifecycle test substitutes a systemctl mock.
- Restore fault tests exercise archive validation, pre-restore backup failure, active/stopped service handling, and bounded rollback.
- The SNI diagnostic checks one explicit target host:port/SNI pair across TLS 1.3, HTTP/2 and redirect probes.

These results do not prove that a real systemd manager started the service on a target VPS, that a particular external target remains suitable, or that a real client completed a connection. There was no production deployment in this work; run an actual client-through-VPS test and inspect the effective service/journal on the target host before claiming interoperability.

## Configuration checks

### Cloudflare destination preservation (2026-12-03)

The generated inbound excludes `domain:cftunnel.com` and
`full:cloudflare-dns.com` from sniffed destination replacement. The first matches
the tunnel domain and its subdomains; the second matches only the exact DNS
hostname. `XRAY_SNIFFING=false` still disables sniffing. The renderer retains
`destOverride: ["http", "tls", "quic"]` and does not set global `routeOnly`, so
other connections can still use sniffed names to correct locally resolved IPs.
These fields follow the [Xray inbound sniffing reference](https://xtls.github.io/en/config/inbound.html).

With destination replacement enabled, a connection to a Cloudflare Edge IP on
port 7844 could instead target `h2.cftunnel.com` and fail its TLS handshake.
Similarly, DoT to `1.1.1.1:853` could be replaced with the website address resolved
for its TLS SNI, `cloudflare-dns.com`. Keeping the original destination for these
names restored both connections in client-through-VPS tests with Xray 26.10.29
and 26.10.31. HTTP/2 handshakes succeeded, and certificate-verified DoT returned
two tunnel SRV records. These tests used equivalent live configuration patches;
they do not constitute an installer deployment test of this repository change.

In [cloudflared 2026.11.2 Edge discovery](https://github.com/cloudflare/cloudflared/blob/2026.11.2/edgediscovery/allregions/discovery.go),
failed system SRV lookup falls back to DoT at `1.1.1.1:853`. Its
`--dns-resolver-addrs` option configures an origin DNS service, not this lookup.
A named tunnel established four connections and served its public health and
OAuth metadata endpoints after these exclusions and a client-side process route
were applied. This does not fix general DNS interception: a feature-flag TXT
lookup still warned and used defaults in that environment.

Freshly generated configurations include the exclusions. Existing installations
are not migrated by updating the tool: `xrf upgrade` replaces the core binary
while preserving active configuration, including any existing exclusions.
Back up an existing configuration before applying these fields, retain its
`root:xray` ownership and `0640` mode, and validate as the service user before
restarting. If the management connection depends on the proxy being restarted,
run the update and rollback checks independently of that SSH connection.

### Operator checks

~~~bash
sudo xrf check --deep
sudo /usr/local/bin/xray -test -confdir /usr/local/etc/xray/active -format json
sudo xrf status
sudo xrf links
sudo xrf logs --lines 100
~~~

Use configured paths when `XRF_PREFIX` or `XRF_ETC` differs. The `links` command requires access to private state. Existing managed installations use `xrf upgrade` for binary changes; legacy or unknown configuration formats are not accepted as an automatic migration path.
