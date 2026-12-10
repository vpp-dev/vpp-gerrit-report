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
generated on Thursday 2026-12-10, 15:19:41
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

  | `48920 <https:////gerrit.fd.io/r/c/vpp/+/48920>`_ [VECR 0]: perfmon: log the sources not usable here as info
  | `48214 <https:////gerrit.fd.io/r/c/vpp/+/48214>`_ [VECR 0]: tests: shorten cli api timeout fixtures
  | `48874 <https:////gerrit.fd.io/r/c/vpp/+/48874>`_ [VECR 0]: tests: build only the libmemif test app

Maintainers:
------------
| **Please review these gerrit changes.**

| **NOTE: Gerrit changes may be included under more than one feature based on the modified files regardless of the feature list included on the commit headline.**

abf: **Neale Ranns** <neale.ranns@gmail.com>
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 14]: abf: clear stale flow hash left by reassembly

acl: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `47511 <https:////gerrit.fd.io/r/c/vpp/+/47511>`_ [VECr 14]: acl: bound collision-list rescans on no-op split

af_packet: **N/A
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 0]: af_packet: set ip4 checksum offload flag
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 1]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 29]: af_packet: fix polling queue count on new queues

api: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 22]: api: Modify shared memory handling to support FreeBSD

armada: **Damjan Marion** <dmarion@0xa5.net>
  | `48915 <https:////gerrit.fd.io/r/c/vpp/+/48915>`_ [VECr 0]: armada: limit the size of the rx and tx trace records

build: **Damjan Marion** <dmarion@0xa5.net>
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 6]: api: add build-time python stub generation via vppapigen
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 27]: build: Changes in makefiles to enabe build on FreeBSD

cnat: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48354 <https:////gerrit.fd.io/r/c/vpp/+/48354>`_ [VECr 1]: cnat: eliminate hot-path timestamp rwlock and add scanner budget
  | `48353 <https:////gerrit.fd.io/r/c/vpp/+/48353>`_ [VECr 1]: cnat: fix VRF client lifecycle, ICMPv6 PMTUD and session purge bugs
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 1]: cnat: add VRF-aware v2 translation API and cross-VRF load balancing
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 1]: cnat: add weighted Maglev, graceful backend drain and lockless port retry
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 1]: cnat: add bidirectional VIP/backend L3 counters and metrics config API
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 9]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 9]: cnat: skip session allocation on unmatched ICMP error packets

crypto: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 28]: crypto: retain contexts until asynchronous work completes

dhcp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48835 <https:////gerrit.fd.io/r/c/vpp/+/48835>`_ [VECr 1]: dhcp: reset the client on the main thread after a NAK
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 4]: dhcp: remove option 82 from replies relayed to the client
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 14]: dhcp: bound client option parsing to the packet

dispatch-trace: **Dave Barach** <vpp@barachs.net>
  | `48915 <https:////gerrit.fd.io/r/c/vpp/+/48915>`_ [VECr 0]: armada: limit the size of the rx and tx trace records

docs: **Dave Wallace** <dwallacelf@gmail.com>
  | `48895 <https:////gerrit.fd.io/r/c/vpp/+/48895>`_ [VECr 0]: tests: add option to run only extended tests
  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [VECr 1]: misc: patch to test CI infra
  | `46529 <https:////gerrit.fd.io/r/c/vpp/+/46529>`_ [VECr 1]: docs: Get the VPP Source
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 1]: rdma: add mlx5 dv tso support for raw packet tx
  | `48126 <https:////gerrit.fd.io/r/c/vpp/+/48126>`_ [VECr 2]: docs: document DPDK 26.11 build and validation
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 8]: pppoeclient: add PPPoE client plugin
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 17]: bfd: document the S-BFD reflector
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 17]: bfd: add S-BFD reflector configuration
  | `46032 <https:////gerrit.fd.io/r/c/vpp/+/46032>`_ [VECr 21]: docs: document build-time VPP parameters
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 22]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified

dpdk: **Damjan Marion** <dmarion@0xa5.net>, **Mohammed Hawari** <momohawari@gmail.com>
  | `46939 <https:////gerrit.fd.io/r/c/vpp/+/46939>`_ [VECr 14]: dpdk: don't leak chained mbufs when multi-seg is disabled
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 27]: build: Changes in makefiles to enabe build on FreeBSD
  | `45675 <https:////gerrit.fd.io/r/c/vpp/+/45675>`_ [VECr 29]: dpdk: log MFIB MAC replay tolerance at debug level

ebuild: **Dave Barach** <vpp@barachs.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 27]: build: Changes in makefiles to enabe build on FreeBSD

fib: **Neale Ranns** <neale.ranns@gmail.com>
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 5]: ip: clear stale tx index on local delivery
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 6]: fib: keep drop state of paths when copying
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 8]: ip: parse table ids as unsigned in CLI commands
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 15]: linux-cp: replace a route's paths when a resync re-adds it
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 19]: fib: make popular path-list transition a one-shot
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 21]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 21]: fib: populate the glean on source reactivation

flow: **Damjan Marion** <dmarion@0xa5.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 27]: build: Changes in makefiles to enabe build on FreeBSD

gha: **Dave Wallace** <dwallacelf@gmail.com>
  | `48895 <https:////gerrit.fd.io/r/c/vpp/+/48895>`_ [VECr 0]: tests: add option to run only extended tests
  | `48202 <https:////gerrit.fd.io/r/c/vpp/+/48202>`_ [VECr 2]: gha: install matching vpp external dependencies

