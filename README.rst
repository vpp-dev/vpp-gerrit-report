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
generated on Sunday 2026-11-29, 08:40:55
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

  | `48193 <https:////gerrit.fd.io/r/c/vpp/+/48193>`_ [VECR 1]: tests: decouple network names from the test seed
  | `48260 <https:////gerrit.fd.io/r/c/vpp/+/48260>`_ [VECR 2]: tests: reuse ipv4 fib dumps for route assertions
  | `48263 <https:////gerrit.fd.io/r/c/vpp/+/48263>`_ [VECR 2]: tests: speed up uncolored packet hexdumps
  | `48261 <https:////gerrit.fd.io/r/c/vpp/+/48261>`_ [VECR 2]: tests: limit ci packet log expansion to failures
  | `48245 <https:////gerrit.fd.io/r/c/vpp/+/48245>`_ [VECR 2]: tests: avoid timed captures in synchronous esp
  | `48212 <https:////gerrit.fd.io/r/c/vpp/+/48212>`_ [VECR 2]: tests: check malformed ipv6 fragment rejection

Maintainers:
------------
| **Please review these gerrit changes.**

| **NOTE: Gerrit changes may be included under more than one feature based on the modified files regardless of the feature list included on the commit headline.**

abf: **Neale Ranns** <neale.ranns@gmail.com>
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 2]: abf: clear stale flow hash left by reassembly

acl: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `47511 <https:////gerrit.fd.io/r/c/vpp/+/47511>`_ [VECr 2]: acl: bound collision-list rescans on no-op split
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

adl: **Dave Barach** <vpp@barachs.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

af_packet: **N/A
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 12]: af_packet: set ip4 checksum offload flag
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 14]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 18]: af_packet: fix polling queue count on new queues
  | `47515 <https:////gerrit.fd.io/r/c/vpp/+/47515>`_ [VECr 21]: af_packet: restore 802.1ad tags with the correct TPID

af_xdp: **Benoît Ganne** <bganne@cisco.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

api: **Dave Barach** <vpp@barachs.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `48046 <https:////gerrit.fd.io/r/c/vpp/+/48046>`_ [VECr 6]: api: convert the api CLI commands to the declarative CLI
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 10]: api: Modify shared memory handling to support FreeBSD
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 18]: vapi: Incorrect handling EAGAIN on unix domain socket transport

arp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

arping: **Steven Luong** <sluong@cisco.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

bfd: **Klement Sekera** <ksekera@netgate.com>
  | `48230 <https:////gerrit.fd.io/r/c/vpp/+/48230>`_ [VECr 2]: bfd: convert cli commands
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 6]: bfd: document the S-BFD reflector
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 6]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 6]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 6]: bfd: reflect S-BFD requests sent over MPLS paths

buffers: **Damjan Marion** <dmarion@0xa5.net>, **Dave Barach** <vpp@barachs.net>
  | `47321 <https:////gerrit.fd.io/r/c/vpp/+/47321>`_ [VECr 19]: vlib: add helper to check available headroom in vlib_buffer_t

build: **Damjan Marion** <dmarion@0xa5.net>
  | `48334 <https:////gerrit.fd.io/r/c/vpp/+/48334>`_ [VECr 0]: build: fail clearly when the vpp version is unknown
  | `48202 <https:////gerrit.fd.io/r/c/vpp/+/48202>`_ [VECr 2]: build: fetch matching ext deps in fdio ci
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 10]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 16]: build: Changes in makefiles to enabe build on FreeBSD

cdp: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

cnat: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48330 <https:////gerrit.fd.io/r/c/vpp/+/48330>`_ [VECr 0]: cnat: delete only a fib's own snat policy
  | `48329 <https:////gerrit.fd.io/r/c/vpp/+/48329>`_ [VECr 0]: cnat: clear default snat policy on delete

crypto: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 17]: crypto: retain contexts until asynchronous work completes

ct6: **Dave Barach** <vpp@barachs.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

devices: **Damjan Marion** <dmarion@0xa5.net>
  | `48219 <https:////gerrit.fd.io/r/c/vpp/+/48219>`_ [VECr 0]: vnet: convert cli commands

dhcp: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 2]: dhcp: bound client option parsing to the packet
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `47868 <https:////gerrit.fd.io/r/c/vpp/+/47868>`_ [VECr 5]: dhcp: export DHCPv6 runtime state getters

dns: **Dave Barach** <vpp@barachs.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

docs: **Dave Wallace** <dwallacelf@gmail.com>
  | `47894 <https:////gerrit.fd.io/r/c/vpp/+/47894>`_ [VECr 1]: sfdp: per-tenant pre-filter for new sessions
  | `48213 <https:////gerrit.fd.io/r/c/vpp/+/48213>`_ [VECr 1]: tests: give declarative cli tests a unique name
  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [VECr 2]: dpdk: support async flow offload
  | `48056 <https:////gerrit.fd.io/r/c/vpp/+/48056>`_ [VECr 4]: vpp: rewrite the binary-api CLI using the API descriptors
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 5]: pppoeclient: add PPPoE client plugin
  | `47427 <https:////gerrit.fd.io/r/c/vpp/+/47427>`_ [VECr 6]: bfd: document the S-BFD reflector
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 6]: bfd: add S-BFD reflector configuration
  | `46032 <https:////gerrit.fd.io/r/c/vpp/+/46032>`_ [VECr 10]: docs: document build-time VPP parameters
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 10]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 10]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 10]: rdma: add mlx5 dv tso support for raw packet tx
  | `46527 <https:////gerrit.fd.io/r/c/vpp/+/46527>`_ [VECr 22]: lb: add NAT6_NOPORT encap type

dpdk: **Damjan Marion** <dmarion@0xa5.net>, **Mohammed Hawari** <momohawari@gmail.com>
  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [VECr 2]: dpdk: support async flow offload
  | `46939 <https:////gerrit.fd.io/r/c/vpp/+/46939>`_ [VECr 3]: dpdk: don't leak chained mbufs when multi-seg is disabled
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 16]: build: Changes in makefiles to enabe build on FreeBSD
  | `45675 <https:////gerrit.fd.io/r/c/vpp/+/45675>`_ [VECr 18]: dpdk: log MFIB MAC replay tolerance at debug level
  | `47480 <https:////gerrit.fd.io/r/c/vpp/+/47480>`_ [VECr 22]: dpdk: fix alignment of rx and tx trace records

ebuild: **Dave Barach** <vpp@barachs.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 16]: build: Changes in makefiles to enabe build on FreeBSD

emacs: **Dave Barach** <vpp@barachs.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

ethernet: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `47211 <https:////gerrit.fd.io/r/c/vpp/+/47211>`_ [VECr 2]: ethernet: compare unaligned MAC addresses

feature: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48219 <https:////gerrit.fd.io/r/c/vpp/+/48219>`_ [VECr 0]: vnet: convert cli commands

fib: **Neale Ranns** <neale.ranns@gmail.com>
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 4]: linux-cp: replace a route's paths when a resync re-adds it
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 7]: fib: make popular path-list transition a one-shot
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 10]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 10]: fib: populate the glean on source reactivation
  | `47402 <https:////gerrit.fd.io/r/c/vpp/+/47402>`_ [VECr 26]: fib: fix stale importer pointer in attached-export walk

flow: **Damjan Marion** <dmarion@0xa5.net>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 16]: build: Changes in makefiles to enabe build on FreeBSD

