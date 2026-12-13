# Whole-Home Wi-Fi Expansion: Option Analysis

Release **1.12.1** · December 13, 2026 · US edition

This report compares 22 designs for a home built around a stock ASUS RT-BE92U.
The target is a 6 GHz-only Wi-Fi network for a Beelink GTR9 Pro. The primary
router keeps DHCP, AdGuard DNS over TLS and a Samba share on a USB SSD.

## Recommendation

**[medium]** If only the fixed PC needs a stronger connection, try Ethernet to
the PC first. For room-wide coverage, add a second RT-BE92U as a wired AiMesh
node. Keep the working WAN assignment. Use a free 10G LAN port on a qualified
channel or a 2.5G LAN port. A wired RT-BE90U or ZenWiFi BT6 may cost less.
Compare local port requirements and delivered costs on pages 3 and 8.

**[high]** ASUS documents [10G and 2.5G wired backhaul](https://www.asus.com/us/networking-iot-servers/whole-home-mesh-systems/wifi-7/asus-rt-be92u/).
For [Wi-Fi 7 MLO backhaul](https://www.asus.com/us/support/faq/1057733/),
plan a direct wireless hop between matching models. Check the
[6 GHz radio assignment](https://www.asus.com/support/faq/1048088/)
even on a wired node. A dedicated backhaul can reserve this band.

Every eligible design needs a trial of the actual 6 GHz-only profile.
Check the chosen service limits and all three mandatory requirements.
A 2.5G Ethernet link cannot prove 2,500 Mb/s of TCP payload.
The ECB7250 bridge falls below that optional target. A slower bridge
may still meet the household workload.

## Release files

| File | Purpose |
| --- | --- |
| [wifi-expansion-report-v1.12.1.pdf](wifi-expansion-report-v1.12.1.pdf) | Report, 20 US Letter portrait pages |
| README.md | Scope, navigation and verification |
| [CHANGELOG.md](CHANGELOG.md) | Release history, newest first |
| [LICENSE](LICENSE) | Original MIT license and attribution |

## Report navigation

| Pages | Contents |
| --- | --- |
| 1–2 | Recommendation, topology, reported network and R1–R6 |
| 3–4 | ASUS models, third-party kits, UniFi and GL.iNet |
| 5–6 | Ethernet, MoCA, wireless backhaul and PHY calculations |
| 7–8 | Decision matrix, US pricing and regulatory context |
| 9 | P0–P8 deployment and rollback |
| 10 | V1 association and V2 throughput in fish on CachyOS |
| 11 | V3 latency, V4 roaming and V8 active backhaul |
| 12 | V5 DNS and DoT, V6 Samba and V7 DHCP |
| 13–14 | U1–U16, acceptance rules and glossary |
| 15–19 | 107 references with clickable titles and printed URLs |
| 20 | Worksheet for one test location |

Print page 20 separately at actual size. The matrix uses words as well as
shading. Prices reflect the listed variant and check date. Verify the
checkout total and installed firmware before ordering. Where direct access
was limited, the report identifies indexed publisher material. The FCC
discussion uses dated notices. The live Covered List was unavailable.

The archive contains no site measurements. A model specification cannot
verify the local settings, the active backhaul or application throughput.
Keep configuration exports private. Substitute the actual interface,
addresses and share name before using the field commands on pages 10–12.

## Verify the report

The PDF in the ZIP is 119,160 bytes. Use that extracted copy for the
SHA-256 check. A separately downloaded PDF can have different bytes.
Run these commands in fish from the extracted release directory with
Coreutils, qpdf and Poppler installed.

```fish
set report wifi-expansion-report-v1.12.1.pdf
printf '%s  %s\n' 47996703fcab125f68bfee9512edd25151b96dbd5fa6947141281387e7bc6ca8 "$report" | sha256sum --check -
qpdf --check "$report"
pdfinfo "$report" | grep -E '^(Title|Subject|Pages|Page size|File size|Optimized):'
pdffonts "$report"
```

Expect the checksum check to return `OK`. The report has 20 pages,
612 × 792 points, edition v1.12.1 in the subject and four embedded font
subsets. Expect both `emb` and `uni` to read `yes` for each face.
The embedded families are IBM Plex Sans (regular and bold), Inter (bold)
and DejaVu Sans Mono. The digest checks the PDF against this README.
It does not authenticate the release. The standard PDF layout reports
`Optimized: no`. This is expected.

## Versioning and license

Release X.Y.0 uses edition vX.Y. Patch releases use vX.Y.Z. The original
MIT license covers the report and release documents. Earlier changelog
entries retain their historical wording.
