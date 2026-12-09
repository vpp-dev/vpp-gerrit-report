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
generated on Wednesday 2026-12-09, 12:41:35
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

  | `48238 <https:////gerrit.fd.io/r/c/vpp/+/48238>`_ [VECR 0]: tests: remove the fixed delay before each test
  | `48293 <https:////gerrit.fd.io/r/c/vpp/+/48293>`_ [VECR 0]: tests: wait for the dead API client to be reaped
  | `48767 <https:////gerrit.fd.io/r/c/vpp/+/48767>`_ [VECR 0]: tests: skip no-reply waits in wireguard tests
  | `48769 <https:////gerrit.fd.io/r/c/vpp/+/48769>`_ [VECR 0]: tests: use shorter batches for large esp packets
  | `48841 <https:////gerrit.fd.io/r/c/vpp/+/48841>`_ [VECR 0]: tests: verify bfd sequence of stale hellos
  | `48237 <https:////gerrit.fd.io/r/c/vpp/+/48237>`_ [VECR 0]: tests: probe ipv6 readiness in vm tests
  | `48188 <https:////gerrit.fd.io/r/c/vpp/+/48188>`_ [VECR 0]: tests: wait for the iperf server socket

Maintainers:
------------
| **Please review these gerrit changes.**

| **NOTE: Gerrit changes may be included under more than one feature based on the modified files regardless of the feature list included on the commit headline.**

abf: **Neale Ranns** <neale.ranns@gmail.com>
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 13]: abf: clear stale flow hash left by reassembly

acl: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `47511 <https:////gerrit.fd.io/r/c/vpp/+/47511>`_ [VECr 13]: acl: bound collision-list rescans on no-op split

af_packet: **N/A
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 0]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 23]: af_packet: set ip4 checksum offload flag
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 28]: af_packet: fix polling queue count on new queues

api: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 21]: api: Modify shared memory handling to support FreeBSD

buffers: **Damjan Marion** <dmarion@0xa5.net>, **Dave Barach** <vpp@barachs.net>
  | `47321 <https:////gerrit.fd.io/r/c/vpp/+/47321>`_ [VECr 30]: vlib: add helper to check available headroom in vlib_buffer_t

build: **Damjan Marion** <dmarion@0xa5.net>
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 1]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 5]: api: add build-time python stub generation via vppapigen
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 26]: build: Changes in makefiles to enabe build on FreeBSD

cnat: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48354 <https:////gerrit.fd.io/r/c/vpp/+/48354>`_ [VECr 0]: cnat: eliminate hot-path timestamp rwlock and add scanner budget
  | `48353 <https:////gerrit.fd.io/r/c/vpp/+/48353>`_ [VECr 0]: cnat: fix VRF client lifecycle, ICMPv6 PMTUD and session purge bugs
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 0]: cnat: add VRF-aware v2 translation API and cross-VRF load balancing
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 0]: cnat: add weighted Maglev, graceful backend drain and lockless port retry
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 0]: cnat: add bidirectional VIP/backend L3 counters and metrics config API
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 8]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 8]: cnat: skip session allocation on unmatched ICMP error packets
  | `48330 <https:////gerrit.fd.io/r/c/vpp/+/48330>`_ [VECr 10]: cnat: delete only a fib's own snat policy
  | `48329 <https:////gerrit.fd.io/r/c/vpp/+/48329>`_ [VECr 10]: cnat: clear default snat policy on delete

crypto: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 27]: crypto: retain contexts until asynchronous work completes

dhcp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48835 <https:////gerrit.fd.io/r/c/vpp/+/48835>`_ [VECr 0]: dhcp: reset the client on the main thread after a NAK
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 3]: dhcp: remove option 82 from replies relayed to the client
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 13]: dhcp: bound client option parsing to the packet

docs: **Dave Wallace** <dwallacelf@gmail.com>
  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [VECr 0]: misc: patch to test CI infra
  | `46529 <https:////gerrit.fd.io/r/c/vpp/+/46529>`_ [VECr 0]: docs: Get the VPP Source
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 0]: rdma: add mlx5 dv tso support for raw packet tx
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 1]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `48126 <https:////gerrit.fd.io/r/c/vpp/+/48126>`_ [VECr 1]: docs: document DPDK 26.11 build and validation
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 7]: pppoeclient: add PPPoE client plugin
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 16]: bfd: document the S-BFD reflector
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 16]: bfd: add S-BFD reflector configuration
  | `46032 <https:////gerrit.fd.io/r/c/vpp/+/46032>`_ [VECr 20]: docs: document build-time VPP parameters
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 21]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified

dpdk: **Damjan Marion** <dmarion@0xa5.net>, **Mohammed Hawari** <momohawari@gmail.com>
  | `46939 <https:////gerrit.fd.io/r/c/vpp/+/46939>`_ [VECr 13]: dpdk: don't leak chained mbufs when multi-seg is disabled
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 26]: build: Changes in makefiles to enabe build on FreeBSD
  | `45675 <https:////gerrit.fd.io/r/c/vpp/+/45675>`_ [VECr 28]: dpdk: log MFIB MAC replay tolerance at debug level

ebuild: **Dave Barach** <vpp@barachs.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 26]: build: Changes in makefiles to enabe build on FreeBSD

fib: **Neale Ranns** <neale.ranns@gmail.com>
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 4]: ip: clear stale tx index on local delivery
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 5]: fib: keep drop state of paths when copying
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 7]: ip: parse table ids as unsigned in CLI commands
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 14]: linux-cp: replace a route's paths when a resync re-adds it
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 17]: fib: make popular path-list transition a one-shot
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 20]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 20]: fib: populate the glean on source reactivation

flow: **Damjan Marion** <dmarion@0xa5.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 26]: build: Changes in makefiles to enabe build on FreeBSD

gha: **Dave Wallace** <dwallacelf@gmail.com>
  | `48202 <https:////gerrit.fd.io/r/c/vpp/+/48202>`_ [VECr 1]: gha: install matching vpp external dependencies

