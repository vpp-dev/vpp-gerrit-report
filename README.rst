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
generated on Thursday 2026-12-17, 07:11:39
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


Committers:
-----------
| **These gerrit changes have been**

    - Verified
    - Not expired
    - Comments resolved
    - Approved by Maintainers

| **Please perform a final review & submit.**

  | `49223 <https:////gerrit.fd.io/r/c/vpp/+/49223>`_ [VECR 0]: tests: poll the vpp api socket every 10 ms
  | `49172 <https:////gerrit.fd.io/r/c/vpp/+/49172>`_ [VECR 1]: tests: default virtual time step of 0.1 s
  | `49171 <https:////gerrit.fd.io/r/c/vpp/+/49171>`_ [VECR 1]: tests: run flowprobe and dhcp tests in parallel

Maintainers:
------------
| **Please review these gerrit changes.**

| **NOTE: Gerrit changes may be included under more than one feature based on the modified files regardless of the feature list included on the commit headline.**

abf: **Neale Ranns** <neale.ranns@gmail.com>
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 20]: abf: clear stale flow hash left by reassembly

acl: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `47511 <https:////gerrit.fd.io/r/c/vpp/+/47511>`_ [VECr 2]: acl: bound collision-list rescans on no-op split

af_packet: **N/A
  | `47515 <https:////gerrit.fd.io/r/c/vpp/+/47515>`_ [VECr 1]: af_packet: restore 802.1ad tags with the correct TPID
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 8]: af_packet: preserve VLAN TPID when restoring stripped tags

api: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `49131 <https:////gerrit.fd.io/r/c/vpp/+/49131>`_ [VECr 1]: api: stop running cli commands passed in shared memory
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 28]: api: Modify shared memory handling to support FreeBSD

arp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C

bfd: **Klement Sekera** <ksekera@netgate.com>
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C

build: **Damjan Marion** <dmarion@0xa5.net>
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 13]: api: add build-time python stub generation via vppapigen

cnat: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Neale Ranns** <neale.ranns@gmail.com>
  | `49230 <https:////gerrit.fd.io/r/c/vpp/+/49230>`_ [VECr 0]: cnat: free snat ports in host order
  | `49229 <https:////gerrit.fd.io/r/c/vpp/+/49229>`_ [VECr 0]: cnat: count sessions in fibs bound before first use
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 5]: cnat: preserve UDP zero-checksum semantics through NAT
  | `48978 <https:////gerrit.fd.io/r/c/vpp/+/48978>`_ [VECr 5]: cnat: finish output processing on retransmission
  | `48971 <https:////gerrit.fd.io/r/c/vpp/+/48971>`_ [VECr 5]: cnat: skip output processing without a session
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 5]: cnat: weighted Maglev, drain, lockless port retry
  | `48354 <https:////gerrit.fd.io/r/c/vpp/+/48354>`_ [VECr 5]: cnat: lockfree timestamps and scanner time budget
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 5]: cnat: bidirectional L3 metrics and config API
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 5]: cnat: add VRF-aware v2 API and cross-VRF LB
  | `48353 <https:////gerrit.fd.io/r/c/vpp/+/48353>`_ [VECr 6]: cnat: fix VRF client, ICMPv6 PMTUD and purge bugs
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 6]: cnat: skip session alloc on unmatched ICMP errors
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VECr 6]: cnat: do not count unsupported IP protocols as session alloc failure

dhcp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 2]: dhcp: bound client option parsing to the packet
  | `47281 <https:////gerrit.fd.io/r/c/vpp/+/47281>`_ [VECr 3]: dhcp: guard against NULL link-local in DHCPv6 PD and IA_NA clients
  | `48835 <https:////gerrit.fd.io/r/c/vpp/+/48835>`_ [VECr 7]: dhcp: reset the client on the main thread after a NAK
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 11]: dhcp: remove option 82 from replies relayed to the client

docs: **Dave Wallace** <dwallacelf@gmail.com>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)
  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [VECr 1]: misc: patch to test CI infra
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 5]: rdma: add mlx5 dv tso support for raw packet tx
  | `46529 <https:////gerrit.fd.io/r/c/vpp/+/46529>`_ [VECr 8]: docs: Get the VPP Source
  | `48126 <https:////gerrit.fd.io/r/c/vpp/+/48126>`_ [VECr 9]: docs: document DPDK 26.11 build and validation
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 24]: bfd: document the S-BFD reflector
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 24]: bfd: add S-BFD reflector configuration
  | `46032 <https:////gerrit.fd.io/r/c/vpp/+/46032>`_ [VECr 28]: docs: document build-time VPP parameters
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 28]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified

dpdk: **Damjan Marion** <dmarion@0xa5.net>, **Mohammed Hawari** <momohawari@gmail.com>
  | `48981 <https:////gerrit.fd.io/r/c/vpp/+/48981>`_ [VECr 5]: dpdk: don't add/delete multicast MAC addresses
  | `46939 <https:////gerrit.fd.io/r/c/vpp/+/46939>`_ [VECr 21]: dpdk: don't leak chained mbufs when multi-seg is disabled

feature: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)

fib: **Neale Ranns** <neale.ranns@gmail.com>
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 0]: linux-cp: replace a route's paths when a resync re-adds it
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 1]: fib: decide the glean source by the address it holds
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 2]: fib: populate the glean on source reactivation
  | `49021 <https:////gerrit.fd.io/r/c/vpp/+/49021>`_ [VECr 2]: fib: source the glean of a connected prefix from its first address
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 12]: ip: clear stale tx index on local delivery
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 13]: fib: keep drop state of paths when copying
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 14]: ip: parse table ids as unsigned in CLI commands
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 25]: fib: make popular path-list transition a one-shot

