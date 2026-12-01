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
generated on Tuesday 2026-12-01, 17:20:04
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

  | `48193 <https:////gerrit.fd.io/r/c/vpp/+/48193>`_ [VECR 3]: tests: decouple network names from the test seed
  | `48260 <https:////gerrit.fd.io/r/c/vpp/+/48260>`_ [VECR 4]: tests: reuse ipv4 fib dumps for route assertions
  | `48263 <https:////gerrit.fd.io/r/c/vpp/+/48263>`_ [VECR 4]: tests: speed up uncolored packet hexdumps
  | `48261 <https:////gerrit.fd.io/r/c/vpp/+/48261>`_ [VECR 4]: tests: limit ci packet log expansion to failures
  | `48245 <https:////gerrit.fd.io/r/c/vpp/+/48245>`_ [VECR 4]: tests: avoid timed captures in synchronous esp
  | `48212 <https:////gerrit.fd.io/r/c/vpp/+/48212>`_ [VECR 4]: tests: check malformed ipv6 fragment rejection

Maintainers:
------------
| **Please review these gerrit changes.**

| **NOTE: Gerrit changes may be included under more than one feature based on the modified files regardless of the feature list included on the commit headline.**

abf: **Neale Ranns** <neale.ranns@gmail.com>
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 5]: abf: clear stale flow hash left by reassembly

acl: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `47511 <https:////gerrit.fd.io/r/c/vpp/+/47511>`_ [VECr 5]: acl: bound collision-list rescans on no-op split

adl: **Dave Barach** <vpp@barachs.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

af_packet: **N/A
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 15]: af_packet: set ip4 checksum offload flag
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 16]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 21]: af_packet: fix polling queue count on new queues
  | `47515 <https:////gerrit.fd.io/r/c/vpp/+/47515>`_ [VECr 24]: af_packet: restore 802.1ad tags with the correct TPID

af_xdp: **Benoît Ganne** <bganne@cisco.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

api: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `48426 <https:////gerrit.fd.io/r/c/vpp/+/48426>`_ [VECr 0]: api: get the API of one request message
  | `48427 <https:////gerrit.fd.io/r/c/vpp/+/48427>`_ [VECr 0]: api: keep the message table of the api socket
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 13]: api: Modify shared memory handling to support FreeBSD

arp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

arping: **Steven Luong** <sluong@cisco.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

bfd: **Klement Sekera** <ksekera@netgate.com>
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 8]: bfd: document the S-BFD reflector
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 8]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 8]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 8]: bfd: reflect S-BFD requests sent over MPLS paths

buffers: **Damjan Marion** <dmarion@0xa5.net>, **Dave Barach** <vpp@barachs.net>
  | `47321 <https:////gerrit.fd.io/r/c/vpp/+/47321>`_ [VECr 22]: vlib: add helper to check available headroom in vlib_buffer_t

build: **Damjan Marion** <dmarion@0xa5.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `48202 <https:////gerrit.fd.io/r/c/vpp/+/48202>`_ [VECr 5]: build: fetch matching ext deps in fdio ci
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 13]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 19]: build: Changes in makefiles to enabe build on FreeBSD

cdp: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

cnat: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 0]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 0]: cnat: skip session allocation on unmatched ICMP error packets
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 1]: cnat: add bidirectional VIP/backend L3 counters and metrics config API
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 1]: cnat: add weighted Maglev, graceful backend drain and lockless port retry
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 1]: cnat: add VRF-aware v2 translation API and cross-VRF load balancing
  | `48354 <https:////gerrit.fd.io/r/c/vpp/+/48354>`_ [VECr 1]: cnat: eliminate hot-path timestamp rwlock and add scanner budget
  | `48353 <https:////gerrit.fd.io/r/c/vpp/+/48353>`_ [VECr 1]: cnat: fix VRF client lifecycle, ICMPv6 PMTUD and session purge bugs
  | `48330 <https:////gerrit.fd.io/r/c/vpp/+/48330>`_ [VECr 2]: cnat: delete only a fib's own snat policy
  | `48329 <https:////gerrit.fd.io/r/c/vpp/+/48329>`_ [VECr 2]: cnat: clear default snat policy on delete

crypto: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 19]: crypto: retain contexts until asynchronous work completes

ct6: **Dave Barach** <vpp@barachs.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

dhcp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 5]: dhcp: bound client option parsing to the packet
  | `47868 <https:////gerrit.fd.io/r/c/vpp/+/47868>`_ [VECr 7]: dhcp: export DHCPv6 runtime state getters

dns: **Dave Barach** <vpp@barachs.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

docs: **Dave Wallace** <dwallacelf@gmail.com>
  | `47894 <https:////gerrit.fd.io/r/c/vpp/+/47894>`_ [VECr 0]: sfdp: per-tenant pre-filter for new sessions
  | `48213 <https:////gerrit.fd.io/r/c/vpp/+/48213>`_ [VECr 4]: tests: give declarative cli tests a unique name
  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [VECr 4]: dpdk: support async flow offload
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 7]: pppoeclient: add PPPoE client plugin
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 8]: bfd: document the S-BFD reflector
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 8]: bfd: add S-BFD reflector configuration
  | `46032 <https:////gerrit.fd.io/r/c/vpp/+/46032>`_ [VECr 12]: docs: document build-time VPP parameters
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 13]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 13]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 13]: rdma: add mlx5 dv tso support for raw packet tx
  | `46527 <https:////gerrit.fd.io/r/c/vpp/+/46527>`_ [VECr 25]: lb: add NAT6_NOPORT encap type

dpdk: **Damjan Marion** <dmarion@0xa5.net>, **Mohammed Hawari** <momohawari@gmail.com>
  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [VECr 4]: dpdk: support async flow offload
  | `46939 <https:////gerrit.fd.io/r/c/vpp/+/46939>`_ [VECr 5]: dpdk: don't leak chained mbufs when multi-seg is disabled
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 19]: build: Changes in makefiles to enabe build on FreeBSD
  | `45675 <https:////gerrit.fd.io/r/c/vpp/+/45675>`_ [VECr 21]: dpdk: log MFIB MAC replay tolerance at debug level
  | `47480 <https:////gerrit.fd.io/r/c/vpp/+/47480>`_ [VECr 24]: dpdk: fix alignment of rx and tx trace records

ebuild: **Dave Barach** <vpp@barachs.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 19]: build: Changes in makefiles to enabe build on FreeBSD

ethernet: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `47211 <https:////gerrit.fd.io/r/c/vpp/+/47211>`_ [VECr 4]: ethernet: compare unaligned MAC addresses