hs-test: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 1]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation

hsa: **Florin Coras** <florin.coras@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 26]: build: Changes in makefiles to enabe build on FreeBSD

interface: **Dave Barach** <vpp@barachs.net>
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 14]: ip: move IPv6 specials when binding an enabled interface

ioam: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 19]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

ip6: **Neale Ranns** <neale.ranns@gmail.com>, **Jon Loeliger** <loeliger@gmail.com>
  | `45954 <https:////gerrit.fd.io/r/c/vpp/+/45954>`_ [VECr 0]: ip: fix adjacent packet overwrite with ip6 frags
  | `45955 <https:////gerrit.fd.io/r/c/vpp/+/45955>`_ [VECr 0]: ip: fix adjacent packet overwrite with ip frags
  | `47445 <https:////gerrit.fd.io/r/c/vpp/+/47445>`_ [VECr 2]: ip6: fix show ip6-ll interface selector
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 4]: ip: clear stale tx index on local delivery
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 7]: ip: parse table ids as unsigned in CLI commands
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 19]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47808 <https:////gerrit.fd.io/r/c/vpp/+/47808>`_ [VECr 23]: ip6: keep the custom app error next across ICMP setup

ip6-nd: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 30]: ip6-nd: make Neighbor Advertisement punting configurable

ipsec: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `47809 <https:////gerrit.fd.io/r/c/vpp/+/47809>`_ [VECr 23]: ipsec: drop a malformed IPv6 AH packet in AH decrypt
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 27]: crypto: retain contexts until asynchronous work completes

l2: **Steven Luong** <sluong@cisco.com>
  | `48771 <https:////gerrit.fd.io/r/c/vpp/+/48771>`_ [VECr 1]: l2: fix ager aging out active MACs when the scan crosses a minute

linux-cp: **Neale Ranns** <neale.ranns@gmail.com>, **Matthew Smith** <mgsmith@netgate.com>
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 5]: linux-cp: flush link routes in all IPv4 tables
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 7]: linux-cp: remove the routes of a deleted nexthop object
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 12]: linux-cp: force the netlink socket's receive buffer size
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 14]: linux-cp: open the default netns by name when opening netlink sockets
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 14]: linux-cp: replace a route's paths when a resync re-adds it
  | `47814 <https:////gerrit.fd.io/r/c/vpp/+/47814>`_ [VECr 20]: linux-cp: sync interface state when creating a pair

misc: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 1]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 5]: api: add build-time python stub generation via vppapigen
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 7]: pppoeclient: add PPPoE client plugin
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 21]: api: Modify shared memory handling to support FreeBSD
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 21]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 26]: build: Changes in makefiles to enabe build on FreeBSD
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 28]: vapi: Incorrect handling EAGAIN on unix domain socket transport

mpls: **Neale Ranns** <neale.ranns@gmail.com>
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 7]: ip: parse table ids as unsigned in CLI commands

nat: **Ole Troan** <otroan@employees.org>, **Filip Varga** <fivarga@cisco.com>, **Klement Sekera** <ksekera@netgate.com>
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 7]: nat: select dynamic translation by source prefix
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 8]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 9]: nat: add opt-in per-host counters to nat44-ed
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 9]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `47872 <https:////gerrit.fd.io/r/c/vpp/+/47872>`_ [VECr 21]: nat: seed nat64 port allocation at initialization

nsh: **N/A
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 19]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

papi: **Ole Troan** <otroan@employees.org>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 26]: build: Changes in makefiles to enabe build on FreeBSD
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 28]: papi: read stats scalars and gauges when they are accessed
  | `47668 <https:////gerrit.fd.io/r/c/vpp/+/47668>`_ [VECr 28]: papi: derive the stats ring metadata stride

pg: **Dave Barach** <vpp@barachs.net>
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 3]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'

pnat: **Ole Troan** <otroan@employees.org>
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 0]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 0]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation

pppoe: **N/A
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 18]: pppoe: fix local mac of session on sub-interface

quic: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Florin Coras** <florin.coras@gmail.com>
  | `48850 <https:////gerrit.fd.io/r/c/vpp/+/48850>`_ [VECr 0]: quic: fix partially overlapping stream data
  | `46315 <https:////gerrit.fd.io/r/c/vpp/+/46315>`_ [VECr 7]: quic: quic_quicly add uso support

rdma: **Benoît Ganne** <bganne@cisco.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 0]: rdma: add mlx5 dv tso support for raw packet tx

session: **Florin Coras** <florin.coras@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 26]: build: Changes in makefiles to enabe build on FreeBSD

spdk: **Jerome Tollet** <jtollet@cisco.com>
  | `46736 <https:////gerrit.fd.io/r/c/vpp/+/46736>`_ [VECr 2]: spdk: consume deferred rx buffers safely
  | `47874 <https:////gerrit.fd.io/r/c/vpp/+/47874>`_ [VECr 4]: spdk: allow explicit nvme pci attach via vfio

svm: **Dave Barach** <vpp@barachs.net>
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 21]: api: Modify shared memory handling to support FreeBSD