hsa: **Florin Coras** <florin.coras@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 27]: build: Changes in makefiles to enabe build on FreeBSD

http: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>
  | `48922 <https:////gerrit.fd.io/r/c/vpp/+/48922>`_ [VECr 0]: quic http: close builtin streams on teardown

interface: **Dave Barach** <vpp@barachs.net>
  | `48915 <https:////gerrit.fd.io/r/c/vpp/+/48915>`_ [VECr 0]: armada: limit the size of the rx and tx trace records
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 15]: ip: move IPv6 specials when binding an enabled interface

ioam: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 20]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

ip6: **Neale Ranns** <neale.ranns@gmail.com>, **Jon Loeliger** <loeliger@gmail.com>
  | `48921 <https:////gerrit.fd.io/r/c/vpp/+/48921>`_ [VECr 0]: ip: reset reassembly refcounts on interface delete
  | `45954 <https:////gerrit.fd.io/r/c/vpp/+/45954>`_ [VECr 1]: ip: fix adjacent packet overwrite with ip6 frags
  | `45955 <https:////gerrit.fd.io/r/c/vpp/+/45955>`_ [VECr 1]: ip: fix adjacent packet overwrite with ip frags
  | `47445 <https:////gerrit.fd.io/r/c/vpp/+/47445>`_ [VECr 3]: ip6: fix show ip6-ll interface selector
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 5]: ip: clear stale tx index on local delivery
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 8]: ip: parse table ids as unsigned in CLI commands
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 20]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47808 <https:////gerrit.fd.io/r/c/vpp/+/47808>`_ [VECr 24]: ip6: keep the custom app error next across ICMP setup

ipsec: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `47809 <https:////gerrit.fd.io/r/c/vpp/+/47809>`_ [VECr 24]: ipsec: drop a malformed IPv6 AH packet in AH decrypt
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 28]: crypto: retain contexts until asynchronous work completes

l2: **Steven Luong** <sluong@cisco.com>
  | `48771 <https:////gerrit.fd.io/r/c/vpp/+/48771>`_ [VECr 2]: l2: fix ager aging out active MACs when the scan crosses a minute

linux-cp: **Neale Ranns** <neale.ranns@gmail.com>, **Matthew Smith** <mgsmith@netgate.com>
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 6]: linux-cp: flush link routes in all IPv4 tables
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 8]: linux-cp: remove the routes of a deleted nexthop object
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 13]: linux-cp: force the netlink socket's receive buffer size
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 15]: linux-cp: open the default netns by name when opening netlink sockets
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 15]: linux-cp: replace a route's paths when a resync re-adds it
  | `47814 <https:////gerrit.fd.io/r/c/vpp/+/47814>`_ [VECr 21]: linux-cp: sync interface state when creating a pair

misc: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `48811 <https:////gerrit.fd.io/r/c/vpp/+/48811>`_ [VECr 0]: perfmon: allow perfmon section in YAML config
  | `48915 <https:////gerrit.fd.io/r/c/vpp/+/48915>`_ [VECr 0]: armada: limit the size of the rx and tx trace records
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 6]: api: add build-time python stub generation via vppapigen
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 8]: pppoeclient: add PPPoE client plugin
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 22]: api: Modify shared memory handling to support FreeBSD
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 22]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 27]: build: Changes in makefiles to enabe build on FreeBSD
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 29]: vapi: Incorrect handling EAGAIN on unix domain socket transport

mpls: **Neale Ranns** <neale.ranns@gmail.com>
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 8]: ip: parse table ids as unsigned in CLI commands

nat: **Ole Troan** <otroan@employees.org>, **Filip Varga** <fivarga@cisco.com>, **Klement Sekera** <ksekera@netgate.com>
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 8]: nat: select dynamic translation by source prefix
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 9]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 10]: nat: add opt-in per-host counters to nat44-ed
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 10]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `47872 <https:////gerrit.fd.io/r/c/vpp/+/47872>`_ [VECr 22]: nat: seed nat64 port allocation at initialization

nsh: **N/A
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 20]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

papi: **Ole Troan** <otroan@employees.org>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 27]: build: Changes in makefiles to enabe build on FreeBSD
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 29]: papi: read stats scalars and gauges when they are accessed
  | `47668 <https:////gerrit.fd.io/r/c/vpp/+/47668>`_ [VECr 29]: papi: derive the stats ring metadata stride

pg: **Dave Barach** <vpp@barachs.net>
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 5]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'

pnat: **Ole Troan** <otroan@employees.org>
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 1]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 1]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation

pppoe: **N/A
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 19]: pppoe: fix local mac of session on sub-interface

quic: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Florin Coras** <florin.coras@gmail.com>
  | `48922 <https:////gerrit.fd.io/r/c/vpp/+/48922>`_ [VECr 0]: quic http: close builtin streams on teardown
  | `46315 <https:////gerrit.fd.io/r/c/vpp/+/46315>`_ [VECr 9]: quic: quic_quicly add uso support

rdma: **Benoît Ganne** <bganne@cisco.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 1]: rdma: add mlx5 dv tso support for raw packet tx

session: **Florin Coras** <florin.coras@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 27]: build: Changes in makefiles to enabe build on FreeBSD

sr: **Ahmed Abdelsalam** <ahabdels@cisco.com>
  | `48739 <https:////gerrit.fd.io/r/c/vpp/+/48739>`_ [VECr 0]: sr: reject deletion of referenced policies

svm: **Dave Barach** <vpp@barachs.net>
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 22]: api: Modify shared memory handling to support FreeBSD