fib: **Neale Ranns** <neale.ranns@gmail.com>
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 6]: linux-cp: replace a route's paths when a resync re-adds it
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 10]: fib: make popular path-list transition a one-shot
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 12]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 12]: fib: populate the glean on source reactivation
  | `47402 <https:////gerrit.fd.io/r/c/vpp/+/47402>`_ [VECr 29]: fib: fix stale importer pointer in attached-export walk

flow: **Damjan Marion** <dmarion@0xa5.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 19]: build: Changes in makefiles to enabe build on FreeBSD

flowprobe: **Ole Troan** <otroan@employees.org>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

geneve: **community** vpp-dev@lists.fd.io
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

gtpu: **N/A
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

hs-test: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>
  | `48404 <https:////gerrit.fd.io/r/c/vpp/+/48404>`_ [VECr 0]: session: retry ct fifo allocs that fail in a found segment
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 13]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation

hsa: **Florin Coras** <florin.coras@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 19]: build: Changes in makefiles to enabe build on FreeBSD

http_static: **Dave Barach** <vpp@barachs.net>, **Florin Coras** <florin.coras@gmail.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

idpf: **Jeff Shaw** <jeffrey.b.shaw@intel.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

ikev2: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Filip Tehlar** <filip.tehlar@gmail.com>, **Benoît Ganne** <bganne@cisco.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `47656 <https:////gerrit.fd.io/r/c/vpp/+/47656>`_ [VECr 4]: ikev2: close a first Child SA the initiator cannot install
  | `47862 <https:////gerrit.fd.io/r/c/vpp/+/47862>`_ [VECr 13]: ikev2: add RFC 7427 digital signature authentication

interface: **Dave Barach** <vpp@barachs.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 6]: ip: move IPv6 specials when binding an enabled interface

ioam: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 11]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

ip6: **Neale Ranns** <neale.ranns@gmail.com>, **Jon Loeliger** <loeliger@gmail.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `47947 <https:////gerrit.fd.io/r/c/vpp/+/47947>`_ [VECr 7]: ip: fix IPv6 SVR total payload length
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 11]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47944 <https:////gerrit.fd.io/r/c/vpp/+/47944>`_ [VECr 11]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47945 <https:////gerrit.fd.io/r/c/vpp/+/47945>`_ [VECr 11]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47946 <https:////gerrit.fd.io/r/c/vpp/+/47946>`_ [VECr 12]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47808 <https:////gerrit.fd.io/r/c/vpp/+/47808>`_ [VECr 15]: ip6: keep the custom app error next across ICMP setup
  | `47445 <https:////gerrit.fd.io/r/c/vpp/+/47445>`_ [VECr 22]: ip6: fix show ip6-ll interface selector

ip6-nd: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 22]: ip6-nd: make Neighbor Advertisement punting configurable

ipsec: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `47809 <https:////gerrit.fd.io/r/c/vpp/+/47809>`_ [VECr 15]: ipsec: drop a malformed IPv6 AH packet in AH decrypt
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 19]: crypto: retain contexts until asynchronous work completes

l2: **Steven Luong** <sluong@cisco.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

lacp: **Steven Luong** <sluong@cisco.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

lb: **Pierre Pfister** <pierre@meter.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `46527 <https:////gerrit.fd.io/r/c/vpp/+/46527>`_ [VECr 25]: lb: add NAT6_NOPORT encap type
  | `46526 <https:////gerrit.fd.io/r/c/vpp/+/46526>`_ [VECr 25]: lb: fix NAT66 UDP/IPv6 checksum zero-fold

linux-cp: **Neale Ranns** <neale.ranns@gmail.com>, **Matthew Smith** <mgsmith@netgate.com>
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 4]: linux-cp: force the netlink socket's receive buffer size
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 6]: linux-cp: open the default netns by name when opening netlink sockets
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 6]: linux-cp: replace a route's paths when a resync re-adds it
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 12]: linux-cp: remove the routes of a deleted nexthop object
  | `47814 <https:////gerrit.fd.io/r/c/vpp/+/47814>`_ [VECr 12]: linux-cp: sync interface state when creating a pair

lisp: **Florin Coras** <florin.coras@gmail.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

lldp: **Klement Sekera** <ksekera@netgate.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

mactime: **Dave Barach** <vpp@barachs.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

mdata: **Dave Barach** <vpp@barachs.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

memif: **Damjan Marion** <dmarion@0xa5.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

misc: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 7]: pppoeclient: add PPPoE client plugin
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 13]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 13]: api: Modify shared memory handling to support FreeBSD
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 13]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 19]: build: Changes in makefiles to enabe build on FreeBSD
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 20]: vapi: Incorrect handling EAGAIN on unix domain socket transport

mss_clamp: **Miklos Tirpak** <miklos.tirpak@gmail.com>
  | `47476 <https:////gerrit.fd.io/r/c/vpp/+/47476>`_ [VECr 0]: mss_clamp: reset interface state on interface delete

nat: **Ole Troan** <otroan@employees.org>, **Filip Varga** <fivarga@cisco.com>, **Klement Sekera** <ksekera@netgate.com>
  | `48434 <https:////gerrit.fd.io/r/c/vpp/+/48434>`_ [VECr 0]: nat: release det44 maps with pool_put
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 0]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 1]: nat: add opt-in per-host counters to nat44-ed
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 1]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 5]: nat: select dynamic translation by source prefix
  | `47872 <https:////gerrit.fd.io/r/c/vpp/+/47872>`_ [VECr 13]: nat: seed nat64 port allocation at initialization

nsh: **N/A
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 11]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

nsim: **Dave Barach** <vpp@barachs.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

oddbuf: **Dave Barach** <vpp@barachs.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

papi: **Ole Troan** <otroan@employees.org>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `48235 <https:////gerrit.fd.io/r/c/vpp/+/48235>`_ [VECr 4]: papi: reuse the socket context header
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 19]: build: Changes in makefiles to enabe build on FreeBSD
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 20]: papi: read stats scalars and gauges when they are accessed
  | `47668 <https:////gerrit.fd.io/r/c/vpp/+/47668>`_ [VECr 20]: papi: derive the stats ring metadata stride

pg: **Dave Barach** <vpp@barachs.net>
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 12]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'

pnat: **Ole Troan** <otroan@employees.org>
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 0]: pnat: add opt-in per-binding metrics
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 0]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation

pppoe: **N/A
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 10]: pppoe: fix local mac of session on sub-interface
  | `47991 <https:////gerrit.fd.io/r/c/vpp/+/47991>`_ [VECr 10]: pppoe: fix message id of session details

pvti: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

