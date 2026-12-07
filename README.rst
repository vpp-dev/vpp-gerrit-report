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
generated on Monday 2026-12-07, 09:45:30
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

abf: **Neale Ranns** <neale.ranns@gmail.com>
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 11]: abf: clear stale flow hash left by reassembly

acl: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `47511 <https:////gerrit.fd.io/r/c/vpp/+/47511>`_ [VECr 10]: acl: bound collision-list rescans on no-op split

af_packet: **N/A
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 20]: af_packet: set ip4 checksum offload flag
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 22]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 26]: af_packet: fix polling queue count on new queues
  | `47515 <https:////gerrit.fd.io/r/c/vpp/+/47515>`_ [VECr 29]: af_packet: restore 802.1ad tags with the correct TPID

api: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 18]: api: Modify shared memory handling to support FreeBSD

bier: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

bonding: **Steven Luong** <sluong@cisco.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

buffers: **Damjan Marion** <dmarion@0xa5.net>, **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47321 <https:////gerrit.fd.io/r/c/vpp/+/47321>`_ [VECr 27]: vlib: add helper to check available headroom in vlib_buffer_t

build: **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 3]: api: add build-time python stub generation via vppapigen
  | `48202 <https:////gerrit.fd.io/r/c/vpp/+/48202>`_ [VECr 10]: build: fetch matching ext deps in fdio ci
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 18]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 24]: build: Changes in makefiles to enabe build on FreeBSD

classify: **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

cnat: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 6]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 6]: cnat: skip session allocation on unmatched ICMP error packets
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 7]: cnat: add bidirectional VIP/backend L3 counters and metrics config API
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 7]: cnat: add weighted Maglev, graceful backend drain and lockless port retry
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 7]: cnat: add VRF-aware v2 translation API and cross-VRF load balancing
  | `48354 <https:////gerrit.fd.io/r/c/vpp/+/48354>`_ [VECr 7]: cnat: eliminate hot-path timestamp rwlock and add scanner budget
  | `48353 <https:////gerrit.fd.io/r/c/vpp/+/48353>`_ [VECr 7]: cnat: fix VRF client lifecycle, ICMPv6 PMTUD and session purge bugs
  | `48330 <https:////gerrit.fd.io/r/c/vpp/+/48330>`_ [VECr 8]: cnat: delete only a fib's own snat policy
  | `48329 <https:////gerrit.fd.io/r/c/vpp/+/48329>`_ [VECr 8]: cnat: clear default snat policy on delete

crypto: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 25]: crypto: retain contexts until asynchronous work completes

dev: **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

dhcp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 1]: dhcp: remove option 82 from replies relayed to the client
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 10]: dhcp: bound client option parsing to the packet

docs: **Dave Wallace** <dwallacelf@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `48126 <https:////gerrit.fd.io/r/c/vpp/+/48126>`_ [VECr 3]: docs: document DPDK 26.11 build and validation
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 4]: pppoeclient: add PPPoE client plugin
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 14]: bfd: document the S-BFD reflector
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 14]: bfd: add S-BFD reflector configuration
  | `46032 <https:////gerrit.fd.io/r/c/vpp/+/46032>`_ [VECr 18]: docs: document build-time VPP parameters
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 18]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 18]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 18]: rdma: add mlx5 dv tso support for raw packet tx

dpdk: **Damjan Marion** <dmarion@0xa5.net>, **Mohammed Hawari** <momohawari@gmail.com>
  | `46939 <https:////gerrit.fd.io/r/c/vpp/+/46939>`_ [VECr 11]: dpdk: don't leak chained mbufs when multi-seg is disabled
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 24]: build: Changes in makefiles to enabe build on FreeBSD
  | `45675 <https:////gerrit.fd.io/r/c/vpp/+/45675>`_ [VECr 26]: dpdk: log MFIB MAC replay tolerance at debug level
  | `47480 <https:////gerrit.fd.io/r/c/vpp/+/47480>`_ [VECr 30]: dpdk: fix alignment of rx and tx trace records

ebuild: **Dave Barach** <vpp@barachs.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 24]: build: Changes in makefiles to enabe build on FreeBSD

ethernet: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47211 <https:////gerrit.fd.io/r/c/vpp/+/47211>`_ [VECr 10]: ethernet: compare unaligned MAC addresses

fib: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 2]: ip: clear stale tx index on local delivery
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 3]: fib: keep drop state of paths when copying
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 4]: ip: parse table ids as unsigned in CLI commands
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 12]: linux-cp: replace a route's paths when a resync re-adds it
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 15]: fib: make popular path-list transition a one-shot
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 18]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 18]: fib: populate the glean on source reactivation

flow: **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 24]: build: Changes in makefiles to enabe build on FreeBSD

gha: **Dave Wallace** <dwallacelf@gmail.com>
  | `48704 <https:////gerrit.fd.io/r/c/vpp/+/48704>`_ [VECr 0]: gha: rebalance make-test coverage on master
  | `48667 <https:////gerrit.fd.io/r/c/vpp/+/48667>`_ [VECr 0]: gha: parallelize maketest archive uploads
  | `48668 <https:////gerrit.fd.io/r/c/vpp/+/48668>`_ [VECr 1]: gha: pin maketest with parallel archive uploads

hash: **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

hs-test: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 18]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation

hsa: **Florin Coras** <florin.coras@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 24]: build: Changes in makefiles to enabe build on FreeBSD

interface: **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 12]: ip: move IPv6 specials when binding an enabled interface

ioam: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 17]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

ip-neighbor: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

