# Changelog

This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
The RT-BE92U Wi-Fi report uses vX.Y for X.Y.0 releases and vX.Y.Z for patches.

## Documentation corrections - 2026-12-16

### Verification and field tests

- Replaced the secondary chipset reference with Wi-Fi Alliance certificate WFA126057 and distinguished the reference design from installed hardware.
- Updated US listing dates and clarified which checks rely on indexed FCC and firmware records.
- Restricted the Samba read test to an explicit local account and one known file. Excluded inherited password sources for that command.
- Added [examples for incomplete evidence](README.md#decide-when-the-evidence-is-incomplete), firewall scope and roaming timing limits.
- Replaced handwriting fields and checkboxes with a [worked trial](wifi-expansion-report-v1.12.1.pdf#page=20). The example shows why a faster connection can still leave a required service unverified. Retained 20 pages, 107 references and 22 designs.

### Added

- Added a [V2 median example](README.md#calculate-the-trial-medians) in report order, download first. The commands run the upload first.
- Linked the MT7925 certificate, radio limits and [Linux PCI identifiers](README.md#field-notes-for-cachyos).
- Documented [FCC waiver and approval dates](README.md#check-the-us-model-before-ordering). Product-line approval alone cannot confirm a device grant.

### Changed

- Confirmed RT-BE92U build `3.0.0.6.102_40497` and distinguished per-node wired priority from mandatory Ethernet backhaul.
- Separated Internet Speedtest from LAN measurements and [PC limits from bridge limits](README.md#which-link-limits-the-result) in V8.
- Clarified Samba credentials, DHCP renewal evidence and the control test for the 2,500 Mb/s bridge target. Distinguished radio events from successful replies during roaming.
- Updated [PDF verification](README.md#verify-the-document) for v1.12.1. Retained all 22 designs. Prices and availability reflect the dates shown.

### Security

- Added WPS checks after pairing and rollback on page 9. Explained how to [troubleshoot discovery](README.md#pairing-and-recovery-on-page-9) without weakening security.

## Documentation corrections - 2026-12-15

### Added

- Added a baseline test for the weak spot, backup steps for reused nodes and [managed access point recovery](README.md#if-two-managed-access-points-replace-asus-wi-fi).
- Restored worksheet fields for ISP plan and node location. Separated raw readings from medians.

### Changed

- Updated the US BQ16 Pro one-pack price, chart and matrix.
- Clarified gateway and radio settings, MLO compatibility, 6 GHz access, roaming gaps and DHCP leases.

### Fixed

- Repaired table wrapping, monospace text and navigation in the 20-page report. Tagged headings, tables, figures, links and commands.

### Security

- Distinguished Strict from Opportunistic DNS over TLS (DoT) and explained the limits of cached replies.
- Flagged the GoodCloud advisory for previously deployed Flint devices.

## 1.12.1 - 2026-12-13

### Added

- Added the RT-BE92U over an ECB7250 bridge as the 22nd design. Separated port speeds, bridge capacity and client throughput.
- Expanded field tests to three pages and moved the original worksheet to page 20. The current edition uses a worked example there.

### Changed

- Required recovery access, backups and evidence for each service and workload limit.
- Required a 6 GHz-only test per eligible node and roaming measurements in both directions.
- Clarified the first wireless MLO hop, wired discovery, shared radio settings and mesh-wide backhaul changes.
- Standardized TCP units, targets and trials. Specified checks for authenticated DNS, private share reads and lease renewals.
- Updated US listings and both Flint builds. Expanded the references to 107.

## 1.12.0 - 2026-12-12

### Added

- Added wired ZenWiFi BT6 to the 20 earlier scenarios. Grouped some third-party roles by example.
- Added port assignments, US pack sizes, dated prices, 105 sources, fish commands and a printable worksheet on page 19.

### Changed

- Prioritized direct Ethernet for a fixed PC and a matched RT-BE92U for room-wide Wi-Fi.
- Separated device support from local acceptance. Distinguished client DNS from upstream DoT, DHCP settings from renewed leases and link rates from throughput.
- Replaced fixed Cat6 distance and relay assumptions with cabling guidance and a two-hop model.

### Removed

- Removed weighted cost bands, assumed wireless failures and comparative speed guarantees.

### Fixed

- Corrected mixed-model MLO, 6 GHz access, managed access point power budgets and model-specific Flint firmware guidance.
- Corrected BN12 US availability and distinguished sales notices, conditional approvals, device grants and update waivers.

## 1.11.0 - 2026-11-21

### Changed

- Listed Ubiquiti’s $189 U7 Pro price beside SHI’s $200 MSRP. Figures 7 and 8 used $200.
- Labeled AiMesh recognition of a MoCA bridge as an inference. Limited the Flint 3 citation from RTINGS to range.

## 1.10.0 - 2026-11-21

### Changed

- Documented custom DoT and DoH in the GL.iNet 4.9 admin panel, eliminating the need for SSH. Identified the Network Storage app.
- Distinguished the Flint 4’s $299 US preorder from retail availability.

### Removed

- Removed an unsupported SMB version claim.

## 1.9.0 - 2026-11-21

### Added

- Added 6 GHz ratings for ZenWiFi BT8 (8,643 Mb/s, 3×3) and UniFi Dream Router 7 (5,700 Mb/s, 2×2).
- Recorded ASUS conditional approval through 2028-03-06 and the qualifying update waiver through at least 2029-01-01.

### Changed

- Kept October prices. Recorded BN12 shipments outside the US from 2026-10-21 and unresolved Flint 4 authorization.
- Updated R3 for ASUS 802.11k/v and GL.iNet 4.10 mesh support. Documented VLAN controls and the Dream Router 7’s lack of USB.

### Fixed

- Clarified that DHCP assigns the Flint 3 management address in AP and WDS modes.

## 1.8.0 - 2026-10-29

### Changed

- Defined cost bands and marked the Flint 4 unavailable for US purchase.
- Clarified P4 backups and distinguished AP and Media Bridge modes from AiMesh bridging. Use the [current backup instructions](README.md#run-a-reversible-trial) before changes.

## 1.7.0 - 2026-10-08

### Added

- Expanded the matrix to 20 options with RT-BE90U, ZenWiFi BQ16 Pro, ZenWiFi BE5000 Pro, RT-BE82U and RT-BE58 Go.
- Identified RT-BE90U as a lower-cost alternative on 2.5 Gb/s backhaul and added risks U15 and U16.

## 1.6.0 - 2026-10-03

### Added

- Added page references, figure 8, a requirements table, risk timing and a worksheet outcome field.
- Added the README, changelog and MIT license.

### Fixed

- Corrected the glossary and made repeat PDF builds byte-identical.

## 1.5.0 - 2026-10-03

### Added

- Added the overview, worksheet and figures comparing ports, airtime and rankings.

### Removed

- Removed the source list and 129 citation markers from this edition.

### Fixed

- Qualified the US availability claims for BN12 and Flint 4.

## 1.4.0 - 2026-10-03

### Added

- Evaluated Flint 3 and Flint 4 as routers and flagged US regulatory uncertainty.

## 1.3.0 - 2026-10-03

### Fixed

- Kept citation markers beside the claims they supported.

## 1.2.0 - 2026-10-02

### Added

- Added decision and price figures and three comparison tables.

### Changed

- Revised the 10 Gb/s Cat6 estimates to 37 m and 55 m. Version 1.12.0 superseded those fixed distances.

## 1.1.0 - 2026-10-01

### Fixed

- Incorporated corrections from the first review.

## 1.0.0 - 2026-10-01

### Added

- Published the first Wi-Fi expansion report.
