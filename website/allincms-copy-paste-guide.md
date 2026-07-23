# AllinCMS Copy-and-Paste Implementation Guide

> **Purpose:** This is a step-by-step entry manual for a non-technical editor. It does **not** authorize access to, or changes in, AllinCMS.
>
> **Approved names:** formal company name **D-TOP MOLD CO.,LTD .**; brand name **D-TOP MOLD**.
>
> **Source note:** The requested `website/allincms-implementation-plan.md` and `company-catalog.pdf` do not exist under those exact filenames in the approved repository snapshot. The available catalog is `company-catalog.pdf.pdf`. This guide therefore uses the approved files that are present: the eight page-copy files, `website/company-source-summary.md`, and `company-catalog.pdf.pdf`. Any AllinCMS menu or field label that cannot be verified from those sources is marked **[TO BE CONFIRMED]**.

## Before You Start

1. Work on a staging or draft version, not the live page.
2. Do not request or share a password, Cookie, one-time code, or CAPTCHA response as part of this process.
3. In AllinCMS, first look for an existing default record that serves the required purpose. **Edit the default record whenever possible.** Create a record only when the required record is absent.
4. The menu paths below are content-specification paths. The exact labels in this AllinCMS installation are **[TO BE CONFIRMED]**. If a label differs, stop and have the CMS owner map the equivalent menu; do not guess.
5. Save every item as **Draft/Hidden** first. Preview it, complete the checks, and publish only the items explicitly permitted below.
6. Never publish the literal marker `[TO BE CONFIRMED]`. A field or module containing that marker must remain blank, disabled, hidden, or in Draft until approved information replaces it.
7. Use only rights-approved original images. Catalog images are capability examples only. Remove customer marks and confidential data through selection of a clean approved original—not by making unsupported claims in the caption.
8. Do not reuse, trace, redraw, or edit the legacy catalog wordmark. The header and footer logo remain empty until an approved transparent SVG (preferred) or PNG is supplied.

## Entry Conventions

| Guide label | AllinCMS field to use |
|---|---|
| Record name | `Title`, `Name`, or equivalent **[TO BE CONFIRMED]** |
| Slug | `Slug`, `URL`, `Alias`, or equivalent **[TO BE CONFIRMED]** |
| Heading | `H1`, `Page Heading`, `Banner Title`, or equivalent **[TO BE CONFIRMED]** |
| English content | `Content`, `Description`, `Body`, rich-text editor, or equivalent **[TO BE CONFIRMED]** |
| SEO Title | `SEO Title`, `Meta Title`, or equivalent **[TO BE CONFIRMED]** |
| Meta Description | `Meta Description` or equivalent **[TO BE CONFIRMED]** |
| Image | `Featured Image`, `Banner`, `Thumbnail`, module image, or equivalent **[TO BE CONFIRMED]** |
| CTA | `Button Text` plus `Button Link`, or equivalent **[TO BE CONFIRMED]** |
| Visibility | `Status`, `Published`, `Visible`, or equivalent **[TO BE CONFIRMED]** |

**Copying rule:** Copy only the English text inside the block quotes. Do not copy the guide labels, warnings, markdown heading marks, or `[TO BE CONFIRMED]` text to a public page.

**Slug/SEO rule for modules:** A module inside a page does not receive its own Slug, SEO Title, or Meta Description. It inherits those fields from its parent page. If this AllinCMS installation unexpectedly displays module-level SEO fields, leave them blank rather than duplicating the page metadata. Header and Footer are global components and likewise have no independent public Slug or page metadata.

---

# Phase 1 — Product Categories

## 1.1 Enter the five primary categories

- **Left menu:** `Product Management > Product Categories` **[TO BE CONFIRMED]**.
- **Action:** Modify five default categories first. Create a new category only when fewer than five suitable default records exist. Do not create duplicates.
- **Common fields:** `Category Name`, `Parent Category`, `Slug`, `Short Description`, `Category Image`, `SEO Title`, `Meta Description`, `Sort Order`, `Status` **[exact labels TO BE CONFIRMED]**.
- **Parent:** Use the existing top-level capabilities/products parent **[TO BE CONFIRMED]**.
- **Initial status:** Draft/Hidden.

### Category A — CNC Machining

- **Category Name:** `CNC Machining`
- **Slug:** `/capabilities/cnc-machining/`
- **Short Description:**
  > CNC-milled and CNC-turned parts for prototype, precision-part, and tooling requirements.
- **SEO Title:** `CNC Machining Services | D-TOP MOLD`
- **Meta Description:** `Review CNC milling and CNC turning support for prototype, precision-part, and tooling requirements from D-TOP MOLD.`
- **Image:** Rights-approved close-up of CNC milling or turning; no customer identifier, confidential drawing, machine-count claim, tolerance, or legacy wordmark.
- **CTA:** `Learn More`
- **CTA URL:** `/capabilities/cnc-machining/`
- **Check after save:** Open the draft preview; confirm the category name, one canonical URL, image crop, CTA destination, and American spelling. If the destination page does not exist, keep the CTA/category hidden.

### Category B — Precision Mold Parts

- **Category Name:** `Precision Mold Parts`
- **Slug:** `/capabilities/precision-mold-parts/`
- **Short Description:**
  > Inserts, cavities and cores, lifters, sliders, and pins for mold-part requirements.
- **SEO Title:** `Precision Mold Parts | D-TOP MOLD`
- **Meta Description:** `Explore inserts, cavities and cores, lifters, sliders, and pins for precision mold-part requirements from D-TOP MOLD.`
- **Image:** Rights-approved mold insert, cavity/core, lifter, slider, or pin image with a neutral process caption.
- **CTA:** `Learn More`
- **CTA URL:** `/capabilities/precision-mold-parts/`
- **Check after save:** Preview and confirm that no brand, customer, certification, quantity, or accuracy claim appears. Keep hidden if the destination page is absent.

### Category C — Rapid Prototyping

- **Category Name:** `Rapid Prototyping`
- **Slug:** `/capabilities/rapid-prototyping/`
- **Short Description:**
  > Prototype support using CNC machining and catalog-listed SLA and SLS 3D printing.
