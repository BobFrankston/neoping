# npm Publish Changes

## v0.1.30 — 2026-06-09

Resolve names via raw DNS instead of the OS resolver

- Forward resolution now uses @bobfrankston/dnslookup (raw RFC 1035 over UDP)
  instead of dns.lookup/getaddrinfo. No suffix search, no /etc/hosts, no mDNS,
  no WINS, no cache — the name is sent as-typed to dns.getServers()[0] and the
  wire answer reported as-is. Consistent with neoping's raw-ICMP philosophy:
  bypass host mechanisms for low-level testing.
- dnslookup added as a file: dependency (../../projects/dns/dnslookup).
- README: new "Design principle: bypass the host mechanisms" section.
- tsconfig: added "types": ["node"] (TS 6.0 no longer auto-includes @types).
- Considered and rejected a -raw flag; low-level resolution is the default.

## v0.1.32 — 2026-12-24

Added the standard -readme and -readme-text flags (rmfc showReadme): open the README, or print it in the terminal. Listed first in the usage text. 2026-12-24 Claude Code (Opus 5.6).