tests: **Klement Sekera** <ksekera@netgate.com>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 0]: af_packet: set ip4 checksum offload flag
  | `48811 <https:////gerrit.fd.io/r/c/vpp/+/48811>`_ [VECr 0]: perfmon: allow perfmon section in YAML config
  | `48873 <https:////gerrit.fd.io/r/c/vpp/+/48873>`_ [VECr 0]: tests: skip dad for veth host ipv6 addresses
  | `48739 <https:////gerrit.fd.io/r/c/vpp/+/48739>`_ [VECr 0]: sr: reject deletion of referenced policies
  | `48895 <https:////gerrit.fd.io/r/c/vpp/+/48895>`_ [VECr 0]: tests: add option to run only extended tests
  | `48870 <https:////gerrit.fd.io/r/c/vpp/+/48870>`_ [VECr 0]: tests: fix OSPF checksum check on Python 3.10
  | `48237 <https:////gerrit.fd.io/r/c/vpp/+/48237>`_ [VECr 0]: tests: probe ipv6 readiness in vm tests
  | `48831 <https:////gerrit.fd.io/r/c/vpp/+/48831>`_ [VECr 1]: tests: use virtual time in bfd auth tests
  | `48211 <https:////gerrit.fd.io/r/c/vpp/+/48211>`_ [VECr 1]: tests: run igmp host query timers on the vpp clock
  | `48835 <https:////gerrit.fd.io/r/c/vpp/+/48835>`_ [VECr 1]: dhcp: reset the client on the main thread after a NAK
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 1]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 1]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 1]: cnat: add VRF-aware v2 translation API and cross-VRF load balancing
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 1]: cnat: add weighted Maglev, graceful backend drain and lockless port retry
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 1]: cnat: add bidirectional VIP/backend L3 counters and metrics config API
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 1]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `48815 <https:////gerrit.fd.io/r/c/vpp/+/48815>`_ [VECr 2]: wireguard: route control packets in peer table
  | `48738 <https:////gerrit.fd.io/r/c/vpp/+/48738>`_ [VECr 2]: tests: restore SRv6 transit coverage
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 4]: dhcp: remove option 82 from replies relayed to the client
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 5]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'
  | `46087 <https:////gerrit.fd.io/r/c/vpp/+/46087>`_ [VECr 5]: cnat: wait for cnat scanner session cleanup
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 6]: fib: keep drop state of paths when copying
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 6]: linux-cp: flush link routes in all IPv4 tables
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 8]: ip: parse table ids as unsigned in CLI commands
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 8]: pppoeclient: add PPPoE client plugin
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 8]: nat: select dynamic translation by source prefix
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 8]: linux-cp: remove the routes of a deleted nexthop object
  | `47816 <https:////gerrit.fd.io/r/c/vpp/+/47816>`_ [VECr 8]: linux-cp: test routes that use nexthop objects
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 9]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 9]: cnat: skip session allocation on unmatched ICMP error packets
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 9]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 10]: nat: add opt-in per-host counters to nat44-ed
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 10]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 13]: linux-cp: force the netlink socket's receive buffer size
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 14]: dhcp: bound client option parsing to the packet
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 14]: abf: clear stale flow hash left by reassembly
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 15]: linux-cp: open the default netns by name when opening netlink sockets
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 15]: ip: move IPv6 specials when binding an enabled interface
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 15]: linux-cp: replace a route's paths when a resync re-adds it
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 17]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 17]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 17]: bfd: reflect S-BFD requests sent over MPLS paths
  | `48029 <https:////gerrit.fd.io/r/c/vpp/+/48029>`_ [VECr 17]: tests: make QEMU interface API timeout configurable
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 19]: fib: make popular path-list transition a one-shot
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 19]: pppoe: fix local mac of session on sub-interface
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 20]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 21]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 21]: fib: populate the glean on source reactivation
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 22]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 28]: crypto: retain contexts until asynchronous work completes
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 29]: papi: read stats scalars and gauges when they are accessed
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 29]: af_packet: fix polling queue count on new queues
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 30]: urpf: don't crash deleting a table with urpf-accept entries

unittest: **Dave Barach** <vpp@barachs.net>, **Florin Coras** <florin.coras@gmail.com>
  | `48232 <https:////gerrit.fd.io/r/c/vpp/+/48232>`_ [VECr 1]: unittest: cut overhead in the bihash thread test
  | `47450 <https:////gerrit.fd.io/r/c/vpp/+/47450>`_ [VECr 5]: rdma: add cloned TX packet probe
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 20]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 28]: crypto: retain contexts until asynchronous work completes

urpf: **Neale Ranns** <neale.ranns@gmail.com>
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 30]: urpf: don't crash deleting a table with urpf-accept entries

vapi: **Ole Troan** <otroan@employees.org>
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 29]: vapi: Incorrect handling EAGAIN on unix domain socket transport

vcl: **Florin Coras** <florin.coras@gmail.com>
  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [VECr 1]: misc: patch to test CI infra

vlib: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48915 <https:////gerrit.fd.io/r/c/vpp/+/48915>`_ [VECr 0]: armada: limit the size of the rx and tx trace records
  | `48914 <https:////gerrit.fd.io/r/c/vpp/+/48914>`_ [VECr 0]: vlib: check the trace size alone against the placeholder
  | `46954 <https:////gerrit.fd.io/r/c/vpp/+/46954>`_ [VECr 3]: vlib: leave a MANA VF down when taking its netvsc device
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 27]: build: Changes in makefiles to enabe build on FreeBSD