ip6: **Neale Ranns** <neale.ranns@gmail.com>, **Jon Loeliger** <loeliger@gmail.com>
  | `47445 <https:////gerrit.fd.io/r/c/vpp/+/47445>`_ [VECr 0]: ip6: fix show ip6-ll interface selector
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 2]: ip: clear stale tx index on local delivery
  | `45955 <https:////gerrit.fd.io/r/c/vpp/+/45955>`_ [VECr 3]: ip: fix adjacent packet overwrite with ip frags
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 4]: ip: parse table ids as unsigned in CLI commands
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 17]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47808 <https:////gerrit.fd.io/r/c/vpp/+/47808>`_ [VECr 21]: ip6: keep the custom app error next across ICMP setup

ip6-nd: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 28]: ip6-nd: make Neighbor Advertisement punting configurable

ipsec: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47809 <https:////gerrit.fd.io/r/c/vpp/+/47809>`_ [VECr 21]: ipsec: drop a malformed IPv6 AH packet in AH decrypt
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 25]: crypto: retain contexts until asynchronous work completes

l2: **Steven Luong** <sluong@cisco.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

lb: **Pierre Pfister** <pierre@meter.com>
  | `46526 <https:////gerrit.fd.io/r/c/vpp/+/46526>`_ [VECr 30]: lb: fix NAT66 UDP/IPv6 checksum zero-fold

linux-cp: **Neale Ranns** <neale.ranns@gmail.com>, **Matthew Smith** <mgsmith@netgate.com>
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 3]: linux-cp: flush link routes in all IPv4 tables
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 5]: linux-cp: remove the routes of a deleted nexthop object
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 10]: linux-cp: force the netlink socket's receive buffer size
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 12]: linux-cp: open the default netns by name when opening netlink sockets
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 12]: linux-cp: replace a route's paths when a resync re-adds it
  | `47814 <https:////gerrit.fd.io/r/c/vpp/+/47814>`_ [VECr 18]: linux-cp: sync interface state when creating a pair

misc: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 3]: api: add build-time python stub generation via vppapigen
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 4]: pppoeclient: add PPPoE client plugin
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 18]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 18]: api: Modify shared memory handling to support FreeBSD
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 18]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 24]: build: Changes in makefiles to enabe build on FreeBSD
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 26]: vapi: Incorrect handling EAGAIN on unix domain socket transport

mpls: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 4]: ip: parse table ids as unsigned in CLI commands

mss_clamp: **Miklos Tirpak** <miklos.tirpak@gmail.com>
  | `47476 <https:////gerrit.fd.io/r/c/vpp/+/47476>`_ [VECr 5]: mss_clamp: reset interface state on interface delete

nat: **Ole Troan** <otroan@employees.org>, **Filip Varga** <fivarga@cisco.com>, **Klement Sekera** <ksekera@netgate.com>
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 5]: nat: select dynamic translation by source prefix
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 6]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 7]: nat: add opt-in per-host counters to nat44-ed
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 7]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `47872 <https:////gerrit.fd.io/r/c/vpp/+/47872>`_ [VECr 19]: nat: seed nat64 port allocation at initialization

nsh: **N/A
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 17]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

octeon: **Monendra Singh Kushwaha** <kmonendra@marvell.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

papi: **Ole Troan** <otroan@employees.org>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `48235 <https:////gerrit.fd.io/r/c/vpp/+/48235>`_ [VECr 10]: papi: reuse the socket context header
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 24]: build: Changes in makefiles to enabe build on FreeBSD
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 25]: papi: read stats scalars and gauges when they are accessed
  | `47668 <https:////gerrit.fd.io/r/c/vpp/+/47668>`_ [VECr 25]: papi: derive the stats ring metadata stride

pg: **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 1]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'

pnat: **Ole Troan** <otroan@employees.org>
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 6]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 6]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation

pppoe: **N/A
  | `47991 <https:////gerrit.fd.io/r/c/vpp/+/47991>`_ [VECr 0]: pppoe: fix message id of session details
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 16]: pppoe: fix local mac of session on sub-interface

qos: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

quic: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Florin Coras** <florin.coras@gmail.com>
  | `48494 <https:////gerrit.fd.io/r/c/vpp/+/48494>`_ [VECr 2]: quic: add send side STOP_SENDING notification
  | `46315 <https:////gerrit.fd.io/r/c/vpp/+/46315>`_ [VECr 5]: quic: quic_quicly add uso support

rdma: **Benoît Ganne** <bganne@cisco.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 18]: rdma: add mlx5 dv tso support for raw packet tx

session: **Florin Coras** <florin.coras@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `48493 <https:////gerrit.fd.io/r/c/vpp/+/48493>`_ [VECr 2]: session: add transport TX stopped notification
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 24]: build: Changes in makefiles to enabe build on FreeBSD

sfdp: **Mohammed Hawari** <momohawari@gmail.com>, **Hadi Rayan Al-Sandid** <halsandi@cisco.com>, **Guillaume Solignac** <gsoligna@cisco.com>, **Ole Troan** <otroan@employees.org>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

spdk: **Jerome Tollet** <jtollet@cisco.com>
  | `47874 <https:////gerrit.fd.io/r/c/vpp/+/47874>`_ [VECr 2]: spdk: allow explicit nvme pci attach via vfio
  | `47384 <https:////gerrit.fd.io/r/c/vpp/+/47384>`_ [VECr 29]: spdk: remove obsolete RX prototype state
  | `46736 <https:////gerrit.fd.io/r/c/vpp/+/46736>`_ [VECr 29]: spdk: consume fifo-backed deferred rx batches

svm: **Dave Barach** <vpp@barachs.net>
  | `48663 <https:////gerrit.fd.io/r/c/vpp/+/48663>`_ [VECr 0]: svm: order dequeues before notification checks
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 18]: api: Modify shared memory handling to support FreeBSD