flowprobe: **Ole Troan** <otroan@employees.org>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

geneve: **community** vpp-dev@lists.fd.io
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

gtpu: **N/A
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

hash: **Damjan Marion** <dmarion@0xa5.net>
  | `48219 <https:////gerrit.fd.io/r/c/vpp/+/48219>`_ [VECr 0]: vnet: convert cli commands

hs-test: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>
  | `48343 <https:////gerrit.fd.io/r/c/vpp/+/48343>`_ [VECr 0]: tls: retransmit lost dtls handshake flights
  | `48323 <https:////gerrit.fd.io/r/c/vpp/+/48323>`_ [VECr 0]: tls: return both peer cert leaf and chain when asked for both
  | `48283 <https:////gerrit.fd.io/r/c/vpp/+/48283>`_ [VECr 0]: hs-test: wait for vcl listeners after restart
  | `48342 <https:////gerrit.fd.io/r/c/vpp/+/48342>`_ [VECr 0]: quic: add support for retrieving sni
  | `48291 <https:////gerrit.fd.io/r/c/vpp/+/48291>`_ [VECr 1]: hs-test: overlap http request-line split tests
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 10]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation

hsa: **Florin Coras** <florin.coras@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>
  | `48323 <https:////gerrit.fd.io/r/c/vpp/+/48323>`_ [VECr 0]: tls: return both peer cert leaf and chain when asked for both
  | `48342 <https:////gerrit.fd.io/r/c/vpp/+/48342>`_ [VECr 0]: quic: add support for retrieving sni
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 16]: build: Changes in makefiles to enabe build on FreeBSD

http_static: **Dave Barach** <vpp@barachs.net>, **Florin Coras** <florin.coras@gmail.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

idpf: **Jeff Shaw** <jeffrey.b.shaw@intel.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

ikev2: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Filip Tehlar** <filip.tehlar@gmail.com>, **Benoît Ganne** <bganne@cisco.com>
  | `47656 <https:////gerrit.fd.io/r/c/vpp/+/47656>`_ [VECr 2]: ikev2: close a first Child SA the initiator cannot install
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `47862 <https:////gerrit.fd.io/r/c/vpp/+/47862>`_ [VECr 10]: ikev2: add RFC 7427 digital signature authentication

interface: **Dave Barach** <vpp@barachs.net>
  | `48219 <https:////gerrit.fd.io/r/c/vpp/+/48219>`_ [VECr 0]: vnet: convert cli commands
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 4]: ip: move IPv6 specials when binding an enabled interface
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

ioam: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 9]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

ip6: **Neale Ranns** <neale.ranns@gmail.com>, **Jon Loeliger** <loeliger@gmail.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `47947 <https:////gerrit.fd.io/r/c/vpp/+/47947>`_ [VECr 4]: ip: fix IPv6 SVR total payload length
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 9]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47944 <https:////gerrit.fd.io/r/c/vpp/+/47944>`_ [VECr 9]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47945 <https:////gerrit.fd.io/r/c/vpp/+/47945>`_ [VECr 9]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47946 <https:////gerrit.fd.io/r/c/vpp/+/47946>`_ [VECr 9]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47808 <https:////gerrit.fd.io/r/c/vpp/+/47808>`_ [VECr 13]: ip6: keep the custom app error next across ICMP setup
  | `47445 <https:////gerrit.fd.io/r/c/vpp/+/47445>`_ [VECr 20]: ip6: fix show ip6-ll interface selector
  | `47383 <https:////gerrit.fd.io/r/c/vpp/+/47383>`_ [VECr 28]: ip: fix IPv6 SVR total payload length

ip6-nd: **Dave Barach** <vpp@barachs.net>, **Neale Ranns** <neale.ranns@gmail.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 20]: ip6-nd: make Neighbor Advertisement punting configurable

ip_session_redirect: **Benoît Ganne** <bganne@cisco.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

ipfix-export: **Ole Troan** <otroan@employees.org>
  | `47979 <https:////gerrit.fd.io/r/c/vpp/+/47979>`_ [VECr 8]: ipfix-export: fix mismatched types for time() value

ipsec: **Damjan Marion** <dmarion@0xa5.net>, **Neale Ranns** <neale.ranns@gmail.com>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `47809 <https:////gerrit.fd.io/r/c/vpp/+/47809>`_ [VECr 13]: ipsec: drop a malformed IPv6 AH packet in AH decrypt
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 17]: crypto: retain contexts until asynchronous work completes

l2: **Steven Luong** <sluong@cisco.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

lacp: **Steven Luong** <sluong@cisco.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

lb: **Pierre Pfister** <pierre@meter.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `46527 <https:////gerrit.fd.io/r/c/vpp/+/46527>`_ [VECr 22]: lb: add NAT6_NOPORT encap type
  | `46526 <https:////gerrit.fd.io/r/c/vpp/+/46526>`_ [VECr 22]: lb: fix NAT66 UDP/IPv6 checksum zero-fold

linux-cp: **Neale Ranns** <neale.ranns@gmail.com>, **Matthew Smith** <mgsmith@netgate.com>
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 2]: linux-cp: force the netlink socket's receive buffer size
  | `48151 <https:////gerrit.fd.io/r/c/vpp/+/48151>`_ [VECr 3]: linux-cp: copy gratuitous ARP requests to host
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 4]: linux-cp: open the default netns by name when opening netlink sockets
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 4]: linux-cp: replace a route's paths when a resync re-adds it
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 9]: linux-cp: remove the routes of a deleted nexthop object
  | `47814 <https:////gerrit.fd.io/r/c/vpp/+/47814>`_ [VECr 10]: linux-cp: sync interface state when creating a pair

lisp: **Florin Coras** <florin.coras@gmail.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

lldp: **Klement Sekera** <ksekera@netgate.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

mactime: **Dave Barach** <vpp@barachs.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

mdata: **Dave Barach** <vpp@barachs.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

memif: **Damjan Marion** <dmarion@0xa5.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

misc: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 5]: pppoeclient: add PPPoE client plugin
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 10]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 10]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 16]: build: Changes in makefiles to enabe build on FreeBSD

mss_clamp: **Miklos Tirpak** <miklos.tirpak@gmail.com>
  | `47476 <https:////gerrit.fd.io/r/c/vpp/+/47476>`_ [VECr 8]: mss_clamp: reset interface state on interface delete

nat: **Ole Troan** <otroan@employees.org>, **Filip Varga** <fivarga@cisco.com>, **Klement Sekera** <ksekera@netgate.com>
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 2]: nat: select dynamic translation by source prefix
  | `47872 <https:////gerrit.fd.io/r/c/vpp/+/47872>`_ [VECr 11]: nat: seed nat64 port allocation at initialization

npol: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Hedi Bouattour** <hedibouattour2010@gmail.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

nsh: **N/A
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 9]: ip6: fix Pad1 off-by-one in hop-by-hop option pars

nsim: **Dave Barach** <vpp@barachs.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

oddbuf: **Dave Barach** <vpp@barachs.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

papi: **Ole Troan** <otroan@employees.org>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `48235 <https:////gerrit.fd.io/r/c/vpp/+/48235>`_ [VECr 2]: papi: reuse the socket context header
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 16]: build: Changes in makefiles to enabe build on FreeBSD
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 17]: papi: read stats scalars and gauges when they are accessed
  | `47668 <https:////gerrit.fd.io/r/c/vpp/+/47668>`_ [VECr 17]: papi: derive the stats ring metadata stride