tests: **Klement Sekera** <ksekera@netgate.com>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `48211 <https:////gerrit.fd.io/r/c/vpp/+/48211>`_ [VECr 0]: tests: run igmp host query timers on the vpp clock
  | `48194 <https:////gerrit.fd.io/r/c/vpp/+/48194>`_ [VECr 0]: tests: overlap af_xdp veth settling
  | `48835 <https:////gerrit.fd.io/r/c/vpp/+/48835>`_ [VECr 0]: dhcp: reset the client on the main thread after a NAK
  | `48839 <https:////gerrit.fd.io/r/c/vpp/+/48839>`_ [VECr 0]: vlib: wait on the clock only while adjusting virtual time
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 0]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 0]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 0]: cnat: add VRF-aware v2 translation API and cross-VRF load balancing
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 0]: cnat: add weighted Maglev, graceful backend drain and lockless port retry
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 0]: cnat: add bidirectional VIP/backend L3 counters and metrics config API
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 0]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `48815 <https:////gerrit.fd.io/r/c/vpp/+/48815>`_ [VECr 0]: wireguard: route control packets in peer table
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 1]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `48738 <https:////gerrit.fd.io/r/c/vpp/+/48738>`_ [VECr 1]: tests: restore SRv6 transit coverage
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 3]: dhcp: remove option 82 from replies relayed to the client
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 3]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'
  | `46087 <https:////gerrit.fd.io/r/c/vpp/+/46087>`_ [VECr 3]: cnat: wait for cnat scanner session cleanup
  | `48236 <https:////gerrit.fd.io/r/c/vpp/+/48236>`_ [VECr 4]: nsim: check scheduled and actual release times
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 5]: fib: keep drop state of paths when copying
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 5]: linux-cp: flush link routes in all IPv4 tables
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 7]: ip: parse table ids as unsigned in CLI commands
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 7]: pppoeclient: add PPPoE client plugin
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 7]: nat: select dynamic translation by source prefix
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 7]: linux-cp: remove the routes of a deleted nexthop object
  | `47816 <https:////gerrit.fd.io/r/c/vpp/+/47816>`_ [VECr 7]: linux-cp: test routes that use nexthop objects
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 8]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 8]: cnat: skip session allocation on unmatched ICMP error packets
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 8]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 9]: nat: add opt-in per-host counters to nat44-ed
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 9]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `48330 <https:////gerrit.fd.io/r/c/vpp/+/48330>`_ [VECr 10]: cnat: delete only a fib's own snat policy
  | `48329 <https:////gerrit.fd.io/r/c/vpp/+/48329>`_ [VECr 10]: cnat: clear default snat policy on delete
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 12]: linux-cp: force the netlink socket's receive buffer size
  | `48214 <https:////gerrit.fd.io/r/c/vpp/+/48214>`_ [VECr 12]: tests: shorten cli api timeout fixtures
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 13]: dhcp: bound client option parsing to the packet
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 13]: abf: clear stale flow hash left by reassembly
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 14]: linux-cp: open the default netns by name when opening netlink sockets
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 14]: ip: move IPv6 specials when binding an enabled interface
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 14]: linux-cp: replace a route's paths when a resync re-adds it
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 16]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 16]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 16]: bfd: reflect S-BFD requests sent over MPLS paths
  | `48029 <https:////gerrit.fd.io/r/c/vpp/+/48029>`_ [VECr 16]: tests: make QEMU interface API timeout configurable
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 17]: fib: make popular path-list transition a one-shot
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 18]: pppoe: fix local mac of session on sub-interface
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 19]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 20]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 20]: fib: populate the glean on source reactivation
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 21]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 23]: af_packet: set ip4 checksum offload flag
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 27]: crypto: retain contexts until asynchronous work completes
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 28]: papi: read stats scalars and gauges when they are accessed
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 28]: af_packet: fix polling queue count on new queues
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 29]: urpf: don't crash deleting a table with urpf-accept entries
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 30]: ip6-nd: make Neighbor Advertisement punting configurable

unittest: **Dave Barach** <vpp@barachs.net>, **Florin Coras** <florin.coras@gmail.com>
  | `48232 <https:////gerrit.fd.io/r/c/vpp/+/48232>`_ [VECr 0]: unittest: cut overhead in the bihash thread test
  | `47450 <https:////gerrit.fd.io/r/c/vpp/+/47450>`_ [VECr 4]: rdma: add cloned TX packet probe
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 19]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 27]: crypto: retain contexts until asynchronous work completes

urpf: **Neale Ranns** <neale.ranns@gmail.com>
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 29]: urpf: don't crash deleting a table with urpf-accept entries

vapi: **Ole Troan** <otroan@employees.org>
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 28]: vapi: Incorrect handling EAGAIN on unix domain socket transport

vcl: **Florin Coras** <florin.coras@gmail.com>
  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [VECr 0]: misc: patch to test CI infra

vlib: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48839 <https:////gerrit.fd.io/r/c/vpp/+/48839>`_ [VECr 0]: vlib: wait on the clock only while adjusting virtual time
  | `46954 <https:////gerrit.fd.io/r/c/vpp/+/46954>`_ [VECr 2]: vlib: leave a MANA VF down when taking its netvsc device
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 26]: build: Changes in makefiles to enabe build on FreeBSD

vnet: **Damjan Marion** <dmarion@0xa5.net>
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 16]: bfd: document the S-BFD reflector
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 16]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 16]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 16]: bfd: reflect S-BFD requests sent over MPLS paths

vperf: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>, **Dave Wallace** <dwallacelf@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 26]: build: Changes in makefiles to enabe build on FreeBSD

vppapigen: **Ole Troan** <otroan@employees.org>
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 5]: api: add build-time python stub generation via vppapigen

vppinfra: **Dave Barach** <vpp@barachs.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 26]: build: Changes in makefiles to enabe build on FreeBSD

vxlan: **Steven Luong** <sluong@cisco.com>
  | `47322 <https:////gerrit.fd.io/r/c/vpp/+/47322>`_ [VECr 30]: vxlan: check available headroom

wireguard: **Artem Glazychev** <glazychev@mts.ru>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `48815 <https:////gerrit.fd.io/r/c/vpp/+/48815>`_ [VECr 0]: wireguard: route control packets in peer table
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 27]: crypto: retain contexts until asynchronous work completes

Authors:
--------
**Please rebase and fix verification failures on these gerrit changes.**

**Akeel Ali** <akeelapi@gmail.com>:

  | `45686 <https:////gerrit.fd.io/r/c/vpp/+/45686>`_ [Vec 176]: ip_validate: new plugin to drop packets with invalid addresses