- **SEO Title:** `Rapid Prototyping | D-TOP MOLD`
- **Meta Description:** `Review rapid prototype support using CNC machining and catalog-listed SLA and SLS 3D printing for part and project evaluation.`
- **Image:** Rights-approved CNC-machined, SLA, or SLS prototype example; caption only the process, not a customer or end user.
- **CTA:** `Learn More`
- **CTA URL:** `/capabilities/rapid-prototyping/`
- **Check after save:** Confirm `/capabilities/rapid-prototyping/` opens the intended page and the image is not presented as named customer work.

### Category D — Injection Mold Making

- **Category Name:** `Injection Mold Making`
- **Slug:** `/capabilities/injection-mold-making/`
- **Short Description:**
  > Product review, DFM support, mold design, manufacture, trial, tuning, and inspection.
- **SEO Title:** `Plastic Injection Mold Making | D-TOP MOLD`
- **Meta Description:** `Review DFM, mold design, manufacture, trial, tuning, inspection, and shipment support for plastic injection mold projects from D-TOP MOLD.`
- **Image:** Rights-approved open injection mold or mold-machining photograph with no customer marks.
- **CTA:** `Learn More`
- **CTA URL:** `/capabilities/injection-mold-making/`
- **Check after save:** Confirm the page has no fixed timing, trial-count, software-version, equipment-count, or accuracy claim.

### Category E — Injection Molding

- **Category Name:** `Injection Molding`
- **Slug:** `/capabilities/injection-molding/`
- **Short Description:**
  > Mold testing, low-quantity molding, and production molding, with quantities evaluated for each project.
- **SEO Title:** `Mold Trials & Injection Molding | D-TOP MOLD`
- **Meta Description:** `Explore mold testing, trial reporting, sample inspection, low-quantity molding, and production injection molding support from D-TOP MOLD.`
- **Image:** Rights-approved injection-machine or mold-trial photograph without an unverified press range, capacity, or nameplate claim.
- **CTA:** `Learn More`
- **CTA URL:** `/capabilities/injection-molding/`
- **Check after save:** Confirm the copy says quantities are project-specific and contains no press range, equipment count, production capacity, or universal schedule.

## 1.2 Category completion check

1. Sort the categories in the A–E order above.
2. Confirm there are no duplicate slugs.
3. Confirm every category is Draft/Hidden until its destination and image are ready.
4. Search visible English copy for the unapproved British-spelled variant of “mold”; the only spelling exception is the literal registered email domain after contact approval.

---

# Phase 2 — Representative Products or Projects

The approved sources do not establish publishable named case studies, customers, results, testimonials, or permissions. Therefore, do **not** publish a “Featured Projects” record yet. The safest CMS preparation is to repurpose default products as neutral **capability examples**, leave them Draft/Hidden, and replace them only after rights-approved images and captions are supplied.

- **Left menu:** `Product Management > Products` or `Projects` **[TO BE CONFIRMED]**.
- **Action:** Modify default sample products/projects. Create new records only if no defaults exist.
- **Fields:** `Title`, `Category`, `Slug`, `Summary`, `Content`, `Featured Image/Gallery`, `SEO Title`, `Meta Description`, `Button Text`, `Button Link`, `Status` **[exact labels TO BE CONFIRMED]**.
- **Status for every record below:** Draft/Hidden until image rights and neutral caption are approved.

## 2.1 Injection Mold Capability Example

- **Title:** `Injection Mold Capability Example`
- **Category:** `Injection Mold Making`
- **Slug:** `/applications/injection-mold-capability-example/`
- **Summary/Content:**
  > This anonymized capability example illustrates plastic injection mold support from product review and mold design through manufacture, trial, inspection, tuning, approval, packing, and after-sales support. Project construction, timing, and trial requirements are reviewed against the supplied part, material, quantity, and quality requirements. This example does not identify or imply a customer relationship, endorsement, certification, or regulatory compliance.
- **SEO Title:** `Injection Mold Capability Example | D-TOP MOLD`
- **Meta Description:** `See an anonymized example of D-TOP MOLD injection mold support from project review and design through trial, inspection, and approval.`
- **Image:** One approved open-mold image plus, if available, approved design, machining, trial, and sample-inspection images. No logos, identifying parts, or confidential drawings.
- **CTA:** `Discuss a Mold Project`
- **CTA URL:** `/request-a-quote/`
- **Check after save:** Preview while logged out or through the staging preview. Confirm “capability example” is visible, no customer/result is implied, and the record is not publicly listed while approval is pending.

## 2.2 Injection Molding Capability Example

- **Title:** `Injection Molding Capability Example`
- **Category:** `Injection Molding`
- **Slug:** `/applications/injection-molding-capability-example/`
- **Summary/Content:**
  > This anonymized capability example illustrates mold-trial and injection-molding support. Trial activities can include recording parameters, producing samples, checking mold and part conditions, measuring sample dimensions, summarizing findings, and tuning the mold where required. Scope, quantity, capacity, and schedule are evaluated for each project. This example does not identify or imply a customer relationship, endorsement, certification, or regulatory compliance.
- **SEO Title:** `Injection Molding Capability Example | D-TOP MOLD`
- **Meta Description:** `See an anonymized mold-trial and injection-molding capability example covering samples, inspection, findings, and project-specific review.`
- **Image:** Approved mold-trial, non-branded sample, and dimensional-inspection images; do not show an unverified tonnage range or machine inventory.
- **CTA:** `Request a Molding Review`
- **CTA URL:** `/request-a-quote/`
- **Check after save:** Confirm there are no numerical capacity, cycle, quantity, timing, press-range, or compliance claims. Keep Draft/Hidden pending image approval.

## 2.3 Rapid Prototype Capability Example

- **Title:** `Rapid Prototype Capability Example`
- **Category:** `Rapid Prototyping`
- **Slug:** `/applications/rapid-prototype-capability-example/`
- **Summary/Content:**
  > This anonymized capability example illustrates prototype support using CNC machining and catalog-listed SLA and SLS 3D printing. The route is reviewed against geometry, material needs, quantity, evaluation purpose, and finishing requirements. Current parameters and deliverables are established during project review. This example does not identify or imply a customer relationship or endorsement.
