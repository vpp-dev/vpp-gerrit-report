#################
VPP-GERRIT-REPORT
#################

VPP Gerrit Report categorizes the state of the gerrit.fd.io review queue.  Each gerrit change is labeled with the following status:

========================== ===========================
Status Complete            Needs To Be Addressed
========================== ===========================
V - verified               v - not verified
E - not expired            e - expired
C - no unresolved comments c - comments not resolved
R - reviewed/approved      r - review incomplete
A - abandoned              A - gerrit.fd.io to restore
# - days since update      # - days since update > 30
========================== ===========================

Example: [VECr 23]
    - Verified
    - Not Expired
    - No unresolved comments
    - Review incomplete (Code-Review < +1)
    - 23 days since last update

The report generator sorts the gerrit changes into three categories based on the state and the person or group required to perform the next action:

- Committers:
  Status [VECR xx]: Gerrit Changes that have been verified, are not expired, no unresolved comments, & approved by a maintainer.
  Action: A committer should do a final review and submit the change or provide comment(s).

- Maintainers:
  Status [VECr]: Gerrit Changes that have been verified, are not expired, no unresolved comments, & not reviewed
  Action: The Maintainer should do a code review

- Authors:
  Status <other>: Gerrit Changes that are either not verified, expired, or comments not resolved
  Action: Author should rebase the change, fix verification errors, and/or resolve comments to move the status to [VECr]# Gerrit open patches processing tool

Here is the latest VPP Gerrit Report:
-------------------------------------

==============================================
FD.io VPP (master branch) Gerrit Change Report
==============================================
--------------------------------------------
generated on Tuesday 2026-12-29, 08:15:50
--------------------------------------------


Legend:
-------
========================== ===========================
Status Complete            Needs To Be Addressed
========================== ===========================
V - verified               v - not verified
E - not expired            e - expired
C - no unresolved comments c - comments not resolved
R - reviewed/approved      r - review incomplete
A - abandoned              A - gerrit.fd.io to restore
# - days since update      # - days since update > 30
========================== ===========================

Example: [VECr 23]
    - Verified
    - Not Expired
    - Comments resolved
    - Review incomplete (Code-Review < +1)
    - 23 days since last update


Maintainers:
------------
| **Please review these gerrit changes.**

| **NOTE: Gerrit changes may be included under more than one feature based on the modified files regardless of the feature list included on the commit headline.**

acl: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `47511 <https:////gerrit.fd.io/r/c/vpp/+/47511>`_ [VECr 14]: acl: bound collision-list rescans on no-op split

af_packet: **N/A
  | `47515 <https:////gerrit.fd.io/r/c/vpp/+/47515>`_ [VECr 2]: af_packet: restore 802.1ad tags with the correct TPID
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 20]: af_packet: preserve VLAN TPID when restoring stripped tags

api: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `49131 <https:////gerrit.fd.io/r/c/vpp/+/49131>`_ [VECr 13]: api: stop running cli commands passed in shared memory

buffers: **Damjan Marion** <dmarion@0xa5.net>, **Dave Barach** <vpp@barachs.net>
  | `47321 <https:////gerrit.fd.io/r/c/vpp/+/47321>`_ [VECr 5]: vlib: add helper to check available headroom in vlib_buffer_t

build: **Damjan Marion** <dmarion@0xa5.net>
  | `49308 <https:////gerrit.fd.io/r/c/vpp/+/49308>`_ [VECr 10]: build: add an explicit FIPS compatibility option
  | `45152 <https:////gerrit.fd.io/r/c/vpp/+/45152>`_ [VECr 11]: dpdk: install default jump-to-group-1 rule for mlx5
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 25]: api: add build-time python stub generation via vppapigen

cnat: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48971 <https:////gerrit.fd.io/r/c/vpp/+/48971>`_ [VECr 7]: cnat: skip output processing without a session
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 17]: cnat: preserve UDP zero-checksum semantics through NAT
  | `48978 <https:////gerrit.fd.io/r/c/vpp/+/48978>`_ [VECr 17]: cnat: finish output processing on retransmission
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 17]: cnat: weighted Maglev, drain, lockless port retry
  | `48354 <https:////gerrit.fd.io/r/c/vpp/+/48354>`_ [VECr 17]: cnat: lockfree timestamps and scanner time budget
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 17]: cnat: bidirectional L3 metrics and config API
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 17]: cnat: add VRF-aware v2 API and cross-VRF LB
  | `48353 <https:////gerrit.fd.io/r/c/vpp/+/48353>`_ [VECr 18]: cnat: fix VRF client, ICMPv6 PMTUD and purge bugs
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 18]: cnat: skip session alloc on unmatched ICMP errors
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VECr 18]: cnat: do not count unsupported IP protocols as session alloc failure

dev: **Damjan Marion** <dmarion@0xa5.net>
  | `49073 <https:////gerrit.fd.io/r/c/vpp/+/49073>`_ [VECr 2]: vppinfra: add numa-aware heap allocator
  | `49438 <https:////gerrit.fd.io/r/c/vpp/+/49438>`_ [VECr 4]: dev: add device and port dump API

dhcp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 3]: dhcp: bound client option parsing to the packet
  | `47281 <https:////gerrit.fd.io/r/c/vpp/+/47281>`_ [VECr 15]: dhcp: guard against NULL link-local in DHCPv6 PD and IA_NA clients
  | `48835 <https:////gerrit.fd.io/r/c/vpp/+/48835>`_ [VECr 19]: dhcp: reset the client on the main thread after a NAK
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 23]: dhcp: remove option 82 from replies relayed to the client

docs: **Dave Wallace** <dwallacelf@gmail.com>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)
  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [VECr 0]: misc: patch to test CI infra
  | `49465 <https:////gerrit.fd.io/r/c/vpp/+/49465>`_ [VECr 0]: ixge: add Intel 10G native driver
  | `49281 <https:////gerrit.fd.io/r/c/vpp/+/49281>`_ [VECr 0]: pppoe: update maintenance metadata and provenance
  | `49164 <https:////gerrit.fd.io/r/c/vpp/+/49164>`_ [VECr 2]: linux-cp: convert cli commands
  | `49073 <https:////gerrit.fd.io/r/c/vpp/+/49073>`_ [VECr 2]: vppinfra: add numa-aware heap allocator
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 6]: rdma: add mlx5 dv tso support for raw packet tx
  | `49308 <https:////gerrit.fd.io/r/c/vpp/+/49308>`_ [VECr 10]: build: add an explicit FIPS compatibility option
  | `46529 <https:////gerrit.fd.io/r/c/vpp/+/46529>`_ [VECr 20]: docs: Get the VPP Source
  | `48126 <https:////gerrit.fd.io/r/c/vpp/+/48126>`_ [VECr 21]: docs: document DPDK 26.11 build and validation