**Akos Orban** <orbanakos2001@gmail.com>:

  | `44995 <https:////gerrit.fd.io/r/c/vpp/+/44995>`_ [Vec 35]: cnat: fix show cnat client showing invalid for client id
  | `45001 <https:////gerrit.fd.io/r/c/vpp/+/45001>`_ [veC 36]: cnat: fix show cnat translation for specific translation id

**Alexander Chernavin** <chernavin@mts.ru>:

  | `46481 <https:////gerrit.fd.io/r/c/vpp/+/46481>`_ [VeC 91]: acl: add callback hooks for list add/del

**Andrey Vasilevsky** <anvanster@gmail.com>:

  | `46487 <https:////gerrit.fd.io/r/c/vpp/+/46487>`_ [VeC 68]: nat: look up address-only static mappings with protocol 0

**Anil Kainikara** <anilkumar911@gmail.com>:

  | `46256 <https:////gerrit.fd.io/r/c/vpp/+/46256>`_ [vec 145]: crypto: openssl - check ctx alloc/init in key-add

**Anton Blazhko** <ablazhko@cisco.com>:

  | `45808 <https:////gerrit.fd.io/r/c/vpp/+/45808>`_ [Vec 62]: devices: Convert PIPE to plugin

**Ariel Liguori** <arielik@gmail.com>:

  | `47480 <https:////gerrit.fd.io/r/c/vpp/+/47480>`_ [VeC 32]: dpdk: fix alignment of rx and tx trace records

**Aritra Basu** <aritrbas@cisco.com>:

  | `48849 <https:////gerrit.fd.io/r/c/vpp/+/48849>`_ [vEC 0]: clang-vpp-plugin: fix ASan builds
  | `48870 <https:////gerrit.fd.io/r/c/vpp/+/48870>`_ [vEC 0]: tests: fix OSPF checksum check on Python 3.10
  | `44350 <https:////gerrit.fd.io/r/c/vpp/+/44350>`_ [VEc 28]: ip6-nd: fix unicast NA handling in ND proxy
  | `46530 <https:////gerrit.fd.io/r/c/vpp/+/46530>`_ [VeC 111]: gha: skip build/test verify jobs for docs-only changes
  | `45705 <https:////gerrit.fd.io/r/c/vpp/+/45705>`_ [Vec 154]: kube-test: support CalicoVPP repo restructure (backward-compatible)

**Benoît Ganne** <bganne@cisco.com>:

  | `46368 <https:////gerrit.fd.io/r/c/vpp/+/46368>`_ [VeC 133]: vppinfra: make vec_foreach_pointer empty-safe
  | `46117 <https:////gerrit.fd.io/r/c/vpp/+/46117>`_ [VeC 169]: vppapigen: fix vppapigen depfile without imports

**Damjan Marion** <dmarion@0xa5.net>:

  | `48875 <https:////gerrit.fd.io/r/c/vpp/+/48875>`_ [vEC 0]: ikev2: retransmit requests and send one at a time
  | `48872 <https:////gerrit.fd.io/r/c/vpp/+/48872>`_ [vEC 0]: ikev2: terminate file names given on the cli
  | `48846 <https:////gerrit.fd.io/r/c/vpp/+/48846>`_ [vEC 0]: ospf: restart the interface on an MTU change
  | `48810 <https:////gerrit.fd.io/r/c/vpp/+/48810>`_ [vEC 0]: perfmon: use styled text in show commands
  | `48858 <https:////gerrit.fd.io/r/c/vpp/+/48858>`_ [vEC 0]: lldp: add YAML config
  | `48857 <https:////gerrit.fd.io/r/c/vpp/+/48857>`_ [vEC 0]: cdp: add YAML config
  | `48811 <https:////gerrit.fd.io/r/c/vpp/+/48811>`_ [vEC 0]: perfmon: allow perfmon section in YAML config
  | `48869 <https:////gerrit.fd.io/r/c/vpp/+/48869>`_ [vEC 0]: vrrp: wait two intervals for the next advertisement in tests
  | `48868 <https:////gerrit.fd.io/r/c/vpp/+/48868>`_ [vEC 0]: ipip: return no such entry for an unknown 6rd tunnel
  | `48867 <https:////gerrit.fd.io/r/c/vpp/+/48867>`_ [vEC 0]: ipsec: remove warnings about the action resolve
  | `48866 <https:////gerrit.fd.io/r/c/vpp/+/48866>`_ [vEC 0]: wireguard: log with a vlib log class
  | `48865 <https:////gerrit.fd.io/r/c/vpp/+/48865>`_ [vEC 0]: lacp: log with a vlib log class
  | `48864 <https:////gerrit.fd.io/r/c/vpp/+/48864>`_ [vEC 0]: vrrp: log with a vlib log class
  | `48863 <https:////gerrit.fd.io/r/c/vpp/+/48863>`_ [vEC 0]: geneve: add YAML config
  | `48862 <https:////gerrit.fd.io/r/c/vpp/+/48862>`_ [vEC 0]: vxlan: add YAML config
  | `48861 <https:////gerrit.fd.io/r/c/vpp/+/48861>`_ [vEC 0]: geneve: convert cli commands
  | `48860 <https:////gerrit.fd.io/r/c/vpp/+/48860>`_ [vEC 0]: vxlan: convert cli commands
  | `48859 <https:////gerrit.fd.io/r/c/vpp/+/48859>`_ [vEC 0]: geneve: register the bypass features
  | `48856 <https:////gerrit.fd.io/r/c/vpp/+/48856>`_ [vEC 0]: lldp: convert cli commands
  | `48855 <https:////gerrit.fd.io/r/c/vpp/+/48855>`_ [vEC 0]: cdp: convert cli commands
  | `48854 <https:////gerrit.fd.io/r/c/vpp/+/48854>`_ [vEC 0]: lldp: fix the interface of the CLI and the API
  | `48853 <https:////gerrit.fd.io/r/c/vpp/+/48853>`_ [vEC 0]: vlib: let declarative commands in braces span lines
  | `48824 <https:////gerrit.fd.io/r/c/vpp/+/48824>`_ [vEC 0]: pg: show hw-addr of ethernet interfaces only
  | `48851 <https:////gerrit.fd.io/r/c/vpp/+/48851>`_ [vEC 0]: misc: add debug logging to the YAML config examples
  | `48809 <https:////gerrit.fd.io/r/c/vpp/+/48809>`_ [vEC 0]: vppinfra: print table fractions as JSON does
  | `48848 <https:////gerrit.fd.io/r/c/vpp/+/48848>`_ [vEC 0]: isis: add IS-IS plugin
  | `48847 <https:////gerrit.fd.io/r/c/vpp/+/48847>`_ [vEC 0]: ospf: fix crash at exit with a deleted interface
  | `48821 <https:////gerrit.fd.io/r/c/vpp/+/48821>`_ [vEC 0]: pg: fix the rx interface of streams
  | `48827 <https:////gerrit.fd.io/r/c/vpp/+/48827>`_ [vEC 0]: pg: look the source of pcap streams up by id
  | `48829 <https:////gerrit.fd.io/r/c/vpp/+/48829>`_ [vEC 0]: pg: refuse streams on workers which do not exist
  | `48826 <https:////gerrit.fd.io/r/c/vpp/+/48826>`_ [vEC 0]: pg: require the id of new interfaces in the CLI
  | `48820 <https:////gerrit.fd.io/r/c/vpp/+/48820>`_ [vEC 0]: pg: fail enabling unknown streams in the API