- **SEO Title:** `Rapid Prototype Capability Example | D-TOP MOLD`
- **Meta Description:** `See an anonymized rapid prototype capability example using CNC machining and catalog-listed SLA and SLS 3D printing.`
- **Image:** Approved side-by-side examples captioned only `CNC-machined example`, `SLA example`, and `SLS example` as applicable.
- **CTA:** `Request a Prototype Quote`
- **CTA URL:** `/request-a-quote/`
- **Check after save:** Confirm process labels match the actual approved image and no material, tolerance, machine-ownership, partner, finish, or build-limit claim has been added.

---

# Phase 3 — Three Foundation Articles

These are source-based starter articles. Technical review and final URLs are still required, so keep them Draft/Hidden. Do not show the homepage `Technical Articles` module until all three have been reviewed and published.

- **Left menu:** `Article Management > Articles` (or `News/Blog`) **[TO BE CONFIRMED]**.
- **Action:** Modify three default sample articles first. Create new articles only if fewer than three default records exist.
- **Category:** Use or rename one default category to `Technical Articles`; create it only if absent.
- **Fields:** `Article Title`, `Category`, `Slug`, `Excerpt`, `Content`, `Featured Image`, `SEO Title`, `Meta Description`, `CTA/Button`, `Status` **[exact labels TO BE CONFIRMED]**.

## 3.1 Preparing Information for a Mold RFQ

- **Slug:** `/articles/preparing-information-for-a-mold-rfq/`
- **SEO Title:** `Preparing Information for a Mold RFQ | D-TOP MOLD`
- **Meta Description:** `Use this checklist to organize drawings, material, quantity, quality, timing, and other available inputs for an injection mold project review.`
- **Excerpt:**
  > A useful mold-project review starts with the information already available. Organize the part files, material, quantity, quality needs, and target timing before submitting an RFQ.
- **Content:**
  > ## Start with the available part definition
  >
  > Provide available 2D and 3D part files or a clear sample description. Identify the drawing revision so that the project team knows which definition should be reviewed. File formats, upload limits, confidentiality, and retention terms must be confirmed before files are sent through a website upload channel.
  >
  > ## Describe the application and material
  >
  > Explain the part application and list the resin and grade if known. Material choice can affect the review of the part, mold, trial, and molding requirements. If the final grade is not decided, state the material objective rather than guessing.
  >
  > ## State quantity and mold requirements
  >
  > Include the expected prototype, mold, or molded-part quantity. If tooling already exists, describe its condition and provide available specifications. Quantities and production requirements are evaluated for each project rather than treated as fixed capabilities.
  >
  > ## Identify quality and appearance needs
  >
  > Mark critical dimensions, tolerances, appearance criteria, inspection needs, and the required report format when these are known. Acceptance criteria should come from the controlled project specification.
  >
  > ## Add timing, packaging, and shipment needs
  >
  > Provide the target timing and any known packaging or shipment requirements. Timing is established by project scope and should not be treated as a universal promise.
  >
  > Missing information can be discussed during review. The goal is to give the project team a clear starting point without inventing requirements that have not yet been decided.
- **Image:** Approved non-confidential drawing and project checklist; no readable proprietary dimensions.
- **CTA:** `Request a Mold Quote`
- **CTA URL:** `/request-a-quote/`
- **Check after save:** Verify heading hierarchy, excerpt, metadata, internal link, and mobile readability. Keep Draft until technical review and upload/data-handling approval.

## 3.2 What Happens During a Mold Trial?

- **Slug:** `/articles/what-happens-during-a-mold-trial/`
- **SEO Title:** `What Happens During a Mold Trial? | D-TOP MOLD`
- **Meta Description:** `Review the documented mold-trial path: set and record parameters, make samples, inspect conditions and dimensions, summarize findings, and tune as needed.`
- **Excerpt:**
  > A mold trial provides samples and records for review. The documented workflow covers trial parameters, mold and part checks, dimensional inspection, findings, and tuning where required.
- **Content:**
  > ## Prepare for the trial
  >
  > The mold and project requirements are reviewed before the trial. The applicable part material, available specifications, inspection needs, and trial plan should be established for the project.
  >
  > ## Set and record trial parameters
  >
  > During the trial, the relevant parameters are set and recorded. These records help connect the trial conditions with the samples produced for review.
  >
  > ## Produce and inspect samples
  >
  > Samples are produced and the mold and part conditions are checked. Sample dimensions can be measured against the approved project requirements. The documented workflow identifies trial-parameter records and a first-article inspection report before sample approval.
  >
  > ## Summarize findings and tune where required
  >
  > Trial findings are summarized and the mold is tuned where required. Further action depends on the findings and the project plan; no universal trial count or timing should be assumed.
  >
  > ## Submit samples for approval
  >
  > Samples and agreed records are prepared for customer review. After approval, the workflow can continue to the agreed molding, packing, shipping, and support requirements.
  >
  > Trial scope, acceptance criteria, reporting, timing, and production requirements must be confirmed for each project.
- **Image:** Approved sequence showing an installed mold, non-branded sample, and inspection; no unverified machine specifications.
- **CTA:** `Request a Molding Review`
- **CTA URL:** `/request-a-quote/`
- **Check after save:** Confirm no fixed timing, number of trials, cycle, capacity, or guaranteed outcome appears. Test CTA and keep Draft until technical review.

## 3.3 How Mold Inserts and Samples Are Inspected

- **Slug:** `/articles/how-mold-inserts-and-samples-are-inspected/`
- **SEO Title:** `How Mold Inserts and Samples Are Inspected | D-TOP MOLD`
- **Meta Description:** `Learn how project-specific checks can support mold steel, electrodes, mold inserts, molds, and sample dimensions during mold development.`
- **Excerpt:**
  > Inspection activities can cover mold steel, electrodes, mold inserts, molds, and sample dimensions. The checkpoints and report requirements depend on the approved project specification.
