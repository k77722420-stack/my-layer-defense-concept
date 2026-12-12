# My Layer Defense Concept

## From the ground up protection under my layer design

**By Ken Blum** — design record, written down December 11, 2026
**Status:** A living design record. Each layer is marked honestly as **BUILT** (it exists and has been used), **PROVEN** (built and tested), or **PLANNED** (designed, not yet built). Nothing in this document claims a finished system.

---

## The one idea underneath all of it

**Hold your own keys.**

Most home setups rent everything — cloud storage from one company, security from another, AI from a third — and hold nothing themselves. This design runs the other way: local first, owned at every layer, with each layer able to protect the ones above it. That is defense in depth with sovereignty as the point: if any single layer fails, the ones below it still stand, and the keys never leave the owner's hands.

A second rule governs this whole repository: **publish the pattern, never the instance.** The design, the principles, and the build log are public. Live specifics — addresses, ports, network maps, credentials — are never published. The pattern is the gift; the instance stays home.

---

## The layers, from the ground up

### Layer 1 — The ground: hardware
The machines everything stands on. Today: a Chromebook running the whole stack inside its Linux environment (about 2.6 GiB of usable RAM — a real limit, designed around, not hidden). **PLANNED:** a Lenovo Pro laptop in January 2027 (cash in hand, no financing) as the bottleneck-breaker; the next step after it is a cellular SIM module, giving the system its own connection — no cable, no data center.

### Layer 2 — The network
The roads between machines. Rules: the main home router (Midco) is **never flashed or modified** — the lab never risks the house's connection. Lab networking experiments (OpenWrt) belong on a separate, cheap, supported travel router bought for that purpose. Private access between devices runs over **Tailscale** — a private mesh — instead of open ports facing the internet.

### Layer 3 — Virtual machines
**QEMU/KVM** virtual machines isolate work: what happens inside a VM stays inside it, and a broken or compromised VM can be discarded without touching the host. **BUILT:** the first VM, *kenvm* (Alpine Linux), on November 23, 2026 — its own disk, boots independently. This layer is also the safe room for security study: experiments, including the honeypot simulation, run inside VMs on a closed lab network.

### Layer 4 — Containers
**Docker + Portainer.** Services run in containers — each service in its own box, managed from one dashboard. **BUILT:** running since the home cloud build, November 22, 2026.

### Layer 5 — My own cloud
**Nextcloud**, self-hosted at home (built November 22, 2026, in Docker). This layer replaces rented trust: files and backups live on the owner's own hardware. It is also the growth path for the AI's memory — the local store stays primary, and as memory outgrows local storage it extends into the owner's own home clouds, never into a stranger's.

### Layer 6 — The AI
**Duality AI + CERE ("Sarah")**, designed local-first: the working model (llama3.2:1b) runs on the owner's own machine and **needs no internet to think**. CERE is the predictive memory wraparound — built to predict and correct, never to decide. Bigger models wait for the bigger machine (Layer 1); the design does not pretend otherwise.

### Layer 7 — Encryption and keys
Memory backups are encrypted (GPG) before they rest. **PROVEN:** on November 25, 2026, the encrypted backup of the CERE study files passed a full restore test — **24 of 24 files recovered** — with the **private key held by Ken only**. Honest limits, stated once and plainly: data in active use is briefly readable in working memory (true of every system), and a lost key means lost memory. The key discipline is the price of the sovereignty in Layer 5 — and it is paid knowingly.

### Layer 8 — Endpoint security stack
Ken's named stack for the machines themselves: **Bitdefender + Huntress**, with Chrome as the main browser and Vivaldi as the second. Status: **DESIGN** — named in the December 5, 2026 stack record as the intended stack for the laptop build.

### Layer 9 — The decoy: the honeypot
**PLANNED — build date January 5, 2027.** A honeypot is a decoy system that exists to be probed: it holds **no real data** and offers **no path onward** to anything real. In this design it sits in front of the AI layer — anything looking for the real system finds the decoy first, and every knock on it is a lesson in who is knocking and how. Standing rules for the decoy, fixed in advance: it is a **watch post, never a weapon** — it never attacks back; it only observes systems the owner owns; its first run is a **closed VM simulation** (Study Project #1) before it ever faces a live network.

### Layer 10 — The watching: Wireshark observability
**PLANNED — built beside the honeypot, January 2027.** Wireshark watches the lab's network traffic so the other layers don't have to take their own word for anything: what actually crossed the wire is recorded, and the record is what gets studied. This layer is the design's conscience — the same dated-records discipline the owner applies to his businesses, applied to packets.

### Across all layers — the human layer
The owner holds the keys, gives the consent, and makes the final calls. Work follows a maker/checker pattern: one builds, another checks, the owner decides. Every action is dated and recorded. No layer in this design outranks the person it protects.

---

## Build status at a glance (December 11, 2026)

| Layer | Piece | Status |
|---|---|---|
| 1 | Chromebook stack | BUILT / in daily use |
| 1 | Lenovo Pro laptop + cellular module | PLANNED — January 2027 |
| 2 | Tailscale private mesh | BUILT |
| 2 | OpenWrt lab router | PLANNED — separate hardware, main router never touched |
| 3 | kenvm (QEMU/KVM, Alpine) | BUILT — Nov 23, 2026 |
| 4 | Docker + Portainer | BUILT — Nov 22, 2026 |
| 5 | Nextcloud home cloud | BUILT — Nov 22, 2026 |
| 6 | Duality + CERE, local-first | BUILT — small local model; grows with Layer 1 |
| 7 | GPG backup + restore test | PROVEN — Nov 25, 2026, 24/24 |
| 8 | Bitdefender + Huntress | DESIGN — named stack, Dec 5, 2026 record |
| 9 | Honeypot decoy | PLANNED — Jan 5, 2027 |
| 10 | Wireshark observability | PLANNED — with the honeypot build |

## Honest gaps

- The layers are proven **one at a time**, not yet tested as one integrated stack. Integration testing is future work, and this record will say so until it happens.
- The operator is one person. Until the January laptop lands, the hardware is one Chromebook. The design names these limits instead of decorating them.

## What's next

1. **January 5, 2027:** honeypot build + Wireshark observability, starting as a closed VM simulation (Study Project #1) with a full written record.
2. **January 2027:** Lenovo Pro laptop; the stack rebuilt stronger on it; cellular module after.
3. Integration: test the layers as one system, and record what breaks.

---

*Ideas are shared freely, per Ken's standing open-source principle: "they're gifts for humanity." The design is the gift. The live instance — its addresses, ports, and keys — is not part of the gift and is never published.*
