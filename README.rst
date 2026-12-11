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
generated on Friday 2026-12-11, 16:19:41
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

  | `48831 <https:////gerrit.fd.io/r/c/vpp/+/48831>`_ [VECR 0]: tests: use virtual time in bfd auth tests
  | `48211 <https:////gerrit.fd.io/r/c/vpp/+/48211>`_ [VECR 0]: tests: run igmp host query timers on the vpp clock

Maintainers:
------------
| **Please review these gerrit changes.**

| **NOTE: Gerrit changes may be included under more than one feature based on the modified files regardless of the feature list included on the commit headline.**

abf: **Neale Ranns** <neale.ranns@gmail.com>
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 15]: abf: clear stale flow hash left by reassembly

acl: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `47511 <https:////gerrit.fd.io/r/c/vpp/+/47511>`_ [VECr 15]: acl: bound collision-list rescans on no-op split

af_packet: **N/A
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 2]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 30]: af_packet: fix polling queue count on new queues

api: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 23]: api: Modify shared memory handling to support FreeBSD

build: **Damjan Marion** <dmarion@0xa5.net>
  | `48970 <https:////gerrit.fd.io/r/c/vpp/+/48970>`_ [VECr 0]: build: keep ccache hits with the clang plugin
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 7]: api: add build-time python stub generation via vppapigen
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 28]: build: Changes in makefiles to enabe build on FreeBSD

cnat: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 0]: cnat: weighted Maglev, drain, lockless port retry
  | `48354 <https:////gerrit.fd.io/r/c/vpp/+/48354>`_ [VECr 0]: cnat: lockfree timestamps and scanner time budget
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 0]: cnat: bidirectional L3 metrics and config API
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 0]: cnat: add VRF-aware v2 API and cross-VRF LB
  | `48978 <https:////gerrit.fd.io/r/c/vpp/+/48978>`_ [VECr 0]: cnat: finish output processing on retransmission
  | `48353 <https:////gerrit.fd.io/r/c/vpp/+/48353>`_ [VECr 0]: cnat: fix VRF client, ICMPv6 PMTUD and purge bugs
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 0]: cnat: skip session alloc on unmatched ICMP errors
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VECr 0]: cnat: do not count unsupported IP protocols as session alloc failure
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 0]: cnat: preserve UDP/IPv4 zero checksum through NAT

crypto: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 29]: crypto: retain contexts until asynchronous work completes

dhcp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48835 <https:////gerrit.fd.io/r/c/vpp/+/48835>`_ [VECr 2]: dhcp: reset the client on the main thread after a NAK
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 5]: dhcp: remove option 82 from replies relayed to the client
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 15]: dhcp: bound client option parsing to the packet

docs: **Dave Wallace** <dwallacelf@gmail.com>
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 0]: rdma: add mlx5 dv tso support for raw packet tx
  | `48895 <https:////gerrit.fd.io/r/c/vpp/+/48895>`_ [VECr 1]: tests: add option to run only extended tests
  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [VECr 2]: misc: patch to test CI infra
  | `46529 <https:////gerrit.fd.io/r/c/vpp/+/46529>`_ [VECr 2]: docs: Get the VPP Source
  | `48126 <https:////gerrit.fd.io/r/c/vpp/+/48126>`_ [VECr 4]: docs: document DPDK 26.11 build and validation
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 9]: pppoeclient: add PPPoE client plugin
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 18]: bfd: document the S-BFD reflector
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 18]: bfd: add S-BFD reflector configuration
  | `46032 <https:////gerrit.fd.io/r/c/vpp/+/46032>`_ [VECr 22]: docs: document build-time VPP parameters
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 23]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified

dpdk: **Damjan Marion** <dmarion@0xa5.net>, **Mohammed Hawari** <momohawari@gmail.com>
  | `46939 <https:////gerrit.fd.io/r/c/vpp/+/46939>`_ [VECr 15]: dpdk: don't leak chained mbufs when multi-seg is disabled
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 28]: build: Changes in makefiles to enabe build on FreeBSD
  | `45675 <https:////gerrit.fd.io/r/c/vpp/+/45675>`_ [VECr 30]: dpdk: log MFIB MAC replay tolerance at debug level

ebuild: **Dave Barach** <vpp@barachs.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 28]: build: Changes in makefiles to enabe build on FreeBSD

fib: **Neale Ranns** <neale.ranns@gmail.com>
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 6]: ip: clear stale tx index on local delivery
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 7]: fib: keep drop state of paths when copying
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 9]: ip: parse table ids as unsigned in CLI commands
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 16]: linux-cp: replace a route's paths when a resync re-adds it
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 20]: fib: make popular path-list transition a one-shot
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 22]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 22]: fib: populate the glean on source reactivation

flow: **Damjan Marion** <dmarion@0xa5.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 28]: build: Changes in makefiles to enabe build on FreeBSD

gha: **Dave Wallace** <dwallacelf@gmail.com>
  | `48936 <https:////gerrit.fd.io/r/c/vpp/+/48936>`_ [VECr 0]: gha: use the ext deps action in merge jobs
  | `48895 <https:////gerrit.fd.io/r/c/vpp/+/48895>`_ [VECr 1]: tests: add option to run only extended tests

hsa: **Florin Coras** <florin.coras@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 28]: build: Changes in makefiles to enabe build on FreeBSD