gha: **Dave Wallace** <dwallacelf@gmail.com>
  | `48936 <https:////gerrit.fd.io/r/c/vpp/+/48936>`_ [VECr 6]: gha: use the ext deps action in merge jobs

hs-test: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>
  | `49075 <https:////gerrit.fd.io/r/c/vpp/+/49075>`_ [VECr 3]: hs-test: update golang version to 1.27.5

igmp: **Neale Ranns** <neale.ranns@gmail.com>
  | `49169 <https:////gerrit.fd.io/r/c/vpp/+/49169>`_ [VECr 1]: igmp: default igmp_dump to all interfaces

ikev2: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Filip Tehlar** <filip.tehlar@gmail.com>, **Benoît Ganne** <bganne@cisco.com>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)

interface: **Dave Barach** <vpp@barachs.net>
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 22]: ip: move IPv6 specials when binding an enabled interface

ioam: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 27]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

ip-neighbor: **Neale Ranns** <neale.ranns@gmail.com>
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C

ip6: **Neale Ranns** <neale.ranns@gmail.com>, **Jon Loeliger** <loeliger@gmail.com>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)
  | `46355 <https:////gerrit.fd.io/r/c/vpp/+/46355>`_ [VECr 0]: ip: fix fragmentation with negative buffer offset
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 12]: ip: clear stale tx index on local delivery
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 14]: ip: parse table ids as unsigned in CLI commands
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 27]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47808 <https:////gerrit.fd.io/r/c/vpp/+/47808>`_ [VECr 30]: ip6: keep the custom app error next across ICMP setup

ipsec: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C

kube-test: **Florin Coras** <florin.coras@gmail.com>
  | `49076 <https:////gerrit.fd.io/r/c/vpp/+/49076>`_ [VECr 3]: kube-test: update golang version to 1.27.5

l2: **Steven Luong** <sluong@cisco.com>
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C
  | `48771 <https:////gerrit.fd.io/r/c/vpp/+/48771>`_ [VECr 1]: l2: fix ager aging out active MACs when the scan crosses a minute

lb: **Pierre Pfister** <pierre@meter.com>
  | `49250 <https:////gerrit.fd.io/r/c/vpp/+/49250>`_ [VECr 0]: lb: fix TCP on NAT4 VIPs
  | `48979 <https:////gerrit.fd.io/r/c/vpp/+/48979>`_ [VECr 5]: lb: fix UDP checksum and reply source port on NAT VIPs

linux-cp: **Neale Ranns** <neale.ranns@gmail.com>, **Matthew Smith** <mgsmith@netgate.com>
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 0]: linux-cp: force the netlink socket's receive buffer size
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 0]: linux-cp: open the default netns by name when opening netlink sockets
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 0]: linux-cp: replace a route's paths when a resync re-adds it
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 2]: linux-cp: remove the routes of a deleted nexthop object
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 13]: linux-cp: flush link routes in all IPv4 tables

map: **Ole Troan** <otroan@employees.org>, **Jon Loeliger** <loeliger@gmail.com>
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C

misc: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 13]: api: add build-time python stub generation via vppapigen
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 28]: api: Modify shared memory handling to support FreeBSD
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 28]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified

mpls: **Neale Ranns** <neale.ranns@gmail.com>
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 14]: ip: parse table ids as unsigned in CLI commands

mss_clamp: **Miklos Tirpak** <miklos.tirpak@gmail.com>
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C

nat: **Ole Troan** <otroan@employees.org>, **Filip Varga** <fivarga@cisco.com>, **Klement Sekera** <ksekera@netgate.com>
  | `49249 <https:////gerrit.fd.io/r/c/vpp/+/49249>`_ [VECr 0]: nat: fix det44 interface delete and plugin disable
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 2]: nat: select dynamic translation by source prefix
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 6]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 6]: nat: add opt-in per-host counters to nat44-ed
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 16]: nat: enforce per-VRF session limits per FIB in nat44-ed

npt66: **Ole Troan** <otroan@employees.org>
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C

nsh: **N/A
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 27]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

papi: **Ole Troan** <otroan@employees.org>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `49170 <https:////gerrit.fd.io/r/c/vpp/+/49170>`_ [VECr 1]: papi: keep field defaults out of the type registry

pg: **Dave Barach** <vpp@barachs.net>
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 11]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'

pnat: **Ole Troan** <otroan@employees.org>
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 7]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 7]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation

pppoe: **N/A
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 26]: pppoe: fix local mac of session on sub-interface

quic: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Florin Coras** <florin.coras@gmail.com>
  | `46315 <https:////gerrit.fd.io/r/c/vpp/+/46315>`_ [VECr 15]: quic: quic_quicly add uso support

rdma: **Benoît Ganne** <bganne@cisco.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 5]: rdma: add mlx5 dv tso support for raw packet tx

sasc: **Ole Troan** <otroan@employees.org>, **Mohammed Hawari** <momohawari@gmail.com>
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C

snort: **Damjan Marion** <dmarion@0xa5.net>
  | `48641 <https:////gerrit.fd.io/r/c/vpp/+/48641>`_ [VECr 4]: snort: send chained packets in chains of descriptors