syslog: **Matus Fabian** <mfabianlf@pm.me>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

tcp: **Florin Coras** <florin.coras@gmail.com>
  | `48660 <https:////gerrit.fd.io/r/c/vpp/+/48660>`_ [VECr 0]: tcp: keep the prr allowance as a cwnd between deliveries
  | `48743 <https:////gerrit.fd.io/r/c/vpp/+/48743>`_ [VECr 0]: tcp: recheck send space after acks that ack no data
  | `48706 <https:////gerrit.fd.io/r/c/vpp/+/48706>`_ [VECr 0]: tcp: drop prr_start
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

teib: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

tests: **Klement Sekera** <ksekera@netgate.com>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `48744 <https:////gerrit.fd.io/r/c/vpp/+/48744>`_ [VECr 0]: tests: use default DMA reservation for YAML startup tests
  | `46579 <https:////gerrit.fd.io/r/c/vpp/+/46579>`_ [VECr 0]: misc: patch to test maketest action timeout
  | `48738 <https:////gerrit.fd.io/r/c/vpp/+/48738>`_ [VECr 0]: tests: restore SRv6 transit coverage
  | `47991 <https:////gerrit.fd.io/r/c/vpp/+/47991>`_ [VECr 0]: pppoe: fix message id of session details
  | `48721 <https:////gerrit.fd.io/r/c/vpp/+/48721>`_ [VECr 0]: tests: extend BFD echo packet capture waits
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 1]: dhcp: remove option 82 from replies relayed to the client
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 1]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'
  | `46087 <https:////gerrit.fd.io/r/c/vpp/+/46087>`_ [VECr 1]: cnat: wait for cnat scanner session cleanup
  | `48188 <https:////gerrit.fd.io/r/c/vpp/+/48188>`_ [VECr 2]: tests: wait for the iperf server socket
  | `48194 <https:////gerrit.fd.io/r/c/vpp/+/48194>`_ [VECr 2]: tests: overlap af_xdp veth settling
  | `48236 <https:////gerrit.fd.io/r/c/vpp/+/48236>`_ [VECr 2]: nsim: check scheduled and actual release times
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 3]: fib: keep drop state of paths when copying
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 3]: linux-cp: flush link routes in all IPv4 tables
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 4]: ip: parse table ids as unsigned in CLI commands
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 4]: pppoeclient: add PPPoE client plugin
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 5]: nat: select dynamic translation by source prefix
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 5]: linux-cp: remove the routes of a deleted nexthop object
  | `47816 <https:////gerrit.fd.io/r/c/vpp/+/47816>`_ [VECr 5]: linux-cp: test routes that use nexthop objects
  | `47476 <https:////gerrit.fd.io/r/c/vpp/+/47476>`_ [VECr 5]: mss_clamp: reset interface state on interface delete
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 6]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 6]: cnat: skip session allocation on unmatched ICMP error packets
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 6]: pnat: add opt-in per-binding metrics
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 6]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 6]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 7]: nat: add opt-in per-host counters to nat44-ed
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 7]: cnat: add bidirectional VIP/backend L3 counters and metrics config API
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 7]: cnat: add weighted Maglev, graceful backend drain and lockless port retry
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 7]: cnat: add VRF-aware v2 translation API and cross-VRF load balancing
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 7]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `48330 <https:////gerrit.fd.io/r/c/vpp/+/48330>`_ [VECr 8]: cnat: delete only a fib's own snat policy
  | `48329 <https:////gerrit.fd.io/r/c/vpp/+/48329>`_ [VECr 8]: cnat: clear default snat policy on delete
  | `48293 <https:////gerrit.fd.io/r/c/vpp/+/48293>`_ [VECr 9]: tests: wait for the dead API client to be reaped
  | `48271 <https:////gerrit.fd.io/r/c/vpp/+/48271>`_ [VECr 10]: tests: reuse input pcaps in punt tests
  | `48270 <https:////gerrit.fd.io/r/c/vpp/+/48270>`_ [VECr 10]: tests: reuse input pcaps in mgre tests
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 10]: linux-cp: force the netlink socket's receive buffer size
  | `48238 <https:////gerrit.fd.io/r/c/vpp/+/48238>`_ [VECr 10]: tests: remove the fixed delay before each test
  | `48214 <https:////gerrit.fd.io/r/c/vpp/+/48214>`_ [VECr 10]: tests: shorten cli api timeout fixtures
  | `48211 <https:////gerrit.fd.io/r/c/vpp/+/48211>`_ [VECr 10]: tests: run igmp host query timers on the vpp clock
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 10]: dhcp: bound client option parsing to the packet
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 11]: abf: clear stale flow hash left by reassembly
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 12]: linux-cp: open the default netns by name when opening netlink sockets
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 12]: ip: move IPv6 specials when binding an enabled interface
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 12]: linux-cp: replace a route's paths when a resync re-adds it
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 14]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 14]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 14]: bfd: reflect S-BFD requests sent over MPLS paths
  | `48029 <https:////gerrit.fd.io/r/c/vpp/+/48029>`_ [VECr 14]: tests: make QEMU interface API timeout configurable
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 15]: fib: make popular path-list transition a one-shot
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 16]: pppoe: fix local mac of session on sub-interface
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 17]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 18]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 18]: fib: populate the glean on source reactivation
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 18]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 18]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 20]: af_packet: set ip4 checksum offload flag
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 22]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 25]: crypto: retain contexts until asynchronous work completes
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 25]: papi: read stats scalars and gauges when they are accessed
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 26]: af_packet: fix polling queue count on new queues
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 27]: urpf: don't crash deleting a table with urpf-accept entries
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 28]: ip6-nd: make Neighbor Advertisement punting configurable
  | `47512 <https:////gerrit.fd.io/r/c/vpp/+/47512>`_ [VECr 29]: ipip: fix test assertions
  | `47513 <https:////gerrit.fd.io/r/c/vpp/+/47513>`_ [VECr 29]: tests: fix mtu test assertions

