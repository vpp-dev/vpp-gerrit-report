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
generated on Friday 2026-12-04, 01:57:53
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

  | `48263 <https:////gerrit.fd.io/r/c/vpp/+/48263>`_ [VECR 6]: tests: speed up uncolored packet hexdumps
  | `48261 <https:////gerrit.fd.io/r/c/vpp/+/48261>`_ [VECR 6]: tests: limit ci packet log expansion to failures
  | `48245 <https:////gerrit.fd.io/r/c/vpp/+/48245>`_ [VECR 7]: tests: avoid timed captures in synchronous esp

Maintainers:
------------
| **Please review these gerrit changes.**

| **NOTE: Gerrit changes may be included under more than one feature based on the modified files regardless of the feature list included on the commit headline.**

abf: **Neale Ranns** <neale.ranns@gmail.com>
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 7]: abf: clear stale flow hash left by reassembly

acl: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `47511 <https:////gerrit.fd.io/r/c/vpp/+/47511>`_ [VECr 7]: acl: bound collision-list rescans on no-op split

af_packet: **N/A
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 17]: af_packet: set ip4 checksum offload flag
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 18]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 23]: af_packet: fix polling queue count on new queues
  | `47515 <https:////gerrit.fd.io/r/c/vpp/+/47515>`_ [VECr 26]: af_packet: restore 802.1ad tags with the correct TPID

api: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 15]: api: Modify shared memory handling to support FreeBSD

buffers: **Damjan Marion** <dmarion@0xa5.net>, **Dave Barach** <vpp@barachs.net>
  | `47321 <https:////gerrit.fd.io/r/c/vpp/+/47321>`_ [VECr 24]: vlib: add helper to check available headroom in vlib_buffer_t

build: **Damjan Marion** <dmarion@0xa5.net>
  | `48202 <https:////gerrit.fd.io/r/c/vpp/+/48202>`_ [VECr 7]: build: fetch matching ext deps in fdio ci
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 15]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 21]: build: Changes in makefiles to enabe build on FreeBSD

cnat: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 3]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 3]: cnat: skip session allocation on unmatched ICMP error packets
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 4]: cnat: add bidirectional VIP/backend L3 counters and metrics config API
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 4]: cnat: add weighted Maglev, graceful backend drain and lockless port retry
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 4]: cnat: add VRF-aware v2 translation API and cross-VRF load balancing
  | `48354 <https:////gerrit.fd.io/r/c/vpp/+/48354>`_ [VECr 4]: cnat: eliminate hot-path timestamp rwlock and add scanner budget
  | `48353 <https:////gerrit.fd.io/r/c/vpp/+/48353>`_ [VECr 4]: cnat: fix VRF client lifecycle, ICMPv6 PMTUD and session purge bugs
  | `48330 <https:////gerrit.fd.io/r/c/vpp/+/48330>`_ [VECr 5]: cnat: delete only a fib's own snat policy
  | `48329 <https:////gerrit.fd.io/r/c/vpp/+/48329>`_ [VECr 5]: cnat: clear default snat policy on delete

crypto: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 21]: crypto: retain contexts until asynchronous work completes

dhcp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `47868 <https:////gerrit.fd.io/r/c/vpp/+/47868>`_ [VECr 1]: dhcp: export DHCPv6 runtime state getters
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 7]: dhcp: bound client option parsing to the packet

dns: **Dave Barach** <vpp@barachs.net>
  | `48586 <https:////gerrit.fd.io/r/c/vpp/+/48586>`_ [VECr 0]: dns: fix unformat arguments and leaks

docs: **Dave Wallace** <dwallacelf@gmail.com>
  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [VECr 0]: misc: patch to test CI infra
  | `48126 <https:////gerrit.fd.io/r/c/vpp/+/48126>`_ [VECr 0]: docs: document DPDK 26.11 build and validation
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 1]: pppoeclient: add PPPoE client plugin
  | `47894 <https:////gerrit.fd.io/r/c/vpp/+/47894>`_ [VECr 2]: sfdp: per-tenant pre-filter for new sessions
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 10]: bfd: document the S-BFD reflector
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 10]: bfd: add S-BFD reflector configuration
  | `46032 <https:////gerrit.fd.io/r/c/vpp/+/46032>`_ [VECr 15]: docs: document build-time VPP parameters
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 15]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 15]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 15]: rdma: add mlx5 dv tso support for raw packet tx

dpdk: **Damjan Marion** <dmarion@0xa5.net>, **Mohammed Hawari** <momohawari@gmail.com>
  | `46939 <https:////gerrit.fd.io/r/c/vpp/+/46939>`_ [VECr 8]: dpdk: don't leak chained mbufs when multi-seg is disabled
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 21]: build: Changes in makefiles to enabe build on FreeBSD
  | `45675 <https:////gerrit.fd.io/r/c/vpp/+/45675>`_ [VECr 23]: dpdk: log MFIB MAC replay tolerance at debug level
  | `47480 <https:////gerrit.fd.io/r/c/vpp/+/47480>`_ [VECr 27]: dpdk: fix alignment of rx and tx trace records

ebuild: **Dave Barach** <vpp@barachs.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 21]: build: Changes in makefiles to enabe build on FreeBSD

ethernet: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `47211 <https:////gerrit.fd.io/r/c/vpp/+/47211>`_ [VECr 6]: ethernet: compare unaligned MAC addresses

fib: **Neale Ranns** <neale.ranns@gmail.com>
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 0]: fib: keep drop state of paths when copying
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 1]: ip: parse table ids as unsigned in CLI commands
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 9]: linux-cp: replace a route's paths when a resync re-adds it
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 12]: fib: make popular path-list transition a one-shot
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 15]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 15]: fib: populate the glean on source reactivation

flow: **Damjan Marion** <dmarion@0xa5.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 21]: build: Changes in makefiles to enabe build on FreeBSD

