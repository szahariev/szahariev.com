---
title: "Two tenants, one CIDR"
slug: two-tenants-one-cidr
description: "Why cloud operators share private DNS fleets, when to keep them dedicated, and how one Linux resolver keeps overlapping tenant networks apart."
date: 2026-12-07
lastmod: 2026-12-07
draft: false
socialImage: images/writing/two-tenants-one-cidr.png
socialImageAlt: "Two tenant networks send identical DNS requests to one resolver. A separate socket for each network selects its private answer."
cardImage: images/writing/two-tenants-one-cidr.png
compactTables: true
---

When a cloud operator brings a tenant's network onto the platform, that
network needs somewhere to send its private DNS queries. The tenant might
already use `10.42.0.0/24`. So might the next tenant. Neither should have
to renumber a working network just to get names for its internal services.

The operator can give each tenant a separate resolver fleet, or run one fleet
for several tenants. Sharing saves some of the cost of running another set of
replicas. But now the same DNS process has to answer a question from one
network without looking at the private records of another.

In the lab, two clients sent byte-for-byte identical DNS queries from the
same IP and port. One resolver still gave each client its own answer.

## Dedicated or shared DNS

A dedicated fleet serves one tenant, or a group of networks that the operator
is willing to run together. Tenants that need a separate rollout schedule or
don't want to share a resolver process can have their own fleet. A dedicated
fleet can still share hosts or an upstream. If those are part of the isolation
requirement, they need to be separated too.

{{< diagram src="two-tenants-one-cidr-fleets.svg" compact=true caption="The tenant networks can keep the same addresses in either mode. The choice is whether their DNS views live in separate resolver fleets or in the same one." >}}

A shared fleet avoids reserving a separate set of replicas for every tenant.
Take two small tenants whose combined traffic fits on a pair of resolvers.
With two replicas per fleet, that's two processes to run and update instead
of four. The query load hasn't gone away. What you save is the fixed cost of
keeping the extra instances running. The trade-off is that a bad rollout or
a tenant that exhausts the pool's capacity can affect both networks. And if
the resolver picks the wrong view, it can return another tenant's private
record or reveal a name that shouldn't be visible.

Both tenants' zone data also lives in the same process. Routing the queries
through separate sockets doesn't protect either tenant's records if that
process is compromised.

I'd want a sovereign cloud control plane to support both modes. The operator
should decide which networks can share a fleet and which need dedicated
replicas. The control plane should connect each network to the chosen fleet
and associate that attachment with a DNS view containing only the zones the
network may use. The resolver trusts that attachment to identify the network,
not an address or tenant name supplied by the client.

## Why the source IP isn't enough