quic: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Florin Coras** <florin.coras@gmail.com>
  | `46315 <https:////gerrit.fd.io/r/c/vpp/+/46315>`_ [VECr 0]: quic: quic_quicly add uso support

rdma: **Benoît Ganne** <bganne@cisco.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 13]: rdma: add mlx5 dv tso support for raw packet tx

rpm-packaging: **N/A
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

session: **Florin Coras** <florin.coras@gmail.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `48404 <https:////gerrit.fd.io/r/c/vpp/+/48404>`_ [VECr 0]: session: retry ct fifo allocs that fail in a found segment
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 19]: build: Changes in makefiles to enabe build on FreeBSD

sflow: **Pim van Pelt** <pim@ipng.nl>, **Neil McKee** <neil.mckee@inmon.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

spdk: **Jerome Tollet** <jtollet@cisco.com>
  | `47874 <https:////gerrit.fd.io/r/c/vpp/+/47874>`_ [VECr 4]: spdk: allow explicit nvme pci attach via vfio
  | `47384 <https:////gerrit.fd.io/r/c/vpp/+/47384>`_ [VECr 24]: spdk: remove obsolete RX prototype state
  | `46736 <https:////gerrit.fd.io/r/c/vpp/+/46736>`_ [VECr 24]: spdk: consume fifo-backed deferred rx batches

sr: **Ahmed Abdelsalam** <ahabdels@cisco.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

stn: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

svm: **Dave Barach** <vpp@barachs.net>
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 13]: api: Modify shared memory handling to support FreeBSD

tests: **Klement Sekera** <ksekera@netgate.com>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `47894 <https:////gerrit.fd.io/r/c/vpp/+/47894>`_ [VECr 0]: sfdp: per-tenant pre-filter for new sessions
  | `47476 <https:////gerrit.fd.io/r/c/vpp/+/47476>`_ [VECr 0]: mss_clamp: reset interface state on interface delete
  | `46579 <https:////gerrit.fd.io/r/c/vpp/+/46579>`_ [VECr 0]: misc: patch to test maketest action timeout
  | `48394 <https:////gerrit.fd.io/r/c/vpp/+/48394>`_ [VECr 0]: cnat: preserve UDP/IPv4 zero checksum through NAT
  | `48373 <https:////gerrit.fd.io/r/c/vpp/+/48373>`_ [VECr 0]: cnat: skip session allocation on unmatched ICMP error packets
  | `48374 <https:////gerrit.fd.io/r/c/vpp/+/48374>`_ [VECr 0]: pnat: add opt-in per-binding metrics
  | `48372 <https:////gerrit.fd.io/r/c/vpp/+/48372>`_ [VECr 0]: nat: enforce per-VRF session limits per FIB in nat44-ed
  | `48368 <https:////gerrit.fd.io/r/c/vpp/+/48368>`_ [VECr 0]: pnat: fix fragmented L4 checksum update and ICMPv4 error translation
  | `48362 <https:////gerrit.fd.io/r/c/vpp/+/48362>`_ [VECr 1]: nat: add opt-in per-host counters to nat44-ed
  | `48357 <https:////gerrit.fd.io/r/c/vpp/+/48357>`_ [VECr 1]: cnat: add bidirectional VIP/backend L3 counters and metrics config API
  | `48356 <https:////gerrit.fd.io/r/c/vpp/+/48356>`_ [VECr 1]: cnat: add weighted Maglev, graceful backend drain and lockless port retry
  | `48355 <https:////gerrit.fd.io/r/c/vpp/+/48355>`_ [VECr 1]: cnat: add VRF-aware v2 translation API and cross-VRF load balancing
  | `48352 <https:////gerrit.fd.io/r/c/vpp/+/48352>`_ [VECr 1]: nat: add per-VRF byte and session statseg counters to nat44-ed
  | `48330 <https:////gerrit.fd.io/r/c/vpp/+/48330>`_ [VECr 2]: cnat: delete only a fib's own snat policy
  | `48329 <https:////gerrit.fd.io/r/c/vpp/+/48329>`_ [VECr 2]: cnat: clear default snat policy on delete
  | `48237 <https:////gerrit.fd.io/r/c/vpp/+/48237>`_ [VECr 3]: tests: probe ipv6 readiness in vm tests
  | `48244 <https:////gerrit.fd.io/r/c/vpp/+/48244>`_ [VECr 3]: tests: wait for vperf tls, dtls and http listeners
  | `48194 <https:////gerrit.fd.io/r/c/vpp/+/48194>`_ [VECr 3]: tests: overlap af_xdp veth settling
  | `48239 <https:////gerrit.fd.io/r/c/vpp/+/48239>`_ [VECr 4]: tests: wait for vperf tcp listeners
  | `48293 <https:////gerrit.fd.io/r/c/vpp/+/48293>`_ [VECr 4]: tests: wait for the dead API client to be reaped
  | `48236 <https:////gerrit.fd.io/r/c/vpp/+/48236>`_ [VECr 4]: nsim: check scheduled and actual release times
  | `48271 <https:////gerrit.fd.io/r/c/vpp/+/48271>`_ [VECr 4]: tests: reuse input pcaps in punt tests
  | `48270 <https:////gerrit.fd.io/r/c/vpp/+/48270>`_ [VECr 4]: tests: reuse input pcaps in mgre tests
  | `47656 <https:////gerrit.fd.io/r/c/vpp/+/47656>`_ [VECr 4]: ikev2: close a first Child SA the initiator cannot install
  | `48188 <https:////gerrit.fd.io/r/c/vpp/+/48188>`_ [VECr 4]: tests: wait for the iperf server socket
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 4]: linux-cp: force the netlink socket's receive buffer size
  | `48238 <https:////gerrit.fd.io/r/c/vpp/+/48238>`_ [VECr 4]: tests: remove the fixed delay before each test
  | `48214 <https:////gerrit.fd.io/r/c/vpp/+/48214>`_ [VECr 4]: tests: shorten cli api timeout fixtures
  | `48211 <https:////gerrit.fd.io/r/c/vpp/+/48211>`_ [VECr 5]: tests: run igmp host query timers on the vpp clock
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 5]: dhcp: bound client option parsing to the packet
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 5]: nat: select dynamic translation by source prefix
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 5]: abf: clear stale flow hash left by reassembly
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 6]: linux-cp: open the default netns by name when opening netlink sockets
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 6]: ip: move IPv6 specials when binding an enabled interface
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 6]: linux-cp: replace a route's paths when a resync re-adds it
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 7]: pppoeclient: add PPPoE client plugin
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 8]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 8]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 8]: bfd: reflect S-BFD requests sent over MPLS paths
  | `48029 <https:////gerrit.fd.io/r/c/vpp/+/48029>`_ [VECr 8]: tests: make QEMU interface API timeout configurable
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 10]: fib: make popular path-list transition a one-shot
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 10]: pppoe: fix local mac of session on sub-interface
  | `47991 <https:////gerrit.fd.io/r/c/vpp/+/47991>`_ [VECr 10]: pppoe: fix message id of session details
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 11]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 12]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 12]: linux-cp: remove the routes of a deleted nexthop object
  | `47816 <https:////gerrit.fd.io/r/c/vpp/+/47816>`_ [VECr 12]: linux-cp: test routes that use nexthop objects
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 12]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 12]: fib: populate the glean on source reactivation
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 13]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47862 <https:////gerrit.fd.io/r/c/vpp/+/47862>`_ [VECr 13]: ikev2: add RFC 7427 digital signature authentication
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 13]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 15]: af_packet: set ip4 checksum offload flag
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 16]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 19]: crypto: retain contexts until asynchronous work completes
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 20]: papi: read stats scalars and gauges when they are accessed
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 21]: af_packet: fix polling queue count on new queues
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 21]: urpf: don't crash deleting a table with urpf-accept entries
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 22]: ip6-nd: make Neighbor Advertisement punting configurable
  | `47512 <https:////gerrit.fd.io/r/c/vpp/+/47512>`_ [VECr 24]: ipip: fix test assertions
  | `47513 <https:////gerrit.fd.io/r/c/vpp/+/47513>`_ [VECr 24]: tests: fix mtu test assertions
  | `46527 <https:////gerrit.fd.io/r/c/vpp/+/46527>`_ [VECr 25]: lb: add NAT6_NOPORT encap type

