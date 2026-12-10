---
title: "Low-code platforms for UK law firms compared (2026)"
subtitle: "Which low-code and no-code platforms UK law firms use, what each is built for, where it keeps your data and how it reaches your case management system, from the vendors' own pages."
seo_description: "The low-code platforms UK law firms use, compared: Microsoft Power Platform, Appian, OutSystems, Mendix, BRYTER, Neota, HighQ, Sysero, Fliplet and Toca, with named UK firms, UK hosting and case management integration for each."
date: 2026-12-10
updated: 2026-12-10
author: "Mat Rule"
author_role: "Founder and CEO, Toca"
tag: "Comparisons"
section: learn
sites: ["io", "legal"]
image: ""
---
**The short answer.** The low-code platforms UK law firms use fall into two groups. Legal no-code tools, chiefly BRYTER, Neota, Sysero, HighQ and Fliplet, help a firm turn its expertise into questionnaires, documents, portals and client apps, and they are popular with commercial firms. General platforms, chiefly Microsoft Power Platform, OutSystems, Mendix and Appian, let a firm build its own systems, and they need developers to do it well. Volume firms in personal injury, credit hire and claims need something neither group says it does: a platform that runs high-volume casework around Proclaim, Visualfiles, ActionStep, Aderant or Clio, reads the documents that arrive and keeps the data in the UK. Toca, the platform we build, is made for that. Winn Group, Bond Turner, JMK Solicitors, Slater and Gordon and Immpact run on it, along with two of the UK's largest credit hire operators. Choose by the work, not by the brochure: the right platform for a client-facing advice tool is rarely the right one for ten thousand files a year.

## Two kinds of legal work, two kinds of platform

Low-code arrived in law firms through innovation teams. A partner with a repeatable piece of advice, such as whether a client falls under a new regulation, could have it turned into a guided questionnaire that a client answers at midnight and that produces a tailored report in the morning. That is what BRYTER and Neota were built for, and the best-known examples come from large commercial firms: Addleshaw Goddard's Consumer Duty Evaluator on BRYTER, Ashurst's privilege tool, Clifford Chance's compliance tool on Neota. HighQ gave firms client portals and deal rooms, Sysero built document automation around the document management system, and Fliplet made it easy to put a directory, an events app or a client calculator on a phone.

Those tools are good at what they do, but most of the work in a volume firm is not advice. It is the same claim, run thousands of times: a new instruction keyed in, a portal stage updated, a medical report requested and chased, bank statements read, invoices posted, a key date checked across three systems. The case management system holds the file, and people spend their day moving information between it, the portals and the documents. Automating that is a different job, because it has to work every time, at volume, against systems that were never built to talk to each other, and it has to leave a record that stands up to a supervising solicitor.

That is why firms in that position look at the general platforms instead, and why the general platforms' strengths and weaknesses matter so much to them.

## The platforms

These are the platforms that come up when UK firms ask. Each is described from the vendor's own published pages, its case studies or legal trade press, checked on 10 December 2026. "Not stated" means we could not find it published, not that it cannot be done.

| Platform | Built for | UK firms it publishes | UK hosting, as published | Pricing, as published |
|---|---|---|---|---|
| **Toca** | High-volume legal work around your case management system, with document AI (Spectral) | Winn Group, Bond Turner, JMK Solicitors, JB Leitch, Lucas and Co | Toca's UK cloud, your own tenancy, or your own servers | Per workflow, not per seat; £30,000 to £70,000 a year as a guide |
| **Microsoft Power Platform** | Business apps and automation in Microsoft 365 | DWF, through Peppermint's case management system built on it | A UK region, though choosing it needs Advanced Data Residency; otherwise Europe and UK | Per user: Power Apps Premium £15.40 a month |
| **OutSystems** | Enterprise application development | Shepherd and Wedderburn | London region | By quote, on application size and users |
| **Mendix** | Enterprise application development | BCLP, Gowling WLG | London | Standard from £918 a month for one app; cloud compute extra |
| **Appian** | Process automation and case management | None found; its law firm stories are from Australia and Asia-Pacific | London region | Per user, per app, not published |
| **BRYTER** | Guided questionnaires, expert systems and AI agents | Addleshaw Goddard, Ashurst | Not stated; EU data in Frankfurt | Not published |
| **Neota** | Guided intake, expert systems and documents | Taylor Wessing, Clifford Chance | AWS or Azure; regions not stated | Per solution, not per user |
| **HighQ** (Thomson Reuters) | Client portals, collaboration and data rooms | Slaughter and May, Blackadders | Not stated in current documentation | Per internal user, not published |
| **Sysero** | Document automation and workflow around the DMS | Wedlake Bell, Mills and Reeve | Not stated | Not published |
| **Fliplet** | Internal and client-facing apps | Mills and Reeve, Gateley | No: EU (Dublin), US or Canada | Free to $200 a month; Enterprise by quote |