hs-test: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>
  | `48314 <https:////gerrit.fd.io/r/c/vpp/+/48314>`_ [VECr 0]: session: notify ct producers waiting for space
  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VECr 0]: http: add 100 Continue support
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 15]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation

hsa: **Florin Coras** <florin.coras@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>
  | `48314 <https:////gerrit.fd.io/r/c/vpp/+/48314>`_ [VECr 0]: session: notify ct producers waiting for space
  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VECr 0]: http: add 100 Continue support
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 21]: build: Changes in makefiles to enabe build on FreeBSD

http: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>
  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VECr 0]: http: add 100 Continue support

ikev2: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Filip Tehlar** <filip.tehlar@gmail.com>, **Benoît Ganne** <bganne@cisco.com>
  | `48544 <https:////gerrit.fd.io/r/c/vpp/+/48544>`_ [VECr 0]: ikev2: fix format arguments, leaks and ignored errors

interface: **Dave Barach** <vpp@barachs.net>
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 9]: ip: move IPv6 specials when binding an enabled interface

ioam: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 14]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

ip6: **Neale Ranns** <neale.ranns@gmail.com>, **Jon Loeliger** <loeliger@gmail.com>
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 1]: ip: parse table ids as unsigned in CLI commands
  | `47947 <https:////gerrit.fd.io/r/c/vpp/+/47947>`_ [VECr 9]: ip: fix IPv6 SVR total payload length
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 14]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47944 <https:////gerrit.fd.io/r/c/vpp/+/47944>`_ [VECr 14]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47945 <https:////gerrit.fd.io/r/c/vpp/+/47945>`_ [VECr 14]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47946 <https:////gerrit.fd.io/r/c/vpp/+/47946>`_ [VECr 14]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47808 <https:////gerrit.fd.io/r/c/vpp/+/47808>`_ [VECr 17]: ip6: keep the custom app error next across ICMP setup
  | `47445 <https:////gerrit.fd.io/r/c/vpp/+/47445>`_ [VECr 24]: ip6: fix show ip6-ll interface selector

ip6-nd: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 24]: ip6-nd: make Neighbor Advertisement punting configurable

ipsec: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `47809 <https:////gerrit.fd.io/r/c/vpp/+/47809>`_ [VECr 18]: ipsec: drop a malformed IPv6 AH packet in AH decrypt
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 21]: crypto: retain contexts until asynchronous work completes

lb: **Pierre Pfister** <pierre@meter.com>
  | `46526 <https:////gerrit.fd.io/r/c/vpp/+/46526>`_ [VECr 27]: lb: fix NAT66 UDP/IPv6 checksum zero-fold

linux-cp: **Neale Ranns** <neale.ranns@gmail.com>, **Matthew Smith** <mgsmith@netgate.com>
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 0]: linux-cp: flush link routes in all IPv4 tables
  | `48151 <https:////gerrit.fd.io/r/c/vpp/+/48151>`_ [VECr 0]: linux-cp: copy gratuitous ARP requests to host
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 2]: linux-cp: remove the routes of a deleted nexthop object
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 7]: linux-cp: force the netlink socket's receive buffer size
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 9]: linux-cp: open the default netns by name when opening netlink sockets
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 9]: linux-cp: replace a route's paths when a resync re-adds it
  | `47814 <https:////gerrit.fd.io/r/c/vpp/+/47814>`_ [VECr 15]: linux-cp: sync interface state when creating a pair

misc: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `48539 <https:////gerrit.fd.io/r/c/vpp/+/48539>`_ [VECr 0]: misc: Add build/.cmake to .gitignore
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 1]: pppoeclient: add PPPoE client plugin
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 15]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 15]: api: Modify shared memory handling to support FreeBSD
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 15]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 21]: build: Changes in makefiles to enabe build on FreeBSD
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 23]: vapi: Incorrect handling EAGAIN on unix domain socket transport

mpls: **Neale Ranns** <neale.ranns@gmail.com>
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 1]: ip: parse table ids as unsigned in CLI commands

mss_clamp: **Miklos Tirpak** <miklos.tirpak@gmail.com>
  | `47476 <https:////gerrit.fd.io/r/c/vpp/+/47476>`_ [VECr 2]: mss_clamp: reset interface state on interface delete

nat: **Ole Troan** <otroan@employees.org>, **Filip Varga** <fivarga@cisco.com>, **Klement Sekera** <ksekera@netgate.com>
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 2]: nat: select dynamic translation by source prefix
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 3]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 4]: nat: add opt-in per-host counters to nat44-ed
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 4]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `47872 <https:////gerrit.fd.io/r/c/vpp/+/47872>`_ [VECr 15]: nat: seed nat64 port allocation at initialization

nsh: **N/A
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 14]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

papi: **Ole Troan** <otroan@employees.org>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `48235 <https:////gerrit.fd.io/r/c/vpp/+/48235>`_ [VECr 7]: papi: reuse the socket context header
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 21]: build: Changes in makefiles to enabe build on FreeBSD
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 22]: papi: read stats scalars and gauges when they are accessed
  | `47668 <https:////gerrit.fd.io/r/c/vpp/+/47668>`_ [VECr 22]: papi: derive the stats ring metadata stride

pg: **Dave Barach** <vpp@barachs.net>
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 14]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'

ping: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `48609 <https:////gerrit.fd.io/r/c/vpp/+/48609>`_ [VECr 0]: ping: fix format arguments and ignored errors

pnat: **Ole Troan** <otroan@employees.org>
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 3]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 3]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation

pppoe: **N/A
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 13]: pppoe: fix local mac of session on sub-interface
  | `47991 <https:////gerrit.fd.io/r/c/vpp/+/47991>`_ [VECr 13]: pppoe: fix message id of session details