tls: **Florin Coras** <florin.coras@gmail.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

tm: **Venkata Ravichandra Mynidi** <vmynidi@marvell.com>, **Alok Mishra** <almishra@marvell.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

tracenode: **Maxime Peim** <maxime.peim@gmail.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

unittest: **Dave Barach** <vpp@barachs.net>, **Florin Coras** <florin.coras@gmail.com>
  | `48404 <https:////gerrit.fd.io/r/c/vpp/+/48404>`_ [VECr 0]: session: retry ct fifo allocs that fail in a found segment
  | `48232 <https:////gerrit.fd.io/r/c/vpp/+/48232>`_ [VECr 4]: unittest: cut overhead in the bihash thread test
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 11]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 19]: crypto: retain contexts until asynchronous work completes
  | `47450 <https:////gerrit.fd.io/r/c/vpp/+/47450>`_ [VECr 26]: rdma: add cloned TX packet probe
  | `47402 <https:////gerrit.fd.io/r/c/vpp/+/47402>`_ [VECr 29]: fib: fix stale importer pointer in attached-export walk

urpf: **Neale Ranns** <neale.ranns@gmail.com>
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 21]: urpf: don't crash deleting a table with urpf-accept entries

vapi: **Ole Troan** <otroan@employees.org>
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 20]: vapi: Incorrect handling EAGAIN on unix domain socket transport

vat: **Dave Barach** <vpp@barachs.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `48429 <https:////gerrit.fd.io/r/c/vpp/+/48429>`_ [VECr 0]: vat: send API messages without test plugins

vat2: **Ole Troan** <otroan@employees.org>
  | `47510 <https:////gerrit.fd.io/r/c/vpp/+/47510>`_ [VECr 5]: vat2: bound and fail-closed the JSON file read

vhost: **Steven Luong** <sluong@cisco.com>
  | `48422 <https:////gerrit.fd.io/r/c/vpp/+/48422>`_ [VECr 0]: vhost: start a vring on VHOST_USER_SET_VRING_KICK
  | `48423 <https:////gerrit.fd.io/r/c/vpp/+/48423>`_ [VECr 0]: vhost: unassign threads from stale tx queues
  | `48424 <https:////gerrit.fd.io/r/c/vpp/+/48424>`_ [VECr 0]: vhost: grow vrings on any vring setup message
  | `48425 <https:////gerrit.fd.io/r/c/vpp/+/48425>`_ [VECr 0]: vhost: resume a split vring from its used index
  | `48121 <https:////gerrit.fd.io/r/c/vpp/+/48121>`_ [VECr 0]: vhost: fix rx stall on a short first descriptor (split ring)
  | `48120 <https:////gerrit.fd.io/r/c/vpp/+/48120>`_ [VECr 4]: vhost: fix crash on invalid descriptor index (split ring)
  | `48119 <https:////gerrit.fd.io/r/c/vpp/+/48119>`_ [VECr 4]: vhost: fix guest memory region lookup on aarch64
  | `48118 <https:////gerrit.fd.io/r/c/vpp/+/48118>`_ [VECr 5]: vhost: fix crash on invalid descriptor length
  | `47736 <https:////gerrit.fd.io/r/c/vpp/+/47736>`_ [VECr 5]: vhost: fix crash on invalid rx offload metadata

vlib: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `47205 <https:////gerrit.fd.io/r/c/vpp/+/47205>`_ [VECr 4]: vlib: avoid null pointer arithmetic in main walk
  | `47823 <https:////gerrit.fd.io/r/c/vpp/+/47823>`_ [VECr 14]: vlib: align trace data to cache line
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 19]: build: Changes in makefiles to enabe build on FreeBSD

vmxnet3: **Steven Luong** <sluong@cisco.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

vnet: **Damjan Marion** <dmarion@0xa5.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 8]: bfd: add S-BFD reflector configuration

vperf: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>, **Dave Wallace** <dwallacelf@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 19]: build: Changes in makefiles to enabe build on FreeBSD

vpp: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

vppapigen: **Ole Troan** <otroan@employees.org>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins
  | `47253 <https:////gerrit.fd.io/r/c/vpp/+/47253>`_ [VECr 5]: vppapigen: support output plugins on Python 3.15

vppinfra: **Dave Barach** <vpp@barachs.net>
  | `47697 <https:////gerrit.fd.io/r/c/vpp/+/47697>`_ [VECr 4]: vppinfra: define the shifts of x86 u8x16_load_partial
  | `48262 <https:////gerrit.fd.io/r/c/vpp/+/48262>`_ [VECr 4]: vppinfra: fix undefined shifts in x86 u8x16_store_partial
  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [VECr 4]: dpdk: support async flow offload
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 19]: build: Changes in makefiles to enabe build on FreeBSD

vrrp: **Matthew Smith** <mgsmith@netgate.com>
  | `48430 <https:////gerrit.fd.io/r/c/vpp/+/48430>`_ [VECr 0]: misc: remove the API test plugins