dpdk: **Damjan Marion** <dmarion@0xa5.net>, **Mohammed Hawari** <momohawari@gmail.com>
  | `48981 <https:////gerrit.fd.io/r/c/vpp/+/48981>`_ [VECr 11]: dpdk: improve handling of multicast MAC addresses
  | `49286 <https:////gerrit.fd.io/r/c/vpp/+/49286>`_ [VECr 11]: dpdk: revert MFIB MAC replay tolerance handling
  | `45152 <https:////gerrit.fd.io/r/c/vpp/+/45152>`_ [VECr 11]: dpdk: install default jump-to-group-1 rule for mlx5

drivers: **Damjan Marion** <dmarion@0xa5.net>
  | `49465 <https:////gerrit.fd.io/r/c/vpp/+/49465>`_ [VECr 0]: ixge: add Intel 10G native driver

feature: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)

fib: **Neale Ranns** <neale.ranns@gmail.com>
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 12]: linux-cp: replace a route's paths when a resync re-adds it
  | `49021 <https:////gerrit.fd.io/r/c/vpp/+/49021>`_ [VECr 14]: fib: source the glean of a connected prefix from its first address
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 24]: ip: clear stale tx index on local delivery
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 25]: fib: keep drop state of paths when copying
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 26]: ip: parse table ids as unsigned in CLI commands

flowprobe: **Ole Troan** <otroan@employees.org>
  | `49435 <https:////gerrit.fd.io/r/c/vpp/+/49435>`_ [VECr 5]: flowprobe: fix collection mode switches and timer tests

gha: **Dave Wallace** <dwallacelf@gmail.com>
  | `49272 <https:////gerrit.fd.io/r/c/vpp/+/49272>`_ [VECr 10]: gha: run make test with 6 parallel jobs
  | `48936 <https:////gerrit.fd.io/r/c/vpp/+/48936>`_ [VECr 18]: gha: use the ext deps action in merge jobs

hs-test: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>
  | `49075 <https:////gerrit.fd.io/r/c/vpp/+/49075>`_ [VECr 15]: hs-test: update golang version to 1.27.5

ikev2: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Filip Tehlar** <filip.tehlar@gmail.com>, **Benoît Ganne** <bganne@cisco.com>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)
  | `49330 <https:////gerrit.fd.io/r/c/vpp/+/49330>`_ [VECr 5]: ikev2: add RFC 8784 post-quantum PPK support

interface: **Dave Barach** <vpp@barachs.net>
  | `49073 <https:////gerrit.fd.io/r/c/vpp/+/49073>`_ [VECr 2]: vppinfra: add numa-aware heap allocator

ip-neighbor: **Neale Ranns** <neale.ranns@gmail.com>
  | `44350 <https:////gerrit.fd.io/r/c/vpp/+/44350>`_ [VECr 4]: ip6-nd: validate ND messages in the mirror proxy

ip6: **Neale Ranns** <neale.ranns@gmail.com>, **Jon Loeliger** <loeliger@gmail.com>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 24]: ip: clear stale tx index on local delivery
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 26]: ip: parse table ids as unsigned in CLI commands

ip6-nd: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `45099 <https:////gerrit.fd.io/r/c/vpp/+/45099>`_ [VECr 4]: ip6-nd: add all-dst mode to ND mirror proxy
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 4]: ip6-nd: make Neighbor Advertisement punting configurable
  | `44350 <https:////gerrit.fd.io/r/c/vpp/+/44350>`_ [VECr 4]: ip6-nd: validate ND messages in the mirror proxy

ipsec: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)
  | `47809 <https:////gerrit.fd.io/r/c/vpp/+/47809>`_ [VECr 7]: ipsec: drop a malformed IPv6 AH packet in AH decrypt

kube-test: **Florin Coras** <florin.coras@gmail.com>
  | `49076 <https:////gerrit.fd.io/r/c/vpp/+/49076>`_ [VECr 15]: kube-test: update golang version to 1.27.5

l2: **Steven Luong** <sluong@cisco.com>
  | `49323 <https:////gerrit.fd.io/r/c/vpp/+/49323>`_ [VECr 6]: l2: add remote next-hops to the L2FIB
  | `48771 <https:////gerrit.fd.io/r/c/vpp/+/48771>`_ [VECr 13]: l2: fix ager aging out active MACs when the scan crosses a minute

lb: **Pierre Pfister** <pierre@meter.com>
  | `49250 <https:////gerrit.fd.io/r/c/vpp/+/49250>`_ [VECr 3]: lb: fix TCP on NAT4 VIPs
  | `48979 <https:////gerrit.fd.io/r/c/vpp/+/48979>`_ [VECr 17]: lb: fix UDP checksum and reply source port on NAT VIPs

linux-cp: **Neale Ranns** <neale.ranns@gmail.com>, **Matthew Smith** <mgsmith@netgate.com>
  | `49164 <https:////gerrit.fd.io/r/c/vpp/+/49164>`_ [VECr 2]: linux-cp: convert cli commands
  | `49452 <https:////gerrit.fd.io/r/c/vpp/+/49452>`_ [VECr 3]: linux-cp: document nexthop compatibility mode dependency
  | `48139 <https:////gerrit.fd.io/r/c/vpp/+/48139>`_ [VECr 4]: linux-cp: don't skip netlink messages for sub-interfaces created by Linux
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 12]: linux-cp: open the default netns by name when opening netlink sockets
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 12]: linux-cp: replace a route's paths when a resync re-adds it
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 25]: linux-cp: flush link routes in all IPv4 tables

misc: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `49465 <https:////gerrit.fd.io/r/c/vpp/+/49465>`_ [VECr 0]: ixge: add Intel 10G native driver
  | `49281 <https:////gerrit.fd.io/r/c/vpp/+/49281>`_ [VECr 0]: pppoe: update maintenance metadata and provenance
  | `49279 <https:////gerrit.fd.io/r/c/vpp/+/49279>`_ [VECr 0]: pppoe: add YAML configuration for both roles
  | `49308 <https:////gerrit.fd.io/r/c/vpp/+/49308>`_ [VECr 10]: build: add an explicit FIPS compatibility option
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 25]: api: add build-time python stub generation via vppapigen