pg: **Dave Barach** <vpp@barachs.net>
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 9]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'

pppoe: **N/A
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 8]: pppoe: fix local mac of session on sub-interface
  | `47991 <https:////gerrit.fd.io/r/c/vpp/+/47991>`_ [VECr 8]: pppoe: fix message id of session details

pvti: **Andrew Yourtchenko** <ayourtch@gmail.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

quic: **Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>, **Dave Wallace** <dwallacelf@gmail.com>, **Florin Coras** <florin.coras@gmail.com>
  | `48342 <https:////gerrit.fd.io/r/c/vpp/+/48342>`_ [VECr 0]: quic: add support for retrieving sni
  | `48319 <https:////gerrit.fd.io/r/c/vpp/+/48319>`_ [VECr 0]: quic: stop accept timer on udp session cleanup
  | `46315 <https:////gerrit.fd.io/r/c/vpp/+/46315>`_ [VECr 8]: quic: quic_quicly add uso support

rdma: **Benoît Ganne** <bganne@cisco.com>, **Damjan Marion** <dmarion@0xa5.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `45505 <https:////gerrit.fd.io/r/c/vpp/+/45505>`_ [VECr 10]: rdma: add mlx5 dv tso support for raw packet tx

rpm-packaging: **N/A
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

session: **Florin Coras** <florin.coras@gmail.com>
  | `48312 <https:////gerrit.fd.io/r/c/vpp/+/48312>`_ [VECr 0]: session: report ct accept errors to the client
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 16]: build: Changes in makefiles to enabe build on FreeBSD

sflow: **Pim van Pelt** <pim@ipng.nl>, **Neil McKee** <neil.mckee@inmon.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

span: **N/A
  | `48219 <https:////gerrit.fd.io/r/c/vpp/+/48219>`_ [VECr 0]: vnet: convert cli commands

spdk: **Jerome Tollet** <jtollet@cisco.com>
  | `47874 <https:////gerrit.fd.io/r/c/vpp/+/47874>`_ [VECr 2]: spdk: allow explicit nvme pci attach via vfio
  | `47384 <https:////gerrit.fd.io/r/c/vpp/+/47384>`_ [VECr 21]: spdk: remove obsolete RX prototype state
  | `46736 <https:////gerrit.fd.io/r/c/vpp/+/46736>`_ [VECr 21]: spdk: consume fifo-backed deferred rx batches

sr: **Ahmed Abdelsalam** <ahabdels@cisco.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

stn: **vpp-dev Mailing List** <vpp-dev@fd.io>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

svm: **Dave Barach** <vpp@barachs.net>
  | `47909 <https:////gerrit.fd.io/r/c/vpp/+/47909>`_ [VECr 10]: api: Modify shared memory handling to support FreeBSD

tests: **Klement Sekera** <ksekera@netgate.com>, **Paul Vinciguerra** <pvinci@vinciconsulting.com>
  | `46579 <https:////gerrit.fd.io/r/c/vpp/+/46579>`_ [VECr 0]: misc: patch to test maketest action timeout
  | `48333 <https:////gerrit.fd.io/r/c/vpp/+/48333>`_ [VECr 0]: tests: limit reset to the run's tmp dir
  | `48284 <https:////gerrit.fd.io/r/c/vpp/+/48284>`_ [VECr 0]: vlib: free filename before trace snapshot
  | `48330 <https:////gerrit.fd.io/r/c/vpp/+/48330>`_ [VECr 0]: cnat: delete only a fib's own snat policy
  | `48329 <https:////gerrit.fd.io/r/c/vpp/+/48329>`_ [VECr 0]: cnat: clear default snat policy on delete
  | `48237 <https:////gerrit.fd.io/r/c/vpp/+/48237>`_ [VECr 0]: tests: probe ipv6 readiness in vm tests
  | `48244 <https:////gerrit.fd.io/r/c/vpp/+/48244>`_ [VECr 0]: tests: wait for vperf tls, dtls and http listeners
  | `48194 <https:////gerrit.fd.io/r/c/vpp/+/48194>`_ [VECr 1]: tests: overlap af_xdp veth settling
  | `48239 <https:////gerrit.fd.io/r/c/vpp/+/48239>`_ [VECr 1]: tests: wait for vperf tcp listeners
  | `47894 <https:////gerrit.fd.io/r/c/vpp/+/47894>`_ [VECr 1]: sfdp: per-tenant pre-filter for new sessions
  | `48293 <https:////gerrit.fd.io/r/c/vpp/+/48293>`_ [VECr 1]: tests: wait for the dead API client to be reaped
  | `48236 <https:////gerrit.fd.io/r/c/vpp/+/48236>`_ [VECr 1]: nsim: check scheduled and actual release times
  | `48271 <https:////gerrit.fd.io/r/c/vpp/+/48271>`_ [VECr 2]: tests: reuse input pcaps in punt tests
  | `48270 <https:////gerrit.fd.io/r/c/vpp/+/48270>`_ [VECr 2]: tests: reuse input pcaps in mgre tests
  | `47656 <https:////gerrit.fd.io/r/c/vpp/+/47656>`_ [VECr 2]: ikev2: close a first Child SA the initiator cannot install
  | `48188 <https:////gerrit.fd.io/r/c/vpp/+/48188>`_ [VECr 2]: tests: wait for the iperf server socket
  | `48208 <https:////gerrit.fd.io/r/c/vpp/+/48208>`_ [VECr 2]: linux-cp: force the netlink socket's receive buffer size
  | `48238 <https:////gerrit.fd.io/r/c/vpp/+/48238>`_ [VECr 2]: tests: remove the fixed delay before each test
  | `48214 <https:////gerrit.fd.io/r/c/vpp/+/48214>`_ [VECr 2]: tests: shorten cli api timeout fixtures
  | `48211 <https:////gerrit.fd.io/r/c/vpp/+/48211>`_ [VECr 2]: tests: run igmp host query timers on the vpp clock
  | `47514 <https:////gerrit.fd.io/r/c/vpp/+/47514>`_ [VECr 2]: dhcp: bound client option parsing to the packet
  | `47252 <https:////gerrit.fd.io/r/c/vpp/+/47252>`_ [VECr 2]: nat: select dynamic translation by source prefix
  | `48209 <https:////gerrit.fd.io/r/c/vpp/+/48209>`_ [VECr 2]: abf: clear stale flow hash left by reassembly
  | `48151 <https:////gerrit.fd.io/r/c/vpp/+/48151>`_ [VECr 3]: linux-cp: copy gratuitous ARP requests to host
  | `48150 <https:////gerrit.fd.io/r/c/vpp/+/48150>`_ [VECr 4]: linux-cp: open the default netns by name when opening netlink sockets
  | `48148 <https:////gerrit.fd.io/r/c/vpp/+/48148>`_ [VECr 4]: ip: move IPv6 specials when binding an enabled interface
  | `48138 <https:////gerrit.fd.io/r/c/vpp/+/48138>`_ [VECr 4]: linux-cp: replace a route's paths when a resync re-adds it
  | `48056 <https:////gerrit.fd.io/r/c/vpp/+/48056>`_ [VECr 4]: vpp: rewrite the binary-api CLI using the API descriptors
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `45678 <https:////gerrit.fd.io/r/c/vpp/+/45678>`_ [VECr 5]: pppoeclient: add PPPoE client plugin
  | `47425 <https:////gerrit.fd.io/r/c/vpp/+/47425>`_ [VECr 6]: bfd: add S-BFD reflector datapath
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 6]: bfd: add S-BFD reflector configuration
  | `47426 <https:////gerrit.fd.io/r/c/vpp/+/47426>`_ [VECr 6]: bfd: reflect S-BFD requests sent over MPLS paths
  | `48029 <https:////gerrit.fd.io/r/c/vpp/+/48029>`_ [VECr 6]: tests: make QEMU interface API timeout configurable
  | `47983 <https:////gerrit.fd.io/r/c/vpp/+/47983>`_ [VECr 7]: fib: make popular path-list transition a one-shot
  | `47992 <https:////gerrit.fd.io/r/c/vpp/+/47992>`_ [VECr 8]: pppoe: fix local mac of session on sub-interface
  | `47991 <https:////gerrit.fd.io/r/c/vpp/+/47991>`_ [VECr 8]: pppoe: fix message id of session details
  | `47476 <https:////gerrit.fd.io/r/c/vpp/+/47476>`_ [VECr 8]: mss_clamp: reset interface state on interface delete
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 9]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47916 <https:////gerrit.fd.io/r/c/vpp/+/47916>`_ [VECr 9]: pg: VPP crashing when a non-existing interface provided to 'packet-generator new ...'
  | `47866 <https:////gerrit.fd.io/r/c/vpp/+/47866>`_ [VECr 9]: linux-cp: remove the routes of a deleted nexthop object
  | `47816 <https:////gerrit.fd.io/r/c/vpp/+/47816>`_ [VECr 9]: linux-cp: test routes that use nexthop objects
  | `47076 <https:////gerrit.fd.io/r/c/vpp/+/47076>`_ [VECr 10]: fib: decide the glean source by the address it holds
  | `47116 <https:////gerrit.fd.io/r/c/vpp/+/47116>`_ [VECr 10]: fib: populate the glean on source reactivation
  | `46907 <https:////gerrit.fd.io/r/c/vpp/+/46907>`_ [VECr 10]: fastacl: RFC 8955 FlowSpec filter for volumetric DDoS mitigation
  | `47862 <https:////gerrit.fd.io/r/c/vpp/+/47862>`_ [VECr 10]: ikev2: add RFC 7427 digital signature authentication
  | `47274 <https:////gerrit.fd.io/r/c/vpp/+/47274>`_ [VECr 10]: freebsd-cp: FreeBSD Control Plane plugin similar to Linux CP plugin but siginificantly simplified
  | `47707 <https:////gerrit.fd.io/r/c/vpp/+/47707>`_ [VECr 12]: af_packet: set ip4 checksum offload flag
  | `47190 <https:////gerrit.fd.io/r/c/vpp/+/47190>`_ [VECr 14]: af_packet: preserve VLAN TPID when restoring stripped tags
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 17]: crypto: retain contexts until asynchronous work completes
  | `46982 <https:////gerrit.fd.io/r/c/vpp/+/46982>`_ [VECr 17]: papi: read stats scalars and gauges when they are accessed
  | `47623 <https:////gerrit.fd.io/r/c/vpp/+/47623>`_ [VECr 18]: af_packet: fix polling queue count on new queues
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 19]: urpf: don't crash deleting a table with urpf-accept entries
  | `45046 <https:////gerrit.fd.io/r/c/vpp/+/45046>`_ [VECr 20]: ip6-nd: make Neighbor Advertisement punting configurable
  | `47512 <https:////gerrit.fd.io/r/c/vpp/+/47512>`_ [VECr 21]: ipip: fix test assertions
  | `47513 <https:////gerrit.fd.io/r/c/vpp/+/47513>`_ [VECr 21]: tests: fix mtu test assertions
  | `46527 <https:////gerrit.fd.io/r/c/vpp/+/46527>`_ [VECr 22]: lb: add NAT6_NOPORT encap type