interface: **Dave Barach** <vpp@barachs.net>
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 16]: ip: move IPv6 specials when binding an enabled interface

ioam: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 21]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

ip6: **Neale Ranns** <neale.ranns@gmail.com>, **Jon Loeliger** <loeliger@gmail.com>
  | `45954 <https:////gerrit.fd.io/r/c/vpp/+/45954>`_ [VECr 2]: ip: fix adjacent packet overwrite with ip6 frags
  | `45955 <https:////gerrit.fd.io/r/c/vpp/+/45955>`_ [VECr 2]: ip: fix adjacent packet overwrite with ip frags
  | `47445 <https:////gerrit.fd.io/r/c/vpp/+/47445>`_ [VECr 4]: ip6: fix show ip6-ll interface selector
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 6]: ip: clear stale tx index on local delivery
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 9]: ip: parse table ids as unsigned in CLI commands
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 21]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47808 <https:////gerrit.fd.io/r/c/vpp/+/47808>`_ [VECr 25]: ip6: keep the custom app error next across ICMP setup

ipsec: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `47809 <https:////gerrit.fd.io/r/c/vpp/+/47809>`_ [VECr 25]: ipsec: drop a malformed IPv6 AH packet in AH decrypt
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 29]: crypto: retain contexts until asynchronous work completes

l2: **Steven Luong** <sluong@cisco.com>
  | `48771 <https:////gerrit.fd.io/r/c/vpp/+/48771>`_ [VECr 3]: l2: fix ager aging out active MACs when the scan crosses a minute

lb: **Pierre Pfister** <pierre@meter.com>
  | `48979 <https:////gerrit.fd.io/r/c/vpp/+/48979>`_ [VECr 0]: lb: fix UDP checksum and reply source port on NAT VIPs

linux-cp: **Neale Ranns** <neale.ranns@gmail.com>, **Matthew Smith** <mgsmith@netgate.com>
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 7]: linux-cp: flush link routes in all IPv4 tables
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 9]: linux-cp: remove the routes of a deleted nexthop object
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 14]: linux-cp: force the netlink socket's receive buffer size
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 16]: linux-cp: open the default netns by name when opening netlink sockets
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 16]: linux-cp: replace a route's paths when a resync re-adds it
  | `47814 <https:////gerrit.fd.io/r/c/vpp/+/47814>`_ [VECr 22]: linux-cp: sync interface state when creating a pair

misc: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 7]: api: add build-time python stub generation via vppapigen
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 9]: pppoeclient: add PPPoE client plugin
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 23]: api: Modify shared memory handling to support FreeBSD
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 23]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 28]: build: Changes in makefiles to enabe build on FreeBSD
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 30]: vapi: Incorrect handling EAGAIN on unix domain socket transport

mpls: **Neale Ranns** <neale.ranns@gmail.com>
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 9]: ip: parse table ids as unsigned in CLI commands

nat: **Ole Troan** <otroan@employees.org>, **Filip Varga** <fivarga@cisco.com>, **Klement Sekera** <ksekera@netgate.com>
  | `47872 <https:////gerrit.fd.io/r/c/vpp/+/47872>`_ [VECr 0]: nat: seed nat64 port allocation at initialization
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 0]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 0]: nat: add opt-in per-host counters to nat44-ed
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 9]: nat: select dynamic translation by source prefix
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 10]: nat: enforce per-VRF session limits per FIB in nat44-ed

nsh: **N/A
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 21]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

papi: **Ole Troan** <otroan@employees.org>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 28]: build: Changes in makefiles to enabe build on FreeBSD
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 30]: papi: read stats scalars and gauges when they are accessed
  | `47668 <https:////gerrit.fd.io/r/c/vpp/+/47668>`_ [VECr 30]: papi: derive the stats ring metadata stride

pg: **Dave Barach** <vpp@barachs.net>
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 6]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'

pnat: **Ole Troan** <otroan@employees.org>
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 2]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 2]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation

pppoe: **N/A
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 20]: pppoe: fix local mac of session on sub-interface

quic: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Florin Coras** <florin.coras@gmail.com>
  | `46315 <https:////gerrit.fd.io/r/c/vpp/+/46315>`_ [VECr 10]: quic: quic_quicly add uso support

rdma: **Benoît Ganne** <bganne@cisco.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 0]: rdma: add mlx5 dv tso support for raw packet tx

session: **Florin Coras** <florin.coras@gmail.com>
  | `48910 <https:////gerrit.fd.io/r/c/vpp/+/48910>`_ [VECr 0]: tcp: add TCP-AO, TCP-MD5 and GTSM
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 28]: build: Changes in makefiles to enabe build on FreeBSD

spdk: **Jerome Tollet** <jtollet@cisco.com>
  | `47874 <https:////gerrit.fd.io/r/c/vpp/+/47874>`_ [VECr 0]: spdk: allow explicit nvme pci attach via vfio
  | `46736 <https:////gerrit.fd.io/r/c/vpp/+/46736>`_ [VECr 0]: spdk: consume deferred rx buffers safely

sr: **Ahmed Abdelsalam** <ahabdels@cisco.com>
  | `48739 <https:////gerrit.fd.io/r/c/vpp/+/48739>`_ [VECr 1]: sr: reject deletion of referenced policies

svm: **Dave Barach** <vpp@barachs.net>
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 23]: api: Modify shared memory handling to support FreeBSD

