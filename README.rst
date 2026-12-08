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
generated on Tuesday 2026-12-08, 11:50:10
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

  | `48721 <https:////gerrit.fd.io/r/c/vpp/+/48721>`_ [VECR 0]: tests: extend BFD echo packet capture waits

Maintainers:
------------
| **Please review these gerrit changes.**

| **NOTE: Gerrit changes may be included under more than one feature based on the modified files regardless of the feature list included on the commit headline.**

abf: **Neale Ranns** <neale.ranns@gmail.com>
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 12]: abf: clear stale flow hash left by reassembly

acl: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `47511 <https:////gerrit.fd.io/r/c/vpp/+/47511>`_ [VECr 12]: acl: bound collision-list rescans on no-op split

af_packet: **N/A
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 22]: af_packet: set ip4 checksum offload flag
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 23]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 27]: af_packet: fix polling queue count on new queues
  | `47515 <https:////gerrit.fd.io/r/c/vpp/+/47515>`_ [VECr 30]: af_packet: restore 802.1ad tags with the correct TPID

api: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 19]: api: Modify shared memory handling to support FreeBSD

bier: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

bonding: **Steven Luong** <sluong@cisco.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

buffers: **Damjan Marion** <dmarion@0xa5.net>, **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47321 <https:////gerrit.fd.io/r/c/vpp/+/47321>`_ [VECr 28]: vlib: add helper to check available headroom in vlib_buffer_t

build: **Damjan Marion** <dmarion@0xa5.net>
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 0]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 4]: api: add build-time python stub generation via vppapigen
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 25]: build: Changes in makefiles to enabe build on FreeBSD

classify: **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

cnat: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 7]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 7]: cnat: skip session allocation on unmatched ICMP error packets
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 8]: cnat: add bidirectional VIP/backend L3 counters and metrics config API
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 8]: cnat: add weighted Maglev, graceful backend drain and lockless port retry
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 8]: cnat: add VRF-aware v2 translation API and cross-VRF load balancing
  | `48354 <https:////gerrit.fd.io/r/c/vpp/+/48354>`_ [VECr 8]: cnat: eliminate hot-path timestamp rwlock and add scanner budget
  | `48353 <https:////gerrit.fd.io/r/c/vpp/+/48353>`_ [VECr 8]: cnat: fix VRF client lifecycle, ICMPv6 PMTUD and session purge bugs
  | `48330 <https:////gerrit.fd.io/r/c/vpp/+/48330>`_ [VECr 9]: cnat: delete only a fib's own snat policy
  | `48329 <https:////gerrit.fd.io/r/c/vpp/+/48329>`_ [VECr 9]: cnat: clear default snat policy on delete

crypto: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 26]: crypto: retain contexts until asynchronous work completes

dev: **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

dhcp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 2]: dhcp: remove option 82 from replies relayed to the client
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 12]: dhcp: bound client option parsing to the packet

docs: **Dave Wallace** <dwallacelf@gmail.com>
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 0]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `48126 <https:////gerrit.fd.io/r/c/vpp/+/48126>`_ [VECr 0]: docs: document DPDK 26.11 build and validation
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 6]: pppoeclient: add PPPoE client plugin
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 15]: bfd: document the S-BFD reflector
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 15]: bfd: add S-BFD reflector configuration
  | `46032 <https:////gerrit.fd.io/r/c/vpp/+/46032>`_ [VECr 19]: docs: document build-time VPP parameters
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 20]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 20]: rdma: add mlx5 dv tso support for raw packet tx

dpdk: **Damjan Marion** <dmarion@0xa5.net>, **Mohammed Hawari** <momohawari@gmail.com>
  | `46939 <https:////gerrit.fd.io/r/c/vpp/+/46939>`_ [VECr 12]: dpdk: don't leak chained mbufs when multi-seg is disabled
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 25]: build: Changes in makefiles to enabe build on FreeBSD
  | `45675 <https:////gerrit.fd.io/r/c/vpp/+/45675>`_ [VECr 27]: dpdk: log MFIB MAC replay tolerance at debug level

ebuild: **Dave Barach** <vpp@barachs.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 25]: build: Changes in makefiles to enabe build on FreeBSD

ethernet: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

fib: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 3]: ip: clear stale tx index on local delivery
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 4]: fib: keep drop state of paths when copying
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 6]: ip: parse table ids as unsigned in CLI commands
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 13]: linux-cp: replace a route's paths when a resync re-adds it
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 16]: fib: make popular path-list transition a one-shot
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 19]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 19]: fib: populate the glean on source reactivation

flow: **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 25]: build: Changes in makefiles to enabe build on FreeBSD

gha: **Dave Wallace** <dwallacelf@gmail.com>
  | `48202 <https:////gerrit.fd.io/r/c/vpp/+/48202>`_ [VECr 0]: gha: install matching vpp external dependencies

hash: **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

hs-test: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>
  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VECr 0]: http: add 100 Continue support
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 0]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation

hsa: **Florin Coras** <florin.coras@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>
  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VECr 0]: http: add 100 Continue support
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 25]: build: Changes in makefiles to enabe build on FreeBSD

http: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>
  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VECr 0]: http: add 100 Continue support

interface: **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 13]: ip: move IPv6 specials when binding an enabled interface

ioam: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 18]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

ip-neighbor: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

