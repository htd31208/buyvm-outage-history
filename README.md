# BuyVM LowEndTalk: Is It Down Often, Is Support Reliable, and What 15 Years of Threads Say Before You Buy? (KVM Slice Price Table + Outage Timeline)

LowEndTalk's long-run read on BuyVM is warm about the hardware and prickly about communication. A customer of eight-plus years wrote in June 2021 that the hardware nodes are the same in every location and that he gets consistent performance wherever the box sits. The complaint that keeps returning is quieter and more specific: during an outage, nobody tells you what is happening. On 3 November 2026 a customer reported a VPS that had been down for more than four hours while the status page stayed unchanged.

So the pre-purchase questions worth answering are these. Which slice do you start with, what have fifteen years of threads actually established, what did the November outage look like from the customer side, and does the well-known 2018 complaint still apply to the terms you would sign today?

> **Quick pick:** if you have already decided on BuyVM, go straight to the store and compare the current lineup. The 12GB slice, quoted at $45 / $50 / $56, is the smallest tier whose price I could verify from public posts. Smaller slices do exist, but their current prices cannot be confirmed from public posts. 👉 [see the current KVM Slice lineup and prices](https://my.frantech.ca/aff.php?aff=7343)

## The four KVM Slice tiers with prices I could verify

A LowEndTalk thread titled "BuyVM.net: Price Adjustments", posted 15 October 2026, lists these four plans.

| Plan | RAM | Dedicated CPU cores | Prices as posted | Order |
| --- | --- | --- | --- | --- |
| KVM Slice 12GB | 12 GB | 3 | $45 / $50 / $56 | [check the 12GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 16GB | 16 GB | 4 | $60 / $66 / $75 | [check the 16GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 20GB | 20 GB | 5 | $75 / $83 / $95 | [check the 20GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| KVM Slice 24GB | 24 GB | 6 | $90 / $100 / $115 | [check the 24GB slice](https://my.frantech.ca/aff.php?aff=7343) |

Read that price column carefully. Each plan carries three figures and the thread does not say what the three columns mean, whether they are terms, locations, or old and new pricing, and it does not state the currency. Treat them as three quotes sitting side by side, not as a monthly rate you can budget against until you see the number on the order page.

The other gap is the bottom of the range. BuyVM's own product page refers to 512MB and 1GB instances when it prices the backup addon, so the small slices are real, but no current price for them appears in anything I could verify. Full tiers and their live prices are on the store page: 👉 [compare every current BuyVM plan](https://my.frantech.ca/aff.php?aff=7343)

One cost that does not show up in the table: automatic backups are a paid addon priced at 10% of the instance's base price, or $0.50/month on the 512MB and 1GB instances, according to BuyVM's product page. If backups are part of your plan, add that before you compare prices with anything else.

## What LowEndTalk has actually said, 2011 to 2026

The value of reading LET on BuyVM is the length of the sample, not any single thread. These are the posts that keep surfacing.

- **August 2011.** A customer who joined on 3 August 2011 with the OV-128 package wrote in February 2012 that he had been "really hesitant" before buying. That package name no longer exists; today's line is called KVM Slice, so old threads are not a guide to current specs.
- **November 2011.** A thread titled "Going to leave Buyvm" described the node as "very bad". The same poster came back to say Francisco is a nice guy, wasn't sure whether he had done something, and the node seemed better afterwards.
- **January 2013.** A thread describes "some of the most bizarre customer service I've ever seen from any company". The poster guessed the cause was the owner moving LA servers to LV and possibly using temporary workers. That is the poster's speculation, not something anyone confirmed.
- **November 2018.** The "Dissapointed with BuyVM" thread, covered in detail below.
- **June 2021.** A customer of 8+ years said he had "been kept happy" and that performance is consistent across locations because the hardware nodes are the same in each one.
- **November 2026.** An outage thread that is mostly about silence rather than downtime.

## The 3 November 2026 outage, from the customer's side

The original post: the VPS "came back up about 40 minutes ago, after being down for more than 4 hours", and the night before, its "primary WAN eth device remapped", which "caused a whole host of issues". The same poster asked for the status page to be kept updated "for this kind of thing".

Two more quotes from the thread describe the experience better than a summary can. One customer wrote that he does not expect 100% uptime, "or even 99%", but that BuyVM could keep customers informed and give an ETA. He added that one outage lasting over a day turned out to be a mistake on BuyVM's end, and that he could have been back up in about 30 minutes instead of 24+ hours. Another wrote that the customer backend was back but there was no update and VMs were showing unknown status: "Just left in the dark."

What this means for a buyer: the boxes come back, and the information often arrives late or not at all. If you run anything where a four-hour outage is a real problem, you need your own monitoring and a fallback, because the status page may not be the thing that tells you.

## Does the 2018 "Disappointed with BuyVM" thread still apply?

That thread gets quoted as proof that BuyVM is unreliable. It says nothing of the sort, and its author opens with "I am not calling BuyVM a scam". It is worth splitting into three parts, because only one of them is a live risk you can still check.

### The bandwidth clause

The author said he was told before paying that the plans now came with unmetered bandwidth and that his planned ~5TB a month was fine even on the cheapest plan. After paying he was told the unmetered allowance could switch back to 500GB at any time, even mid-billing-cycle, with extra bandwidth at $2.50 per TB. He then worked out that a $4.00 monthly plan could become $26.50 if he needed nine more terabytes.

Nothing in the material I checked confirms or denies that this is how the policy works today. BuyVM's current product page still advertises unmetered bandwidth on KVM slices without stating a number, and the acceptable use policy is where a limit would be defined. If you plan to push multiple terabytes a month, read that policy and get an answer in writing before you pay, because this is the one 2018 complaint that could still cost you money. 👉 [check current plans and terms before ordering](https://my.frantech.ca/aff.php?aff=7343)

### The refund and the deleted ticket

The rest of that thread is a 2018 support story. His Las Vegas plan was recreated but the network stayed dead, he was told a technician would take several hours to arrive, he asked for a refund, got it, but the first day was not refunded. When he pushed for that day, he says the reply was no, the ticket was deleted and the account deleted. He explicitly said this was not Francisco, and that Francisco had been helpful when asked directly.

Whether a first-day charge would be refunded today is not something I can verify, and one angry 2018 thread is not a policy. Ask the question in a ticket before ordering if the answer changes your decision.

### What the terms say today about disputes

This part is current and rarely mentioned in reviews. BuyVM's terms state that chargebacks and payment disputes result in immediate suspension of all services on the account until the dispute is removed, and that the account is barred from placing further orders; the billing department may also terminate all services without compensation. The same terms reserve the right to cancel or suspend access at any time for any reason without notice, with a pro-rata refund of the remaining period if the cancellation happens without cause.

The practical reading: if a billing disagreement starts, a card dispute is the fastest way to lose the whole account. Open a ticket first.

## Who BuyVM fits, and who it doesn't

Buy it if you want the same hardware performance in each location, you are comfortable running an unmanaged box yourself, and you accept that an occasional outage may run for hours with little warning. The 8+ year customer's point about identical nodes across locations is the strongest argument in the brand's favour, and it is the reason people stay.

Skip it if any of these describe you. You need a written uptime guarantee with service credits, and nothing I checked includes one, so ask before ordering. You need someone to notify you during an incident rather than you checking a status page. You want a refund handled without friction when something goes wrong on day one. Or you need managed support, since these are self-managed servers.

## FAQ

### Is BuyVM down right now?

Check the server status page in the customer portal, then check whether a current LET thread has reports from other customers. Do not rely on the status page alone: customers in the November 2026 thread specifically complained it was not updated during the incident. Test your own box first if the portal itself is up.

### Is BuyVM a scam?

No, and the harshest thread in this article says so directly. The 2018 author wrote "I am not calling BuyVM a scam" twice. The complaints across fifteen years are about provisioning problems, refund handling and silence during outages, which are ordinary hosting complaints, not fraud.

### Does BuyVM still offer unmetered bandwidth?

The current product page still advertises unmetered bandwidth on KVM slices. What "unmetered" means in practice, and whether the 2018 fallback to 500GB with $2.50/TB overage can still happen, is not something public posts settle. Read the acceptable use policy and confirm with support before committing to a high-traffic workload.

### How consistent is performance between locations?

The most useful data point is the 2021 review from a customer of 8+ years, who wrote that hardware nodes are the same in each location, that disk and CPU performance is consistent, and that he expects and receives the same performance everywhere. That is one experienced customer's assessment, not a benchmark.

### Are backups included in the price?

No. Automatic backups are a paid addon at 10% of the instance's base price, or $0.50/month on the 512MB and 1GB instances, per BuyVM's product page. Budget for it if you would not want to rebuild from scratch.

## Before you order

Match the slice to the job. A single small site or a VPN endpoint does not need 12GB of RAM and three dedicated cores; start at the bottom of the range and only move up when you are actually short of memory. A workload that genuinely needs 12GB or more is where the verified pricing starts, and the 16GB slice at $60 / $66 / $75 is the step up most people would weigh against the 12GB one.

Then confirm two things in writing before you pay. First, the current bandwidth terms, especially if you expect to move multiple terabytes a month, since the only concrete numbers in circulation come from a 2018 thread. Second, whether a refund would include the first day if the server does not work on delivery, because that was the exact point of the 2018 dispute.

If both answers are acceptable, order here: 👉 [start with the smallest BuyVM slice that fits your workload](https://my.frantech.ca/aff.php?aff=7343)