tcp: **Florin Coras** <florin.coras@gmail.com>
  | `48910 <https:////gerrit.fd.io/r/c/vpp/+/48910>`_ [VECr 0]: tcp: add TCP-AO, TCP-MD5 and GTSM

tests: **Klement Sekera** <ksekera@netgate.com>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 0]: cnat: weighted Maglev, drain, lockless port retry
  | `48979 <https:////gerrit.fd.io/r/c/vpp/+/48979>`_ [VECr 0]: lb: fix UDP checksum and reply source port on NAT VIPs
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 0]: cnat: bidirectional L3 metrics and config API
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 0]: cnat: add VRF-aware v2 API and cross-VRF LB
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 0]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `48353 <https:////gerrit.fd.io/r/c/vpp/+/48353>`_ [VECr 0]: cnat: fix VRF client, ICMPv6 PMTUD and purge bugs
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 0]: nat: add opt-in per-host counters to nat44-ed
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 0]: cnat: skip session alloc on unmatched ICMP errors
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VECr 0]: cnat: do not count unsupported IP protocols as session alloc failure
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 0]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `46087 <https:////gerrit.fd.io/r/c/vpp/+/46087>`_ [VECr 0]: cnat: wait for cnat scanner session cleanup
  | `48910 <https:////gerrit.fd.io/r/c/vpp/+/48910>`_ [VECr 0]: tcp: add TCP-AO, TCP-MD5 and GTSM
  | `48194 <https:////gerrit.fd.io/r/c/vpp/+/48194>`_ [VECr 0]: tests: remove the af_xdp interface setup delay
  | `48943 <https:////gerrit.fd.io/r/c/vpp/+/48943>`_ [VECr 0]: tests: run the af_xdp tests in parallel
  | `48931 <https:////gerrit.fd.io/r/c/vpp/+/48931>`_ [VECr 0]: tests: undo network fixtures that are not recorded
  | `48739 <https:////gerrit.fd.io/r/c/vpp/+/48739>`_ [VECr 1]: sr: reject deletion of referenced policies
  | `48895 <https:////gerrit.fd.io/r/c/vpp/+/48895>`_ [VECr 1]: tests: add option to run only extended tests
  | `48835 <https:////gerrit.fd.io/r/c/vpp/+/48835>`_ [VECr 2]: dhcp: reset the client on the main thread after a NAK
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 2]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 2]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 2]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `48738 <https:////gerrit.fd.io/r/c/vpp/+/48738>`_ [VECr 4]: tests: restore SRv6 transit coverage
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 5]: dhcp: remove option 82 from replies relayed to the client
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 6]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 7]: fib: keep drop state of paths when copying
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 7]: linux-cp: flush link routes in all IPv4 tables
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 9]: ip: parse table ids as unsigned in CLI commands
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 9]: pppoeclient: add PPPoE client plugin
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 9]: nat: select dynamic translation by source prefix
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 9]: linux-cp: remove the routes of a deleted nexthop object
  | `47816 <https:////gerrit.fd.io/r/c/vpp/+/47816>`_ [VECr 9]: linux-cp: test routes that use nexthop objects
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 10]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 14]: linux-cp: force the netlink socket's receive buffer size
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 15]: dhcp: bound client option parsing to the packet
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 15]: abf: clear stale flow hash left by reassembly
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 16]: linux-cp: open the default netns by name when opening netlink sockets
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 16]: ip: move IPv6 specials when binding an enabled interface
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 16]: linux-cp: replace a route's paths when a resync re-adds it
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 18]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 18]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 18]: bfd: reflect S-BFD requests sent over MPLS paths
  | `48029 <https:////gerrit.fd.io/r/c/vpp/+/48029>`_ [VECr 18]: tests: make QEMU interface API timeout configurable
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 20]: fib: make popular path-list transition a one-shot
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 20]: pppoe: fix local mac of session on sub-interface
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 21]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 22]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 22]: fib: populate the glean on source reactivation
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 23]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 29]: crypto: retain contexts until asynchronous work completes
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 30]: papi: read stats scalars and gauges when they are accessed
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 30]: af_packet: fix polling queue count on new queues

unittest: **Dave Barach** <vpp@barachs.net>, **Florin Coras** <florin.coras@gmail.com>
  | `47450 <https:////gerrit.fd.io/r/c/vpp/+/47450>`_ [VECr 0]: rdma: add cloned TX packet probe
  | `48910 <https:////gerrit.fd.io/r/c/vpp/+/48910>`_ [VECr 0]: tcp: add TCP-AO, TCP-MD5 and GTSM
  | `48232 <https:////gerrit.fd.io/r/c/vpp/+/48232>`_ [VECr 2]: unittest: cut overhead in the bihash thread test
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 21]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 29]: crypto: retain contexts until asynchronous work completes

vapi: **Ole Troan** <otroan@employees.org>
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 30]: vapi: Incorrect handling EAGAIN on unix domain socket transport

vcl: **Florin Coras** <florin.coras@gmail.com>
  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [VECr 2]: misc: patch to test CI infra

vlib: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `47823 <https:////gerrit.fd.io/r/c/vpp/+/47823>`_ [VECr 0]: vlib: align trace data to cache line
  | `46954 <https:////gerrit.fd.io/r/c/vpp/+/46954>`_ [VECr 4]: vlib: leave a MANA VF down when taking its netvsc device
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 28]: build: Changes in makefiles to enabe build on FreeBSD