- **Content:**
  > ## Define the inspection scope
  >
  > Begin with the controlled drawing revision, critical dimensions, tolerances, material requirements, appearance criteria, sampling needs, report format, and acceptance criteria available for review.
  >
  > ## Check key stages of mold development
  >
  > The approved source shows hardness checking, electrode measurement, mold-insert measurement, mold and part checking, and sample measurement. Project-specific checkpoints should be agreed before manufacturing and trial work proceeds.
  >
  > ## Select suitable measurement methods
  >
  > Documented measurement categories include coordinate measuring machines, 2D measurement and projection systems, hardness detection, height measurement, industrial microscopes, roughness testing, and roundness measurement. The appropriate method depends on the feature and project requirement.
  >
  > ## Review the agreed records
  >
  > Depending on scope, workflow outputs can include process planning, progress reporting, mold-trial parameters, first-article inspection reporting, mold-tuning records, approval records, and shipment documents. Required content and acceptance criteria must be defined for the project.
  >
  > Equipment brands, models, quantities, ranges, accuracy values, certifications, and industry-specific compliance must not be inferred from an image or published without current approval.
- **Image:** Approved mold-insert or sample measurement image; generic method caption only.
- **CTA:** `Discuss Inspection Requirements`
- **CTA URL:** `/request-a-quote/`
- **Check after save:** Confirm no certificate, accuracy, equipment quantity, brand/model, or compliance claim is visible. Test the CTA and keep Draft until technical review.

---

# Phase 4 — Home Page Modules

- **Left menu:** `Page Management > Home` for page modules; `Global Content > Header` and `Global Content > Footer` for shared elements **[exact labels TO BE CONFIRMED]**.
- **Action:** Modify the existing default Home page. Do not create a second homepage.
- **Page fields:**
  - `Page Name`: `Home`
  - `Slug`: `/`
  - `SEO Title`: `D-TOP MOLD | Injection Molds, CNC Machining & Mold Parts`
  - `Meta Description`: `Explore injection mold making, injection molding, precision mold parts, CNC machining, rapid prototyping, and inspection support from D-TOP MOLD.`
  - `H1`: `Injection Mold, Machining & Molding Support`
- **Module action:** Reorder existing default modules. Add a module only if the required type is missing. Keep unresolved modules disabled.

## 4.1 Header

- **Fields:** `Logo`, `Navigation Items`, `CTA Text`, `CTA Link` **[TO BE CONFIRMED]**.
- **Brand/text fallback:** `D-TOP MOLD` only if the template supports accessible text branding. Do not manufacture a logo image.
- **Logo image:** Approved transparent SVG or PNG **[TO BE CONFIRMED]**; leave empty until supplied.
- **Navigation:** `Home` → `/`; `Capabilities` → `/capabilities/`; `Applications` → `/applications/`; `Project Process` → `/process/`; `About` → `/about/`; `Contact` → `/contact/`.
- **CTA:** `Request a Quote` → `/request-a-quote/`.
- **Check:** Test desktop and mobile navigation, keyboard focus, active state, and all URLs. Ensure no broken logo placeholder appears.

## 4.2 Hero Banner

- **Module title/internal name:** `Hero Banner`
- **Eyebrow or subtitle:** `From Drawing or Sample to Molded Part`
- **Heading:** `Injection Mold, Machining & Molding Support`
- **Body:**
  > D-TOP MOLD supports product engineers and sourcing teams with plastic injection molds, injection molding, CNC machining, high-precision mold parts, and rapid prototypes. Share a 2D or 3D drawing, or tell us about your sample, to begin a project review.
- **Image:** Approved wide-format mold-machining or open-mold photograph; no customer-identifying parts or legacy wordmark.
- **Primary CTA:** `Request a Quote` → `/request-a-quote/`
- **Secondary CTA:** `Explore Injection Molds` → `/capabilities/injection-mold-making/`
- **Check:** H1 appears once; primary CTA appears before the image on mobile; subject remains visible at common crops; both buttons work.

## 4.3 Core Services

- **Heading:** `Capabilities for Tooling and Part Development`
- **Body:**
  > Select the support that fits your project stage.
- **Cards:** Use the five Phase 1 categories and their exact short descriptions, images, `Learn More` CTAs, and URLs.
- **Check:** Five cards appear in Phase 1 order, stack cleanly on mobile, and have unique descriptive image alternative text.

## 4.4 Injection Mold Capabilities

- **Heading:** `Mold Support from Review to Approval`
- **Body:**
  > The documented workflow covers product review and DFM discussion, 2D and 3D mold design, process planning, mold manufacture, trials, inspection, tuning, customer sample approval, packing, and shipment-document preparation. Mold construction, timing, and trial plans are reviewed against the part, material, quantity, and quality requirements of each project.
- **Image:** Approved mold-design screen, machining scene, and mold-trial image as a three-step sequence.
- **CTA:** `View Injection Mold Making` → `/capabilities/injection-mold-making/`
- **Check:** Confirm the module follows Core Services and contains no fixed timing or trial promise.

## 4.5 Injection Molding

- **Heading:** `Trial and Production Support`
- **Body:**
  > D-TOP MOLD provides in-house mold trials and injection molding for mold testing, low-quantity requirements, and production orders. Application examples in the approved source include medical and industrial parts, automotive and seating applications, closures and caps, overmolding, power tools, communication devices, household products, HVAC applications, and parts made with high-performance plastics. Project feasibility and quantities are confirmed during review.
- **Image:** Approved injection machine and non-branded sample parts; do not show an unconfirmed tonnage range.
- **CTA:** `Explore Injection Molding` → `/capabilities/injection-molding/`
- **Check:** Confirm no capacity, quantity, press-range, or compliance claim was added.

## 4.6 Prototyping

- **Heading:** `Rapid Prototyping for Part Evaluation`
- **Body:**
  > D-TOP MOLD supports rapid prototypes using CNC machining and catalog-listed SLA and SLS 3D printing. The appropriate route depends on geometry, material needs, quantity, evaluation purpose, and finishing requirements.
- **Image:** Approved CNC and 3D-printed prototype examples with neutral captions.
- **CTA:** `Explore Rapid Prototyping` → `/capabilities/rapid-prototyping/`
- **Check:** Confirm CNC, SLA, and SLS labels match the approved images and no unsupported specifications appear.

## 4.7 Industries