ip6: **Neale Ranns** <neale.ranns@gmail.com>, **Jon Loeliger** <loeliger@gmail.com>
  | `47445 <https:////gerrit.fd.io/r/c/vpp/+/47445>`_ [VECr 1]: ip6: fix show ip6-ll interface selector
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `48129 <https:////gerrit.fd.io/r/c/vpp/+/48129>`_ [VECr 3]: ip: clear stale tx index on local delivery
  | `45955 <https:////gerrit.fd.io/r/c/vpp/+/45955>`_ [VECr 4]: ip: fix adjacent packet overwrite with ip frags
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 6]: ip: parse table ids as unsigned in CLI commands
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 18]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47808 <https:////gerrit.fd.io/r/c/vpp/+/47808>`_ [VECr 22]: ip6: keep the custom app error next across ICMP setup

ip6-nd: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 29]: ip6-nd: make Neighbor Advertisement punting configurable

ipsec: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47809 <https:////gerrit.fd.io/r/c/vpp/+/47809>`_ [VECr 22]: ipsec: drop a malformed IPv6 AH packet in AH decrypt
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 26]: crypto: retain contexts until asynchronous work completes

l2: **Steven Luong** <sluong@cisco.com>
  | `48771 <https:////gerrit.fd.io/r/c/vpp/+/48771>`_ [VECr 0]: l2: fix ager aging out active MACs when the scan crosses a minute
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

linux-cp: **Neale Ranns** <neale.ranns@gmail.com>, **Matthew Smith** <mgsmith@netgate.com>
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 4]: linux-cp: flush link routes in all IPv4 tables
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 6]: linux-cp: remove the routes of a deleted nexthop object
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 11]: linux-cp: force the netlink socket's receive buffer size
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 13]: linux-cp: open the default netns by name when opening netlink sockets
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 13]: linux-cp: replace a route's paths when a resync re-adds it
  | `47814 <https:////gerrit.fd.io/r/c/vpp/+/47814>`_ [VECr 19]: linux-cp: sync interface state when creating a pair

misc: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 0]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 4]: api: add build-time python stub generation via vppapigen
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 6]: pppoeclient: add PPPoE client plugin
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 19]: api: Modify shared memory handling to support FreeBSD
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 20]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 25]: build: Changes in makefiles to enabe build on FreeBSD
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 27]: vapi: Incorrect handling EAGAIN on unix domain socket transport

mpls: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 6]: ip: parse table ids as unsigned in CLI commands

nat: **Ole Troan** <otroan@employees.org>, **Filip Varga** <fivarga@cisco.com>, **Klement Sekera** <ksekera@netgate.com>
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 6]: nat: select dynamic translation by source prefix
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 7]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 8]: nat: add opt-in per-host counters to nat44-ed
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 8]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `47872 <https:////gerrit.fd.io/r/c/vpp/+/47872>`_ [VECr 20]: nat: seed nat64 port allocation at initialization

nsh: **N/A
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 18]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

octeon: **Monendra Singh Kushwaha** <kmonendra@marvell.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `48764 <https:////gerrit.fd.io/r/c/vpp/+/48764>`_ [VECr 0]: octeon: run ROC interrupt handlers in the device process
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

papi: **Ole Troan** <otroan@employees.org>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `48235 <https:////gerrit.fd.io/r/c/vpp/+/48235>`_ [VECr 11]: papi: reuse the socket context header
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 25]: build: Changes in makefiles to enabe build on FreeBSD
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 27]: papi: read stats scalars and gauges when they are accessed
  | `47668 <https:////gerrit.fd.io/r/c/vpp/+/47668>`_ [VECr 27]: papi: derive the stats ring metadata stride

pg: **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 2]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'

pnat: **Ole Troan** <otroan@employees.org>
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 7]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 7]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation

pppoe: **N/A
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 17]: pppoe: fix local mac of session on sub-interface

qos: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

quic: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Florin Coras** <florin.coras@gmail.com>
  | `48799 <https:////gerrit.fd.io/r/c/vpp/+/48799>`_ [VECr 0]: quic: reject failed crypto context setup
  | `48800 <https:////gerrit.fd.io/r/c/vpp/+/48800>`_ [VECr 0]: quic: clean up failed application handoffs
  | `48801 <https:////gerrit.fd.io/r/c/vpp/+/48801>`_ [VECr 0]: quic: handle client connection setup errors
  | `46315 <https:////gerrit.fd.io/r/c/vpp/+/46315>`_ [VECr 6]: quic: quic_quicly add uso support

rdma: **Benoît Ganne** <bganne@cisco.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 20]: rdma: add mlx5 dv tso support for raw packet tx

session: **Florin Coras** <florin.coras@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 25]: build: Changes in makefiles to enabe build on FreeBSD

sfdp: **Mohammed Hawari** <momohawari@gmail.com>, **Hadi Rayan Al-Sandid** <halsandi@cisco.com>, **Guillaume Solignac** <gsoligna@cisco.com>, **Ole Troan** <otroan@employees.org>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

spdk: **Jerome Tollet** <jtollet@cisco.com>
  | `46736 <https:////gerrit.fd.io/r/c/vpp/+/46736>`_ [VECr 0]: spdk: consume deferred rx buffers safely
  | `47874 <https:////gerrit.fd.io/r/c/vpp/+/47874>`_ [VECr 3]: spdk: allow explicit nvme pci attach via vfio

svm: **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 19]: api: Modify shared memory handling to support FreeBSD

syslog: **Matus Fabian** <mfabianlf@pm.me>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

tcp: **Florin Coras** <florin.coras@gmail.com>
  | `48790 <https:////gerrit.fd.io/r/c/vpp/+/48790>`_ [VECr 0]: tcp: keep half-closed connections that still receive data
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

teib: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