vnet: **Damjan Marion** <dmarion@0xa5.net>
  | `48910 <https:////gerrit.fd.io/r/c/vpp/+/48910>`_ [VECr 0]: tcp: add TCP-AO, TCP-MD5 and GTSM
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 18]: bfd: document the S-BFD reflector
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 18]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 18]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 18]: bfd: reflect S-BFD requests sent over MPLS paths

vperf: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>, **Dave Wallace** <dwallacelf@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 28]: build: Changes in makefiles to enabe build on FreeBSD

vppapigen: **Ole Troan** <otroan@employees.org>
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 7]: api: add build-time python stub generation via vppapigen

vppinfra: **Dave Barach** <vpp@barachs.net>
  | `48940 <https:////gerrit.fd.io/r/c/vpp/+/48940>`_ [VECr 0]: vppinfra: add parse_base10, cli_type_base10 for CLI
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 28]: build: Changes in makefiles to enabe build on FreeBSD

wireguard: **Artem Glazychev** <glazychev@mts.ru>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 29]: crypto: retain contexts until asynchronous work completes

Authors:
--------
**Please rebase and fix verification failures on these gerrit changes.**

**Akeel Ali** <akeelapi@gmail.com>:

  | `45686 <https:////gerrit.fd.io/r/c/vpp/+/45686>`_ [Vec 178]: ip_validate: new plugin to drop packets with invalid addresses

**Akos Orban** <orbanakos2001@gmail.com>:

  | `45001 <https:////gerrit.fd.io/r/c/vpp/+/45001>`_ [vEC 0]: cnat: fix show cnat translation for specific translation id
  | `44995 <https:////gerrit.fd.io/r/c/vpp/+/44995>`_ [VEc 0]: cnat: fix show cnat client showing invalid for client id

**Alexander Chernavin** <chernavin@mts.ru>:

  | `46481 <https:////gerrit.fd.io/r/c/vpp/+/46481>`_ [VeC 93]: acl: add callback hooks for list add/del

**Andrey Vasilevsky** <anvanster@gmail.com>:

  | `46487 <https:////gerrit.fd.io/r/c/vpp/+/46487>`_ [VeC 70]: nat: look up address-only static mappings with protocol 0

**Anil Kainikara** <anilkumar911@gmail.com>:

  | `46256 <https:////gerrit.fd.io/r/c/vpp/+/46256>`_ [vec 148]: crypto: openssl - check ctx alloc/init in key-add

**Anton Blazhko** <ablazhko@cisco.com>:

  | `45808 <https:////gerrit.fd.io/r/c/vpp/+/45808>`_ [Vec 65]: devices: Convert PIPE to plugin

**Ariel Liguori** <arielik@gmail.com>:

  | `47480 <https:////gerrit.fd.io/r/c/vpp/+/47480>`_ [VeC 34]: dpdk: fix alignment of rx and tx trace records

**Aritra Basu** <aritrbas@cisco.com>:

  | `48971 <https:////gerrit.fd.io/r/c/vpp/+/48971>`_ [vEC 0]: cnat: skip output processing without a session
  | `44350 <https:////gerrit.fd.io/r/c/vpp/+/44350>`_ [VEc 30]: ip6-nd: fix unicast NA handling in ND proxy
  | `46530 <https:////gerrit.fd.io/r/c/vpp/+/46530>`_ [VeC 113]: gha: skip build/test verify jobs for docs-only changes
  | `45705 <https:////gerrit.fd.io/r/c/vpp/+/45705>`_ [Vec 156]: kube-test: support CalicoVPP repo restructure (backward-compatible)

**Benoît Ganne** <bganne@cisco.com>:

  | `46368 <https:////gerrit.fd.io/r/c/vpp/+/46368>`_ [VeC 135]: vppinfra: make vec_foreach_pointer empty-safe
  | `46117 <https:////gerrit.fd.io/r/c/vpp/+/46117>`_ [VeC 172]: vppapigen: fix vppapigen depfile without imports

**Damjan Marion** <dmarion@0xa5.net>:

  | `48972 <https:////gerrit.fd.io/r/c/vpp/+/48972>`_ [vEC 0]: session: keep the interface of a connect
  | `48888 <https:////gerrit.fd.io/r/c/vpp/+/48888>`_ [vEC 0]: ikev2: verify the peer certificate with a CA
  | `48887 <https:////gerrit.fd.io/r/c/vpp/+/48887>`_ [vEC 0]: ikev2: send the local certificate with signatures
  | `48886 <https:////gerrit.fd.io/r/c/vpp/+/48886>`_ [vEC 0]: ikev2: rekey the IKE SA from this side
  | `48892 <https:////gerrit.fd.io/r/c/vpp/+/48892>`_ [vEC 0]: ikev2: sign with RSASSA-PKCS1-v1_5 for an rsa-sig profile
  | `48927 <https:////gerrit.fd.io/r/c/vpp/+/48927>`_ [vEC 1]: vperf: convert cli commands

**Dennis Lanov** <dennis.lanov@gmail.com>:

  | `46270 <https:////gerrit.fd.io/r/c/vpp/+/46270>`_ [VeC 148]: acl: correct interface command help