vnet: **Damjan Marion** <dmarion@0xa5.net>
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 17]: bfd: document the S-BFD reflector
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 17]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 17]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 17]: bfd: reflect S-BFD requests sent over MPLS paths

vperf: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>, **Dave Wallace** <dwallacelf@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 27]: build: Changes in makefiles to enabe build on FreeBSD

vppapigen: **Ole Troan** <otroan@employees.org>
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 6]: api: add build-time python stub generation via vppapigen

vppinfra: **Dave Barach** <vpp@barachs.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 27]: build: Changes in makefiles to enabe build on FreeBSD

wireguard: **Artem Glazychev** <glazychev@mts.ru>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `48815 <https:////gerrit.fd.io/r/c/vpp/+/48815>`_ [VECr 2]: wireguard: route control packets in peer table
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 28]: crypto: retain contexts until asynchronous work completes

Authors:
--------
**Please rebase and fix verification failures on these gerrit changes.**

**Akeel Ali** <akeelapi@gmail.com>:

  | `45686 <https:////gerrit.fd.io/r/c/vpp/+/45686>`_ [Vec 177]: ip_validate: new plugin to drop packets with invalid addresses

**Akos Orban** <orbanakos2001@gmail.com>:

  | `44995 <https:////gerrit.fd.io/r/c/vpp/+/44995>`_ [Vec 37]: cnat: fix show cnat client showing invalid for client id
  | `45001 <https:////gerrit.fd.io/r/c/vpp/+/45001>`_ [veC 37]: cnat: fix show cnat translation for specific translation id

**Alexander Chernavin** <chernavin@mts.ru>:

  | `46481 <https:////gerrit.fd.io/r/c/vpp/+/46481>`_ [VeC 92]: acl: add callback hooks for list add/del

**Andrey Vasilevsky** <anvanster@gmail.com>:

  | `46487 <https:////gerrit.fd.io/r/c/vpp/+/46487>`_ [VeC 69]: nat: look up address-only static mappings with protocol 0

**Anil Kainikara** <anilkumar911@gmail.com>:

  | `46256 <https:////gerrit.fd.io/r/c/vpp/+/46256>`_ [vec 147]: crypto: openssl - check ctx alloc/init in key-add

**Anton Blazhko** <ablazhko@cisco.com>:

  | `45808 <https:////gerrit.fd.io/r/c/vpp/+/45808>`_ [Vec 64]: devices: Convert PIPE to plugin

**Ariel Liguori** <arielik@gmail.com>:

  | `47480 <https:////gerrit.fd.io/r/c/vpp/+/47480>`_ [VeC 33]: dpdk: fix alignment of rx and tx trace records

**Aritra Basu** <aritrbas@cisco.com>:

  | `44350 <https:////gerrit.fd.io/r/c/vpp/+/44350>`_ [VEc 29]: ip6-nd: fix unicast NA handling in ND proxy
  | `46530 <https:////gerrit.fd.io/r/c/vpp/+/46530>`_ [VeC 112]: gha: skip build/test verify jobs for docs-only changes
  | `45705 <https:////gerrit.fd.io/r/c/vpp/+/45705>`_ [Vec 155]: kube-test: support CalicoVPP repo restructure (backward-compatible)

**Benoît Ganne** <bganne@cisco.com>:

  | `46368 <https:////gerrit.fd.io/r/c/vpp/+/46368>`_ [VeC 134]: vppinfra: make vec_foreach_pointer empty-safe
  | `46117 <https:////gerrit.fd.io/r/c/vpp/+/46117>`_ [VeC 170]: vppapigen: fix vppapigen depfile without imports

**Damjan Marion** <dmarion@0xa5.net>:

  | `48810 <https:////gerrit.fd.io/r/c/vpp/+/48810>`_ [vEC 0]: perfmon: use styled text in show commands
  | `48829 <https:////gerrit.fd.io/r/c/vpp/+/48829>`_ [vEC 0]: pg: refuse streams on workers which do not exist
  | `48929 <https:////gerrit.fd.io/r/c/vpp/+/48929>`_ [vEC 0]: bfd: export sessions to other plugins
  | `48926 <https:////gerrit.fd.io/r/c/vpp/+/48926>`_ [vEC 0]: vppinfra: add a cli type for base 10 numbers with units
  | `48910 <https:////gerrit.fd.io/r/c/vpp/+/48910>`_ [vEc 0]: tcp: add TCP-AO, TCP-MD5 and GTSM
  | `48927 <https:////gerrit.fd.io/r/c/vpp/+/48927>`_ [vEC 0]: vperf: convert cli commands
  | `48886 <https:////gerrit.fd.io/r/c/vpp/+/48886>`_ [vEC 0]: ikev2: rekey the IKE SA from this side
  | `48887 <https:////gerrit.fd.io/r/c/vpp/+/48887>`_ [vEC 0]: ikev2: send the local certificate with signatures
  | `48904 <https:////gerrit.fd.io/r/c/vpp/+/48904>`_ [vEC 0]: vlib: mark functions which return allocated memory
  | `48864 <https:////gerrit.fd.io/r/c/vpp/+/48864>`_ [vEC 0]: vrrp: log with a vlib log class
  | `48868 <https:////gerrit.fd.io/r/c/vpp/+/48868>`_ [vEC 1]: ipip: return no such entry for an unknown 6rd tunnel
  | `48862 <https:////gerrit.fd.io/r/c/vpp/+/48862>`_ [vEC 1]: vxlan: add YAML config
  | `48860 <https:////gerrit.fd.io/r/c/vpp/+/48860>`_ [vEC 1]: vxlan: convert cli commands