spdk: **Jerome Tollet** <jtollet@cisco.com>
  | `46736 <https:////gerrit.fd.io/r/c/vpp/+/46736>`_ [VECr 6]: spdk: consume deferred rx buffers safely

sr: **Ahmed Abdelsalam** <ahabdels@cisco.com>
  | `48739 <https:////gerrit.fd.io/r/c/vpp/+/48739>`_ [VECr 0]: sr: reject deletion of referenced policies

svm: **Dave Barach** <vpp@barachs.net>
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 28]: api: Modify shared memory handling to support FreeBSD

tests: **Klement Sekera** <ksekera@netgate.com>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `49252 <https:////gerrit.fd.io/r/c/vpp/+/49252>`_ [VECr 0]: tests: use non-overlapping addresses in Container tests
  | `49251 <https:////gerrit.fd.io/r/c/vpp/+/49251>`_ [VECr 0]: tests: verify NAT44 ED fragment payload independent of Scapy decoding
  | `49250 <https:////gerrit.fd.io/r/c/vpp/+/49250>`_ [VECr 0]: lb: fix TCP on NAT4 VIPs
  | `49249 <https:////gerrit.fd.io/r/c/vpp/+/49249>`_ [VECr 0]: nat: fix det44 interface delete and plugin disable
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 0]: linux-cp: force the netlink socket's receive buffer size
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 0]: linux-cp: open the default netns by name when opening netlink sockets
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 0]: linux-cp: replace a route's paths when a resync re-adds it
  | `48654 <https:////gerrit.fd.io/r/c/vpp/+/48654>`_ [VECr 0]: tests: add a test for tap tx packet tracing
  | `46728 <https:////gerrit.fd.io/r/c/vpp/+/46728>`_ [VECr 0]: ipsec: IPTFS (RFC 9347) unit tests
  | `48739 <https:////gerrit.fd.io/r/c/vpp/+/48739>`_ [VECr 0]: sr: reject deletion of referenced policies
  | `48738 <https:////gerrit.fd.io/r/c/vpp/+/48738>`_ [VECr 0]: tests: restore SRv6 transit coverage
  | `49230 <https:////gerrit.fd.io/r/c/vpp/+/49230>`_ [VECr 0]: cnat: free snat ports in host order
  | `49229 <https:////gerrit.fd.io/r/c/vpp/+/49229>`_ [VECr 0]: cnat: count sessions in fibs bound before first use
  | `46355 <https:////gerrit.fd.io/r/c/vpp/+/46355>`_ [VECr 0]: ip: fix fragmentation with negative buffer offset
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 1]: fib: decide the glean source by the address it holds
  | `49178 <https:////gerrit.fd.io/r/c/vpp/+/49178>`_ [VECr 1]: tests: capture the ospf hello after the neighbor
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 2]: fib: populate the glean on source reactivation
  | `49021 <https:////gerrit.fd.io/r/c/vpp/+/49021>`_ [VECr 2]: fib: source the glean of a connected prefix from its first address
  | `47816 <https:////gerrit.fd.io/r/c/vpp/+/47816>`_ [VECr 2]: linux-cp: test routes that use nexthop objects
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 2]: dhcp: bound client option parsing to the packet
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 2]: linux-cp: remove the routes of a deleted nexthop object
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 2]: nat: select dynamic translation by source prefix
  | `46579 <https:////gerrit.fd.io/r/c/vpp/+/46579>`_ [VECr 3]: misc: patch to test maketest action timeout
  | `47281 <https:////gerrit.fd.io/r/c/vpp/+/47281>`_ [VECr 3]: dhcp: guard against NULL link-local in DHCPv6 PD and IA_NA clients
  | `49022 <https:////gerrit.fd.io/r/c/vpp/+/49022>`_ [VECr 3]: vrrp: only the last master VR removes a shared virtual MAC
  | `48641 <https:////gerrit.fd.io/r/c/vpp/+/48641>`_ [VECr 4]: snort: send chained packets in chains of descriptors
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 5]: cnat: preserve UDP zero-checksum semantics through NAT
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 5]: cnat: weighted Maglev, drain, lockless port retry
  | `48979 <https:////gerrit.fd.io/r/c/vpp/+/48979>`_ [VECr 5]: lb: fix UDP checksum and reply source port on NAT VIPs
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 5]: cnat: bidirectional L3 metrics and config API
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 5]: cnat: add VRF-aware v2 API and cross-VRF LB
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 6]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `48353 <https:////gerrit.fd.io/r/c/vpp/+/48353>`_ [VECr 6]: cnat: fix VRF client, ICMPv6 PMTUD and purge bugs
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 6]: nat: add opt-in per-host counters to nat44-ed
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 6]: cnat: skip session alloc on unmatched ICMP errors
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VECr 6]: cnat: do not count unsupported IP protocols as session alloc failure
  | `46087 <https:////gerrit.fd.io/r/c/vpp/+/46087>`_ [VECr 6]: cnat: wait for cnat scanner session cleanup
  | `48835 <https:////gerrit.fd.io/r/c/vpp/+/48835>`_ [VECr 7]: dhcp: reset the client on the main thread after a NAK
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 7]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 7]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 8]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 11]: dhcp: remove option 82 from replies relayed to the client
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 11]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 13]: fib: keep drop state of paths when copying
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 13]: linux-cp: flush link routes in all IPv4 tables
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 14]: ip: parse table ids as unsigned in CLI commands
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 16]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 20]: abf: clear stale flow hash left by reassembly
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 22]: ip: move IPv6 specials when binding an enabled interface
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 24]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 24]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 24]: bfd: reflect S-BFD requests sent over MPLS paths
  | `48029 <https:////gerrit.fd.io/r/c/vpp/+/48029>`_ [VECr 24]: tests: make QEMU interface API timeout configurable
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 25]: fib: make popular path-list transition a one-shot
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 26]: pppoe: fix local mac of session on sub-interface
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 27]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 28]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified

unittest: **Dave Barach** <vpp@barachs.net>, **Florin Coras** <florin.coras@gmail.com>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)
  | `46355 <https:////gerrit.fd.io/r/c/vpp/+/46355>`_ [VECr 0]: ip: fix fragmentation with negative buffer offset
  | `49021 <https:////gerrit.fd.io/r/c/vpp/+/49021>`_ [VECr 2]: fib: source the glean of a connected prefix from its first address
  | `47450 <https:////gerrit.fd.io/r/c/vpp/+/47450>`_ [VECr 5]: rdma: add cloned TX packet probe
  | `48232 <https:////gerrit.fd.io/r/c/vpp/+/48232>`_ [VECr 7]: unittest: cut overhead in the bihash thread test
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 27]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

vcl: **Florin Coras** <florin.coras@gmail.com>
  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [VECr 1]: misc: patch to test CI infra

vlib: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `46954 <https:////gerrit.fd.io/r/c/vpp/+/46954>`_ [VECr 9]: vlib: leave a MANA VF down when taking its netvsc device

vnet: **Damjan Marion** <dmarion@0xa5.net>
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VECr 0]: ipsec: IPTFS (RFC 9347)
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 24]: bfd: document the S-BFD reflector
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 24]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 24]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 24]: bfd: reflect S-BFD requests sent over MPLS paths

vppapigen: **Ole Troan** <otroan@employees.org>
  | `49038 <https:////gerrit.fd.io/r/c/vpp/+/49038>`_ [VECr 1]: vppapigen: move the node counters from .api files to C
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 13]: api: add build-time python stub generation via vppapigen

vppinfra: **Dave Barach** <vpp@barachs.net>
  | `49176 <https:////gerrit.fd.io/r/c/vpp/+/49176>`_ [VECr 0]: vppinfra: compute ptclosure in place

vrrp: **Matthew Smith** <mgsmith@netgate.com>
  | `49022 <https:////gerrit.fd.io/r/c/vpp/+/49022>`_ [VECr 3]: vrrp: only the last master VR removes a shared virtual MAC

Authors:
--------
**Please rebase and fix verification failures on these gerrit changes.**

**Aaron Wisner** <aaronwisner@gmail.com>:

  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VeC 35]: crypto: retain contexts until asynchronous work completes

**Akos Orban** <orbanakos2001@gmail.com>:

  | `45001 <https:////gerrit.fd.io/r/c/vpp/+/45001>`_ [vEC 6]: cnat: fix show cnat translation for specific translation id
  | `44995 <https:////gerrit.fd.io/r/c/vpp/+/44995>`_ [VEc 6]: cnat: fix show cnat client showing invalid for client id

**Alexander Chernavin** <chernavin@mts.ru>:

  | `46481 <https:////gerrit.fd.io/r/c/vpp/+/46481>`_ [VeC 99]: acl: add callback hooks for list add/del

**Andrey Vasilevsky** <anvanster@gmail.com>:

  | `46487 <https:////gerrit.fd.io/r/c/vpp/+/46487>`_ [VeC 76]: nat: look up address-only static mappings with protocol 0

**Anil Kainikara** <anilkumar911@gmail.com>:

  | `46256 <https:////gerrit.fd.io/r/c/vpp/+/46256>`_ [vec 153]: crypto: openssl - check ctx alloc/init in key-add

**Anton Blazhko** <ablazhko@cisco.com>:

  | `45808 <https:////gerrit.fd.io/r/c/vpp/+/45808>`_ [Vec 70]: devices: Convert PIPE to plugin

**Ariel Liguori** <arielik@gmail.com>:

  | `47480 <https:////gerrit.fd.io/r/c/vpp/+/47480>`_ [VeC 40]: dpdk: fix alignment of rx and tx trace records

**Aritra Basu** <aritrbas@cisco.com>:

  | `44350 <https:////gerrit.fd.io/r/c/vpp/+/44350>`_ [Vec 36]: ip6-nd: fix unicast NA handling in ND proxy
  | `46530 <https:////gerrit.fd.io/r/c/vpp/+/46530>`_ [VeC 119]: gha: skip build/test verify jobs for docs-only changes
  | `45705 <https:////gerrit.fd.io/r/c/vpp/+/45705>`_ [Vec 162]: kube-test: support CalicoVPP repo restructure (backward-compatible)

**Benoît Ganne** <bganne@cisco.com>:

  | `46368 <https:////gerrit.fd.io/r/c/vpp/+/46368>`_ [VeC 141]: vppinfra: make vec_foreach_pointer empty-safe
  | `46117 <https:////gerrit.fd.io/r/c/vpp/+/46117>`_ [VeC 177]: vppapigen: fix vppapigen depfile without imports

**Damjan Marion** <dmarion@0xa5.net>:

  | `49241 <https:////gerrit.fd.io/r/c/vpp/+/49241>`_ [vEC 0]: misc: annotate coverity false positives

**Dennis Lanov** <dennis.lanov@gmail.com>:

  | `46270 <https:////gerrit.fd.io/r/c/vpp/+/46270>`_ [VeC 154]: acl: correct interface command help