**Denys Haryachyy** <garyachy@gmail.com>:

  | `47058 <https:////gerrit.fd.io/r/c/vpp/+/47058>`_ [VeC 55]: acl: stop counting hash hits in a shared per-entry field

**Dmitry Valter** <dvalter@protonmail.com>:

  | `47512 <https:////gerrit.fd.io/r/c/vpp/+/47512>`_ [VeC 34]: ipip: fix test assertions
  | `47513 <https:////gerrit.fd.io/r/c/vpp/+/47513>`_ [VeC 34]: tests: fix mtu test assertions

**G. Paul Ziemba** <pz-vpp-dev@ziemba.us>:

  | `46728 <https:////gerrit.fd.io/r/c/vpp/+/46728>`_ [VeC 44]: ipsec: IPTFS (RFC 9347) unit tests
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VeC 44]: ipsec: IPTFS (RFC 9347)
  | `45510 <https:////gerrit.fd.io/r/c/vpp/+/45510>`_ [veC 96]: crypto: add op tracing capability
  | `45699 <https:////gerrit.fd.io/r/c/vpp/+/45699>`_ [VeC 125]: dpdk: buffer bug fixes

**Gopalakrishnan Subramani** <gsubramani@idirect.net>:

  | `47023 <https:////gerrit.fd.io/r/c/vpp/+/47023>`_ [veC 63]: igmp: set proxy mfib Accept on host and Forward on router

**GregMiller** <greg@gregmiller.co.za>:

  | `46129 <https:////gerrit.fd.io/r/c/vpp/+/46129>`_ [VeC 171]: pppoe: native per-session rx policing in pppoe-decap node
  | `46125 <https:////gerrit.fd.io/r/c/vpp/+/46125>`_ [VeC 171]: pppoe: add combined subscriber session provisioning API

**Hadi Rayan Al-Sandid** <halsandi@cisco.com>:

  | `44803 <https:////gerrit.fd.io/r/c/vpp/+/44803>`_ [Vec 66]: sfdp: add sfdp-session-stats service
  | `46588 <https:////gerrit.fd.io/r/c/vpp/+/46588>`_ [veC 101]: sfdp_services: various sfdp nat improvements
  | `44847 <https:////gerrit.fd.io/r/c/vpp/+/44847>`_ [VeC 163]: sfdp: modify tenant_index type from u16 to u32
  | `45964 <https:////gerrit.fd.io/r/c/vpp/+/45964>`_ [VeC 170]: flow: add parameter to pre-allocate global pool
  | `45481 <https:////gerrit.fd.io/r/c/vpp/+/45481>`_ [veC 170]: flow: add action VNET_FLOW_ACTION_STEER_TO_PORT
  | `45637 <https:////gerrit.fd.io/r/c/vpp/+/45637>`_ [VeC 170]: dpdk: add support for VNET_FLOW_ACTION_AGE action
  | `45633 <https:////gerrit.fd.io/r/c/vpp/+/45633>`_ [veC 170]: dpdk: add support for represented port action
  | `45482 <https:////gerrit.fd.io/r/c/vpp/+/45482>`_ [Vec 171]: sfdp: add verdict-testbench service
  | `46043 <https:////gerrit.fd.io/r/c/vpp/+/46043>`_ [VeC 171]: flow: add APIs to support new flow actions
  | `45636 <https:////gerrit.fd.io/r/c/vpp/+/45636>`_ [VeC 171]: flow: add flow aging support

**Hanataba Azaka** <northern.snow.x@gmail.com>:

  | `46041 <https:////gerrit.fd.io/r/c/vpp/+/46041>`_ [VEc 0]: cnat: make session scanner budget configurable

**Hedi Bouattour** <hedibouattour2010@gmail.com>:

  | `46147 <https:////gerrit.fd.io/r/c/vpp/+/46147>`_ [VEc 0]: npol: support prednat policies
  | `45914 <https:////gerrit.fd.io/r/c/vpp/+/45914>`_ [VEc 0]: cnat: preallocate ts_pools to eliminate reader locks on timestamp get

**Ivan Shvedunov** <ishvedunov@netgate.com>:

  | `48654 <https:////gerrit.fd.io/r/c/vpp/+/48654>`_ [VEc 3]: tests: add a test for tap tx packet tracing

**Janik** <janik.haag@imc.com>:

  | `46122 <https:////gerrit.fd.io/r/c/vpp/+/46122>`_ [Vec 142]: build: fix make install-deps for fedora targets
  | `46123 <https:////gerrit.fd.io/r/c/vpp/+/46123>`_ [VeC 171]: vcl: add regression test for nonblocking connect()
  | `46124 <https:////gerrit.fd.io/r/c/vpp/+/46124>`_ [VeC 171]: vcl: add regression test for ignorable flags

**Jerome Tollet** <jtollet@cisco.com>:

  | `48930 <https:////gerrit.fd.io/r/c/vpp/+/48930>`_ [VEc 0]: tests: use virtual time in bfd v4 and sha1 tests
  | `47384 <https:////gerrit.fd.io/r/c/vpp/+/47384>`_ [VeC 34]: spdk: remove obsolete RX prototype state
  | `47270 <https:////gerrit.fd.io/r/c/vpp/+/47270>`_ [VeC 47]: build: refresh optional SPDK upstream snapshot