quic: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Florin Coras** <florin.coras@gmail.com>
  | `48494 <https:////gerrit.fd.io/r/c/vpp/+/48494>`_ [VECr 0]: quic: add send side STOP_SENDING notification
  | `46315 <https:////gerrit.fd.io/r/c/vpp/+/46315>`_ [VECr 2]: quic: quic_quicly add uso support

rdma: **Benoît Ganne** <bganne@cisco.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `48580 <https:////gerrit.fd.io/r/c/vpp/+/48580>`_ [VECr 0]: rdma: report errors of setting the interface flags
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 15]: rdma: add mlx5 dv tso support for raw packet tx

session: **Florin Coras** <florin.coras@gmail.com>
  | `48314 <https:////gerrit.fd.io/r/c/vpp/+/48314>`_ [VECr 0]: session: notify ct producers waiting for space
  | `48493 <https:////gerrit.fd.io/r/c/vpp/+/48493>`_ [VECr 0]: session: add transport TX stopped notification
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 21]: build: Changes in makefiles to enabe build on FreeBSD

snort: **Damjan Marion** <dmarion@0xa5.net>
  | `48569 <https:////gerrit.fd.io/r/c/vpp/+/48569>`_ [VECr 0]: snort: fix format arguments and ignored errors

spdk: **Jerome Tollet** <jtollet@cisco.com>
  | `47384 <https:////gerrit.fd.io/r/c/vpp/+/47384>`_ [VECr 26]: spdk: remove obsolete RX prototype state
  | `46736 <https:////gerrit.fd.io/r/c/vpp/+/46736>`_ [VECr 26]: spdk: consume fifo-backed deferred rx batches

svm: **Dave Barach** <vpp@barachs.net>
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 15]: api: Modify shared memory handling to support FreeBSD

tests: **Klement Sekera** <ksekera@netgate.com>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `48556 <https:////gerrit.fd.io/r/c/vpp/+/48556>`_ [VECr 0]: fib: keep drop state of paths when copying
  | `48557 <https:////gerrit.fd.io/r/c/vpp/+/48557>`_ [VECr 0]: linux-cp: flush link routes in all IPv4 tables
  | `48151 <https:////gerrit.fd.io/r/c/vpp/+/48151>`_ [VECr 0]: linux-cp: copy gratuitous ARP requests to host
  | `48464 <https:////gerrit.fd.io/r/c/vpp/+/48464>`_ [VECr 1]: ip: parse table ids as unsigned in CLI commands
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 1]: pppoeclient: add PPPoE client plugin
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 2]: nat: select dynamic translation by source prefix
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 2]: linux-cp: remove the routes of a deleted nexthop object
  | `47816 <https:////gerrit.fd.io/r/c/vpp/+/47816>`_ [VECr 2]: linux-cp: test routes that use nexthop objects
  | `47894 <https:////gerrit.fd.io/r/c/vpp/+/47894>`_ [VECr 2]: sfdp: per-tenant pre-filter for new sessions
  | `47476 <https:////gerrit.fd.io/r/c/vpp/+/47476>`_ [VECr 2]: mss_clamp: reset interface state on interface delete
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 3]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 3]: cnat: skip session allocation on unmatched ICMP error packets
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 3]: pnat: add opt-in per-binding metrics
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 3]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 3]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 4]: nat: add opt-in per-host counters to nat44-ed
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 4]: cnat: add bidirectional VIP/backend L3 counters and metrics config API
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 4]: cnat: add weighted Maglev, graceful backend drain and lockless port retry
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 4]: cnat: add VRF-aware v2 translation API and cross-VRF load balancing
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 4]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `48330 <https:////gerrit.fd.io/r/c/vpp/+/48330>`_ [VECr 5]: cnat: delete only a fib's own snat policy
  | `48329 <https:////gerrit.fd.io/r/c/vpp/+/48329>`_ [VECr 5]: cnat: clear default snat policy on delete
  | `48237 <https:////gerrit.fd.io/r/c/vpp/+/48237>`_ [VECr 5]: tests: probe ipv6 readiness in vm tests
  | `48194 <https:////gerrit.fd.io/r/c/vpp/+/48194>`_ [VECr 6]: tests: overlap af_xdp veth settling
  | `48293 <https:////gerrit.fd.io/r/c/vpp/+/48293>`_ [VECr 6]: tests: wait for the dead API client to be reaped
  | `48236 <https:////gerrit.fd.io/r/c/vpp/+/48236>`_ [VECr 6]: nsim: check scheduled and actual release times
  | `48271 <https:////gerrit.fd.io/r/c/vpp/+/48271>`_ [VECr 6]: tests: reuse input pcaps in punt tests
  | `48270 <https:////gerrit.fd.io/r/c/vpp/+/48270>`_ [VECr 6]: tests: reuse input pcaps in mgre tests
  | `48188 <https:////gerrit.fd.io/r/c/vpp/+/48188>`_ [VECr 6]: tests: wait for the iperf server socket
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 7]: linux-cp: force the netlink socket's receive buffer size
  | `48238 <https:////gerrit.fd.io/r/c/vpp/+/48238>`_ [VECr 7]: tests: remove the fixed delay before each test
  | `48214 <https:////gerrit.fd.io/r/c/vpp/+/48214>`_ [VECr 7]: tests: shorten cli api timeout fixtures
  | `48211 <https:////gerrit.fd.io/r/c/vpp/+/48211>`_ [VECr 7]: tests: run igmp host query timers on the vpp clock
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 7]: dhcp: bound client option parsing to the packet
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 7]: abf: clear stale flow hash left by reassembly
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 9]: linux-cp: open the default netns by name when opening netlink sockets
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 9]: ip: move IPv6 specials when binding an enabled interface
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 9]: linux-cp: replace a route's paths when a resync re-adds it
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 10]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 10]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 10]: bfd: reflect S-BFD requests sent over MPLS paths
  | `48029 <https:////gerrit.fd.io/r/c/vpp/+/48029>`_ [VECr 10]: tests: make QEMU interface API timeout configurable
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 12]: fib: make popular path-list transition a one-shot
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 13]: pppoe: fix local mac of session on sub-interface
  | `47991 <https:////gerrit.fd.io/r/c/vpp/+/47991>`_ [VECr 13]: pppoe: fix message id of session details
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 14]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 14]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 15]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 15]: fib: populate the glean on source reactivation
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 15]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 15]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 17]: af_packet: set ip4 checksum offload flag
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 18]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 21]: crypto: retain contexts until asynchronous work completes
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 22]: papi: read stats scalars and gauges when they are accessed
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 23]: af_packet: fix polling queue count on new queues
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 24]: urpf: don't crash deleting a table with urpf-accept entries
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 24]: ip6-nd: make Neighbor Advertisement punting configurable
  | `47512 <https:////gerrit.fd.io/r/c/vpp/+/47512>`_ [VECr 26]: ipip: fix test assertions
  | `47513 <https:////gerrit.fd.io/r/c/vpp/+/47513>`_ [VECr 26]: tests: fix mtu test assertions