tunnel: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

udp: **Florin Coras** <florin.coras@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

unittest: **Dave Barach** <vpp@barachs.net>, **Florin Coras** <florin.coras@gmail.com>
  | `48660 <https:////gerrit.fd.io/r/c/vpp/+/48660>`_ [VECr 0]: tcp: keep the prr allowance as a cwnd between deliveries
  | `48743 <https:////gerrit.fd.io/r/c/vpp/+/48743>`_ [VECr 0]: tcp: recheck send space after acks that ack no data
  | `47450 <https:////gerrit.fd.io/r/c/vpp/+/47450>`_ [VECr 2]: rdma: add cloned TX packet probe
  | `48232 <https:////gerrit.fd.io/r/c/vpp/+/48232>`_ [VECr 10]: unittest: cut overhead in the bihash thread test
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 17]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 25]: crypto: retain contexts until asynchronous work completes

urpf: **Neale Ranns** <neale.ranns@gmail.com>
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 27]: urpf: don't crash deleting a table with urpf-accept entries

vapi: **Ole Troan** <otroan@employees.org>
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 26]: vapi: Incorrect handling EAGAIN on unix domain socket transport

vat: **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

vcl: **Florin Coras** <florin.coras@gmail.com>
  | `48735 <https:////gerrit.fd.io/r/c/vpp/+/48735>`_ [VECr 0]: vcl: lock vls poll calls before locks are needed
  | `48736 <https:////gerrit.fd.io/r/c/vpp/+/48736>`_ [VECr 0]: vcl: lock the mq for vls calls that wait for vpp
  | `48737 <https:////gerrit.fd.io/r/c/vpp/+/48737>`_ [VECr 0]: vcl: use initial-exec tls and direct calls in vppcom

virtio: **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin

vlib: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `48645 <https:////gerrit.fd.io/r/c/vpp/+/48645>`_ [VECr 1]: vlib: daemonize before loading plugins
  | `47823 <https:////gerrit.fd.io/r/c/vpp/+/47823>`_ [VECr 2]: vlib: align trace data to cache line
  | `47205 <https:////gerrit.fd.io/r/c/vpp/+/47205>`_ [VECr 10]: vlib: avoid null pointer arithmetic in main walk
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 24]: build: Changes in makefiles to enabe build on FreeBSD

vnet: **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 14]: bfd: document the S-BFD reflector
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 14]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 14]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 14]: bfd: reflect S-BFD requests sent over MPLS paths

vperf: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>, **Dave Wallace** <dwallacelf@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 24]: build: Changes in makefiles to enabe build on FreeBSD

vppapigen: **Ole Troan** <otroan@employees.org>
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 3]: api: add build-time python stub generation via vppapigen

vppinfra: **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 0]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 24]: build: Changes in makefiles to enabe build on FreeBSD

vxlan: **Steven Luong** <sluong@cisco.com>
  | `47322 <https:////gerrit.fd.io/r/c/vpp/+/47322>`_ [VECr 27]: vxlan: check available headroom

wireguard: **Artem Glazychev** <glazychev@mts.ru>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 25]: crypto: retain contexts until asynchronous work completes

Authors:
--------
**Please rebase and fix verification failures on these gerrit changes.**

**Akeel Ali** <akeelapi@gmail.com>:

  | `45686 <https:////gerrit.fd.io/r/c/vpp/+/45686>`_ [Vec 174]: ip_validate: new plugin to drop packets with invalid addresses

**Akos Orban** <orbanakos2001@gmail.com>:

  | `44995 <https:////gerrit.fd.io/r/c/vpp/+/44995>`_ [Vec 33]: cnat: fix show cnat client showing invalid for client id
  | `45001 <https:////gerrit.fd.io/r/c/vpp/+/45001>`_ [veC 34]: cnat: fix show cnat translation for specific translation id

**Alexander Chernavin** <chernavin@mts.ru>:

  | `46481 <https:////gerrit.fd.io/r/c/vpp/+/46481>`_ [VeC 89]: acl: add callback hooks for list add/del

**Andrey Vasilevsky** <anvanster@gmail.com>:

  | `46487 <https:////gerrit.fd.io/r/c/vpp/+/46487>`_ [VeC 66]: nat: look up address-only static mappings with protocol 0

**Anil Kainikara** <anilkumar911@gmail.com>:

  | `46256 <https:////gerrit.fd.io/r/c/vpp/+/46256>`_ [vec 143]: crypto: openssl - check ctx alloc/init in key-add

**Anton Blazhko** <ablazhko@cisco.com>:

  | `45808 <https:////gerrit.fd.io/r/c/vpp/+/45808>`_ [Vec 60]: devices: Convert PIPE to plugin

**Aritra Basu** <aritrbas@cisco.com>:

  | `44350 <https:////gerrit.fd.io/r/c/vpp/+/44350>`_ [VEc 26]: ip6-nd: fix unicast NA handling in ND proxy
  | `46530 <https:////gerrit.fd.io/r/c/vpp/+/46530>`_ [VeC 109]: gha: skip build/test verify jobs for docs-only changes
  | `45705 <https:////gerrit.fd.io/r/c/vpp/+/45705>`_ [Vec 152]: kube-test: support CalicoVPP repo restructure (backward-compatible)