**Dennis Lanov** <dennis.lanov@gmail.com>:

  | `46270 <https:////gerrit.fd.io/r/c/vpp/+/46270>`_ [VeC 147]: acl: correct interface command help

**Denys Haryachyy** <garyachy@gmail.com>:

  | `47058 <https:////gerrit.fd.io/r/c/vpp/+/47058>`_ [VeC 54]: acl: stop counting hash hits in a shared per-entry field

**Dmitry Valter** <dvalter@protonmail.com>:

  | `47512 <https:////gerrit.fd.io/r/c/vpp/+/47512>`_ [VeC 32]: ipip: fix test assertions
  | `47513 <https:////gerrit.fd.io/r/c/vpp/+/47513>`_ [VeC 32]: tests: fix mtu test assertions

**G. Paul Ziemba** <pz-vpp-dev@ziemba.us>:

  | `46728 <https:////gerrit.fd.io/r/c/vpp/+/46728>`_ [VeC 43]: ipsec: IPTFS (RFC 9347) unit tests
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VeC 43]: ipsec: IPTFS (RFC 9347)
  | `45510 <https:////gerrit.fd.io/r/c/vpp/+/45510>`_ [veC 95]: crypto: add op tracing capability
  | `45699 <https:////gerrit.fd.io/r/c/vpp/+/45699>`_ [VeC 124]: dpdk: buffer bug fixes

**Gopalakrishnan Subramani** <gsubramani@idirect.net>:

  | `47023 <https:////gerrit.fd.io/r/c/vpp/+/47023>`_ [veC 61]: igmp: set proxy mfib Accept on host and Forward on router

**GregMiller** <greg@gregmiller.co.za>:

  | `46129 <https:////gerrit.fd.io/r/c/vpp/+/46129>`_ [VeC 170]: pppoe: native per-session rx policing in pppoe-decap node
  | `46125 <https:////gerrit.fd.io/r/c/vpp/+/46125>`_ [VeC 170]: pppoe: add combined subscriber session provisioning API

**Hadi Rayan Al-Sandid** <halsandi@cisco.com>:

  | `44803 <https:////gerrit.fd.io/r/c/vpp/+/44803>`_ [Vec 65]: sfdp: add sfdp-session-stats service
  | `46588 <https:////gerrit.fd.io/r/c/vpp/+/46588>`_ [veC 100]: sfdp_services: various sfdp nat improvements
  | `44847 <https:////gerrit.fd.io/r/c/vpp/+/44847>`_ [VeC 162]: sfdp: modify tenant_index type from u16 to u32
  | `45964 <https:////gerrit.fd.io/r/c/vpp/+/45964>`_ [VeC 169]: flow: add parameter to pre-allocate global pool
  | `45481 <https:////gerrit.fd.io/r/c/vpp/+/45481>`_ [veC 169]: flow: add action VNET_FLOW_ACTION_STEER_TO_PORT
  | `45637 <https:////gerrit.fd.io/r/c/vpp/+/45637>`_ [VeC 169]: dpdk: add support for VNET_FLOW_ACTION_AGE action
  | `45633 <https:////gerrit.fd.io/r/c/vpp/+/45633>`_ [veC 169]: dpdk: add support for represented port action
  | `45482 <https:////gerrit.fd.io/r/c/vpp/+/45482>`_ [Vec 170]: sfdp: add verdict-testbench service
  | `46043 <https:////gerrit.fd.io/r/c/vpp/+/46043>`_ [VeC 170]: flow: add APIs to support new flow actions
  | `45636 <https:////gerrit.fd.io/r/c/vpp/+/45636>`_ [VeC 170]: flow: add flow aging support

**Hanataba Azaka** <northern.snow.x@gmail.com>:

  | `46041 <https:////gerrit.fd.io/r/c/vpp/+/46041>`_ [Vec 40]: cnat: make session scanner budget configurable

**Hedi Bouattour** <hedibouattour2010@gmail.com>:

  | `46147 <https:////gerrit.fd.io/r/c/vpp/+/46147>`_ [Vec 166]: npol: support prednat policies
  | `45914 <https:////gerrit.fd.io/r/c/vpp/+/45914>`_ [Vec 171]: cnat: preallocate ts_pools to eliminate reader locks on timestamp get

**Ivan Shvedunov** <ishvedunov@netgate.com>:

  | `48654 <https:////gerrit.fd.io/r/c/vpp/+/48654>`_ [VEc 2]: tests: add a test for tap tx packet tracing

**Janik** <janik.haag@imc.com>:

  | `46122 <https:////gerrit.fd.io/r/c/vpp/+/46122>`_ [Vec 141]: build: fix make install-deps for fedora targets
  | `46123 <https:////gerrit.fd.io/r/c/vpp/+/46123>`_ [VeC 170]: vcl: add regression test for nonblocking connect()
  | `46124 <https:////gerrit.fd.io/r/c/vpp/+/46124>`_ [VeC 170]: vcl: add regression test for ignorable flags

**Jerome Tollet** <jtollet@cisco.com>:

  | `47874 <https:////gerrit.fd.io/r/c/vpp/+/47874>`_ [VEc 0]: spdk: allow explicit nvme pci attach via vfio
  | `48194 <https:////gerrit.fd.io/r/c/vpp/+/48194>`_ [VEc 0]: tests: overlap af_xdp veth settling
  | `46736 <https:////gerrit.fd.io/r/c/vpp/+/46736>`_ [vEC 0]: spdk: consume deferred rx buffers safely
  | `47384 <https:////gerrit.fd.io/r/c/vpp/+/47384>`_ [VeC 33]: spdk: remove obsolete RX prototype state
  | `47270 <https:////gerrit.fd.io/r/c/vpp/+/47270>`_ [VeC 46]: build: refresh optional SPDK upstream snapshot

