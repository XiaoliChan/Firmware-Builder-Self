# Firmware-Builder-Self

Personal OpenWrt firmware builder powered by GitHub Actions and **seed configs** (modeled after [Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder)'s `seed -> make defconfig` workflow).

## Build Targets

| Device | Role | Source / Branch | Target | Seed | Overlay | Flashable Image |
|---|---|---|---|---|---|---|
| x86-64 box | Main router (gateway) | [immortalwrt](https://github.com/immortalwrt/immortalwrt) `master` | `x86/64` generic | `configs/x86.seed` | `configs/immortalwrt.files/` | `immortalwrt-x86-64-generic-ext4-combined-efi.img.gz` |
| JDCloud RE-SP-01B | Wireless AP | [immortalwrt](https://github.com/immortalwrt/immortalwrt) `master` | `ramips/mt7621` | `configs/jdcloud.seed` | `configs/immortalwrt.files/` | `*-squashfs-sysupgrade.bin` |
| Redmi AX6 | Wireless AP (PPE + NSS Wi-Fi) | [openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss) `ppe-nss` (Linux 7.3) | `qualcommax/ipq807x` | `configs/redmi-ax6-ppe-nss.seed` | `configs/redmi-ax6-ppe-nss.files/` | `*-squashfs-sysupgrade.bin` (sysupgrade-only) |

> **Flashing note**: All targets ship with OpenSSH (Dropbear removed; root login enabled via `etc/ssh/sshd_config.d/10-root-login.conf`). The Redmi AX6 build produces sysupgrade images only — install stock OpenWrt first if you are not already running it.

## How It Works

```text
configs/<name>.seed ────────┐
configs/feeds.<line> ───────┤
patches/feeds/<line>/ ──────┼─▶ scripts/prepare-build.sh
configs/<line>.files/ ──────┘        │
                                     ├─ 1. Inject custom feeds into feeds.conf (--prepend / append, idempotent)
                                     ├─ 2. Apply scoped feed patches: patches/feeds/<line>/<feed>/*.patch
                                     ├─ 3. Copy seed → .config and run make defconfig
                                     ├─ 4. Hard check: fail if any explicit =y symbol in seed was dropped
                                     ├─ 5. Disable CONFIG_FEED_* for non-default custom feeds
                                     └─ 6. Rsync --files overlay into source tree files/
```

- **Intent-only seeds**: Seeds declare only target/profile choices, toolchain/hardening options, and desired packages; `make defconfig` resolves dependencies automatically across upstream updates.
- **Hard symbol verification**: Kconfig silently drops renamed symbols or entries with unmet dependencies. `prepare-build.sh` asserts every explicit `=y` line in the seed survives in `.config` and aborts with the missing list if not.

## CI Workflows & Caching

| Workflow | Devices | Push Trigger Paths | Release Tags |
|---|---|---|---|
| `.github/workflows/immortalwrt.yml` | `x86-64`, `jdcloud-re-sp-01b` | `configs/x86.seed`, `configs/jdcloud.seed`, `configs/feeds.immortalwrt`, `configs/immortalwrt.files/**`, `patches/feeds/immortalwrt/**`, `scripts/**`, workflow file | `immortalwrt-<device>-<YYYYMMDD>` |
| `.github/workflows/ppe-nss-redmi-ax6.yml` | `redmi-ax6` | `configs/redmi-ax6-ppe-nss.*`, `configs/feeds.nss`, `patches/feeds/ax6/**`, `scripts/**`, workflow file | `ppe-nss-redmi-ax6-<YYYYMMDD>` |

- **Triggers**: Automatic on scoped pushes to `main`, or manual via `workflow_dispatch`. Changes to one build line do not trigger the other.
- **Caching**:
  - `dl/` is cached incrementally per device and saved right after `make download` only when new tarballs are fetched (`grew == 1`).
  - `.ccache` is keyed by `HEAD:toolchain` tree hash + toolchain `.config` options + host `gcc`/`as` versions, saved with `if: always()` (`CCACHE_MAXSIZE=3G` per device to stay comfortably within GitHub's 10 GB repo cache quota).
  - Prebuilt `staging_dir`/`build_dir` toolchain caches are intentionally omitted (timestamp invalidation on fresh checkouts forces rebuilds anyway while exhausting the cache quota).
- **Build times** (4-core `ubuntu-26.04` runners): ~1.2–1.5h cold, ~50min–1.2h with warm `ccache`.
- **Traceability**: Every Release includes both the build seed and the resolved `config-full.defconfig`.

## Redmi AX6 (`ppe-nss`) Notes

The IPQ807x SoC uses three layers on this build line:

- **EDMA** — Ethernet DMA driver (mainline OpenWrt; moves CPU-bound packets).
- **PPE** — Switch-side hardware flow-table engine (mainline OpenWrt; handles wired routing/NAT via fw4 flowtable, bridging/multicast snooping via switchdev, and wired SQM via `tc` qdisc offload + `qca-ppe-qos` + `sqm-scripts` `hw_ppe` fork).
- **NSS** — Dedicated acceleration cores running closed firmware (`nss-firmware` 12.5 default, 11.4 bundled) via `nss-wifi-drv` for Wi-Fi data-path offload only. The legacy vendor NSS stack (`qca-nss-drv`/ECM/`sqm-nss`) was archived upstream and dropped.

Useful runtime toggles on the AX6:

```sh
# Disable NSS Wi-Fi offload
uci set nss-wifi.general.offload='0' && uci commit nss-wifi && reboot

# Switch NSS firmware to 11.4 (required for 802.11s mesh)
uci set nss-wifi.general.firmware='11.4' && uci commit nss-wifi && reboot
```

**Intentional differences from upstream `Qualcommax_NSS_Builder`**:
- Single-device self-use build: omits `CONFIG_ALL_KMODS`, `CONFIG_ALL_NONSHARED`, `CONFIG_IB`, custom kmod APK feeds/GitHub Pages, `luci-app-bcp38`, and `999-QOL_config`.
- Sets `CONFIG_RUST_TOOLCHAIN_NONE=y` (under `CONFIG_RUST_TOOLCHAINOPTS=y`): disables kernel/host Rust so Linux 7.3 + `EXPERIMENTAL=y` does not pull in `tools/llvm-bpf` and `tools/rust`/`bindgen` (~1.5h build overhead) for zero Rust packages in this image, while saving ~116 KB of kernel size.
- Syncs upstream `lib/upgrade/keep-apk-conffiles.sh` so runtime-created conffiles tracked by `apk` survive `sysupgrade`.

## Modifying Configs

1. Edit the relevant `configs/*.seed` file directly (file headers document origin and trade-offs).
2. To verify symbols locally before pushing:
   ```sh
   cd ~/openwrt
   cp <repo>/configs/<name>.seed .config && make defconfig
   ```
3. To explore options interactively: run `make menuconfig`, inspect minimal deltas with `./scripts/diffconfig.sh`, and copy **only intent-level lines** back into the seed.

Seed provenance (archived originals live under `reference/`):
- `configs/x86.seed` — distilled from `reference/immortalwrt-x86.config` (nftables Passwall + v2ray-geoip/geosite, AdGuardHome, ZeroTier, USB storage).
- `configs/jdcloud.seed` — distilled from `reference/immortalwrt-jdcloud-selector.txt` (mt7621 AP, EIP93 hardware crypto, `wpad-openssl`, `apk-openssl`).
- `configs/redmi-ax6-ppe-nss.seed` — Builder `ppe-nss` offload/toolchain stack + user picks (`wpad-openssl`, `dawn`, `collectd`, ops tools) from `reference/openwrt-ipq-redmi-ax6.config`.

## Repository Layout

```text
├── .github/workflows/
│   ├── immortalwrt.yml              # x86-64 + jdcloud matrix
│   └── ppe-nss-redmi-ax6.yml        # Redmi AX6 single-device pipeline
├── configs/
│   ├── x86.seed                     # ImmortalWrt x86-64 seed
│   ├── jdcloud.seed                 # ImmortalWrt JDCloud RE-SP-01B seed
│   ├── redmi-ax6-ppe-nss.seed       # openwrt-ppe-nss Redmi AX6 seed
│   ├── feeds.immortalwrt            # passwall feeds (prepended)
│   ├── feeds.nss                    # nss-firmware + luci-app-ppe-qos feeds
│   ├── immortalwrt.files/           # rootfs overlay for ImmortalWrt line
│   └── redmi-ax6-ppe-nss.files/     # rootfs overlay for AX6 line (SSH + apk conffiles)
├── patches/feeds/<line>/<feed>/     # scoped feed patches (ax6 / immortalwrt)
├── scripts/prepare-build.sh         # shared build preparation & hard-check script
└── reference/                       # archived baseline configs (not used in builds)
```

## Upstream References

- [immortalwrt/immortalwrt](https://github.com/immortalwrt/immortalwrt) — ImmortalWrt `master`
- [JuliusBairaktaris/openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss) — OpenWrt main + PPE drivers + NSS Wi-Fi offload (`ppe-nss`; see [Migrating from edma-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss/wiki/Migrating-from-edma-nss))
- [JuliusBairaktaris/Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder) — Reference seed-mode & `ppe-nss` build recipes
- [JuliusBairaktaris/nss-packages](https://github.com/JuliusBairaktaris/nss-packages) (`ppe-nss`) & [JuliusBairaktaris/luci](https://github.com/JuliusBairaktaris/luci) (`luci-app-ppe-qos`) — AX6 custom feeds
- Passwall feeds: see [`configs/feeds.immortalwrt`](configs/feeds.immortalwrt)
