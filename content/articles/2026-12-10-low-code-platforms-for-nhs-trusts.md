---
title: "Low-code platforms for NHS trusts compared (2026)"
subtitle: "Which low-code platforms NHS trusts use, what each has published about NHS work, how it reaches e-RS and the EPR, and what DTAC, DCB0129, DCB0160 and DSPT ask of the apps you build."
seo_description: "The low-code platforms NHS trusts use, compared: Microsoft Power Platform, OutSystems, Appian, ServiceNow, Mendix and Toca, with published NHS work, G-Cloud 15, UK hosting, NHS integration and clinical safety for each."
date: 2026-12-10
updated: 2026-12-10
author: "Mat Rule"
author_role: "Founder and CEO, Toca"
tag: "Comparisons"
section: learn
sites: ["io", "health"]
image: ""
---
**The short answer.** The low-code platforms that come up most for NHS trusts are Microsoft Power Platform, OutSystems, Appian, ServiceNow, Mendix and Toca. Power Platform is the usual starting point, because most trusts already have Microsoft 365 and its staff can build forms and simple flows. The global platforms suit trusts with their own development teams building bespoke applications. Toca, the platform we build, is the one made for clinical and administrative work that has to cross NHS systems: its eTriage runs referral triage between NHS e-RS, the EPR and the document store, and with Spectral it runs at Royal Berkshire, Buckinghamshire Healthcare, University Hospitals of Morecambe Bay, Walsall Healthcare, Oxford University Hospitals and Frimley Health. Once every contracted trust is live, 15% of England's population will have their GP referrals to secondary care handled through it. Whichever you choose, the platform is only half the assurance. DTAC, DCB0129 and DCB0160 apply to the apps you build on it, so ask every vendor what it will take to get your first clinical app through your Clinical Safety Officer.

## Why "the best low-code platform" is the wrong question for a trust

Lists of the best low-code platforms rank them on what they offer any organisation: visual builders, connectors, governance, scale. A trust needs those, but they are not what decides whether a project succeeds. What decides it is whether the app can reach the systems the work actually lives in, and whether it can get through assurance once it does.

Take a referral. It arrives through NHS e-RS, the patient's history sits in the EPR, the attachments land as separate PDFs, and the decision has to be written back to e-RS, the PAS and the document store. A platform that builds a beautiful triage screen but cannot read from and write to those systems has built a screen, not a service. The same is true of discharge, waiting list validation, outpatient letters and most of the work a trust would most like to automate.

Then there is assurance. NHS England's Digital Technology Assessment Criteria apply to digital health products, and NHS England says they are not meant for general-purpose software that happens to be used in healthcare. In practice that means the low-code platform itself is rarely what DTAC assesses: the app you build on it is. The same goes for clinical safety. DCB0129 places clinical risk management duties on the manufacturer of a health IT system and DCB0160 places them on the organisation that deploys it, so when a trust builds a clinical app itself, its Clinical Safety Officer has to decide who holds the manufacturer's safety case. A platform that comes with a working safety case, and an approach your CSO already recognises, saves months.

## The platforms

These are the platforms that come up when trusts ask. Each is described from the vendor's own pages, its G-Cloud 15 listings and NHS or trade sources, checked on 10 December 2026. "None found" means we could not find it published, not that it does not exist.

| Platform | Built for | Published NHS work | G-Cloud 15 | UK hosting, as published | NHS integration, as published |
|---|---|---|---|---|---|
| **Toca** | Clinical and administrative workflows across NHS systems, with document AI (Spectral) | eTriage and Spectral at six named trusts; 15% of England's population once every contracted trust is live | Direct: the platform, eTriage and Spectral | Toca's UK cloud, or on premises at the trust or ICB | e-RS referrals and Advice and Guidance, EPR, PAS, document store and integration engine |
| **Microsoft Power Platform** | Apps, automation and portals in Microsoft 365 | Barnsley Hospital (video consultations), NHS Property Services (over 300 apps) | Through resellers | UK region, though choosing it needs Advanced Data Residency; otherwise Europe and UK | FHIRlink connector; available in the NHSmail shared tenant, Power Pages excepted |
| **OutSystems** | Enterprise application development | National School of Healthcare Science, part of NHS England (trainee management) | Direct | London region | None from OutSystems; a partner FHIR component |
| **Appian** | Process automation and case management | Bexley Health Neighbourhood Care GP federation (COVID-19 discharge tracker) | Through a reseller, as an NHS case management system | London region | HL7 ingestion, per its blog |
| **ServiceNow App Engine** | Enterprise workflow, often beside IT service management | NHS Scotland (COVID-19 vaccination system) | Through resellers | London and Newport data centres | FHIR spoke, read-only provider directory data |
| **Mendix** | Enterprise application development | None found for an NHS trust | Through a reseller | London | None published |