- **Heading:** `Application Experience Across Product Categories`
- **Body:**
  > Capability examples cover medical and industrial parts; automotive and seating applications; IMD and IML; unscrewing closures and caps; overmolding; power tools; communication devices; household products; HVAC applications; and high-performance-material parts. These examples describe manufacturing experience only and do not imply a customer relationship, endorsement, certification, or industry-specific regulatory compliance.
- **Image:** Approved anonymized application grid with generic captions such as `closure mold example` and `industrial part example`.
- **CTA:** `Discuss Your Application` → `/request-a-quote/`
- **Check:** The disclaimer remains visible and captions do not name customers.

## 4.8 Project Process

- **Heading:** `A Documented Path from RFQ to After-Sales`
- **Body/stages:**
  1. `RFQ` — `Review a 2D or 3D drawing or sample details and prepare an offer.`
  2. `Kickoff` — `Confirm the order and project inputs.`
  3. `Product Review` — `Evaluate manufacturability and discuss DFM and analysis needs.`
  4. `Mold Design` — `Prepare the 2D and 3D mold design and process plan.`
  5. `Manufacture` — `Machine and assemble the mold with project progress reporting.`
  6. `Trial and Inspection` — `Record trial parameters and check the mold and samples.`
  7. `Tuning and Approval` — `Review trial findings, tune where required, and submit samples for approval.`
  8. `Shipping and Support` — `Prepare packing and shipment documents, followed by after-sales support and maintenance.`
- **Note:**
  > Timing depends on part and project scope and is confirmed in the quotation and project plan.
- **Image:** Responsive icons/diagram without timing claims.
- **CTA:** `Start with Your Drawing` → `/request-a-quote/`
- **Check:** Desktop order is 1–8; mobile is a vertical sequence; no catalog timing is shown as a promise.

## 4.9 Quality Control

- **Heading:** `Checks Throughout Mold and Part Development`
- **Body:**
  > Inspection activities described in the approved source cover mold steel, electrodes, mold inserts, molds, and sample dimensions. Available measurement categories include CMM, 2D measurement and projection, hardness detection, height measurement, industrial microscopy, surface roughness testing, and roundness measurement. The inspection plan and reporting requirements are defined for the project.
- **Image:** Approved CMM, electrode measurement, insert inspection, or sample measurement image.
- **CTA:** `See Quality & Inspection` → `/capabilities/quality-inspection/`
- **Check:** Confirm no certification, equipment quantity, model, range, or accuracy appears.

## 4.10 Why Work With D-TOP MOLD

- **Heading:** `Connected Project Support`
- **Body/items:**
  - `Multiple capabilities` — `Machining, mold parts, prototypes, injection molds, trials, molding, and inspection support.`
  - `Project visibility` — `Process planning, progress reporting, trial records, inspection outputs, and shipment documents are included in the documented workflow.`
  - `Engineering discussion` — `DFM and mold-design support help teams review the part before mold manufacture.`
  - `Application breadth` — `Experience spans the application and material categories documented in the company catalog.`
- **Image:** Approved team-at-work or project-review photograph; no headcount, plant-size, or founding-year graphic.
- **CTA:** `About D-TOP MOLD` → `/about/`
- **Check:** Confirm no unapproved superlative, statistic, certification, location, or market claim appears.

## 4.11 Featured Projects

- **Action:** Use the existing default module but set `Enabled/Visible` to Off. Do not create public case-study cards.
- **Internal heading:** `Featured Projects`
- **Placeholder fields:** Approved cases, URLs, images, results, and permissions are **[TO BE CONFIRMED]**.
- **CTA/URL:** **[TO BE CONFIRMED]**; leave blank while hidden.
- **Check:** Open the public/staging page while logged out and confirm this module is absent, not merely empty.

## 4.12 Technical Articles

- **Action:** Keep the existing module hidden until all Phase 3 articles are reviewed and published. When approved, use a dynamic `Latest Articles` source filtered to `Technical Articles` **[TO BE CONFIRMED]**.
- **Heading:** `Practical Mold and Manufacturing Topics`
- **Body:**
  > Explore practical topics for preparing project inputs, understanding mold trials, and defining inspection requirements.
- **Cards:** The three Phase 3 articles in their numbered order.
- **Image:** Use each article's approved featured image.
- **CTA:** `Read Technical Articles`
- **CTA URL:** `/articles/` **[TO BE CONFIRMED]**
- **Check:** While unapproved, confirm the module is absent publicly. After approval, confirm all three cards, dates if enabled, images, and URLs are correct; do not show a broken archive link.

## 4.13 RFQ CTA

- **Heading:** `Share Your Project for Review`
- **Body:**
  > Send a 2D or 3D drawing, describe your sample, and include the application, material, quantity, target timing, and inspection requirements available to you. D-TOP MOLD will use these inputs to review the requested scope.
- **Internal warning:** File-upload formats, limits, and security terms are **[TO BE CONFIRMED]**. Do not enable upload or mention it as available until approved.
- **Image:** Approved engineering-review image without sensitive drawing content.
- **Primary CTA:** `Request a Quote` → `/request-a-quote/`
- **Secondary CTA:** `Contact Us` → `/contact/`
- **Check:** Both links work; no upload promise is visible; CTA does not cover content on mobile.

## 4.14 Footer

- **Action:** Configure in Phase 8. In the Home module list, confirm the shared Footer is placed last and is not duplicated.
- **Check:** Confirm only one footer appears and it follows RFQ CTA.

## 4.15 Home-page order check

Confirm the exact visible/hidden sequence in the module manager:

1. Header
2. Hero Banner
3. Core Services
4. Injection Mold Capabilities
5. Injection Molding
6. Prototyping
7. Industries
8. Project Process
9. Quality Control
10. Why Work With D-TOP MOLD
11. Featured Projects — hidden pending approval
12. Technical Articles — hidden pending review/publication
13. RFQ CTA
14. Footer

Save Draft, preview desktop and mobile, and do not publish until Phase 9 passes.

---

# Phase 5 — About Us

