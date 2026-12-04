# vast.ai rtx 4090 price: what one card costs per hour, why your quote differs from mine, and which rental type to pick

An RTX 4090 on Vast.ai starts at **$0.347 per GPU-hour** on demand, which works out to **$249.62** if you keep one running for 30 days straight. A minimum interruptible bid starts at **$0.087**, and the typical on-demand listing sits closer to **$0.47**. Those three figures were all read on 3 December 2026, and they measure three different things.

Vast.ai is a marketplace. Hosts set their own GPU, storage and bandwidth rates, and the platform publishes no price list, so no single number is "the" price. Anyone who tells you a 4090 costs $0.28 an hour is quoting the cheapest listing on the board (the floor). Anyone who says $0.93 is quoting a certified datacenter. Both can be right on the same afternoon.

Below: the three rental types with prices, what 1× through 16× instances cost per GPU-hour, a breakdown of the four price scopes floating around, the real monthly bill, and the host metrics that decide whether a $0.405 card beats a $0.544 one.

> **Quick answer:** If your job can save checkpoints, bid interruptible and pay from **$0.087/hr**. If it has to run continuously, take on-demand at **$0.347–$0.47/hr**. If you'll keep the same instance for a month or more, start on-demand and then prepay that instance for up to 50% off. Don't prepay before the instance exists; reserved pricing attaches to one machine, not to your account.
>
> 👉 [See the live RTX 4090 offers on Vast.ai](https://cloud.vast.ai/?gpu_name=RTX%204090&ref_id=893641)

## The three ways to rent a 4090, and what each costs

Vast.ai doesn't sell subscription tiers. The equivalent structure is three rental types crossed with two supply layers (Community Cloud hosts and Secure Cloud datacenter partners). Here is the whole menu for an RTX 4090.

| Rental type | RTX 4090 price | Can it be interrupted? | Best for | Live offers |
| --- | --- | --- | --- | --- |
| On-demand | from **$0.347/GPU-hr** on verified machines (3 Dec 2026, 14:58 UTC); typical **$0.47** | No | Jobs that must keep running | [Rent on-demand](https://cloud.vast.ai/?gpu_name=RTX%204090&ref_id=893641) |
| Interruptible (bid) | from **$0.087/GPU-hr**, about 75% below on-demand | Yes, when outbid or when someone rents the machine on demand | Training and batch jobs that checkpoint | [Place a bid](https://cloud.vast.ai/?gpu_name=RTX%204090&ref_id=893641) |
| Reserved (prepay an existing instance) | up to **50% off**, scaling with commitment length | No, same priority as on-demand | One instance held for weeks or months | [Compare hosts first](https://cloud.vast.ai/?gpu_name=RTX%204090&ref_id=893641) |

Two details matter here. An interruptible instance that gets outbid isn't destroyed: it pauses, keeps its data, and resumes when your bid has priority again. And reserved pricing can't be bought directly. You rent on demand, then click the discount badge on that instance's card and pick a prepaid period.

Inside Secure Cloud, single-card RTX 4090 listings have been tracked at **$0.93/hr** (one live read on 3 Dec 2026, 18:34 UTC, on machines showing full availability for the following week), against $0.51/GPU-hr for an 8-card Secure Cloud machine in the UK. You pay for the datacenter tier, not the silicon.

## What 1×, 2×, 4× and 8× RTX 4090 instances cost

Multi-GPU instances usually come in cheaper per GPU, and you're billed for the whole machine whether or not every card is busy. These are on-demand per-GPU rates recorded on 2–3 December 2026:

| GPUs per instance | $/GPU-hr | Instance $/hr |
| --- | --- | --- |
| 1× | $0.383 | $0.383 |
| 2× | $0.321 | $0.642 |
| 3× | $0.801 | $2.403 |
| 4× | $0.388 | $1.552 |
| 5× | $0.480 | $2.400 |
| 6× | $0.601 | $3.606 |
| 8× | $0.414 | $3.312 |
| 10× | $0.467 | $4.670 |
| 12× | $0.493 | $5.916 |
| 14× | $0.620 | $8.680 |
| 16× | $0.571 | $9.136 |

The pattern isn't a volume discount curve. A 3-card instance at $0.801/GPU-hr costs more than double a 4-card at $0.388, because those are different hosts with different hardware, not tiers on a rate card. If you need eight cards, $3.31/hr for the machine is a real option; if you need two, $0.64/hr total is the cheapest way onto a 4090 that isn't a single-card bid.

## Why the number you saw elsewhere doesn't match

Four scopes get quoted interchangeably, and they shouldn't be.

**Floor.** A price tracker reading the market hourly on 3 December 2026 (16:20 UTC) put the cheapest on-demand 4090 at **$0.28** and the median at **$0.47**. That $0.28 is the single lowest listing on the board at that moment, and it may be one machine in one region with one slot free.

**Verified floor.** The lowest on-demand rate among verified machines that were actually free at 14:58 UTC on the same day was **$0.347**, with interruptible from **$0.087**. Slightly higher than $0.28 because it filters for verification and availability.

**Specific configurations.** A provider-tracking table updated 2–3 December lists Vast.ai's RTX 4090 at **from $0.321/GPU-hr across 11 configurations**, with a single-card configuration at **$0.383**. The spread from $0.321 to $0.801 across GPU counts is the same spread as the table above.

**Concrete instances.** The live console on the same days showed single RTX 4090 offers at $0.405 (Hungary, 99.84% reliability), $0.537 (Ireland, 99.920%), $0.544 (Spain, 99.88%) and higher, up to roughly $1.89 on a low-reliability host. Every one of those is a real bookable price, and every one carries "plus bandwidth."

So: **$0.28–$0.35 is the floor, $0.36–$0.47 is typical, around $0.5 is where a good verified single card actually sits, and $0.93 is the datacenter tier.** Older trackers from mid-November 2026 quoted $0.27–$0.37 for the same card, which is consistent with a market that drifts week to week rather than a set price.

## What a month actually costs

At the $0.347 verified floor, 720 hours of on-demand RTX 4090 comes to **$249.62**. At the $0.383 single-card configuration rate it's about **$275.76**. Neither number is your bill, because GPU time is only one of three meters.

- **Storage is billed by the gigabyte for as long as the instance exists, including while it's stopped.** Stopping releases the GPU; the disk stays on the host and keeps charging. Delete the instance to stop it.
- **Bandwidth is billed per byte, upload and download.** Host rates vary widely, so check the per-TB figure before you pull a 70B model or a multi-hundred-gigabyte dataset.
- **Disk size is fixed when the instance is created.** You cannot grow it later, so size it for the dataset plus checkpoints on the first attempt.

All three rates are host-set, and hovering over an offer's price shows the breakdown before you commit.

The interruptible floor of $0.087/hr would be about $62.64 for 720 hours, but that assumes you never get outbid, which is not how bidding works. Treat it as a discount on work that tolerates pauses, not as a monthly price.

Reserved is where the arithmetic gets counterintuitive. The discount tops out at 50%, and prepaid credit is locked to that one instance and cannot move to another host. Cancel early and Vast.ai claws back the discount you've already used plus a **5% fee**, then refunds the remainder. Adding a small prepayment mid-term recalculates the discount and can make it worse. Long commitment only pays off if you're certain about the host and the workload.

👉 [Check each offer's storage and bandwidth rates before you commit](https://cloud.vast.ai/?gpu_name=RTX%204090&ref_id=893641)

## Same card, four times the price: how to pick a host

The console sorts by **DLP/$/hr** (throughput per dollar per hour) by default, not by price. The cheapest listing is often not the first row, and the most expensive card is often not the fastest.

What actually separates two RTX 4090s at $0.405 and $0.544:

- **PCIe generation and lane count.** x16 at PCIe 4.0 gives about 25.6 GB/s; x8 gives about 12.2 GB/s. For training jobs that shuttle data to and from the GPU, that difference shows up in throughput well before the hourly rate does.
- **Reliability score.** Listings in the same session ranged from 94.7% to 99.92%. A host that drops 5% of the time costs you more than a 20% higher hourly rate.
- **Verified badge.** Verified hosts have passed Vast.ai's checks; unverified ones are cheaper for a reason.
- **Disk throughput and network.** Observed disk speeds ranged from 1.2 to 30 GB/s and bandwidth from 287 to 2253 Mbps. Dataset loading and checkpoint writes both depend on the first number.
- **Max CUDA version.** Listings showed caps between 12.8 and 13.4, which decides whether your framework build runs at all.

The RTX 4090 itself is 24GB of GDDR6X on Ada Lovelace, 16,384 CUDA cores, 512 Tensor cores, 1008 GB/s of memory bandwidth and a 450W board power. Console listings report 81.4 to 83.0 TFLOPS for a single card. If your model fits in 24GB, the card is not your bottleneck; the host around it is.

👉 [Browse verified 4090 hosts and compare DLP/$](https://cloud.vast.ai/?gpu_name=RTX%204090&ref_id=893641)

## When Vast.ai isn't the right answer

A 29-provider price table updated 3 December 2026 ranked Vast.ai **#6** on RTX 4090 hourly price. Cheaper verified listings existed at Packet AI ($0.136), Salad Cloud ($0.150), EverXCloud ($0.170), OctaSpace ($0.226) and Lium.io ($0.300). At or above Vast.ai's level: Novita AI ($0.335), Akash Network ($0.340), Runpod ($0.340), OpenRelay ($0.350), Fluence Cloud ($0.364), Aquanode and FastInfra ($0.374), CloudGPU and Koi Compute ($0.390), gpu.ai ($0.410).

On 8-card machines, another tracker listed Matpool at $0.33/GPU-hr for a single card and Fluence at $0.39/GPU-hr for eight.

If your only criterion is the lowest possible hourly number for a short job, those providers win on paper. Vast.ai's case rests on supply: hundreds of 4090 offers across many regions and GPU counts, per-second billing, and an auction mechanism that lets a price-sensitive job pay a quarter of the on-demand rate. If you need a signed SLA, a fixed rate card you can put in a budget spreadsheet, or compliance paperwork, a marketplace is the wrong shape of product regardless of price.

## Is the 4090 still the right card? What else is on the platform

On-demand starting prices on 3 December 2026, same marketplace:

- RTX 5090, 32GB: **$0.427** (typical $0.67)
- RTX 3090, 24GB: **$0.147**
- RTX 5080: **$0.187**
- RTX 5070 Ti: **$0.151**
- RTX 5060 Ti: **$0.079**
- RTX 4060 Ti: **$0.077**
- RTX 3060: **$0.053**
- RTX PRO 6000 S, 96GB: **$1.333**
- RTX PRO 6000 Max-Q: **$0.80**
- RTX PRO 6000 WS: **$1.133**
- RTX PRO 5000: **$0.60**

The 5090 at $0.427 is roughly 20% more than a mid-range 4090 for 8GB more VRAM and a newer architecture, which makes it the obvious pick when a model sits just over the 24GB line. The 3090 at $0.147 is the budget answer for inference where memory bandwidth matters more than compute. The PRO 6000 cards at $0.60–$1.33 are for 48–96GB workloads that won't fit on any consumer card.

## FAQ

**Is Vast.ai billed hourly or per second?**
Prices are quoted per hour, and the GPU is billed per second while the instance runs. Your balance updates every few seconds.

**Why am I still charged when the instance is stopped?**
Stopping releases the GPU but not the disk. Storage keeps billing on the host's machine until you delete the instance.

**What's the minimum deposit?**
$5, by card through Stripe or with crypto via BitPay or Crypto.com. You can save a card for automatic top-ups. If your balance hits zero, instances stop automatically; with a card on file Vast.ai charges it to cover the negative balance and keeps your data, without one the instances and data are eventually deleted.

**Can an interruptible instance be killed mid-run?**
It's paused when someone outbids you or rents the machine on demand, and resumes automatically once your bid has priority again. Data is preserved while paused. Save checkpoints and expect interruptions.

**Can I get money back on a reserved instance?**
Yes, partially. You get the unused prepaid balance minus the discount you've already received plus a 5% fee; the figure appears in the delete dialog before you confirm. Spent credit isn't refundable. Unspent credit can be requested through the site's chat, and Vast.ai's docs say that's refundable in most cases.

**Can I change an instance's rental type after renting?**
No. On-demand instances can be converted to reserved for a discount, but you can't switch an interruptible instance to on-demand.

## Which one to pick

Match the rental type to how the job fails, not to how long it runs.

- **One-off job that can checkpoint (fine-tune, sweep, batch inference):** bid interruptible from $0.087/hr and accept pauses.
- **Continuous training or serving for days:** on-demand at $0.347–$0.47/hr on a verified host with reliability above 99.5%.
- **The same instance for a month or longer on a host you've already tested:** on-demand first, then prepay that instance for up to 50% off, and only prepay what you're confident you'll use.

Before you click rent, confirm two things on the offer card: the per-TB bandwidth rate, and a disk size large enough for the dataset plus checkpoints, since it can't be resized later.

👉 [Open the RTX 4090 listings and compare live prices](https://cloud.vast.ai/?gpu_name=RTX%204090&ref_id=893641)