mpls: **Neale Ranns** <neale.ranns@gmail.com>
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 26]: ip: parse table ids as unsigned in CLI commands

nat: **Ole Troan** <otroan@employees.org>, **Filip Varga** <fivarga@cisco.com>, **Klement Sekera** <ksekera@netgate.com>
  | `49249 <https:////gerrit.fd.io/r/c/vpp/+/49249>`_ [VECr 12]: nat: fix det44 interface delete and plugin disable
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 14]: nat: select dynamic translation by source prefix
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 18]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 18]: nat: add opt-in per-host counters to nat44-ed
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 28]: nat: enforce per-VRF session limits per FIB in nat44-ed

pg: **Dave Barach** <vpp@barachs.net>
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 23]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'

pnat: **Ole Troan** <otroan@employees.org>
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 20]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 20]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation

policer: **Neale Ranns** <neale.ranns@gmail.com>, **Maxime Peim** <maxime.peim@gmail.com>
  | `49483 <https:////gerrit.fd.io/r/c/vpp/+/49483>`_ [VECr 0]: policer: keep L2 path across worker handoff

pppoe: **N/A
  | `49285 <https:////gerrit.fd.io/r/c/vpp/+/49285>`_ [VECr 0]: pppoe: document the FSM table, CHAP-MD5 and the VLAN wildcard limits
  | `49282 <https:////gerrit.fd.io/r/c/vpp/+/49282>`_ [VECr 0]: pppoe: unify discovery and control-plane input
  | `49281 <https:////gerrit.fd.io/r/c/vpp/+/49281>`_ [VECr 0]: pppoe: update maintenance metadata and provenance
  | `49279 <https:////gerrit.fd.io/r/c/vpp/+/49279>`_ [VECr 0]: pppoe: add YAML configuration for both roles
  | `49280 <https:////gerrit.fd.io/r/c/vpp/+/49280>`_ [VECr 0]: pppoe: split the client control plane into focused files

quic: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Florin Coras** <florin.coras@gmail.com>
  | `49521 <https:////gerrit.fd.io/r/c/vpp/+/49521>`_ [VECr 0]: quic: annotate intentional FIFO event return
  | `46315 <https:////gerrit.fd.io/r/c/vpp/+/46315>`_ [VECr 27]: quic: quic_quicly add uso support

rdma: **Benoît Ganne** <bganne@cisco.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 6]: rdma: add mlx5 dv tso support for raw packet tx

sfdp: **Mohammed Hawari** <momohawari@gmail.com>, **Hadi Rayan Al-Sandid** <halsandi@cisco.com>, **Guillaume Solignac** <gsoligna@cisco.com>, **Ole Troan** <otroan@employees.org>
  | `49429 <https:////gerrit.fd.io/r/c/vpp/+/49429>`_ [VECr 5]: sfdp: initialize the callback in SFDP_REGISTER_CALLBACK

sfdp_services: **Mohammed Hawari** <momohawari@gmail.com>, **Hadi Rayan Al-Sandid** <halsandi@cisco.com>, **Guillaume Solignac** <gsoligna@cisco.com>
  | `49243 <https:////gerrit.fd.io/r/c/vpp/+/49243>`_ [VECr 11]: sfdp_services: allocate nat flows on first tenant

snort: **Damjan Marion** <dmarion@0xa5.net>
  | `48641 <https:////gerrit.fd.io/r/c/vpp/+/48641>`_ [VECr 16]: snort: send chained packets in chains of descriptors

spdk: **Jerome Tollet** <jtollet@cisco.com>
  | `49181 <https:////gerrit.fd.io/r/c/vpp/+/49181>`_ [VECr 5]: spdk: request TX flush so segments carry PSH
  | `46736 <https:////gerrit.fd.io/r/c/vpp/+/46736>`_ [VECr 18]: spdk: consume deferred rx buffers safely

sr: **Ahmed Abdelsalam** <ahabdels@cisco.com>
  | `48739 <https:////gerrit.fd.io/r/c/vpp/+/48739>`_ [VECr 12]: sr: reject deletion of referenced policies