tests: **Klement Sekera** <ksekera@netgate.com>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `48797 <https:////gerrit.fd.io/r/c/vpp/+/48797>`_ [VECr 0]: tests: ignore stale packets in bfd queued poll
  | `48790 <https:////gerrit.fd.io/r/c/vpp/+/48790>`_ [VECr 0]: tcp: keep half-closed connections that still receive data
  | `48768 <https:////gerrit.fd.io/r/c/vpp/+/48768>`_ [VECr 0]: tests: speed up packet checksum validation
  | `48271 <https:////gerrit.fd.io/r/c/vpp/+/48271>`_ [VECr 0]: tests: reuse input pcaps in punt tests
  | `48767 <https:////gerrit.fd.io/r/c/vpp/+/48767>`_ [VECr 0]: tests: skip no-reply waits in wireguard tests
  | `48770 <https:////gerrit.fd.io/r/c/vpp/+/48770>`_ [VECr 0]: tests: avoid timed captures in ipsecmb esp
  | `48769 <https:////gerrit.fd.io/r/c/vpp/+/48769>`_ [VECr 0]: tests: use shorter packet batches in esp tests
  | `48270 <https:////gerrit.fd.io/r/c/vpp/+/48270>`_ [VECr 0]: tests: reuse input pcaps in mgre tests
  | `48779 <https:////gerrit.fd.io/r/c/vpp/+/48779>`_ [VECr 0]: tests: use relative paths for the sockets of VPP
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 0]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `48738 <https:////gerrit.fd.io/r/c/vpp/+/48738>`_ [VECr 0]: tests: restore SRv6 transit coverage
  | `48745 <https:////gerrit.fd.io/r/c/vpp/+/48745>`_ [VECr 0]: tests: give ipsec spd discard suites unique names
  | `48237 <https:////gerrit.fd.io/r/c/vpp/+/48237>`_ [VECr 0]: tests: probe ipv6 readiness in vm tests
  | `46579 <https:////gerrit.fd.io/r/c/vpp/+/46579>`_ [VECr 1]: misc: patch to test maketest action timeout
  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [VECr 2]: dhcp: remove option 82 from replies relayed to the client
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 2]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'
  | `46087 <https:////gerrit.fd.io/r/c/vpp/+/46087>`_ [VECr 2]: cnat: wait for cnat scanner session cleanup
  | `48188 <https:////gerrit.fd.io/r/c/vpp/+/48188>`_ [VECr 3]: tests: wait for the iperf server socket
  | `48194 <https:////gerrit.fd.io/r/c/vpp/+/48194>`_ [VECr 3]: tests: overlap af_xdp veth settling
  | `48236 <https:////gerrit.fd.io/r/c/vpp/+/48236>`_ [VECr 3]: nsim: check scheduled and actual release times
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 4]: fib: keep drop state of paths when copying
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 4]: linux-cp: flush link routes in all IPv4 tables
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 6]: ip: parse table ids as unsigned in CLI commands
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 6]: pppoeclient: add PPPoE client plugin
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 6]: nat: select dynamic translation by source prefix
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 6]: linux-cp: remove the routes of a deleted nexthop object
  | `47816 <https:////gerrit.fd.io/r/c/vpp/+/47816>`_ [VECr 6]: linux-cp: test routes that use nexthop objects
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 7]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 7]: cnat: skip session allocation on unmatched ICMP error packets
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 7]: pnat: add opt-in per-binding metrics
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 7]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 7]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 8]: nat: add opt-in per-host counters to nat44-ed
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 8]: cnat: add bidirectional VIP/backend L3 counters and metrics config API
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 8]: cnat: add weighted Maglev, graceful backend drain and lockless port retry
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 8]: cnat: add VRF-aware v2 translation API and cross-VRF load balancing
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 8]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `48330 <https:////gerrit.fd.io/r/c/vpp/+/48330>`_ [VECr 9]: cnat: delete only a fib's own snat policy
  | `48329 <https:////gerrit.fd.io/r/c/vpp/+/48329>`_ [VECr 9]: cnat: clear default snat policy on delete
  | `48293 <https:////gerrit.fd.io/r/c/vpp/+/48293>`_ [VECr 10]: tests: wait for the dead API client to be reaped
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 11]: linux-cp: force the netlink socket's receive buffer size
  | `48238 <https:////gerrit.fd.io/r/c/vpp/+/48238>`_ [VECr 11]: tests: remove the fixed delay before each test
  | `48214 <https:////gerrit.fd.io/r/c/vpp/+/48214>`_ [VECr 11]: tests: shorten cli api timeout fixtures
  | `48211 <https:////gerrit.fd.io/r/c/vpp/+/48211>`_ [VECr 12]: tests: run igmp host query timers on the vpp clock
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 12]: dhcp: bound client option parsing to the packet
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 12]: abf: clear stale flow hash left by reassembly
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 13]: linux-cp: open the default netns by name when opening netlink sockets
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 13]: ip: move IPv6 specials when binding an enabled interface
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 13]: linux-cp: replace a route's paths when a resync re-adds it
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 15]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 15]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 15]: bfd: reflect S-BFD requests sent over MPLS paths
  | `48029 <https:////gerrit.fd.io/r/c/vpp/+/48029>`_ [VECr 15]: tests: make QEMU interface API timeout configurable
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 16]: fib: make popular path-list transition a one-shot
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 17]: pppoe: fix local mac of session on sub-interface
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 18]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 19]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 19]: fib: populate the glean on source reactivation
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 20]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 22]: af_packet: set ip4 checksum offload flag
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 23]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 26]: crypto: retain contexts until asynchronous work completes
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 27]: papi: read stats scalars and gauges when they are accessed
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 27]: af_packet: fix polling queue count on new queues
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 28]: urpf: don't crash deleting a table with urpf-accept entries
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 29]: ip6-nd: make Neighbor Advertisement punting configurable
  | `47512 <https:////gerrit.fd.io/r/c/vpp/+/47512>`_ [VECr 30]: ipip: fix test assertions
  | `47513 <https:////gerrit.fd.io/r/c/vpp/+/47513>`_ [VECr 30]: tests: fix mtu test assertions

