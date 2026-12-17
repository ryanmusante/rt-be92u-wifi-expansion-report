# Whole-home Wi-Fi expansion with the ASUS RT-BE92U

**[Open the 20-page report](wifi-expansion-report-v1.12.1.pdf)** · [Choose a path](#choose-a-path) · [Test a node](#run-a-reversible-trial) · [CachyOS checks](#field-notes-for-cachyos) · [Changelog](CHANGELOG.md)

US edition v1.12.1 · Published 13 December 2026 · Revised 16 December 2026

**[medium] If only the Beelink GTR9 Pro needs a better connection, try Ethernet first.**

For room-wide coverage, test a second RT-BE92U using wired AiMesh. Keep the
working WAN assignment. Use a free 10G LAN port on a qualified cable run
or a free 2.5G LAN port. The node bridges clients to the
primary, which keeps routing, DHCP, AdGuard DNS over TLS and the USB SSD share.

The report compares 22 designs. The reported PC, network name, gateway
services and radio settings all need local confirmation. No site tests are
included.

## Choose a path

| Available connection | Preferred trial | What could change the decision |
| --- | --- | --- |
| Free 10G LAN and suitable cable | Matched RT-BE92U, primary LAN to node WAN | Each RT-BE92U has a single 10G port. This path consumes both. |
| Free 2.5G LAN | RT-BE90U or matched RT-BE92U | A less expensive BT6 has a 2.5G uplink but only 1G local LAN ports. |
| Coax alone | Check the shared path, provider restrictions, filters and installed cost | The ECB7250 can carry a useful workload below the optional TCP target. |
| No usable cable path | Trial a matching node with a good signal from the primary | A dedicated wireless backhaul can take 6 GHz away from clients. |

**[high]** ASUS documents the [RT-BE92U port layout](https://www.asus.com/us/networking-iot-servers/wifi-routers/asus-wifi-routers/asus-rt-be92u/techspec/),
[backhaul priority](https://www.asus.com/support/faq/1044184/) and
[shared 6 GHz operation](https://www.asus.com/support/faq/1048088/).
With this Wi-Fi 7 primary, plan [MLO backhaul](https://www.asus.com/us/support/faq/1057733/)
only on a direct wireless hop to the same model. The first hop is the link to
the primary. Pairing order alone cannot establish the active path. ASUS
limits Wi-Fi 7 MLO backhaul to one such node. A node without MLO can
lose its 6 GHz broadcast when the primary has MLO enabled. Check the actual
[combination and firmware](https://www.asus.com/us/support/faq/1035087/).

## Run a reversible trial

**[high] Check firmware by model.** On December 16, 2026 the
[ASUS US firmware list](https://www.asus.com/us/supportonly/rt-be92u/helpdesk_bios/)
listed `3.0.0.6.102_40497` as the newest build, dated October 12. Its release notes
include a protection change during AiMesh enrollment. Record each unit’s
full build at P0 and P7. Recheck the [ASUS advisory index](https://www.asus.com/security-advisory/)
before pairing. A current download listing alone cannot confirm coverage
of every advisory for the firmware family.

1. **Protect the original setup on page 9.** Use a trusted wired admin connection.
   Keep an encrypted [settings export](https://www.asus.com/us/support/faq/1001376/)
   and a separate SSD backup. Record the working WAN, firmware, ports and
   services. Save any needed settings on the joining unit before an update or reset.
   A reset erases the node’s settings. Confirm ownership and the label before resetting only the designated trial node. Leave the primary intact. Never restore a suspect configuration.
2. **Set limits before changing anything.** Use the [worked example](wifi-expansion-report-v1.12.1.pdf#page=20)
   to choose workload limits for each location. At P0, run V1–V3 at the weak spot.
   Use a connected spot for V5–V7 if necessary. Mark a missing link explicitly.
   V4 and V8 require the new node.
3. **Pair one node using P5–P6.** Use a single uplink. Leave Ethernet Backhaul
   Mode off if any node depends on radio or needs wireless fallback. Check the
   6 GHz client profile on the primary and the node.
4. **Repeat the tests at P7.** Match the peer, location and load. Use the
   [field tests](wifi-expansion-report-v1.12.1.pdf#page=10) and
   [acceptance rules](wifi-expansion-report-v1.12.1.pdf#page=14).
   An unknown required result keeps the decision open. On a mandatory failure,
   use [P8](wifi-expansion-report-v1.12.1.pdf#page=9) and verify the original services.

### Pairing and recovery on page 9

- **P5** · Confirm the trial node, firmware and reset state. Keep the units
  1–3 m apart. Try [primary LAN to node WAN](https://www.asus.com/us/support/faq/1035140/)
  with one cable. Confirm the port role on the [RT-BE92U](https://dlcdnets.asus.com/pub/ASUS/wireless/RT-BE92U/E27501_RT-BE92U_UM_v2_EAA_WEB.pdf#page=7).
- **P5 and P8** · [ASUS troubleshooting](https://www.asus.com/us/support/faq/1035087/)
  includes Wi-Fi Protected Setup (WPS) among the discovery checks. If policy
  requires WPS off, keep it off and pause if pairing still fails. Ask ASUS
  for a supported enrollment path. Verify the approved WPS state after
  pairing or rollback, including on every reachable node.
- **P6** · [WAN First](https://www.asus.com/support/faq/1044184/) prioritizes
  a wired path for one node. Ethernet Backhaul Mode requires a wired path
  for every node. Check the actual uplink under load in V8.

### If two managed access points replace ASUS Wi-Fi

Keep a wired path to the ASUS gateway. Record
its radio settings before switching its Wi-Fi off. In V1, V4 and V8, use
the new system’s controller for both APs. Map each BSSID to its AP and
band. Match the client’s active Wi-Fi MAC address and record the uplink
and steering policy. Check the handoff in both directions. If a reading
is unavailable, leave that result open. Continue to verify DNS, storage
and DHCP on the ASUS gateway in V5–V7. To roll back, use the wired admin
connection, take the two trial APs offline and restore the original ASUS
radio settings. Match the client to the original BSSID, check coverage and
repeat the gateway service tests.

## Decide whether to keep the node

| Requirement | Evidence to collect |
| --- | --- |
| R1 · Mandatory coverage | Verify the **6 GHz-only** profile for `ASUS_68-6G`, WPA3 and protected management frames. Match the client to the node and record its BSSID, frequency, width and rate. |
| R2 · Mandatory gateway services | Check settings, authenticated DoT evidence, a restricted Samba file read and a fresh DHCP lease through the node. |
| R3 · Mandatory common management | Confirm both APs and steering policy in one controller. Test actual handoffs in both directions if roaming matters to the household. |
| R4 · Preferred uplink | For Ethernet, verify each link negotiates at least 2.5 Gb/s. For coax or radio, test 2,500 Mb/s of TCP payload each way with capable wired endpoints. |
| R5 · Preferred simplicity | Count controllers, injectors, adapters and any extra power requirements. |
| R6 · Preferred cost | Collect delivered quotes at P2, including installation and accessories. Rank the designs that pass the required tests. |

### Which link limits the result?

**[high]** Protocol overhead leaves less than 2,500 Mb/s of TCP payload
on a 2.5G Ethernet link. [V2](wifi-expansion-report-v1.12.1.pdf#page=10)
measures service at the PC. [V8](wifi-expansion-report-v1.12.1.pdf#page=11)
checks the uplink between units. Apply R4 to the installed path.

Use a wired LAN peer for V2 and the V8 bridge tests. The built-in Internet
[Speedtest](https://www.asus.com/support/faq/1057454/) measures a different
path. Where supported, ASUS requires the October firmware change for that
service to continue working. Its absence alone says nothing about the
node’s link speed.

| Installed path | Evidence | R4 decision |
| --- | --- | --- |
| Direct Ethernet | Both ends negotiate 2.5 Gb/s. A client test reports less than 2,500 Mb/s. | Meets the Ethernet preference. Judge client performance against the separate V2 limits. |
| Wireless bridge | A wired test PC has a 2.5G port and reports less than 2,500 Mb/s. | Capacity remains unknown. First demonstrate higher rates with faster wired endpoints on a control path. |
| [ECB7250 coax bridge](https://www.screenbeam.com/wp-content/uploads/2025/04/ecb7250-datasheet.pdf) | The adapter itself uses a 2.5G Ethernet port. | Below the TCP preference even with faster test PCs. Keep it in consideration if all mandatory requirements and workload limits pass. |

**[medium]** To compare directly with earlier trials, aim for no drop in either
directional median, zero loss over 100 idle probes and no increase in mean
latency or mdev. For required roaming, check a gap under one second each way
and verify application continuity. Repeat borderline runs. Set explicit
workload limits even when P0 has no link.

## When to reconsider the design

- If the gateway must keep the 10G port for WAN, compare RT-BE90U against
  the matched pair. A BT8 may fit a visible living space better. The US BT8
  offers one 2.5G WAN and one 2.5G LAN plus two 1G LAN ports.
- If enterprise authentication is mandatory, review the
  [AiMesh restrictions](https://www.asus.com/us/support/faq/1035087/).
  A managed AP pair can take over both coverage areas with ASUS Wi-Fi off.
  Retest gateway services, the exact 6 GHz-only profile and steering.
- If traffic isolation becomes mandatory, [Smart Home Master profiles](https://www.asus.com/us/support/faq/1053554/)
  may meet a simpler grouping need. For tagged ports, check the installed
  [LAN and VLAN controls](https://www.asus.com/us/support/faq/1057759/)
  and test isolation. A switch to a Flint or UniFi gateway would require
  rebuilding DHCP, DNS and storage permissions and revisiting R2.
- Before reusing a Flint router, check its GoodCloud history. If it ever
  connected to that service or the history is unknown, review
  [GL.iNet’s December 4 advisory](https://www.gl-inet.com/en-us/blogs/blog/goodcloud-security-incident-timeline-and-update-2026-12-04)
  and follow the applicable vendor guidance before deployment.
- Reassess a Wi-Fi 8 mesh when the client, gateway and installed costs change.
  A newer node alone cannot give a 160 MHz client a 320 MHz link.

## Field notes for CachyOS

- The [Wi-Fi Alliance certificate WFA126057](https://api.cert.wi-fi.org/api/certificate/download/public?variantId=136762)
  identifies the MT7925 reference design as Filogic 360.
  [MediaTek](https://www.mediatek.com/products/broadband-wifi/mediatek-filogic-360)
  specifies two spatial streams and up to 160 MHz. These limits explain
  the [page 6 calculation](wifi-expansion-report-v1.12.1.pdf#page=6).
  The certificate applies to a reference design. Confirm the installed adapter with `lspci -nnk`. Follow
  [page 10](wifi-expansion-report-v1.12.1.pdf#page=10) to set `iface`
  and check the width reported by `iw dev "$iface" link` during traffic.
  Leave the width unknown if the driver omits it.
- On the Beelink, compare the PCI ID and **Kernel driver in use**
  with the [Linux MT7925 PCI driver](https://codebrowser.dev/linux/linux/drivers/net/wireless/mediatek/mt76/mt7925/pci.c.html#14).
  That driver lists [MediaTek](https://codebrowser.dev/linux/linux/include/linux/pci_ids.h.html#2145)
  devices `14c3:7925` and `14c3:0717`. A matching ID alone cannot confirm a
  6 GHz connection or a 160 MHz channel.
- Substitute the actual Wi-Fi interface, IPv4 addresses, Samba account and share.
  Run each block on its labeled machine. Repeat the fish variable assignments
  in each new terminal. The commands under the Samba prompt belong in
  `smbclient`.
- Use a trusted wired peer for `iperf3`. Restrict TCP 5201 in the peer’s firewall to the
  intended LAN client. Binding the server to one IP only selects its local
  address. Stop the listener with Ctrl+C when finished. Keep all three receiver rates per direction in a
  private log and calculate each median separately. On page 10,
  the ordinary run measures upload from the PC. With [`--reverse`](https://software.es.net/iperf/invoking.html),
  the server sends and the PC receives. The worked example lists **down first**.
- In V4, [`ping -O`](https://man.archlinux.org/man/core/iputils/ping.8.en)
  reports a reply that is still outstanding. Measure the interval between
  successful replies on either side of each handoff. Keep any
  [`iw event -t`](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)
  disconnect and association timestamps separately. They describe radio
  events and cannot establish when application traffic resumed. The reply
  gap includes the 200 ms probe interval and scheduling variation. Test
  continuity in the actual application as well.
- In V5, confirm that DHCP supplies the router for ordinary DNS. Compare
  the router's [DNS over TLS](https://www.asus.com/us/support/faq/1051428/)
  profile, resolver and TLS name with the saved configuration. Record whether
  Strict mode is selected. Opportunistic mode can continue after a failed
  identity check. It fails the authenticated upstream requirement in R2.
- The page 12 lookups reuse `example.com`. A cached answer can hide the
  upstream connection. [The resolvectl cache option](https://man.archlinux.org/man/resolvectl.1.en)
  bypasses the local resolver cache only. For transport evidence, use a
  fresh, valid test name and match the lookup time to an authenticated
  router session with the intended resolver. If that evidence is unavailable,
  mark transport unverified and keep R2 open.
- In V6, use an unprivileged account on a trusted workstation. The command
  on page 12 uses [GNU env](https://man7.org/linux/man-pages/man1/env.1.html)
  to remove three inherited password sources for that process alone.
  [`smbclient`](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html)
  receives `--use-kerberos=off` for this local Samba account check.
  Enter the password only at the prompt. Stop if the prompt is missing.
  Use the same restricted, nonempty test file for both `ls` and `get`.
  A successful read cannot establish account access if guests can read
  the same file. Never relax the share’s permissions to make the test pass.
- In V7, confirm association before and after renewal. A [renewed DHCP lease](https://www.rfc-editor.org/rfc/rfc2131.html#section-4.4.5)
  can keep the same IP. Check the active network manager’s renewal time
  or updated expiration against the gateway’s lease record. An old lease
  shown after reconnecting leaves V7 open. Avoid disconnecting a remote
  management session. [DHCP options 54, 3 and 6](https://www.rfc-editor.org/rfc/rfc2132.html)
  identify the server, routers and DNS servers respectively. Check each
  against the original LAN settings. Keep addresses, private resolver names,
  credentials and captures out of public reports.

### Calculate the trial medians

In this example, the test PC starts all six runs. Take the final receiver
total across the four streams in each run. Sort each direction separately
and compare its middle value with [V2 on page 20](wifi-expansion-report-v1.12.1.pdf#page=20).

| Direction at the PC | Three sample receiver rates in Mb/s | Median in Mb/s |
| --- | --- | ---: |
| Down · reverse | 1,210 · 1,145 · 1,230 | 1,210 |
| Up · ordinary | 920 · 940 · 910 | 920 |

The P7 example gives **1,210 down / 920 up** in Mb/s. Both medians clear the illustrative minimums of 1,000 down and 800 up. The P0 medians of 380 down and 245 up fell short.

For V4, a portable Linux client maintained a voice call across both handoffs. The fixed PC supplied only the stationary measurements.

The example still leaves acceptance open. The router uses Strict mode, but the P7 evidence cannot link a fresh query to an authenticated resolver session. V5 is unverified, so R2 remains open. Repeat V5 with the same approved settings. If authentication fails, use the rollback procedure on page 9. These values illustrate the decision rules and make no prediction about a particular site.

### Decide when the evidence is incomplete

| Test | Observation | How to score it |
| --- | --- | --- |
| V1 | The client joins 6 GHz but reports no channel width. | Verify the 6 GHz-only profile and node separately. Leave width unknown. |
| V4 | The client changes BSSID but the trace ends during a gap. | Record the observed lower bound. Fail a breached limit. Otherwise leave required roaming open. |
| V5 | Strict mode is configured, but no authenticated session can be tied to a fresh query. | Record the configuration and keep R2 open. Do not lower the DNS privacy setting. |
| V6 | The transfer succeeds but anonymous access to the test file is possible. | Leave account access unverified. Review guest permissions before retesting. |
| V7 | The IP remains unchanged after renewal. | Use the new lease time, server ID and gateway record to verify the lease. |
| V8 | The gateway uses its only 10G port for WAN. | Keep the WAN assignment. Check the remaining LAN ports and record any measurement limit. |

## Find a section

| Pages | Contents |
| --- | --- |
| 1–2 | Recommendation, topology, reported network and R1–R6 |
| 3–4 | ASUS, Deco, Orbi, eero, UniFi and GL.iNet |
| 5–6 | Ports, cabling, MoCA, wireless relays and throughput calculations |
| 7–8 | Decision matrix, US prices and regulatory context |
| 9 | Deployment, recovery and rollback P0–P8 |
| 10–12 | Association, throughput, latency, roaming, uplink and service tests V1–V8 |
| 13–14 | Risks U1–U16, acceptance and glossary |
| 15–19 | 107 references with linked titles and printed URLs |
| 20 | Worked trial and decision with links back to tests, acceptance and rollback |

**[medium]** US price checks on December 16, 2026 included the
[RT-BE92U](https://www.bestbuy.com/product/asus-rt-be92u-be9700-tri-band-wi-fi-7-router-black/JJGGLQGX7L)
at $219.99, the [RT-BE90U](https://www.bestbuy.com/product/asus-rt-be90u-be9400-tri-band-wi-fi-7-router-black/JJGHGPHTT5)
at $199.99 and the [BQ16 Pro one-pack](https://www.bhphotovideo.com/c/product/1827512-REG/asus_zenwifi_bq16_pro_1pk_zenwifi_bq16_pro_mesh.html)
at $624.99. Confirm model revisions, stock, return terms, shipping, tax
and installation before comparing delivered totals.

### Check the US model before ordering

**[medium]** The four FCC documents on [page 17](wifi-expansion-report-v1.12.1.pdf#page=17)
were available through indexed text. Match the exact US model’s FCC ID to
its equipment grant. Separately check the [current Covered List](https://www.fcc.gov/supplychain/coveredlist)
for applicable restrictions and exemptions. Direct retrieval of the live list was unavailable. The indexed notices establish historical dates only.

- **Existing models (F1–F2).** The [March 23 action](https://docs.fcc.gov/public/attachments/DA-26-278A1.pdf#page=1)
  restricts new authorizations for covered foreign-produced routers.
  The [FCC fact sheet](https://docs.fcc.gov/public/attachments/DOC-420034A1.pdf#page=1)
  and [ASUS April 24 FAQ](https://press.asus.com/news/press-releases/asus-routers-us-regulatory-update-faq/)
  address continued use and sale of previously authorized models.
- **Updates (F3).** The [May 8 waiver](https://docs.fcc.gov/public/attachments/DA-26-454A1.pdf#page=1)
  covers qualifying software and firmware changes to mitigate harm for
  routers authorized before they were listed. It extends at least until
  January 1, 2029. Confirm actual update support with the vendor.
- **Conditional approval (F4).** The [September 9 notice, page 2](https://docs.fcc.gov/public/attachments/DA-26-957A1.pdf#page=2)
  lists ASUS RT and ZenWiFi Mesh lines with a March 6, 2028 end date.
  Neither that notice nor the [ASUS September 14 announcement](https://press.asus.com/news/press-releases/asus-fcc-approval-wifi-8-router-supply/)
  establishes a particular device grant.

## Verify the document

Run from this folder in fish with Poppler and GNU Coreutils installed.

```fish
set report wifi-expansion-report-v1.12.1.pdf
printf '%s  %s\n' df6f031e5594512a55765dca0e57d0afda8e9752aaef7213f789006fc7cfecc9 "$report" | sha256sum --check -
pdfinfo "$report" | grep -E '^(Title|Subject|Tagged|Pages|Page size|File size):'
pdffonts "$report"
pdftotext -f 20 -l 20 -layout "$report" -
```

Expect `OK`, 180,799 bytes, 20 tagged US Letter pages, four embedded
font subsets with Unicode mappings and the worked trial on page 20.
The digest compares the local PDF with this README. It cannot authenticate
the publisher. The PDF retains its original filename and version.

See the [changelog](CHANGELOG.md) for edition history and the [MIT license](LICENSE)
for attribution and reuse. Release X.Y.0 uses edition vX.Y. Patch releases use vX.Y.Z.