tests: **Klement Sekera** <ksekera@netgate.com>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `49520 <https:////gerrit.fd.io/r/c/vpp/+/49520>`_ [VECr 0]: tests: update python requirements*.txt
  | `46728 <https:////gerrit.fd.io/r/c/vpp/+/46728>`_ [VECr 0]: ipsec: IPTFS (RFC 9347) unit tests
  | `49484 <https:////gerrit.fd.io/r/c/vpp/+/49484>`_ [VECr 0]: vhost-user: fix event idx suppression
  | `49483 <https:////gerrit.fd.io/r/c/vpp/+/49483>`_ [VECr 0]: policer: keep L2 path across worker handoff
  | `49282 <https:////gerrit.fd.io/r/c/vpp/+/49282>`_ [VECr 0]: pppoe: unify discovery and control-plane input
  | `47515 <https:////gerrit.fd.io/r/c/vpp/+/47515>`_ [VECr 2]: af_packet: restore 802.1ad tags with the correct TPID
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 3]: dhcp: bound client option parsing to the packet
  | `47816 <https:////gerrit.fd.io/r/c/vpp/+/47816>`_ [VECr 3]: linux-cp: test routes that use nexthop objects
  | `49250 <https:////gerrit.fd.io/r/c/vpp/+/49250>`_ [VECr 3]: lb: fix TCP on NAT4 VIPs
  | `48139 <https:////gerrit.fd.io/r/c/vpp/+/48139>`_ [VECr 4]: linux-cp: don't skip netlink messages for sub-interfaces created by Linux
  | `49263 <https:////gerrit.fd.io/r/c/vpp/+/49263>`_ [VECr 4]: wireguard: keepalive restarts an expired session
  | `45099 <https:////gerrit.fd.io/r/c/vpp/+/45099>`_ [VECr 4]: ip6-nd: add all-dst mode to ND mirror proxy
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 4]: ip6-nd: make Neighbor Advertisement punting configurable
  | `44350 <https:////gerrit.fd.io/r/c/vpp/+/44350>`_ [VECr 4]: ip6-nd: validate ND messages in the mirror proxy
  | `49330 <https:////gerrit.fd.io/r/c/vpp/+/49330>`_ [VECr 5]: ikev2: add RFC 8784 post-quantum PPK support
  | `49435 <https:////gerrit.fd.io/r/c/vpp/+/49435>`_ [VECr 5]: flowprobe: fix collection mode switches and timer tests
  | `47322 <https:////gerrit.fd.io/r/c/vpp/+/47322>`_ [VECr 5]: vxlan: check available headroom
  | `49423 <https:////gerrit.fd.io/r/c/vpp/+/49423>`_ [VECr 6]: tests: advance virtual time through IPv4 neighbor aging probes
  | `49323 <https:////gerrit.fd.io/r/c/vpp/+/49323>`_ [VECr 6]: l2: add remote next-hops to the L2FIB
  | `45221 <https:////gerrit.fd.io/r/c/vpp/+/45221>`_ [VECr 6]: vxlan: add P2MP tunnels
  | `48971 <https:////gerrit.fd.io/r/c/vpp/+/48971>`_ [VECr 7]: cnat: skip output processing without a session
  | `49182 <https:////gerrit.fd.io/r/c/vpp/+/49182>`_ [VECr 7]: vppinfra: fix memory trace crash with select same heap for allocate/deallocate internal meta data
  | `49390 <https:////gerrit.fd.io/r/c/vpp/+/49390>`_ [VECr 7]: tests: retry a hung iperf client and log why
  | `49308 <https:////gerrit.fd.io/r/c/vpp/+/49308>`_ [VECr 10]: build: add an explicit FIPS compatibility option
  | `49264 <https:////gerrit.fd.io/r/c/vpp/+/49264>`_ [VECr 11]: wireguard: set the pre-shared key of a peer
  | `49249 <https:////gerrit.fd.io/r/c/vpp/+/49249>`_ [VECr 12]: nat: fix det44 interface delete and plugin disable
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 12]: linux-cp: open the default netns by name when opening netlink sockets
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 12]: linux-cp: replace a route's paths when a resync re-adds it
  | `48739 <https:////gerrit.fd.io/r/c/vpp/+/48739>`_ [VECr 12]: sr: reject deletion of referenced policies
  | `48738 <https:////gerrit.fd.io/r/c/vpp/+/48738>`_ [VECr 12]: tests: restore SRv6 transit coverage
  | `49021 <https:////gerrit.fd.io/r/c/vpp/+/49021>`_ [VECr 14]: fib: source the glean of a connected prefix from its first address
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 14]: nat: select dynamic translation by source prefix
  | `47281 <https:////gerrit.fd.io/r/c/vpp/+/47281>`_ [VECr 15]: dhcp: guard against NULL link-local in DHCPv6 PD and IA_NA clients
  | `48641 <https:////gerrit.fd.io/r/c/vpp/+/48641>`_ [VECr 16]: snort: send chained packets in chains of descriptors
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 17]: cnat: preserve UDP zero-checksum semantics through NAT
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 17]: cnat: weighted Maglev, drain, lockless port retry
  | `48979 <https:////gerrit.fd.io/r/c/vpp/+/48979>`_ [VECr 17]: lb: fix UDP checksum and reply source port on NAT VIPs
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 17]: cnat: bidirectional L3 metrics and config API
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 17]: cnat: add VRF-aware v2 API and cross-VRF LB
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 18]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `48353 <https:////gerrit.fd.io/r/c/vpp/+/48353>`_ [VECr 18]: cnat: fix VRF client, ICMPv6 PMTUD and purge bugs
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 18]: nat: add opt-in per-host counters to nat44-ed
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 18]: cnat: skip session alloc on unmatched ICMP errors
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VECr 18]: cnat: do not count unsupported IP protocols as session alloc failure
  | `46087 <https:////gerrit.fd.io/r/c/vpp/+/46087>`_ [VECr 18]: cnat: wait for cnat scanner session cleanup
  | `48835 <https:////gerrit.fd.io/r/c/vpp/+/48835>`_ [VECr 19]: dhcp: reset the client on the main thread after a NAK
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 20]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 20]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 20]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 23]: dhcp: remove option 82 from replies relayed to the client
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 23]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 25]: fib: keep drop state of paths when copying
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 25]: linux-cp: flush link routes in all IPv4 tables
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 26]: ip: parse table ids as unsigned in CLI commands
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 28]: nat: enforce per-VRF session limits per FIB in nat44-ed

unittest: **Dave Barach** <vpp@barachs.net>, **Florin Coras** <florin.coras@gmail.com>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)
  | `49323 <https:////gerrit.fd.io/r/c/vpp/+/49323>`_ [VECr 6]: l2: add remote next-hops to the L2FIB
  | `49308 <https:////gerrit.fd.io/r/c/vpp/+/49308>`_ [VECr 10]: build: add an explicit FIPS compatibility option
  | `49021 <https:////gerrit.fd.io/r/c/vpp/+/49021>`_ [VECr 14]: fib: source the glean of a connected prefix from its first address
  | `47450 <https:////gerrit.fd.io/r/c/vpp/+/47450>`_ [VECr 17]: rdma: add cloned TX packet probe
  | `48232 <https:////gerrit.fd.io/r/c/vpp/+/48232>`_ [VECr 19]: unittest: cut overhead in the bihash thread test

vcl: **Florin Coras** <florin.coras@gmail.com>
  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [VECr 0]: misc: patch to test CI infra

vhost-user: **Steven Luong** <sluong@cisco.com>
  | `49484 <https:////gerrit.fd.io/r/c/vpp/+/49484>`_ [VECr 0]: vhost-user: fix event idx suppression

vlib: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `49073 <https:////gerrit.fd.io/r/c/vpp/+/49073>`_ [VECr 2]: vppinfra: add numa-aware heap allocator
  | `46954 <https:////gerrit.fd.io/r/c/vpp/+/46954>`_ [VECr 21]: vlib: leave a MANA VF down when taking its netvsc device

vnet: **Damjan Marion** <dmarion@0xa5.net>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)
  | `49323 <https:////gerrit.fd.io/r/c/vpp/+/49323>`_ [VECr 6]: l2: add remote next-hops to the L2FIB

vperf: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>, **Dave Wallace** <dwallacelf@gmail.com>
  | `49411 <https:////gerrit.fd.io/r/c/vpp/+/49411>`_ [VECr 6]: vperf: drop stale HTTP CONNECT notifications
  | `49410 <https:////gerrit.fd.io/r/c/vpp/+/49410>`_ [VECr 6]: vperf: drop stale client notifications
  | `49408 <https:////gerrit.fd.io/r/c/vpp/+/49408>`_ [VECr 7]: vperf: avoid collisions with CLI and API events