tls: **Florin Coras** <florin.coras@gmail.com>
  | `48343 <https:////gerrit.fd.io/r/c/vpp/+/48343>`_ [VECr 0]: tls: retransmit lost dtls handshake flights
  | `48323 <https:////gerrit.fd.io/r/c/vpp/+/48323>`_ [VECr 0]: tls: return both peer cert leaf and chain when asked for both
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

tm: **Venkata Ravichandra Mynidi** <vmynidi@marvell.com>, **Alok Mishra** <almishra@marvell.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

tracenode: **Maxime Peim** <maxime.peim@gmail.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

unittest: **Dave Barach** <vpp@barachs.net>, **Florin Coras** <florin.coras@gmail.com>
  | `48312 <https:////gerrit.fd.io/r/c/vpp/+/48312>`_ [VECr 0]: session: report ct accept errors to the client
  | `48232 <https:////gerrit.fd.io/r/c/vpp/+/48232>`_ [VECr 2]: unittest: cut overhead in the bihash thread test
  | `46955 <https:////gerrit.fd.io/r/c/vpp/+/46955>`_ [VECr 9]: ip6: fix Pad1 off-by-one in hop-by-hop option pars
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 17]: crypto: retain contexts until asynchronous work completes
  | `47450 <https:////gerrit.fd.io/r/c/vpp/+/47450>`_ [VECr 24]: rdma: add cloned TX packet probe
  | `47402 <https:////gerrit.fd.io/r/c/vpp/+/47402>`_ [VECr 26]: fib: fix stale importer pointer in attached-export walk

urpf: **Neale Ranns** <neale.ranns@gmail.com>
  | `47601 <https:////gerrit.fd.io/r/c/vpp/+/47601>`_ [VECr 19]: urpf: don't crash deleting a table with urpf-accept entries

vapi: **Ole Troan** <otroan@employees.org>
  | `47635 <https:////gerrit.fd.io/r/c/vpp/+/47635>`_ [VECr 18]: vapi: Incorrect handling EAGAIN on unix domain socket transport

vat: **Dave Barach** <vpp@barachs.net>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

vat2: **Ole Troan** <otroan@employees.org>
  | `47510 <https:////gerrit.fd.io/r/c/vpp/+/47510>`_ [VECr 2]: vat2: bound and fail-closed the JSON file read

vhost: **Steven Luong** <sluong@cisco.com>
  | `48120 <https:////gerrit.fd.io/r/c/vpp/+/48120>`_ [VECr 1]: vhost: fix crash on invalid descriptor index (split ring)
  | `48119 <https:////gerrit.fd.io/r/c/vpp/+/48119>`_ [VECr 2]: vhost: fix guest memory region lookup on aarch64
  | `48118 <https:////gerrit.fd.io/r/c/vpp/+/48118>`_ [VECr 2]: vhost: fix crash on invalid descriptor length
  | `47736 <https:////gerrit.fd.io/r/c/vpp/+/47736>`_ [VECr 2]: vhost: fix crash on invalid rx offload metadata

virtio: **Damjan Marion** <dmarion@0xa5.net>
  | `48219 <https:////gerrit.fd.io/r/c/vpp/+/48219>`_ [VECr 0]: vnet: convert cli commands

vlib: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48284 <https:////gerrit.fd.io/r/c/vpp/+/48284>`_ [VECr 0]: vlib: free filename before trace snapshot
  | `47205 <https:////gerrit.fd.io/r/c/vpp/+/47205>`_ [VECr 2]: vlib: avoid null pointer arithmetic in main walk
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `47823 <https:////gerrit.fd.io/r/c/vpp/+/47823>`_ [VECr 12]: vlib: align trace data to cache line
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 16]: build: Changes in makefiles to enabe build on FreeBSD

