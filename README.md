# MeshDrop

Release type: `library`

P2P encrypted file transfer over LAN or the Internet — Go / QUIC / Noise Protocol / BLAKE3

```
meshdrop send ./large-file.zip          # LAN: auto-discover receiver
meshdrop receive                        # LAN: wait for sender

meshdrop send --pipe < archive.tar.gz   # pipe: stdin → receiver stdout
meshdrop receive --pipe > out.tar.gz

meshdrop send ./mydir/                  # directory: whole folder transfer
```

## Status / 現状

- Updated: 2026-12-26
- Stage: Encrypted file transfer over LAN or the internet, resume and a web UI are in place. The last feature was added on 2026-11-08; now mostly dependency updates.
- Next: No new features are planned. A pull request to pin the lint version in CI is open (#17).

- 更新日: 2026-12-26
- 段階: LAN やインターネット越しの暗号化ファイル転送、中断からの再開、Web 画面がある。機能の追加は 2026-11-08 が最後で、今は依存更新が中心。
- 次にやること: 決まった機能追加の予定はない。CI の lint の版を固定する PR #17 が残っている。

## Analysis / 分析

- [Analysis](docs/analysis.md) (Japanese): guidelines for changes, assessment, and improvements / 改修の指針・観点別の評価・改善点
- [Metrics](docs/metrics.csv): weekly commits, pull requests, and issues / 週ごとのコミット・PR・Issue など

## Features

| Feature                | Detail                                                     |
| ---------------------- | ---------------------------------------------------------- |
| **Auto-discovery**     | mDNS — zero config on the same LAN                         |
| **Encryption**         | Noise Protocol (XX handshake) per QUIC stream              |
| **Integrity**          | BLAKE3-256 hash verified on arrival                        |
| **Parallel chunks**    | Multiple QUIC streams — saturates bandwidth                |
| **Resume**             | Interrupted transfers resume from the last completed chunk |
| **Directory transfer** | Recursive folder send, tree reconstructed on receiver      |
| **Pipe mode**          | Stdin → stdout streaming between any two hosts             |
| **NAT traversal**      | STUN + relay signaling + UDP hole punching                 |
| **Compression**        | Optional zstd (`--compress`, opt-in, levels 1-9)           |

## Install

**Download a pre-built binary** from [Releases](https://github.com/flipslidersand-labs/mesh-drop/releases):

```bash
# Linux amd64
curl -L https://github.com/flipslidersand-labs/mesh-drop/releases/latest/download/meshdrop-linux-amd64 \
  -o meshdrop && chmod +x meshdrop && sudo mv meshdrop /usr/local/bin/
```

**Build from source** (requires Go 1.26+):

```bash
go install github.com/flipslidersand-labs/mesh-drop/cmd/meshdrop@latest
```

### Verify a release binary (optional)

Each release includes a `checksums.txt` signed with [cosign](https://github.com/sigstore/cosign) via Sigstore keyless signing.

```bash
# 1. Install cosign
brew install cosign   # macOS
# or: go install github.com/sigstore/cosign/v2/cmd/cosign@latest

# 2. Verify the checksum signature (downloads transparency log proof automatically)
cosign verify-blob checksums.txt \
  --bundle checksums.txt.bundle \
  --certificate-identity-regexp "https://github.com/flipslidersand-labs/mesh-drop/.github/workflows/release.yml" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"

# 3. Verify your binary matches the checksum
sha256sum --check --ignore-missing checksums.txt
```

## Usage

### LAN (same network — zero config)

```bash
# Receiver
meshdrop receive

# Sender (discovers receiver automatically via mDNS)
meshdrop send ./file.zip
meshdrop send ./mydir/          # directory
meshdrop send --chunks 8 ./big.iso   # more parallel streams
meshdrop send --compress --compress-level 9 ./big.iso   # zstd (1=fastest, 9=best, 0=default level 3)
```

When multiple receivers are found, an interactive prompt lets you choose.

### Peer trust (first connection)

The first time two hosts connect, each side asks `Trust this peer? [y/N]` on the terminal (TOFU), and remembers the answer in `known_peers`.

Without a terminal (CI, scripts, ssh without a tty) there is nothing to answer the prompt, so pre-trust the peer once on each side:

```bash
meshdrop identity          # run on each host: prints its public key (64 hex chars)
meshdrop trust <peer-key>  # run on each host with the OTHER host's key
```

Exchange the keys over a channel you trust. `--allow-no-tofu` is *not* a substitute: it only applies when the local identity cannot be loaded.

### Resume an interrupted transfer

Just re-run the same command — MeshDrop detects the `.meshdrop-state` checkpoint and skips already-transferred chunks:

```bash
meshdrop send ./huge.iso        # interrupted mid-way
meshdrop send ./huge.iso        # resumes: "skipping 3/8 chunks"
```

### Pipe mode

```bash
# Sender
tar czf - ./src/ | meshdrop send --pipe

# Receiver
meshdrop receive --pipe | tar xzf -
```

### NAT traversal (different networks)

Start a relay server on a public host:

```bash
meshdrop relay --addr :8080
```

Then:

```bash
# Receiver
meshdrop receive --relay http://your-server:8080
# Outputs: Pairing code: XXXXXXXX

# Sender
meshdrop send --relay http://your-server:8080 --code XXXXXXXX ./file.zip
```

### Web UI (drag & drop)

```bash
meshdrop ui                         # http://127.0.0.1:8765 and opens your browser
meshdrop ui --port 9000 --no-open   # different port, don't open the browser
meshdrop ui --auth-token SECRET     # require "Authorization: Bearer SECRET"
```

The UI listens on `127.0.0.1` only. It lists peers on the LAN, sends files or folders by drag & drop,
and receives incoming transfers (download them from the page).
`--auth-token` can also be set in `config.yaml`; `--discover` sets the per-poll peer discovery timeout.

### Config and diagnostics

```bash
meshdrop config init   # create a commented ~/.meshdrop/config.yaml
meshdrop config path   # print the config file path
meshdrop info          # show your external IP via STUN (--stun to pick a server)
```

Command-line flags take precedence over `config.yaml`.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│ meshdrop send                   meshdrop receive        │
│                                                         │
│  mDNS Advertise ←─────────────→ mDNS Browse            │
│                                                         │
│  QUIC dial ──────────────────→ QUIC listen              │
│                                                         │
│  Stream 0 (control)                                     │
│    Noise XX ──── Meta ────────────────────→             │
│               ←────── ResumeState ────────              │
│                                                         │
│  Stream 1..N (data, parallel)                           │
│    Noise XX ──── ChunkMeta + bytes ───────→             │
│                                                         │
│  BLAKE3-256 hash verified on completion                 │
└─────────────────────────────────────────────────────────┘
```

**Transport**: QUIC (quic-go) over UDP  
**Encryption**: Noise Protocol XX handshake per stream (flynn/noise)  
**Hash**: BLAKE3-256 (lukechampine/blake3)  
**Discovery**: mDNS / Zeroconf (grandcat/zeroconf)  
**NAT**: STUN (RFC 5389) + relay signaling + UDP hole punching

## License

MIT


## 設計判断 / Architecture decisions

[ADR 一覧](docs/adr/README.md) — 設計判断、根拠資料、未決定事項。