vpp: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `49073 <https:////gerrit.fd.io/r/c/vpp/+/49073>`_ [VECr 2]: vppinfra: add numa-aware heap allocator

vppapigen: **Ole Troan** <otroan@employees.org>
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 25]: api: add build-time python stub generation via vppapigen

vppinfra: **Dave Barach** <vpp@barachs.net>
  | `45470 <https:////gerrit.fd.io/r/c/vpp/+/45470>`_ [VECr 0]: vppinfra: add cast to prevent warning
  | `49073 <https:////gerrit.fd.io/r/c/vpp/+/49073>`_ [VECr 2]: vppinfra: add numa-aware heap allocator
  | `49330 <https:////gerrit.fd.io/r/c/vpp/+/49330>`_ [VECr 5]: ikev2: add RFC 8784 post-quantum PPK support
  | `49182 <https:////gerrit.fd.io/r/c/vpp/+/49182>`_ [VECr 7]: vppinfra: fix memory trace crash with select same heap for allocate/deallocate internal meta data
  | `49308 <https:////gerrit.fd.io/r/c/vpp/+/49308>`_ [VECr 10]: build: add an explicit FIPS compatibility option

vxlan: **Steven Luong** <sluong@cisco.com>
  | `47322 <https:////gerrit.fd.io/r/c/vpp/+/47322>`_ [VECr 5]: vxlan: check available headroom
  | `45221 <https:////gerrit.fd.io/r/c/vpp/+/45221>`_ [VECr 6]: vxlan: add P2MP tunnels

wireguard: **Artem Glazychev** <glazychev@mts.ru>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `49264 <https:////gerrit.fd.io/r/c/vpp/+/49264>`_ [VECr 11]: wireguard: set the pre-shared key of a peer

Authors:
--------
**Please rebase and fix verification failures on these gerrit changes.**

**Aaron Wisner** <aaronwisner@gmail.com>:

  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VeC 47]: crypto: retain contexts until asynchronous work completes

**Akos Orban** <orbanakos2001@gmail.com>:

  | `45001 <https:////gerrit.fd.io/r/c/vpp/+/45001>`_ [vEC 18]: cnat: fix show cnat translation for specific translation id
  | `44995 <https:////gerrit.fd.io/r/c/vpp/+/44995>`_ [VEc 18]: cnat: fix show cnat client showing invalid for client id

**Alexander Chernavin** <chernavin@mts.ru>:

  | `46481 <https:////gerrit.fd.io/r/c/vpp/+/46481>`_ [VeC 111]: acl: add callback hooks for list add/del

**Andrey Vasilevsky** <anvanster@gmail.com>:

  | `46487 <https:////gerrit.fd.io/r/c/vpp/+/46487>`_ [VeC 88]: nat: look up address-only static mappings with protocol 0

**Anil Kainikara** <anilkumar911@gmail.com>:

  | `46256 <https:////gerrit.fd.io/r/c/vpp/+/46256>`_ [vec 165]: crypto: openssl - check ctx alloc/init in key-add

**Anton Blazhko** <ablazhko@cisco.com>:

  | `45808 <https:////gerrit.fd.io/r/c/vpp/+/45808>`_ [Vec 82]: devices: Convert PIPE to plugin

**Ariel Liguori** <arielik@gmail.com>:

  | `47480 <https:////gerrit.fd.io/r/c/vpp/+/47480>`_ [VeC 52]: dpdk: fix alignment of rx and tx trace records

**Aritra Basu** <aritrbas@cisco.com>:

  | `48029 <https:////gerrit.fd.io/r/c/vpp/+/48029>`_ [VeC 36]: tests: make QEMU interface API timeout configurable
  | `46530 <https:////gerrit.fd.io/r/c/vpp/+/46530>`_ [VeC 131]: gha: skip build/test verify jobs for docs-only changes
  | `45705 <https:////gerrit.fd.io/r/c/vpp/+/45705>`_ [Vec 174]: kube-test: support CalicoVPP repo restructure (backward-compatible)

**Benoît Ganne** <bganne@cisco.com>:

  | `46368 <https:////gerrit.fd.io/r/c/vpp/+/46368>`_ [VeC 153]: vppinfra: make vec_foreach_pointer empty-safe

**Damjan Marion** <dmarion@0xa5.net>:

  | `49402 <https:////gerrit.fd.io/r/c/vpp/+/49402>`_ [vEC 7]: vppinfra: make the elog event ring a plain array
  | `49326 <https:////gerrit.fd.io/r/c/vpp/+/49326>`_ [VEc 7]: vppinfra: close a cli group when another one starts

**Dave Wallace** <dwallacelf@gmail.com>:

  | `49353 <https:////gerrit.fd.io/r/c/vpp/+/49353>`_ [vEC 10]: hs-test kube-test: refactor var names consistent with gha

**Dennis Lanov** <dennis.lanov@gmail.com>:

  | `46270 <https:////gerrit.fd.io/r/c/vpp/+/46270>`_ [VeC 166]: acl: correct interface command help

**Denys Haryachyy** <garyachy@gmail.com>:

  | `47058 <https:////gerrit.fd.io/r/c/vpp/+/47058>`_ [VeC 73]: acl: stop counting hash hits in a shared per-entry field

**Dmitry Valter** <dvalter@protonmail.com>:

  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VeC 37]: fib: make popular path-list transition a one-shot
  | `47512 <https:////gerrit.fd.io/r/c/vpp/+/47512>`_ [VeC 51]: ipip: fix test assertions
  | `47513 <https:////gerrit.fd.io/r/c/vpp/+/47513>`_ [VeC 51]: tests: fix mtu test assertions

**Florin Coras** <florin.coras@gmail.com>:

  | `49482 <https:////gerrit.fd.io/r/c/vpp/+/49482>`_ [vEC 0]: vcl: fix vector receives of datagrams
  | `48954 <https:////gerrit.fd.io/r/c/vpp/+/48954>`_ [vEC 16]: snort: check buffers the daq client returns for injection

**G. Paul Ziemba** <pz-vpp-dev@ziemba.us>:

  | `45510 <https:////gerrit.fd.io/r/c/vpp/+/45510>`_ [veC 114]: crypto: add op tracing capability
  | `45699 <https:////gerrit.fd.io/r/c/vpp/+/45699>`_ [VeC 143]: dpdk: buffer bug fixes

**Gopalakrishnan Subramani** <gsubramani@idirect.net>:

  | `47023 <https:////gerrit.fd.io/r/c/vpp/+/47023>`_ [veC 80]: igmp: set proxy mfib Accept on host and Forward on router