vmxnet3: **Steven Luong** <sluong@cisco.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

vnet: **Damjan Marion** <dmarion@0xa5.net>
  | `48219 <https:////gerrit.fd.io/r/c/vpp/+/48219>`_ [VECr 0]: vnet: convert cli commands
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader
  | `47423 <https:////gerrit.fd.io/r/c/vpp/+/47423>`_ [VECr 6]: bfd: add S-BFD reflector configuration

vperf: **Florin Coras** <florin.coras@gmail.com>, **Matus Fabian** <mfabianlf@pm.me>, **Dave Wallace** <dwallacelf@gmail.com>
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 16]: build: Changes in makefiles to enabe build on FreeBSD

vpp: **Dave Barach** <vpp@barachs.net>, **Damjan Marion** <dmarion@0xa5.net>
  | `48056 <https:////gerrit.fd.io/r/c/vpp/+/48056>`_ [VECr 4]: vpp: rewrite the binary-api CLI using the API descriptors
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

vpp-swan: **Fan Zhang** <fanzhang.oss@gmail.com>
  | `48341 <https:////gerrit.fd.io/r/c/vpp/+/48341>`_ [VECr 0]: vpp-swan: refuse IP-TFS and per-CPU SAs
  | `48340 <https:////gerrit.fd.io/r/c/vpp/+/48340>`_ [VECr 0]: vpp-swan: fix arp entry parsing
  | `48339 <https:////gerrit.fd.io/r/c/vpp/+/48339>`_ [VECr 0]: vpp-swan: take the pass argument of route callbacks

vpp_config: **N/A
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

vppapigen: **Ole Troan** <otroan@employees.org>
  | `47253 <https:////gerrit.fd.io/r/c/vpp/+/47253>`_ [VECr 2]: vppapigen: support output plugins on Python 3.15
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

vppinfra: **Dave Barach** <vpp@barachs.net>
  | `47697 <https:////gerrit.fd.io/r/c/vpp/+/47697>`_ [VECr 2]: vppinfra: define the shifts of x86 u8x16_load_partial
  | `48262 <https:////gerrit.fd.io/r/c/vpp/+/48262>`_ [VECr 2]: vppinfra: fix undefined shifts in x86 u8x16_store_partial
  | `45098 <https:////gerrit.fd.io/r/c/vpp/+/45098>`_ [VECr 2]: dpdk: support async flow offload
  | `47056 <https:////gerrit.fd.io/r/c/vpp/+/47056>`_ [VECr 16]: build: Changes in makefiles to enabe build on FreeBSD

vrrp: **Matthew Smith** <mgsmith@netgate.com>
  | `48064 <https:////gerrit.fd.io/r/c/vpp/+/48064>`_ [VECr 4]: vat: remove vpp_api_test and the vat plugin loader

vxlan: **Steven Luong** <sluong@cisco.com>
  | `47322 <https:////gerrit.fd.io/r/c/vpp/+/47322>`_ [VECr 19]: vxlan: check available headroom

wireguard: **Artem Glazychev** <glazychev@mts.ru>, **Fan Zhang** <fanzhang.oss@gmail.com>
  | `47696 <https:////gerrit.fd.io/r/c/vpp/+/47696>`_ [VECr 17]: crypto: retain contexts until asynchronous work completes

Authors:
--------
**Please rebase and fix verification failures on these gerrit changes.**

**Akeel Ali** <akeelapi@gmail.com>:

  | `45686 <https:////gerrit.fd.io/r/c/vpp/+/45686>`_ [Vec 166]: ip_validate: new plugin to drop packets with invalid addresses

**Akos Orban** <orbanakos2001@gmail.com>:

  | `44995 <https:////gerrit.fd.io/r/c/vpp/+/44995>`_ [VEc 25]: cnat: fix show cnat client showing invalid for client id
  | `45001 <https:////gerrit.fd.io/r/c/vpp/+/45001>`_ [vEC 26]: cnat: fix show cnat translation for specific translation id

**Alexander Chernavin** <chernavin@mts.ru>:

  | `46481 <https:////gerrit.fd.io/r/c/vpp/+/46481>`_ [VeC 81]: acl: add callback hooks for list add/del
  | `43726 <https:////gerrit.fd.io/r/c/vpp/+/43726>`_ [vec 89]: vhost: fix rxvq interrupts triggered because of race

**Andrey Vasilevsky** <anvanster@gmail.com>:

  | `46487 <https:////gerrit.fd.io/r/c/vpp/+/46487>`_ [VeC 58]: nat: look up address-only static mappings with protocol 0

**Anil Kainikara** <anilkumar911@gmail.com>:

  | `46256 <https:////gerrit.fd.io/r/c/vpp/+/46256>`_ [vec 135]: crypto: openssl - check ctx alloc/init in key-add

**Anton Blazhko** <ablazhko@cisco.com>:

  | `45808 <https:////gerrit.fd.io/r/c/vpp/+/45808>`_ [Vec 52]: devices: Convert PIPE to plugin

**Aritra Basu** <aritrbas@cisco.com>:

  | `44350 <https:////gerrit.fd.io/r/c/vpp/+/44350>`_ [VEc 18]: ip6-nd: fix unicast NA handling in ND proxy
  | `46530 <https:////gerrit.fd.io/r/c/vpp/+/46530>`_ [VeC 101]: gha: skip build/test verify jobs for docs-only changes
  | `45705 <https:////gerrit.fd.io/r/c/vpp/+/45705>`_ [Vec 144]: kube-test: support CalicoVPP repo restructure (backward-compatible)
  | `46048 <https:////gerrit.fd.io/r/c/vpp/+/46048>`_ [VeC 151]: tcp: add TCP fast open support (RFC 7413)

**Benoît Ganne** <bganne@cisco.com>:

  | `46368 <https:////gerrit.fd.io/r/c/vpp/+/46368>`_ [VeC 123]: vppinfra: make vec_foreach_pointer empty-safe
  | `46117 <https:////gerrit.fd.io/r/c/vpp/+/46117>`_ [VeC 159]: vppapigen: fix vppapigen depfile without imports
  | `46087 <https:////gerrit.fd.io/r/c/vpp/+/46087>`_ [VeC 160]: cnat: wait for cnat scanner session cleanup

**Damjan Marion** <dmarion@0xa5.net>:

  | `47822 <https:////gerrit.fd.io/r/c/vpp/+/47822>`_ [vEC 12]: ipsec: fix tunnel protect cli help

**Dave Wallace** <dwallacelf@gmail.com>:

  | `45941 <https:////gerrit.fd.io/r/c/vpp/+/45941>`_ [vEC 4]: misc: patch to test CI infra

**Dennis Lanov** <dennis.lanov@gmail.com>:

  | `46270 <https:////gerrit.fd.io/r/c/vpp/+/46270>`_ [VeC 136]: acl: correct interface command help

**Denys Haryachyy** <garyachy@gmail.com>:

  | `47058 <https:////gerrit.fd.io/r/c/vpp/+/47058>`_ [VeC 43]: acl: stop counting hash hits in a shared per-entry field

**Florin Coras** <florin.coras@gmail.com>:

  | `48344 <https:////gerrit.fd.io/r/c/vpp/+/48344>`_ [vEC 0]: vcl: wait for vpp to settle before reattaching

