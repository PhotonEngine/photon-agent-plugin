---
title: Frequently Asked Questions
url: https://doc.photonengine.com/fusion/v2/troubleshooting/faq
product: fusion
version: v2
language: en-us
description: "Photon FAQ: choosing between Fusion, Quantum and Realtime, Photon Cloud, billing and CCU questions, plus answers to the most common technical issues."
timestamp: 2026-08-19
---

# Frequently Asked Questions

#### Which Photon product is the right one for me?

The answer to this depends mostly on your project and team.
Generally, we suggest to use either [Fusion](https://www.photonengine.com/slides/fusion) or [Quantum](https://www.photonengine.com/slides/quantum), which are our most advanced client solutions.

For a quick overview, both product sheets contain the product picker "Quadrant":

- [Quadrant in Fusion slides](https://www.photonengine.com/slides/fusion#quadrant)
- [Quadrant in Quantum slides](https://www.photonengine.com/slides/quantum#quadrant)

Feel free to reach out to us for any questions.

## Photon Cloud

### Is Photon Cloud down?

Our **[Photon Cloud Status Page](https://www.photonengine.com/status)** shows the current and past status per product.

We also announce status updates on our Discord servers.

### Is there a default Photon Cloud region?

Actually, there is no default region. Clients know the Name Server address for the Photon Cloud. They are global and used to provide an up to date region list for the given AppId.

Clients will ping each region and identify the "Best Region", which has the lowest latency.

If none of the regions can be pinged successfully, the first region of the list is used.

#### Is it possible to disable some regions?

Yes.
It works by defining a "Region Allow List" without the "disabled" regions.
Read more about the "[Dashboard Regions Filtering](https://doc.photonengine.com/fusion/v2/connection-and-authentication/regions#region-allowlist)".

### Can we get a list of all Cloud servers / IPs?

Such a list does not exist as the Photon Cloud is changing too frequently. Servers get added or removed and even new regions show up from time to time. This means it is impossible to add the Photon Cloud (as a whole) to an allow-list.

It is a different topic for an **Enterprise Cloud**. We'd discuss this via mail.

Apps within the **Photon Industries Circle** can rely on the host name for allow-listing: **\*.photonindustries.io**. Make sure to use `ns.photonindustries.io` as "Server" to connect to.


## Photon Fusion


## Billing

#### Do you have special offers for students, hobbyists or indies?

No, but all our products have a free tier and a one-off entry-plan.
We also usually take part in Unity's asset store sales and occasionally give vouchers to lucky ones.

#### Can I combine more than one 100 CCU plan for a single Photon application?

No.

The 100 CCU plans are not stackable with each other. Only one can be applied per AppId.
They can be combined with paid subscriptions and contribute to the CCU for their duration.
They do not automatically renew.

In case you need more CCU for a single app, the next higher plan is the 500 CCU one.
If you subscribe to a monthly or yearly plan, then you will still keep the 100 CCUs for 12 months on top of / in addition to the CCU from your monthly/yearly plan.

One exception to this rule are the Free100 plans for Quantum and Fusion. These can be combined with 100 CCU coupons from the Unity Asset store (Quantum Plus and Fusion Plus).

#### How much traffic is included in my Photon plan and what happens if my app generates traffic beyond the included limit?

Photon Public Cloud and Premium Cloud plans include 3GB per CCU.

For example, a monthly plan with 1,000 CCUs includes 3 TB of traffic per month.

If your app generates more traffic, we will automatically send a heads up via email. You will receive an automatically generated overage invoice at the end of the month at your Photon account email address. The invoice amount is based on the following calculation:

> Total traffic - included traffic = overage traffic (in GB)

Traffic is calculated with $0.05 / $0.10 per GB depending on the Photon Cloud region used. This invoice is automatically charged to your credit card on file.

#### What happens if the Peak CCU exceeds the booked CCU of my Photon Cloud plan?

If you subscribed to a 500 CCU / 1,000 CCU / 2,000 CCU plan, “CCU burst” is automatically activated for your application. The Photon Cloud will allow more CCU than you booked to deliver the best possible experience for your users.

Once the burst kicks in, you are obliged to upgrade to the required subscription tier within 48 hours, according to the terms agreed upon.

If you do not upgrade, we will send an “overage invoice” to your Photon account email address and charge each CCU above your subscribed plan with a fee of $0.75 / $1.00 (based on the used SDK) per CCU. This invoice is automatically charged to your credit card on file.

Photon charges the “Peak CCU”, which is the sum of the peak CCU per region added up in a given month. Please make sure to upgrade even if the usage decreases after reaching its peak to avoid increased overage charges.

When on the Premium Cloud plan and you exceed 2000 CCU (Gaming) or 50 CCU (Industries), we will send an “overage invoice” and charge each CCU above your subscribed Premium plan according to overage prices listed on the product website. This invoice is automatically charged to your credit card on file.
