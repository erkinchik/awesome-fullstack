> [!tip] Это справочник
> Учить и повторять — по новым страницам: [[00 Сети]]. Здесь — полные детали, на которые ведут ссылки «Подробно в справочнике».

# Networking — CS Core

> [!important]
> How bytes actually get from one machine to another. The cleanest mental model (borrowed from Cloudflare): **sending data is like mailing someone a jigsaw puzzle.** You smash it into pieces, each piece travels its own route and arrives out of order, and something on the far side reassembles it. That "something" is TCP. For the *browser's* full journey (DNS → TLS → HTTP → render) see [[_Справочник/frontend/Browser Request Lifecycle/What Happens When You Type a URL and Press Enter?|What Happens When You Type a URL]]; this file is the plumbing underneath.

> **Related:** [[_Справочник/frontend/Browser Request Lifecycle/What Happens When You Type a URL and Press Enter?|URL → render]] | [[_Справочник/backend/rest-api|REST & protocols]] | [[operating-systems]]

---

## Table of Contents

| # | Topic | Priority |
|---|-------|----------|
| 1 | [[#The layered model (OSI vs TCP/IP)]] | 🟡 Medium |
| 2 | [[#IP addresses, ports, packets]] | 🔴 High |
| 3 | [[#TCP — the reliable part]] | 🔴 High |
| 4 | [[#The 3-way handshake]] | 🔴 High |
| 5 | [[#TCP vs UDP]] | 🔴 High |
| 6 | [[#NAT and private addresses]] | 🟡 Medium |
| 7 | [[#Why HTTP/3 ditched TCP for UDP]] | 🟢 Easy |

---

## The layered model (OSI vs TCP/IP)
🟡 Medium

Networking is built as a stack of layers, each one only talking to its neighbors, each wrapping the data with its own label. You don't need all seven OSI names — you need the split:

- **IP (network layer)** gets a packet to the right **machine**.
- **TCP/UDP (transport layer)** gets it to the right **program** on that machine (via ports) and decides how reliable it should be.
- **Everything above** (HTTP, TLS) is your app's business.

| Job | Layer | Examples |
|-----|-------|----------|
| Your app's data | Application | HTTP, DNS, TLS |
| Right program + reliability | Transport | **TCP, UDP** (ports) |
| Right machine | Network | **IP** |
| Actual wire/radio | Link | Ethernet, Wi-Fi |

> [!tip]
> "OSI has 7 layers, TCP/IP collapses them into 4" is all most interviews want. The insight that matters: **IP finds the computer, ports find the app.**

---

## IP addresses, ports, packets
🔴 High

- **IP address** — the building's street address. IPv4 (`142.250.72.14`) ran out of numbers; IPv6 has effectively infinite.
- **Port** — the apartment number inside the building. `443` = HTTPS, `80` = HTTP, `53` = DNS, `22` = SSH.
- Together, a connection is pinned down by four things: **your IP + your port + their IP + their port**. That 4-tuple is how one server on port 443 keeps thousands of users straight — each has a different (IP, port) on their end.
- **Packet** — your data chopped into small chunks, each routed on its own, possibly arriving scrambled.

---

## TCP — the reliable part
🔴 High

Raw IP is a flaky mail service: pieces get lost, duplicated, or show up out of order. **TCP** is the diligent assistant on both ends who makes it feel reliable:

- **Nothing lost** — every chunk gets an acknowledgement (**ACK**); anything unacknowledged gets **re-sent**.
- **In order** — each chunk is numbered, so the receiver rebuilds the original order even if pieces arrive shuffled.
- **Won't flood you** — the receiver says "I can take this much more" (flow control), and TCP backs off when the network is congested.

The cost: TCP has to set up a connection first (next section) and track all this state. Reliability isn't free.

---

## The 3-way handshake
🔴 High

Before *any* real data, TCP does a quick three-step "can you hear me?" so both sides agree they're connected:

1. **SYN** — client: "hey, I want to talk, I'll start counting at X."
2. **SYN-ACK** — server: "got it, I'll start at Y."
3. **ACK** — client: "got your Y — go."

> [!tip]
> That handshake costs a **full round trip before your first byte** — and HTTPS piles the TLS handshake on top. This latency is the entire reason keep-alive, connection reuse, and HTTP/3's faster setup exist. See [[_Справочник/frontend/Browser Request Lifecycle/03 TCP Handshake & TLS|TCP Handshake & TLS]].

---

## TCP vs UDP
🔴 High

The two ways to send, and the trade-off in one table:

| | TCP | UDP |
|---|-----|-----|
| Vibe | a phone call | shouting postcards |
| Setup | handshake first | just send |
| Reliable? | yes — ordered, nothing lost | no guarantees |
| Speed | slower, more overhead | fast, barely any |
| Used for | web, email, file transfer | video calls, games, DNS |

Why would anyone *want* UDP's "no guarantees"? For live video, a packet that's 200 ms late is **useless** — re-sending it just delays everything behind it. Better to drop it and keep going. Sometimes *on time* beats *complete*.

---

## NAT and private addresses
🟡 Medium

There aren't enough IPv4 addresses for every device, so most gadgets don't have a public one. **NAT** lets a whole home/office share a single public IP.

- Your devices use private addresses (`192.168.x`, `10.x`) that don't exist on the public internet.
- Your router rewrites outgoing packets to use its own public IP and remembers who asked, so it can route the reply back.
- Side effect: nobody outside can start a connection *to* you directly — which is why peer-to-peer apps (video calls, games) need tricks (STUN/TURN) to punch through.

---

## Why HTTP/3 ditched TCP for UDP
🟢 Easy

TCP's strict "deliver everything in order" has a nasty side effect called **head-of-line blocking**: lose one packet and *everything behind it* has to wait for the re-send — even data that already arrived fine. HTTP/2 runs many streams over one TCP connection, so a single lost packet stalls *all* of them.

HTTP/3 fixes it by rebuilding reliability on top of **UDP** (a protocol called QUIC). Now each stream is independent — one lost packet only stalls its own stream — and the connection sets up in fewer round trips.

> [!tip]
> The lovely irony: HTTP/3 picked "unreliable" UDP *specifically so it could do reliability better than TCP* — per stream instead of per connection. Ties to [[_Справочник/backend/rest-api|REST API & protocols]].

---

## Sources & further reading
- [What is TCP/IP? — Cloudflare Learning (the jigsaw-in-the-mail analogy)](https://www.cloudflare.com/learning/ddos/glossary/tcp-ip/)
- [What is the OSI Model? — Cloudflare Learning (plain English)](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
- [What is the Internet Protocol? — Cloudflare Learning](https://www.cloudflare.com/learning/network-layer/internet-protocol/)
- [High Performance Browser Networking — Ilya Grigorik (free, when you want to go deep)](https://hpbn.co/)