vxlan: **Steven Luong** <sluong@cisco.com>
  | `47322 <https:////gerrit.fd.io/r/c/vpp/+/47322>`_ [VECr 22]: vxlan: check available headroom

wireguard: **Artem Glazychev** <glazychev@mts.ru>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 19]: crypto: retain contexts until asynchronous work completes

Authors:
--------
**Please rebase and fix verification failures on these gerrit changes.**

**Akeel Ali** <akeelapi@gmail.com>:

  | `45686 <https:////gerrit.fd.io/r/c/vpp/+/45686>`_ [Vec 168]: ip_validate: new plugin to drop packets with invalid addresses

**Akos Orban** <orbanakos2001@gmail.com>:

  | `44995 <https:////gerrit.fd.io/r/c/vpp/+/44995>`_ [VEc 28]: cnat: fix show cnat client showing invalid for client id
  | `45001 <https:////gerrit.fd.io/r/c/vpp/+/45001>`_ [vEC 28]: cnat: fix show cnat translation for specific translation id

**Alexander Chernavin** <chernavin@mts.ru>:

  | `43726 <https:////gerrit.fd.io/r/c/vpp/+/43726>`_ [VEc 1]: vhost: fix rxvq interrupts triggered because of race
  | `46481 <https:////gerrit.fd.io/r/c/vpp/+/46481>`_ [VeC 84]: acl: add callback hooks for list add/del

**Andrey Vasilevsky** <anvanster@gmail.com>:

  | `46487 <https:////gerrit.fd.io/r/c/vpp/+/46487>`_ [VeC 60]: nat: look up address-only static mappings with protocol 0

**Anil Kainikara** <anilkumar911@gmail.com>:

  | `46256 <https:////gerrit.fd.io/r/c/vpp/+/46256>`_ [vec 138]: crypto: openssl - check ctx alloc/init in key-add

**Anton Blazhko** <ablazhko@cisco.com>:

  | `45808 <https:////gerrit.fd.io/r/c/vpp/+/45808>`_ [Vec 55]: devices: Convert PIPE to plugin

**Anton Kondrachkov** <akondrach@mts.ru>:

  | `48151 <https:////gerrit.fd.io/r/c/vpp/+/48151>`_ [vEc 0]: linux-cp: copy gratuitous ARP requests to host

**Aritra Basu** <aritrbas@cisco.com>:

  | `44350 <https:////gerrit.fd.io/r/c/vpp/+/44350>`_ [VEc 20]: ip6-nd: fix unicast NA handling in ND proxy
  | `46530 <https:////gerrit.fd.io/r/c/vpp/+/46530>`_ [VeC 103]: gha: skip build/test verify jobs for docs-only changes
  | `45705 <https:////gerrit.fd.io/r/c/vpp/+/45705>`_ [Vec 146]: kube-test: support CalicoVPP repo restructure (backward-compatible)
  | `46048 <https:////gerrit.fd.io/r/c/vpp/+/46048>`_ [VeC 153]: tcp: add TCP fast open support (RFC 7413)

**Benoît Ganne** <bganne@cisco.com>:

  | `46368 <https:////gerrit.fd.io/r/c/vpp/+/46368>`_ [VeC 125]: vppinfra: make vec_foreach_pointer empty-safe
  | `46117 <https:////gerrit.fd.io/r/c/vpp/+/46117>`_ [VeC 162]: vppapigen: fix vppapigen depfile without imports
  | `46087 <https:////gerrit.fd.io/r/c/vpp/+/46087>`_ [VeC 162]: cnat: wait for cnat scanner session cleanup

**Damjan Marion** <dmarion@0xa5.net>:

  | `48428 <https:////gerrit.fd.io/r/c/vpp/+/48428>`_ [vEC 0]: api: make commands from API descriptors
  | `48431 <https:////gerrit.fd.io/r/c/vpp/+/48431>`_ [vEC 0]: dev: walk the drivers pool with pool_foreach

**Dave Wallace** <dwallacelf@gmail.com>:

  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [vEC 6]: misc: patch to test CI infra

**Dennis Lanov** <dennis.lanov@gmail.com>:

  | `46270 <https:////gerrit.fd.io/r/c/vpp/+/46270>`_ [VeC 138]: acl: correct interface command help

**Denys Haryachyy** <garyachy@gmail.com>:

  | `47058 <https:////gerrit.fd.io/r/c/vpp/+/47058>`_ [VeC 46]: acl: stop counting hash hits in a shared per-entry field

**Florin Coras** <florin.coras@gmail.com>:

  | `48313 <https:////gerrit.fd.io/r/c/vpp/+/48313>`_ [vEC 0]: session: keep ct notify if full requests armed

**G. Paul Ziemba** <pz-vpp-dev@ziemba.us>:

  | `46728 <https:////gerrit.fd.io/r/c/vpp/+/46728>`_ [VeC 34]: ipsec: IPTFS (RFC 9347) unit tests
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VeC 34]: ipsec: IPTFS (RFC 9347)
  | `45510 <https:////gerrit.fd.io/r/c/vpp/+/45510>`_ [veC 86]: crypto: add op tracing capability
  | `45699 <https:////gerrit.fd.io/r/c/vpp/+/45699>`_ [VeC 115]: dpdk: buffer bug fixes

**Gopalakrishnan Subramani** <gsubramani@idirect.net>:

  | `47023 <https:////gerrit.fd.io/r/c/vpp/+/47023>`_ [veC 53]: igmp: set proxy mfib Accept on host and Forward on router

**GregMiller** <greg@gregmiller.co.za>:

  | `46129 <https:////gerrit.fd.io/r/c/vpp/+/46129>`_ [VeC 161]: pppoe: native per-session rx policing in pppoe-decap node
  | `46125 <https:////gerrit.fd.io/r/c/vpp/+/46125>`_ [VeC 161]: pppoe: add combined subscriber session provisioning API