**Benoît Ganne** <bganne@cisco.com>:

  | `46368 <https:////gerrit.fd.io/r/c/vpp/+/46368>`_ [VeC 131]: vppinfra: make vec_foreach_pointer empty-safe
  | `46117 <https:////gerrit.fd.io/r/c/vpp/+/46117>`_ [VeC 167]: vppapigen: fix vppapigen depfile without imports

**Damjan Marion** <dmarion@0xa5.net>:

  | `48733 <https:////gerrit.fd.io/r/c/vpp/+/48733>`_ [vEC 0]: crypto-sw-scheduler: allow its section in YAML config
  | `48732 <https:////gerrit.fd.io/r/c/vpp/+/48732>`_ [vEC 0]: crypto: allow crypto engines and handlers in YAML config
  | `48724 <https:////gerrit.fd.io/r/c/vpp/+/48724>`_ [vEC 0]: interface: add interfaces section to YAML config

**Dave Wallace** <dwallacelf@gmail.com>:

  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [vEC 1]: misc: patch to test CI infra

**Dennis Lanov** <dennis.lanov@gmail.com>:

  | `46270 <https:////gerrit.fd.io/r/c/vpp/+/46270>`_ [VeC 144]: acl: correct interface command help

**Denys Haryachyy** <garyachy@gmail.com>:

  | `47894 <https:////gerrit.fd.io/r/c/vpp/+/47894>`_ [vEC 0]: sfdp: per-tenant pre-filter for new sessions
  | `47058 <https:////gerrit.fd.io/r/c/vpp/+/47058>`_ [VeC 51]: acl: stop counting hash hits in a shared per-entry field

**G. Paul Ziemba** <pz-vpp-dev@ziemba.us>:

  | `46728 <https:////gerrit.fd.io/r/c/vpp/+/46728>`_ [VeC 39]: ipsec: IPTFS (RFC 9347) unit tests
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VeC 40]: ipsec: IPTFS (RFC 9347)
  | `45510 <https:////gerrit.fd.io/r/c/vpp/+/45510>`_ [veC 92]: crypto: add op tracing capability
  | `45699 <https:////gerrit.fd.io/r/c/vpp/+/45699>`_ [VeC 121]: dpdk: buffer bug fixes

**Gopalakrishnan Subramani** <gsubramani@idirect.net>:

  | `47023 <https:////gerrit.fd.io/r/c/vpp/+/47023>`_ [veC 58]: igmp: set proxy mfib Accept on host and Forward on router

**GregMiller** <greg@gregmiller.co.za>:

  | `46129 <https:////gerrit.fd.io/r/c/vpp/+/46129>`_ [VeC 166]: pppoe: native per-session rx policing in pppoe-decap node
  | `46125 <https:////gerrit.fd.io/r/c/vpp/+/46125>`_ [VeC 166]: pppoe: add combined subscriber session provisioning API

**Hadi Rayan Al-Sandid** <halsandi@cisco.com>:

  | `44803 <https:////gerrit.fd.io/r/c/vpp/+/44803>`_ [Vec 62]: sfdp: add sfdp-session-stats service
  | `46588 <https:////gerrit.fd.io/r/c/vpp/+/46588>`_ [veC 97]: sfdp_services: various sfdp nat improvements
  | `44847 <https:////gerrit.fd.io/r/c/vpp/+/44847>`_ [VeC 158]: sfdp: modify tenant_index type from u16 to u32
  | `45964 <https:////gerrit.fd.io/r/c/vpp/+/45964>`_ [VeC 165]: flow: add parameter to pre-allocate global pool
  | `45481 <https:////gerrit.fd.io/r/c/vpp/+/45481>`_ [veC 165]: flow: add action VNET_FLOW_ACTION_STEER_TO_PORT
  | `45637 <https:////gerrit.fd.io/r/c/vpp/+/45637>`_ [VeC 165]: dpdk: add support for VNET_FLOW_ACTION_AGE action
  | `45633 <https:////gerrit.fd.io/r/c/vpp/+/45633>`_ [veC 166]: dpdk: add support for represented port action
  | `45482 <https:////gerrit.fd.io/r/c/vpp/+/45482>`_ [Vec 166]: sfdp: add verdict-testbench service
  | `46043 <https:////gerrit.fd.io/r/c/vpp/+/46043>`_ [VeC 166]: flow: add APIs to support new flow actions
  | `45636 <https:////gerrit.fd.io/r/c/vpp/+/45636>`_ [VeC 166]: flow: add flow aging support
  | `45635 <https:////gerrit.fd.io/r/c/vpp/+/45635>`_ [VeC 178]: dpdk: add support for VNET_FLOW_ACTION_COUNT
  | `45634 <https:////gerrit.fd.io/r/c/vpp/+/45634>`_ [VeC 178]: flow: implement VNET_FLOW_ACTION_COUNT operation

**Hanataba Azaka** <northern.snow.x@gmail.com>:

  | `46041 <https:////gerrit.fd.io/r/c/vpp/+/46041>`_ [Vec 37]: cnat: make session scanner budget configurable

**Hedi Bouattour** <hedibouattour2010@gmail.com>:

  | `46147 <https:////gerrit.fd.io/r/c/vpp/+/46147>`_ [Vec 163]: npol: support prednat policies
  | `45914 <https:////gerrit.fd.io/r/c/vpp/+/45914>`_ [Vec 167]: cnat: preallocate ts_pools to eliminate reader locks on timestamp get

**Ivan Shvedunov** <ishvedunov@netgate.com>:

  | `48654 <https:////gerrit.fd.io/r/c/vpp/+/48654>`_ [VEc 1]: tap: test tx packet tracing