unittest: **Dave Barach** <vpp@barachs.net>, **Florin Coras** <florin.coras@gmail.com>
  | `48232 <https:////gerrit.fd.io/r/c/vpp/+/48232>`_ [VECr 7]: unittest: cut overhead in the bihash thread test
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 14]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 21]: crypto: retain contexts until asynchronous work completes
  | `47450 <https:////gerrit.fd.io/r/c/vpp/+/47450>`_ [VECr 28]: rdma: add cloned TX packet probe

urpf: **Neale Ranns** <neale.ranns@gmail.com>
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 24]: urpf: don't crash deleting a table with urpf-accept entries

vapi: **Ole Troan** <otroan@employees.org>
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 23]: vapi: Incorrect handling EAGAIN on unix domain socket transport

vcl: **Florin Coras** <florin.coras@gmail.com>
  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [VECr 0]: misc: patch to test CI infra

vlib: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `47205 <https:////gerrit.fd.io/r/c/vpp/+/47205>`_ [VECr 6]: vlib: avoid null pointer arithmetic in main walk
  | `47823 <https:////gerrit.fd.io/r/c/vpp/+/47823>`_ [VECr 17]: vlib: align trace data to cache line
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 21]: build: Changes in makefiles to enabe build on FreeBSD

vnet: **Damjan Marion** <dmarion@0xa5.net>
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 10]: bfd: document the S-BFD reflector
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 10]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 10]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 10]: bfd: reflect S-BFD requests sent over MPLS paths

vperf: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>, **Dave Wallace** <dwallacelf@gmail.com>
  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VECr 0]: http: add 100 Continue support
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 21]: build: Changes in makefiles to enabe build on FreeBSD

vpp: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48618 <https:////gerrit.fd.io/r/c/vpp/+/48618>`_ [VECr 0]: vpp: fix unformat of the prometheus exporter port

vppinfra: **Dave Barach** <vpp@barachs.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 21]: build: Changes in makefiles to enabe build on FreeBSD

vxlan: **Steven Luong** <sluong@cisco.com>
  | `47322 <https:////gerrit.fd.io/r/c/vpp/+/47322>`_ [VECr 24]: vxlan: check available headroom

wireguard: **Artem Glazychev** <glazychev@mts.ru>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 21]: crypto: retain contexts until asynchronous work completes

Authors:
--------
**Please rebase and fix verification failures on these gerrit changes.**

**Akeel Ali** <akeelapi@gmail.com>:

  | `45686 <https:////gerrit.fd.io/r/c/vpp/+/45686>`_ [Vec 171]: ip_validate: new plugin to drop packets with invalid addresses

**Akos Orban** <orbanakos2001@gmail.com>:

  | `44995 <https:////gerrit.fd.io/r/c/vpp/+/44995>`_ [VEc 30]: cnat: fix show cnat client showing invalid for client id
  | `45001 <https:////gerrit.fd.io/r/c/vpp/+/45001>`_ [veC 31]: cnat: fix show cnat translation for specific translation id

**Alexander Chernavin** <chernavin@mts.ru>:

  | `46481 <https:////gerrit.fd.io/r/c/vpp/+/46481>`_ [VeC 86]: acl: add callback hooks for list add/del

**Andrey Vasilevsky** <anvanster@gmail.com>:

  | `46487 <https:////gerrit.fd.io/r/c/vpp/+/46487>`_ [VeC 63]: nat: look up address-only static mappings with protocol 0

**Anil Kainikara** <anilkumar911@gmail.com>:

  | `46256 <https:////gerrit.fd.io/r/c/vpp/+/46256>`_ [vec 140]: crypto: openssl - check ctx alloc/init in key-add

**Anton Blazhko** <ablazhko@cisco.com>:

  | `45808 <https:////gerrit.fd.io/r/c/vpp/+/45808>`_ [Vec 57]: devices: Convert PIPE to plugin

**Aritra Basu** <aritrbas@cisco.com>:

  | `44350 <https:////gerrit.fd.io/r/c/vpp/+/44350>`_ [VEc 22]: ip6-nd: fix unicast NA handling in ND proxy
  | `46530 <https:////gerrit.fd.io/r/c/vpp/+/46530>`_ [VeC 105]: gha: skip build/test verify jobs for docs-only changes
  | `45705 <https:////gerrit.fd.io/r/c/vpp/+/45705>`_ [Vec 149]: kube-test: support CalicoVPP repo restructure (backward-compatible)
  | `46048 <https:////gerrit.fd.io/r/c/vpp/+/46048>`_ [VeC 156]: tcp: add TCP fast open support (RFC 7413)

**Benoît Ganne** <bganne@cisco.com>:

  | `46368 <https:////gerrit.fd.io/r/c/vpp/+/46368>`_ [VeC 128]: vppinfra: make vec_foreach_pointer empty-safe
  | `46117 <https:////gerrit.fd.io/r/c/vpp/+/46117>`_ [VeC 164]: vppapigen: fix vppapigen depfile without imports
  | `46087 <https:////gerrit.fd.io/r/c/vpp/+/46087>`_ [VeC 164]: cnat: wait for cnat scanner session cleanup