**G. Paul Ziemba** <pz-vpp-dev@ziemba.us>:

  | `46728 <https:////gerrit.fd.io/r/c/vpp/+/46728>`_ [VeC 31]: ipsec: IPTFS (RFC 9347) unit tests
  | `46461 <https:////gerrit.fd.io/r/c/vpp/+/46461>`_ [VeC 32]: ipsec: IPTFS (RFC 9347)
  | `45510 <https:////gerrit.fd.io/r/c/vpp/+/45510>`_ [veC 84]: crypto: add op tracing capability
  | `45699 <https:////gerrit.fd.io/r/c/vpp/+/45699>`_ [VeC 113]: dpdk: buffer bug fixes

**Gopalakrishnan Subramani** <gsubramani@idirect.net>:

  | `47023 <https:////gerrit.fd.io/r/c/vpp/+/47023>`_ [veC 50]: igmp: set proxy mfib Accept on host and Forward on router

**GregMiller** <greg@gregmiller.co.za>:

  | `46129 <https:////gerrit.fd.io/r/c/vpp/+/46129>`_ [VeC 158]: pppoe: native per-session rx policing in pppoe-decap node
  | `46125 <https:////gerrit.fd.io/r/c/vpp/+/46125>`_ [VeC 158]: pppoe: add combined subscriber session provisioning API

**Hadi Rayan Al-Sandid** <halsandi@cisco.com>:

  | `44803 <https:////gerrit.fd.io/r/c/vpp/+/44803>`_ [Vec 53]: sfdp: add sfdp-session-stats service
  | `46588 <https:////gerrit.fd.io/r/c/vpp/+/46588>`_ [veC 89]: sfdp_services: various sfdp nat improvements
  | `44847 <https:////gerrit.fd.io/r/c/vpp/+/44847>`_ [VeC 150]: sfdp: modify tenant_index type from u16 to u32
  | `45964 <https:////gerrit.fd.io/r/c/vpp/+/45964>`_ [VeC 157]: flow: add parameter to pre-allocate global pool
  | `45481 <https:////gerrit.fd.io/r/c/vpp/+/45481>`_ [veC 157]: flow: add action VNET_FLOW_ACTION_STEER_TO_PORT
  | `45637 <https:////gerrit.fd.io/r/c/vpp/+/45637>`_ [VeC 157]: dpdk: add support for VNET_FLOW_ACTION_AGE action
  | `45633 <https:////gerrit.fd.io/r/c/vpp/+/45633>`_ [veC 157]: dpdk: add support for represented port action
  | `45482 <https:////gerrit.fd.io/r/c/vpp/+/45482>`_ [Vec 158]: sfdp: add verdict-testbench service
  | `46043 <https:////gerrit.fd.io/r/c/vpp/+/46043>`_ [VeC 158]: flow: add APIs to support new flow actions
  | `45636 <https:////gerrit.fd.io/r/c/vpp/+/45636>`_ [VeC 158]: flow: add flow aging support
  | `45635 <https:////gerrit.fd.io/r/c/vpp/+/45635>`_ [VeC 170]: dpdk: add support for VNET_FLOW_ACTION_COUNT
  | `45634 <https:////gerrit.fd.io/r/c/vpp/+/45634>`_ [VeC 170]: flow: implement VNET_FLOW_ACTION_COUNT operation
  | `45938 <https:////gerrit.fd.io/r/c/vpp/+/45938>`_ [Vec 174]: tracepath: minor refactoring to code

**Hanataba Azaka** <northern.snow.x@gmail.com>:

  | `46041 <https:////gerrit.fd.io/r/c/vpp/+/46041>`_ [VEc 29]: cnat: make session scanner budget configurable

**Hedi Bouattour** <hedibouattour2010@gmail.com>:

  | `46147 <https:////gerrit.fd.io/r/c/vpp/+/46147>`_ [Vec 155]: npol: support prednat policies
  | `45914 <https:////gerrit.fd.io/r/c/vpp/+/45914>`_ [Vec 159]: cnat: preallocate ts_pools to eliminate reader locks on timestamp get

**Ivan Shvedunov** <ishvedunov@netgate.com>:

  | `47231 <https:////gerrit.fd.io/r/c/vpp/+/47231>`_ [vEC 1]: snort: consume the enqueue event before clearing interrupt_pending

**Janik** <janik.haag@imc.com>:

  | `46122 <https:////gerrit.fd.io/r/c/vpp/+/46122>`_ [Vec 130]: build: fix make install-deps for fedora targets
  | `46123 <https:////gerrit.fd.io/r/c/vpp/+/46123>`_ [VeC 159]: vcl: add regression test for nonblocking connect()
  | `46124 <https:////gerrit.fd.io/r/c/vpp/+/46124>`_ [VeC 159]: vcl: add regression test for ignorable flags
  | `46121 <https:////gerrit.fd.io/r/c/vpp/+/46121>`_ [VeC 159]: sasc: fix gcc uninitialized warning

**Jerome Tollet** <jtollet@cisco.com>:

  | `48241 <https:////gerrit.fd.io/r/c/vpp/+/48241>`_ [vEC 1]: tests: wait for vperf cut-through listeners
  | `48215 <https:////gerrit.fd.io/r/c/vpp/+/48215>`_ [vEC 2]: tests: wait for ikev2 dead peer cleanup
  | `47270 <https:////gerrit.fd.io/r/c/vpp/+/47270>`_ [VeC 34]: build: refresh optional SPDK upstream snapshot

**Jiajun Liang** <3138947285@qq.com>:

  | `47281 <https:////gerrit.fd.io/r/c/vpp/+/47281>`_ [VeC 33]: dhcp: fix PD client crash without link-local

**Jianquan Ye** <jianquanye@microsoft.com>:

  | `45864 <https:////gerrit.fd.io/r/c/vpp/+/45864>`_ [Vec 171]: ip bonding hash: inner-aware flow hash (opt-in)

**Jon Loeliger** <loeliger@gmail.com>:

  | `48196 <https:////gerrit.fd.io/r/c/vpp/+/48196>`_ [vEC 3]: vxlan-gpe: fix mismatched type for time_t value

**Kai Ji** <kai.ji@intel.com>:

  | `46925 <https:////gerrit.fd.io/r/c/vpp/+/46925>`_ [Vec 31]: crypto: fix engine registration and async dispatch
  | `46926 <https:////gerrit.fd.io/r/c/vpp/+/46926>`_ [VeC 54]: dpdk: fix QAT cryptodev AEAD sessions
  | `46927 <https:////gerrit.fd.io/r/c/vpp/+/46927>`_ [VeC 59]: crypto: fix fixed-tag AEAD validation

**Keith Spinney** <kspinney@cisco.com>:

  | `46525 <https:////gerrit.fd.io/r/c/vpp/+/46525>`_ [Vec 54]: fib: barrier-protect fib_path_list_destroy()