**Jiajun Liang** <3138947285@qq.com>:

  | `47281 <https:////gerrit.fd.io/r/c/vpp/+/47281>`_ [VeC 44]: dhcp: fix PD client crash without link-local

**Kai Ji** <kai.ji@intel.com>:

  | `48124 <https:////gerrit.fd.io/r/c/vpp/+/48124>`_ [vEC 2]: dpdk: migrate buffer DMA mapping to device APIs
  | `48123 <https:////gerrit.fd.io/r/c/vpp/+/48123>`_ [vEC 2]: dpdk: bump dependency build to DPDK 26.11
  | `48125 <https:////gerrit.fd.io/r/c/vpp/+/48125>`_ [vEC 2]: dpdk: fix cryptodev initialization and QAT linkage
  | `46925 <https:////gerrit.fd.io/r/c/vpp/+/46925>`_ [Vec 43]: crypto: fix engine registration and async dispatch
  | `46926 <https:////gerrit.fd.io/r/c/vpp/+/46926>`_ [VeC 65]: dpdk: fix QAT cryptodev AEAD sessions
  | `46927 <https:////gerrit.fd.io/r/c/vpp/+/46927>`_ [VeC 71]: crypto: fix fixed-tag AEAD validation

**Keith Spinney** <kspinney@cisco.com>:

  | `46526 <https:////gerrit.fd.io/r/c/vpp/+/46526>`_ [VeC 33]: lb: fix NAT66 UDP/IPv6 checksum zero-fold
  | `46525 <https:////gerrit.fd.io/r/c/vpp/+/46525>`_ [Vec 65]: fib: barrier-protect fib_path_list_destroy()

**Klement Sekera** <ksekera@netgate.com>:

  | `47383 <https:////gerrit.fd.io/r/c/vpp/+/47383>`_ [VeC 40]: ip: fix IPv6 SVR total payload length
  | `45470 <https:////gerrit.fd.io/r/c/vpp/+/45470>`_ [VeC 43]: vppinfra: add cast to prevent warning
  | `46963 <https:////gerrit.fd.io/r/c/vpp/+/46963>`_ [VeC 49]: tests: fix fragment_rfc791/fragment_rfc8200 bugs
  | `47177 <https:////gerrit.fd.io/r/c/vpp/+/47177>`_ [VeC 52]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47172 <https:////gerrit.fd.io/r/c/vpp/+/47172>`_ [VeC 53]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47173 <https:////gerrit.fd.io/r/c/vpp/+/47173>`_ [VeC 54]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47020 <https:////gerrit.fd.io/r/c/vpp/+/47020>`_ [VeC 61]: tests: skip parameterized_class base classes in discovery
  | `46789 <https:////gerrit.fd.io/r/c/vpp/+/46789>`_ [veC 61]: test: wait for handoff queues to drain before reading a capture
  | `46995 <https:////gerrit.fd.io/r/c/vpp/+/46995>`_ [VeC 62]: tests: improve return type consistency
  | `46788 <https:////gerrit.fd.io/r/c/vpp/+/46788>`_ [VeC 86]: vlib: add show handoff pending CLI

**Longxiang Lyu** <lolv@microsoft.com>:

  | `45685 <https:////gerrit.fd.io/r/c/vpp/+/45685>`_ [VEc 5]: ipip: add p2ap ipip tunnel

**Matus Fabian** <mfabianlf@pm.me>:

  | `48928 <https:////gerrit.fd.io/r/c/vpp/+/48928>`_ [vEC 0]: quic: handle peer stateless resets
  | `46579 <https:////gerrit.fd.io/r/c/vpp/+/46579>`_ [vEC 1]: misc: patch to test maketest action timeout

**Maxim Evdokimov** <lonsdevil@gmail.com>:

  | `47200 <https:////gerrit.fd.io/r/c/vpp/+/47200>`_ [VeC 48]: dpdk: fix clib file descriptor leak on admin down

**Maxime Peim** <maxime.peim@gmail.com>:

  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [vEC 0]: dpdk: support async flow offload
  | `47701 <https:////gerrit.fd.io/r/c/vpp/+/47701>`_ [vEC 13]: tests: avoid preexec callbacks when pinning iperf

**Micha? Czerwonka** <mczka.mczka@gmail.com>:

  | `46900 <https:////gerrit.fd.io/r/c/vpp/+/46900>`_ [VeC 70]: vpp: vpp/vnet/main.c fix parsing vpp option and improve description of usage

**Mohammad Mahdi Nemati Haravani** <nemati.mahdi255@gmail.com>:

  | `44303 <https:////gerrit.fd.io/r/c/vpp/+/44303>`_ [Vec 36]: build: fix vpp-ext-deps install and clean paths

**Mohammed HAWARI** <momohawari@gmail.com>:

  | `42343 <https:////gerrit.fd.io/r/c/vpp/+/42343>`_ [VeC 111]: vcl: LDP default to regular option

**Mohsin Kazmi** <sykazmi@cisco.com>:

  | `42886 <https:////gerrit.fd.io/r/c/vpp/+/42886>`_ [Vec 115]: ipip: fix support for ipip6o6 from linux tunnel