**Damjan Marion** <dmarion@0xa5.net>:

  | `48577 <https:////gerrit.fd.io/r/c/vpp/+/48577>`_ [vEC 0]: af_xdp: fix format arguments and ignored errors
  | `48613 <https:////gerrit.fd.io/r/c/vpp/+/48613>`_ [vEC 0]: mactime: free the device name of the create message
  | `48611 <https:////gerrit.fd.io/r/c/vpp/+/48611>`_ [vEC 0]: arping: return the error of the API hookup
  | `48608 <https:////gerrit.fd.io/r/c/vpp/+/48608>`_ [vEC 0]: lacp: fix leaks and ignored errors
  | `48576 <https:////gerrit.fd.io/r/c/vpp/+/48576>`_ [vEC 0]: vat: fix format arguments and leaks
  | `48435 <https:////gerrit.fd.io/r/c/vpp/+/48435>`_ [vEC 0]: clang-vpp-plugin: add and integrate clang AST plugin

**Dennis Lanov** <dennis.lanov@gmail.com>:

  | `46270 <https:////gerrit.fd.io/r/c/vpp/+/46270>`_ [VeC 141]: acl: correct interface command help

**Denys Haryachyy** <garyachy@gmail.com>:

  | `47058 <https:////gerrit.fd.io/r/c/vpp/+/47058>`_ [VeC 48]: acl: stop counting hash hits in a shared per-entry field

**G. Paul Ziemba** <pz-vpp-dev@ziemba.us>:

  | `46728 <https:////gerrit.fd.io/r/c/vpp/+/46728>`_ [VeC 36]: ipsec: IPTFS (RFC 9347) unit tests
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VeC 37]: ipsec: IPTFS (RFC 9347)
  | `45510 <https:////gerrit.fd.io/r/c/vpp/+/45510>`_ [veC 89]: crypto: add op tracing capability
  | `45699 <https:////gerrit.fd.io/r/c/vpp/+/45699>`_ [VeC 118]: dpdk: buffer bug fixes

**Gopalakrishnan Subramani** <gsubramani@idirect.net>:

  | `47023 <https:////gerrit.fd.io/r/c/vpp/+/47023>`_ [veC 55]: igmp: set proxy mfib Accept on host and Forward on router

**GregMiller** <greg@gregmiller.co.za>:

  | `46129 <https:////gerrit.fd.io/r/c/vpp/+/46129>`_ [VeC 163]: pppoe: native per-session rx policing in pppoe-decap node
  | `46125 <https:////gerrit.fd.io/r/c/vpp/+/46125>`_ [VeC 163]: pppoe: add combined subscriber session provisioning API

**Hadi Rayan Al-Sandid** <halsandi@cisco.com>:

  | `44803 <https:////gerrit.fd.io/r/c/vpp/+/44803>`_ [Vec 58]: sfdp: add sfdp-session-stats service
  | `46588 <https:////gerrit.fd.io/r/c/vpp/+/46588>`_ [veC 94]: sfdp_services: various sfdp nat improvements
  | `44847 <https:////gerrit.fd.io/r/c/vpp/+/44847>`_ [VeC 155]: sfdp: modify tenant_index type from u16 to u32
  | `45964 <https:////gerrit.fd.io/r/c/vpp/+/45964>`_ [VeC 162]: flow: add parameter to pre-allocate global pool
  | `45481 <https:////gerrit.fd.io/r/c/vpp/+/45481>`_ [veC 162]: flow: add action VNET_FLOW_ACTION_STEER_TO_PORT
  | `45637 <https:////gerrit.fd.io/r/c/vpp/+/45637>`_ [VeC 162]: dpdk: add support for VNET_FLOW_ACTION_AGE action
  | `45633 <https:////gerrit.fd.io/r/c/vpp/+/45633>`_ [veC 162]: dpdk: add support for represented port action
  | `45482 <https:////gerrit.fd.io/r/c/vpp/+/45482>`_ [Vec 163]: sfdp: add verdict-testbench service
  | `46043 <https:////gerrit.fd.io/r/c/vpp/+/46043>`_ [VeC 163]: flow: add APIs to support new flow actions
  | `45636 <https:////gerrit.fd.io/r/c/vpp/+/45636>`_ [VeC 163]: flow: add flow aging support
  | `45635 <https:////gerrit.fd.io/r/c/vpp/+/45635>`_ [VeC 175]: dpdk: add support for VNET_FLOW_ACTION_COUNT
  | `45634 <https:////gerrit.fd.io/r/c/vpp/+/45634>`_ [VeC 175]: flow: implement VNET_FLOW_ACTION_COUNT operation
  | `45938 <https:////gerrit.fd.io/r/c/vpp/+/45938>`_ [Vec 178]: tracepath: minor refactoring to code

**Hanataba Azaka** <northern.snow.x@gmail.com>:

  | `46041 <https:////gerrit.fd.io/r/c/vpp/+/46041>`_ [Vec 34]: cnat: make session scanner budget configurable

**Hedi Bouattour** <hedibouattour2010@gmail.com>:

  | `46147 <https:////gerrit.fd.io/r/c/vpp/+/46147>`_ [Vec 160]: npol: support prednat policies
  | `45914 <https:////gerrit.fd.io/r/c/vpp/+/45914>`_ [Vec 164]: cnat: preallocate ts_pools to eliminate reader locks on timestamp get