**Hadi Rayan Al-Sandid** <halsandi@cisco.com>:

  | `44803 <https:////gerrit.fd.io/r/c/vpp/+/44803>`_ [VEc 7]: sfdp: add sfdp-session-stats service
  | `46588 <https:////gerrit.fd.io/r/c/vpp/+/46588>`_ [veC 119]: sfdp_services: various sfdp nat improvements

**Hanataba Azaka** <northern.snow.x@gmail.com>:

  | `46041 <https:////gerrit.fd.io/r/c/vpp/+/46041>`_ [VEc 18]: cnat: make session scanner budget configurable

**Hedi Bouattour** <hedibouattour2010@gmail.com>:

  | `46147 <https:////gerrit.fd.io/r/c/vpp/+/46147>`_ [VEc 18]: npol: support prednat policies
  | `45914 <https:////gerrit.fd.io/r/c/vpp/+/45914>`_ [VEc 18]: cnat: preallocate ts_pools to eliminate reader locks on timestamp get

**Idris Jafarov** <ijafarov@drivenets.com>:

  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VeC 36]: bfd: document the S-BFD reflector
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VeC 36]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VeC 36]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VeC 36]: bfd: reflect S-BFD requests sent over MPLS paths

**Ivan Ivanets** <iivanets@cisco.com>:

  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VeC 39]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

**Ivan Shvedunov** <ishvedunov@netgate.com>:

  | `46939 <https:////gerrit.fd.io/r/c/vpp/+/46939>`_ [VeC 33]: dpdk: don't leak chained mbufs when multi-seg is disabled

**Janik** <janik.haag@imc.com>:

  | `46122 <https:////gerrit.fd.io/r/c/vpp/+/46122>`_ [Vec 160]: build: fix make install-deps for fedora targets

**Jerome Tollet** <jtollet@cisco.com>:

  | `47384 <https:////gerrit.fd.io/r/c/vpp/+/47384>`_ [VeC 51]: spdk: remove obsolete RX prototype state
  | `47270 <https:////gerrit.fd.io/r/c/vpp/+/47270>`_ [VeC 64]: build: refresh optional SPDK upstream snapshot

**Jiajun Liang** <3138947285@qq.com>:

  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [vEc 0]: pppoe: add the PPPoE client role

**Kai Ji** <kai.ji@intel.com>:

  | `48124 <https:////gerrit.fd.io/r/c/vpp/+/48124>`_ [vEC 21]: dpdk: migrate buffer DMA mapping to device APIs
  | `48123 <https:////gerrit.fd.io/r/c/vpp/+/48123>`_ [vEC 21]: dpdk: bump dependency build to DPDK 26.11
  | `48125 <https:////gerrit.fd.io/r/c/vpp/+/48125>`_ [vEC 21]: dpdk: fix cryptodev initialization and QAT linkage
  | `46925 <https:////gerrit.fd.io/r/c/vpp/+/46925>`_ [Vec 61]: crypto: fix engine registration and async dispatch
  | `46926 <https:////gerrit.fd.io/r/c/vpp/+/46926>`_ [VeC 84]: dpdk: fix QAT cryptodev AEAD sessions
  | `46927 <https:////gerrit.fd.io/r/c/vpp/+/46927>`_ [VeC 89]: crypto: fix fixed-tag AEAD validation

**Keith Spinney** <kspinney@cisco.com>:

  | `46526 <https:////gerrit.fd.io/r/c/vpp/+/46526>`_ [VeC 52]: lb: fix NAT66 UDP/IPv6 checksum zero-fold
  | `46525 <https:////gerrit.fd.io/r/c/vpp/+/46525>`_ [Vec 84]: fib: barrier-protect fib_path_list_destroy()

**Klement Sekera** <ksekera@netgate.com>:

  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VeC 32]: abf: clear stale flow hash left by reassembly
  | `47383 <https:////gerrit.fd.io/r/c/vpp/+/47383>`_ [VeC 58]: ip: fix IPv6 SVR total payload length
  | `46963 <https:////gerrit.fd.io/r/c/vpp/+/46963>`_ [VeC 68]: tests: fix fragment_rfc791/fragment_rfc8200 bugs
  | `47177 <https:////gerrit.fd.io/r/c/vpp/+/47177>`_ [VeC 70]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47172 <https:////gerrit.fd.io/r/c/vpp/+/47172>`_ [VeC 72]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47173 <https:////gerrit.fd.io/r/c/vpp/+/47173>`_ [VeC 72]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47020 <https:////gerrit.fd.io/r/c/vpp/+/47020>`_ [VeC 80]: tests: skip parameterized_class base classes in discovery
  | `46789 <https:////gerrit.fd.io/r/c/vpp/+/46789>`_ [veC 80]: test: wait for handoff queues to drain before reading a capture
  | `46995 <https:////gerrit.fd.io/r/c/vpp/+/46995>`_ [VeC 81]: tests: improve return type consistency
  | `46788 <https:////gerrit.fd.io/r/c/vpp/+/46788>`_ [VeC 105]: vlib: add show handoff pending CLI

**Lars Strandos** <lars@nerox.no>:

  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VeC 34]: ip: move IPv6 specials when binding an enabled interface

**Longxiang Lyu** <lolv@microsoft.com>:

  | `45685 <https:////gerrit.fd.io/r/c/vpp/+/45685>`_ [VEc 23]: ipip: add p2ap ipip tunnel

**Maxim Evdokimov** <lonsdevil@gmail.com>:

  | `47200 <https:////gerrit.fd.io/r/c/vpp/+/47200>`_ [VeC 67]: dpdk: fix clib file descriptor leak on admin down

**Maxime Peim** <maxime.peim@gmail.com>:

  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [VEc 7]: dpdk: support async flow offload
  | `45539 <https:////gerrit.fd.io/r/c/vpp/+/45539>`_ [vEC 11]: dpdk: multi-thread async flow offload with per-worker caches
  | `47701 <https:////gerrit.fd.io/r/c/vpp/+/47701>`_ [veC 32]: tests: avoid preexec callbacks when pinning iperf
  | `46032 <https:////gerrit.fd.io/r/c/vpp/+/46032>`_ [VeC 40]: docs: document build-time VPP parameters

**Micha? Czerwonka** <mczka.mczka@gmail.com>:

  | `46900 <https:////gerrit.fd.io/r/c/vpp/+/46900>`_ [VeC 88]: vpp: vpp/vnet/main.c fix parsing vpp option and improve description of usage