**Jiajun Liang** <3138947285@qq.com>:

  | `47281 <https:////gerrit.fd.io/r/c/vpp/+/47281>`_ [VeC 45]: dhcp: fix PD client crash without link-local

**Kai Ji** <kai.ji@intel.com>:

  | `48124 <https:////gerrit.fd.io/r/c/vpp/+/48124>`_ [vEC 4]: dpdk: migrate buffer DMA mapping to device APIs
  | `48123 <https:////gerrit.fd.io/r/c/vpp/+/48123>`_ [vEC 4]: dpdk: bump dependency build to DPDK 26.11
  | `48125 <https:////gerrit.fd.io/r/c/vpp/+/48125>`_ [vEC 4]: dpdk: fix cryptodev initialization and QAT linkage
  | `46925 <https:////gerrit.fd.io/r/c/vpp/+/46925>`_ [Vec 44]: crypto: fix engine registration and async dispatch
  | `46926 <https:////gerrit.fd.io/r/c/vpp/+/46926>`_ [VeC 66]: dpdk: fix QAT cryptodev AEAD sessions
  | `46927 <https:////gerrit.fd.io/r/c/vpp/+/46927>`_ [VeC 72]: crypto: fix fixed-tag AEAD validation

**Keith Spinney** <kspinney@cisco.com>:

  | `46526 <https:////gerrit.fd.io/r/c/vpp/+/46526>`_ [VeC 34]: lb: fix NAT66 UDP/IPv6 checksum zero-fold
  | `46525 <https:////gerrit.fd.io/r/c/vpp/+/46525>`_ [Vec 66]: fib: barrier-protect fib_path_list_destroy()

**Klement Sekera** <ksekera@netgate.com>:

  | `47383 <https:////gerrit.fd.io/r/c/vpp/+/47383>`_ [VeC 41]: ip: fix IPv6 SVR total payload length
  | `45470 <https:////gerrit.fd.io/r/c/vpp/+/45470>`_ [VeC 44]: vppinfra: add cast to prevent warning
  | `46963 <https:////gerrit.fd.io/r/c/vpp/+/46963>`_ [VeC 50]: tests: fix fragment_rfc791/fragment_rfc8200 bugs
  | `47177 <https:////gerrit.fd.io/r/c/vpp/+/47177>`_ [VeC 53]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47172 <https:////gerrit.fd.io/r/c/vpp/+/47172>`_ [VeC 55]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47173 <https:////gerrit.fd.io/r/c/vpp/+/47173>`_ [VeC 55]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47020 <https:////gerrit.fd.io/r/c/vpp/+/47020>`_ [VeC 62]: tests: skip parameterized_class base classes in discovery
  | `46789 <https:////gerrit.fd.io/r/c/vpp/+/46789>`_ [veC 63]: test: wait for handoff queues to drain before reading a capture
  | `46995 <https:////gerrit.fd.io/r/c/vpp/+/46995>`_ [VeC 63]: tests: improve return type consistency
  | `46788 <https:////gerrit.fd.io/r/c/vpp/+/46788>`_ [VeC 87]: vlib: add show handoff pending CLI

**Longxiang Lyu** <lolv@microsoft.com>:

  | `45685 <https:////gerrit.fd.io/r/c/vpp/+/45685>`_ [VEc 6]: ipip: add p2ap ipip tunnel

**Matus Fabian** <mfabianlf@pm.me>:

  | `46579 <https:////gerrit.fd.io/r/c/vpp/+/46579>`_ [vEC 2]: misc: patch to test maketest action timeout

**Maxim Evdokimov** <lonsdevil@gmail.com>:

  | `47200 <https:////gerrit.fd.io/r/c/vpp/+/47200>`_ [VeC 49]: dpdk: fix clib file descriptor leak on admin down

**Maxime Peim** <maxime.peim@gmail.com>:

  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [vEC 0]: dpdk: support async flow offload
  | `47701 <https:////gerrit.fd.io/r/c/vpp/+/47701>`_ [vEC 14]: tests: avoid preexec callbacks when pinning iperf

**Micha? Czerwonka** <mczka.mczka@gmail.com>:

  | `46900 <https:////gerrit.fd.io/r/c/vpp/+/46900>`_ [VeC 71]: vpp: vpp/vnet/main.c fix parsing vpp option and improve description of usage

**Mohammad Mahdi Nemati Haravani** <nemati.mahdi255@gmail.com>:

  | `44303 <https:////gerrit.fd.io/r/c/vpp/+/44303>`_ [Vec 37]: build: fix vpp-ext-deps install and clean paths

**Mohammed HAWARI** <momohawari@gmail.com>:

  | `42343 <https:////gerrit.fd.io/r/c/vpp/+/42343>`_ [VeC 112]: vcl: LDP default to regular option

**Mohsin Kazmi** <sykazmi@cisco.com>:

  | `42886 <https:////gerrit.fd.io/r/c/vpp/+/42886>`_ [Vec 116]: ipip: fix support for ipip6o6 from linux tunnel

**Mykyta Demusenko** <mdemusen@cisco.com>:

  | `46625 <https:////gerrit.fd.io/r/c/vpp/+/46625>`_ [VeC 93]: teib: move the TEIB implementation to a plugin
  | `46602 <https:////gerrit.fd.io/r/c/vpp/+/46602>`_ [Vec 93]: teib: narrow the C API and add a vnet-owned service boundary
  | `46724 <https:////gerrit.fd.io/r/c/vpp/+/46724>`_ [Vec 93]: teib: add tests for the TEIB API

**Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>:

  | `45099 <https:////gerrit.fd.io/r/c/vpp/+/45099>`_ [VEc 30]: ip6-nd: add all-dst mode to ND mirror proxy
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VeC 32]: ip6-nd: make Neighbor Advertisement punting configurable

**Ole Troan** <otroan@employees.org>:

  | `46511 <https:////gerrit.fd.io/r/c/vpp/+/46511>`_ [vEC 30]: stats: add directory command to vpp_get_stats
  | `46920 <https:////gerrit.fd.io/r/c/vpp/+/46920>`_ [Vec 36]: ip: stop forwarding the Ethernet trailer
  | `46380 <https:////gerrit.fd.io/r/c/vpp/+/46380>`_ [Vec 133]: vppapigen: fix unaligned access to packed messages

**Omer Dashti** <odashti@teridion.com>:

  | `47402 <https:////gerrit.fd.io/r/c/vpp/+/47402>`_ [VeC 39]: fib: fix stale importer pointer in attached-export walk

**Onong Tayeng** <onong.tayeng@gmail.com>:

  | `46752 <https:////gerrit.fd.io/r/c/vpp/+/46752>`_ [VEc 0]: cnat: update cnat plugin documentation
  | `46726 <https:////gerrit.fd.io/r/c/vpp/+/46726>`_ [VEc 0]: cnat: clear stale default SNAT policy pointer
  | `46753 <https:////gerrit.fd.io/r/c/vpp/+/46753>`_ [VEc 0]: cnat: prevent SNAT policy aliasing across FIBs
  | `46471 <https:////gerrit.fd.io/r/c/vpp/+/46471>`_ [VEc 0]: cnat: improve flow statistics and error coverage

**Pavlo Piatakov** <ppiatako@cisco.com>:

  | `47273 <https:////gerrit.fd.io/r/c/vpp/+/47273>`_ [vEC 1]: ip-neighbor: add neighbour table event counters

**Pierre Pfister** <pierre@meter.com>:

  | `46858 <https:////gerrit.fd.io/r/c/vpp/+/46858>`_ [vEC 21]: vlib: resume a process once per suspension

**Pieter Meyer** <pieteras.meyer@gmail.com>:

  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VeC 31]: urpf: don't crash deleting a table with urpf-accept entries

**Pim van Pelt** <pim@ipng.nl>:

  | `47515 <https:////gerrit.fd.io/r/c/vpp/+/47515>`_ [VeC 34]: af_packet: restore 802.1ad tags with the correct TPID

**Poornima Kandhade** <poornika@cisco.com>:

  | `46424 <https:////gerrit.fd.io/r/c/vpp/+/46424>`_ [vEC 27]: sfdp: add lifecycle records to session stats ring

**Qi Zhang** <zzqqqqwq77@gmail.com>:

  | `46458 <https:////gerrit.fd.io/r/c/vpp/+/46458>`_ [veC 103]: vlib: detect freed buffer‑chain on node dispatch for double‑free debug
  | `46643 <https:////gerrit.fd.io/r/c/vpp/+/46643>`_ [veC 103]: vnet: fix double-free in bcast fragment reassembly

**Ram Subramanian** <ram@meter.com>:

  | `46442 <https:////gerrit.fd.io/r/c/vpp/+/46442>`_ [VeC 76]: vnet: install missing vnet headers

**Robert Shearman** <robertshearman@gmail.com>:

  | `46019 <https:////gerrit.fd.io/r/c/vpp/+/46019>`_ [vEc 0]: misc: fix potential OOB read during flow hash calculations
  | `45957 <https:////gerrit.fd.io/r/c/vpp/+/45957>`_ [VEc 2]: vlib: ASAN-poison unallocated buffers
  | `46051 <https:////gerrit.fd.io/r/c/vpp/+/46051>`_ [VeC 48]: ip: fix punt socket rx when multiple FDs are ready
  | `44551 <https:////gerrit.fd.io/r/c/vpp/+/44551>`_ [VeC 57]: vppapigen: fix inconsistency in paths JSON
  | `46050 <https:////gerrit.fd.io/r/c/vpp/+/46050>`_ [VeC 80]: ip: fix ip mroute bulk insertion CLI for certain inputs

**Ruben Herold** <ruben@puettmann.net>:

  | `47276 <https:////gerrit.fd.io/r/c/vpp/+/47276>`_ [VEc 15]: arp: fix reply for local address with adj-fib

**Ryan Wolfe** <rnwolfe@google.com>:

  | `46492 <https:////gerrit.fd.io/r/c/vpp/+/46492>`_ [VeC 52]: linux-cp: don't copy an unknown link speed to the host tap

**Samuel Benko** <sbenko@cisco.com>:

  | `48871 <https:////gerrit.fd.io/r/c/vpp/+/48871>`_ [vEC 1]: http: fix http/1.0 connection handling
  | `45765 <https:////gerrit.fd.io/r/c/vpp/+/45765>`_ [VeC 169]: tls: propagate verify config for dtls

**Sergiy Bachynskyy** <sbachyns@cisco.com>:

  | `46206 <https:////gerrit.fd.io/r/c/vpp/+/46206>`_ [VeC 155]: ipfix: move to a plugin