**Janik** <janik.haag@imc.com>:

  | `46122 <https:////gerrit.fd.io/r/c/vpp/+/46122>`_ [Vec 138]: build: fix make install-deps for fedora targets
  | `46123 <https:////gerrit.fd.io/r/c/vpp/+/46123>`_ [VeC 167]: vcl: add regression test for nonblocking connect()
  | `46124 <https:////gerrit.fd.io/r/c/vpp/+/46124>`_ [VeC 167]: vcl: add regression test for ignorable flags
  | `46121 <https:////gerrit.fd.io/r/c/vpp/+/46121>`_ [VeC 167]: sasc: fix gcc uninitialized warning

**Jerome Tollet** <jtollet@cisco.com>:

  | `48291 <https:////gerrit.fd.io/r/c/vpp/+/48291>`_ [VEc 0]: hs-test: overlap http request-line split tests
  | `48237 <https:////gerrit.fd.io/r/c/vpp/+/48237>`_ [vEC 2]: tests: probe ipv6 readiness in vm tests
  | `47270 <https:////gerrit.fd.io/r/c/vpp/+/47270>`_ [VeC 42]: build: refresh optional SPDK upstream snapshot

**Jiajun Liang** <3138947285@qq.com>:

  | `47281 <https:////gerrit.fd.io/r/c/vpp/+/47281>`_ [VeC 41]: dhcp: fix PD client crash without link-local

**Jianquan Ye** <jianquanye@microsoft.com>:

  | `45864 <https:////gerrit.fd.io/r/c/vpp/+/45864>`_ [Vec 179]: ip bonding hash: inner-aware flow hash (opt-in)

**Kai Ji** <kai.ji@intel.com>:

  | `48125 <https:////gerrit.fd.io/r/c/vpp/+/48125>`_ [vEC 2]: dpdk: fix cryptodev initialization and QAT linkage
  | `48127 <https:////gerrit.fd.io/r/c/vpp/+/48127>`_ [vEC 3]: dpdk: fix physmem CLI and hugepage helper export
  | `48123 <https:////gerrit.fd.io/r/c/vpp/+/48123>`_ [vEC 3]: dpdk: bump dependency build to DPDK 26.11
  | `48124 <https:////gerrit.fd.io/r/c/vpp/+/48124>`_ [vEC 3]: dpdk: migrate buffer DMA mapping to device APIs
  | `46925 <https:////gerrit.fd.io/r/c/vpp/+/46925>`_ [Vec 39]: crypto: fix engine registration and async dispatch
  | `46926 <https:////gerrit.fd.io/r/c/vpp/+/46926>`_ [VeC 62]: dpdk: fix QAT cryptodev AEAD sessions
  | `46927 <https:////gerrit.fd.io/r/c/vpp/+/46927>`_ [VeC 68]: crypto: fix fixed-tag AEAD validation

**Keith Spinney** <kspinney@cisco.com>:

  | `46525 <https:////gerrit.fd.io/r/c/vpp/+/46525>`_ [Vec 62]: fib: barrier-protect fib_path_list_destroy()

**Klement Sekera** <ksekera@netgate.com>:

  | `47383 <https:////gerrit.fd.io/r/c/vpp/+/47383>`_ [VeC 37]: ip: fix IPv6 SVR total payload length
  | `45470 <https:////gerrit.fd.io/r/c/vpp/+/45470>`_ [VeC 40]: vppinfra: add cast to prevent warning
  | `46963 <https:////gerrit.fd.io/r/c/vpp/+/46963>`_ [VeC 46]: tests: fix fragment_rfc791/fragment_rfc8200 bugs
  | `47177 <https:////gerrit.fd.io/r/c/vpp/+/47177>`_ [VeC 48]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47172 <https:////gerrit.fd.io/r/c/vpp/+/47172>`_ [VeC 50]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47173 <https:////gerrit.fd.io/r/c/vpp/+/47173>`_ [VeC 50]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47020 <https:////gerrit.fd.io/r/c/vpp/+/47020>`_ [VeC 58]: tests: skip parameterized_class base classes in discovery
  | `46789 <https:////gerrit.fd.io/r/c/vpp/+/46789>`_ [veC 58]: test: wait for handoff queues to drain before reading a capture
  | `46995 <https:////gerrit.fd.io/r/c/vpp/+/46995>`_ [VeC 59]: tests: improve return type consistency
  | `46788 <https:////gerrit.fd.io/r/c/vpp/+/46788>`_ [VeC 83]: vlib: add show handoff pending CLI

**Longxiang Lyu** <lolv@microsoft.com>:

  | `45685 <https:////gerrit.fd.io/r/c/vpp/+/45685>`_ [VEc 1]: ipip: add p2ap ipip tunnel
  | `45898 <https:////gerrit.fd.io/r/c/vpp/+/45898>`_ [Vec 179]: ip: add 'no-class-e-drop' startup config option to suppress class E drop route

**Maxim Evdokimov** <lonsdevil@gmail.com>:

  | `47200 <https:////gerrit.fd.io/r/c/vpp/+/47200>`_ [VeC 45]: dpdk: fix clib file descriptor leak on admin down

**Maxime Peim** <maxime.peim@gmail.com>:

  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [VEc 5]: dpdk: support async flow offload
  | `47701 <https:////gerrit.fd.io/r/c/vpp/+/47701>`_ [vEC 10]: tests: avoid preexec callbacks when pinning iperf

**Micha? Czerwonka** <mczka.mczka@gmail.com>:

  | `46900 <https:////gerrit.fd.io/r/c/vpp/+/46900>`_ [VeC 66]: vpp: vpp/vnet/main.c fix parsing vpp option and improve description of usage