**Denys Haryachyy** <garyachy@gmail.com>:

  | `47058 <https:////gerrit.fd.io/r/c/vpp/+/47058>`_ [VeC 61]: acl: stop counting hash hits in a shared per-entry field

**Dmitry Valter** <dvalter@protonmail.com>:

  | `47512 <https:////gerrit.fd.io/r/c/vpp/+/47512>`_ [VeC 39]: ipip: fix test assertions
  | `47513 <https:////gerrit.fd.io/r/c/vpp/+/47513>`_ [VeC 39]: tests: fix mtu test assertions

**Florin Coras** <florin.coras@gmail.com>:

  | `48954 <https:////gerrit.fd.io/r/c/vpp/+/48954>`_ [vEC 4]: snort: check buffers the daq client returns for injection

**G. Paul Ziemba** <pz-vpp-dev@ziemba.us>:

  | `45510 <https:////gerrit.fd.io/r/c/vpp/+/45510>`_ [veC 102]: crypto: add op tracing capability
  | `45699 <https:////gerrit.fd.io/r/c/vpp/+/45699>`_ [VeC 131]: dpdk: buffer bug fixes

**Gopalakrishnan Subramani** <gsubramani@idirect.net>:

  | `47023 <https:////gerrit.fd.io/r/c/vpp/+/47023>`_ [veC 68]: igmp: set proxy mfib Accept on host and Forward on router

**GregMiller** <greg@gregmiller.co.za>:

  | `46129 <https:////gerrit.fd.io/r/c/vpp/+/46129>`_ [VeC 176]: pppoe: native per-session rx policing in pppoe-decap node
  | `46125 <https:////gerrit.fd.io/r/c/vpp/+/46125>`_ [VeC 176]: pppoe: add combined subscriber session provisioning API

**Hadi Rayan Al-Sandid** <halsandi@cisco.com>:

  | `44803 <https:////gerrit.fd.io/r/c/vpp/+/44803>`_ [VEc 0]: sfdp: add sfdp-session-stats service
  | `46588 <https:////gerrit.fd.io/r/c/vpp/+/46588>`_ [veC 107]: sfdp_services: various sfdp nat improvements
  | `44847 <https:////gerrit.fd.io/r/c/vpp/+/44847>`_ [VeC 168]: sfdp: modify tenant_index type from u16 to u32
  | `45964 <https:////gerrit.fd.io/r/c/vpp/+/45964>`_ [VeC 175]: flow: add parameter to pre-allocate global pool
  | `45481 <https:////gerrit.fd.io/r/c/vpp/+/45481>`_ [veC 175]: flow: add action VNET_FLOW_ACTION_STEER_TO_PORT
  | `45637 <https:////gerrit.fd.io/r/c/vpp/+/45637>`_ [VeC 175]: dpdk: add support for VNET_FLOW_ACTION_AGE action
  | `45633 <https:////gerrit.fd.io/r/c/vpp/+/45633>`_ [veC 175]: dpdk: add support for represented port action
  | `45482 <https:////gerrit.fd.io/r/c/vpp/+/45482>`_ [Vec 176]: sfdp: add verdict-testbench service
  | `46043 <https:////gerrit.fd.io/r/c/vpp/+/46043>`_ [VeC 176]: flow: add APIs to support new flow actions
  | `45636 <https:////gerrit.fd.io/r/c/vpp/+/45636>`_ [VeC 176]: flow: add flow aging support

**Hanataba Azaka** <northern.snow.x@gmail.com>:

  | `46041 <https:////gerrit.fd.io/r/c/vpp/+/46041>`_ [VEc 6]: cnat: make session scanner budget configurable

**Hedi Bouattour** <hedibouattour2010@gmail.com>:

  | `46147 <https:////gerrit.fd.io/r/c/vpp/+/46147>`_ [VEc 6]: npol: support prednat policies
  | `45914 <https:////gerrit.fd.io/r/c/vpp/+/45914>`_ [VEc 6]: cnat: preallocate ts_pools to eliminate reader locks on timestamp get

**Janik** <janik.haag@imc.com>:

  | `46122 <https:////gerrit.fd.io/r/c/vpp/+/46122>`_ [Vec 148]: build: fix make install-deps for fedora targets
  | `46123 <https:////gerrit.fd.io/r/c/vpp/+/46123>`_ [VeC 177]: vcl: add regression test for nonblocking connect()
  | `46124 <https:////gerrit.fd.io/r/c/vpp/+/46124>`_ [VeC 177]: vcl: add regression test for ignorable flags

**Jerome Tollet** <jtollet@cisco.com>:

  | `49243 <https:////gerrit.fd.io/r/c/vpp/+/49243>`_ [vEC 0]: sfdp_services: allocate nat flows on first tenant
  | `47384 <https:////gerrit.fd.io/r/c/vpp/+/47384>`_ [VeC 39]: spdk: remove obsolete RX prototype state
  | `47270 <https:////gerrit.fd.io/r/c/vpp/+/47270>`_ [VeC 52]: build: refresh optional SPDK upstream snapshot

**Jiajun Liang** <3138947285@qq.com>:

  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VEc 2]: pppoeclient: add PPPoE client plugin