- **Left menu:** `Page Management > About D-TOP MOLD` **[TO BE CONFIRMED]**.
- **Action:** Modify the default About page. Create a page only if no default About page exists.
- **Fields:** `Page Name`: `About D-TOP MOLD`; `Slug`: `/about/`; `SEO Title`: `About D-TOP MOLD | Mold & Machining Capabilities`; `Meta Description`: `Learn how D-TOP MOLD supports CNC machining, precision mold parts, rapid prototypes, injection molds, molded parts, and project inspection.`; `H1`: `About D-TOP MOLD`.

## 5.1 Company Introduction

- **Heading:** `Manufacturing Support for Mold and Part Projects`
- **Body:**
  > D-TOP MOLD CO.,LTD . provides CNC machining, high-precision mold parts, rapid prototypes, plastic injection molds, and molded parts. Its documented workflow connects project review, mold design and manufacture, trials, inspection, shipment preparation, and after-sales support.
- **Image:** Approved workshop overview without legacy wordmark.
- **CTA:** `Explore Our Capabilities` → `/capabilities/injection-mold-making/`

## 5.2 Core Capabilities

- **Heading:** `Support Across Project Stages`
- **Body:**
  > D-TOP MOLD works across CNC-milled and CNC-turned parts; inserts, cavities and cores, lifters, sliders, and pins; CNC, SLA, and SLS prototype examples; injection mold design and manufacture; mold trials; injection molding; and dimensional inspection. The requested scope is reviewed against each project's supplied files and requirements.
- **Image:** Approved machining, mold-parts, prototype, trial, and inspection collage.
- **CTA:** `View Injection Molding` → `/capabilities/injection-molding/`

## 5.3 Project Approach

- **Heading:** `From Input Review to Support`
- **Body:**
  > A project can begin with 2D or 3D drawings or sample details. The documented stages then cover quotation, kickoff, product review and DFM discussion, mold design, manufacture, trial, inspection, tuning, customer approval, shipping preparation, and after-sales support. Timing is established by project scope rather than presented as a universal promise.
- **Image:** Process diagram using approved brand text only, not a recreated logo.
- **CTA:** `Request a Quote` → `/request-a-quote/`

## 5.4 Modules that must remain hidden

- `Company Facts`: founding year, ownership, plant area, workshop structure, employee count, markets, machines, and capacity are **[TO BE CONFIRMED]**.
- `Workshops and Processes`: current plant count/layout and equipment details are **[TO BE CONFIRMED]**.
- `Gallery`: original images, rights, and captions are **[TO BE CONFIRMED]**.
- Leave CTA, link, and image fields blank for hidden modules.

## 5.5 Check after save

Preview `/about/`; confirm modules 1–3 appear in order, hidden modules do not appear publicly, the formal company name retains its exact punctuation/spacing, CTAs work, and no statistic or legacy wordmark is visible.

---

# Phase 6 — Contact Us

- **Left menu:** `Page Management > Contact Us` **[TO BE CONFIRMED]**.
- **Action:** Modify the default Contact page. Create only if absent.
- **Fields:** `Page Name`: `Contact Us`; `Slug`: `/contact/`; `SEO Title`: `Contact D-TOP MOLD | Discuss a Mold or Part Project`; `Meta Description`: `Contact D-TOP MOLD to discuss an injection mold, injection molding, CNC machining, precision mold part, prototype, or inspection requirement.`; `H1`: `Contact D-TOP MOLD`.

## 6.1 Contact Hero

- **Heading:** `Tell Us What You Need to Make`
- **Body:**
  > Contact D-TOP MOLD about a plastic injection mold, molded part, CNC-machined part, precision mold component, rapid prototype, mold trial, or inspection requirement. For quotation-ready projects, use the RFQ page to provide the available technical inputs.
- **Image:** Approved engineering-discussion or non-confidential part-review image.
- **CTA:** `Request a Quote` → `/request-a-quote/`

## 6.2 Inquiry Guidance

- **Heading:** `Include Useful Project Context`
- **Body:**
  > Include the service required, application, available 2D or 3D files or sample information, material, quantity, critical requirements, inspection needs, and target timing. Do not send files through an unapproved upload channel; secure transfer rules are [TO BE CONFIRMED].
- **Publishing treatment:** Do not paste the last marker into production. Until secure-transfer rules are approved, publish only the first sentence and do not add an upload link.
- **Image:** Simple rights-approved inquiry-checklist illustration.
- **CTA:** `Prepare an RFQ` → `/request-a-quote/`

## 6.3 RFQ Callout

- **Heading:** `Need a Project Review?`
- **Body:**
  > The RFQ page provides a structured checklist for mold, molding, machining, prototype, and inspection inquiries.
- **Image:** Approved non-confidential drawing and molded-part detail.
- **CTA:** `Go to Request a Quote` → `/request-a-quote/`

## 6.4 Keep hidden

- `Contact Details`: telephone, mobile, email, street address, contact person/title, business hours/time zone are **[TO BE CONFIRMED]** for current publication. Do not publish `tel:`, `mailto:`, address, or map until the contact owner approves them.
- `Contact Form`: recipient, required fields, consent, privacy, retention, spam control, confirmation, and errors are **[TO BE CONFIRMED]**. Keep disabled.

## 6.5 Check after save

Preview `/contact/`; confirm only the hero, safe portion of inquiry guidance, and RFQ callout are visible. Confirm there is no empty map, dead contact icon, unapproved direct-contact data, active contact form, or `[TO BE CONFIRMED]` marker.

---

# Phase 7 — Request a Quote Form

## 7.1 RFQ page shell

- **Left menu:** `Page Management > Request a Quote` **[TO BE CONFIRMED]**.
- **Action:** Modify the default RFQ/quotation page. Create only if absent.
- **Fields:** `Page Name`: `Request a Quote`; `Slug`: `/request-a-quote/`; `SEO Title`: `Request a Mold or Machining Quote | D-TOP MOLD`; `Meta Description`: `Send D-TOP MOLD your mold, molding, CNC machining, precision mold part, prototype, or inspection requirements for project review.`; `H1`: `Request a Mold or Machining Quote`.

### Hero

- **Heading:** `Start with the Information You Have`
- **Body:**
  > Share a 2D or 3D drawing or describe your sample and project requirements. D-TOP MOLD reviews inquiries for injection molds, injection molding, CNC machining, precision mold parts, rapid prototypes, mold trials, and inspection support.