**Hadi Rayan Al-Sandid** <halsandi@cisco.com>:

  | `44803 <https:////gerrit.fd.io/r/c/vpp/+/44803>`_ [Vec 56]: sfdp: add sfdp-session-stats service
  | `46588 <https:////gerrit.fd.io/r/c/vpp/+/46588>`_ [veC 91]: sfdp_services: various sfdp nat improvements
  | `44847 <https:////gerrit.fd.io/r/c/vpp/+/44847>`_ [VeC 153]: sfdp: modify tenant_index type from u16 to u32
  | `45964 <https:////gerrit.fd.io/r/c/vpp/+/45964>`_ [VeC 160]: flow: add parameter to pre-allocate global pool
  | `45481 <https:////gerrit.fd.io/r/c/vpp/+/45481>`_ [veC 160]: flow: add action VNET_FLOW_ACTION_STEER_TO_PORT
  | `45637 <https:////gerrit.fd.io/r/c/vpp/+/45637>`_ [VeC 160]: dpdk: add support for VNET_FLOW_ACTION_AGE action
  | `45633 <https:////gerrit.fd.io/r/c/vpp/+/45633>`_ [veC 160]: dpdk: add support for represented port action
  | `45482 <https:////gerrit.fd.io/r/c/vpp/+/45482>`_ [Vec 161]: sfdp: add verdict-testbench service
  | `46043 <https:////gerrit.fd.io/r/c/vpp/+/46043>`_ [VeC 161]: flow: add APIs to support new flow actions
  | `45636 <https:////gerrit.fd.io/r/c/vpp/+/45636>`_ [VeC 161]: flow: add flow aging support
  | `45635 <https:////gerrit.fd.io/r/c/vpp/+/45635>`_ [VeC 173]: dpdk: add support for VNET_FLOW_ACTION_COUNT
  | `45634 <https:////gerrit.fd.io/r/c/vpp/+/45634>`_ [VeC 173]: flow: implement VNET_FLOW_ACTION_COUNT operation
  | `45938 <https:////gerrit.fd.io/r/c/vpp/+/45938>`_ [Vec 176]: tracepath: minor refactoring to code

**Hanataba Azaka** <northern.snow.x@gmail.com>:

  | `46041 <https:////gerrit.fd.io/r/c/vpp/+/46041>`_ [Vec 31]: cnat: make session scanner budget configurable

**Hedi Bouattour** <hedibouattour2010@gmail.com>:

  | `46147 <https:////gerrit.fd.io/r/c/vpp/+/46147>`_ [Vec 158]: npol: support prednat policies
  | `45914 <https:////gerrit.fd.io/r/c/vpp/+/45914>`_ [Vec 162]: cnat: preallocate ts_pools to eliminate reader locks on timestamp get

**Janik** <janik.haag@imc.com>:

  | `46122 <https:////gerrit.fd.io/r/c/vpp/+/46122>`_ [Vec 132]: build: fix make install-deps for fedora targets
  | `46123 <https:////gerrit.fd.io/r/c/vpp/+/46123>`_ [VeC 161]: vcl: add regression test for nonblocking connect()
  | `46124 <https:////gerrit.fd.io/r/c/vpp/+/46124>`_ [VeC 161]: vcl: add regression test for ignorable flags
  | `46121 <https:////gerrit.fd.io/r/c/vpp/+/46121>`_ [VeC 161]: sasc: fix gcc uninitialized warning

**Jerome Tollet** <jtollet@cisco.com>:

  | `48283 <https:////gerrit.fd.io/r/c/vpp/+/48283>`_ [VEc 0]: hs-test: wait for vcl listeners after restart
  | `48291 <https:////gerrit.fd.io/r/c/vpp/+/48291>`_ [VEc 0]: hs-test: overlap http request-line split tests
  | `48241 <https:////gerrit.fd.io/r/c/vpp/+/48241>`_ [vEC 4]: tests: wait for vperf cut-through listeners
  | `48215 <https:////gerrit.fd.io/r/c/vpp/+/48215>`_ [vEC 5]: tests: wait for ikev2 dead peer cleanup
  | `47270 <https:////gerrit.fd.io/r/c/vpp/+/47270>`_ [VeC 37]: build: refresh optional SPDK upstream snapshot

**Jiajun Liang** <3138947285@qq.com>:

  | `47281 <https:////gerrit.fd.io/r/c/vpp/+/47281>`_ [VeC 35]: dhcp: fix PD client crash without link-local

**Jianquan Ye** <jianquanye@microsoft.com>:

  | `45864 <https:////gerrit.fd.io/r/c/vpp/+/45864>`_ [Vec 174]: ip bonding hash: inner-aware flow hash (opt-in)

**Kai Ji** <kai.ji@intel.com>:

  | `46925 <https:////gerrit.fd.io/r/c/vpp/+/46925>`_ [Vec 34]: crypto: fix engine registration and async dispatch
  | `46926 <https:////gerrit.fd.io/r/c/vpp/+/46926>`_ [VeC 57]: dpdk: fix QAT cryptodev AEAD sessions
  | `46927 <https:////gerrit.fd.io/r/c/vpp/+/46927>`_ [VeC 62]: crypto: fix fixed-tag AEAD validation

**Keith Spinney** <kspinney@cisco.com>:

  | `46525 <https:////gerrit.fd.io/r/c/vpp/+/46525>`_ [Vec 56]: fib: barrier-protect fib_path_list_destroy()

**Klement Sekera** <ksekera@netgate.com>:

  | `47383 <https:////gerrit.fd.io/r/c/vpp/+/47383>`_ [VeC 31]: ip: fix IPv6 SVR total payload length
  | `45470 <https:////gerrit.fd.io/r/c/vpp/+/45470>`_ [VeC 34]: vppinfra: add cast to prevent warning
  | `46963 <https:////gerrit.fd.io/r/c/vpp/+/46963>`_ [VeC 40]: tests: fix fragment_rfc791/fragment_rfc8200 bugs
  | `47177 <https:////gerrit.fd.io/r/c/vpp/+/47177>`_ [VeC 43]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47172 <https:////gerrit.fd.io/r/c/vpp/+/47172>`_ [VeC 45]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47173 <https:////gerrit.fd.io/r/c/vpp/+/47173>`_ [VeC 45]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47020 <https:////gerrit.fd.io/r/c/vpp/+/47020>`_ [VeC 53]: tests: skip parameterized_class base classes in discovery
  | `46789 <https:////gerrit.fd.io/r/c/vpp/+/46789>`_ [veC 53]: test: wait for handoff queues to drain before reading a capture
  | `46995 <https:////gerrit.fd.io/r/c/vpp/+/46995>`_ [VeC 53]: tests: improve return type consistency
  | `46788 <https:////gerrit.fd.io/r/c/vpp/+/46788>`_ [VeC 78]: vlib: add show handoff pending CLI
  | `46013 <https:////gerrit.fd.io/r/c/vpp/+/46013>`_ [VeC 140]: build: include GNUInstallDirs in VPPConfig
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VeC 140]: api: add build-time python stub generation via vppapigen

**Longxiang Lyu** <lolv@microsoft.com>:

  | `45685 <https:////gerrit.fd.io/r/c/vpp/+/45685>`_ [Vec 173]: ipip: add p2ap ipip tunnel
  | `45898 <https:////gerrit.fd.io/r/c/vpp/+/45898>`_ [Vec 173]: ip: add 'no-class-e-drop' startup config option to suppress class E drop route