**Dennis Lanov** <dennis.lanov@gmail.com>:

  | `46270 <https:////gerrit.fd.io/r/c/vpp/+/46270>`_ [VeC 146]: acl: correct interface command help

**Denys Haryachyy** <garyachy@gmail.com>:

  | `47058 <https:////gerrit.fd.io/r/c/vpp/+/47058>`_ [VeC 53]: acl: stop counting hash hits in a shared per-entry field

**Dmitry Valter** <dvalter@protonmail.com>:

  | `47512 <https:////gerrit.fd.io/r/c/vpp/+/47512>`_ [VeC 31]: ipip: fix test assertions
  | `47513 <https:////gerrit.fd.io/r/c/vpp/+/47513>`_ [VeC 31]: tests: fix mtu test assertions

**G. Paul Ziemba** <pz-vpp-dev@ziemba.us>:

  | `46728 <https:////gerrit.fd.io/r/c/vpp/+/46728>`_ [VeC 41]: ipsec: IPTFS (RFC 9347) unit tests
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VeC 42]: ipsec: IPTFS (RFC 9347)
  | `45510 <https:////gerrit.fd.io/r/c/vpp/+/45510>`_ [veC 94]: crypto: add op tracing capability
  | `45699 <https:////gerrit.fd.io/r/c/vpp/+/45699>`_ [VeC 123]: dpdk: buffer bug fixes

**Gopalakrishnan Subramani** <gsubramani@idirect.net>:

  | `47023 <https:////gerrit.fd.io/r/c/vpp/+/47023>`_ [veC 60]: igmp: set proxy mfib Accept on host and Forward on router

**GregMiller** <greg@gregmiller.co.za>:

  | `46129 <https:////gerrit.fd.io/r/c/vpp/+/46129>`_ [VeC 169]: pppoe: native per-session rx policing in pppoe-decap node
  | `46125 <https:////gerrit.fd.io/r/c/vpp/+/46125>`_ [VeC 169]: pppoe: add combined subscriber session provisioning API

**Hadi Rayan Al-Sandid** <halsandi@cisco.com>:

  | `44803 <https:////gerrit.fd.io/r/c/vpp/+/44803>`_ [Vec 64]: sfdp: add sfdp-session-stats service
  | `46588 <https:////gerrit.fd.io/r/c/vpp/+/46588>`_ [veC 99]: sfdp_services: various sfdp nat improvements
  | `44847 <https:////gerrit.fd.io/r/c/vpp/+/44847>`_ [VeC 160]: sfdp: modify tenant_index type from u16 to u32
  | `45964 <https:////gerrit.fd.io/r/c/vpp/+/45964>`_ [VeC 168]: flow: add parameter to pre-allocate global pool
  | `45481 <https:////gerrit.fd.io/r/c/vpp/+/45481>`_ [veC 168]: flow: add action VNET_FLOW_ACTION_STEER_TO_PORT
  | `45637 <https:////gerrit.fd.io/r/c/vpp/+/45637>`_ [VeC 168]: dpdk: add support for VNET_FLOW_ACTION_AGE action
  | `45633 <https:////gerrit.fd.io/r/c/vpp/+/45633>`_ [veC 168]: dpdk: add support for represented port action
  | `45482 <https:////gerrit.fd.io/r/c/vpp/+/45482>`_ [Vec 168]: sfdp: add verdict-testbench service
  | `46043 <https:////gerrit.fd.io/r/c/vpp/+/46043>`_ [VeC 168]: flow: add APIs to support new flow actions
  | `45636 <https:////gerrit.fd.io/r/c/vpp/+/45636>`_ [VeC 168]: flow: add flow aging support

**Hanataba Azaka** <northern.snow.x@gmail.com>:

  | `46041 <https:////gerrit.fd.io/r/c/vpp/+/46041>`_ [Vec 39]: cnat: make session scanner budget configurable

**Hedi Bouattour** <hedibouattour2010@gmail.com>:

  | `46147 <https:////gerrit.fd.io/r/c/vpp/+/46147>`_ [Vec 165]: npol: support prednat policies
  | `45914 <https:////gerrit.fd.io/r/c/vpp/+/45914>`_ [Vec 170]: cnat: preallocate ts_pools to eliminate reader locks on timestamp get

**Ivan Shvedunov** <ishvedunov@netgate.com>:

  | `48654 <https:////gerrit.fd.io/r/c/vpp/+/48654>`_ [VEc 1]: tests: add a test for tap tx packet tracing

