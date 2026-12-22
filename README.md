# Unraid vs TrueNAS: which one fits the drives you already own, what $49 really buys, and the limits that decide it (full plan comparison)

Unraid costs **$49, $109 or $249 once**; TrueNAS Community Edition costs nothing at all. Pick Unraid when your drives are mismatched sizes and you want to add one at a time forever. Pick TrueNAS when you can buy drives in matched sets and want the filesystem itself to find and repair corruption.

A 4TB drive from an old desktop, two 8TB drives bought a year apart and a 12TB upgrade is a working Unraid array today: the 12TB becomes parity, the other three contribute their full capacity. The same shelf on TrueNAS is a mirror of the two 8TB drives plus two drives waiting for partners. If that describes your pile of disks, the storage question is settled before price or apps come up, and the rest of this page is about the money and the fine print.

> **Quick pick:** most home servers should start with **Unraid Starter at $49 one-time** — six storage devices with parity included, perpetual license, one year of updates. Step up to **Unleashed at $109** only if you will pass six drives. If the box will still be running in five years, **Lifetime at $249** is the cheaper route in the end. 👉 [Check the current Starter price and what it limits](https://unraid.net/pricing?via=a68991)

If you already own four matched drives and the data is irreplaceable, buy nothing: TrueNAS Community Edition is free, has no device limit, and protects data in a way Unraid's main array cannot. That is the honest version of this comparison, and it is why the two systems keep getting recommended to different people.

## The three Unraid licenses, and what each one actually allows

Every Unraid tier ships the same software. NAS shares, Docker containers, virtual machines, Community Applications, VPN and Tailscale access are all in the $49 license; the tiers differ only in how many storage devices you may attach and how long you receive updates.

| Plan | Price (one-time, USD) | Storage devices | Updates included | Purchase |
| --- | --- | --- | --- | --- |
| **Starter** | $49 | Up to 6, parity included | 1 year; optional $36/yr extension after | [Buy Starter](https://unraid.net/pricing?via=a68991) |
| **Unleashed** | $109 | Unlimited attached devices | 1 year; optional $36/yr extension after | [Buy Unleashed](https://unraid.net/pricing?via=a68991) |
| **Lifetime** | $249 | Unlimited attached devices | Included for the life of the product | [Buy Lifetime](https://unraid.net/pricing?via=a68991) |

Prices above are as listed on Unraid's own pricing and account pages in December 2026, in US dollars, per server.

"Unlimited" on the top two tiers means unlimited by license. The architecture still has ceilings, and they are worth knowing before you plan a 40-bay build:

| Tier | Parity-protected array | Named pools | Devices per pool | Total attached storage |
| --- | --- | --- | --- | --- |
| Starter | Up to 6, parity counts toward the 6 | Up to 6 | Up to 6 | Up to 6 |
| Unleashed | Up to 30 (28 data + 2 parity) | Up to 34 | Up to 200 | Unlimited |
| Lifetime | Up to 30 (28 data + 2 parity) | Up to 34 | Up to 200 | Unlimited |

The Starter limit is the one that catches people. Six devices includes the parity disk, so a single-parity array tops out at five data drives, and a dual-parity array at four. A six-drive build with two parity disks does not fit in the $49 tier, and moving up costs $60 more than Starter plus the difference on your existing key.

## What Unraid costs over five years

The one-time price is real, but the update extension is the number that decides between tiers. Starter and Unleashed include one year of updates; after that, continued major releases cost **$36 a year**, and it is optional.

Run the totals for a server you keep five years and want updated the whole time:

- **Starter:** $49 + four extensions ($144) = **$193**, still capped at six devices.
- **Unleashed:** $109 + $144 = **$253**, unlimited devices.
- **Lifetime:** **$249** flat, unlimited devices, updates forever.

Unleashed plus four years of extensions lands $4 above Lifetime, and Lifetime never asks again. The crossover is roughly four years of paid extensions after the included year. If you are buying for a box that will still be spinning in 2031, the $249 tier is the cheaper option even though it looks like the expensive one at checkout.

Let the extension lapse and nothing breaks. Your license is perpetual for the version you are running, and you keep receiving patch releases within your current minor version until that version reaches end of life; Unraid supports the two most recent public minor versions. What you lose at that point is security patches and new features. For a NAS exposed to the internet through Tailscale or a reverse proxy, that is the part that should decide it. 👉 [Buy Lifetime once and stop paying the $36 a year](https://unraid.net/pricing?via=a68991)

The free alternative is not a limited trial or a paid middle tier. TrueNAS Community Edition has no license, no device count and no update fee. Its paid sibling, TrueNAS Enterprise, is sold on iXsystems hardware with support and high availability, on the same codebase, and is not something a home user can buy separately. If your only reason to look at Unraid was cost, TrueNAS already costs zero.

## Mixed drive sizes: where the space goes

This is the difference that decides the purchase for most people. ZFS treats every disk in a vdev as if it were the size of the smallest one; Unraid's array gives each data disk its full capacity and puts the size constraint on the parity disk instead.

A four-disk lab test ran the same virtual disks through both systems: two 20GB and two 40GB drives. TrueNAS built a RAIDZ1 pool in about ten seconds and reported **55.6 GiB usable**, because both 40GB disks were counted as 20GB. Under Unraid's rules the same four drives work out to roughly **80 GiB** before filesystem overhead, with one 40GB disk as parity and 40 + 20 + 20GB as data. Call it 40% more usable space from identical hardware.

Scale that to real drives. Three 12TB drives give 24TB usable on either system with single parity. Add a spare 8TB to the TrueNAS side and it counts as nothing until you replace the 12TB drives around it; add it to Unraid and it joins the array at 8TB, provided parity is at least that large.

## Adding one disk at a time: what changed on the ZFS side

The old line that "ZFS can never grow" is out of date. RAIDZ expansion arrived in OpenZFS 2.3 and TrueNAS 24.10 onward, and it works with data on the pool: a fifth disk extended a four-wide RAIDZ1 while the pool stayed online, rewrote 27.5GB of existing data in under six minutes, and every test file still matched its checksum afterwards.

The catch is capacity, and it shows up twice. Usable space in that test went from 55.6 GiB to 69.3 GiB when a 40GB disk was added, not the 40GB you might expect, because the new disk still counts as 20GB inside the vdev and blocks written before the expansion keep their old data-to-parity ratio until rewritten. Free space climbs gradually as old data is rewritten or replaced. Parity level also cannot change after the fact.

Unraid has no such arithmetic. Any data disk up to the size of parity joins at full capacity, immediately.

A three-year plan makes the gap concrete, starting from three 12TB drives:

| Stage | Unraid, single parity | TrueNAS RAIDZ1 |
| --- | --- | --- |
| Start: 3 × 12TB | 12TB parity, 24TB data | 24TB usable |
| Year 1: add 12TB | **36TB** | Up to **36TB** after expansion, old data at the old ratio until rewritten |
| Year 2: add 2 × 18TB | 18TB becomes parity, the old 12TB parity becomes data: **66TB** | New 2 × 18TB mirror vdev: **54TB**; or widen the RAIDZ1, where each 18TB counts as 12TB → 60TB with 12TB of new capacity stranded |
| Failures survived | Any one drive | One per vdev |

Neither column is wrong. One treats the drives you happen to own as the plan; the other treats the pool layout as the plan and the drives as inputs to it.

## Bit rot: the one place the two systems are not equivalent

ZFS checksums every block and can repair a bad copy from parity or a mirror during a scrub. Unraid's traditional array cannot, because each data disk carries its own XFS filesystem with no data checksums, and a parity check has no way to tell which of two disagreeing blocks is the wrong one.

Unraid is not defenceless here. Its cache and named pools support ZFS natively (since 7.0) and BTRFS, both of which checksum data, and BTRFS can repair when a valid redundant copy exists. A common setup is bulk media on the parity array and anything irreplaceable on a small mirrored ZFS pool. What you cannot get is per-block self-healing across the whole array.

How much this matters depends on the data. A re-downloadable movie library can tolerate a flipped bit. Family photos, tax records and business files cannot, and that is the argument for paying nothing and running TrueNAS instead.

## Apps and VMs

Both run containers properly now. TrueNAS apps have been plain Docker and Docker Compose since the 24.10 release, with a curated catalog plus your own Compose files; any guide describing TrueNAS apps as Kubernetes is describing software from two years ago. Pointing the apps service at a pool took 16 seconds in testing, and installing Jellyfin from the catalog took 57 seconds, with the container using about 275 MiB.

Unraid's pull is Community Applications: a community-run catalog of **10,000+ apps and plugins**, mostly one-click templates, with Compose available through a plugin if you prefer stacks. It is richer and less curated than TrueNAS's catalog, which is both the appeal and the caveat.

Virtual machines are where Unraid is clearly ahead. Its KVM implementation is mature, with PCIe and USB passthrough as a headline feature, and Unraid's own documentation asks for at least 8GB of RAM if you plan to run VMs. TrueNAS reworked its VM subsystem in 25.04 and parts of it have carried experimental labels. If the NAS is also going to be your hypervisor, that difference matters more than either storage model.

One practical warning if you plan to virtualise: in an October 2026 comparison that ran both systems as Proxmox guests, TrueNAS completed every storage test, while Unraid booted but would not accept a license against the virtual TPM, returning error ENOFLASH3. Unraid licenses are tied to a boot device GUID, or to the motherboard TPM on 7.3 and later, and a virtual TPM is not the same thing.

## Boot time, RAM and idle behaviour

Neither system needs more than 8GB for a plain file server, and both reach a web interface in under 90 seconds from a cold start. The interesting part is where the memory goes.

| Measurement (median of 3) | TrueNAS | Unraid |
| --- | --- | --- |
| Cold boot to web UI | 77.5 s | 52.3 s |
| RAM in use at idle | 1,929 MiB | 1,940 MiB |
| Of which ZFS ARC | 526 MiB | 1,172 MiB |

Unraid boots about 25 seconds faster, and idle memory is a dead heat. Unraid's figure is mostly cache too: its internal boot pool is ZFS, so more than half of that 1,940 MiB is ARC that the kernel releases when something else needs it. TrueNAS grows its ARC aggressively once a pool is busy, which is normal ZFS behaviour and the reason extra RAM still buys TrueNAS performance.

On throughput, an Unraid array reads a file from the single disk holding it, so sequential reads do not scale with disk count the way a striped ZFS pool does. A cache or named pool closes that gap for most home workloads. TrueNAS's minimum spec is a two-core x86-64 CPU and a 16GB SSD for boot, with 8GB of RAM recommended for up to eight drives.

## Which one should you pick?

Read the row that matches your situation and stop there.

| Your situation | Pick | Why |
| --- | --- | --- |
| Mismatched drives, adding one at a time | Unraid | Full capacity per disk, no vdev geometry to plan |
| Matched drives, irreplaceable data | TrueNAS | Per-block checksums and self-healing scrubs, free |
| One box for storage plus a dozen apps | Unraid | 10,000+ app templates, gentler day-to-day |
| Dedicated storage, apps elsewhere | TrueNAS | A focused ZFS appliance with no license to buy |
| Serious VMs on the same box | Unraid | Mature KVM with PCIe passthrough |
| Media library where idle power matters | Unraid | Per-drive spin-down; a ZFS pool wakes as a whole |

A third option worth knowing about: plain Debian with OpenZFS gives you TrueNAS's storage model with no appliance layer, free, if you are comfortable owning scrubs, alerts and shares yourself. It is the same ZFS, without the web UI that makes TrueNAS approachable.

## Questions people actually ask

**Is Unraid free?** No. There is a 30-day trial with full functionality and no device limit, extendable twice by 15 days, and it needs an internet connection at boot to validate. After that it is $49, $109 or $249, one-time per server.

**Does Unraid stop working if I skip the $36 extension?** No. Starter and Unleashed are perpetual for the version you run, and you keep getting patch releases within your current minor version until it goes end of life. You stop getting new features and, eventually, security fixes.

**Can Unraid use ZFS?** Yes, for cache and named pools, with native ZFS pool support since 7.0. The main parity array is not ZFS, which is exactly why mixed drive sizes work there.

**Can TrueNAS mix drive sizes?** It can, but every disk in a vdev counts as the smallest one, and the pool carries a mixed-capacity warning. Buy matched drives or accept the waste.

**Is TrueNAS SCALE still a thing?** The SCALE name was retired in April 2025. The free product is now TrueNAS Community Edition, currently the 25.10 "Goldeye" line; the old FreeBSD-based CORE is in maintenance. Old forum posts and even ISO filenames still use the retired name.

**Is RAIDZ expansion reliable now?** It ships and it works with data on the pool, with two caveats: parity level is fixed, and pre-existing blocks keep their old data-to-parity ratio until rewritten, so reported free space lags the new width.

## Before you buy

Three things decide which Unraid license you need, and only one of them is about capacity.

Count devices the way Unraid counts them: parity included, boot device excluded. A four-drive build with two parity disks is six devices and fits Starter exactly; a fifth data disk pushes you to Unleashed. Second, plan the boot device before the build — a USB stick whose GUID holds the license, or, since 7.3, an internal SSD or NVMe with licensing tied to the motherboard TPM. Third, decide honestly how long the server lives. Under four years, Starter or Unleashed plus extensions is fine. Past five, Lifetime at $249 is the cheaper line item, and it removes the device cap at the same time.

Run the 30-day trial on your actual hardware first, especially if the NAS will be a virtual machine. That is the one scenario where Unraid's licensing has been reported to refuse to activate, and it is better to find out on day one than after you have migrated 20TB.

👉 [Start with the $49 Starter license, or price out Lifetime first](https://unraid.net/pricing?via=a68991)