**Mohammad Mahdi Nemati Haravani** <nemati.mahdi255@gmail.com>:

  | `44303 <https:////gerrit.fd.io/r/c/vpp/+/44303>`_ [Vec 33]: build: fix vpp-ext-deps install and clean paths

**Mohammed HAWARI** <momohawari@gmail.com>:

  | `42343 <https:////gerrit.fd.io/r/c/vpp/+/42343>`_ [VeC 107]: vcl: LDP default to regular option

**Mohsin Kazmi** <sykazmi@cisco.com>:

  | `42886 <https:////gerrit.fd.io/r/c/vpp/+/42886>`_ [Vec 112]: ipip: fix support for ipip6o6 from linux tunnel

**Mykyta Demusenko** <mdemusen@cisco.com>:

  | `46625 <https:////gerrit.fd.io/r/c/vpp/+/46625>`_ [VeC 88]: teib: move the TEIB implementation to a plugin
  | `46602 <https:////gerrit.fd.io/r/c/vpp/+/46602>`_ [Vec 88]: teib: narrow the C API and add a vnet-owned service boundary
  | `46724 <https:////gerrit.fd.io/r/c/vpp/+/46724>`_ [Vec 88]: teib: add tests for the TEIB API

**Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>:

  | `45099 <https:////gerrit.fd.io/r/c/vpp/+/45099>`_ [VEc 26]: ip6-nd: add all-dst mode to ND mirror proxy

**Ole Troan** <otroan@employees.org>:

  | `46511 <https:////gerrit.fd.io/r/c/vpp/+/46511>`_ [vEC 26]: stats: add directory command to vpp_get_stats
  | `46920 <https:////gerrit.fd.io/r/c/vpp/+/46920>`_ [Vec 32]: ip: stop forwarding the Ethernet trailer
  | `46380 <https:////gerrit.fd.io/r/c/vpp/+/46380>`_ [Vec 128]: vppapigen: fix unaligned access to packed messages

**Omer Dashti** <odashti@teridion.com>:

  | `47402 <https:////gerrit.fd.io/r/c/vpp/+/47402>`_ [VeC 34]: fib: fix stale importer pointer in attached-export walk

**Onong Tayeng** <onong.tayeng@gmail.com>:

  | `46753 <https:////gerrit.fd.io/r/c/vpp/+/46753>`_ [Vec 33]: cnat: prevent SNAT policy aliasing across FIBs
  | `46726 <https:////gerrit.fd.io/r/c/vpp/+/46726>`_ [Vec 74]: cnat: clear stale default SNAT policy pointer
  | `46752 <https:////gerrit.fd.io/r/c/vpp/+/46752>`_ [Vec 82]: cnat: update cnat plugin documentation
  | `46471 <https:////gerrit.fd.io/r/c/vpp/+/46471>`_ [Vec 86]: cnat: improve flow statistics and error coverage

**Pavlo Piatakov** <ppiatako@cisco.com>:

  | `47273 <https:////gerrit.fd.io/r/c/vpp/+/47273>`_ [VeC 40]: ip-neighbor: add neighbour table event counters
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VeC 88]: cnat: do not count unsupported IP protocols as session alloc failure

**Peter Morrow** <pdmorrow@gmail.com>:

  | `46954 <https:////gerrit.fd.io/r/c/vpp/+/46954>`_ [VEc 1]: vlib: leave a MANA VF down when taking its netvsc device

**Pierre Pfister** <pierre@meter.com>:

  | `46858 <https:////gerrit.fd.io/r/c/vpp/+/46858>`_ [vEC 16]: vlib: resume a process once per suspension

**Poornima Kandhade** <poornika@cisco.com>:

  | `46424 <https:////gerrit.fd.io/r/c/vpp/+/46424>`_ [vEC 23]: sfdp: add lifecycle records to session stats ring

**Qi Zhang** <zzqqqqwq77@gmail.com>:

  | `46458 <https:////gerrit.fd.io/r/c/vpp/+/46458>`_ [veC 99]: vlib: detect freed buffer‑chain on node dispatch for double‑free debug
  | `46643 <https:////gerrit.fd.io/r/c/vpp/+/46643>`_ [veC 99]: vnet: fix double-free in bcast fragment reassembly

**Ram Subramanian** <ram@meter.com>:

  | `46442 <https:////gerrit.fd.io/r/c/vpp/+/46442>`_ [VeC 72]: vnet: install missing vnet headers

**Robert Shearman** <robertshearman@gmail.com>:

  | `45957 <https:////gerrit.fd.io/r/c/vpp/+/45957>`_ [VEc 28]: vlib: ASAN-poison unallocated buffers
  | `45954 <https:////gerrit.fd.io/r/c/vpp/+/45954>`_ [VeC 43]: ip: fix adjacent packet overwrite with ip6 frags
  | `46051 <https:////gerrit.fd.io/r/c/vpp/+/46051>`_ [VeC 43]: ip: fix punt socket rx when multiple FDs are ready
  | `44551 <https:////gerrit.fd.io/r/c/vpp/+/44551>`_ [VeC 53]: vppapigen: fix inconsistency in paths JSON
  | `46050 <https:////gerrit.fd.io/r/c/vpp/+/46050>`_ [VeC 75]: ip: fix ip mroute bulk insertion CLI for certain inputs
  | `46019 <https:////gerrit.fd.io/r/c/vpp/+/46019>`_ [vec 133]: misc: fix potential OOB read during flow hash calculations

**Ruben Herold** <ruben@puettmann.net>:

  | `47276 <https:////gerrit.fd.io/r/c/vpp/+/47276>`_ [VEc 11]: arp: fix reply for local address with adj-fib