tunnel: **Neale Ranns** <neale.ranns@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

udp: **Florin Coras** <florin.coras@gmail.com>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

unittest: **Dave Barach** <vpp@barachs.net>, **Florin Coras** <florin.coras@gmail.com>
  | `48790 <https:////gerrit.fd.io/r/c/vpp/+/48790>`_ [VECr 0]: tcp: keep half-closed connections that still receive data
  | `47450 <https:////gerrit.fd.io/r/c/vpp/+/47450>`_ [VECr 3]: rdma: add cloned TX packet probe
  | `48232 <https:////gerrit.fd.io/r/c/vpp/+/48232>`_ [VECr 11]: unittest: cut overhead in the bihash thread test
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 18]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 26]: crypto: retain contexts until asynchronous work completes

urpf: **Neale Ranns** <neale.ranns@gmail.com>
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 28]: urpf: don't crash deleting a table with urpf-accept entries

vapi: **Ole Troan** <otroan@employees.org>
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 27]: vapi: Incorrect handling EAGAIN on unix domain socket transport

vat: **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

virtio: **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin

vlib: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `46954 <https:////gerrit.fd.io/r/c/vpp/+/46954>`_ [VECr 1]: vlib: leave a MANA VF down when taking its netvsc device
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `48645 <https:////gerrit.fd.io/r/c/vpp/+/48645>`_ [VECr 3]: vlib: daemonize before loading plugins
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 25]: build: Changes in makefiles to enabe build on FreeBSD

vnet: **Damjan Marion** <dmarion@0xa5.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 15]: bfd: document the S-BFD reflector
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 15]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 15]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 15]: bfd: reflect S-BFD requests sent over MPLS paths

vperf: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>, **Dave Wallace** <dwallacelf@gmail.com>
  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VECr 0]: http: add 100 Continue support
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 25]: build: Changes in makefiles to enabe build on FreeBSD

vppapigen: **Ole Troan** <otroan@employees.org>
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VECr 4]: api: add build-time python stub generation via vppapigen

vppinfra: **Dave Barach** <vpp@barachs.net>
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [VECr 1]: clang-vpp-plugin: add and integrate clang AST plugin
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 25]: build: Changes in makefiles to enabe build on FreeBSD

vxlan: **Steven Luong** <sluong@cisco.com>
  | `47322 <https:////gerrit.fd.io/r/c/vpp/+/47322>`_ [VECr 28]: vxlan: check available headroom

wireguard: **Artem Glazychev** <glazychev@mts.ru>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 26]: crypto: retain contexts until asynchronous work completes

Authors:
--------
**Please rebase and fix verification failures on these gerrit changes.**

**Akeel Ali** <akeelapi@gmail.com>:

  | `45686 <https:////gerrit.fd.io/r/c/vpp/+/45686>`_ [Vec 175]: ip_validate: new plugin to drop packets with invalid addresses

**Akos Orban** <orbanakos2001@gmail.com>:

  | `44995 <https:////gerrit.fd.io/r/c/vpp/+/44995>`_ [Vec 34]: cnat: fix show cnat client showing invalid for client id
  | `45001 <https:////gerrit.fd.io/r/c/vpp/+/45001>`_ [veC 35]: cnat: fix show cnat translation for specific translation id

**Alexander Chernavin** <chernavin@mts.ru>:

  | `46481 <https:////gerrit.fd.io/r/c/vpp/+/46481>`_ [VeC 90]: acl: add callback hooks for list add/del

**Andrey Vasilevsky** <anvanster@gmail.com>:

  | `46487 <https:////gerrit.fd.io/r/c/vpp/+/46487>`_ [VeC 67]: nat: look up address-only static mappings with protocol 0

**Anil Kainikara** <anilkumar911@gmail.com>:

  | `46256 <https:////gerrit.fd.io/r/c/vpp/+/46256>`_ [vec 144]: crypto: openssl - check ctx alloc/init in key-add

**Anton Blazhko** <ablazhko@cisco.com>:

  | `45808 <https:////gerrit.fd.io/r/c/vpp/+/45808>`_ [Vec 61]: devices: Convert PIPE to plugin

**Ariel Liguori** <arielik@gmail.com>:

  | `47480 <https:////gerrit.fd.io/r/c/vpp/+/47480>`_ [VeC 31]: dpdk: fix alignment of rx and tx trace records

**Aritra Basu** <aritrbas@cisco.com>:

  | `48794 <https:////gerrit.fd.io/r/c/vpp/+/48794>`_ [vEC 0]: tests: fix recurring flaky BFD test failures on CI
  | `44350 <https:////gerrit.fd.io/r/c/vpp/+/44350>`_ [VEc 27]: ip6-nd: fix unicast NA handling in ND proxy
  | `46530 <https:////gerrit.fd.io/r/c/vpp/+/46530>`_ [VeC 110]: gha: skip build/test verify jobs for docs-only changes
  | `45705 <https:////gerrit.fd.io/r/c/vpp/+/45705>`_ [Vec 153]: kube-test: support CalicoVPP repo restructure (backward-compatible)

**Benoît Ganne** <bganne@cisco.com>:

  | `46368 <https:////gerrit.fd.io/r/c/vpp/+/46368>`_ [VeC 132]: vppinfra: make vec_foreach_pointer empty-safe
  | `46117 <https:////gerrit.fd.io/r/c/vpp/+/46117>`_ [VeC 168]: vppapigen: fix vppapigen depfile without imports