**Janik** <janik.haag@imc.com>:

  | `46122 <https:////gerrit.fd.io/r/c/vpp/+/46122>`_ [Vec 140]: build: fix make install-deps for fedora targets
  | `46123 <https:////gerrit.fd.io/r/c/vpp/+/46123>`_ [VeC 169]: vcl: add regression test for nonblocking connect()
  | `46124 <https:////gerrit.fd.io/r/c/vpp/+/46124>`_ [VeC 169]: vcl: add regression test for ignorable flags

**Jerome Tollet** <jtollet@cisco.com>:

  | `48831 <https:////gerrit.fd.io/r/c/vpp/+/48831>`_ [vEC 0]: tests: use virtual time in bfd auth tests
  | `48874 <https:////gerrit.fd.io/r/c/vpp/+/48874>`_ [vEC 0]: tests: build only the libmemif test app
  | `48873 <https:////gerrit.fd.io/r/c/vpp/+/48873>`_ [vEC 0]: tests: skip dad for veth host ipv6 addresses
  | `47384 <https:////gerrit.fd.io/r/c/vpp/+/47384>`_ [VeC 32]: spdk: remove obsolete RX prototype state
  | `47270 <https:////gerrit.fd.io/r/c/vpp/+/47270>`_ [VeC 44]: build: refresh optional SPDK upstream snapshot

**Jiajun Liang** <3138947285@qq.com>:

  | `47281 <https:////gerrit.fd.io/r/c/vpp/+/47281>`_ [VeC 43]: dhcp: fix PD client crash without link-local

**Kai Ji** <kai.ji@intel.com>:

  | `48124 <https:////gerrit.fd.io/r/c/vpp/+/48124>`_ [vEC 1]: dpdk: migrate buffer DMA mapping to device APIs
  | `48123 <https:////gerrit.fd.io/r/c/vpp/+/48123>`_ [vEC 1]: dpdk: bump dependency build to DPDK 26.11
  | `48125 <https:////gerrit.fd.io/r/c/vpp/+/48125>`_ [vEC 1]: dpdk: fix cryptodev initialization and QAT linkage
  | `46925 <https:////gerrit.fd.io/r/c/vpp/+/46925>`_ [Vec 42]: crypto: fix engine registration and async dispatch
  | `46926 <https:////gerrit.fd.io/r/c/vpp/+/46926>`_ [VeC 64]: dpdk: fix QAT cryptodev AEAD sessions
  | `46927 <https:////gerrit.fd.io/r/c/vpp/+/46927>`_ [VeC 70]: crypto: fix fixed-tag AEAD validation

**Keith Spinney** <kspinney@cisco.com>:

  | `46526 <https:////gerrit.fd.io/r/c/vpp/+/46526>`_ [VeC 32]: lb: fix NAT66 UDP/IPv6 checksum zero-fold
  | `46525 <https:////gerrit.fd.io/r/c/vpp/+/46525>`_ [Vec 64]: fib: barrier-protect fib_path_list_destroy()

**Klement Sekera** <ksekera@netgate.com>:

  | `47383 <https:////gerrit.fd.io/r/c/vpp/+/47383>`_ [VeC 39]: ip: fix IPv6 SVR total payload length
  | `45470 <https:////gerrit.fd.io/r/c/vpp/+/45470>`_ [VeC 42]: vppinfra: add cast to prevent warning
  | `46963 <https:////gerrit.fd.io/r/c/vpp/+/46963>`_ [VeC 48]: tests: fix fragment_rfc791/fragment_rfc8200 bugs
  | `47177 <https:////gerrit.fd.io/r/c/vpp/+/47177>`_ [VeC 51]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47172 <https:////gerrit.fd.io/r/c/vpp/+/47172>`_ [VeC 52]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47173 <https:////gerrit.fd.io/r/c/vpp/+/47173>`_ [VeC 52]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47020 <https:////gerrit.fd.io/r/c/vpp/+/47020>`_ [VeC 60]: tests: skip parameterized_class base classes in discovery
  | `46789 <https:////gerrit.fd.io/r/c/vpp/+/46789>`_ [veC 60]: test: wait for handoff queues to drain before reading a capture
  | `46995 <https:////gerrit.fd.io/r/c/vpp/+/46995>`_ [VeC 61]: tests: improve return type consistency
  | `46788 <https:////gerrit.fd.io/r/c/vpp/+/46788>`_ [VeC 85]: vlib: add show handoff pending CLI

**Longxiang Lyu** <lolv@microsoft.com>:

  | `45685 <https:////gerrit.fd.io/r/c/vpp/+/45685>`_ [VEc 3]: ipip: add p2ap ipip tunnel

**Matus Fabian** <mfabianlf@pm.me>:

  | `46579 <https:////gerrit.fd.io/r/c/vpp/+/46579>`_ [vEC 0]: misc: patch to test maketest action timeout

**Maxim Evdokimov** <lonsdevil@gmail.com>:

  | `47200 <https:////gerrit.fd.io/r/c/vpp/+/47200>`_ [VeC 47]: dpdk: fix clib file descriptor leak on admin down

**Maxime Peim** <maxime.peim@gmail.com>:

  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [vEC 0]: dpdk: support async flow offload
  | `47701 <https:////gerrit.fd.io/r/c/vpp/+/47701>`_ [vEC 12]: tests: avoid preexec callbacks when pinning iperf

**Micha? Czerwonka** <mczka.mczka@gmail.com>:

  | `46900 <https:////gerrit.fd.io/r/c/vpp/+/46900>`_ [VeC 69]: vpp: vpp/vnet/main.c fix parsing vpp option and improve description of usage

**Mohammad Mahdi Nemati Haravani** <nemati.mahdi255@gmail.com>:

  | `44303 <https:////gerrit.fd.io/r/c/vpp/+/44303>`_ [Vec 35]: build: fix vpp-ext-deps install and clean paths