**Janik** <janik.haag@imc.com>:

  | `46122 <https:////gerrit.fd.io/r/c/vpp/+/46122>`_ [Vec 135]: build: fix make install-deps for fedora targets
  | `46123 <https:////gerrit.fd.io/r/c/vpp/+/46123>`_ [VeC 164]: vcl: add regression test for nonblocking connect()
  | `46124 <https:////gerrit.fd.io/r/c/vpp/+/46124>`_ [VeC 164]: vcl: add regression test for ignorable flags
  | `46121 <https:////gerrit.fd.io/r/c/vpp/+/46121>`_ [VeC 164]: sasc: fix gcc uninitialized warning

**Jerome Tollet** <jtollet@cisco.com>:

  | `47874 <https:////gerrit.fd.io/r/c/vpp/+/47874>`_ [vEc 0]: spdk: allow explicit nvme pci attach via vfio
  | `48291 <https:////gerrit.fd.io/r/c/vpp/+/48291>`_ [VEc 0]: hs-test: overlap http request-line split tests
  | `48215 <https:////gerrit.fd.io/r/c/vpp/+/48215>`_ [vEC 7]: tests: wait for ikev2 dead peer cleanup
  | `47270 <https:////gerrit.fd.io/r/c/vpp/+/47270>`_ [VeC 39]: build: refresh optional SPDK upstream snapshot

**Jiajun Liang** <3138947285@qq.com>:

  | `47281 <https:////gerrit.fd.io/r/c/vpp/+/47281>`_ [VeC 37]: dhcp: fix PD client crash without link-local

**Jianquan Ye** <jianquanye@microsoft.com>:

  | `45864 <https:////gerrit.fd.io/r/c/vpp/+/45864>`_ [Vec 176]: ip bonding hash: inner-aware flow hash (opt-in)

**Kai Ji** <kai.ji@intel.com>:

  | `48127 <https:////gerrit.fd.io/r/c/vpp/+/48127>`_ [vEC 0]: dpdk: fix physmem CLI and hugepage helper export
  | `48123 <https:////gerrit.fd.io/r/c/vpp/+/48123>`_ [vEC 0]: dpdk: bump dependency build to DPDK 26.11
  | `48124 <https:////gerrit.fd.io/r/c/vpp/+/48124>`_ [vEC 0]: dpdk: migrate buffer DMA mapping to device APIs
  | `48125 <https:////gerrit.fd.io/r/c/vpp/+/48125>`_ [vEC 0]: dpdk: fix cryptodev initialization and QAT linkage
  | `46925 <https:////gerrit.fd.io/r/c/vpp/+/46925>`_ [Vec 36]: crypto: fix engine registration and async dispatch
  | `46926 <https:////gerrit.fd.io/r/c/vpp/+/46926>`_ [VeC 59]: dpdk: fix QAT cryptodev AEAD sessions
  | `46927 <https:////gerrit.fd.io/r/c/vpp/+/46927>`_ [VeC 64]: crypto: fix fixed-tag AEAD validation

**Keith Spinney** <kspinney@cisco.com>:

  | `46525 <https:////gerrit.fd.io/r/c/vpp/+/46525>`_ [Vec 58]: fib: barrier-protect fib_path_list_destroy()

**Klement Sekera** <ksekera@netgate.com>:

  | `47383 <https:////gerrit.fd.io/r/c/vpp/+/47383>`_ [VeC 33]: ip: fix IPv6 SVR total payload length
  | `45470 <https:////gerrit.fd.io/r/c/vpp/+/45470>`_ [VeC 36]: vppinfra: add cast to prevent warning
  | `46963 <https:////gerrit.fd.io/r/c/vpp/+/46963>`_ [VeC 43]: tests: fix fragment_rfc791/fragment_rfc8200 bugs
  | `47177 <https:////gerrit.fd.io/r/c/vpp/+/47177>`_ [VeC 45]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47172 <https:////gerrit.fd.io/r/c/vpp/+/47172>`_ [VeC 47]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47173 <https:////gerrit.fd.io/r/c/vpp/+/47173>`_ [VeC 47]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47020 <https:////gerrit.fd.io/r/c/vpp/+/47020>`_ [VeC 55]: tests: skip parameterized_class base classes in discovery
  | `46789 <https:////gerrit.fd.io/r/c/vpp/+/46789>`_ [veC 55]: test: wait for handoff queues to drain before reading a capture
  | `46995 <https:////gerrit.fd.io/r/c/vpp/+/46995>`_ [VeC 55]: tests: improve return type consistency
  | `46788 <https:////gerrit.fd.io/r/c/vpp/+/46788>`_ [VeC 80]: vlib: add show handoff pending CLI
  | `46013 <https:////gerrit.fd.io/r/c/vpp/+/46013>`_ [VeC 142]: build: include GNUInstallDirs in VPPConfig
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VeC 142]: api: add build-time python stub generation via vppapigen

**Lannar Dean** <ldd@rgnets.com>:

  | `48541 <https:////gerrit.fd.io/r/c/vpp/+/48541>`_ [vEC 0]: dhcp: remove option 82 from replies relayed to the client

**Longxiang Lyu** <lolv@microsoft.com>:

  | `45685 <https:////gerrit.fd.io/r/c/vpp/+/45685>`_ [Vec 175]: ipip: add p2ap ipip tunnel
  | `45898 <https:////gerrit.fd.io/r/c/vpp/+/45898>`_ [Vec 175]: ip: add 'no-class-e-drop' startup config option to suppress class E drop route

**Matus Fabian** <mfabianlf@pm.me>:

  | `46579 <https:////gerrit.fd.io/r/c/vpp/+/46579>`_ [vEC 1]: misc: patch to test maketest action timeout

**Maxim Evdokimov** <lonsdevil@gmail.com>:

  | `47200 <https:////gerrit.fd.io/r/c/vpp/+/47200>`_ [VeC 41]: dpdk: fix clib file descriptor leak on admin down

**Maxime Peim** <maxime.peim@gmail.com>:

  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [VEc 1]: dpdk: support async flow offload
  | `47701 <https:////gerrit.fd.io/r/c/vpp/+/47701>`_ [vEC 7]: tests: avoid preexec callbacks when pinning iperf

