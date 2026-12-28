# OpenWrt 19.07 — TP-Link TL-WR840N v6.20 Build Guide

Clean OpenWrt `19.07` (Linux `4.14.275`, GCC `7.5.0` / musl) bringup for **TP-Link TL-WR840N v6.20** (MT7628AN, 4 MB flash / 32 MB RAM).

All host fixes for modern Linux (Python 3, GCC 15 `-std=gnu17` / `cmake` / `libelf` / `libjson-c` / `jsonfilter`, `e2fsprogs`, `bc`, `squashfskit4` `uutils` `date`) and pinned `feeds.conf.default` entries are already committed on all three firmware branches.

## Branches

| Branch | Packages | `sysupgrade.bin` | Estimated `/overlay` | Summary |
|---|---:|---:|---:|---|
| `openwrt-19.07` | `76` | `3,605,268` B | `448 KB` | Clean base + first-boot open Wi-Fi (`OpenWrt`) + Dropbear ECC |
| `openwrt-19.07-minimal` | `64` | `3,277,595` B | `768 KB` | Trimmed SSH-only (`-IPv6`, `-opkg`, `-failsafe`, `-KALLSYMS`/`SYSRQ`/`SWAP`, `wpad-mini`; keeps PPP/PPPoE & Dropbear ECC) |
| `openwrt-19.07-luci` | `86` | `3,605,277` B | `448 KB` | Minimal + HTTP-only vanilla LuCI (`bootstrap` sole theme, `luci-proto-ppp`, no TLS/IPv6/extra themes) |

## 1. Host Prerequisites (Ubuntu / Debian)

```bash
sudo apt update
sudo apt install -y build-essential libncurses-dev zlib1g-dev gawk git \
  gettext libssl-dev xsltproc rsync wget unzip python3 python3-setuptools \
  file
```

Build as a normal user (not `root`).

## 2. Clone & Build

### `openwrt-19.07` (clean base)

```bash
git clone -b openwrt-19.07 --single-branch https://github.com/RahulPalXDA/OpenWRT.git openwrt-19.07
cd openwrt-19.07
cp diffconfig .config
make defconfig
make -j$(nproc)
```

### `openwrt-19.07-minimal` (trimmed SSH-only + PPP/PPPoE)

```bash
git clone -b openwrt-19.07-minimal --single-branch https://github.com/RahulPalXDA/OpenWRT.git openwrt-minimal
cd openwrt-minimal
cp diffconfig .config
make defconfig
make -j$(nproc)
```

### `openwrt-19.07-luci` (minimal + HTTP-only LuCI)

`feeds/` is gitignored, so fetch `luci` and `packages` (`cgi-io`) and apply the GCC 14+/15 fix to `luci-base`:

```bash
git clone -b openwrt-19.07-luci --single-branch https://github.com/RahulPalXDA/OpenWRT.git openwrt-luci
cd openwrt-luci

./scripts/feeds update luci packages
./scripts/feeds install -p luci \
  luci-base luci-lib-ip luci-lib-jsonc luci-lib-nixio \
  luci-mod-network luci-mod-status luci-mod-system \
  luci-proto-ppp luci-theme-bootstrap
./scripts/feeds install -p packages cgi-io

# Required on GCC 14+/15 hosts (feeds/ is gitignored)
sed -i 's/^\tcc -o contrib\/lemon/\tcc -std=gnu17 -o contrib\/lemon/' \
  feeds/luci/modules/luci-base/src/Makefile

cp diffconfig .config
make defconfig
make -j$(nproc)
```

*(Replace `https://github.com/RahulPalXDA/OpenWRT.git` with `git@github.com:RahulPalXDA/OpenWRT.git` to clone over SSH.)*

## 3. Switching Branches

```bash
git fetch origin
git checkout openwrt-19.07-minimal   # or openwrt-19.07 / openwrt-19.07-luci
cp diffconfig .config
make defconfig
make clean
make -j$(nproc)
```

Run the feed install and `sed` steps above once if switching to `openwrt-19.07-luci`.

## 4. Build Outputs (`bin/targets/ramips/mt76x8/`)

- `openwrt-ramips-mt76x8-tplink_tl-wr840n-v6.2-squashfs-factory.bin` — flash from stock TP-Link web UI (`http://192.168.0.1/`)
- `openwrt-ramips-mt76x8-tplink_tl-wr840n-v6.2-squashfs-sysupgrade.bin` — upgrade from existing OpenWrt (`sysupgrade -n`)
- `openwrt-ramips-mt76x8-tplink_tl-wr840n-v6.2-squashfs-tftp-recovery.bin` — U-Boot TFTP recovery (rename to `tp_recovery.bin`, server IP `192.168.0.66`)

## 5. First-Boot Setup

1. Connect to the open **`OpenWrt`** Wi-Fi network.
2. Access `ssh root@192.168.1.1` (ECC host key supported natively) — or `http://192.168.1.1/` on `openwrt-19.07-luci`.
3. Set a root password and enable WPA2 immediately:

```sh
passwd
uci set wireless.default_radio0.encryption='psk2'
uci set wireless.default_radio0.key='YOUR_STRONG_PASSWORD'
uci commit wireless
wifi reload
```

## 6. Flashing Over SSH (Fresh Flash, No Settings Preserved)

Use **`sysupgrade.bin`** (not `factory.bin` — `factory.bin` is only for the stock TP-Link web UI).

### From your computer

```bash
IMG="bin/targets/ramips/mt76x8/openwrt-ramips-mt76x8-tplink_tl-wr840n-v6.2-squashfs-sysupgrade.bin"

# 1. Print expected SHA-256 locally
sha256sum "$IMG"

# 2. Copy image to router RAM (/tmp)
scp -O "$IMG" root@192.168.1.1:/tmp/fw.bin
```

*(If your router's current OpenWrt doesn't have `sftp-server`, `-O` forces legacy SCP protocol. If it lacks Dropbear ECC, add `-oHostKeyAlgorithms=+ssh-rsa -oPubkeyAcceptedAlgorithms=+ssh-rsa` to `scp` and `ssh`.)*

### On the router (`ssh root@192.168.1.1`)

```sh
# 3. Verify SHA-256 matches the output from step 1
sha256sum /tmp/fw.bin

# 4. Dry-run compatibility check
sysupgrade -T /tmp/fw.bin

# 5. Flash cleanly without preserving any settings (-n)
sysupgrade -n -v /tmp/fw.bin
```

Wait ~30–60 seconds without unplugging power. The router will reboot with factory defaults and broadcast the open **`OpenWrt`** Wi-Fi network at `192.168.1.1`.