**Mohammed HAWARI** <momohawari@gmail.com>:

  | `42343 <https:////gerrit.fd.io/r/c/vpp/+/42343>`_ [VeC 109]: vcl: LDP default to regular option

**Mohsin Kazmi** <sykazmi@cisco.com>:

  | `42886 <https:////gerrit.fd.io/r/c/vpp/+/42886>`_ [Vec 114]: ipip: fix support for ipip6o6 from linux tunnel

**Mykyta Demusenko** <mdemusen@cisco.com>:

  | `46625 <https:////gerrit.fd.io/r/c/vpp/+/46625>`_ [VeC 90]: teib: move the TEIB implementation to a plugin
  | `46602 <https:////gerrit.fd.io/r/c/vpp/+/46602>`_ [Vec 90]: teib: narrow the C API and add a vnet-owned service boundary
  | `46724 <https:////gerrit.fd.io/r/c/vpp/+/46724>`_ [Vec 90]: teib: add tests for the TEIB API

**Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>:

  | `45099 <https:////gerrit.fd.io/r/c/vpp/+/45099>`_ [VEc 28]: ip6-nd: add all-dst mode to ND mirror proxy

**Ole Troan** <otroan@employees.org>:

  | `46511 <https:////gerrit.fd.io/r/c/vpp/+/46511>`_ [vEC 28]: stats: add directory command to vpp_get_stats
  | `46920 <https:////gerrit.fd.io/r/c/vpp/+/46920>`_ [Vec 34]: ip: stop forwarding the Ethernet trailer
  | `46380 <https:////gerrit.fd.io/r/c/vpp/+/46380>`_ [Vec 130]: vppapigen: fix unaligned access to packed messages

**Omer Dashti** <odashti@teridion.com>:

  | `47402 <https:////gerrit.fd.io/r/c/vpp/+/47402>`_ [VeC 36]: fib: fix stale importer pointer in attached-export walk

**Onong Tayeng** <onong.tayeng@gmail.com>:

  | `46471 <https:////gerrit.fd.io/r/c/vpp/+/46471>`_ [VEc 0]: cnat: improve flow statistics and error coverage
  | `46753 <https:////gerrit.fd.io/r/c/vpp/+/46753>`_ [Vec 35]: cnat: prevent SNAT policy aliasing across FIBs
  | `46726 <https:////gerrit.fd.io/r/c/vpp/+/46726>`_ [Vec 77]: cnat: clear stale default SNAT policy pointer
  | `46752 <https:////gerrit.fd.io/r/c/vpp/+/46752>`_ [Vec 84]: cnat: update cnat plugin documentation

**Pavlo Piatakov** <ppiatako@cisco.com>:

  | `47273 <https:////gerrit.fd.io/r/c/vpp/+/47273>`_ [VeC 43]: ip-neighbor: add neighbour table event counters
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VeC 90]: cnat: do not count unsupported IP protocols as session alloc failure

**Pierre Pfister** <pierre@meter.com>:

  | `46858 <https:////gerrit.fd.io/r/c/vpp/+/46858>`_ [vEC 18]: vlib: resume a process once per suspension

**Pim van Pelt** <pim@ipng.nl>:

  | `47515 <https:////gerrit.fd.io/r/c/vpp/+/47515>`_ [VeC 31]: af_packet: restore 802.1ad tags with the correct TPID

**Poornima Kandhade** <poornika@cisco.com>:

  | `46424 <https:////gerrit.fd.io/r/c/vpp/+/46424>`_ [vEC 25]: sfdp: add lifecycle records to session stats ring

**Qi Zhang** <zzqqqqwq77@gmail.com>:

  | `46458 <https:////gerrit.fd.io/r/c/vpp/+/46458>`_ [veC 101]: vlib: detect freed buffer‑chain on node dispatch for double‑free debug
  | `46643 <https:////gerrit.fd.io/r/c/vpp/+/46643>`_ [veC 101]: vnet: fix double-free in bcast fragment reassembly

**Ram Subramanian** <ram@meter.com>:

  | `46442 <https:////gerrit.fd.io/r/c/vpp/+/46442>`_ [VeC 74]: vnet: install missing vnet headers

**Robert Shearman** <robertshearman@gmail.com>:

  | `45957 <https:////gerrit.fd.io/r/c/vpp/+/45957>`_ [VEc 0]: vlib: ASAN-poison unallocated buffers
  | `46051 <https:////gerrit.fd.io/r/c/vpp/+/46051>`_ [VeC 45]: ip: fix punt socket rx when multiple FDs are ready
  | `44551 <https:////gerrit.fd.io/r/c/vpp/+/44551>`_ [VeC 55]: vppapigen: fix inconsistency in paths JSON
  | `46050 <https:////gerrit.fd.io/r/c/vpp/+/46050>`_ [VeC 78]: ip: fix ip mroute bulk insertion CLI for certain inputs
  | `46019 <https:////gerrit.fd.io/r/c/vpp/+/46019>`_ [vec 135]: misc: fix potential OOB read during flow hash calculations

**Ruben Herold** <ruben@puettmann.net>:

  | `47276 <https:////gerrit.fd.io/r/c/vpp/+/47276>`_ [VEc 13]: arp: fix reply for local address with adj-fib

**Ryan Wolfe** <rnwolfe@google.com>:

  | `46492 <https:////gerrit.fd.io/r/c/vpp/+/46492>`_ [VeC 50]: linux-cp: don't copy an unknown link speed to the host tap

**Samuel Benko** <sbenko@cisco.com>:

  | `48871 <https:////gerrit.fd.io/r/c/vpp/+/48871>`_ [vEC 0]: http: fix http/1.0 connection handling
  | `45765 <https:////gerrit.fd.io/r/c/vpp/+/45765>`_ [VeC 167]: tls: propagate verify config for dtls

**Sergiy Bachynskyy** <sbachyns@cisco.com>:

  | `46206 <https:////gerrit.fd.io/r/c/vpp/+/46206>`_ [VeC 153]: ipfix: move to a plugin