**Damjan Marion** <dmarion@0xa5.net>:

  | `48802 <https:////gerrit.fd.io/r/c/vpp/+/48802>`_ [vEC 0]: dev: run the rx node updates of the workers

**Dave Wallace** <dwallacelf@gmail.com>:

  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [vEC 0]: misc: patch to test CI infra

**Dennis Lanov** <dennis.lanov@gmail.com>:

  | `46270 <https:////gerrit.fd.io/r/c/vpp/+/46270>`_ [VeC 145]: acl: correct interface command help

**Denys Haryachyy** <garyachy@gmail.com>:

  | `47058 <https:////gerrit.fd.io/r/c/vpp/+/47058>`_ [VeC 52]: acl: stop counting hash hits in a shared per-entry field

**G. Paul Ziemba** <pz-vpp-dev@ziemba.us>:

  | `46728 <https:////gerrit.fd.io/r/c/vpp/+/46728>`_ [VeC 40]: ipsec: IPTFS (RFC 9347) unit tests
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VeC 41]: ipsec: IPTFS (RFC 9347)
  | `45510 <https:////gerrit.fd.io/r/c/vpp/+/45510>`_ [veC 93]: crypto: add op tracing capability
  | `45699 <https:////gerrit.fd.io/r/c/vpp/+/45699>`_ [VeC 122]: dpdk: buffer bug fixes

**Gopalakrishnan Subramani** <gsubramani@idirect.net>:

  | `47023 <https:////gerrit.fd.io/r/c/vpp/+/47023>`_ [veC 59]: igmp: set proxy mfib Accept on host and Forward on router

**GregMiller** <greg@gregmiller.co.za>:

  | `46129 <https:////gerrit.fd.io/r/c/vpp/+/46129>`_ [VeC 167]: pppoe: native per-session rx policing in pppoe-decap node
  | `46125 <https:////gerrit.fd.io/r/c/vpp/+/46125>`_ [VeC 168]: pppoe: add combined subscriber session provisioning API

**Hadi Rayan Al-Sandid** <halsandi@cisco.com>:

  | `44803 <https:////gerrit.fd.io/r/c/vpp/+/44803>`_ [Vec 63]: sfdp: add sfdp-session-stats service
  | `46588 <https:////gerrit.fd.io/r/c/vpp/+/46588>`_ [veC 98]: sfdp_services: various sfdp nat improvements
  | `44847 <https:////gerrit.fd.io/r/c/vpp/+/44847>`_ [VeC 159]: sfdp: modify tenant_index type from u16 to u32
  | `45964 <https:////gerrit.fd.io/r/c/vpp/+/45964>`_ [VeC 167]: flow: add parameter to pre-allocate global pool
  | `45481 <https:////gerrit.fd.io/r/c/vpp/+/45481>`_ [veC 167]: flow: add action VNET_FLOW_ACTION_STEER_TO_PORT
  | `45637 <https:////gerrit.fd.io/r/c/vpp/+/45637>`_ [VeC 167]: dpdk: add support for VNET_FLOW_ACTION_AGE action
  | `45633 <https:////gerrit.fd.io/r/c/vpp/+/45633>`_ [veC 167]: dpdk: add support for represented port action
  | `45482 <https:////gerrit.fd.io/r/c/vpp/+/45482>`_ [Vec 167]: sfdp: add verdict-testbench service
  | `46043 <https:////gerrit.fd.io/r/c/vpp/+/46043>`_ [VeC 167]: flow: add APIs to support new flow actions
  | `45636 <https:////gerrit.fd.io/r/c/vpp/+/45636>`_ [VeC 167]: flow: add flow aging support
  | `45635 <https:////gerrit.fd.io/r/c/vpp/+/45635>`_ [VeC 179]: dpdk: add support for VNET_FLOW_ACTION_COUNT
  | `45634 <https:////gerrit.fd.io/r/c/vpp/+/45634>`_ [VeC 179]: flow: implement VNET_FLOW_ACTION_COUNT operation

**Hanataba Azaka** <northern.snow.x@gmail.com>:

  | `46041 <https:////gerrit.fd.io/r/c/vpp/+/46041>`_ [Vec 38]: cnat: make session scanner budget configurable

**Hedi Bouattour** <hedibouattour2010@gmail.com>:

  | `46147 <https:////gerrit.fd.io/r/c/vpp/+/46147>`_ [Vec 164]: npol: support prednat policies
  | `45914 <https:////gerrit.fd.io/r/c/vpp/+/45914>`_ [Vec 168]: cnat: preallocate ts_pools to eliminate reader locks on timestamp get

**Ivan Shvedunov** <ishvedunov@netgate.com>:

  | `48654 <https:////gerrit.fd.io/r/c/vpp/+/48654>`_ [VEc 0]: tests: add a test for tap tx packet tracing

**Janik** <janik.haag@imc.com>:

  | `46122 <https:////gerrit.fd.io/r/c/vpp/+/46122>`_ [Vec 139]: build: fix make install-deps for fedora targets
  | `46123 <https:////gerrit.fd.io/r/c/vpp/+/46123>`_ [VeC 168]: vcl: add regression test for nonblocking connect()
  | `46124 <https:////gerrit.fd.io/r/c/vpp/+/46124>`_ [VeC 168]: vcl: add regression test for ignorable flags
  | `46121 <https:////gerrit.fd.io/r/c/vpp/+/46121>`_ [VeC 168]: sasc: fix gcc uninitialized warning