**Kai Ji** <kai.ji@intel.com>:

  | `48124 <https:////gerrit.fd.io/r/c/vpp/+/48124>`_ [vEC 9]: dpdk: migrate buffer DMA mapping to device APIs
  | `48123 <https:////gerrit.fd.io/r/c/vpp/+/48123>`_ [vEC 9]: dpdk: bump dependency build to DPDK 26.11
  | `48125 <https:////gerrit.fd.io/r/c/vpp/+/48125>`_ [vEC 9]: dpdk: fix cryptodev initialization and QAT linkage
  | `46925 <https:////gerrit.fd.io/r/c/vpp/+/46925>`_ [Vec 49]: crypto: fix engine registration and async dispatch
  | `46926 <https:////gerrit.fd.io/r/c/vpp/+/46926>`_ [VeC 72]: dpdk: fix QAT cryptodev AEAD sessions
  | `46927 <https:////gerrit.fd.io/r/c/vpp/+/46927>`_ [VeC 77]: crypto: fix fixed-tag AEAD validation

**Keith Spinney** <kspinney@cisco.com>:

  | `46526 <https:////gerrit.fd.io/r/c/vpp/+/46526>`_ [VeC 40]: lb: fix NAT66 UDP/IPv6 checksum zero-fold
  | `46525 <https:////gerrit.fd.io/r/c/vpp/+/46525>`_ [Vec 72]: fib: barrier-protect fib_path_list_destroy()

**Klement Sekera** <ksekera@netgate.com>:

  | `47809 <https:////gerrit.fd.io/r/c/vpp/+/47809>`_ [VeC 31]: ipsec: drop a malformed IPv6 AH packet in AH decrypt
  | `47383 <https:////gerrit.fd.io/r/c/vpp/+/47383>`_ [VeC 46]: ip: fix IPv6 SVR total payload length
  | `45470 <https:////gerrit.fd.io/r/c/vpp/+/45470>`_ [VeC 49]: vppinfra: add cast to prevent warning
  | `46963 <https:////gerrit.fd.io/r/c/vpp/+/46963>`_ [VeC 56]: tests: fix fragment_rfc791/fragment_rfc8200 bugs
  | `47177 <https:////gerrit.fd.io/r/c/vpp/+/47177>`_ [VeC 58]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47172 <https:////gerrit.fd.io/r/c/vpp/+/47172>`_ [VeC 60]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47173 <https:////gerrit.fd.io/r/c/vpp/+/47173>`_ [VeC 60]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47020 <https:////gerrit.fd.io/r/c/vpp/+/47020>`_ [VeC 68]: tests: skip parameterized_class base classes in discovery
  | `46789 <https:////gerrit.fd.io/r/c/vpp/+/46789>`_ [veC 68]: test: wait for handoff queues to drain before reading a capture
  | `46995 <https:////gerrit.fd.io/r/c/vpp/+/46995>`_ [VeC 68]: tests: improve return type consistency
  | `46788 <https:////gerrit.fd.io/r/c/vpp/+/46788>`_ [VeC 93]: vlib: add show handoff pending CLI

**Longxiang Lyu** <lolv@microsoft.com>:

  | `45685 <https:////gerrit.fd.io/r/c/vpp/+/45685>`_ [VEc 11]: ipip: add p2ap ipip tunnel

**Maxim Evdokimov** <lonsdevil@gmail.com>:

  | `47200 <https:////gerrit.fd.io/r/c/vpp/+/47200>`_ [VeC 55]: dpdk: fix clib file descriptor leak on admin down

**Maxime Peim** <maxime.peim@gmail.com>:

  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [vEC 5]: dpdk: support async flow offload
  | `47701 <https:////gerrit.fd.io/r/c/vpp/+/47701>`_ [vEC 20]: tests: avoid preexec callbacks when pinning iperf

**Micha? Czerwonka** <mczka.mczka@gmail.com>:

  | `46900 <https:////gerrit.fd.io/r/c/vpp/+/46900>`_ [VeC 76]: vpp: vpp/vnet/main.c fix parsing vpp option and improve description of usage

**Mohammad Mahdi Nemati Haravani** <nemati.mahdi255@gmail.com>:

  | `44303 <https:////gerrit.fd.io/r/c/vpp/+/44303>`_ [Vec 42]: build: fix vpp-ext-deps install and clean paths

**Mohammed HAWARI** <momohawari@gmail.com>:

  | `42343 <https:////gerrit.fd.io/r/c/vpp/+/42343>`_ [VeC 117]: vcl: LDP default to regular option

**Mohsin Kazmi** <sykazmi@cisco.com>:

  | `42886 <https:////gerrit.fd.io/r/c/vpp/+/42886>`_ [Vec 121]: ipip: fix support for ipip6o6 from linux tunnel

**Mykyta Demusenko** <mdemusen@cisco.com>:

  | `46625 <https:////gerrit.fd.io/r/c/vpp/+/46625>`_ [VeC 98]: teib: move the TEIB implementation to a plugin
  | `46602 <https:////gerrit.fd.io/r/c/vpp/+/46602>`_ [Vec 98]: teib: narrow the C API and add a vnet-owned service boundary
  | `46724 <https:////gerrit.fd.io/r/c/vpp/+/46724>`_ [Vec 98]: teib: add tests for the TEIB API

**Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>:

  | `45099 <https:////gerrit.fd.io/r/c/vpp/+/45099>`_ [Vec 36]: ip6-nd: add all-dst mode to ND mirror proxy
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VeC 38]: ip6-nd: make Neighbor Advertisement punting configurable