- **Image:** Approved drawing-review image without proprietary information.
- **CTA:** `Complete the RFQ Form` → `#rfq-form`
- **Temporary rule:** Hide this CTA until an approved, functioning form exists.

### Before You Submit

- **Heading:** `Helpful Project Inputs`
- **Body:**
  > Include as much of the following as is available:
  >
  > - Service required and part application.
  > - 2D and 3D file revision or sample description.
  > - Material and grade, if known.
  > - Prototype, mold, or molded-part quantity.
  > - Critical dimensions, tolerances, appearance, and inspection requirements.
  > - Mold information if tooling already exists.
  > - Target timing and packaging or shipment needs.
  >
  > Missing information can be discussed during review; no response-time or feasibility promise should be shown until the project is assessed.
- **Image:** Generic technical checklist without confidential information.
- **CTA:** `Ask a Question First` → `/contact/`

### What Happens Next

- **Heading:** `Review Path`
- **Body:**
  > After a working submission process is approved, the inquiry is routed for review, available inputs are checked, questions are clarified, and an offer is prepared for a defined scope. If the project proceeds, the documented workflow continues through kickoff and the relevant design, manufacturing, trial, inspection, approval, shipping, and support stages. Response and lead times are [TO BE CONFIRMED] and must not be presented as guarantees.
- **Publishing treatment:** Until the workflow is approved, either keep this module hidden or publish only the second sentence without the marker.
- **Image:** Four-stage inquiry-review diagram without numerical timing.
- **CTA:** `View Injection Mold Making` → `/capabilities/injection-mold-making/`

## 7.2 Form configuration — preparation only, do not enable

- **Left menu:** `Forms > RFQ Form` **[TO BE CONFIRMED]**.
- **Action:** Modify an existing default quotation/contact form first. Create a new form only if no suitable default exists.
- **Anchor/HTML ID:** `rfq-form` **[TO BE CONFIRMED]**.
- **Form title:** `Request a Quote`
- **Proposed fields and exact public labels:**

| Order | Field label | Field type | Required | Placeholder/help text | Status |
|---:|---|---|---|---|---|
| 1 | `Name` | Text | **[TO BE CONFIRMED]** | Leave blank until approved | Disabled/Draft |
| 2 | `Company` | Text | **[TO BE CONFIRMED]** | Leave blank until approved | Disabled/Draft |
| 3 | `Business Email` | Email | **[TO BE CONFIRMED]** | Leave blank until approved | Disabled/Draft |
| 4 | `Telephone` | Telephone | **[TO BE CONFIRMED]** | Leave blank until approved | Disabled/Draft |
| 5 | `Service or Application` | Select/Text | **[TO BE CONFIRMED]** | Options are **[TO BE CONFIRMED]** | Disabled/Draft |
| 6 | `Material` | Text | **[TO BE CONFIRMED]** | Leave blank until approved | Disabled/Draft |
| 7 | `Quantity` | Text/Number | **[TO BE CONFIRMED]** | Leave blank until approved | Disabled/Draft |
| 8 | `Target Timing` | Text/Date | **[TO BE CONFIRMED]** | Leave blank until approved | Disabled/Draft |
| 9 | `Project Message` | Textarea | **[TO BE CONFIRMED]** | Leave blank until approved | Disabled/Draft |
| 10 | `Drawing Upload` | File | **[TO BE CONFIRMED]** | Formats/size/security are **[TO BE CONFIRMED]** | **Disabled** |
| 11 | Consent checkbox | Checkbox | **[TO BE CONFIRMED]** | Consent text/privacy link are **[TO BE CONFIRMED]** | **Disabled** |

- **Submit CTA:** `Submit RFQ`; submission action/URL is **[TO BE CONFIRMED]**.
- **Recipient/routing:** **[TO BE CONFIRMED]**.
- **Success message and Thank You URL:** **[TO BE CONFIRMED]**; proposed URL `/request-a-quote/thank-you/` must not be published until approved.
- **Privacy policy, retention, access, deletion, encryption, NDA process, spam protection, confirmation email, error handling, and failure notification:** **[TO BE CONFIRMED]**.
- **Image:** None; prioritize accessible form layout.

## 7.3 Approval gate and checks

Do not enable or publish the form until the owner has approved all unresolved items and a responsible tester has verified:

1. Recipient routing and reply handling.
2. Required-field and email/telephone validation.
3. Accessible labels, keyboard use, focus order, error summary, and data preservation after an error.
4. Consent wording, privacy link, data retention/deletion, and jurisdiction.
5. Spam protection without requesting credentials from the content editor.
6. If enabled, file type, size, malware handling, access control, storage, retention, deletion, and error states.
7. One successful test submission, one validation failure, one rejected file, and one server/routing failure.
8. Confirmation page/email contains no response-time guarantee.

Until all checks pass, keep the form, file upload, `Complete the RFQ Form` CTA, alternative contacts, and confidentiality/security module disabled. If there is no tested inquiry channel, do not publish the RFQ page as a working submission page.

---

# Phase 8 — Navigation and Footer

## 8.1 Navigation

- **Left menu:** `Global Content > Header` or `Navigation Management` **[TO BE CONFIRMED]**.
- **Action:** Modify the default primary navigation. Do not create a second header/menu.
- **Menu fields:** `Label`, `URL`, `Parent`, `Sort Order`, `Open in New Window`, `Visible` **[TO BE CONFIRMED]**.
- **Enter in order:**
  1. `Home` → `/`
  2. `Capabilities` → `/capabilities/`
     - `Injection Mold Making` → `/capabilities/injection-mold-making/`
     - `Injection Molding` → `/capabilities/injection-molding/`
     - `Rapid Prototyping` → `/capabilities/rapid-prototyping/`
     - `Quality & Inspection` → `/capabilities/quality-inspection/`
     - `CNC Machining` → `/capabilities/cnc-machining/` **[publish only when page exists]**
     - `Precision Mold Parts` → `/capabilities/precision-mold-parts/` **[publish only when page exists]**
  3. `Applications` → `/applications/` **[publish only when archive exists]**
  4. `Project Process` → `/process/` **[publish only when page exists]**
  5. `About` → `/about/`
  6. `Contact` → `/contact/`