**Jerome Tollet** <jtollet@cisco.com>:

  | `48796 <https:////gerrit.fd.io/r/c/vpp/+/48796>`_ [vEC 0]: tests: tolerate delayed packets in bfd tests
  | `47384 <https:////gerrit.fd.io/r/c/vpp/+/47384>`_ [VeC 31]: spdk: remove obsolete RX prototype state
  | `47270 <https:////gerrit.fd.io/r/c/vpp/+/47270>`_ [VeC 43]: build: refresh optional SPDK upstream snapshot

**Jiajun Liang** <3138947285@qq.com>:

  | `47281 <https:////gerrit.fd.io/r/c/vpp/+/47281>`_ [VeC 42]: dhcp: fix PD client crash without link-local

**Kai Ji** <kai.ji@intel.com>:

  | `48124 <https:////gerrit.fd.io/r/c/vpp/+/48124>`_ [vEC 0]: dpdk: migrate buffer DMA mapping to device APIs
  | `48123 <https:////gerrit.fd.io/r/c/vpp/+/48123>`_ [vEC 0]: dpdk: bump dependency build to DPDK 26.11
  | `48125 <https:////gerrit.fd.io/r/c/vpp/+/48125>`_ [vEC 0]: dpdk: fix cryptodev initialization and QAT linkage
  | `46925 <https:////gerrit.fd.io/r/c/vpp/+/46925>`_ [Vec 40]: crypto: fix engine registration and async dispatch
  | `46926 <https:////gerrit.fd.io/r/c/vpp/+/46926>`_ [VeC 63]: dpdk: fix QAT cryptodev AEAD sessions
  | `46927 <https:////gerrit.fd.io/r/c/vpp/+/46927>`_ [VeC 69]: crypto: fix fixed-tag AEAD validation

**Keith Spinney** <kspinney@cisco.com>:

  | `46526 <https:////gerrit.fd.io/r/c/vpp/+/46526>`_ [VeC 31]: lb: fix NAT66 UDP/IPv6 checksum zero-fold
  | `46525 <https:////gerrit.fd.io/r/c/vpp/+/46525>`_ [Vec 63]: fib: barrier-protect fib_path_list_destroy()

**Klement Sekera** <ksekera@netgate.com>:

  | `47383 <https:////gerrit.fd.io/r/c/vpp/+/47383>`_ [VeC 38]: ip: fix IPv6 SVR total payload length
  | `45470 <https:////gerrit.fd.io/r/c/vpp/+/45470>`_ [VeC 41]: vppinfra: add cast to prevent warning
  | `46963 <https:////gerrit.fd.io/r/c/vpp/+/46963>`_ [VeC 47]: tests: fix fragment_rfc791/fragment_rfc8200 bugs
  | `47177 <https:////gerrit.fd.io/r/c/vpp/+/47177>`_ [VeC 50]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47172 <https:////gerrit.fd.io/r/c/vpp/+/47172>`_ [VeC 51]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47173 <https:////gerrit.fd.io/r/c/vpp/+/47173>`_ [VeC 51]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47020 <https:////gerrit.fd.io/r/c/vpp/+/47020>`_ [VeC 59]: tests: skip parameterized_class base classes in discovery
  | `46789 <https:////gerrit.fd.io/r/c/vpp/+/46789>`_ [veC 59]: test: wait for handoff queues to drain before reading a capture
  | `46995 <https:////gerrit.fd.io/r/c/vpp/+/46995>`_ [VeC 60]: tests: improve return type consistency
  | `46788 <https:////gerrit.fd.io/r/c/vpp/+/46788>`_ [VeC 84]: vlib: add show handoff pending CLI

**Longxiang Lyu** <lolv@microsoft.com>:

  | `45685 <https:////gerrit.fd.io/r/c/vpp/+/45685>`_ [VEc 2]: ipip: add p2ap ipip tunnel

**Maxim Evdokimov** <lonsdevil@gmail.com>:

  | `47200 <https:////gerrit.fd.io/r/c/vpp/+/47200>`_ [VeC 46]: dpdk: fix clib file descriptor leak on admin down

**Maxime Peim** <maxime.peim@gmail.com>:

  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [VEc 6]: dpdk: support async flow offload
  | `47701 <https:////gerrit.fd.io/r/c/vpp/+/47701>`_ [vEC 11]: tests: avoid preexec callbacks when pinning iperf

**Micha? Czerwonka** <mczka.mczka@gmail.com>:

  | `46900 <https:////gerrit.fd.io/r/c/vpp/+/46900>`_ [VeC 68]: vpp: vpp/vnet/main.c fix parsing vpp option and improve description of usage

**Mohammad Mahdi Nemati Haravani** <nemati.mahdi255@gmail.com>:

  | `44303 <https:////gerrit.fd.io/r/c/vpp/+/44303>`_ [Vec 34]: build: fix vpp-ext-deps install and clean paths

**Mohammed HAWARI** <momohawari@gmail.com>:

  | `42343 <https:////gerrit.fd.io/r/c/vpp/+/42343>`_ [VeC 108]: vcl: LDP default to regular option

**Mohsin Kazmi** <sykazmi@cisco.com>:

  | `42886 <https:////gerrit.fd.io/r/c/vpp/+/42886>`_ [Vec 113]: ipip: fix support for ipip6o6 from linux tunnel

**Mykyta Demusenko** <mdemusen@cisco.com>:

  | `46625 <https:////gerrit.fd.io/r/c/vpp/+/46625>`_ [VeC 89]: teib: move the TEIB implementation to a plugin
  | `46602 <https:////gerrit.fd.io/r/c/vpp/+/46602>`_ [Vec 89]: teib: narrow the C API and add a vnet-owned service boundary
  | `46724 <https:////gerrit.fd.io/r/c/vpp/+/46724>`_ [Vec 89]: teib: add tests for the TEIB API

**Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>:

  | `45099 <https:////gerrit.fd.io/r/c/vpp/+/45099>`_ [VEc 27]: ip6-nd: add all-dst mode to ND mirror proxy

**Ole Troan** <otroan@employees.org>:

  | `46511 <https:////gerrit.fd.io/r/c/vpp/+/46511>`_ [vEC 27]: stats: add directory command to vpp_get_stats
  | `46920 <https:////gerrit.fd.io/r/c/vpp/+/46920>`_ [Vec 33]: ip: stop forwarding the Ethernet trailer
  | `46380 <https:////gerrit.fd.io/r/c/vpp/+/46380>`_ [Vec 129]: vppapigen: fix unaligned access to packed messages

**Omer Dashti** <odashti@teridion.com>:

  | `47402 <https:////gerrit.fd.io/r/c/vpp/+/47402>`_ [VeC 35]: fib: fix stale importer pointer in attached-export walk

**Onong Tayeng** <onong.tayeng@gmail.com>:

  | `46753 <https:////gerrit.fd.io/r/c/vpp/+/46753>`_ [Vec 34]: cnat: prevent SNAT policy aliasing across FIBs
  | `46726 <https:////gerrit.fd.io/r/c/vpp/+/46726>`_ [Vec 75]: cnat: clear stale default SNAT policy pointer
  | `46752 <https:////gerrit.fd.io/r/c/vpp/+/46752>`_ [Vec 83]: cnat: update cnat plugin documentation
  | `46471 <https:////gerrit.fd.io/r/c/vpp/+/46471>`_ [Vec 87]: cnat: improve flow statistics and error coverage

**Pavlo Piatakov** <ppiatako@cisco.com>:

  | `47273 <https:////gerrit.fd.io/r/c/vpp/+/47273>`_ [VeC 42]: ip-neighbor: add neighbour table event counters
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VeC 89]: cnat: do not count unsupported IP protocols as session alloc failure

**Pierre Pfister** <pierre@meter.com>:

  | `46858 <https:////gerrit.fd.io/r/c/vpp/+/46858>`_ [vEC 17]: vlib: resume a process once per suspension

**Poornima Kandhade** <poornika@cisco.com>:

  | `46424 <https:////gerrit.fd.io/r/c/vpp/+/46424>`_ [vEC 24]: sfdp: add lifecycle records to session stats ring

**Qi Zhang** <zzqqqqwq77@gmail.com>:

  | `46458 <https:////gerrit.fd.io/r/c/vpp/+/46458>`_ [veC 100]: vlib: detect freed buffer‑chain on node dispatch for double‑free debug
  | `46643 <https:////gerrit.fd.io/r/c/vpp/+/46643>`_ [veC 100]: vnet: fix double-free in bcast fragment reassembly

**Ram Subramanian** <ram@meter.com>:

  | `46442 <https:////gerrit.fd.io/r/c/vpp/+/46442>`_ [VeC 73]: vnet: install missing vnet headers

**Robert Shearman** <robertshearman@gmail.com>:

  | `45957 <https:////gerrit.fd.io/r/c/vpp/+/45957>`_ [VEc 29]: vlib: ASAN-poison unallocated buffers
  | `45954 <https:////gerrit.fd.io/r/c/vpp/+/45954>`_ [VeC 44]: ip: fix adjacent packet overwrite with ip6 frags
  | `46051 <https:////gerrit.fd.io/r/c/vpp/+/46051>`_ [VeC 44]: ip: fix punt socket rx when multiple FDs are ready
  | `44551 <https:////gerrit.fd.io/r/c/vpp/+/44551>`_ [VeC 54]: vppapigen: fix inconsistency in paths JSON
  | `46050 <https:////gerrit.fd.io/r/c/vpp/+/46050>`_ [VeC 77]: ip: fix ip mroute bulk insertion CLI for certain inputs
  | `46019 <https:////gerrit.fd.io/r/c/vpp/+/46019>`_ [vec 134]: misc: fix potential OOB read during flow hash calculations

**Ruben Herold** <ruben@puettmann.net>:

  | `47276 <https:////gerrit.fd.io/r/c/vpp/+/47276>`_ [VEc 12]: arp: fix reply for local address with adj-fib

**Ryan Wolfe** <rnwolfe@google.com>:

  | `46492 <https:////gerrit.fd.io/r/c/vpp/+/46492>`_ [VeC 49]: linux-cp: don't copy an unknown link speed to the host tap

**Samuel Benko** <sbenko@cisco.com>:

  | `45765 <https:////gerrit.fd.io/r/c/vpp/+/45765>`_ [VeC 166]: tls: propagate verify config for dtls

**Sergiy Bachynskyy** <sbachyns@cisco.com>:

  | `46206 <https:////gerrit.fd.io/r/c/vpp/+/46206>`_ [VeC 152]: ipfix: move to a plugin