**Matus Fabian** <mfabianlf@pm.me>:

  | `48436 <https:////gerrit.fd.io/r/c/vpp/+/48436>`_ [vEC 0]: http: fix variadic format argument types

**Maxim Evdokimov** <lonsdevil@gmail.com>:

  | `47200 <https:////gerrit.fd.io/r/c/vpp/+/47200>`_ [VeC 39]: dpdk: fix clib file descriptor leak on admin down

**Maxime Peim** <maxime.peim@gmail.com>:

  | `47701 <https:////gerrit.fd.io/r/c/vpp/+/47701>`_ [vEC 4]: tests: avoid preexec callbacks when pinning iperf
  | `45152 <https:////gerrit.fd.io/r/c/vpp/+/45152>`_ [VeC 179]: dpdk: install default jump-to-group-1 rule for mlx5

**Micha? Czerwonka** <mczka.mczka@gmail.com>:

  | `46900 <https:////gerrit.fd.io/r/c/vpp/+/46900>`_ [VeC 61]: vpp: vpp/vnet/main.c fix parsing vpp option and improve description of usage

**Mohammad Mahdi Nemati Haravani** <nemati.mahdi255@gmail.com>:

  | `44303 <https:////gerrit.fd.io/r/c/vpp/+/44303>`_ [VEc 27]: build: fix vpp-ext-deps install and clean paths

**Mohammed HAWARI** <momohawari@gmail.com>:

  | `42343 <https:////gerrit.fd.io/r/c/vpp/+/42343>`_ [VeC 102]: vcl: LDP default to regular option

**Mohsin Kazmi** <sykazmi@cisco.com>:

  | `42886 <https:////gerrit.fd.io/r/c/vpp/+/42886>`_ [Vec 106]: ipip: fix support for ipip6o6 from linux tunnel

**Mykyta Demusenko** <mdemusen@cisco.com>:

  | `46625 <https:////gerrit.fd.io/r/c/vpp/+/46625>`_ [VeC 83]: teib: move the TEIB implementation to a plugin
  | `46602 <https:////gerrit.fd.io/r/c/vpp/+/46602>`_ [Vec 83]: teib: narrow the C API and add a vnet-owned service boundary
  | `46724 <https:////gerrit.fd.io/r/c/vpp/+/46724>`_ [Vec 83]: teib: add tests for the TEIB API

**Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>:

  | `45099 <https:////gerrit.fd.io/r/c/vpp/+/45099>`_ [VEc 20]: ip6-nd: add all-dst mode to ND mirror proxy

**Nicolas PLANEL** <nplanel@gmail.com>:

  | `44976 <https:////gerrit.fd.io/r/c/vpp/+/44976>`_ [vec 179]: sfdp: async offload lookup

**Ole Troan** <otroan@employees.org>:

  | `46511 <https:////gerrit.fd.io/r/c/vpp/+/46511>`_ [vEC 20]: stats: add directory command to vpp_get_stats
  | `46920 <https:////gerrit.fd.io/r/c/vpp/+/46920>`_ [VEc 26]: ip: stop forwarding the Ethernet trailer
  | `46434 <https:////gerrit.fd.io/r/c/vpp/+/46434>`_ [VeC 115]: vlib: fix log2 histogram overflow bin writing past the bin vector
  | `46380 <https:////gerrit.fd.io/r/c/vpp/+/46380>`_ [Vec 123]: vppapigen: fix unaligned access to packed messages

**Onong Tayeng** <onong.tayeng@gmail.com>:

  | `46753 <https:////gerrit.fd.io/r/c/vpp/+/46753>`_ [VEc 28]: cnat: prevent SNAT policy aliasing across FIBs
  | `46726 <https:////gerrit.fd.io/r/c/vpp/+/46726>`_ [Vec 69]: cnat: clear stale default SNAT policy pointer
  | `46752 <https:////gerrit.fd.io/r/c/vpp/+/46752>`_ [Vec 77]: cnat: update cnat plugin documentation
  | `46471 <https:////gerrit.fd.io/r/c/vpp/+/46471>`_ [Vec 81]: cnat: improve flow statistics and error coverage

**Pavel Lavrukhin** <danttevip@gmail.com>:

  | `47654 <https:////gerrit.fd.io/r/c/vpp/+/47654>`_ [VEc 4]: ikev2: release a refused rekey and wait for the rekey grace

**Pavlo Piatakov** <ppiatako@cisco.com>:

  | `47273 <https:////gerrit.fd.io/r/c/vpp/+/47273>`_ [VeC 35]: ip-neighbor: add neighbour table event counters
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VeC 82]: cnat: do not count unsupported IP protocols as session alloc failure

**Peter Morrow** <pdmorrow@gmail.com>:

  | `46954 <https:////gerrit.fd.io/r/c/vpp/+/46954>`_ [Vec 50]: vlib: leave a MANA VF down when taking its netvsc device
  | `46953 <https:////gerrit.fd.io/r/c/vpp/+/46953>`_ [VeC 52]: dpdk: recognise the the MANA VF as a bifurcated device

**Pierre Pfister** <pierre@meter.com>:

  | `46858 <https:////gerrit.fd.io/r/c/vpp/+/46858>`_ [vEC 11]: vlib: resume a process once per suspension

**Poornima Kandhade** <poornika@cisco.com>:

  | `46424 <https:////gerrit.fd.io/r/c/vpp/+/46424>`_ [vEC 17]: sfdp: add lifecycle records to session stats ring

**Qi Zhang** <zzqqqqwq77@gmail.com>:

  | `46458 <https:////gerrit.fd.io/r/c/vpp/+/46458>`_ [veC 93]: vlib: detect freed buffer‑chain on node dispatch for double‑free debug
  | `46643 <https:////gerrit.fd.io/r/c/vpp/+/46643>`_ [veC 93]: vnet: fix double-free in bcast fragment reassembly

**Ram Subramanian** <ram@meter.com>:

  | `46442 <https:////gerrit.fd.io/r/c/vpp/+/46442>`_ [VeC 66]: vnet: install missing vnet headers