**Shuzo Ichiyoshi** <deadcafe.beef@gmail.com>:

  | `46180 <https:////gerrit.fd.io/r/c/vpp/+/46180>`_ [VeC 128]: session: check event collector lookups
  | `46355 <https:////gerrit.fd.io/r/c/vpp/+/46355>`_ [VeC 135]: ip: fix fragmentation with negative buffer offset
  | `46178 <https:////gerrit.fd.io/r/c/vpp/+/46178>`_ [VeC 135]: session: validate app for async connect RPC
  | `46352 <https:////gerrit.fd.io/r/c/vpp/+/46352>`_ [VeC 138]: vppinfra: serialize VM map page size lookup
  | `46341 <https:////gerrit.fd.io/r/c/vpp/+/46341>`_ [VeC 140]: hsa: make TLS client CLI MP-safe
  | `46311 <https:////gerrit.fd.io/r/c/vpp/+/46311>`_ [VeC 142]: tcp: handle retransmitted SYN-ACK in TIME-WAIT

**Stanislav Zaikin** <zstaseg@gmail.com>:

  | `47322 <https:////gerrit.fd.io/r/c/vpp/+/47322>`_ [VeC 32]: vxlan: check available headroom
  | `47321 <https:////gerrit.fd.io/r/c/vpp/+/47321>`_ [VeC 32]: vlib: add helper to check available headroom in vlib_buffer_t
  | `44249 <https:////gerrit.fd.io/r/c/vpp/+/44249>`_ [Vec 42]: fib: dump by src not only contributing routes
  | `47106 <https:////gerrit.fd.io/r/c/vpp/+/47106>`_ [Vec 43]: vnet: rewrite nodes to check available headroom

**Suresh Sundararaman** <suresh.serc@gmail.com>:

  | `47289 <https:////gerrit.fd.io/r/c/vpp/+/47289>`_ [vEC 16]: tests: add temporary core backtrace crash diagnostic
  | `46516 <https:////gerrit.fd.io/r/c/vpp/+/46516>`_ [vEC 16]: misc: surs patch to test CI infra

**Viacheslav Zakharchenko** <vzakharc@cisco.com>:

  | `48128 <https:////gerrit.fd.io/r/c/vpp/+/48128>`_ [VEc 3]: vnet: Keep VPP running when capture runs out of memor
  | `45807 <https:////gerrit.fd.io/r/c/vpp/+/45807>`_ [Vec 149]: bfd: Introduce vppinfra/callback_data based vnet notifier for FIB/ADJ notifications
  | `45810 <https:////gerrit.fd.io/r/c/vpp/+/45810>`_ [Vec 149]: bfd: Extract to plugin

**Vladimir Lavor** <vlavor@cisco.com>:

  | `46268 <https:////gerrit.fd.io/r/c/vpp/+/46268>`_ [VeC 148]: vlib: expose error severity in stats segment

**Vladimir Ratnikov** <vratnikov@netgate.com>:

  | `45650 <https:////gerrit.fd.io/r/c/vpp/+/45650>`_ [VEc 11]: flowprobe: count based sampling support

**Vratko Polak** <vrpolak@cisco.com>:

  | `46703 <https:////gerrit.fd.io/r/c/vpp/+/46703>`_ [VeC 84]: buffers: make natural layout always default

**Wei Wang** <weiwa@cisco.com>:

  | `46085 <https:////gerrit.fd.io/r/c/vpp/+/46085>`_ [Vec 168]: tls: tls session resumption code and host stack tests

**Yang Liu** <numbksco@gmail.com>:

  | `46018 <https:////gerrit.fd.io/r/c/vpp/+/46018>`_ [Vec 161]: vppinfra: add loongarch64 architecture support

**Yuto Suzuki** <offside.items03@icloud.com>:

  | `45503 <https:////gerrit.fd.io/r/c/vpp/+/45503>`_ [VEc 17]: ip6-nd: update secondary RA prefixes for subnets
  | `45504 <https:////gerrit.fd.io/r/c/vpp/+/45504>`_ [VEc 17]: ip6-nd: support RDNSS option in IPv6 RA

**amodenko+sbg-github@cisco.com** <amodenko+sbg-github@cisco.com>:

  | `47919 <https:////gerrit.fd.io/r/c/vpp/+/47919>`_ [VEc 9]: vlib: preserve worker timers during node refork

**lv jl** <junlong.lv@ericsson.com>:

  | `48968 <https:////gerrit.fd.io/r/c/vpp/+/48968>`_ [vEc 0]: Issue regarding residual packets when executing af_packet_interface_admin_up_down

**marek zavodsky** <mazavods@gmail.com>:

  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [vEC 0]: http: add 100 Continue support

**niklesh** <nikleshparshaboina@gmail.com>:

  | `45016 <https:////gerrit.fd.io/r/c/vpp/+/45016>`_ [vEC 0]: cnat: add scope_id to session key
  | `46546 <https:////gerrit.fd.io/r/c/vpp/+/46546>`_ [VeC 110]: vlib: re-base the timing wheel when arming an empty wheel

**steven luong** <sluong@cisco.com>:

  | `45756 <https:////gerrit.fd.io/r/c/vpp/+/45756>`_ [Vec 50]: vcl: fix crash when closing listener with pending accepts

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
authors          138
maintainers      86
committers       2
abandoned        0
================ ===