**Micha? Czerwonka** <mczka.mczka@gmail.com>:

  | `46900 <https:////gerrit.fd.io/r/c/vpp/+/46900>`_ [VeC 63]: vpp: vpp/vnet/main.c fix parsing vpp option and improve description of usage

**Mohammad Mahdi Nemati Haravani** <nemati.mahdi255@gmail.com>:

  | `44303 <https:////gerrit.fd.io/r/c/vpp/+/44303>`_ [VEc 29]: build: fix vpp-ext-deps install and clean paths

**Mohammed HAWARI** <momohawari@gmail.com>:

  | `42343 <https:////gerrit.fd.io/r/c/vpp/+/42343>`_ [VeC 104]: vcl: LDP default to regular option

**Mohsin Kazmi** <sykazmi@cisco.com>:

  | `42886 <https:////gerrit.fd.io/r/c/vpp/+/42886>`_ [Vec 108]: ipip: fix support for ipip6o6 from linux tunnel

**Mykyta Demusenko** <mdemusen@cisco.com>:

  | `46625 <https:////gerrit.fd.io/r/c/vpp/+/46625>`_ [VeC 85]: teib: move the TEIB implementation to a plugin
  | `46602 <https:////gerrit.fd.io/r/c/vpp/+/46602>`_ [Vec 85]: teib: narrow the C API and add a vnet-owned service boundary
  | `46724 <https:////gerrit.fd.io/r/c/vpp/+/46724>`_ [Vec 85]: teib: add tests for the TEIB API

**Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>:

  | `45099 <https:////gerrit.fd.io/r/c/vpp/+/45099>`_ [VEc 22]: ip6-nd: add all-dst mode to ND mirror proxy

**Ole Troan** <otroan@employees.org>:

  | `46511 <https:////gerrit.fd.io/r/c/vpp/+/46511>`_ [vEC 22]: stats: add directory command to vpp_get_stats
  | `46920 <https:////gerrit.fd.io/r/c/vpp/+/46920>`_ [VEc 28]: ip: stop forwarding the Ethernet trailer
  | `46434 <https:////gerrit.fd.io/r/c/vpp/+/46434>`_ [VeC 117]: vlib: fix log2 histogram overflow bin writing past the bin vector
  | `46380 <https:////gerrit.fd.io/r/c/vpp/+/46380>`_ [Vec 125]: vppapigen: fix unaligned access to packed messages

**Omer Dashti** <odashti@teridion.com>:

  | `47402 <https:////gerrit.fd.io/r/c/vpp/+/47402>`_ [VeC 31]: fib: fix stale importer pointer in attached-export walk

**Onong Tayeng** <onong.tayeng@gmail.com>:

  | `46753 <https:////gerrit.fd.io/r/c/vpp/+/46753>`_ [VEc 30]: cnat: prevent SNAT policy aliasing across FIBs
  | `46726 <https:////gerrit.fd.io/r/c/vpp/+/46726>`_ [Vec 71]: cnat: clear stale default SNAT policy pointer
  | `46752 <https:////gerrit.fd.io/r/c/vpp/+/46752>`_ [Vec 79]: cnat: update cnat plugin documentation
  | `46471 <https:////gerrit.fd.io/r/c/vpp/+/46471>`_ [Vec 83]: cnat: improve flow statistics and error coverage

**Pavlo Piatakov** <ppiatako@cisco.com>:

  | `47273 <https:////gerrit.fd.io/r/c/vpp/+/47273>`_ [VeC 37]: ip-neighbor: add neighbour table event counters
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VeC 85]: cnat: do not count unsupported IP protocols as session alloc failure

**Peter Morrow** <pdmorrow@gmail.com>:

  | `46954 <https:////gerrit.fd.io/r/c/vpp/+/46954>`_ [Vec 52]: vlib: leave a MANA VF down when taking its netvsc device
  | `46953 <https:////gerrit.fd.io/r/c/vpp/+/46953>`_ [VeC 55]: dpdk: recognise the the MANA VF as a bifurcated device

**Pierre Pfister** <pierre@meter.com>:

  | `46858 <https:////gerrit.fd.io/r/c/vpp/+/46858>`_ [vEC 13]: vlib: resume a process once per suspension

**Poornima Kandhade** <poornika@cisco.com>:

  | `46424 <https:////gerrit.fd.io/r/c/vpp/+/46424>`_ [vEC 20]: sfdp: add lifecycle records to session stats ring

**Qi Zhang** <zzqqqqwq77@gmail.com>:

  | `46458 <https:////gerrit.fd.io/r/c/vpp/+/46458>`_ [veC 95]: vlib: detect freed buffer‑chain on node dispatch for double‑free debug
  | `46643 <https:////gerrit.fd.io/r/c/vpp/+/46643>`_ [veC 95]: vnet: fix double-free in bcast fragment reassembly

**Ram Subramanian** <ram@meter.com>:

  | `46442 <https:////gerrit.fd.io/r/c/vpp/+/46442>`_ [VeC 69]: vnet: install missing vnet headers

**Robert Shearman** <robertshearman@gmail.com>:

  | `45957 <https:////gerrit.fd.io/r/c/vpp/+/45957>`_ [VEc 25]: vlib: ASAN-poison unallocated buffers
  | `45955 <https:////gerrit.fd.io/r/c/vpp/+/45955>`_ [VeC 40]: ip: fix adjacent packet overwrite with ip frags
  | `45954 <https:////gerrit.fd.io/r/c/vpp/+/45954>`_ [VeC 40]: ip: fix adjacent packet overwrite with ip6 frags
  | `46051 <https:////gerrit.fd.io/r/c/vpp/+/46051>`_ [VeC 40]: ip: fix punt socket rx when multiple FDs are ready
  | `44551 <https:////gerrit.fd.io/r/c/vpp/+/44551>`_ [VeC 50]: vppapigen: fix inconsistency in paths JSON
  | `46050 <https:////gerrit.fd.io/r/c/vpp/+/46050>`_ [VeC 72]: ip: fix ip mroute bulk insertion CLI for certain inputs
  | `46019 <https:////gerrit.fd.io/r/c/vpp/+/46019>`_ [vec 130]: misc: fix potential OOB read during flow hash calculations

