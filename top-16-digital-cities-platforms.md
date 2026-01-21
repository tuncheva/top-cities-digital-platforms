# Digital City Platforms — Best Practices Analysis (Top 16)

This report synthesizes **transferable best practices** from 16 leading city ecosystems, grounded in the baseline inventory in [`digital-city-platforms-top16-report.md`](digital-city-platforms-top16-report.md) and **verified/enriched using external sources** (see per-city Sources). It focuses on what other cities can practically replicate: service journeys, UX patterns, automation and interoperability mechanisms, and evidenced citizen outcomes.

**Evidence rules used in this report**

- **Evidenced**: explicitly stated in a cited source.
- **Likely/typical (labeled)**: commonly associated with the platform type, but not directly confirmed in retrieved sources.
- **Not confirmed**: no reliable public evidence found in retrieved sources for the specific feature.

---

## Singapore, Singapore

### 1) Systems/Services in Scope (from the report + verified)

Singapore’s city-scale digital experience is best understood as a **national digital government platform that also delivers municipal-style services**, with city-level functions surfaced through unified apps and cross-agency reporting. The core systems in scope are **Singpass** (the national authentication layer used across government services), **LifeSG** (a “life events” oriented government services app), and **OneService** (municipal feedback and issue reporting that deliberately abstracts away agency boundaries). The report also references **data.gov.sg** as a foundational open data capability that supports transparency and third-party innovation.