**Mykyta Demusenko** <mdemusen@cisco.com>:

  | `46625 <https:////gerrit.fd.io/r/c/vpp/+/46625>`_ [VeC 91]: teib: move the TEIB implementation to a plugin
  | `46602 <https:////gerrit.fd.io/r/c/vpp/+/46602>`_ [Vec 91]: teib: narrow the C API and add a vnet-owned service boundary
  | `46724 <https:////gerrit.fd.io/r/c/vpp/+/46724>`_ [Vec 91]: teib: add tests for the TEIB API

**Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>:

  | `45099 <https:////gerrit.fd.io/r/c/vpp/+/45099>`_ [VEc 29]: ip6-nd: add all-dst mode to ND mirror proxy
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VeC 31]: ip6-nd: make Neighbor Advertisement punting configurable

**Ole Troan** <otroan@employees.org>:

  | `46511 <https:////gerrit.fd.io/r/c/vpp/+/46511>`_ [vEC 29]: stats: add directory command to vpp_get_stats
  | `46920 <https:////gerrit.fd.io/r/c/vpp/+/46920>`_ [Vec 35]: ip: stop forwarding the Ethernet trailer
  | `46380 <https:////gerrit.fd.io/r/c/vpp/+/46380>`_ [Vec 132]: vppapigen: fix unaligned access to packed messages

**Omer Dashti** <odashti@teridion.com>:

  | `47402 <https:////gerrit.fd.io/r/c/vpp/+/47402>`_ [VeC 37]: fib: fix stale importer pointer in attached-export walk

**Onong Tayeng** <onong.tayeng@gmail.com>:

  | `46471 <https:////gerrit.fd.io/r/c/vpp/+/46471>`_ [VEc 1]: cnat: improve flow statistics and error coverage
  | `46753 <https:////gerrit.fd.io/r/c/vpp/+/46753>`_ [Vec 37]: cnat: prevent SNAT policy aliasing across FIBs
  | `46726 <https:////gerrit.fd.io/r/c/vpp/+/46726>`_ [Vec 78]: cnat: clear stale default SNAT policy pointer
  | `46752 <https:////gerrit.fd.io/r/c/vpp/+/46752>`_ [Vec 86]: cnat: update cnat plugin documentation

**Pavlo Piatakov** <ppiatako@cisco.com>:

  | `47273 <https:////gerrit.fd.io/r/c/vpp/+/47273>`_ [vEC 0]: ip-neighbor: add neighbour table event counters
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VeC 91]: cnat: do not count unsupported IP protocols as session alloc failure

**Pierre Pfister** <pierre@meter.com>:

  | `46858 <https:////gerrit.fd.io/r/c/vpp/+/46858>`_ [vEC 20]: vlib: resume a process once per suspension

**Pim van Pelt** <pim@ipng.nl>:

  | `47515 <https:////gerrit.fd.io/r/c/vpp/+/47515>`_ [VeC 32]: af_packet: restore 802.1ad tags with the correct TPID

**Poornima Kandhade** <poornika@cisco.com>:

  | `46424 <https:////gerrit.fd.io/r/c/vpp/+/46424>`_ [vEC 26]: sfdp: add lifecycle records to session stats ring

**Qi Zhang** <zzqqqqwq77@gmail.com>:

  | `46458 <https:////gerrit.fd.io/r/c/vpp/+/46458>`_ [veC 102]: vlib: detect freed buffer‑chain on node dispatch for double‑free debug
  | `46643 <https:////gerrit.fd.io/r/c/vpp/+/46643>`_ [veC 102]: vnet: fix double-free in bcast fragment reassembly

**Ram Subramanian** <ram@meter.com>:

  | `46442 <https:////gerrit.fd.io/r/c/vpp/+/46442>`_ [VeC 75]: vnet: install missing vnet headers

**Robert Shearman** <robertshearman@gmail.com>:

  | `45957 <https:////gerrit.fd.io/r/c/vpp/+/45957>`_ [VEc 1]: vlib: ASAN-poison unallocated buffers
  | `46051 <https:////gerrit.fd.io/r/c/vpp/+/46051>`_ [VeC 47]: ip: fix punt socket rx when multiple FDs are ready
  | `44551 <https:////gerrit.fd.io/r/c/vpp/+/44551>`_ [VeC 56]: vppapigen: fix inconsistency in paths JSON
  | `46050 <https:////gerrit.fd.io/r/c/vpp/+/46050>`_ [VeC 79]: ip: fix ip mroute bulk insertion CLI for certain inputs
  | `46019 <https:////gerrit.fd.io/r/c/vpp/+/46019>`_ [vec 136]: misc: fix potential OOB read during flow hash calculations

**Ruben Herold** <ruben@puettmann.net>:

  | `47276 <https:////gerrit.fd.io/r/c/vpp/+/47276>`_ [VEc 14]: arp: fix reply for local address with adj-fib

**Ryan Wolfe** <rnwolfe@google.com>:

  | `46492 <https:////gerrit.fd.io/r/c/vpp/+/46492>`_ [VeC 51]: linux-cp: don't copy an unknown link speed to the host tap

**Samuel Benko** <sbenko@cisco.com>:

  | `48871 <https:////gerrit.fd.io/r/c/vpp/+/48871>`_ [vEC 0]: http: fix http/1.0 connection handling
  | `45765 <https:////gerrit.fd.io/r/c/vpp/+/45765>`_ [VeC 168]: tls: propagate verify config for dtls