**Ruben Herold** <ruben@puettmann.net>:

  | `47276 <https:////gerrit.fd.io/r/c/vpp/+/47276>`_ [VEc 7]: arp: fix reply for local address with adj-fib

**Ryan Wolfe** <rnwolfe@google.com>:

  | `46492 <https:////gerrit.fd.io/r/c/vpp/+/46492>`_ [VeC 45]: linux-cp: don't copy an unknown link speed to the host tap

**Samuel Benko** <sbenko@cisco.com>:

  | `45765 <https:////gerrit.fd.io/r/c/vpp/+/45765>`_ [VeC 162]: tls: propagate verify config for dtls

**Sergiy Bachynskyy** <sbachyns@cisco.com>:

  | `46206 <https:////gerrit.fd.io/r/c/vpp/+/46206>`_ [VeC 148]: ipfix: move to a plugin

**Shuzo Ichiyoshi** <deadcafe.beef@gmail.com>:

  | `46180 <https:////gerrit.fd.io/r/c/vpp/+/46180>`_ [VeC 120]: session: check event collector lookups
  | `46355 <https:////gerrit.fd.io/r/c/vpp/+/46355>`_ [VeC 128]: ip: fix fragmentation with negative buffer offset
  | `46178 <https:////gerrit.fd.io/r/c/vpp/+/46178>`_ [VeC 128]: session: validate app for async connect RPC
  | `46352 <https:////gerrit.fd.io/r/c/vpp/+/46352>`_ [VeC 130]: vppinfra: serialize VM map page size lookup
  | `46341 <https:////gerrit.fd.io/r/c/vpp/+/46341>`_ [VeC 132]: hsa: make TLS client CLI MP-safe
  | `46311 <https:////gerrit.fd.io/r/c/vpp/+/46311>`_ [VeC 134]: tcp: handle retransmitted SYN-ACK in TIME-WAIT

**Stanislav Zaikin** <zstaseg@gmail.com>:

  | `44249 <https:////gerrit.fd.io/r/c/vpp/+/44249>`_ [Vec 34]: fib: dump by src not only contributing routes
  | `47106 <https:////gerrit.fd.io/r/c/vpp/+/47106>`_ [Vec 35]: vnet: rewrite nodes to check available headroom

**Suresh Sundararaman** <suresh.serc@gmail.com>:

  | `47289 <https:////gerrit.fd.io/r/c/vpp/+/47289>`_ [vEC 9]: tests: add temporary core backtrace crash diagnostic
  | `46516 <https:////gerrit.fd.io/r/c/vpp/+/46516>`_ [vEC 9]: misc: surs patch to test CI infra
  | `46529 <https:////gerrit.fd.io/r/c/vpp/+/46529>`_ [VeC 105]: docs: Get the VPP Source

**Viacheslav Zakharchenko** <vzakharc@cisco.com>:

  | `45807 <https:////gerrit.fd.io/r/c/vpp/+/45807>`_ [Vec 141]: bfd: Introduce vppinfra/callback_data based vnet notifier for FIB/ADJ notifications
  | `45810 <https:////gerrit.fd.io/r/c/vpp/+/45810>`_ [Vec 142]: bfd: Extract to plugin

**Vladimir Lavor** <vlavor@cisco.com>:

  | `46268 <https:////gerrit.fd.io/r/c/vpp/+/46268>`_ [VeC 140]: vlib: expose error severity in stats segment

**Vladimir Ratnikov** <vratnikov@netgate.com>:

  | `45650 <https:////gerrit.fd.io/r/c/vpp/+/45650>`_ [VEc 3]: flowprobe: count based sampling support

**Vratko Polak** <vrpolak@cisco.com>:

  | `46703 <https:////gerrit.fd.io/r/c/vpp/+/46703>`_ [VeC 76]: buffers: make natural layout always default

**Wei Wang** <weiwa@cisco.com>:

  | `46085 <https:////gerrit.fd.io/r/c/vpp/+/46085>`_ [Vec 161]: tls: tls session resumption code and host stack tests

**Yang Liu** <numbksco@gmail.com>:

  | `46018 <https:////gerrit.fd.io/r/c/vpp/+/46018>`_ [Vec 153]: vppinfra: add loongarch64 architecture support

**Yuto Suzuki** <offside.items03@icloud.com>:

  | `45503 <https:////gerrit.fd.io/r/c/vpp/+/45503>`_ [VEc 10]: ip6-nd: update secondary RA prefixes for subnets
  | `45504 <https:////gerrit.fd.io/r/c/vpp/+/45504>`_ [VEc 10]: ip6-nd: support RDNSS option in IPv6 RA

**amodenko+sbg-github@cisco.com** <amodenko+sbg-github@cisco.com>:

  | `47919 <https:////gerrit.fd.io/r/c/vpp/+/47919>`_ [VEc 2]: vlib: preserve worker timers during node refork

**niklesh** <nikleshparshaboina@gmail.com>:

  | `45016 <https:////gerrit.fd.io/r/c/vpp/+/45016>`_ [vEC 2]: cnat: add scope_id to session key
  | `46546 <https:////gerrit.fd.io/r/c/vpp/+/46546>`_ [VeC 102]: vlib: re-base the timing wheel when arming an empty wheel

**steven luong** <sluong@cisco.com>:

  | `45756 <https:////gerrit.fd.io/r/c/vpp/+/45756>`_ [Vec 43]: vcl: fix crash when closing listener with pending accepts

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
authors          143
maintainers      110
committers       3
abandoned        0
================ ===