**Klement Sekera** <ksekera@netgate.com>:

  | `45470 <https:////gerrit.fd.io/r/c/vpp/+/45470>`_ [VeC 32]: vppinfra: add cast to prevent warning
  | `46963 <https:////gerrit.fd.io/r/c/vpp/+/46963>`_ [VeC 38]: tests: fix fragment_rfc791/fragment_rfc8200 bugs
  | `47177 <https:////gerrit.fd.io/r/c/vpp/+/47177>`_ [VeC 40]: ip: parse the output-arc IPv6 header in sv-reass update
  | `47172 <https:////gerrit.fd.io/r/c/vpp/+/47172>`_ [VeC 42]: ip: clear l4_hdr_truncated bit in ip4 sv-reass
  | `47173 <https:////gerrit.fd.io/r/c/vpp/+/47173>`_ [VeC 42]: ip: tolerate a NULL total_ip_payload_length in sv-reass lock
  | `47020 <https:////gerrit.fd.io/r/c/vpp/+/47020>`_ [VeC 50]: tests: skip parameterized_class base classes in discovery
  | `46789 <https:////gerrit.fd.io/r/c/vpp/+/46789>`_ [veC 50]: test: wait for handoff queues to drain before reading a capture
  | `46995 <https:////gerrit.fd.io/r/c/vpp/+/46995>`_ [VeC 51]: tests: improve return type consistency
  | `46788 <https:////gerrit.fd.io/r/c/vpp/+/46788>`_ [VeC 75]: vlib: add show handoff pending CLI
  | `46013 <https:////gerrit.fd.io/r/c/vpp/+/46013>`_ [VeC 138]: build: include GNUInstallDirs in VPPConfig
  | `45728 <https:////gerrit.fd.io/r/c/vpp/+/45728>`_ [VeC 138]: api: add build-time python stub generation via vppapigen

**Longxiang Lyu** <lolv@microsoft.com>:

  | `45685 <https:////gerrit.fd.io/r/c/vpp/+/45685>`_ [Vec 171]: ipip: add p2ap ipip tunnel
  | `45898 <https:////gerrit.fd.io/r/c/vpp/+/45898>`_ [Vec 171]: ip: add 'no-class-e-drop' startup config option to suppress class E drop route

**Matus Fabian** <mfabianlf@pm.me>:

  | `46284 <https:////gerrit.fd.io/r/c/vpp/+/46284>`_ [VeC 37]: udp: add segmentation offload support

**Maxim Evdokimov** <lonsdevil@gmail.com>:

  | `47200 <https:////gerrit.fd.io/r/c/vpp/+/47200>`_ [VeC 37]: dpdk: fix clib file descriptor leak on admin down

**Maxime Peim** <maxime.peim@gmail.com>:

  | `47701 <https:////gerrit.fd.io/r/c/vpp/+/47701>`_ [vEC 2]: tests: avoid preexec callbacks when pinning iperf
  | `45152 <https:////gerrit.fd.io/r/c/vpp/+/45152>`_ [VeC 177]: dpdk: install default jump-to-group-1 rule for mlx5
  | `45539 <https:////gerrit.fd.io/r/c/vpp/+/45539>`_ [veC 177]: dpdk: multi-thread async flow offload with per-worker caches

**Micha? Czerwonka** <mczka.mczka@gmail.com>:

  | `46900 <https:////gerrit.fd.io/r/c/vpp/+/46900>`_ [VeC 58]: vpp: vpp/vnet/main.c fix parsing vpp option and improve description of usage

**Mohammad Mahdi Nemati Haravani** <nemati.mahdi255@gmail.com>:

  | `44303 <https:////gerrit.fd.io/r/c/vpp/+/44303>`_ [VEc 25]: build: fix vpp-ext-deps install and clean paths

**Mohammed HAWARI** <momohawari@gmail.com>:

  | `42343 <https:////gerrit.fd.io/r/c/vpp/+/42343>`_ [VeC 99]: vcl: LDP default to regular option

**Mohsin Kazmi** <sykazmi@cisco.com>:

  | `42886 <https:////gerrit.fd.io/r/c/vpp/+/42886>`_ [Vec 103]: ipip: fix support for ipip6o6 from linux tunnel

**Mykyta Demusenko** <mdemusen@cisco.com>:

  | `46625 <https:////gerrit.fd.io/r/c/vpp/+/46625>`_ [VeC 80]: teib: move the TEIB implementation to a plugin
  | `46602 <https:////gerrit.fd.io/r/c/vpp/+/46602>`_ [Vec 80]: teib: narrow the C API and add a vnet-owned service boundary
  | `46724 <https:////gerrit.fd.io/r/c/vpp/+/46724>`_ [Vec 80]: teib: add tests for the TEIB API

**Nathan Skrzypczak** <nathan.skrzypczak@gmail.com>:

  | `45099 <https:////gerrit.fd.io/r/c/vpp/+/45099>`_ [VEc 18]: ip6-nd: add all-dst mode to ND mirror proxy

**Nicolas PLANEL** <nplanel@gmail.com>:

  | `44976 <https:////gerrit.fd.io/r/c/vpp/+/44976>`_ [vec 177]: sfdp: async offload lookup

**Ole Troan** <otroan@employees.org>:

  | `46511 <https:////gerrit.fd.io/r/c/vpp/+/46511>`_ [vEC 17]: stats: add directory command to vpp_get_stats
  | `46920 <https:////gerrit.fd.io/r/c/vpp/+/46920>`_ [VEc 23]: ip: stop forwarding the Ethernet trailer
  | `46434 <https:////gerrit.fd.io/r/c/vpp/+/46434>`_ [VeC 113]: vlib: fix log2 histogram overflow bin writing past the bin vector
  | `46380 <https:////gerrit.fd.io/r/c/vpp/+/46380>`_ [Vec 120]: vppapigen: fix unaligned access to packed messages

**Onong Tayeng** <onong.tayeng@gmail.com>:

  | `46753 <https:////gerrit.fd.io/r/c/vpp/+/46753>`_ [VEc 25]: cnat: prevent SNAT policy aliasing across FIBs
  | `46726 <https:////gerrit.fd.io/r/c/vpp/+/46726>`_ [Vec 66]: cnat: clear stale default SNAT policy pointer
  | `46752 <https:////gerrit.fd.io/r/c/vpp/+/46752>`_ [Vec 74]: cnat: update cnat plugin documentation
  | `46471 <https:////gerrit.fd.io/r/c/vpp/+/46471>`_ [Vec 78]: cnat: improve flow statistics and error coverage

**Pavel Lavrukhin** <danttevip@gmail.com>:

  | `47654 <https:////gerrit.fd.io/r/c/vpp/+/47654>`_ [VEc 1]: ikev2: release a refused rekey and wait for the rekey grace

**Pavlo Piatakov** <ppiatako@cisco.com>:

  | `47273 <https:////gerrit.fd.io/r/c/vpp/+/47273>`_ [VeC 32]: ip-neighbor: add neighbour table event counters
  | `46760 <https:////gerrit.fd.io/r/c/vpp/+/46760>`_ [VeC 80]: cnat: do not count unsupported IP protocols as session alloc failure

**Peter Morrow** <pdmorrow@gmail.com>:

  | `46954 <https:////gerrit.fd.io/r/c/vpp/+/46954>`_ [Vec 47]: vlib: leave a MANA VF down when taking its netvsc device
  | `46953 <https:////gerrit.fd.io/r/c/vpp/+/46953>`_ [VeC 50]: dpdk: recognise the the MANA VF as a bifurcated device

**Pierre Pfister** <pierre@meter.com>:

  | `46858 <https:////gerrit.fd.io/r/c/vpp/+/46858>`_ [vEC 8]: vlib: resume a process once per suspension

**Poornima Kandhade** <poornika@cisco.com>:

  | `46424 <https:////gerrit.fd.io/r/c/vpp/+/46424>`_ [vEC 15]: sfdp: add lifecycle records to session stats ring