**Sergiy Bachynskyy** <sbachyns@cisco.com>:

  | `46206 <https:////gerrit.fd.io/r/c/vpp/+/46206>`_ [VeC 154]: ipfix: move to a plugin

**Shuzo Ichiyoshi** <deadcafe.beef@gmail.com>:

  | `46180 <https:////gerrit.fd.io/r/c/vpp/+/46180>`_ [VeC 127]: session: check event collector lookups
  | `46355 <https:////gerrit.fd.io/r/c/vpp/+/46355>`_ [VeC 134]: ip: fix fragmentation with negative buffer offset
  | `46178 <https:////gerrit.fd.io/r/c/vpp/+/46178>`_ [VeC 134]: session: validate app for async connect RPC
  | `46352 <https:////gerrit.fd.io/r/c/vpp/+/46352>`_ [VeC 136]: vppinfra: serialize VM map page size lookup
  | `46341 <https:////gerrit.fd.io/r/c/vpp/+/46341>`_ [VeC 139]: hsa: make TLS client CLI MP-safe
  | `46311 <https:////gerrit.fd.io/r/c/vpp/+/46311>`_ [VeC 141]: tcp: handle retransmitted SYN-ACK in TIME-WAIT

**Stanislav Zaikin** <zstaseg@gmail.com>:

  | `47322 <https:////gerrit.fd.io/r/c/vpp/+/47322>`_ [VeC 31]: vxlan: check available headroom
  | `47321 <https:////gerrit.fd.io/r/c/vpp/+/47321>`_ [VeC 31]: vlib: add helper to check available headroom in vlib_buffer_t
  | `44249 <https:////gerrit.fd.io/r/c/vpp/+/44249>`_ [Vec 41]: fib: dump by src not only contributing routes
  | `47106 <https:////gerrit.fd.io/r/c/vpp/+/47106>`_ [Vec 42]: vnet: rewrite nodes to check available headroom

**Suresh Sundararaman** <suresh.serc@gmail.com>:

  | `47289 <https:////gerrit.fd.io/r/c/vpp/+/47289>`_ [vEC 15]: tests: add temporary core backtrace crash diagnostic
  | `46516 <https:////gerrit.fd.io/r/c/vpp/+/46516>`_ [vEC 15]: misc: surs patch to test CI infra

**Viacheslav Sysoev** <sys.viacheslav.oev@gmail.com>:

  | `47823 <https:////gerrit.fd.io/r/c/vpp/+/47823>`_ [VEc 2]: vlib: align trace data to cache line

**Viacheslav Zakharchenko** <vzakharc@cisco.com>:

  | `48128 <https:////gerrit.fd.io/r/c/vpp/+/48128>`_ [VEc 1]: vnet: Keep VPP running when capture runs out of memor
  | `45807 <https:////gerrit.fd.io/r/c/vpp/+/45807>`_ [Vec 148]: bfd: Introduce vppinfra/callback_data based vnet notifier for FIB/ADJ notifications
  | `45810 <https:////gerrit.fd.io/r/c/vpp/+/45810>`_ [Vec 148]: bfd: Extract to plugin

**Vladimir Lavor** <vlavor@cisco.com>:

  | `46268 <https:////gerrit.fd.io/r/c/vpp/+/46268>`_ [VeC 147]: vlib: expose error severity in stats segment

**Vladimir Ratnikov** <vratnikov@netgate.com>:

  | `45650 <https:////gerrit.fd.io/r/c/vpp/+/45650>`_ [VEc 10]: flowprobe: count based sampling support

**Vratko Polak** <vrpolak@cisco.com>:

  | `46703 <https:////gerrit.fd.io/r/c/vpp/+/46703>`_ [VeC 83]: buffers: make natural layout always default

**Wei Wang** <weiwa@cisco.com>:

  | `46085 <https:////gerrit.fd.io/r/c/vpp/+/46085>`_ [Vec 167]: tls: tls session resumption code and host stack tests

**Yang Liu** <numbksco@gmail.com>:

  | `46018 <https:////gerrit.fd.io/r/c/vpp/+/46018>`_ [Vec 160]: vppinfra: add loongarch64 architecture support

**Yuto Suzuki** <offside.items03@icloud.com>:

  | `45503 <https:////gerrit.fd.io/r/c/vpp/+/45503>`_ [VEc 16]: ip6-nd: update secondary RA prefixes for subnets
  | `45504 <https:////gerrit.fd.io/r/c/vpp/+/45504>`_ [VEc 16]: ip6-nd: support RDNSS option in IPv6 RA

**amodenko+sbg-github@cisco.com** <amodenko+sbg-github@cisco.com>:

  | `47919 <https:////gerrit.fd.io/r/c/vpp/+/47919>`_ [VEc 8]: vlib: preserve worker timers during node refork

**marek zavodsky** <mazavods@gmail.com>:

  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VEc 1]: http: add 100 Continue support

**niklesh** <nikleshparshaboina@gmail.com>:

  | `45016 <https:////gerrit.fd.io/r/c/vpp/+/45016>`_ [vEC 8]: cnat: add scope_id to session key
  | `46546 <https:////gerrit.fd.io/r/c/vpp/+/46546>`_ [VeC 109]: vlib: re-base the timing wheel when arming an empty wheel

**steven luong** <sluong@cisco.com>:

  | `45756 <https:////gerrit.fd.io/r/c/vpp/+/45756>`_ [Vec 49]: vcl: fix crash when closing listener with pending accepts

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
authors          147
maintainers      87
committers       3
abandoned        0
================ ===

