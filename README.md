# go2rtc (ICSee DVRIP Fix)

Fork of [AlexxIT/go2rtc](https://github.com/AlexxIT/go2rtc) v1.9.14 with a fix for ICSee / DVRIP cameras.

## What Changed

**`pkg/dvrip/client.go`** — 1 file, 2 lines changed.

Some ICSee/DVRIP cameras (common in cheap Chinese IP cameras) send DVRIP JSON responses ending with a single null byte (`\x00`) instead of the protocol-standard `\x0A\x00` suffix.

The original code hard-trimmed 2 bytes from the response:

```go
// Before (original)
if err = json.Unmarshal(b[:len(b)-2], &res); err != nil {
```

This truncated the JSON closing brace `}`, causing:

```
webrtc/offer: streams: unexpected end of JSON input
```

The fix uses `bytes.TrimRight` to strip any trailing null bytes and newlines:

```go
// After (fixed)
b = bytes.TrimRight(b, "\x00\n")
if err = json.Unmarshal(b, &res); err != nil {
```

This makes the parser resilient to cameras that send `\x00`, `\x0A\x00`, or no trailing bytes at all.

## Build from Source

```bash
# Install Go 1.22+
wget https://go.dev/dl/go1.22.5.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.22.5.linux-amd64.tar.gz
export PATH=/usr/local/go/bin:$PATH

# Clone and build
git clone https://github.com/HansHans135/go2rtc.git
cd go2rtc
go build -o go2rtc .
```

The binary will be at `./go2rtc` (~27MB).

## Docker

```bash
# Build image
docker build -t go2rtc .

# Run
docker run -d \
  --name go2rtc \
  --restart unless-stopped \
  --network host \
  -v /opt/go2rtc/config:/config \
  go2rtc
```

Or use the included `docker-compose.yml`:

```bash
docker compose up -d
```

### Docker with existing config

```yaml
# docker-compose.yml
services:
  go2rtc:
    build: .
    container_name: go2rtc
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./go2rtc.yaml:/config/go2rtc.yaml
```

## Configuration

Create `go2rtc.yaml`:

```yaml
streams:
  icsee_camera:
    # DVRIP stream (main video + audio)
    - dvrip://username:password@192.168.x.x:34567?channel=0&subtype=0
    # Two-way audio backchannel (optional)
    - dvrip://username:password@192.168.x.x:34567?backchannel=1
```

### Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `username` | admin | Camera username (set in ICSee app) |
| `password` | admin | Camera password (set in ICSee app) |
| `port` | 34567 | DVRIP protocol port |
| `channel` | 0 | Camera channel (0 for single cam) |
| `subtype` | 0 | 0 = Main stream (HD), 1 = Extra stream (SD) |
| `backchannel` | - | Set to `1` for two-way audio |

## Running

```bash
# Direct
./go2rtc

# With custom config
./go2rtc -config /path/to/go2rtc.yaml

# Systemd service
sudo cat > /etc/systemd/system/go2rtc.service << 'EOF'
[Unit]
Description=go2rtc
After=network.target

[Service]
Type=simple
ExecStart=/opt/go2rtc/go2rtc
Restart=on-failure
RestartSec=5
WorkingDirectory=/opt/go2rtc

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now go2rtc
```

Web UI: `http://your-ip:1984`

## Upstream

All credit to [AlexxIT](https://github.com/AlexxIT) for the amazing go2rtc project. This fork exists solely to fix the DVRIP trailing null byte issue for ICSee cameras until it's merged upstream.

- Upstream: https://github.com/AlexxIT/go2rtc
- Issue: https://github.com/AlexxIT/go2rtc/issues/633