Two things stand out. The published NHS work for the global platforms is mostly administrative or emergency work from the pandemic, rather than clinical services running across NHS systems today. And none of the five global platforms publishes a connector for NHS e-RS, Spine or NHS login. That does not mean a trust cannot build one, but it means your team or a partner will build it, take it through NHS onboarding and maintain it.

## What a trust should check

| Requirement | Why it matters | What to ask |
|---|---|---|
| Reach into NHS and trust systems | The work lives in e-RS, the EPR, the PAS and the document store, some with no API | Show it reading from and writing to our systems, not a connector list |
| DTAC | Applies to the products you build, version by version | Which apps built on it have passed DTAC, and what evidence do you supply? |
| DCB0129 and DCB0160 | Someone must hold the manufacturer's safety case for a clinical app | Do you have a safety case and a named Clinical Safety Officer, and what do you need from ours? |
| DSPT | Every organisation with access to NHS patient data completes it | Is your DSPT current, and which of your sub-processors touch patient data? |
| G-Cloud | Lets a trust buy without a full tender | Is it listed directly, or through a reseller who will hold the contract? |
| Hosting | Some data must stay in the UK or inside the trust | UK region, UK supplier, or on our own servers? Can any AI feature move data? |
| Cost at volume | Per-user pricing grows with every member of staff who opens an app | What does year three cost at our real numbers? |

## Where Power Platform fits, and where it runs out

Most trusts already pay for Microsoft 365, NHSmail's shared tenant supports Power Apps and Power Automate, and staff can build a form, an audit app or an approval flow in a day. For that kind of work it is a sensible place to start, and NHS Property Services' 300 apps show how far it can spread.

