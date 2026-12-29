# DDTE 7-node lab

A 7-node lab companion for the [DDTE](https://github.com/segmentrouting/ddte) project. This lab features 7 XRd routers, two Linux hosts, Flex-Algo 128 and 129, advertised link delays, BMP to GoBMP, the Service Layer API, and SRv6 traffic engineering on the headends. DDTE's quickstart uses it to send a host's traffic over DDTE-computed paths, and later to program SR policies on r01 and r07.

## Topology

```
                   r02--r03--r04
                  /   \\  /    \
        h1 -- r01       X      r07 -- h2
                  \   / \\     /
                   \_r05__r06_/
```

The north ring is r01–r02–r03–r04–r07; the south path is r01–r05–r06–r07. The X is the pair of crossing links r02–r06 and r05–r04.

| Link | Interfaces | Affinity | Delay (us) |
| --- | --- | --- | ---: |
| r01–r02 | r01 Gi0/0/0/1, r02 Gi0/0/0/0 | red green | 10 |
| r01–r05 | r01 Gi0/0/0/2, r05 Gi0/0/0/0 | red | 10 |
| r02–r03 | r02 Gi0/0/0/1, r03 Gi0/0/0/0 | red green | 10 |
| r02–r06 (1) | r02 Gi0/0/0/2, r06 Gi0/0/0/1 | red green | 50 |
| r02–r06 (2) | r02 Gi0/0/0/3, r06 Gi0/0/0/3 | red green | 50 |
| r03–r04 | r03 Gi0/0/0/1, r04 Gi0/0/0/0 | red green | 10 |
| r04–r07 | r04 Gi0/0/0/1, r07 Gi0/0/0/1 | red green | 10 |
| r05–r04 | r05 Gi0/0/0/1, r04 Gi0/0/0/2 | red | 50 |
| r05–r06 | r05 Gi0/0/0/2, r06 Gi0/0/0/2 | red | 50 |
| r06–r07 | r06 Gi0/0/0/0, r07 Gi0/0/0/2 | red green | 10 |

- **Flex-Algo 128** uses delay, include-any **red**. Every core link is red, so 128 can use the whole mesh and prefers the 10us paths (north ring, r01–r05, r06–r07).
- **Flex-Algo 129** uses the IGP metric, include-any **green**. Only the `red green` links are in 129; r01–r05, r05–r04 and r05–r06 are red-only and stay out.

Host-facing interfaces (r01 and r07 Gi0/0/0/0) and Loopback0 have no affinity and no advertised delay.

## Hosts and locators

Routers are `.1` / `::1` on the CE LANs; hosts are `.2` / `::2`. Management is IPv4-only (`mgmt7`, `172.20.7.0/24`), so each host has an IPv6 default through its router: encapsulated packets are forwarded by the outer destination (an SRv6 SID such as `fc00:0:7::`).

| Host | CE LAN | IPv4 | IPv6 | Gateway |
| --- | --- | --- | --- | --- |
| h1 | r01 Gi0/0/0/0 | `10.101.1.2/24` | `fc00:0:101:1::2/64` | `10.101.1.1` / `fc00:0:101:1::1` |
| h2 | r07 Gi0/0/0/0 | `10.107.1.2/24` | `fc00:0:107:1::2/64` | `10.107.1.1` / `fc00:0:107:1::1` |

On each router N:

| Locator | Prefix | Algorithm |
| --- | --- | --- |
| MyLocator | `fc00:0:N::/48` | default IGP |
| MyLocatorAlgo128 | `fc00:1:N::/48` | 128 |
| MyLocatorAlgo129 | `fc00:2:N::/48` | 129 |

## DDTE integration

| What | Where |
| --- | --- |
| BMP to GoBMP at `172.20.7.1:5000` (mgmt7 gateway) | r05, r06 |
| `distribute link-state level 2` | r01, r02, r05, r06, r07 (r05 added here) |
| gRPC Service Layer on 57400 (existing) and named server `ddte-slapi` on 57777 | r01, r05, r06, r07 |
| `lslib-server` | r05, r06 |
| SRv6 TE, locator MyLocator, dynamic ub6-insert-reduced binding SID | r01, r07 |

r07 keeps its color route-policy and statics toward `fc00:0:20::/64` and `fc00:0:30::/64` on h2.

## Deploy

Same host requirements as `../xrd/` (XRd image `ios-xr/xrd-control-plane:25.4.2`, containerlab, KVM). From this directory:

```
sudo containerlab deploy -t topology.yaml
```

Give the routers (r01 to r07) 2–3 minutes, then:

```
ssh cisco@172.20.7.201   # r01, pw cisco123
docker exec -it h1 ping -6 -c 3 fc00:0:107:1::2
```

Destroy with `sudo containerlab destroy -t topology.yaml --cleanup`.