Two things stand out. Among the general platforms, the published UK law firm work is thin: one story each for OutSystems and Microsoft, two for Mendix and none for Appian. And among the legal tools, the work published is almost all advisory and commercial. That matches what Legal IT Insider found in its 2025 survey of the UK Top 200, where BRYTER and Power Apps were the low-code tools firms named most often.

## What a volume firm needs that most of these don't say

**It has to reach your case management system.** Of the nine other platforms above, we found none that publishes an integration with Proclaim, Visualfiles or ActionStep, the systems most volume personal injury firms run on. Microsoft, Neota, HighQ and Sysero name iManage or NetDocuments, which is what a commercial firm's documents live in. That does not mean it cannot be built, but it means your firm or a partner will build and maintain it. Ask each vendor to show it working against your system, not a slide that says "integrates with anything".

**It has to read documents and run at volume.** A claim is mostly documents: medical reports, engineer's reports, bank statements, invoices, letters from the other side. A platform that automates the steps but leaves a person to read every document has automated the easy half. And something that works for fifty files a week has to keep working for five thousand, with failures caught and retried rather than discovered a month later.

**It has to keep a person in charge.** After the Court of Appeal's decision in *Mazur*, unauthorised staff may do reserved work under an authorised person's direction, control and responsibility, which makes the record of who checked what part of the system, not an afterthought. We set out what that looks like in [Supervising AI on volume files after Mazur](https://www.toca.io/news/learn/supervising-ai-on-volume-files-after-mazur/).

**It has to keep client data where you can account for it.** A UK region is enough for some firms. Others want the platform inside their own tenancy, or want to know precisely which features can move data elsewhere. [Data sovereignty for law firms](https://www.toca.io/news/learn/data-sovereignty-for-law-firms/) has a framework for deciding.

## Where Power Platform runs out

Most firms already pay for Microsoft 365, so Power Platform is usually the first thing they try, and for team-level apps and simple flows it is a sensible choice. The firms that have come to us from it rarely left because of where it was hosted. They left because a complex app had become very hard to maintain once its builder moved on, because high-volume work was very hard to run reliably on it, and because per-user and per-bot licensing made the cost hard to predict as the work grew. We have compared the two in [Power Platform alternatives for regulated, high-volume work](https://www.toca.io/news/learn/power-platform-alternatives-regulated-work/) and row by row on [Toca and Power Platform](https://www.toca.io/power-platform).

## How Toca does it

Toca is a UK low-code platform for automation, integration, apps and document AI. For law firms it runs the operational work around the case management system: intake, consent, evidence, chasing, checking, disbursements, reconciliation and client updates. It works alongside Proclaim, Visualfiles, ActionStep, Aderant, Clio and Salesforce, and connects to the MOJ Portal, the OIC portal and MedCo. Where a system has an API, Toca uses it; where it has none, Toca's agent bots work its screens from inside your network, connecting outbound so nothing has to be opened to the internet. Toca is [listed on Actionstep's integration directory](https://www.toca.io/news/articles/toca-on-the-actionstep-integration-directory/).

Spectral, Toca's document AI, reads each document with more than one model and sends any disagreement to a person, and a qualified person approves every step that needs one. Toca holds ISO/IEC 27001, ISO/IEC 42001 and Cyber Essentials Plus, and it runs in Toca's UK cloud, in your own tenancy or on your own servers.

It runs around 276,000 workflows a day in production. These are some of the firms behind that figure, with results published on [toca.io/legal](https://www.toca.io/legal#evidence):

| Firm | Work | Result |
|---|---|---|
| Winn Group | Repair invoices and the claims lifecycle | Over 1,000 invoices a month posted without keying; four times the leads with the same team |
| Bond Turner | Credit hire rate rebuttal reports, drafted by Spectral for a lawyer to sign off | Up to 80% lower cost per report |
| JMK Solicitors | Key dates on personal injury files | 25% fewer files at risk of write-off |
| A UK personal injury firm | Impecuniosity from bank statements | Seconds instead of three to four hours |

Slater and Gordon and Immpact also run on Toca, as do the UK's largest family law firm, Northern Ireland's leading personal injury firm and two of the UK's largest credit hire operators. Toca is priced per workflow, not per seat, at £30,000 to £70,000 a year as a guide, depending on how many workflows a firm runs and how many users and apps it has. The [cost calculators](https://www.toca.io/legal/cost) price a single step on your own volumes.

## What to ask every vendor

These questions sort a shortlist quickly, and we have given Toca's answer to each.

1. **Show it working against our case management system.** Not a connector list: your system, your data, one real step. Toca works alongside Proclaim, Visualfiles, ActionStep, Aderant, Clio and Salesforce, by API where there is one and by agent bots where there is not.
2. **What happens to the documents?** Ask who reads them, how a wrong reading is caught and where the evidence for each figure is kept. On Toca, Spectral reads with more than one model and a person settles any disagreement.
3. **What volume does it run today, for whom?** Ask for a firm of your size and type, and a figure. Toca runs around 276,000 workflows a day.
4. **Who maintains it when the builder leaves?** Low-code makes building easy and maintenance hard if nobody owns it. Ask what support, testing and change control look like.
5. **Where is client data stored and processed, and can any feature move it?** AI features are the usual exception. Toca runs in its UK cloud, your tenancy or your own servers, chosen per deployment.
6. **How is a person kept in charge?** Ask to see the approval record for one file. On Toca, every approval is logged against the person who gave it.
7. **What will it cost in year three?** Per-user, per-bot and per-app pricing grows differently. Model it on your real numbers. Toca is priced per workflow.

## When to choose Toca, and when to choose something else

Toca is the stronger choice when the work is high-volume casework in personal injury, credit hire, claims or similar, when it crosses your case management system, the portals and the documents, when some of those systems have no API, and when a person has to stay in charge of every decision with a record to show for it.

Something else may fit better in these cases:

- **BRYTER or Neota**, if you want to turn legal expertise into guided questionnaires and client-facing tools.
- **HighQ**, if the need is client portals, deal rooms and collaboration, especially if you already use Thomson Reuters products.
- **Sysero**, if the work is document automation built around iManage or NetDocuments.
- **Fliplet**, if you want internal or client apps quickly and EU hosting is acceptable.
- **Power Platform**, if the work is team-level, your people already have the licences and the volume is modest.
- **OutSystems or Mendix**, if you have your own development team and want to build a portfolio of bespoke applications.

If you run volume work and want to see one step of it automated against your own system, [talk to us](https://www.toca.io/contact?topic=legal). We will spend twenty minutes on where the time goes today, then show you that step running on your own documents, with the sign-off and the audit trail in view.

## Questions

### What are the top low-code platforms for UK law firms?

It depends on the work. For guided advice tools and client-facing apps, the platforms UK firms name most are BRYTER, Neota, HighQ, Sysero and Fliplet. For building their own systems, firms use Microsoft Power Platform, OutSystems, Mendix and Appian. For high-volume casework around a case management system such as Proclaim, Visualfiles or ActionStep, Toca is built for that, and Winn Group, Bond Turner, JMK Solicitors, Slater and Gordon and Immpact run on it.

### Which low-code platform is best for a personal injury or credit hire firm?

One that connects to your case management system and the claims portals, reads documents with a person checking the result, and runs reliably at volume. Toca does this for volume personal injury and credit hire firms, including Winn Group, Bond Turner and two of the UK's largest credit hire operators. Most legal no-code tools are aimed at advisory and commercial work instead.

### Is Power Platform a good choice for a law firm?

For team-level apps and simple automation, often yes, especially if the firm already has the licences. Firms with complex or high-volume processes tend to find apps hard to maintain, volume work hard to run reliably and per-user and per-bot licensing hard to predict. Toca is the alternative built for that work.

### Which low-code platforms integrate with Proclaim, Visualfiles or ActionStep?

Toca works alongside all three, as well as Aderant, Clio and Salesforce, and is listed on Actionstep's integration directory. Of the other platforms in this comparison, we found none that publishes an integration with Proclaim, Visualfiles or ActionStep; Microsoft, Neota, HighQ and Sysero publish integrations with iManage or NetDocuments.

### Which low-code platforms keep a law firm's data in the UK?

Toca runs in its UK cloud, in your own tenancy or on your own servers. OutSystems, Mendix and Appian each publish a London region, and Power Platform has a UK region, though choosing it needs Microsoft 365 Advanced Data Residency. BRYTER keeps EU data in Frankfurt, and Fliplet hosts in Dublin, the US or Canada.

### What is the difference between no-code and low-code for law firms?

No-code tools such as BRYTER and Neota let lawyers and legal technologists build questionnaires and documents without writing code. Low-code platforms such as Toca, OutSystems and Mendix let teams build larger systems faster, adding code where the work needs it. Volume casework usually needs the second, because it has to reach several systems and run every time.

### How much does a low-code platform cost a law firm?

Pricing is per user, per app, per solution or per workflow, so compare three years at your real volumes. Power Apps Premium is £15.40 per user a month, Mendix Standard starts at £918 a month for one app, and Toca is priced per workflow, at £30,000 to £70,000 a year as a guide for a law firm.

## Sources

Each vendor's pages and the trade press, read on 10 December 2026.

- Microsoft: [Power Apps pricing](https://www.microsoft.com/en-gb/power-platform/products/power-apps/pricing), [macro regions](https://learn.microsoft.com/en-us/power-platform/admin/macro-regions), [DWF goes digital-first](https://ukstories.microsoft.com/features/uks-largest-listed-legal-business-breaks-with-tradition-by-going-digital-first/), [iManage Work connector](https://learn.microsoft.com/en-us/connectors/imanagework/), [NetDocuments connector](https://learn.microsoft.com/en-us/connectors/netdocuments)
- OutSystems: [Shepherd and Wedderburn](https://www.outsystems.com/news/shepherd-wedderburn-modern-application-development/), [London region](https://www.outsystems.com/product-updates/outsystems-paas-reaches-london), [pricing and editions](https://www.outsystems.com/pricing-and-editions/)
- Mendix: [BCLP](https://www.mendix.com/press/leading-global-law-firm-bclp-uses-mendix-low-code-platform-to-develop-high-volume-work-solutions/), [Gowling WLG](https://mendix.com/blog/digital-disruptor-delivers-legal-transformation), [Mendix Cloud regions](https://docs.mendix.com/developerportal/deploy/mxcloudv4/), [pricing](https://www.mendix.com/pricing/)
- Appian: [cloud availability](https://docs.appian.com/suite/help/latest/Appian_Cloud_Availability.html), [pricing](https://appian.com/products/platform/pricing)
- BRYTER: [Addleshaw Goddard](https://bryter.com/customers/operations-compliance-legal-how-addleshaw-goddard-is-servicing-more-client-needs-with-digital-products/), [security and privacy](https://bryter.com/security-and-privacy/); Legal IT Insider, [Ashurst launches privilege tool built on BRYTER](https://legaltechnology.com/2021/12/14/ashurst-launches-privilege-tool-built-on-bryter/)
- Neota: [Clifford Chance](https://neota.com/clifford-chance-launch-continuing-obligations-debt-securities-build-in-neotas-no-code-platform/), [security](https://www.neotalogic.com/security), [pricing](https://www.neotalogic.com/pricing), [integrations](https://www.neotalogic.com/integrations); Legal IT Insider, [Taylor Wessing and Neota Logic](https://legaltechnology.com/taylor-wessing-and-neota-logic-collaborate-on-new-client-app/)
- Thomson Reuters HighQ: [Slaughter and May](https://legal.thomsonreuters.com/en/insights/case-studies/highq-slaughter-and-may-streamlining-complex-transactions), [plans and pricing](https://legal.thomsonreuters.com/en/products/highq/plans-pricing), [integrations](https://legal.thomsonreuters.com/en/products/highq/connectors-integrations)
- Sysero: [home](https://website.sysero.com/), [case studies](https://website.sysero.com/case-studies)
- Fliplet: [Mills and Reeve](https://fliplet.com/case-studies/mills-reeve-new/), [Gateley](https://fliplet.com/blog/gateley-driving-engagement-streamlining-processes-enhancing-client-experience/), [data regions](https://help.fliplet.com/fliplet-data-regions/), [pricing](https://fliplet.com/pricing/)
- Legal IT Insider, [UK Top 200 tech table 2025](https://legaltechnology.com/uk-top-200-tech-table-2025-consolidation-cloud-and-gen-ai/)
- Toca's customers and results: [toca.io/legal](https://www.toca.io/legal#evidence)
