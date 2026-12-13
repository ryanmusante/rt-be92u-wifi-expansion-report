Changelog
=========

Release X.Y.0 uses edition vX.Y. Patch releases use vX.Y.Z. Newest first.

Earlier entries describe their own editions. Use the latest report for
current recommendations, prices, availability and setup steps.


1.12.1 - 2026-12-13
-------------------

  - Require a field check of the exact 6 GHz-only profile on every
    eligible node. Distinguish management support from measured roaming.
  - Add the RT-BE92U over an ECB7250 bridge as the 22nd design.
    Separate Ethernet rates, client throughput and bridge capacity.
  - Clarify the first wireless MLO hop, wired discovery, shared radio
    settings and the effect of a mesh-wide backhaul band change.
  - Check recovery access and backups before any change. Require
    evidence for every mandatory service and chosen workload limit.
  - Standardize TCP units, probe targets and repeat trials. Check both
    roaming transitions, authenticated DoT, private reads and fresh leases.
  - Update US listings, the ASUS price source and both Flint builds.
    Include the first-hop FAQ and Samba permissions in 107 references.
  - Expand field tests to three pages and move the worksheet to page 20.
    Use standard PDF layout to avoid version-dependent linearization
    warnings. Refresh links, page references, digest and release checks.
  - Keep earlier entries intact. The 1.12.0 comparison used examples
    for several third-party roles. Its count was not a one-to-one map
    of every earlier variant.


1.12.0 - 2026-12-12
-------------------

  - Preserve the original 20 scenarios and add a wired ZenWiFi BT6.
    Show physical port roles, actual US pack sizes and dated prices.
  - Make direct PC wiring the first check for a fixed client. Keep a
    matched RT-BE92U as the preferred node when the room needs Wi-Fi.
  - Separate candidate support from site acceptance. Remove weighted
    cost bins, assumed wireless failures and comparative speed guarantees.
  - Correct mixed-model MLO, 6 GHz client access, optional managed AP
    deployments, PoE budgets and model-specific Flint firmware guidance.
  - Correct BN12 US availability. Separate manufacturer sales notices,
    FCC conditional approval, device authorization and update waivers.
  - Replace the Cat6 distance guarantee and fixed relay penalty with
    qualified cabling guidance and an explicit two-hop model.
  - Back up before changes. Separate client DNS from upstream DoT,
    DHCP options from renewed leases, and wired rates from goodput.
  - Add 105 linked sources, copyable fish commands, a printable worksheet
    on page 19 and revised internal navigation.
  - Refresh README verification steps, PDF byte count and digest.
    Preserve the MIT license and prior release entries.


1.11.0 - 2026-11-21
-------------------

  - report: the U7 Pro price cell adds Ubiquiti's $189 ui.com listing
    beside the $200 SHI MSRP that figures 7 and 8 plot; the method note
    dates that listing to 2026-11-21
  - report: the MoCA row gives a marked inference, that AiMesh sees the
    adapter pair as an Ethernet link, in place of an owner report
  - report: the Flint 3 row cites RTINGS for range only
  - docs: ship the report as wifi-expansion-report-v1.11.pdf; README
    revision, checksum and check-date note


1.10.0 - 2026-11-21
-------------------

  - report: GL.iNet firmware 4.9 and later take a custom DoT or DoH
    server in the admin panel, so the DoT fit is a full match and a
    Flint rebuild no longer needs SSH for it (section 5.3, U14)
  - report: the USB share row names GL.iNet's Network Storage app and
    drops an SMB version GL.iNet does not document
  - report: n/c for the Flint 4's cost means it is not on US sale,
    matching its $299 pre-order in figures 7 and 8; its mode row reads
    "A model with no FCC authorization"
  - report: date the TechRadar pick by its 2026-11-21 check instead of
    a guide update date
  - docs: ship the report as wifi-expansion-report-v1.10.pdf; README
    revision and checksum