**Mohammad Mahdi Nemati Haravani** <nemati.mahdi255@gmail.com>:

  | `44303 <https:////gerrit.fd.io/r/c/vpp/+/44303>`_ [Vec 55]: build: fix vpp-ext-deps install and clean paths

**Mohammed HAWARI** <momohawari@gmail.com>:

  | `42343 <https:////gerrit.fd.io/r/c/vpp/+/42343>`_ [VeC 129]: vcl: LDP default to regular option

**Mohsin Kazmi** <sykazmi@cisco.com>:

  | `42886 <https:////gerrit.fd.io/r/c/vpp/+/42886>`_ [Vec 133]: ipip: fix support for ipip6o6 from linux tunnel

**Mykyta Demusenko** <mdemusen@cisco.com>:

  | `46625 <https:////gerrit.fd.io/r/c/vpp/+/46625>`_ [VeC 110]: teib: move the TEIB implementation to a plugin
  | `46602 <https:////gerrit.fd.io/r/c/vpp/+/46602>`_ [Vec 110]: teib: narrow the C API and add a vnet-owned service boundary
  | `46724 <https:////gerrit.fd.io/r/c/vpp/+/46724>`_ [Vec 110]: teib: add tests for the TEIB API

**Nicolas Fournil** <nicolas.fournil@gmail.com>:

  | `49283 <https:////gerrit.fd.io/r/c/vpp/+/49283>`_ [vEC 0]: pppoe: build the AC rewrite from the full VLAN tag stack
  | `49284 <https:////gerrit.fd.io/r/c/vpp/+/49284>`_ [vEC 0]: pppoe: test the QinQ inner-VLAN wildcard client

**Ole Troan** <otroan@employees.org>:

  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VeC 47]: papi: read stats scalars and gauges when they are accessed
  | `47668 <https:////gerrit.fd.io/r/c/vpp/+/47668>`_ [VeC 47]: papi: derive the stats ring metadata stride
  | `46511 <https:////gerrit.fd.io/r/c/vpp/+/46511>`_ [veC 47]: stats: add directory command to vpp_get_stats
  | `46920 <https:////gerrit.fd.io/r/c/vpp/+/46920>`_ [Vec 53]: ip: stop forwarding the Ethernet trailer
  | `46380 <https:////gerrit.fd.io/r/c/vpp/+/46380>`_ [Vec 150]: vppapigen: fix unaligned access to packed messages

**Omer Dashti** <odashti@teridion.com>:

  | `47402 <https:////gerrit.fd.io/r/c/vpp/+/47402>`_ [VeC 56]: fib: fix stale importer pointer in attached-export walk

**Onong Tayeng** <onong.tayeng@gmail.com>:

  | `46752 <https:////gerrit.fd.io/r/c/vpp/+/46752>`_ [VEc 18]: cnat: update cnat plugin documentation
  | `46726 <https:////gerrit.fd.io/r/c/vpp/+/46726>`_ [VEc 18]: cnat: clear stale default SNAT policy pointer
  | `46753 <https:////gerrit.fd.io/r/c/vpp/+/46753>`_ [VEc 18]: cnat: prevent SNAT policy aliasing across FIBs
  | `46471 <https:////gerrit.fd.io/r/c/vpp/+/46471>`_ [VEc 18]: cnat: improve flow statistics and error coverage

**Pavel Lavrukhin** <danttevip@gmail.com>:

  | `49453 <https:////gerrit.fd.io/r/c/vpp/+/49453>`_ [VEc 0]: tests: check linux-cp condition after final poll interval

**Pavlo Piatakov** <ppiatako@cisco.com>:

  | `47273 <https:////gerrit.fd.io/r/c/vpp/+/47273>`_ [vEC 19]: ip-neighbor: add neighbour table event counters

**Pawel Szymanski** <pawel.szymanski@intel.com>:

  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VeC 40]: api: Modify shared memory handling to support FreeBSD
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VeC 40]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VeC 46]: build: Changes in makefiles to enabe build on FreeBSD
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VeC 48]: vapi: Incorrect handling EAGAIN on unix domain socket transport

**Pierre Pfister** <pierre@meter.com>:

  | `46858 <https:////gerrit.fd.io/r/c/vpp/+/46858>`_ [veC 38]: vlib: resume a process once per suspension
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VeC 48]: af_packet: fix polling queue count on new queues

**Pieter Meyer** <pieteras.meyer@gmail.com>:

  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VeC 49]: urpf: don't crash deleting a table with urpf-accept entries

**Poornima Kandhade** <poornika@cisco.com>:

  | `46424 <https:////gerrit.fd.io/r/c/vpp/+/46424>`_ [veC 45]: sfdp: add lifecycle records to session stats ring

**Qi Zhang** <zzqqqqwq77@gmail.com>:

  | `46458 <https:////gerrit.fd.io/r/c/vpp/+/46458>`_ [veC 120]: vlib: detect freed buffer‑chain on node dispatch for double‑free debug
  | `46643 <https:////gerrit.fd.io/r/c/vpp/+/46643>`_ [veC 121]: vnet: fix double-free in bcast fragment reassembly

**Ram Subramanian** <ram@meter.com>:

  | `46442 <https:////gerrit.fd.io/r/c/vpp/+/46442>`_ [VeC 94]: vnet: install missing vnet headers

**Robert Shearman** <robertshearman@gmail.com>:

  | `46019 <https:////gerrit.fd.io/r/c/vpp/+/46019>`_ [VEc 13]: misc: fix potential OOB read during flow hash calculations
  | `45957 <https:////gerrit.fd.io/r/c/vpp/+/45957>`_ [VEc 20]: vlib: ASAN-poison unallocated buffers
  | `46051 <https:////gerrit.fd.io/r/c/vpp/+/46051>`_ [VeC 65]: ip: fix punt socket rx when multiple FDs are ready
  | `44551 <https:////gerrit.fd.io/r/c/vpp/+/44551>`_ [VeC 75]: vppapigen: fix inconsistency in paths JSON
  | `46050 <https:////gerrit.fd.io/r/c/vpp/+/46050>`_ [VeC 97]: ip: fix ip mroute bulk insertion CLI for certain inputs

**Ruben Herold** <ruben@puettmann.net>:

  | `47276 <https:////gerrit.fd.io/r/c/vpp/+/47276>`_ [Vec 32]: arp: fix reply for local address with adj-fib