**Robert Shearman** <robertshearman@gmail.com>:

  | `45957 <https:////gerrit.fd.io/r/c/vpp/+/45957>`_ [VEc 22]: vlib: ASAN-poison unallocated buffers
  | `45955 <https:////gerrit.fd.io/r/c/vpp/+/45955>`_ [VeC 38]: ip: fix adjacent packet overwrite with ip frags
  | `45954 <https:////gerrit.fd.io/r/c/vpp/+/45954>`_ [VeC 38]: ip: fix adjacent packet overwrite with ip6 frags
  | `46051 <https:////gerrit.fd.io/r/c/vpp/+/46051>`_ [VeC 38]: ip: fix punt socket rx when multiple FDs are ready
  | `44551 <https:////gerrit.fd.io/r/c/vpp/+/44551>`_ [VeC 47]: vppapigen: fix inconsistency in paths JSON
  | `46050 <https:////gerrit.fd.io/r/c/vpp/+/46050>`_ [VeC 70]: ip: fix ip mroute bulk insertion CLI for certain inputs
  | `46019 <https:////gerrit.fd.io/r/c/vpp/+/46019>`_ [vec 128]: misc: fix potential OOB read during flow hash calculations

**Ruben Herold** <ruben@puettmann.net>:

  | `47276 <https:////gerrit.fd.io/r/c/vpp/+/47276>`_ [VEc 5]: arp: fix reply for local address with adj-fib

**Ryan Wolfe** <rnwolfe@google.com>:

  | `46492 <https:////gerrit.fd.io/r/c/vpp/+/46492>`_ [VeC 42]: linux-cp: don't copy an unknown link speed to the host tap

**Samuel Benko** <sbenko@cisco.com>:

  | `45765 <https:////gerrit.fd.io/r/c/vpp/+/45765>`_ [VeC 160]: tls: propagate verify config for dtls

**Sergiy Bachynskyy** <sbachyns@cisco.com>:

  | `46206 <https:////gerrit.fd.io/r/c/vpp/+/46206>`_ [VeC 145]: ipfix: move to a plugin

**Shuzo Ichiyoshi** <deadcafe.beef@gmail.com>:

  | `46180 <https:////gerrit.fd.io/r/c/vpp/+/46180>`_ [VeC 118]: session: check event collector lookups
  | `46355 <https:////gerrit.fd.io/r/c/vpp/+/46355>`_ [VeC 125]: ip: fix fragmentation with negative buffer offset
  | `46178 <https:////gerrit.fd.io/r/c/vpp/+/46178>`_ [VeC 125]: session: validate app for async connect RPC
  | `46352 <https:////gerrit.fd.io/r/c/vpp/+/46352>`_ [VeC 128]: vppinfra: serialize VM map page size lookup
  | `46341 <https:////gerrit.fd.io/r/c/vpp/+/46341>`_ [VeC 130]: hsa: make TLS client CLI MP-safe
  | `46311 <https:////gerrit.fd.io/r/c/vpp/+/46311>`_ [VeC 132]: tcp: handle retransmitted SYN-ACK in TIME-WAIT

**Stanislav Zaikin** <zstaseg@gmail.com>:

  | `44249 <https:////gerrit.fd.io/r/c/vpp/+/44249>`_ [Vec 32]: fib: dump by src not only contributing routes
  | `47106 <https:////gerrit.fd.io/r/c/vpp/+/47106>`_ [Vec 33]: vnet: rewrite nodes to check available headroom

**Suresh Sundararaman** <suresh.serc@gmail.com>:

  | `47289 <https:////gerrit.fd.io/r/c/vpp/+/47289>`_ [vEC 6]: tests: add temporary core backtrace crash diagnostic
  | `46516 <https:////gerrit.fd.io/r/c/vpp/+/46516>`_ [vEC 6]: misc: surs patch to test CI infra
  | `46529 <https:////gerrit.fd.io/r/c/vpp/+/46529>`_ [VeC 102]: docs: Get the VPP Source

**Viacheslav Zakharchenko** <vzakharc@cisco.com>:

  | `45807 <https:////gerrit.fd.io/r/c/vpp/+/45807>`_ [Vec 139]: bfd: Introduce vppinfra/callback_data based vnet notifier for FIB/ADJ notifications
  | `45810 <https:////gerrit.fd.io/r/c/vpp/+/45810>`_ [Vec 139]: bfd: Extract to plugin

**Vladimir Lavor** <vlavor@cisco.com>:

  | `46268 <https:////gerrit.fd.io/r/c/vpp/+/46268>`_ [VeC 138]: vlib: expose error severity in stats segment

**Vladimir Ratnikov** <vratnikov@netgate.com>:

  | `45650 <https:////gerrit.fd.io/r/c/vpp/+/45650>`_ [VEc 1]: flowprobe: count based sampling support

**Vratko Polak** <vrpolak@cisco.com>:

  | `46703 <https:////gerrit.fd.io/r/c/vpp/+/46703>`_ [VeC 74]: buffers: make natural layout always default

**Wei Wang** <weiwa@cisco.com>:

  | `46085 <https:////gerrit.fd.io/r/c/vpp/+/46085>`_ [Vec 158]: tls: tls session resumption code and host stack tests

**Yang Liu** <numbksco@gmail.com>:

  | `46018 <https:////gerrit.fd.io/r/c/vpp/+/46018>`_ [Vec 151]: vppinfra: add loongarch64 architecture support

**Yuto Suzuki** <offside.items03@icloud.com>:

  | `45503 <https:////gerrit.fd.io/r/c/vpp/+/45503>`_ [VEc 7]: ip6-nd: update secondary RA prefixes for subnets
  | `45504 <https:////gerrit.fd.io/r/c/vpp/+/45504>`_ [VEc 7]: ip6-nd: support RDNSS option in IPv6 RA

**amodenko+sbg-github@cisco.com** <amodenko+sbg-github@cisco.com>:

  | `47919 <https:////gerrit.fd.io/r/c/vpp/+/47919>`_ [VEc 12]: vlib: preserve worker timers during node refork

**marek zavodsky** <mazavods@gmail.com>:

  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VEc 2]: http: 100 Continue support

**niklesh** <nikleshparshaboina@gmail.com>:

  | `45016 <https:////gerrit.fd.io/r/c/vpp/+/45016>`_ [veC 56]: cnat: add scope_id to session key
  | `46546 <https:////gerrit.fd.io/r/c/vpp/+/46546>`_ [VeC 100]: vlib: re-base the timing wheel when arming an empty wheel

**steven luong** <sluong@cisco.com>:

  | `45756 <https:////gerrit.fd.io/r/c/vpp/+/45756>`_ [Vec 40]: vcl: fix crash when closing listener with pending accepts

Abandoned:
----------
**The following gerrit changes have not been updated in over 180 days and have been abandoned.**

**Maxime Peim** <maxime.peim@gmail.com>:

  | `45539 <https:////gerrit.fd.io/r/c/vpp/+/45539>`_ [A 180]: dpdk: multi-thread async flow offload with per-worker caches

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
authors          141
maintainers      122
committers       6
abandoned        1
================ ===