- **Header CTA:** `Request a Quote` → `/request-a-quote/` **[show only when a working inquiry route is approved]**.
- **Image:** Approved transparent logo SVG/PNG **[TO BE CONFIRMED]**; otherwise use accessible brand text if supported.
- **Check:** Click every visible item on desktop/mobile; verify dropdown keyboard use, correct order, same-tab behavior for internal links, and no link to a draft/404 page.

## 8.2 Footer

- **Left menu:** `Global Content > Footer` **[TO BE CONFIRMED]**.
- **Action:** Modify the default footer. Do not create a duplicate.
- **Company text:**
  > D-TOP MOLD CO.,LTD . — CNC machining, precision mold parts, rapid prototypes, plastic injection molds, molded parts, and inspection support.
- **Footer links:** `About` → `/about/`; `Injection Molds` → `/capabilities/injection-mold-making/`; `Injection Molding` → `/capabilities/injection-molding/`; `Quality Control` → `/capabilities/quality-inspection/`; `Contact` → `/contact/`; `Request a Quote` → `/request-a-quote/` only when the related pages are published and functional.
- **Logo image:** Approved transparent SVG/PNG **[TO BE CONFIRMED]**; do not use catalog wordmark.
- **CTA:** `Request a Quote` → `/request-a-quote/` only after form/contact route approval.
- **Keep hidden:** telephone, mobile, email, address, business hours, privacy link, legal link, social profiles, certifications, location, and map until each is approved and its destination exists.
- **Check:** Footer appears once on every published page; formal name is exact; visible links resolve; no empty heading/icon remains; mobile accordions are keyboard accessible; no unresolved marker is visible.

---

# Phase 9 — Front-End Checks

Perform these checks on the staging URL while logged out and again in private/incognito mode. Record the page, device/viewport, result, and screenshot in the launch checklist.

## 9.1 Content and claim audit

- [ ] Brand is always `D-TOP MOLD`; formal name is exactly `D-TOP MOLD CO.,LTD .` where used.
- [ ] New English uses American spelling for `mold`; only an approved literal email domain may retain its registered spelling.
- [ ] No `[TO BE CONFIRMED]` marker is visible.
- [ ] No unapproved founding year, ownership, employee count, plant area/count, markets, machine quantities, press range, capacity, accuracy/tolerance, lead time, address, contact, certification, customer, testimonial, or performance result is visible.
- [ ] Catalog products are described only as anonymized capability examples; no customer relationship, endorsement, certification, or regulatory compliance is implied.
- [ ] Featured Projects is hidden until approved case studies and permissions exist.
- [ ] Technical Articles is hidden until the three articles are reviewed and published.

## 9.2 Page and module audit

- [ ] `/` has one H1 and the required module order; hidden modules are actually absent.
- [ ] `/about/`, `/contact/`, and `/request-a-quote/` use the specified title, H1, metadata, and safe modules only.
- [ ] Every visible category, product/project, article, and page has one unique canonical slug.
- [ ] Every visible CTA reaches a published page, valid anchor, or approved working action.
- [ ] No empty section, broken breadcrumb, default sample copy, placeholder image, or duplicate header/footer remains.

## 9.3 Image, responsive, and accessibility audit

- [ ] Every image has documented publication rights, a descriptive process/object-based filename, and accurate alternative text.
- [ ] No legacy wordmark, customer logo, confidential drawing, or identifying part appears.
- [ ] Desktop, tablet, and mobile crops keep the relevant mold, part, prototype, or inspection subject visible.
- [ ] Heading levels are logical; links and buttons are keyboard accessible; focus is visible.
- [ ] Controls have at least a 44 × 44 px touch target; text and the formal name wrap without alteration.
- [ ] Forms use persistent labels, one field per mobile row, accessible errors, and do not cover consent/upload controls.

## 9.4 SEO and technical audit

- [ ] Page source contains the specified unique SEO Title and Meta Description.
- [ ] Canonical URL, index status, XML sitemap entry, and robots behavior are correct **[TO BE CONFIRMED with the site owner]**.
- [ ] Open Graph/social image, analytics, consent, schema, Search Console, domain, canonical host, and languages remain **[TO BE CONFIRMED]** unless separately approved.
- [ ] Organization schema does not contain an unapproved address, logo, social profile, certification, or location.
- [ ] Test internal links, 404 behavior, HTTPS, browser compatibility, and basic page performance.

## 9.5 Form launch gate

- [ ] RFQ recipient, validation, privacy, consent, retention, spam protection, upload/data handling, success/failure behavior, confirmation, and Thank You page are approved.
- [ ] Successful and failed test submissions have been observed by the responsible owner.
- [ ] No credentials, Cookies, verification codes, or CAPTCHA solutions were requested from or recorded in this guide.
- [ ] If any form gate is incomplete, the form and its direct CTA remain disabled and the page is not represented as a working inquiry channel.

## 9.6 Final publishing sequence

1. Publish verified product categories whose destination pages exist.
2. Publish representative capability examples only after image/caption permissions are approved; otherwise leave hidden.
3. Publish the three articles only after technical review; then enable Technical Articles on Home.
4. Publish Home safe modules, keeping Featured Projects hidden.
5. Publish About safe modules.
6. Publish Contact safe modules; add direct contacts only after reconfirmation.
7. Publish the RFQ page/form only after every form launch gate passes.
8. Enable only navigation/footer links that lead to published working pages.
9. Repeat all logged-out front-end checks and obtain the content owner's final approval.

---

# Editor Handover Record

Complete this table outside public page content. Do not enter passwords, Cookies, codes, or confidential project data.

| Item | Draft saved by/date | Reviewed by/date | Image rights confirmed | Front-end checked | Published/Hidden |
|---|---|---|---|---|---|
| Product categories |  |  |  |  |  |
| Capability examples |  |  |  |  |  |
| Foundation articles |  |  |  |  |  |
| Home |  |  |  |  |  |
| About |  |  |  |  |  |
| Contact |  |  |  |  |  |
| RFQ form |  |  |  |  |  |
| Navigation/footer |  |  |  |  |  |
| Final front-end audit |  |  |  |  |  |