**Ole Troan** <otroan@employees.org>:

  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VeC 35]: papi: read stats scalars and gauges when they are accessed
  | `47668 <https:////gerrit.fd.io/r/c/vpp/+/47668>`_ [VeC 35]: papi: derive the stats ring metadata stride
  | `46511 <https:////gerrit.fd.io/r/c/vpp/+/46511>`_ [veC 35]: stats: add directory command to vpp_get_stats
  | `46920 <https:////gerrit.fd.io/r/c/vpp/+/46920>`_ [Vec 41]: ip: stop forwarding the Ethernet trailer
  | `46380 <https:////gerrit.fd.io/r/c/vpp/+/46380>`_ [Vec 138]: vppapigen: fix unaligned access to packed messages

**Omer Dashti** <odashti@teridion.com>:

  | `47402 <https:////gerrit.fd.io/r/c/vpp/+/47402>`_ [VeC 44]: fib: fix stale importer pointer in attached-export walk

**Onong Tayeng** <onong.tayeng@gmail.com>:

  | `46752 <https:////gerrit.fd.io/r/c/vpp/+/46752>`_ [VEc 6]: cnat: update cnat plugin documentation
  | `46726 <https:////gerrit.fd.io/r/c/vpp/+/46726>`_ [VEc 6]: cnat: clear stale default SNAT policy pointer
  | `46753 <https:////gerrit.fd.io/r/c/vpp/+/46753>`_ [VEc 6]: cnat: prevent SNAT policy aliasing across FIBs
  | `46471 <https:////gerrit.fd.io/r/c/vpp/+/46471>`_ [VEc 6]: cnat: improve flow statistics and error coverage

**Pavlo Piatakov** <ppiatako@cisco.com>:

  | `47273 <https:////gerrit.fd.io/r/c/vpp/+/47273>`_ [vEC 7]: ip-neighbor: add neighbour table event counters

**Pawel Szymanski** <pawel.szymanski@intel.com>:

  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VeC 34]: build: Changes in makefiles to enabe build on FreeBSD
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VeC 36]: vapi: Incorrect handling EAGAIN on unix domain socket transport

**Pierre Pfister** <pierre@meter.com>:

  | `46858 <https:////gerrit.fd.io/r/c/vpp/+/46858>`_ [vEC 26]: vlib: resume a process once per suspension
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VeC 36]: af_packet: fix polling queue count on new queues

**Pieter Meyer** <pieteras.meyer@gmail.com>:

  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VeC 37]: urpf: don't crash deleting a table with urpf-accept entries

**Pim van Pelt** <pim@ipng.nl>:

  | `49164 <https:////gerrit.fd.io/r/c/vpp/+/49164>`_ [vEC 0]: linux-cp: convert cli commands

**Poornima Kandhade** <poornika@cisco.com>:

  | `46424 <https:////gerrit.fd.io/r/c/vpp/+/46424>`_ [veC 33]: sfdp: add lifecycle records to session stats ring

**Qi Zhang** <zzqqqqwq77@gmail.com>:

  | `46458 <https:////gerrit.fd.io/r/c/vpp/+/46458>`_ [veC 108]: vlib: detect freed buffer‑chain on node dispatch for double‑free debug
  | `46643 <https:////gerrit.fd.io/r/c/vpp/+/46643>`_ [veC 108]: vnet: fix double-free in bcast fragment reassembly

**Ram Subramanian** <ram@meter.com>:

  | `46442 <https:////gerrit.fd.io/r/c/vpp/+/46442>`_ [VeC 82]: vnet: install missing vnet headers

**Robert Shearman** <robertshearman@gmail.com>:

  | `46019 <https:////gerrit.fd.io/r/c/vpp/+/46019>`_ [VEc 1]: misc: fix potential OOB read during flow hash calculations
  | `45957 <https:////gerrit.fd.io/r/c/vpp/+/45957>`_ [VEc 8]: vlib: ASAN-poison unallocated buffers
  | `46051 <https:////gerrit.fd.io/r/c/vpp/+/46051>`_ [VeC 53]: ip: fix punt socket rx when multiple FDs are ready
  | `44551 <https:////gerrit.fd.io/r/c/vpp/+/44551>`_ [VeC 63]: vppapigen: fix inconsistency in paths JSON
  | `46050 <https:////gerrit.fd.io/r/c/vpp/+/46050>`_ [VeC 85]: ip: fix ip mroute bulk insertion CLI for certain inputs

**Ruben Herold** <ruben@puettmann.net>:

  | `47276 <https:////gerrit.fd.io/r/c/vpp/+/47276>`_ [VEc 20]: arp: fix reply for local address with adj-fib

**Ryan Wolfe** <rnwolfe@google.com>:

  | `46492 <https:////gerrit.fd.io/r/c/vpp/+/46492>`_ [VeC 58]: linux-cp: don't copy an unknown link speed to the host tap

**Samuel Benko** <sbenko@cisco.com>:

  | `48871 <https:////gerrit.fd.io/r/c/vpp/+/48871>`_ [vEC 7]: http: fix http/1.0 connection handling
  | `45765 <https:////gerrit.fd.io/r/c/vpp/+/45765>`_ [VeC 175]: tls: propagate verify config for dtls

**Sergiy Bachynskyy** <sbachyns@cisco.com>:

  | `46206 <https:////gerrit.fd.io/r/c/vpp/+/46206>`_ [VeC 161]: ipfix: move to a plugin