1.9.0 - 2026-11-21
------------------

  - report: reviews, specifications, firmware and regulatory notices
    checked again on 2026-11-21; prices stay the October snapshots; the
    verdict and figure 6 are unchanged
  - report: ZenWiFi BT8 rated 8,643 Mb/s (3x3) and UniFi Dream Router 7
    5,700 Mb/s (2x2) at 6 GHz, as their vendors list them; both join
    figure 5 and the BT8 joins figure 8
  - report: R3 rationale says ASUS lists 802.11k/v support for AiMesh
    instead of calling its roaming proprietary
  - report: ASUS router lines hold FCC conditional approval to
    2028-03-06 and update waivers run to at least 2029-01-01 (U9, U12);
    the BN12 has shipped outside the US since 2026-10-21, with no US
    launch date
  - report: GL.iNet firmware 4.10 adds VLANs to the admin panel and
    GL.iNet Mesh (sections 5.3 and 12, U13, U14); the Flint 3 pair now
    passes R3
  - report: the Flint 4 is held back by having no FCC authorization, not
    by its announcement date; in AP or WDS mode the Flint 3 admin panel
    moves to its DHCP address instead of becoming unreachable
  - report: U8 cites ui.com for the UDR7's missing USB port; n/c also
    marks the Flint 4's cost; TechRadar guide date updated
  - docs: ship the report as wifi-expansion-report-v1.9.pdf; README
    revision, checksum and check dates


1.8.0 - 2026-10-29
------------------

  - report: state the price bands behind the cost tokens and rate the
    Flint 4's cost n/c (not on US sale); figure 6 is unchanged
  - report: back up in P4 as rt-be92u-ssh-audit does, with an nvram show
    snapshot and the GUI's Save setting; a bare nvram save writes nothing
  - report: name AP and Media Bridge mode in the R3 remedy instead of
    "bridged", since an AiMesh node bridges too
  - docs: ship the report as wifi-expansion-report-v1.8.pdf; README
    revision and checksum; CHANGELOG bullets take the "- " marker


1.7.0 - 2026-10-08
------------------

  - report: ASUS RT-BE90U, ZenWiFi BQ16 Pro, ZenWiFi BE5000 Pro, RT-BE82U
    and RT-BE58 Go assessed as AiMesh nodes in sections 1, 4, 6.2, 7 and 12
  - report: decision matrix and figure 6 extended to twenty options;
    figures 5, 7 and 8 add the new radios and prices
  - report: RT-BE90U named the 2.5G alternate and the cheaper equal where
    backhaul is 2.5G either way; risks U15 and U16 added, U12 updated
  - report: figure 5 scope, figure 6 hatching rule and the LOW cost token
    worded to match what they show
  - docs: README counts, page count, price dates and checksum


1.6.0 - 2026-10-03
------------------

  - report: contents with page numbers, sections 1.1 and 1.2, figure 8,
    the requirement-to-check table and the risk timing column
  - report: glossary corrected, worksheet notes and outcome line, every
    figure referenced from the prose that owns it
  - report: author, dates, page labels, XMP and linearization pinned;
    repeat builds byte-identical
  - docs: README, CHANGELOG and MIT LICENSE added


1.5.0 - 2026-10-03
------------------

  - report: sources and all 129 citation markers removed; at-a-glance
    panel, port, airtime and ranking figures and the worksheet added
  - report: BN12 and Flint 4 US availability corrected to conditional
    approval


1.4.0 - 2026-10-03
------------------

  - report: GL.iNet Flint 3 and Flint 4 assessed as routers rather than
    nodes, with the US router rule as a new unknown


1.3.0 - 2026-10-03
------------------

  - report: re-read fixes, citation markers bound to their words


1.2.0 - 2026-10-02
------------------

  - report: Cat6 10G reach corrected to 37 m assured, 55 m typical; text
    tightened; decision and price figures and three tables added


1.1.0 - 2026-10-01
------------------

  - report: corrections from the first read


1.0.0 - 2026-10-01
------------------

  - report: first issue
