# OpenWrt PPE + nss-wifi-drv for QNAP QHora-301W (Experimental)

> **Experimental branch (`ppe-nss`)** — for the production OpenWrt 25.12 + NSS 12.5 firmware, see the default [`openwrt-25.12-nss`](https://github.com/alan-yen/openwrt-ipq807x-qnap-301w/tree/openwrt-25.12-nss) branch.

Single-device OpenWrt `main` build for the **QNAP QHora-301W (`qualcommax/ipq807x`)** based directly on [`JuliusBairaktaris/openwrt-ppe-nss`](https://github.com/JuliusBairaktaris/openwrt-ppe-nss), pairing upstream Linux **`qca_edma` + `qca_ppe`** hardware offload with minimal **`kmod-nss-wifi-drv`** (NSS Core 0 Wi-Fi offload) and **`hw_ppe.qos`** PPE hardware shaping.

## Architecture Highlights

- **Upstream dataplane**: `qca_edma` + `qca_ppe` (`fw4` `flow_offloading=1` + `flow_offloading_hw=1`, `switchdev` bridging, hardware `tc` offload) instead of legacy out-of-tree `qca-nss-drv` / `qca-nss-ecm` / `qca-ssdk`.
- **Wi-Fi offload**: `kmod-nss-wifi-drv` + `CONFIG_ATH11K_NSS_WIFI=y` (loads NSS Core 0 firmware only).
- **Hardware QoS / SQM**: `qca-ppe-qos`, `luci-app-qca-ppe-qos`, and `sqm-scripts` patched with `hw_ppe.qos` (disabled by default until WAN rates are configured).
- **QNAP-301W board support**: Includes upstream `ppe-nss` fixes for ART MAC address loading, NVMEM caldata loading, and AQR113C 10G PHY reset wait.
- **Zero core-tree diffs**: All customizations live under `custom/`, `feeds.conf.default`, and `.github/workflows/build-ipq807x.yml` so future `git rebase ppe-nss/ppe-nss` stays conflict-free.

## Included Packages

- **Networking & VPN**: `tailscale`, `cloudflared`, `https-dns-proxy`, `avahi-nodbus-daemon` (with 1024 legacy-unicast reflector slots patch), `udp-broadcast-relay-redux`, `etherwake`
- **LuCI**: `luci-ssl-openssl`, `luci-theme-argon`, English + Traditional Chinese (`zh-tw`), `luci-app-sqm`, `luci-app-qca-ppe-qos`, `luci-app-tailscale-community`, `luci-app-cloudflared`, `luci-app-https-dns-proxy`, `luci-app-dns-rewrites`, `luci-app-wol-api`
- **Storage & Diagnostics**: `f2fs` / `ext4` / `exfat` / `vfat` + USB3/UAS, `zram-swap`, `pstore` / `ramoops`, `ethtool-full`, `tc-full`, `dcb`, `devlink`, `devmem`

## Building

### GitHub Actions
Run **Actions → Build QNAP-301W → Run workflow** on branch `ppe-nss` (uses `.github/workflows/build-ipq807x.yml` from `ppe-nss`; defaults to `prerelease: true`, `make_latest: false`).

### Local Build
```bash
./custom/scripts/prepare.sh --config
make download -j"$(nproc)"
make -j"$(nproc)"
```

## Flashing Notes (Migrating from `openwrt-25.12-nss`)

- Because `ppe-nss` replaces legacy NSS/ECM with `qca_ppe` + `fw4` hardware flow offloading, a **clean flash (do not keep legacy NSS settings)** is strongly recommended when testing this branch for the first time.
- If migrating with keep-settings, `99-ppe-nss-pins` automatically enables `firewall.@defaults[0].flow_offloading=1` and `flow_offloading_hw=1` and removes stale `/etc/config/{nss,nssqos,ecm,pbuf,skb_recycler}` files.