[Private IPv4 addresses can be reused](https://www.rfc-editor.org/rfc/rfc1918.html#section-3).
In my test, each tenant had a client at `10.42.0.10` and a DNS endpoint at
`10.42.0.53`. Both clients asked for `api.svc.test.`. The source IP was
accurate in both networks, but it couldn't tell the resolver which network
the request came from. The destination IP was identical, and an ordinary DNS
question doesn't carry a network identifier.

In [split DNS](https://www.rfc-editor.org/rfc/rfc9499.html#section-6), the
same name can have different answers depending on who asks. A DNS view is the
server's configuration for one group of clients. The question is how to choose
the right view when the network addresses are identical.

In this lab each tenant has one network. In a real deployment the right scope
might be a virtual network rather than a customer. Two networks owned by the
same customer can still have different answers for `api.svc.test.`.

## How I built the shared resolver

I built one replica of the shared design in a Linux lab. The aim was to test
how a single process handles queries from both networks, not how the fleet
scales or fails over. The replica had a DNS endpoint in each tenant network,
private zone data for each view, and one upstream for eligible queries outside
the private zones.

Each client ran in its own network namespace and reached the replica over a
separate virtual Ethernet link. On the resolver side, I attached each link to
its own [VRF](https://docs.kernel.org/networking/vrf.html), short for virtual
routing and forwarding. The two VRFs kept separate routing tables, so a route
for `10.42.0.0/24` pointed to a different link in each table.

{{< diagram src="two-tenants-one-cidr.svg" fullsize="images/writing/two-tenants-one-cidr.png" caption="Each virtual Ethernet link leads to a different VRF. The resolver uses the sockets in that VRF to select a DNS view." >}}

The resolver opened one UDP socket and one TCP listener per VRF, all at the
same IP and port. The order matters: bind the socket to the VRF device first,
then to the DNS address.

```python
sock.setsockopt(socket.SOL_SOCKET, socket.SO_BINDTODEVICE, b"vrf-a\0")
sock.bind(("10.42.0.53", 53))
```

I associated each socket with a view when opening it. Linux selected the
socket in the VRF where the query arrived. The handler got its view from the
socket instead of trying to infer it from `10.42.0.10`. TCP connections kept
the view of the listener that accepted them. UDP replies went out through the
same bound socket. In the capture, both replies went back through the link
their query arrived on.

I kept `udp_l3mdev_accept` and `tcp_l3mdev_accept` at `0`. That matters because
enabling them lets unbound sockets receive traffic from VRFs. For TCP, the
[kernel docs](https://docs.kernel.org/networking/vrf.html#applications) don't
guarantee which listener wins if both a VRF-bound listener and an unbound
one can accept a connection.

## A name that exists for only one tenant

A plain `dig` query for `api.svc.test.` returned a different address in each
network. To make the requests identical, I then fixed the client port and
the DNS transaction ID on both sides. The answers didn't change.

I also put `only-a.svc.test.` in A's view and `only-b.svc.test.` in B's. For
each name, I looked it up first where it existed and then from the other
network. A name that exists in A's view can still be absent from B's.

| Query in `svc.test.` | Tenant A | Tenant B |
|---|---|---|
| `api A` | `10.42.0.21` | `10.42.0.22` |
| `only-a A` | `10.42.0.31` | `NXDOMAIN` |
| `only-b A` | `NXDOMAIN` | `10.42.0.32` |
| `api AAAA` | `NOERROR`, no answer | `NOERROR`, no answer |

A missing record isn't the same as a missing name. `NXDOMAIN` means the name
doesn't exist in that view. In this lab, `api.svc.test.` existed but had no
`AAAA` record, so that lookup returned `NOERROR` with an empty answer. That's
a NODATA response. Both kinds of negative answer were authoritative and
included the zone's SOA record, as described in
[RFC 2308](https://datatracker.ietf.org/doc/html/rfc2308#section-3).

I repeated the checks over [DNS over TCP](https://www.rfc-editor.org/rfc/rfc7766.html).
Both clients connected before either sent a DNS question. The capture showed
both connections using `10.42.0.10:53000` to `10.42.0.53:53`, one on each
link. I reused those connections for the rest of the TCP checks. The answer
stayed tied to the view that accepted the connection, even though the
addresses and ports were identical.

## A private miss stops at the private zone

Both views owned `svc.test.`. In this setup, a miss under that suffix is a
negative answer from the selected view. It is not a reason to search another
view or to ask an upstream server that doesn't own the zone.

To check that forwarding worked, I asked for `status.shared.test.` from both
networks. The name is outside the private zone. A second DNS process
on loopback returned `192.0.2.80`. Before I stopped that process, its log
showed four queries per run, one per tenant and transport, all for that name.
None of the private questions reached it.

Then I stopped the upstream and ran the checks again. The private replies
didn't change, but the forwarded name returned `SERVFAIL`. Restarting the
upstream brought back the forwarded answer without a resolver restart.

{{< diagram src="two-tenants-one-cidr-upstream.svg" compact=true caption="Both tenants saw this pattern over UDP and TCP. Only the forwarded answer changed." >}}

The clients checked 516 replies across three runs. The packet captures
confirmed that the TCP connections had identical addresses and ports, and
that the same `A` query got the right answer on each link over UDP and TCP.
The upstream logs showed only queries for `status.shared.test.`. The runs
used fresh containers on one Linux kernel. The upstream ran locally with no
internet access, and there was no NAT or proxy between the clients and
resolver.

## What I'd check before sharing a resolver

Start at the point where traffic from the networks comes together. If a proxy
or NAT makes both requests arrive at the same listener with nothing left to
distinguish them, the resolver can't work out where they came from. A distinct
destination address per network may be enough: [BIND views](https://bind9.readthedocs.io/en/latest/reference.html#view-block-definition-and-usage)
can match the destination as well as the client.

The socket is only where the resolver learns the view. A shared cache that
distinguishes entries only by name, type and class would treat the two
`api.svc.test. A` replies as interchangeable. Include the view when caching
private answers, including `NXDOMAIN`. The lab didn't have a cache, so I'd
run the same checks against a real deployment with its cache enabled.

I'd also test a case the lab didn't cover: a private suffix configured for
one view but not another. Decide what to return before treating an unconfigured
zone as a reason to forward. Otherwise, a rule that keeps misses local in a
configured zone says nothing about where a request for that suffix goes from
a different view.

Sharing replicas doesn't mean sharing an upstream. If networks need different
upstreams or different rules about what can leave the private DNS service,
keep that forwarding policy with the view.

To check the whole path, I'd send the same questions from two actual tenant
networks, then look at both the answers clients got and the questions their
upstreams received. Getting two correct IPs back is a useful start. Getting
the right negative answers without forwarding private names is the check I'd
keep in a regression test.