**Ryan Wolfe** <rnwolfe@google.com>:

  | `46492 <https:////gerrit.fd.io/r/c/vpp/+/46492>`_ [VeC 70]: linux-cp: don't copy an unknown link speed to the host tap

**Sergiy Bachynskyy** <sbachyns@cisco.com>:

  | `46206 <https:////gerrit.fd.io/r/c/vpp/+/46206>`_ [VeC 173]: ipfix: move to a plugin

**Shuzo Ichiyoshi** <deadcafe.beef@gmail.com>:

  | `49409 <https:////gerrit.fd.io/r/c/vpp/+/49409>`_ [VEc 6]: vperf: preserve external events in client waits
  | `46180 <https:////gerrit.fd.io/r/c/vpp/+/46180>`_ [VeC 146]: session: check event collector lookups
  | `46178 <https:////gerrit.fd.io/r/c/vpp/+/46178>`_ [VeC 153]: session: validate app for async connect RPC
  | `46352 <https:////gerrit.fd.io/r/c/vpp/+/46352>`_ [VeC 155]: vppinfra: serialize VM map page size lookup
  | `46341 <https:////gerrit.fd.io/r/c/vpp/+/46341>`_ [VeC 157]: hsa: make TLS client CLI MP-safe
  | `46311 <https:////gerrit.fd.io/r/c/vpp/+/46311>`_ [VeC 159]: tcp: handle retransmitted SYN-ACK in TIME-WAIT

**Stanislav Zaikin** <zstaseg@gmail.com>:

  | `47106 <https:////gerrit.fd.io/r/c/vpp/+/47106>`_ [VEc 5]: vnet: rewrite nodes to check available headroom
  | `44249 <https:////gerrit.fd.io/r/c/vpp/+/44249>`_ [Vec 59]: fib: dump by src not only contributing routes

**Suresh Sundararaman** <suresh.serc@gmail.com>:

  | `47289 <https:////gerrit.fd.io/r/c/vpp/+/47289>`_ [veC 34]: tests: add temporary core backtrace crash diagnostic
  | `46516 <https:////gerrit.fd.io/r/c/vpp/+/46516>`_ [veC 34]: misc: surs patch to test CI infra

**Viacheslav Zakharchenko** <vzakharc@cisco.com>:

  | `45807 <https:////gerrit.fd.io/r/c/vpp/+/45807>`_ [Vec 166]: bfd: Introduce vppinfra/callback_data based vnet notifier for FIB/ADJ notifications
  | `45810 <https:////gerrit.fd.io/r/c/vpp/+/45810>`_ [Vec 167]: bfd: Extract to plugin

**Vladimir Lavor** <vlavor@cisco.com>:

  | `46268 <https:////gerrit.fd.io/r/c/vpp/+/46268>`_ [VeC 166]: vlib: expose error severity in stats segment

**Vladimir Ratnikov** <vratnikov@netgate.com>:

  | `49473 <https:////gerrit.fd.io/r/c/vpp/+/49473>`_ [VEc 1]: dpdk: use stable interface names for vmbus
  | `45650 <https:////gerrit.fd.io/r/c/vpp/+/45650>`_ [VEc 28]: flowprobe: count based sampling support

**Vratko Polak** <vrpolak@cisco.com>:

  | `46703 <https:////gerrit.fd.io/r/c/vpp/+/46703>`_ [VeC 102]: buffers: make natural layout always default

**Yang Liu** <numbksco@gmail.com>:

  | `46018 <https:////gerrit.fd.io/r/c/vpp/+/46018>`_ [Vec 178]: vppinfra: add loongarch64 architecture support

**Yuto Suzuki** <offside.items03@icloud.com>:

  | `45503 <https:////gerrit.fd.io/r/c/vpp/+/45503>`_ [Vec 35]: ip6-nd: update secondary RA prefixes for subnets
  | `45504 <https:////gerrit.fd.io/r/c/vpp/+/45504>`_ [Vec 35]: ip6-nd: support RDNSS option in IPv6 RA

**Zachary Giles** <zgiles@gmail.com>:

  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VEc 6]: linux-cp: force the netlink socket's receive buffer size

**amodenko+sbg-github@cisco.com** <amodenko+sbg-github@cisco.com>:

  | `47919 <https:////gerrit.fd.io/r/c/vpp/+/47919>`_ [VEc 27]: vlib: preserve worker timers during node refork

**echo** <614699596@qq.com>:

  | `49216 <https:////gerrit.fd.io/r/c/vpp/+/49216>`_ [vEC 12]: interface: fix RX pcap capture on bond members
  | `49217 <https:////gerrit.fd.io/r/c/vpp/+/49217>`_ [vEC 12]: interface: fix RX pcap on VLAN sub-interfaces

**lv jl** <junlong.lv@ericsson.com>:

  | `48968 <https:////gerrit.fd.io/r/c/vpp/+/48968>`_ [VEc 7]: af_packet: drop rx packets queued across admin down/up

**niklesh** <nikleshparshaboina@gmail.com>:

  | `45016 <https:////gerrit.fd.io/r/c/vpp/+/45016>`_ [vEC 18]: cnat: add scope_id to session key
  | `46546 <https:////gerrit.fd.io/r/c/vpp/+/46546>`_ [VeC 127]: vlib: re-base the timing wheel when arming an empty wheel

**steven luong** <sluong@cisco.com>:

  | `45756 <https:////gerrit.fd.io/r/c/vpp/+/45756>`_ [Vec 68]: vcl: fix crash when closing listener with pending accepts

Abandoned:
----------
**The following gerrit changes have not been updated in over 180 days and have been abandoned.**

**Hadi Rayan Al-Sandid** <halsandi@cisco.com>:

  | `44847 <https:////gerrit.fd.io/r/c/vpp/+/44847>`_ [A 180]: sfdp: modify tenant_index type from u16 to u32

Legend:
-------
========================== ===========================
Status Complete            Needs To Be Addressed
========================== ===========================
V - verified               v - not verified
E - not expired            e - expired
C - no unresolved comments c - comments not resolved
R - reviewed/approved      r - review incomplete
A - abandoned              A - gerrit.fd.io to restore
# - days since update      # - days since update > 30
========================== ===========================

Example: [VECr 23]
    - Verified
    - Not Expired
    - Comments resolved
    - Review incomplete (Code-Review < +1)
    - 23 days since last update


Statistics:
-----------
================ ===
Patches assigned
================ ===
authors          132
maintainers      98
committers       0
abandoned        1
================ ===