**Qi Zhang** <zzqqqqwq77@gmail.com>:

  | `46458 <https:////gerrit.fd.io/r/c/vpp/+/46458>`_ [veC 90]: vlib: detect freed buffer‑chain on node dispatch for double‑free debug
  | `46643 <https:////gerrit.fd.io/r/c/vpp/+/46643>`_ [veC 91]: vnet: fix double-free in bcast fragment reassembly

**Ram Subramanian** <ram@meter.com>:

  | `46442 <https:////gerrit.fd.io/r/c/vpp/+/46442>`_ [VeC 64]: vnet: install missing vnet headers

**Robert Shearman** <robertshearman@gmail.com>:

  | `45957 <https:////gerrit.fd.io/r/c/vpp/+/45957>`_ [VEc 20]: vlib: ASAN-poison unallocated buffers
  | `45955 <https:////gerrit.fd.io/r/c/vpp/+/45955>`_ [VeC 35]: ip: fix adjacent packet overwrite with ip frags
  | `45954 <https:////gerrit.fd.io/r/c/vpp/+/45954>`_ [VeC 35]: ip: fix adjacent packet overwrite with ip6 frags
  | `46051 <https:////gerrit.fd.io/r/c/vpp/+/46051>`_ [VeC 35]: ip: fix punt socket rx when multiple FDs are ready
  | `44551 <https:////gerrit.fd.io/r/c/vpp/+/44551>`_ [VeC 45]: vppapigen: fix inconsistency in paths JSON
  | `46050 <https:////gerrit.fd.io/r/c/vpp/+/46050>`_ [VeC 67]: ip: fix ip mroute bulk insertion CLI for certain inputs
  | `46019 <https:////gerrit.fd.io/r/c/vpp/+/46019>`_ [vec 125]: misc: fix potential OOB read during flow hash calculations

**Ruben Herold** <ruben@puettmann.net>:

  | `47276 <https:////gerrit.fd.io/r/c/vpp/+/47276>`_ [VEc 3]: arp: fix reply for local address with adj-fib

**Ryan Wolfe** <rnwolfe@google.com>:

  | `46492 <https:////gerrit.fd.io/r/c/vpp/+/46492>`_ [VeC 40]: linux-cp: don't copy an unknown link speed to the host tap

**Samuel Benko** <sbenko@cisco.com>:

  | `45765 <https:////gerrit.fd.io/r/c/vpp/+/45765>`_ [VeC 157]: tls: propagate verify config for dtls

**Sergiy Bachynskyy** <sbachyns@cisco.com>:

  | `46206 <https:////gerrit.fd.io/r/c/vpp/+/46206>`_ [VeC 143]: ipfix: move to a plugin

**Shuzo Ichiyoshi** <deadcafe.beef@gmail.com>:

  | `46180 <https:////gerrit.fd.io/r/c/vpp/+/46180>`_ [VeC 116]: session: check event collector lookups
  | `46355 <https:////gerrit.fd.io/r/c/vpp/+/46355>`_ [VeC 123]: ip: fix fragmentation with negative buffer offset
  | `46178 <https:////gerrit.fd.io/r/c/vpp/+/46178>`_ [VeC 123]: session: validate app for async connect RPC
  | `46352 <https:////gerrit.fd.io/r/c/vpp/+/46352>`_ [VeC 125]: vppinfra: serialize VM map page size lookup
  | `46341 <https:////gerrit.fd.io/r/c/vpp/+/46341>`_ [VeC 128]: hsa: make TLS client CLI MP-safe
  | `46311 <https:////gerrit.fd.io/r/c/vpp/+/46311>`_ [VeC 129]: tcp: handle retransmitted SYN-ACK in TIME-WAIT

**Stanislav Zaikin** <zstaseg@gmail.com>:

  | `44249 <https:////gerrit.fd.io/r/c/vpp/+/44249>`_ [VEc 30]: fib: dump by src not only contributing routes
  | `47106 <https:////gerrit.fd.io/r/c/vpp/+/47106>`_ [Vec 31]: vnet: rewrite nodes to check available headroom

**Suresh Sundararaman** <suresh.serc@gmail.com>:

  | `47289 <https:////gerrit.fd.io/r/c/vpp/+/47289>`_ [vEC 4]: tests: add temporary core backtrace crash diagnostic
  | `46516 <https:////gerrit.fd.io/r/c/vpp/+/46516>`_ [vEC 4]: misc: surs patch to test CI infra
  | `46529 <https:////gerrit.fd.io/r/c/vpp/+/46529>`_ [VeC 100]: docs: Get the VPP Source

**Viacheslav Zakharchenko** <vzakharc@cisco.com>:

  | `45807 <https:////gerrit.fd.io/r/c/vpp/+/45807>`_ [Vec 136]: bfd: Introduce vppinfra/callback_data based vnet notifier for FIB/ADJ notifications
  | `45810 <https:////gerrit.fd.io/r/c/vpp/+/45810>`_ [Vec 137]: bfd: Extract to plugin

**Vladimir Lavor** <vlavor@cisco.com>:

  | `46268 <https:////gerrit.fd.io/r/c/vpp/+/46268>`_ [VeC 136]: vlib: expose error severity in stats segment

**Vladimir Ratnikov** <vratnikov@netgate.com>:

  | `45650 <https:////gerrit.fd.io/r/c/vpp/+/45650>`_ [VEc 8]: flowprobe: count based sampling support

**Vratko Polak** <vrpolak@cisco.com>:

  | `46703 <https:////gerrit.fd.io/r/c/vpp/+/46703>`_ [VeC 72]: buffers: make natural layout always default

**Wei Wang** <weiwa@cisco.com>:

  | `46085 <https:////gerrit.fd.io/r/c/vpp/+/46085>`_ [Vec 156]: tls: tls session resumption code and host stack tests

**Yang Liu** <numbksco@gmail.com>:

  | `46018 <https:////gerrit.fd.io/r/c/vpp/+/46018>`_ [Vec 148]: vppinfra: add loongarch64 architecture support

**Yuto Suzuki** <offside.items03@icloud.com>:

  | `45503 <https:////gerrit.fd.io/r/c/vpp/+/45503>`_ [VEc 5]: ip6-nd: update secondary RA prefixes for subnets
  | `45504 <https:////gerrit.fd.io/r/c/vpp/+/45504>`_ [VEc 5]: ip6-nd: support RDNSS option in IPv6 RA

**amodenko+sbg-github@cisco.com** <amodenko+sbg-github@cisco.com>:

  | `47919 <https:////gerrit.fd.io/r/c/vpp/+/47919>`_ [VEc 10]: vlib: preserve worker timers during node refork

**marek zavodsky** <mazavods@gmail.com>:

  | `48155 <https:////gerrit.fd.io/r/c/vpp/+/48155>`_ [VEc 0]: http: 100 Continue support

**niklesh** <nikleshparshaboina@gmail.com>:

  | `45016 <https:////gerrit.fd.io/r/c/vpp/+/45016>`_ [veC 54]: cnat: add scope_id to session key
  | `46546 <https:////gerrit.fd.io/r/c/vpp/+/46546>`_ [VeC 97]: vlib: re-base the timing wheel when arming an empty wheel

**steven luong** <sluong@cisco.com>:

  | `45756 <https:////gerrit.fd.io/r/c/vpp/+/45756>`_ [Vec 38]: vcl: fix crash when closing listener with pending accepts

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
authors          139
maintainers      120
committers       6
abandoned        0
================ ===