**Ryan Wolfe** <rnwolfe@google.com>:

  | `46492 <https:////gerrit.fd.io/r/c/vpp/+/46492>`_ [VeC 48]: linux-cp: don't copy an unknown link speed to the host tap

**Samuel Benko** <sbenko@cisco.com>:

  | `45765 <https:////gerrit.fd.io/r/c/vpp/+/45765>`_ [VeC 165]: tls: propagate verify config for dtls

**Sergiy Bachynskyy** <sbachyns@cisco.com>:

  | `46206 <https:////gerrit.fd.io/r/c/vpp/+/46206>`_ [VeC 151]: ipfix: move to a plugin

**Shuzo Ichiyoshi** <deadcafe.beef@gmail.com>:

  | `48739 <https:////gerrit.fd.io/r/c/vpp/+/48739>`_ [vEC 0]: sr: reject deletion of referenced policies
  | `46180 <https:////gerrit.fd.io/r/c/vpp/+/46180>`_ [VeC 124]: session: check event collector lookups
  | `46355 <https:////gerrit.fd.io/r/c/vpp/+/46355>`_ [VeC 131]: ip: fix fragmentation with negative buffer offset
  | `46178 <https:////gerrit.fd.io/r/c/vpp/+/46178>`_ [VeC 131]: session: validate app for async connect RPC
  | `46352 <https:////gerrit.fd.io/r/c/vpp/+/46352>`_ [VeC 133]: vppinfra: serialize VM map page size lookup
  | `46341 <https:////gerrit.fd.io/r/c/vpp/+/46341>`_ [VeC 136]: hsa: make TLS client CLI MP-safe
  | `46311 <https:////gerrit.fd.io/r/c/vpp/+/46311>`_ [VeC 137]: tcp: handle retransmitted SYN-ACK in TIME-WAIT

**Stanislav Zaikin** <zstaseg@gmail.com>:

  | `44249 <https:////gerrit.fd.io/r/c/vpp/+/44249>`_ [Vec 38]: fib: dump by src not only contributing routes
  | `47106 <https:////gerrit.fd.io/r/c/vpp/+/47106>`_ [Vec 39]: vnet: rewrite nodes to check available headroom

**Suresh Sundararaman** <suresh.serc@gmail.com>:

  | `47289 <https:////gerrit.fd.io/r/c/vpp/+/47289>`_ [vEC 12]: tests: add temporary core backtrace crash diagnostic
  | `46516 <https:////gerrit.fd.io/r/c/vpp/+/46516>`_ [vEC 12]: misc: surs patch to test CI infra
  | `46529 <https:////gerrit.fd.io/r/c/vpp/+/46529>`_ [VeC 108]: docs: Get the VPP Source

**Viacheslav Zakharchenko** <vzakharc@cisco.com>:

  | `48128 <https:////gerrit.fd.io/r/c/vpp/+/48128>`_ [vEC 2]: vnet: Keep VPP running when capture runs out of memor
  | `45807 <https:////gerrit.fd.io/r/c/vpp/+/45807>`_ [Vec 144]: bfd: Introduce vppinfra/callback_data based vnet notifier for FIB/ADJ notifications
  | `45810 <https:////gerrit.fd.io/r/c/vpp/+/45810>`_ [Vec 145]: bfd: Extract to plugin

**Vladimir Lavor** <vlavor@cisco.com>:

  | `46268 <https:////gerrit.fd.io/r/c/vpp/+/46268>`_ [VeC 144]: vlib: expose error severity in stats segment

**Vladimir Ratnikov** <vratnikov@netgate.com>:

  | `45650 <https:////gerrit.fd.io/r/c/vpp/+/45650>`_ [VEc 6]: flowprobe: count based sampling support

**Vratko Polak** <vrpolak@cisco.com>:

  | `46703 <https:////gerrit.fd.io/r/c/vpp/+/46703>`_ [VeC 80]: buffers: make natural layout always default

**Wei Wang** <weiwa@cisco.com>:

  | `46085 <https:////gerrit.fd.io/r/c/vpp/+/46085>`_ [Vec 164]: tls: tls session resumption code and host stack tests

**Yang Liu** <numbksco@gmail.com>:

  | `46018 <https:////gerrit.fd.io/r/c/vpp/+/46018>`_ [Vec 157]: vppinfra: add loongarch64 architecture support

**Yuto Suzuki** <offside.items03@icloud.com>:

  | `45503 <https:////gerrit.fd.io/r/c/vpp/+/45503>`_ [VEc 13]: ip6-nd: update secondary RA prefixes for subnets
  | `45504 <https:////gerrit.fd.io/r/c/vpp/+/45504>`_ [VEc 13]: ip6-nd: support RDNSS option in IPv6 RA

**amodenko+sbg-github@cisco.com** <amodenko+sbg-github@cisco.com>:

  | `47919 <https:////gerrit.fd.io/r/c/vpp/+/47919>`_ [VEc 5]: vlib: preserve worker timers during node refork

**marek zavodsky** <mazavods@gmail.com>:

  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VEc 1]: http: add 100 Continue support

**niklesh** <nikleshparshaboina@gmail.com>:

  | `45016 <https:////gerrit.fd.io/r/c/vpp/+/45016>`_ [vEC 5]: cnat: add scope_id to session key
  | `46546 <https:////gerrit.fd.io/r/c/vpp/+/46546>`_ [VeC 105]: vlib: re-base the timing wheel when arming an empty wheel

**steven luong** <sluong@cisco.com>:

  | `45756 <https:////gerrit.fd.io/r/c/vpp/+/45756>`_ [Vec 46]: vcl: fix crash when closing listener with pending accepts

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
authors          135
maintainers      114
committers       0
abandoned        0
================ ===