**Shuzo Ichiyoshi** <deadcafe.beef@gmail.com>:

  | `48739 <https:////gerrit.fd.io/r/c/vpp/+/48739>`_ [vEC 0]: sr: reject deletion of referenced policies
  | `46180 <https:////gerrit.fd.io/r/c/vpp/+/46180>`_ [VeC 125]: session: check event collector lookups
  | `46355 <https:////gerrit.fd.io/r/c/vpp/+/46355>`_ [VeC 132]: ip: fix fragmentation with negative buffer offset
  | `46178 <https:////gerrit.fd.io/r/c/vpp/+/46178>`_ [VeC 132]: session: validate app for async connect RPC
  | `46352 <https:////gerrit.fd.io/r/c/vpp/+/46352>`_ [VeC 134]: vppinfra: serialize VM map page size lookup
  | `46341 <https:////gerrit.fd.io/r/c/vpp/+/46341>`_ [VeC 137]: hsa: make TLS client CLI MP-safe
  | `46311 <https:////gerrit.fd.io/r/c/vpp/+/46311>`_ [VeC 139]: tcp: handle retransmitted SYN-ACK in TIME-WAIT

**Stanislav Zaikin** <zstaseg@gmail.com>:

  | `44249 <https:////gerrit.fd.io/r/c/vpp/+/44249>`_ [Vec 39]: fib: dump by src not only contributing routes
  | `47106 <https:////gerrit.fd.io/r/c/vpp/+/47106>`_ [Vec 40]: vnet: rewrite nodes to check available headroom

**Suresh Sundararaman** <suresh.serc@gmail.com>:

  | `47289 <https:////gerrit.fd.io/r/c/vpp/+/47289>`_ [vEC 13]: tests: add temporary core backtrace crash diagnostic
  | `46516 <https:////gerrit.fd.io/r/c/vpp/+/46516>`_ [vEC 13]: misc: surs patch to test CI infra
  | `46529 <https:////gerrit.fd.io/r/c/vpp/+/46529>`_ [VeC 109]: docs: Get the VPP Source

**Viacheslav Sysoev** <sys.viacheslav.oev@gmail.com>:

  | `47823 <https:////gerrit.fd.io/r/c/vpp/+/47823>`_ [VEc 0]: vlib: align trace data to cache line

**Viacheslav Zakharchenko** <vzakharc@cisco.com>:

  | `48128 <https:////gerrit.fd.io/r/c/vpp/+/48128>`_ [vEc 0]: vnet: Keep VPP running when capture runs out of memor
  | `45807 <https:////gerrit.fd.io/r/c/vpp/+/45807>`_ [Vec 145]: bfd: Introduce vppinfra/callback_data based vnet notifier for FIB/ADJ notifications
  | `45810 <https:////gerrit.fd.io/r/c/vpp/+/45810>`_ [Vec 146]: bfd: Extract to plugin

**Vladimir Lavor** <vlavor@cisco.com>:

  | `46268 <https:////gerrit.fd.io/r/c/vpp/+/46268>`_ [VeC 145]: vlib: expose error severity in stats segment

**Vladimir Ratnikov** <vratnikov@netgate.com>:

  | `45650 <https:////gerrit.fd.io/r/c/vpp/+/45650>`_ [VEc 7]: flowprobe: count based sampling support

**Vratko Polak** <vrpolak@cisco.com>:

  | `46703 <https:////gerrit.fd.io/r/c/vpp/+/46703>`_ [VeC 81]: buffers: make natural layout always default

**Wei Wang** <weiwa@cisco.com>:

  | `46085 <https:////gerrit.fd.io/r/c/vpp/+/46085>`_ [Vec 165]: tls: tls session resumption code and host stack tests

**Yang Liu** <numbksco@gmail.com>:

  | `46018 <https:////gerrit.fd.io/r/c/vpp/+/46018>`_ [Vec 158]: vppinfra: add loongarch64 architecture support

**Yoann Desmouceaux** <ydesmouc@cisco.com>:

  | `48131 <https:////gerrit.fd.io/r/c/vpp/+/48131>`_ [vEC 0]: dev: drain pending events while terminating a dev process
  | `48130 <https:////gerrit.fd.io/r/c/vpp/+/48130>`_ [vEC 0]: misc: export crypto_sw_scheduler set-worker function to other plugins

**Yuto Suzuki** <offside.items03@icloud.com>:

  | `45503 <https:////gerrit.fd.io/r/c/vpp/+/45503>`_ [VEc 14]: ip6-nd: update secondary RA prefixes for subnets
  | `45504 <https:////gerrit.fd.io/r/c/vpp/+/45504>`_ [VEc 14]: ip6-nd: support RDNSS option in IPv6 RA

**amodenko+sbg-github@cisco.com** <amodenko+sbg-github@cisco.com>:

  | `47919 <https:////gerrit.fd.io/r/c/vpp/+/47919>`_ [VEc 6]: vlib: preserve worker timers during node refork

**niklesh** <nikleshparshaboina@gmail.com>:

  | `45016 <https:////gerrit.fd.io/r/c/vpp/+/45016>`_ [vEC 6]: cnat: add scope_id to session key
  | `46546 <https:////gerrit.fd.io/r/c/vpp/+/46546>`_ [VeC 107]: vlib: re-base the timing wheel when arming an empty wheel

**steven luong** <sluong@cisco.com>:

  | `45756 <https:////gerrit.fd.io/r/c/vpp/+/45756>`_ [Vec 47]: vcl: fix crash when closing listener with pending accepts

Abandoned:
----------
**The following gerrit changes have not been updated in over 180 days and have been abandoned.**

**Jianquan Ye** <jianquanye@microsoft.com>:

  | `45864 <https:////gerrit.fd.io/r/c/vpp/+/45864>`_ [A 180]: ip bonding hash: inner-aware flow hash (opt-in)

**Longxiang Lyu** <lolv@microsoft.com>:

  | `45898 <https:////gerrit.fd.io/r/c/vpp/+/45898>`_ [A 180]: ip: add 'no-class-e-drop' startup config option to suppress class E drop route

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
authors          133
maintainers      108
committers       1
abandoned        2
================ ===

