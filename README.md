# neoping

Cross-platform low-level ICMP ping using native OS APIs via [Koffi](https://koffi.dev/) FFI.

- **Windows**: `IcmpSendEcho2` (Iphlpapi.dll) — no admin required
- **Linux**: `socket(AF_INET, SOCK_DGRAM, IPPROTO_ICMP)` via libc — unprivileged (kernel 3.0+)
- **macOS**: `socket(AF_INET, SOCK_DGRAM, IPPROTO_ICMP)` via libc.dylib — unprivileged

No child_process, no shelling out to `ping` — pure FFI to the kernel ICMP stack.

## Design principle: bypass the host mechanisms

neoping exists to do **low-level network testing** — it deliberately bypasses the
operating system's high-level helpers and talks to the wire directly, so you see
ground truth instead of whatever the OS abstraction decides to show you:

- **ICMP** goes through FFI to the kernel ICMP stack (`IcmpSendEcho2` / raw ICMP
  sockets), **not** the `ping` utility.
- **Forward name resolution** (the ping target) goes through raw RFC 1035 queries
  over UDP ([`@bobfrankston/dnslookup`](https://github.com/BobFrankston/dnslookup)),
  **not** the OS resolver (`getaddrinfo` / `dns.lookup`). This means **no suffix
  search list, no `/etc/hosts`, no mDNS/`.local`, no WINS, no resolver cache** — the
  name is sent exactly as typed to your configured DNS server (`dns.getServers()[0]`)
  and the wire answer is reported as-is. A name that only resolves through those
  host mechanisms will return NXDOMAIN here, by design — that *is* the test.
  (Reverse-DNS labels for the `-rdns` feature still use the system resolver.)

If you want OS-resolution semantics, use the system `ping`/`nslookup`. neoping is
for seeing what the network actually does underneath them.

## Why?

Windows `ping` works but raw socket ICMP implementations fail. This tool exposes why:

- **Windows XP SP2** neutered Winsock raw sockets — the kernel ICMP driver (`icmp.sys`) intercepts replies before your socket sees them
- **Windows Firewall** blocks inbound ICMP Echo Reply by default
- The correct Windows path is `IcmpSendEcho2`, which talks directly to the kernel ICMP driver
- **Linux** has no competing ICMP driver and supports unprivileged ICMP dgram sockets since kernel 3.0

## API

Primary use is as a library. RTT values are in milliseconds (float, sub-ms precision).

```typescript
import { ping, getDiagnostics } from "@bobfrankston/neoping";

// Always returns an array corresponding 1:1 to the input
// Uses allSettled — one failure won't block others
const results = await ping("8.8.8.8");
console.log(results[0].stats.avgRtt); // 10.6 (ms)

// Multiple targets in parallel — results[i] corresponds to input[i]
const results = await ping(["8.8.8.8", "1.1.1.1", "google.com"]);

// All options (all optional)
const result = await ping("8.8.8.8", {
    count: 1,       // pings per host (default 1)
    timeout: 4000,  // per-ping timeout in ms (default 4000)
    interval: 1000, // interval between pings in ms (default 1000)
    ttl: 128,       // time-to-live (default 128)
    size: 32,       // payload bytes (default 32)
    sudo: false,    // auto-escalate on Linux if DGRAM fails (default false)
    family: 4,      // 4 or 6 (default 4)
    rdns: true,     // reverse-DNS lookup when target is an IP (default true)
    arp: true,      // look up MAC via ARP for local-subnet IPs (default true)
});

// Direct MAC lookup is also exposed
import { lookupMac } from "@bobfrankston/neoping";
const mac = await lookupMac("192.168.1.1"); // "aa:bb:cc:dd:ee:ff" or ""

// Platform diagnostics
const diag = await getDiagnostics();
```

### PingResult

```typescript
{
    host: string;          // original target
    address: string;       // resolved IP (empty on error)
    family: number;        // 4 or 6
    mac: string;           // MAC from ARP ("" unless arp:true and on local subnet)
    replies: PingReply[];  // individual pings
    stats: {
        sent: number;
        received: number;
        lost: number;
        lossPercent: number;
        minRtt: number;    // ms
        maxRtt: number;    // ms
        avgRtt: number;    // ms
    };
    platform: string;
    method: string;        // backend used
    diagnostics: string[];
}
```

### ARP / MAC lookup

ARP lookup is on by default. neoping checks whether the target IP is on
one of your interfaces' subnets and, if so, resolves its MAC after pinging:

- **Windows**: `SendARP` (Iphlpapi.dll) via Koffi — same DLL used for ICMP.
- **Linux**: parses `/proc/net/arp` directly.
- **macOS**: shells out to `arp -n <ip>`.

Non-local IPs are skipped — no MAC is returned for them. This avoids the
misleading case where ARP would otherwise return the default gateway's MAC
(on Linux/macOS) for a remote host like `8.8.8.8`.

Disable with `arp: false` or the `-noarp` flag. `lookupMac(ip)` is also
exported directly for callers who want just the MAC without pinging.

## CLI

```
neoping <host> [host2 ...] [options]

Options:
  -readme      Open this README (mdview, else the default viewer;
               as text in the terminal over SSH)
  -readme-text Always print this README as text
  -c <n>       Pings per host (default 1)
  -t <ms>      Timeout in ms (default 4000)
  -i <ms>      Interval in ms (default 1000)
  -ttl <n>     TTL (default 128)
  -s <n>       Payload bytes (default 32)
  -sudo        Escalate if unprivileged fails (Linux)
  -rdns        Reverse-DNS lookup for IP targets (default: on)
  -nordns      Disable reverse-DNS lookup
  -arp         Look up MAC via ARP for local-subnet IPs (default: on)
  -noarp       Disable ARP lookup
  -json        JSON output
  -diag        Platform diagnostics
```

```
$ node . google.com 8.8.8.8 1.1.1.1 -c 3
Host        Address         Min(ms)  Avg(ms)  Max(ms)  Loss
----------  --------------  -------  -------  -------  ----
google.com  142.250.217.14     10.0     11.1     12.3    0%
            8.8.8.8             9.5     10.2     10.8    0%
            1.1.1.1             2.6      3.1      3.5    0%
```

## Caveat

This is a personal project provided as-is with no official support. Unlike most npm ping packages, it uses native OS ICMP APIs and does not shell out to the `ping` command. Use at your own risk.

## Requirements

- Node.js 24+
- [koffi](https://koffi.dev/) (native FFI, installed automatically)