LifeSG is explicitly positioned as a single app experience for a large portfolio of government services, while OneService is positioned as a “tell us what’s wrong and we’ll route it” intake channel for neighborhood/estate issues. Singpass is the identity rail that enables trusted transactions across this ecosystem. (Sources: https://www.singpass.gov.sg/main/ ; https://www.life.gov.sg/app ; https://www.oneservice.gov.sg/ ; https://data.gov.sg/)

### 2) Best Practices (What they do exceptionally well)

A first replicable practice is **service aggregation around citizen life needs**, not agency structures. LifeSG emphasizes “over 100 digital government services” and provides a single interface to tasks that would otherwise require multiple portals or visits, such as birth registration, benefits, and address changes. This is a concrete “single front door” pattern, but optimized for mobile and life events rather than a web directory.

A second best practice is **cross-agency issue intake that removes the need for citizens to know government org charts**. OneService explicitly states that residents can submit a case even when they are “not sure which agency to inform,” which is a service-design decision that shifts complexity from the citizen to the administration. (Sources: https://www.life.gov.sg/app ; https://www.oneservice.gov.sg/)

A third practice is **channel expansion to where residents already communicate**, through OneService Kaki chatbot presence on mainstream messaging platforms. This pattern is replicable: rather than forcing app installs, cities can meet citizens in WhatsApp/Telegram (subject to local privacy and procurement constraints) while still using structured categories and back-office routing.

### 3) Key Functions (Citizen tasks enabled)

LifeSG’s publicly described functions include:

- Accessing a large catalog of government services (LifeSG states “over 100 digital government services”).
- Completing common “life admin” tasks such as **registering a child’s birth**, **calculating family benefits**, and **updating residential address**.
- Viewing **benefit balances** (e.g., SkillsFuture Credit on the LifeSG page) and **application status/appointments**.

OneService’s described functions include:

- Submitting municipal/neighborhood issues (“estate matters”) through a case-based workflow.
- Submitting feedback via chatbot on WhatsApp/Telegram/Instagram.

These functions matter because they combine **transaction completion** (LifeSG) with **problem reporting and routing** (OneService), covering both planned interactions and unplanned incidents. (Sources: https://www.life.gov.sg/app ; https://www.oneservice.gov.sg/)

### 4) UX & Service Design (How it feels and works)

LifeSG’s UX cues suggest a mobile-first “personal profile” model, including the explicit mention of **biometrics securing the personal profile**, which implies a design choice to reduce repeated logins and support quick re-entry for frequent tasks. The app’s emphasis on “status” and “appointments” indicates that journeys are not just submission forms but include **post-submission management**, a key trait of mature digital services.

OneService’s UX patterns are about reducing friction at the point of reporting. “Not sure which agency” is effectively an information architecture decision: the citizen chooses the *problem*, not the department. The chatbot presence also implies micro-interactions: short prompts, conversational capture of details, and likely category selection—although the exact conversational flow is **not confirmed** from retrieved sources.

Accessibility and multilingual support are **not confirmed** from the specific pages retrieved in this task; Singapore’s broader government digital services often publish standards, but those standards would need separate verification beyond the sources collected here.

### 5) Level of Automation (How much is handled without human intervention)

- **Evidenced self-service:** LifeSG provides self-service access and status checking for many services, and OneService provides self-service case submission. (Sources: https://www.life.gov.sg/app ; https://www.oneservice.gov.sg/)
- **Rules-based/automated triage:** For OneService, cross-agency routing is a typical goal of such platforms, but the specific routing mechanism (rules engine, AI-assisted categorization, manual triage) is **not confirmed**.
- **Auto-fill:** LifeSG likely benefits from Singpass-linked identity data in many service journeys, but the LifeSG page itself does not explicitly describe auto-fill; **not confirmed**.

### 6) Integration & Interoperability (How systems connect)

The key interoperability pattern is **federation through shared identity and aggregation**:

- Singpass functions as the identity foundation across digital services. (Source: https://www.singpass.gov.sg/main/)
- LifeSG aggregates services across multiple agencies into one app interface. (Source: https://www.life.gov.sg/app)
- OneService provides a cross-agency intake mechanism so the citizen does not need to route manually. (Source: https://www.oneservice.gov.sg/)

Specific integrations—payments gateway details, API platforms, consent models, or CRM/work-order linkages—are **not confirmed** from the retrieved sources.

### 7) Positive Effects on Citizens (Evidence-based)

Qualitatively, LifeSG’s consolidation of “100+” services and OneService’s routing promise should reduce time spent navigating government websites and reduce misrouting of municipal complaints. However, quantitative outcomes (processing time reductions, adoption rates, satisfaction) are **not confirmed** from the sources collected in this task.

### 8) Transferable Lessons (How others can copy it)

Cities looking to copy Singapore’s approach should treat “single front door” as a product and service-design discipline:

1) Start with a **life-event app/portal** that bundles high-frequency services and exposes **status tracking** as a first-class feature, not an afterthought. (Pattern evidenced by LifeSG’s “application status/appointments”.)
2) Implement a **cross-agency municipal intake** service where the user reports the issue without needing to choose the right agency (pattern evidenced by OneService).
3) Expand intake channels to **messaging platforms** only after governance is in place (data retention, consent, and vendor/platform risk).

**Risks/mitigations:** If adding chatbot channels, cities must address privacy, citizen expectations about response times, and clear handoffs to human support.

### Sources (Required)

- https://www.singpass.gov.sg/main/
- https://www.life.gov.sg/app
- https://www.oneservice.gov.sg/
- https://data.gov.sg/

---

## London, United Kingdom

### 1) Systems/Services in Scope (from the report + verified)

London’s “city platform” reality is structurally multi-layered: pan-London platforms (open data via the **London Datastore**, transport via **TfL Open Data**) coexist with borough and authority portals. For a concrete citizen-facing transactional example, the report uses the **City of London “My City”** portal.

The systems in scope therefore span:

- City/metro-level data ecosystems (London Datastore; TfL Open Data).
- A council-level transactional portal for payments and requests (“My City”).

This layering is itself a core lesson: replication often means coordinating **many local authorities** rather than building one monolith. (Sources: https://data.london.gov.uk/ ; https://tfl.gov.uk/info-for/open-data-users/our-open-data ; https://mycity.cityoflondon.gov.uk/)

### 2) Best Practices (What they do exceptionally well)

The clearest best practice is **pragmatic bundling of high-demand transactions in a single account portal**—even when broader citywide identity is fragmented. “My City” surfaces the classic “top tasks” that drive contact volumes: council tax, rent, invoices, parking, hazardous waste collection, and problem reporting. That is the replicable pattern: identify high-frequency, high-friction services and make them reliably digital.

A second best practice is **clear entry points for both transactional and reporting needs**. “Frequently used services” provides direct links for payments and applications, and a “Report a Problem” capability for streets/cleansing/waste issues. That combination reduces channel switching.

### 3) Key Functions (Citizen tasks enabled)

Based on the “My City” portal’s described frequently used services, citizens can:

- Pay council tax and housing rent.
- Pay sundry invoices.
- Apply for a hazardous waste collection.
- Apply for residential parking.
- Report problems (roads, footways, waste, litter, cleansing).

These functions represent a typical local authority portfolio that many cities can map 1:1 to their own services. (Source: https://mycity.cityoflondon.gov.uk/)

### 4) UX & Service Design (How it feels and works)

The portal centers on an **account-based interaction model**: it advertises that users can manage personal details and view service requests. That indicates a service design that expects ongoing relationships (repeat users) rather than one-off form submissions.

Payment flows appear to be routed through **Civica ePay** links (as visible from the portal), which suggests a platform approach where the front door provides coherent navigation while payments may occur in a specialized component.

Accessibility, multilingual support, mobile-first details, and status/notification mechanisms beyond “view service requests” are **not confirmed** from the retrieved sources.

### 5) Level of Automation (How much is handled without human intervention)

- **Evidenced self-service:** the portal supports fully online payments and applications. (Source: https://mycity.cityoflondon.gov.uk/)
- **Straight-through processing vs manual:** not enough public detail in the retrieved page to confirm whether requests are auto-approved (e.g., parking permits) or staff-reviewed; **not confirmed**.
- **Automated validations:** likely exists (address checks, account number validation), but **not confirmed**.

### 6) Integration & Interoperability (How systems connect)

The portal implies a shared back-office concept of “service requests,” and it links to payment services and specific application flows. This suggests at least:

- A portal account layer.
- Payment component(s) (e.g., Civica ePay).
- Underlying departmental workflows for waste, parking, highways.

However, concrete integration patterns (SSO across boroughs, pan-London identity, APIs, CRM/311 integration) are **not confirmed** from the retrieved sources.

### 7) Positive Effects on Citizens (Evidence-based)

The evidenced benefit is primarily **reduced need for in-person payments and paper requests** by providing digital pathways for core transactions. Quantitative outcomes are **not confirmed** from retrieved sources.

### 8) Transferable Lessons (How others can copy it)

For cities with complex governance (multiple boroughs/agencies), London’s example suggests an incremental path:

1) Build strong **local authority “top tasks” portals** first, with reliable payments and request submission.
2) Invest in **citywide data platforms** (open data and transport APIs) as shared infrastructure.
3) Over time, harmonize UX via shared design patterns and consistent navigation, even if identity remains fragmented initially.

### Sources (Required)

- https://mycity.cityoflondon.gov.uk/
- https://data.london.gov.uk/
- https://tfl.gov.uk/info-for/open-data-users/our-open-data

---

## Dubai, United Arab Emirates

### 1) Systems/Services in Scope (from the report + verified)

Dubai’s flagship in-scope platform is **DubaiNow**, described by Digital Dubai as an official Dubai government app. The platform spans both government and private-sector services, functioning as a **super-app** for city life, with **UAE PASS** as the unified login. (Source: https://www.digitaldubai.ae/apps-services/details/dubai-now)

### 2) Best Practices (What they do exceptionally well)

DubaiNow exemplifies the super-app best practice: **high service breadth from many entities in one mobile interface**. The app description emphasizes “250+ government and private services” from “35+ entities,” which is a scale of aggregation that typically requires shared identity, payments, and integration agreements.

Another best practice is the explicit reliance on **a national identity rail (UAE PASS) for login**, reducing password sprawl and enabling higher-trust transactions.

### 3) Key Functions (Citizen tasks enabled)

The DubaiNow page lists a wide range of concrete tasks, including:

- Paying utility and telecom bills.
- Top-up and payments related to transport systems (e.g., Salik/NOL mentioned on the page).
- Paying traffic fines and renewing car registration.
- Housing-related flows such as signing tenancy contracts and obtaining Ejari.
- Health-related tasks (appointments/prescriptions mentioned on the page).
- Obtaining police clearance certificate.

This breadth shows a platform that supports both routine “pay and renew” tasks and higher-friction life admin tasks. (Source: https://www.digitaldubai.ae/apps-services/details/dubai-now)

### 4) UX & Service Design (How it feels and works)

DubaiNow’s presentation as a single app implies a design choice to optimize for **mobile-first, consolidated navigation**, likely using categories such as bills, vehicles, housing, health. It also implies unified account context, since UAE PASS login is required.

However, specifics like form patterns (save draft, document upload), case tracking, receipts, and accessibility/multilingual support are **not confirmed** from this single product page and would require deeper app documentation or in-app walkthrough sources.

### 5) Level of Automation (How much is handled without human intervention)

- **Evidenced self-service:** DubaiNow provides self-service access to a large catalog of services. (Source: https://www.digitaldubai.ae/apps-services/details/dubai-now)
- **Payments automation:** the page states “safe and easy payment solutions,” but does not describe the payment orchestration; **not confirmed**.
- **Eligibility checks and straight-through processing:** not described on the page; **not confirmed**.

### 6) Integration & Interoperability (How systems connect)

The platform’s stated integration markers are:

- **UAE PASS** as the unified login mechanism (SSO). (Source: https://www.digitaldubai.ae/apps-services/details/dubai-now)
- Aggregation of services from “35+ entities,” implying cross-entity integration.

Concrete technical mechanisms (shared payments gateway, APIs, consent model, CRM/case systems) are **not confirmed** from the retrieved source.

### 7) Positive Effects on Citizens (Evidence-based)

The likely citizen effect is **reduced need to manage multiple apps/portals** for bills and renewals, and reduced in-person visits for tasks that can be completed in-app. Quantitative outcomes are **not confirmed** from retrieved sources.

### 8) Transferable Lessons (How others can copy it)

Cities replicating DubaiNow’s super-app model generally need prerequisites:

- A trusted identity rail (national or municipal) capable of supporting high-assurance transactions.
- A shared payments capability and reconciliation agreements.
- Cross-agency integration governance.

An MVP path is to start with the highest-frequency “pay and renew” services (utilities, fines, parking) and add life-event journeys once integration maturity improves.

### Sources (Required)

- https://www.digitaldubai.ae/apps-services/details/dubai-now

---

## New York City, USA

### 1) Systems/Services in Scope (from the report + verified)

New York City’s citizen-facing “platform” in this dataset centers on **NYC311** as the unified service and information hub, alongside **NYC Open Data** as a transparency and ecosystem enabler. NYC311 provides major navigation entry points for reporting problems and making payments, with links out to specialized transactional systems.

(Sources: https://portal.311.nyc.gov/ ; https://portal.311.nyc.gov/report-problems/ ; https://portal.311.nyc.gov/make-a-payment/ ; https://opendata.cityofnewyork.us/)

### 2) Best Practices (What they do exceptionally well)

NYC311 demonstrates a replicable “front door” practice: **centralized topic-based navigation plus deep-linking to transaction systems**. Instead of attempting to rebuild every payment system inside a single UI, NYC311 provides a consistent entry point and directs users to the appropriate back-end such as CityPay or ParkNYC.

Another practice is the emphasis on a **payments directory**. “Make Payments” consolidates many common payment categories, reducing the time citizens spend searching for the right payment page.

### 3) Key Functions (Citizen tasks enabled)

NYC311’s described functions include:

- Reporting problems via a structured service directory. (Source: https://portal.311.nyc.gov/report-problems/)
- Making payments across multiple categories, including property tax, water/sewer, parking tickets/camera violations, NYCHA rent, business fines, and other summons/violations—often by linking to specialized services. (Source: https://portal.311.nyc.gov/make-a-payment/)
- ParkNYC is explicitly mentioned as a mobile app/website for paying street parking. (Source: https://portal.311.nyc.gov/make-a-payment/)

### 4) UX & Service Design (How it feels and works)

The service design pattern is “**hub-and-spoke**”: NYC311 provides consistent wayfinding and topic discovery, then hands off to specialized systems for completion. This is a practical response to legacy complexity and reduces the need for citizens to understand agency boundaries.

NYC311 also highlights “Look Up Service Requests” as an entry point, implying that post-submission follow-up and transparency are part of the user journey, though the detailed status model and notifications are **not confirmed** from retrieved pages.

### 5) Level of Automation (How much is handled without human intervention)

- **Evidenced self-service:** payment initiation and many reporting flows are self-service. (Sources: https://portal.311.nyc.gov/make-a-payment/ ; https://portal.311.nyc.gov/report-problems/)
- **Automated routing/triage:** common for 311 systems, but NYC311’s public pages retrieved here do not confirm whether triage is automated or manual; **not confirmed**.
- **Status tracking automation:** presence of “Look Up Service Requests” suggests tracking, but exact state machine and notifications are **not confirmed**.

### 6) Integration & Interoperability (How systems connect)

NYC311’s integration posture is primarily visible via its link architecture:

- NYC311 links to CityPay and other specialized systems, functioning as the primary front door. (Source: https://portal.311.nyc.gov/make-a-payment/)
- NYC Open Data provides a separate platform for data publication and reuse. (Source: https://opendata.cityofnewyork.us/)

Identity/SSO across NYC services is **not confirmed** from retrieved sources.

### 7) Positive Effects on Citizens (Evidence-based)

NYC311’s consolidation of payment topics and reporting entry points likely reduces time spent searching and reduces misrouting. Quantitative results (call deflection, satisfaction, processing time) are **not confirmed** from the retrieved sources.

### 8) Transferable Lessons (How others can copy it)

A key lesson is to embrace a hub-and-spoke platform when a city has many legacy systems:

- Build a high-quality service directory and wayfinding layer.
- Standardize handoff patterns (clear “what happens next,” receipts, and status lookup).
- Gradually improve interoperability (shared identity, shared payments) as back-end modernization progresses.

### Sources (Required)

- https://portal.311.nyc.gov/
- https://portal.311.nyc.gov/report-problems/
- https://portal.311.nyc.gov/make-a-payment/
- https://opendata.cityofnewyork.us/

---

## Zurich, Switzerland

### 1) Systems/Services in Scope (from the report + verified)

Zurich’s ecosystem in scope is the municipal account platform **“Mein Konto”** (central access to online services), associated services such as **tax management**, and the **Zürich Access App** which enables passwordless login. The city’s open data portal (Open Data Zürich) provides the data layer.

(Sources: https://www.stadt-zuerich.ch/de/service/mein-konto.html ; https://www.stadt-zuerich.ch/de/service/mein-konto/zuerich-access-app.html ; https://data.stadt-zuerich.ch/)

### 2) Best Practices (What they do exceptionally well)

A standout best practice is **app-based passwordless authentication for municipal services**, reducing password fatigue while maintaining strong assurance. The Zürich Access App is described as supporting app-based login where the user confirms a login attempt using smartphone authentication (biometric or equivalent on-device controls), which is increasingly recognized as a usability and security win versus passwords.

Another best practice is providing a clearly branded, centralized municipal account (“Mein Konto”) as the entry point, which supports consistent service journeys and the potential for shared profile and shared post-submission management.

### 3) Key Functions (Citizen tasks enabled)

The “Mein Konto” page describes central access to online services and gives examples such as:

- Managing taxes online.
- Booking a marriage appointment.

The Zürich Access App page focuses on authentication rather than transactions but is part of the overall service journey because it reduces access friction. (Sources: https://www.stadt-zuerich.ch/de/service/mein-konto.html ; https://www.stadt-zuerich.ch/de/service/mein-konto/zuerich-access-app.html)

### 4) UX & Service Design (How it feels and works)

The Zürich Access App documentation provides unusually concrete UX steps for authentication setup:

- Install the app.
- Log in to the municipal account (“Mein Konto”).
- Activate Zürich Access in account settings.
- During future logins, a push notification prompts the user to confirm the login in the app.

This pattern is replicable and helps cities avoid confusing “2FA by SMS” experiences while keeping the flow understandable. (Source: https://www.stadt-zuerich.ch/de/service/mein-konto/zuerich-access-app.html)

Broader UX patterns—form saving, status tracking, notifications—are **not confirmed** from the retrieved pages.

### 5) Level of Automation (How much is handled without human intervention)

The documented automation is primarily in authentication:

- **Passwordless login automation** via push-based confirmation reduces manual credential entry. (Source: https://www.stadt-zuerich.ch/de/service/mein-konto/zuerich-access-app.html)

Transaction automation levels (straight-through processing for services, automated eligibility checks) are **not confirmed**.

### 6) Integration & Interoperability (How systems connect)

Zurich’s interoperability pattern is “shared municipal account + shared login method”:

- Zürich Access App is explicitly tied to “Mein Konto” and used for login across services.

Open Data Zürich provides a separate interoperability channel for data reuse. (Source: https://data.stadt-zuerich.ch/)

Identity federation to national Swiss eID systems is **not confirmed** in retrieved sources.

### 7) Positive Effects on Citizens (Evidence-based)

The strongest evidenced benefit is **reduced login friction while preserving security**. This can reduce abandonment of online services, especially for low-frequency tasks like taxes or bookings where password recall is a common failure mode. Quantitative results are **not confirmed**.

### 8) Transferable Lessons (How others can copy it)

A replicable package from Zurich is:

- Build a municipal account as the stable surface.
- Add **passwordless, app-based authentication** with clear onboarding steps and fallback options.
- Publish straightforward help pages that explain the setup.

### Sources (Required)

- https://www.stadt-zuerich.ch/de/service/mein-konto.html
- https://www.stadt-zuerich.ch/de/service/mein-konto/zuerich-access-app.html
- https://data.stadt-zuerich.ch/

---

## Oslo, Norway

### 1) Systems/Services in Scope (from the report + verified)

Oslo’s in-scope platform elements include the citizen logged-in area **“Min side”**, the city’s contact and communication surface (phone, chat, authenticated contact form), issue reporting via **Bymelding.no**, and secure digital submission via **eDialog** for certain units/boroughs.

This analysis additionally treats **Bymelding.no itself** as a primary citizen service surface because it documents important UX and inclusion mechanics (map-first reporting and status tracking requirements), and it links to non-digital alternatives.

(Sources: https://www.oslo.kommune.no/min-side/ ; https://www.oslo.kommune.no/kontakt/ ; https://bymelding.no/)

### 2) Best Practices (What they do exceptionally well)

Oslo demonstrates a best practice of **multi-channel contact with appropriate security tiers**. The city provides phone and chat for general help, but requires authentication for the contact form and provides a secure “digital post” channel (eDialog) where needed. This segmentation is a replicable practice: avoid forcing high-assurance login for simple inquiries, but enforce it when personal data or formal submissions are involved. (Source: https://www.oslo.kommune.no/kontakt/)

Bymelding adds a concrete municipal-operations best practice: **map-first reporting with strong emphasis on location accuracy**, explicitly stating that the solution is based on maps and that accurate position is necessary to fix issues. This aligns the citizen UX with the operational reality of dispatch and field work. (Source: https://bymelding.no/)

A further inclusion practice is explicit: if digital maps are difficult, citizens are directed to call a phone number or send an email (with guidance to include precise location and optionally a photo). This is a replicable approach for reducing digital exclusion while still collecting actionable information. (Source: https://bymelding.no/)

### 3) Key Functions (Citizen tasks enabled)

- Access a logged-in “My page” area with a message box for submitted forms. (Source: https://www.oslo.kommune.no/min-side/)
- Submit contact forms (authenticated) and contact via phone or chat. (Source: https://www.oslo.kommune.no/kontakt/)
- Report faults/deficiencies in shared areas (streets, squares, green areas, sports facilities, etc.) via Bymelding. (Source: https://bymelding.no/)
- Log in or register in Bymelding to view the status of your own cases. (Source: https://bymelding.no/)

### 4) UX & Service Design (How it feels and works)

Two distinct UX/service-design patterns are evidenced.

First, Oslo’s official contact surface provides multiple channels (phone, chat, authenticated contact form, and secure digital post for some units). This supports accessibility and allows the city to route sensitive topics into higher-assurance channels. (Source: https://www.oslo.kommune.no/kontakt/)

Second, Bymelding implements a “**location-quality gate**” in its design philosophy: the service is map-based, and it is explicit that imprecise location information is not sufficient. It also explains “what happens next” by telling users to log in/register to see status—making status tracking an explicit part of the journey rather than a hidden feature. (Source: https://bymelding.no/)

The detailed UI flows (category taxonomy, photo upload UI, error handling, notification model) are **not confirmed** from the landing page content retrieved.

### 5) Level of Automation (How much is handled without human intervention)

- **Evidenced self-service intake:** citizens submit issues via Bymelding; citizens can log in/register to track case status. (Source: https://bymelding.no/)
- **Routing to field teams / work orders:** likely required to resolve reports, but the automation mechanism is **not confirmed**.
- **Automated validation:** Bymelding’s map-first approach implies validation of location selection, but explicit automated checks are **not confirmed**.

### 6) Integration & Interoperability (How systems connect)

The retrieved sources show multiple connected surfaces, but not the technical integration layer.

- Oslo’s authenticated contact form uses national eID (MinID) per the contact page evidence in the baseline report; however, the specific MinID description is not repeated in Bymelding’s landing page and should be treated as evidenced only where cited. (Source: https://www.oslo.kommune.no/kontakt/)
- Bymelding implies a back-office case concept (“status on own cases”), but CRM/work-order integration is **not confirmed**.

### 7) Positive Effects on Citizens (Evidence-based)

The clearest evidenced citizen benefit is improved clarity about how to report effectively (precise location) and the availability of non-digital alternatives (phone/email) when map use is a barrier. The “status tracking for own cases” feature can reduce follow-up calls, but quantitative impact is **not confirmed**.

### 8) Transferable Lessons (How others can copy it)

Key transferable lessons:

- Design issue reporting around operational needs (map-first, location accuracy).
- Make status tracking explicit and require minimal user effort to access it.
- Always provide assisted channels for those who struggle with the digital interface (phone/email) and provide clear guidance on what information is needed.

### Sources (Required)

- https://www.oslo.kommune.no/min-side/
- https://www.oslo.kommune.no/kontakt/
- https://bymelding.no/

---

## Helsinki, Finland

### 1) Systems/Services in Scope (from the report + verified)

Helsinki’s in-scope systems include:

- **Asti**, the City of Helsinki education e-service for early childhood education applications and school enrolment.
- **Helsinki 3D**, the city’s 3D model/digital twin interface.
- The regional transport app context via **HSL**, with strong authentication via **Suomi.fi** referenced for accessing services with an HSL account.

(Sources: https://asti.hel.fi/ ; https://www.hel.fi/en/childhood-and-education/early-childhood-education/applying-for-early-childhood-education ; https://www.hel.fi/en/decision-making/information-on-helsinki/maps-and-geospatial-data/helsinki-3d ; https://www.hsl.fi/en/hsl/access-all-services-with-hsl-account2/strong-authentication)

### 2) Best Practices (What they do exceptionally well)

Asti’s documentation shows strong best practices in **transparent, well-specified digital journeys**. The early childhood education page describes explicit steps and states that strong authentication is required. It also documents application states (“Submitted”, “In Process”) and indicates what can and cannot be edited, which is a key trust-building practice in services where decisions have legal and financial implications.

A second best practice is leveraging **national identity infrastructure (Suomi.fi e-Identification)** for municipal services, reducing fragmented logins and enabling higher-trust transactions. (Sources: https://asti.hel.fi/ ; https://www.hsl.fi/en/hsl/access-all-services-with-hsl-account2/strong-authentication)

A third best practice is the presence of **citizen-facing digital twin assets** (Helsinki 3D). While not transactional, it supports participation, planning transparency, and civic understanding.

### 3) Key Functions (Citizen tasks enabled)

From the documented early childhood education journey, citizens can:

- Log in via strong identification and submit an early childhood education application.
- Save an application as a draft.
- Track application status (“Submitted” / “In Process”).
- View decisions electronically and see how decisions are delivered (Asti/Edlevo depending on channel).

These are high-impact tasks because they convert a complex life event into a manageable digital workflow.

(Sources: https://www.hel.fi/en/childhood-and-education/early-childhood-education/applying-for-early-childhood-education ; https://asti.hel.fi/)

### 4) UX & Service Design (How it feels and works)

The Helsinki early childhood education page provides unusually explicit UX mechanics:

- **Authentication gate**: strong identification is required.
- **Validation**: the service checks the form and warns about missing mandatory fields.
- **Draft mode**: users can save and return later.
- **Editability rules**: after submission, the applicant can edit certain parts; once processing begins, only limited changes are allowed, and some changes require contacting customer service.
- **Status tracking**: the service communicates application status.
- **Cross-service navigation**: fee decisions are handled through Edlevo for specific cases.

This is excellent service design because it clarifies “what happens next,” reduces anxiety, and prevents accidental data corruption while a decision is underway.

(Source: https://www.hel.fi/en/childhood-and-education/early-childhood-education/applying-for-early-childhood-education)

### 5) Level of Automation (How much is handled without human intervention)

- **Evidenced validation automation:** the form checks mandatory fields and provides warnings.
- **Evidenced self-service:** application submission, draft saving, and decision viewing.
- **Eligibility/decision automation:** the page does not claim rules-based eligibility decisions or straight-through approvals; **not confirmed**.
- **Notifications:** not explicitly described; **not confirmed**.

(Source: https://www.hel.fi/en/childhood-and-education/early-childhood-education/applying-for-early-childhood-education)

### 6) Integration & Interoperability (How systems connect)

- **Identity integration:** Asti and (for HSL account access) HSL use Suomi.fi strong authentication, demonstrating shared national identity rails across municipal and regional services. (Sources: https://asti.hel.fi/ ; https://www.hsl.fi/en/hsl/access-all-services-with-hsl-account2/strong-authentication)
- **Education ecosystem integration:** Edlevo is referenced for fee decisions and income information submission in specific cases, indicating cross-system workflows in education administration. (Source: https://asti.hel.fi/)

Payment and broader CRM/case management integration are **not confirmed**.

### 7) Positive Effects on Citizens (Evidence-based)

The documented digital journey reduces the need for paper applications and enables **self-service tracking and decision retrieval**, which should reduce calls and visits. The page also provides processing-time expectations (qualitative transparency). Quantitative outcomes are **not confirmed**.

### 8) Transferable Lessons (How others can copy it)

Helsinki offers a highly replicable “complex service done well” pattern:

- Publish an end-to-end journey guide that includes **state transitions** and **editability rules**.
- Implement draft saving and validation.
- Integrate with national identity.
- Make decisions retrievable digitally, with clear separation between application, decision, and fees modules.

### Sources (Required)

- https://www.hel.fi/en/childhood-and-education/early-childhood-education/applying-for-early-childhood-education
- https://asti.hel.fi/
- https://www.hsl.fi/en/hsl/access-all-services-with-hsl-account2/strong-authentication
- https://www.hel.fi/en/decision-making/information-on-helsinki/maps-and-geospatial-data/helsinki-3d

---

## Seoul, South Korea

### 1) Systems/Services in Scope (from the report + verified)

Seoul’s in-scope systems include:

- **120 Dasan Call Center**, a citizen contact center with multiple channels.
- **Smart Complaint Report** (Seoul Smart Report app) for mobile complaint submission.
- **Seoul Wallet** for storing/applying for/issuing digital certificates, and for acting as a dashboard for certain linked services.

(Sources: https://www.seoulsolution.kr/en/content/120-dasan-call-center ; https://english.seoul.go.kr/seoul-city-complaints-now-%E2%80%98smart-reported%E2%80%99/ ; https://english.seoul.go.kr/seoul-wallet-offers-7-types-e-certificate-service-including-application-and-issuance/)

### 2) Best Practices (What they do exceptionally well)

Seoul demonstrates best practice in **omnichannel accessibility with a single operational backbone**. The 120 Dasan Call Center provides voice, SMS/MMS, chat, sign-language video, and a foreign-language hotline. This is more than “many channels”: it is a deliberate inclusivity architecture where different populations can use the channel that fits them.

A second best practice is **workflow integration between digital reporting and human-assisted triage**: the Smart Complaint Report app routes complaints through the call center, which then directs them to relevant staff. This “digital intake + human triage + departmental execution” model is replicable for cities that cannot (or should not) fully automate complaint handling.

A third best practice is **digital certificate delivery and storage** through Seoul Wallet, reducing the need for paper certificates and repeated portal visits.

(Sources: https://www.seoulsolution.kr/en/content/120-dasan-call-center ; https://english.seoul.go.kr/seoul-city-complaints-now-%E2%80%98smart-reported%E2%80%99/ ; https://english.seoul.go.kr/seoul-wallet-offers-7-types-e-certificate-service-including-application-and-issuance/)

### 3) Key Functions (Citizen tasks enabled)

- Submit complaints about inconveniences via a mobile app.
- Contact the city via a single number contact center across multiple channels (voice, chat, sign-language video, etc.).
- Apply for and issue multiple e-certificate types in Seoul Wallet.
- Check reservation status for linked services and retrieve completion certificates (as described in the Seoul Wallet article).

(Sources: https://english.seoul.go.kr/seoul-city-complaints-now-%E2%80%98smart-reported%E2%80%99/ ; https://www.seoulsolution.kr/en/content/120-dasan-call-center ; https://english.seoul.go.kr/seoul-wallet-offers-7-types-e-certificate-service-including-application-and-issuance/)

### 4) UX & Service Design (How it feels and works)

The 120 Dasan model is a service-design choice to reduce “runaround.” Citizens contact one place; the system resolves or routes the issue. The multi-channel design (including sign-language video) indicates an accessibility commitment.

The Smart Complaint Report flow suggests a user journey of capture → submission → routing, but specifics like photo upload, geolocation, and status tracking are **not confirmed** from the specific retrieved pages.

Seoul Wallet’s “dashboard” framing suggests a consolidated post-transaction experience: rather than hunting across portals, the citizen has a single surface for certificates and status. (Source: https://english.seoul.go.kr/seoul-wallet-offers-7-types-e-certificate-service-including-application-and-issuance/)

### 5) Level of Automation (How much is handled without human intervention)

- **Evidenced routing/triage:** complaints submitted through the app are directed through the call center and then to relevant staff. (Source: https://english.seoul.go.kr/seoul-city-complaints-now-%E2%80%98smart-reported%E2%80%99/)
- **Self-service:** e-certificate issuance and retrieval via Seoul Wallet. (Source: https://english.seoul.go.kr/seoul-wallet-offers-7-types-e-certificate-service-including-application-and-issuance/)
- **AI-assisted triage:** not mentioned; **not confirmed**.

### 6) Integration & Interoperability (How systems connect)

Seoul provides evidence of integration at the workflow level:

- Smart Complaint Report app submissions are integrated into 120 Dasan Call Center operations, then routed to staff (cross-unit workflow). (Source: https://english.seoul.go.kr/seoul-city-complaints-now-%E2%80%98smart-reported%E2%80%99/)
- Seoul Wallet integrates multiple certificate types and acts as a dashboard connected to other reservation/learning portals. (Source: https://english.seoul.go.kr/seoul-wallet-offers-7-types-e-certificate-service-including-application-and-issuance/)

SSO, identity method, and technical API details are **not confirmed**.

### 7) Positive Effects on Citizens (Evidence-based)

The Seoul Solution page reports outcomes (as of June 2014) for the 120 Dasan Call Center:

- 61 million cumulative consultations.
- 96% satisfaction rate.
- 84.2% first-contact resolution.

These metrics suggest strong citizen impact through faster resolution and reduced escalation loops.

(Source: https://seoulsolution.kr/en/content/120-dasan-call-center-citizen-centered-quick-response-hotline)

### 8) Transferable Lessons (How others can copy it)

Key lessons for replication:

- Treat “311/contact center” as a **platform** with multi-channel accessibility and strong knowledge management.
- Integrate mobile reporting into the same operational workflow, so cases are triaged consistently.
- For certificates/letters, consider a **wallet model** where citizens can store and retrieve official documents.

**Risks/mitigations:** Multi-channel operations require staffing, training, and consistent scripts; without this, channel proliferation can degrade quality.

### Sources (Required)

- https://www.seoulsolution.kr/en/content/120-dasan-call-center-citizen-centered-quick-response-hotline
- https://english.seoul.go.kr/seoul-city-complaints-now-%E2%80%98smart-reported%E2%80%99/
- https://english.seoul.go.kr/seoul-wallet-offers-7-types-e-certificate-service-including-application-and-issuance/

---

## Copenhagen, Denmark

### 1) Systems/Services in Scope (from the report + verified)

Copenhagen’s dataset entry is anchored in a national backbone that the municipality relies on: **Digital Post**, Denmark’s system for sending and receiving digital mail from public authorities. The City of Copenhagen provides an international guidance page explaining Digital Post and the requirement to use **MitID**.

(Sources: https://en.digst.dk/systems/digital-post/about-the-national-digital-post/ ; https://international.kk.dk/live/online-self-services/digital-post/digital-post)

### 2) Best Practices (What they do exceptionally well)

Digital Post embodies a major best practice for city ecosystems: **a standardized, cross-government secure messaging channel with legal effect**. When such a mailbox exists, cities can build many digital services around it—notifications, decisions, formal communications—without each department inventing its own inbox.

The Digital Post page also describes that actions are synchronized across platforms (“actions … saved” across different access platforms). This is a crucial UX best practice: citizens can start on web and continue on mobile without losing state.

(Source: https://en.digst.dk/systems/digital-post/about-the-national-digital-post/)

### 3) Key Functions (Citizen tasks enabled)

- Receive and send official letters digitally between citizens and authorities.
- Access Digital Post via different platforms including an app.
- Authenticate using MitID.

(Sources: https://en.digst.dk/systems/digital-post/about-the-national-digital-post/ ; https://international.kk.dk/live/online-self-services/digital-post/digital-post)

### 4) UX & Service Design (How it feels and works)

Digital Post is positioned as the default communication channel for public authorities. The service design choice is to make the mailbox a common utility, reducing fragmentation. From a UX perspective, “multiple access platforms” and cross-platform synchronization support continuity.

The Copenhagen guidance page emphasizes the prerequisite: MitID login, which is a strong-auth step that can be a barrier for some groups; Denmark addresses this through broader national inclusion measures, but those are **not confirmed** from the retrieved sources here.

### 5) Level of Automation (How much is handled without human intervention)

Digital Post itself automates delivery and access to communications, and provides self-service message handling. However, automation of underlying service decisions (eligibility, approvals) depends on each service and is **not confirmed**.

### 6) Integration & Interoperability (How systems connect)

Digital Post is explicitly described as part of a “cross-governmental digital service infrastructure.” This is a core interoperability model: rather than integrating each pair of agencies separately, the mailbox acts as a hub.

MitID serves as the authentication rail. (Sources: https://en.digst.dk/systems/digital-post/about-the-national-digital-post/ ; https://international.kk.dk/live/online-self-services/digital-post/digital-post)

### 7) Positive Effects on Citizens (Evidence-based)

The evidenced citizen impact is the existence of a cross-government digital mailbox that can replace paper letters and reduce missed communications. Quantitative outcomes are **not confirmed** from the retrieved sources.

### 8) Transferable Lessons (How others can copy it)

A transferable approach is to implement or procure a “Digital Post”-like component:

- A secure mailbox with legal recognition.
- A consistent authentication mechanism.
- Cross-platform synchronization.

If a national system exists, municipalities should integrate into it rather than building parallel mailboxes.

### Sources (Required)

- https://en.digst.dk/systems/digital-post/about-the-national-digital-post/
- https://international.kk.dk/live/online-self-services/digital-post/digital-post

---

## Amsterdam, Netherlands

### 1) Systems/Services in Scope (from the report + verified)

Amsterdam’s in-scope platform is the **Amsterdam App** (municipality-produced), plus a concrete digital transaction example in municipal parking services: managing visitor parking time. The report also references the national login infrastructure **DigiD** as context for authentication across Dutch public services.

(Sources: https://play.google.com/store/apps/details?id=nl.amsterdam.app ; https://www.amsterdam.nl/en/parking/reporting-parking-time-your-visitors/ ; https://www.digid.nl/en/)

### 2) Best Practices (What they do exceptionally well)

A clear best practice is **location- and address-aware municipal guidance**. The Amsterdam App includes a waste guide that tells residents which waste streams apply and where nearby containers are, which reduces confusion and contamination.

Another best practice is a **highly operational “micro-transaction” workflow for visitors’ parking**, where residents can start/stop sessions and manage credit. This is a good example of designing around a real-world interaction: visitors arrive/leave unpredictably, so the system must support quick state changes.

### 3) Key Functions (Citizen tasks enabled)

Amsterdam App features include:

- Waste collection guidance by address (collection days, nearby containers).
- Reporting problems (unsafe situations, broken items).
- Registering and managing visitor parking sessions (start/stop, add credit).
- Using/checking City Pass information.

The visitor parking time service page describes a concrete flow: login with a permit code and PIN, schedule up to 24 hours, stop early if needed, visitors can register themselves, and iDEAL payment is referenced. (Sources: https://play.google.com/store/apps/details?id=nl.amsterdam.app ; https://www.amsterdam.nl/en/parking/reporting-parking-time-your-visitors/)

### 4) UX & Service Design (How it feels and works)

The visitor parking service is a strong example of “designed for real behavior”:

- Uses short credentials (permit code + PIN) to reduce friction.
- Supports scheduling and early termination (stop when visitor leaves).
- Allows delegation to visitors (“Your visitor can report their parking time”) which is a service-design choice to distribute effort.
- Uses iDEAL as a payment method (common in NL), which reduces payment failure.

The Amsterdam App includes “City Desk” information with waiting times, which is a hybrid service pattern: digital information to improve physical visit planning.

(Sources: https://www.amsterdam.nl/en/parking/reporting-parking-time-your-visitors/ ; https://play.google.com/store/apps/details?id=nl.amsterdam.app)

### 5) Level of Automation (How much is handled without human intervention)

- **Evidenced self-service:** residents/visitors manage parking sessions online and in-app.
- **Automated validation:** likely exists (permit code/PIN, time constraints), but not described; **not confirmed**.
- **Proactive notifications:** not mentioned; **not confirmed**.

### 6) Integration & Interoperability (How systems connect)

Amsterdam App suggests integration of multiple municipal functions (waste, reporting, City Pass, desk wait times). The visitor parking service integrates with iDEAL for payment.

Use of DigiD for Amsterdam services is **not confirmed** from these specific sources; DigiD is the national system and may apply depending on the service. (Sources: https://www.digid.nl/en/ ; https://www.amsterdam.nl/en/parking/reporting-parking-time-your-visitors/)

### 7) Positive Effects on Citizens (Evidence-based)

The visitor parking flow likely reduces trips to purchase paper permits and reduces overpayment (since sessions can be stopped). City Desk waiting time visibility reduces wasted trips. Quantitative outcomes are **not confirmed**.

### 8) Transferable Lessons (How others can copy it)

Amsterdam offers replicable patterns:

- Build “everyday convenience” modules (waste guide, parking sessions) into city apps.
- Support delegation where appropriate (visitor self-registration).
- Provide hybrid support for in-person services (waiting times, office info).

### Sources (Required)

- https://play.google.com/store/apps/details?id=nl.amsterdam.app
- https://www.amsterdam.nl/en/parking/reporting-parking-time-your-visitors/
- https://www.digid.nl/en/

---

## Tallinn, Estonia

### 1) Systems/Services in Scope (from the report + verified)

The report file cites Tallinn’s municipal parking self-service and the Tallinn open data portal. To enrich the “platform” perspective, this analysis also includes **Eesti.ee**, Estonia’s state portal, because it is a key enabler of digital services and proactive “event services,” and it frames the broader context in which city services often operate.

(Sources: https://www.tallinn.ee/en/parking ; https://data.tallinn.ee ; https://www.eesti.ee/en/)

### 2) Best Practices (What they do exceptionally well)

Estonia’s standout practice, as reflected on the Eesti.ee portal, is a **single digital gateway integrating personalized e-services** for citizens and entrepreneurs, with an explicit section for **proactive government services** (“event services” such as having a baby, getting married, settling in Estonia). This reflects a mature service-design philosophy: map services to life events and proactively guide users.

For Tallinn specifically, the parking page’s explicit mention that monthly passes can be purchased via online self-service reflects the “make routine city fees digital” best practice.

### 3) Key Functions (Citizen tasks enabled)

From Eesti.ee’s landing page examples, citizens can access:

- Personal health-related information (e.g., prescriptions, incapacity certificates, EHIC ordering).
- Identity document information.
- Notarised documents.
- Proactive event services journeys (e.g., “Having a baby”, “Getting married”, “Settling in Estonia”).

From Tallinn’s parking page:

- Purchase monthly parking passes via an online self-service.

(Sources: https://www.eesti.ee/en/ ; https://www.tallinn.ee/en/parking)

### 4) UX & Service Design (How it feels and works)

Eesti.ee demonstrates a strong UX principle: offer clear segmented entry points (“E-services for citizen”, “E-services for entrepreneurs”) and surface top tasks with direct links, while also providing a “proactive services” area that reframes government around life events.

The portal also explicitly addresses consent through cookie policy prompts on entry, which is a small but relevant trust pattern (though not a full privacy/consent model).

Tallinn’s parking page UX details (forms, status tracking, payment receipts) are **not confirmed**.

### 5) Level of Automation (How much is handled without human intervention)

Eesti.ee’s “proactive government services” section indicates a proactive approach, but the specific automation triggers (data-sharing triggers, pre-filled forms, eligibility checks) are **not confirmed** from the landing page alone.

Tallinn parking monthly pass purchase is self-service; straight-through issuance vs manual review is **not confirmed**.

### 6) Integration & Interoperability (How systems connect)

Eesti.ee is described (in its metadata/description) as a gateway that “integrates and mediates” e-services, implying a platform integration layer. Specific technical details (APIs, consent, identity methods) are **not confirmed** from the landing page content retrieved.

Tallinn Open Data is an explicit interoperability channel for city data reuse. (Source: https://data.tallinn.ee)

### 7) Positive Effects on Citizens (Evidence-based)

The evidenced citizen value is broad access to personalized e-services and proactive journeys, reducing the need to navigate multiple agencies. Quantitative metrics are **not confirmed** from the retrieved sources.

### 8) Transferable Lessons (How others can copy it)

Transferable lessons from Estonia/Tallinn include:

- Build (or align with) a national “single gateway” platform that hosts both information and personalized services.
- Move beyond catalogs to **life-event journeys**.
- Ensure cities contribute their services into the shared gateway rather than creating isolated municipal portals.

### Sources (Required)

- https://www.tallinn.ee/en/parking
- https://data.tallinn.ee
- https://www.eesti.ee/en/

---

## Taipei City, Taiwan

### 1) Systems/Services in Scope (from the report + verified)

Taipei City’s in-scope system is **TaipeiPASS (台北通)**, described as the city government’s “single-entry portal” integrating city services and resources, with supporting descriptions from Taipei City’s Department of Information Technology (DoIT). The TaipeiPASS app listing provides evidence of the mobile channel.

(Sources: https://english.gov.taipei/News_Content.aspx?n=AF7A6F484D2A4A02&sms=5B794C46F3CDE718&s=F41C724750B4C7D0 ; https://english.doit.gov.taipei/News_Content.aspx?n=519F92A9E4860CD4&sms=76C0CD5F36D7FB40&s=741931ED88117DCB ; https://play.google.com/store/apps/details?id=gov.taipei.pass)

### 2) Best Practices (What they do exceptionally well)

TaipeiPASS highlights a best practice that many cities struggle with: establishing a **single-entry access point** that is explicitly framed as integrating services and resources, and that aims to “create digital identities unique to Taipei City.” Even without detailed technical documentation in the retrieved sources, this is a clear strategic practice: treat identity and access as a product, not a per-department add-on.

### 3) Key Functions (Citizen tasks enabled)

The retrieved sources confirm the role of TaipeiPASS as a single-entry portal, but do not enumerate specific transactional modules in the pages collected. Therefore, detailed task lists are **not confirmed** from retrieved sources for this task.

Evidenced channel capability: a mobile app exists for TaipeiPASS. (Source: https://play.google.com/store/apps/details?id=gov.taipei.pass)

### 4) UX & Service Design (How it feels and works)

The service-design intent is clear: a single-entry point that reduces fragmentation. However, concrete UX mechanisms—navigation patterns, form flows, status tracking, multilingual support—are **not confirmed** from the retrieved sources.

### 5) Level of Automation (How much is handled without human intervention)

Automation capabilities (auto-fill, eligibility checks, proactive notifications) are **not confirmed** from the retrieved sources.

### 6) Integration & Interoperability (How systems connect)

DoIT’s description implies integration across online/offline city services and resources and a digital identity foundation, but specific interoperability mechanisms (SSO, APIs, payment gateways) are **not confirmed**.

### 7) Positive Effects on Citizens (Evidence-based)

A single-entry portal generally reduces discovery time and credential sprawl, but measurable impacts are **not confirmed** from the retrieved sources.

### 8) Transferable Lessons (How others can copy it)

TaipeiPASS offers a strategic lesson even when technical details aren’t public:

- Establish a city-level identity and access approach.
- Use the portal/app as the integration surface, then incrementally onboard services.

Cities copying this should publish more detailed service standards and integration documentation to enable stronger interoperability claims.

### Sources (Required)

- https://english.gov.taipei/News_Content.aspx?n=AF7A6F484D2A4A02&sms=5B794C46F3CDE718&s=F41C724750B4C7D0
- https://english.doit.gov.taipei/News_Content.aspx?n=519F92A9E4860CD4&sms=76C0CD5F36D7FB40&s=741931ED88117DCB
- https://play.google.com/store/apps/details?id=gov.taipei.pass

---

## Hong Kong, China (SAR)

### 1) Systems/Services in Scope (from the report + verified)

Hong Kong’s key in-scope platform is **iAM Smart**, a mobile app that provides “the one-stop personalised digital services platform.” The ecosystem is complemented by **DATA.GOV.HK** as the open data portal.

(Sources: https://www.iamsmart.gov.hk/en/about.html ; https://data.gov.hk/)

### 2) Best Practices (What they do exceptionally well)

iAM Smart embodies a best practice of building a digital identity layer that supports multiple functions beyond login:

- **Authentication** with biometric or PIN on the mobile device.
- **Auto form-filling** (“e-ME” form filling) using stored account information and voluntarily provided profile data.
- **Personal assistant** features including notifications, documents, billing/balance, to-do list, and application status.
- **Digital signing** (for iAM Smart+ accounts) with legal backing under the Electronic Transactions Ordinance.

These are highly replicable capabilities for cities that want to reduce repetitive form entry and create a single user profile surface.

(Source: https://www.iamsmart.gov.hk/en/about.html)

### 3) Key Functions (Citizen tasks enabled)

Based on the iAM Smart description, citizens can:

- Use a single identity to log in to iAM Smart-enabled services without remembering multiple passwords.
- Use biometric/PIN authentication for online services.
- Auto-fill forms with previously provided personal details, reducing repeated uploads (address proof repetition is explicitly mentioned).
- Receive government service updates via a personal assistant.
- For iAM Smart+ users, digitally sign documents with legal backing.

(Sources: https://www.iamsmart.gov.hk/en/about.html ; https://www.iamsmart.gov.hk/en/about-version.html)

### 4) UX & Service Design (How it feels and works)

iAM Smart’s UX design is oriented around minimizing friction:

- “Needless to remember different account names and passwords.”
- “Needless to fill in the same personal details and upload address proof repeatedly.”

It also provides multiple registration paths, including remote online registration and in-person assisted registration through kiosks/counters and mobile registration teams for those needing help (e.g., elderly). This is a critical inclusion practice: digital identity is only equitable if onboarding is supported.

(Source: https://www.iamsmart.gov.hk/en/about.html)

### 5) Level of Automation (How much is handled without human intervention)

- **Evidenced auto-fill:** e-ME form filling reuses stored account/profile data.
- **Evidenced notifications:** personal assistant services for receiving government service updates.
- **Eligibility checks and straight-through processing:** not described; **not confirmed**.

(Source: https://www.iamsmart.gov.hk/en/about.html)

### 6) Integration & Interoperability (How systems connect)

iAM Smart is explicitly designed as a platform enabling access to “iAM Smart enabled online services,” implying federated integration. The personal assistant also suggests a unified interface over “your personal dealings with the data providers,” but the technical integration mechanism, consent model, and API approach are **not confirmed**.

DATA.GOV.HK provides open data interoperability for the broader ecosystem. (Source: https://data.gov.hk/)

### 7) Positive Effects on Citizens (Evidence-based)

The evidenced benefits are primarily experiential: fewer passwords, reduced repetitive data entry, reduced need to repeatedly upload address proof, and centralized updates/status. Quantitative adoption and time savings are **not confirmed** from retrieved sources.

### 8) Transferable Lessons (How others can copy it)

Cities can replicate iAM Smart’s approach by:

- Treating digital identity as a **platform with value-added features** (auto-fill, notifications, signing).
- Investing in onboarding support (kiosks, counters, mobile teams) to avoid excluding less digitally confident residents.
- Building legal and governance frameworks for digital signing.

### Sources (Required)

- https://www.iamsmart.gov.hk/en/about.html
- https://www.iamsmart.gov.hk/en/about-version.html
- https://data.gov.hk/

---

## Tokyo, Japan

### 1) Systems/Services in Scope (from the report + verified)

Tokyo’s entry in the report uses national-level platforms relevant to residents: **Mynaportal** (a government portal/app for administrative procedures) and the **My Number** system, plus Tokyo Metropolitan Government Open Data at the metro level.

(Sources: https://play.google.com/store/apps/details?id=jp.go.cas.mpa ; https://www.digital.go.jp/en/policies/mynumber ; https://www.digital.go.jp/en/resources/user-centered-approach-guidebook/case-study/mynaportal ; https://opendata.metro.tokyo.lg.jp)

### 2) Best Practices (What they do exceptionally well)

The primary best practice is the establishment of a national identifier and identity credential (My Number / My Number Card) that supports digital procedures. Mynaportal is described as “an online window for administrative procedures,” including child-rearing and nursing care, which indicates alignment with life-event needs.

Another best practice is publishing a user-centered case study about Mynaportal through the Digital Agency’s resources, which signals investment in service design practice and continuous improvement. (Source: https://www.digital.go.jp/en/resources/user-centered-approach-guidebook/case-study/mynaportal)

### 3) Key Functions (Citizen tasks enabled)

The Mynaportal app listing describes the app as enabling administrative procedures (including child-rearing and nursing care). Specific step-by-step tasks are **not confirmed** from retrieved sources.

Tokyo Open Data provides data access at metropolitan level. (Source: https://opendata.metro.tokyo.lg.jp)

### 4) UX & Service Design (How it feels and works)

The Digital Agency’s emphasis on a user-centered approach suggests structured UX work, but concrete patterns (forms, notifications, status tracking) are **not confirmed** from the sources retrieved here.

### 5) Level of Automation (How much is handled without human intervention)

Automation features are **not confirmed** from the retrieved sources.

### 6) Integration & Interoperability (How systems connect)

My Number provides a standardized system underpinning digital procedures, and Mynaportal provides a single window. The technical integration architecture and SSO behaviors are **not confirmed**.

### 7) Positive Effects on Citizens (Evidence-based)

Evidenced impact is the existence of a digital window for procedures; quantitative outcomes are **not confirmed**.

### 8) Transferable Lessons (How others can copy it)

The Tokyo/Japan lesson is that local digital services become far easier when national identity and procedure infrastructure exists. Cities without a national eID can still implement a municipal identity layer, but must plan governance and assurance levels carefully.

### Sources (Required)

- https://www.digital.go.jp/en/policies/mynumber
- https://www.digital.go.jp/en/resources/user-centered-approach-guidebook/case-study/mynaportal
- https://play.google.com/store/apps/details?id=jp.go.cas.mpa
- https://opendata.metro.tokyo.lg.jp

---

## Abu Dhabi, United Arab Emirates

### 1) Systems/Services in Scope (from the report + verified)

Abu Dhabi’s in-scope platform is **TAMM**, Abu Dhabi’s government services portal/app, with concrete verified service flows including paying traffic fines and renewing vehicle registration, both requiring **UAE PASS**.

(Sources: https://www.tamm.abudhabi/ ; https://www.tamm.abudhabi/en/life-events/individual/DriveTransport/fines-violations/paytrafficfines ; https://www.tamm.abudhabi/en/life-events/individual/DriveTransport/Manage-your-Vehicle/requesttorenewvehiclelicence)

### 2) Best Practices (What they do exceptionally well)

TAMM demonstrates a best practice of organizing services into **guided “life events” journeys**, which can reduce cognitive load compared to agency catalogs. The service pages show structured steps and clearly indicate that UAE PASS login is required.

Another best practice is aligning with the national identity rail (UAE PASS), enabling secure access across high-impact driving/transport services.

### 3) Key Functions (Citizen tasks enabled)

From the verified service pages, citizens can:

- Renew vehicle registration card.
- Pay traffic fines.

These are frequent, high-volume transactions that benefit significantly from end-to-end digitization.

(Sources: https://www.tamm.abudhabi/en/life-events/individual/DriveTransport/Manage-your-Vehicle/requesttorenewvehiclelicence ; https://www.tamm.abudhabi/en/life-events/individual/DriveTransport/fines-violations/paytrafficfines)

### 4) UX & Service Design (How it feels and works)

The TAMM pages demonstrate a guided flow pattern typical of mature service portals:

- Start with a life-event/category page.
- Require login via UAE PASS.
- Present requirements and steps for completion.
- Provide an explicit “Pay” action where fees apply.

Details like saving drafts, status tracking, notifications, and accessibility features are **not confirmed** from the retrieved sources.

### 5) Level of Automation (How much is handled without human intervention)

- **Evidenced self-service:** paying fines and renewing registration can be done online with authenticated access.
- **Automated eligibility and straight-through processing:** not described; **not confirmed**.

### 6) Integration & Interoperability (How systems connect)

- **Identity integration:** UAE PASS is required for transactions. (Source: https://www.tamm.abudhabi/en/life-events/individual/DriveTransport/fines-violations/paytrafficfines)

Payment gateway details and integration with departmental case systems are **not confirmed**.

### 7) Positive Effects on Citizens (Evidence-based)

The primary evidenced effect is enabling digital completion of vehicle/fines processes, which should reduce in-person visits. Quantitative outcomes are **not confirmed**.

### 8) Transferable Lessons (How others can copy it)

TAMM suggests a replicable implementation sequence:

- Start with high-volume “drive/transport” services.
- Use a national or city digital ID for secure access.
- Publish step-by-step service pages to reduce errors.

### Sources (Required)

- https://www.tamm.abudhabi/
- https://www.tamm.abudhabi/en/life-events/individual/DriveTransport/fines-violations/paytrafficfines
- https://www.tamm.abudhabi/en/life-events/individual/DriveTransport/Manage-your-Vehicle/requesttorenewvehiclelicence

---

## Paris, France

### 1) Systems/Services in Scope (from the report + verified)

Paris’s in-scope platforms include:

- **DansMaRue**, a City of Paris mobile and web reporting tool for anomalies in public space.
- Paris’s open data portal (**Open Data Paris**), which can support transparency and analysis.

(Sources: https://www.paris.fr/dossiers/l-application-dansmarue-65 ; https://dansmarue.paris.fr/dansmarue/ ; https://opendata.paris.fr)

### 2) Best Practices (What they do exceptionally well)

Paris demonstrates a strong best practice of **structured participatory reporting**, with careful UX guidance to improve data quality. The “How do I use DansMaRue?” page describes practical steps to ensure reports are processed efficiently, including deduplication behavior, precise address verification, and correct categorization.

A particularly replicable practice is allowing residents to **“follow” an anomaly** to receive messages about its progress—this is a transparency and trust-building mechanism that reduces repeated reporting and “what’s happening?” calls.

(Source: https://www.paris.fr/en/pages/how-do-i-use-dansmarue-32511)

### 3) Key Functions (Citizen tasks enabled)

Citizens can:

- Report anomalies (cleanliness, parking, street furniture, roads, parks and gardens).
- Add photos and descriptions to improve processing.
- Avoid duplicates by searching for existing reports and “following” them to receive progress messages.
- Choose location via geolocation, search bar, or map.

These functions cover the full reporting journey from capture to follow-up.

(Source: https://www.paris.fr/en/pages/how-do-i-use-dansmarue-32511)

### 4) UX & Service Design (How it feels and works)

The DansMaRue guide provides detailed UX patterns that many cities miss:

- **Deduplication policy:** duplicates may be closed in favor of the first entry; users can “follow” instead.
- **Address accuracy as a quality gate:** incorrect localization is stated as a top cause of rejection; the app provides multiple location entry methods.
- **Category tree + search:** users can select report types via a hierarchical taxonomy or via a search engine.
- **Favorites:** users can star frequent report types as favorites.
- **Photo guidance and privacy:** guidance encourages useful photos while warning against photographing faces and discouraging denunciation.
- **Priority field:** citizens can indicate perceived priority, but agents validate it.

This combination is strong service design: it improves input quality, reduces operational waste, and communicates norms (no abuse, respect for privacy).

(Source: https://www.paris.fr/en/pages/how-do-i-use-dansmarue-32511)

### 5) Level of Automation (How much is handled without human intervention)

- **Evidenced self-service:** users can submit reports and follow anomalies.
- **Automated duplicate detection:** the guide implies duplicate handling, but whether duplicates are detected automatically or via staff review is **not confirmed**.
- **Automated routing:** categorization likely routes to competent teams, but not explicitly described; **not confirmed**.

### 6) Integration & Interoperability (How systems connect)

Integration with back-office work order systems is likely for such platforms but is **not confirmed** in the retrieved sources. Paris Open Data provides a separate interoperability channel for data reuse.

### 7) Positive Effects on Citizens (Evidence-based)

The “follow” mechanism and improved report quality guidance likely reduce repeat reporting and speed up resolution by making reports more actionable. Quantitative resolution time or satisfaction metrics are **not confirmed** from retrieved sources.

### 8) Transferable Lessons (How others can copy it)

Paris offers a high-value replicable pattern for 311-style reporting:

- Publish “how to report well” guidance inside and outside the app.
- Implement follow/subscription to avoid duplicates.
- Use taxonomy + search + favorites to make categorization usable.
- Add explicit privacy and anti-abuse rules.

### Sources (Required)

- https://www.paris.fr/dossiers/l-application-dansmarue-65
- https://www.paris.fr/en/pages/how-do-i-use-dansmarue-32511
- https://dansmarue.paris.fr/dansmarue/
- https://opendata.paris.fr

---

## Cross-City Best Practices (Synthesis Across All 16)

Across the 16-city inventory, several cross-cutting patterns emerge.

A first pattern is the dominance of the **“single front door”** concept, implemented in different forms. Singapore’s LifeSG and DubaiNow represent mobile-first aggregation, where the value proposition is “many services in one app” and the design challenge is coherent navigation at scale (https://www.life.gov.sg/app ; https://www.digitaldubai.ae/apps-services/details/dubai-now). New York City’s NYC311 illustrates a hub-and-spoke web portal that consolidates discovery and then hands off to specialized systems for payment or execution (https://portal.311.nyc.gov/). Zurich’s “Mein Konto” represents a municipal-account front door, emphasizing consistent access and identity continuity (https://www.stadt-zuerich.ch/de/service/mein-konto.html). These approaches differ, but the transferable principle is the same: **reduce fragmentation and make wayfinding predictable**.

A second pattern is that mature ecosystems rely on **shared identity rails**. DubaiNow and Abu Dhabi TAMM require UAE PASS for login (https://www.digitaldubai.ae/apps-services/details/dubai-now ; https://www.tamm.abudhabi/en/life-events/individual/DriveTransport/fines-violations/paytrafficfines). Helsinki’s municipal education services and HSL strong authentication rely on Suomi.fi (https://asti.hel.fi/ ; https://www.hsl.fi/en/hsl/access-all-services-with-hsl-account2/strong-authentication). Copenhagen’s Digital Post requires MitID and is part of a cross-government infrastructure (https://en.digst.dk/systems/digital-post/about-the-national-digital-post/). Hong Kong’s iAM Smart provides a mobile identity platform with biometric/PIN authentication and extends into auto-fill and signing (https://www.iamsmart.gov.hk/en/about.html). The replicable lesson is that identity is not just security; it is the **enabler of pre-fill, personalization, and post-submission tracking**.

A third pattern is the importance of **communication and tracking** as a core service layer. Digital Post is effectively a national mailbox, enabling consistent, legally recognized communications across authorities (https://en.digst.dk/systems/digital-post/about-the-national-digital-post/). Seoul’s 120 Dasan model shows that contact centers can be designed for accessibility and integrated with digital intake (https://seoulsolution.kr/en/content/120-dasan-call-center-citizen-centered-quick-response-hotline). Paris’s DansMaRue illustrates the value of subscription/following for progress updates, reducing duplicates and improving transparency (https://www.paris.fr/en/pages/how-do-i-use-dansmarue-32511).

A fourth pattern is that advanced service design is visible where jurisdictions publish **journey mechanics**: Helsinki’s page documents draft saving, validation, and status states, and explains editability rules once processing begins (https://www.hel.fi/en/childhood-and-education/early-childhood-education/applying-for-early-childhood-education). Paris documents how to avoid rejection via correct location and categorization. These practices are replicable irrespective of technology stack: publish clear rules, expose status, and design for error prevention.

In terms of maturity, the set suggests a rough ladder:

- **Foundational**: open data portals and basic online information; basic payment links.
- **Transactional**: online payments, applications, and reporting tools.
- **Integrated**: shared identity rails; unified portals/apps; consistent case concepts.
- **Proactive / life-event orchestration**: event services and proactive guidance (as surfaced on Eesti.ee’s proactive services section) (https://www.eesti.ee/en/).

Finally, common gaps are also visible in public documentation. Even in advanced cities, public pages often do not disclose details about back-office interoperability (CRM/work-order integration, consent models) or automation (eligibility rules, straight-through processing). This is not necessarily a lack of capability, but it is a **transparency gap** that makes benchmarking and replication harder. A practical recommendation for cities is to publish service standards and integration documentation to enable ecosystem learning.