**Shuzo Ichiyoshi** <deadcafe.beef@gmail.com>:

  | `46180 <https:////gerrit.fd.io/r/c/vpp/+/46180>`_ [VeC 134]: session: check event collector lookups
  | `46178 <https:////gerrit.fd.io/r/c/vpp/+/46178>`_ [VeC 141]: session: validate app for async connect RPC
  | `46352 <https:////gerrit.fd.io/r/c/vpp/+/46352>`_ [VeC 143]: vppinfra: serialize VM map page size lookup
  | `46341 <https:////gerrit.fd.io/r/c/vpp/+/46341>`_ [VeC 145]: hsa: make TLS client CLI MP-safe
  | `46311 <https:////gerrit.fd.io/r/c/vpp/+/46311>`_ [VeC 147]: tcp: handle retransmitted SYN-ACK in TIME-WAIT

**Stanislav Zaikin** <zstaseg@gmail.com>:

  | `47322 <https:////gerrit.fd.io/r/c/vpp/+/47322>`_ [VeC 37]: vxlan: check available headroom
  | `47321 <https:////gerrit.fd.io/r/c/vpp/+/47321>`_ [VeC 37]: vlib: add helper to check available headroom in vlib_buffer_t
  | `44249 <https:////gerrit.fd.io/r/c/vpp/+/44249>`_ [Vec 47]: fib: dump by src not only contributing routes
  | `47106 <https:////gerrit.fd.io/r/c/vpp/+/47106>`_ [Vec 48]: vnet: rewrite nodes to check available headroom

**Suresh Sundararaman** <suresh.serc@gmail.com>:

  | `47289 <https:////gerrit.fd.io/r/c/vpp/+/47289>`_ [vEC 22]: tests: add temporary core backtrace crash diagnostic
  | `46516 <https:////gerrit.fd.io/r/c/vpp/+/46516>`_ [vEC 22]: misc: surs patch to test CI infra

**Viacheslav Zakharchenko** <vzakharc@cisco.com>:

  | `45807 <https:////gerrit.fd.io/r/c/vpp/+/45807>`_ [Vec 154]: bfd: Introduce vppinfra/callback_data based vnet notifier for FIB/ADJ notifications
  | `45810 <https:////gerrit.fd.io/r/c/vpp/+/45810>`_ [Vec 155]: bfd: Extract to plugin

**Vladimir Lavor** <vlavor@cisco.com>:

  | `46268 <https:////gerrit.fd.io/r/c/vpp/+/46268>`_ [VeC 154]: vlib: expose error severity in stats segment

**Vladimir Ratnikov** <vratnikov@netgate.com>:

  | `45650 <https:////gerrit.fd.io/r/c/vpp/+/45650>`_ [VEc 16]: flowprobe: count based sampling support

**Vratko Polak** <vrpolak@cisco.com>:

  | `46703 <https:////gerrit.fd.io/r/c/vpp/+/46703>`_ [VeC 89]: buffers: make natural layout always default

**Vu Viet Thanh** <thanhvv.b24cn539@stu.ptit.edu.vn>:

  | `49181 <https:////gerrit.fd.io/r/c/vpp/+/49181>`_ [vEC 0]: spdk: request TX flush so segments carry PSH

**Wei Wang** <weiwa@cisco.com>:

  | `46085 <https:////gerrit.fd.io/r/c/vpp/+/46085>`_ [Vec 174]: tls: tls session resumption code and host stack tests

**Yang Liu** <numbksco@gmail.com>:

  | `46018 <https:////gerrit.fd.io/r/c/vpp/+/46018>`_ [Vec 166]: vppinfra: add loongarch64 architecture support

**Yuto Suzuki** <offside.items03@icloud.com>:

  | `45503 <https:////gerrit.fd.io/r/c/vpp/+/45503>`_ [VEc 23]: ip6-nd: update secondary RA prefixes for subnets
  | `45504 <https:////gerrit.fd.io/r/c/vpp/+/45504>`_ [VEc 23]: ip6-nd: support RDNSS option in IPv6 RA

**amodenko+sbg-github@cisco.com** <amodenko+sbg-github@cisco.com>:

  | `47919 <https:////gerrit.fd.io/r/c/vpp/+/47919>`_ [VEc 15]: vlib: preserve worker timers during node refork

**echo** <614699596@qq.com>:

  | `49216 <https:////gerrit.fd.io/r/c/vpp/+/49216>`_ [vEC 0]: interface: fix RX pcap capture on bond members
  | `49217 <https:////gerrit.fd.io/r/c/vpp/+/49217>`_ [vEC 0]: interface: fix RX pcap on VLAN sub-interfaces

**lv jl** <junlong.lv@ericsson.com>:

  | `48968 <https:////gerrit.fd.io/r/c/vpp/+/48968>`_ [VEc 0]: af_packet: drop rx packets queued across admin down/up

**marek zavodsky** <mazavods@gmail.com>:

  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VEc 0]: http: add 100 Continue support

**niklesh** <nikleshparshaboina@gmail.com>:

  | `45016 <https:////gerrit.fd.io/r/c/vpp/+/45016>`_ [vEC 6]: cnat: add scope_id to session key
  | `46546 <https:////gerrit.fd.io/r/c/vpp/+/46546>`_ [VeC 115]: vlib: re-base the timing wheel when arming an empty wheel

**steven luong** <sluong@cisco.com>:

  | `45756 <https:////gerrit.fd.io/r/c/vpp/+/45756>`_ [Vec 56]: vcl: fix crash when closing listener with pending accepts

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
authors          136
maintainers      89
committers       3
abandoned        0
================ ===