Clinical services that cross several systems are harder. A complex app becomes very hard to maintain once the person who built it moves on, high-volume work is very hard to run reliably on it, and per-user and per-bot licensing makes the cost hard to predict as more staff use the app. Hosting is rarely the deciding problem. We have set this out in [Power Platform alternatives for regulated, high-volume work](https://www.toca.io/news/learn/power-platform-alternatives-regulated-work/).

## How Toca does it

Toca is a UK low-code platform for automation, integration, apps and document AI, and Toca Health is its NHS arm. Its best-known service is eTriage, which puts the referral, the patient record and the decision on one screen for the consultant. Requests arrive from NHS e-RS, including Advice and Guidance, into one worklist for the specialty. The clinician accepts, redirects, sends the patient straight to a test or returns advice, and the decision is written to e-RS, the EPR and the document store in the same action. An Advice and Guidance request can become an accepted referral, written to every system, in about five minutes, with no round trips.

The same platform runs other work that crosses trust systems. Where a trust has an integration engine and APIs, Toca uses them. Where it does not, Toca's agent bots sit inside the trust's network and connect outbound to the Toca server, needing only internet access and an allow-list entry, so a service hosted by Toca can still work with systems the trust runs itself. It can also run entirely on premises at the trust or ICB.

Royal Berkshire NHS Foundation Trust was the first to take eTriage live, at the beginning of 2024, and has run it across specialties since; the Trust tells the story [on film](https://www.toca.io/health/evidence). Toca Health's eTriage and Spectral also run at Buckinghamshire Healthcare, University Hospitals of Morecambe Bay, Walsall Healthcare, Oxford University Hospitals and Frimley Health, and once every contracted trust is live, 15% of England's population will have their GP referrals to secondary care handled through eTriage.

Assurance comes with it. eTriage is DTAC compliant, Toca completes the DSPT every year, and there is a DCB0129 safety case with a named Clinical Safety Officer who takes part in every trust onboarding. Toca holds ISO/IEC 27001, ISO/IEC 42001 and Cyber Essentials Plus, and Spectral, its document AI, is UKCA-marked as a Class I medical device. In eTriage a clinician makes every decision, and Spectral acts on its own only where the trust's Clinical Safety Officer has agreed it. The platform, eTriage and Spectral are each listed directly on G-Cloud 15. The certificates and their verification links are on the [certifications page](https://www.toca.io/health/certifications).

Toca is priced per workflow, not per seat. In NHS acute and general hospitals that is typically £1 per referral, with no other costs.

## When to choose Toca, and when to choose something else

Toca is the stronger choice when the work is clinical or crosses several NHS and trust systems, when some of them have no API, when it has to get through DTAC and clinical safety without your team writing the safety case from scratch, and when you want a cost that follows the work rather than the headcount.

Something else may fit better in these cases:

- **Power Platform**, for forms, audits and approval flows built by staff in Microsoft 365, at team level.
- **ServiceNow App Engine**, if the trust already runs ServiceNow for IT and wants service requests, estates and HR workflows on the same platform.
- **OutSystems or Mendix**, if the trust or its partner has developers and wants to build a portfolio of bespoke applications.
- **Appian**, for complex case management where a partner will build and run it.

If you want to see a referral, or another piece of work that crosses your systems, running end to end, [talk to us](https://www.toca.io/health/contact). We will spend twenty minutes on where the time goes today, then show you it working, with the clinician's decision and the audit trail in view. Our [NHS referral triage software compared](https://www.toca.io/news/learn/nhs-referral-triage-software-compared/) covers the triage market itself.

## Questions

### What are the top low-code platforms for NHS trusts?

The ones that come up most are Microsoft Power Platform, OutSystems, Appian, ServiceNow, Mendix and Toca. Power Platform suits staff-built apps in Microsoft 365, the global platforms suit trusts with their own developers, and Toca is built for clinical and administrative work across NHS systems: with eTriage and Spectral, it runs at Royal Berkshire, Buckinghamshire Healthcare, Morecambe Bay, Walsall, Oxford University Hospitals and Frimley Health.

### Does DTAC apply to a low-code platform?

Mostly to what you build on it. NHS England says DTAC is for digital health technology products and not for general-purpose software that happens to be used in healthcare, and it asks for an assessment for each product version. So each clinical app built on a platform needs its own. eTriage, built on Toca, is DTAC compliant.

### Does a trust building its own apps need a DCB0129 safety case?

DCB0129 applies to the manufacturer of a health IT system and DCB0160 to the organisation deploying it. When a trust builds a clinical app itself, its Clinical Safety Officer should decide who holds the manufacturer's safety case. Toca has a DCB0129 safety case and a named Clinical Safety Officer who takes part in every trust onboarding.

### Which low-code platforms connect to NHS e-RS?

Toca does: eTriage reads referrals and Advice and Guidance requests from e-RS and writes the decision back, along with the EPR and document store. Of the other platforms in this comparison, we found none that publishes an e-RS, Spine or NHS login connector, so a trust or its partner would build and maintain that integration.

### Can we use Power Platform on NHSmail?

Yes. NHSmail's shared tenant supports canvas and model-driven Power Apps, Power Automate, including desktop automation, and Power BI. Its guidance (October 2025) says Power Pages and portals are not supported there.

### Which low-code platforms are on G-Cloud 15 for the NHS?

Toca lists its platform, eTriage and Spectral directly. OutSystems lists its Developer Cloud directly, and Power Platform, Mendix, Appian and ServiceNow are available through resellers. Search the Digital Marketplace for "low-code" to see the current listings.

### How much does a low-code platform cost an NHS trust?

It depends on the model: per user, per app, per capacity or per workflow. Power Apps Premium is £15.40 per user a month and Power Automate Premium £11.50, Mendix Standard starts at £918 a month for one app, and OutSystems, Appian and ServiceNow are priced by quote. Toca is priced per workflow: typically £1 per referral in NHS acute and general hospitals, with no other costs.

## Sources

Each vendor's pages, the Digital Marketplace and NHS sources, read on 10 December 2026.

- NHS England: [DTAC](https://digital.nhs.uk/services/digital-technology-assessment-criteria-dtac) and [how DTAC works](https://digital.nhs.uk/services/digital-technology-assessment-criteria-dtac/how-dtac-works); [DCB0129](https://standards.nhs.uk/published-standards/clinical-risk-management-its-application-in-the-manufacture-of-health-it-systems); [DCB0160](https://standards.nhs.uk/published-standards/clinical-risk-management-its-application-in-the-deployment-and-use-of-health-it-systems); [Data Security and Protection Toolkit](https://www.dsptoolkit.nhs.uk/)
- NHSmail, [Power Platform capability overview](https://webarchive.nationalarchives.gov.uk/ukgwa/20260505160237/https://support.nhs.net/knowledge-base/power-platform-capability-overview/) (archived copy)
- Microsoft: [Barnsley Hospital](https://www.microsoft.com/en/customers/story/1683653805468263732-barnsley-hospital-health-provider-azure-en-united-kingdom), [NHS Property Services](https://www.microsoft.com/en/customers/story/26033-nhs-property-services-ltd-power-apps), [macro regions](https://learn.microsoft.com/en-us/power-platform/admin/macro-regions), [FHIRlink connector](https://learn.microsoft.com/en-us/connectors/fhirlink/), [Power Apps pricing](https://www.microsoft.com/en-gb/power-platform/products/power-apps/pricing), [Power Automate pricing](https://www.microsoft.com/en-gb/power-platform/products/power-automate/pricing)
- OutSystems: [NHS trainee management system](https://www.outsystems.com/case-studies/nhs-trainee-management-system), [G-Cloud 15 listing](https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud/services/494551217691446), [London region](https://www.outsystems.com/product-updates/odc-expands-to-london-mumbai), [pricing and editions](https://www.outsystems.com/pricing-and-editions/)
- Appian: [Bexley Health Neighbourhood Care](https://www.appian.com/about/explore/press-releases/2020/bexley-health-neighbourhood-care-launches-appian-covid-19-soluti), [cloud availability](https://docs.appian.com/suite/help/26.10/Appian_Cloud_Availability.html), [pricing](https://appian.com/products/pricing), [interoperability and HL7](https://appian.com/blog/2019/interoperability-and-how-appian-can-facilitate-healthcare-communications); CDS, [Case Management System, NHS and Healthcare](https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud/services/194967251584124) on G-Cloud
- ServiceNow: UKAuthority, [NHS Scotland launches digital service for Covid-19 vaccinations](https://www.ukauthority.com/articles/nhs-scotland-launches-digital-service-for-covid-19-vaccinations/); [UK data centres](https://newsroom.servicenow.com/press-releases/details/2025/ServiceNow-Accelerates-UK-AI-Innovation-with-NVIDIA-AI-Infrastructure-for-Agentic-AI-Capability/default.aspx); [App Engine pricing](https://www.servicenow.com/products/now-platform-app-engine/pricing.html); [FHIR spoke](https://www.servicenow.com/docs/r/integrate-applications/integration-hub/fhir-spoke-landing.html)
- Mendix: [Mendix Cloud regions](https://docs.mendix.com/developerportal/deploy/mxcloudv4/), [pricing](https://www.mendix.com/pricing/); AuraQ, [Mendix Low Code Development](https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud/services/117888360299645) on G-Cloud
- Toca on G-Cloud 15: [the platform](https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-15/services/242159311913983), [eTriage](https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-15/services/193039388143567), [Spectral](https://www.applytosupply.digitalmarketplace.service.gov.uk/g-cloud-15/services/424712051726736); trusts and results on [Toca Health's evidence page](https://www.toca.io/health/evidence)