**Shuzo Ichiyoshi** <deadcafe.beef@gmail.com>:

  | `48739 <https:////gerrit.fd.io/r/c/vpp/+/48739>`_ [vEC 1]: sr: reject deletion of referenced policies
  | `46180 <https:////gerrit.fd.io/r/c/vpp/+/46180>`_ [VeC 126]: session: check event collector lookups
  | `46355 <https:////gerrit.fd.io/r/c/vpp/+/46355>`_ [VeC 133]: ip: fix fragmentation with negative buffer offset
  | `46178 <https:////gerrit.fd.io/r/c/vpp/+/46178>`_ [VeC 133]: session: validate app for async connect RPC
  | `46352 <https:////gerrit.fd.io/r/c/vpp/+/46352>`_ [VeC 135]: vppinfra: serialize VM map page size lookup
  | `46341 <https:////gerrit.fd.io/r/c/vpp/+/46341>`_ [VeC 138]: hsa: make TLS client CLI MP-safe
  | `46311 <https:////gerrit.fd.io/r/c/vpp/+/46311>`_ [VeC 140]: tcp: handle retransmitted SYN-ACK in TIME-WAIT

**Stanislav Zaikin** <zstaseg@gmail.com>:

  | `44249 <https:////gerrit.fd.io/r/c/vpp/+/44249>`_ [Vec 40]: fib: dump by src not only contributing routes
  | `47106 <https:////gerrit.fd.io/r/c/vpp/+/47106>`_ [Vec 41]: vnet: rewrite nodes to check available headroom

**Suresh Sundararaman** <suresh.serc@gmail.com>:

  | `47289 <https:////gerrit.fd.io/r/c/vpp/+/47289>`_ [vEC 14]: tests: add temporary core backtrace crash diagnostic
  | `46516 <https:////gerrit.fd.io/r/c/vpp/+/46516>`_ [vEC 14]: misc: surs patch to test CI infra

**Viacheslav Sysoev** <sys.viacheslav.oev@gmail.com>:

  | `47823 <https:////gerrit.fd.io/r/c/vpp/+/47823>`_ [VEc 1]: vlib: align trace data to cache line

**Viacheslav Zakharchenko** <vzakharc@cisco.com>:

  | `48128 <https:////gerrit.fd.io/r/c/vpp/+/48128>`_ [VEc 0]: vnet: Keep VPP running when capture runs out of memor
  | `45807 <https:////gerrit.fd.io/r/c/vpp/+/45807>`_ [Vec 147]: bfd: Introduce vppinfra/callback_data based vnet notifier for FIB/ADJ notifications
  | `45810 <https:////gerrit.fd.io/r/c/vpp/+/45810>`_ [Vec 147]: bfd: Extract to plugin

**Vladimir Lavor** <vlavor@cisco.com>:

  | `46268 <https:////gerrit.fd.io/r/c/vpp/+/46268>`_ [VeC 146]: vlib: expose error severity in stats segment

**Vladimir Ratnikov** <vratnikov@netgate.com>:

  | `45650 <https:////gerrit.fd.io/r/c/vpp/+/45650>`_ [VEc 8]: flowprobe: count based sampling support

**Vratko Polak** <vrpolak@cisco.com>:

  | `48097 <https:////gerrit.fd.io/r/c/vpp/+/48097>`_ [vEC 0]: ikev2: do not check for BN_bn2binpad as a macro
  | `46703 <https:////gerrit.fd.io/r/c/vpp/+/46703>`_ [VeC 82]: buffers: make natural layout always default

**Wei Wang** <weiwa@cisco.com>:

  | `46085 <https:////gerrit.fd.io/r/c/vpp/+/46085>`_ [Vec 166]: tls: tls session resumption code and host stack tests

**Yang Liu** <numbksco@gmail.com>:

  | `46018 <https:////gerrit.fd.io/r/c/vpp/+/46018>`_ [Vec 159]: vppinfra: add loongarch64 architecture support

**Yuto Suzuki** <offside.items03@icloud.com>:

  | `45503 <https:////gerrit.fd.io/r/c/vpp/+/45503>`_ [VEc 15]: ip6-nd: update secondary RA prefixes for subnets
  | `45504 <https:////gerrit.fd.io/r/c/vpp/+/45504>`_ [VEc 15]: ip6-nd: support RDNSS option in IPv6 RA

**amodenko+sbg-github@cisco.com** <amodenko+sbg-github@cisco.com>:

  | `47919 <https:////gerrit.fd.io/r/c/vpp/+/47919>`_ [VEc 7]: vlib: preserve worker timers during node refork

**marek zavodsky** <mazavods@gmail.com>:

  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VEc 0]: http: add 100 Continue support

**niklesh** <nikleshparshaboina@gmail.com>:

  | `45016 <https:////gerrit.fd.io/r/c/vpp/+/45016>`_ [vEC 7]: cnat: add scope_id to session key
  | `46546 <https:////gerrit.fd.io/r/c/vpp/+/46546>`_ [VeC 108]: vlib: re-base the timing wheel when arming an empty wheel

**steven luong** <sluong@cisco.com>:

  | `45756 <https:////gerrit.fd.io/r/c/vpp/+/45756>`_ [Vec 48]: vcl: fix crash when closing listener with pending accepts

Abandoned:
----------
**The following gerrit changes have not been updated in over 180 days and have been abandoned.**

**Hadi Rayan Al-Sandid** <halsandi@cisco.com>:

  | `45635 <https:////gerrit.fd.io/r/c/vpp/+/45635>`_ [A 180]: dpdk: add support for VNET_FLOW_ACTION_COUNT
  | `45634 <https:////gerrit.fd.io/r/c/vpp/+/45634>`_ [A 180]: flow: implement VNET_FLOW_ACTION_COUNT operation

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
authors          166
maintainers      89
committers       7
abandoned        2
================ ===

