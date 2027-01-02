# Brown Bag

<picture><source media="(min-width: 1200px)" srcset="assets/showcase-question.png" width="344"><img align="right" src="assets/showcase-clear.png" alt="Brown Bag asking how often you take methotrexate. One place says 4 tablets once a week, the other says 4 tablets once a day. Once a week is chosen."></picture><img src="assets/BrownBagLogoReadme.png" alt="Brown Bag logo" width="200">

### Every pill bottle, without the bag.

Your doctor, hospital and pharmacy each keep their own list of your medicines, and they often don't match. Brown Bag puts them in one list on your phone, asks you about anything that doesn't line up, and shares it by QR code.

[<img src="assets/showcase-button-try.png" width="320" alt="Try Brown Bag (test patients only)">](https://brownbag-demo.northcentralus.cloudapp.azure.com/#/cast/82e03ee57abd8bd88cfe7190fa06d6eb)<br>
*Runs on a virtual machine with a made-up patient, nothing to install. Open 8 AM to midnight Central. If it's full, try again in 15 minutes.*

[<img src="assets/showcase-button-video.png" width="260" alt="Watch the demo, 8 minutes">](https://www.youtube.com/watch?v=m-BcCwafits)

<picture><source media="(max-width: 1199px)" srcset="assets/showcase-question-below.png" width="316"><img src="assets/showcase-clear.png" alt=""></picture>

**Hiring, or interested in using it?** Message me on [LinkedIn](https://www.linkedin.com/in/tyler-beattie-b09702b9) for a live walkthrough. I'm **[Tyler Beattie](https://www.linkedin.com/in/tyler-beattie-b09702b9)**, a registered nurse with 12+ years of experience and HL7's FHIR App Builder Credential.

**Tested:** <!-- showcase-stats -->_4,475 automated tests · **163,261** medicine lists checked<!-- /showcase-stats --> · 0 errors from HL7's validator · opens in CMS's [Kill the Clipboard reader](https://github.com/CMSgov/kill-the-clipboard-qr-code-reader)_

<img src="assets/readme-tour-1.gif" width="160" vspace="6" alt="Tour, part 1: unlocking with the password, then the connected places in Health records."><br>
**What it does**
- **One list from many.** It reads your prescriptions and allergies from each health system you sign in to, plus pharmacy pickups where a source shares them. The same medicine shows once, so Zoloft and sertraline are one card.
- **You settle what the records disagree on.** Brown Bag asks one plain question at a time, like how much you take or whether you still take it. "I'm not sure" is always an answer. If a list changes later, Brown Bag asks again, and staff can see you weren't sure.
- **It flags what needs a second look.** Duplicate ingredients, overlapping drug classes, blood pressure medicines that usually aren't taken together, and matches to your allergies each get a note to ask a pharmacist or provider before taking them.
- **You share it with a QR code.** Staff scan it and type a 6-digit code you tell them.
- **It works with no signal.** Your saved list still opens, you can add or change a medicine, and a backup QR code holds the list itself. When you're back online and still signed in, Brown Bag checks your connected places for changes by itself. It also looks up any medicine you typed while offline.
- **Built to be accessible.** It works with the phone's largest text and is being built to the WCAG 2.2 AA standard. It's had spot checks with VoiceOver and TalkBack, and a full audit comes before real patients.

*For test patients only right now. Brown Bag isn't a medical device and doesn't give medical advice.*

**On this page:** [Front end](#front-end-what-people-see) · [Back end](#back-end-what-happens-behind-the-screen) · [Standards](#standards) · [About the project](#about-the-project) · [What's next](#whats-next) · [Questions and comments](#questions-and-comments) · [Course requirements](#course-requirements)

## Front end: what people see

**The patient**
- They set a passkey (Face ID or a fingerprint) or a password, then connect a health record. If its name or birth date doesn't match theirs, Brown Bag asks before keeping anything.
- **My medicines** shows allergies first, then the medicines from every source on one list (medication reconciliation). Each card says where it came from, and what the medicine is for when they tap to see it and the record says. They can mark one As needed or Not taking, say why they stopped if they want staff to know, or add their own.
- **What is this medicine?** opens that medicine's page on MedlinePlus, the National Library of Medicine's site for patients. MedlinePlus sees which medicine, but not their name or list.
- Where the records disagree, Brown Bag asks which is right.<br><img src="assets/readme-tour-2.gif" width="160" vspace="6" align="top" alt="Tour, part 2: answering a question where the records disagree."><br>&nbsp;
- **Show my QR code** opens the health link, or the backup code with no signal.<br><img src="assets/readme-tour-3.gif" width="160" vspace="6" align="top" alt="Tour, part 3: making a new health link and its 6-digit code, then swiping it away, crumpled into the bag."><br>&nbsp;
- **Check-in code**, under Share, is a second kind of code, for a clinic's own system. It has no 6 digits, so it warns first, works for 15 minutes, and shows the patient each time it's opened.
- **Delete my data** switches off health links and ends sign-ins, then erases the list.<br><img src="assets/readme-tour-4.gif" width="160" vspace="6" alt="Tour, part 4: More options, Your data, then deleting everything on this phone.">

**The person checking medicines**
- They scan the QR code, type the 6 digits and see the allergies and medicines, each with its source and date. The patient's answers come first, with what each record said, then what's still open.
- **Save patient summary** gives them a standard health record file, an International Patient Summary (IPS).
- **Save the PDF**, from a check-in code, gives them a copy to keep. [See an example](assets/check-in-example.pdf) for Miley, a made-up patient.
- **Print this list** puts it on paper in large type, with the patient's name on every page. [See a printout](assets/printout-example.pdf) for Miley.

[Watch the whole tour](https://burroclurse.github.io/BrownBag-Showcase/media/brownbag-tour.mp4) (1¾ minutes, no sound, with a made-up test patient)

## Back end: what happens behind the screen

Brown Bag runs in the browser, with no public server of its own. The test server that sends out the app also holds a check-in code's locked copy, for up to 15 minutes.

1. **Retrieve.** The patient signs in to each health system with SMART on FHIR and OAuth 2.0. Brown Bag reads prescriptions, reported medicines, allergies and pharmacy claims through FHIR R4 APIs, and never writes anything back.
2. **Reconcile.** Medicines are matched across places by RxNorm code, ingredients and form, with help from RxNav, the National Library of Medicine's lookup, which also turns pharmacy package codes (NDC) into RxNorm. A near match gets a note, never a join. A record with no code joins only after the patient confirms the medicine RxNav found for its name. What each source sent is kept.
3. **Lock.** The list is encrypted on the phone with AES-GCM. A passkey, or a password of 15 or more characters, opens it.
4. **Assemble.** The list becomes an International Patient Summary (IPS), a standard FHIR document meant for other health systems to read. Provenance shows what the patient changed.
5. **Share.** A SMART Health Link carries it. The phone locks the files with a new key before they go to a host, which can't read them. The QR code holds the link and the key, and the host asks for the 6-digit code. The link ends at 11:59 PM the next day, or when the patient switches it off.

## Standards

| <small>Standard</small> | <small>Used for</small> |
| --- | --- |
| <small>**Health data**</small> | <small>&nbsp;</small> |
| <small>[HL7 FHIR](https://hl7.org/fhir/R4/) R4 (4.0.1)</small> | <small>Reading records, the QR code and the patient summary</small> |
| <small>[US Core](https://hl7.org/fhir/us/core/STU9/) 9.0.0, [CARIN Blue Button](https://hl7.org/fhir/us/carin-bb/STU2.2/) 2.2.0</small> | <small>The records and pharmacy claims it reads</small> |
| <small>[International Patient Summary](https://hl7.org/fhir/uv/ips/2.0.1/) (IPS) 2.0.1</small> | <small>The patient summary file</small> |
| <small>[SMART Health Cards and Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/STU1/) 1.0.0</small> | <small>The health link, and ideas from Cards for the backup code</small> |
| <small>RxNorm, NDC, SNOMED CT, LOINC, UCUM</small> | <small>Medicine, package, allergy, document and unit codes</small> |
| <small>**Security and access**</small> | <small>&nbsp;</small> |
| <small>[SMART App Launch](https://hl7.org/fhir/smart-app-launch/STU2.2/) 2.2.0, v2 scopes (v1 for older servers)</small> | <small>Signing in to a health system: a standalone patient launch</small> |
| <small>[OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749) with [PKCE](https://www.rfc-editor.org/rfc/rfc7636) S256</small> | <small>Signing in as a public client, with no secret to leak</small> |
| <small>[JWT bearer grant](https://www.rfc-editor.org/rfc/rfc7523) with dynamic client registration</small> | <small>Staying connected to Epic's sandbox</small> |
| <small>[OpenID Connect](https://openid.net/specs/openid-connect-core-1_0.html), [token revocation](https://www.rfc-editor.org/rfc/rfc7009)</small> | <small>Checking who signed in, and ending it on sign out</small> |
| <small>[WebAuthn](https://www.w3.org/TR/webauthn-3/) Level 3 PRF, [Web Crypto](https://www.w3.org/TR/2017/REC-WebCryptoAPI-20170126/) Level 1</small> | <small>The passkey lock and all encryption</small> |
| <small>[AES-GCM](https://csrc.nist.gov/pubs/sp/800/38/d/final) 256-bit, [PBKDF2](https://www.rfc-editor.org/rfc/rfc8018), [HKDF](https://www.rfc-editor.org/rfc/rfc5869), [JWE](https://www.rfc-editor.org/rfc/rfc7516)</small> | <small>The lock on the phone and the locked files</small> |
| <small>[Content Security Policy](https://www.w3.org/TR/CSP3/) Level 3</small> | <small>What each page may contact</small> |
| <small>[WCAG](https://www.w3.org/TR/WCAG22/) 2.2 AA</small> | <small>The accessibility target, with spot checks so far using axe, VoiceOver and TalkBack</small> |

## About the project

Medicine lists that don't match are how mistakes happen at a new visit, a hospital stay or the pharmacy counter. I built Brown Bag for the patient and for whoever checks their medicines.

It also works toward a goal of [CMS's Kill the Clipboard initiative](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard): no more filling in the same form at every visit. Brown Bag does that for medicines and allergies, with a QR code.

The name comes from the "brown bag" review, where you bring every pill bottle to your pharmacist or doctor.

**Who made it.** I'm finishing a master's in Health Information Management (informatics and data analytics). I'm also a clinical expert testing healthcare AI and the developer of [Peregrine](https://apps.apple.com/app/id6773954254), on the App Store.

**The work behind it**
- **Clinical design.** As a nurse, I know what's prescribed isn't always what's taken, so Brown Bag asks. It also knows when not to: if the label says 1 to 2 tablets, taking 2 is fine, but taking 3 gets a question.
- **Ongoing pharmacist review.** Brown Bag's matching is being tested against pharmacists' judgment on 30 high-risk and look-alike medication pairs, answered blind to what the app does. The first review added safety checks for ACE inhibitor and ARB duplication and for medicines a clinic sends without a code. [Pharmacists can add theirs](https://tally.so/r/RWL26d).
- **Interoperability.** Brown Bag connects to Epic's and SMART Health IT's test systems through SMART on FHIR and matches their medicines by RxNorm code, ingredient and form. The list goes out as an International Patient Summary, which CMS's own reader has opened.
- **Testing at scale.** <!-- showcase-detail -->163,261 merged med lists from 1,675 test patients cover 69 ways records can differ, across 34 [MedTax](https://doi.org/10.1016/j.sapharm.2019.04.005) error types<!-- /showcase-detail -->. Each pairs a patient's records with a second clinic's changed copy: a brand name, another strength or schedule, a stopped prescription or a missing code. Every week, the test checks the list, QR codes and patient summary again.
- **Privacy and security.** Encryption on the phone, passkeys, and links that expire.

**Design choices**
- **No central store of patients' lists to breach.** The list stays on the phone. A shared copy is locked before it leaves, and the server holding it never gets the key.
- **Read only,** and only the kinds of records it uses.
- **The key stays in the QR code,** so the host never sees the list, and a photo of the health link's code isn't enough without the 6 digits.
- **The patient decides.** The app can't know which dose is right, and the patient usually can.

**What was hard.** Matching one medicine across health systems was the hardest part. The same medicine has many names and codes, and even coded records produce differences that pharmacists disagree on. Fitting a whole list in one QR code was hard too, so the backup code trims it and says what it trimmed.

**Limits.** The health link uses the course's demo host, api.vaxx.link, and the check-in code works only on the test server, for now. The backup code works with no signal, so nothing limits guesses at its 6 digits. Brown Bag doesn't read a patient's list of health problems, only a reason written on a prescription, and accessibility has only had spot checks. Before real patients could use it, it would need its own hosting, outside security and privacy reviews, identity checks and approval to connect to real health systems.

**Tools and AI.** I built it with an AI coding assistant, Claude Code, and approved every decision. The code is private. I checked the work with automated tests, hand checks, HL7's validator and a standards review. I also built an [interactive SMART on FHIR lab](https://burroclurse.github.io/SMART-on-FHIR-Interactive-Lab/) to practice each step.

## What's next

What I'm planning or considering, none of it built yet:
- **Straight into a chart.** Testing the IPS file with an EHR that can bring it in, so nobody retypes it.
- **My own health link host,** so either code opens anywhere, and the patient sees each time their list is opened.
- **Proving who the patient is,** with an ID.me check, and a CMS Aligned Network to reach real hospitals.
- **More records.** Medicare Part D fills (waiting on Medicare's approval), Oracle Health's sandbox and a clinic's visit summary.
- **The rest of the clipboard form,** like health history and the insurance card.
- **Leaving a medicine out for privacy,** with a note so staff know something was left out.
- **Scanning pill bottles.** Point the camera at a bottle to fill in a medicine, so over-the-counter medicines and ones paid for in cash are easier to add.
- **A list for someone else,** like a caregiver keeping a parent's medicines, on the same phone.
- **Asking to fix a wrong record.** The patient asks the clinic to correct it, and the clinic decides.
- **Reminders** before an appointment, possibly from the patient's own calendar if they allow it, or when a health record disconnects and the list could fall behind.
- **Vitamins and supplements,** read, matched and joined as fully as prescriptions.
- **Apple Health.** Bringing in the hospital records already linked on an iPhone, without signing in to each one again.

**Can you help?**
- **Pharmacists:** [answer a short form](https://tally.so/r/RWL26d) on whether pairs of medicines are the same, to help check how Brown Bag matches them. Every patient in it is made up, and some answers are better than none. Thank you to the pharmacist who answered all 30 pairs on December 30, 2026. Your answers and notes were really helpful.
- **EHR teams:** I'm looking for one that can bring in an IPS file. [Get in touch](#questions-and-comments).

## Questions and comments

Questions, ideas, or a mistake on this page? [Open an issue](https://github.com/BurroClurse/BrownBag-Showcase/issues). Use made-up details only, never real health information. To reach me privately, message me on [LinkedIn](https://www.linkedin.com/in/tyler-beattie-b09702b9).

## Course requirements

**I earned HL7's FHIR App Builder Credential with Brown Bag.** It started as my project for a course on HL7 FHIR and SMART on FHIR, which asks each app to meet six requirements. [My demonstration video](https://www.youtube.com/watch?v=m-BcCwafits) shows each one working, with the code. I recorded it on December 19, 2026, and the app may have changed since. Tap a heading to open it.

<details markdown="1">
<summary><strong>How to launch it</strong></summary>

1. Open the demo link at the top of this page. Brown Bag opens as Miley, a made-up patient, beside its four steps, or under them on a phone.
2. Press **Connect** under **Valley Clinic**, a made-up second clinic, then press **Done** at the top.
3. Press **My medicines**. It asks about where the two clinics disagree. Answer a question, or press **Do this later**.
4. Press **Done** at the top right, then **Show my QR code**.
5. Press **Open the nurse's screen**. The 6 digits are already typed, so press **Open the list**.
6. When you're done, open the tab on the left edge and press **Delete Session**.

There are no settings to enter. Scanning the QR code with your own phone won't work in the demo.

</details>

<details markdown="1">
<summary><strong>Requirement 1: Working app and clear purpose</strong></summary>

Brown Bag gives a patient one medicine list from every health system they sign in to, and gives staff a QR code to read it. The [course starter](https://github.com/samoanGuy7/Smart-App) signed in to one sandbox and showed the patient's details. I added medicines, allergies and pharmacy claims, a second health system (Epic's sandbox), questions where records disagree, a lock on the phone, and sharing.

[Watch it in the video, 0:00](https://www.youtube.com/watch?v=m-BcCwafits&t=0s)

</details>

<details markdown="1">
<summary><strong>Requirement 2: FHIR data retrieval and use</strong></summary>

Brown Bag reads the Patient, MedicationRequest, MedicationStatement, ExplanationOfBenefit (pharmacy claims) and AllergyIntolerance records from two FHIR R4 sandboxes, following every page of results. Epic's sandbox gives no statements or claims. Each record points to its patient, and each prescription to its Medication. Prescriptions and statements become cards, and pharmacy fills go on the card with the same RxNorm code or ingredient.

[Watch it in the video, 3:16](https://www.youtube.com/watch?v=m-BcCwafits&t=196s)

</details>

<details markdown="1">
<summary><strong>Requirement 3: SMART workflow and settings</strong></summary>

It's a standalone patient launch, as a public client with PKCE always required and no client secret. Brown Bag reads the server's SMART configuration to find where to sign in, sends the patient there, and trades the code it gets back for an access token to that one patient's records. It only asks for read access. If the patient unticks a kind of record at Epic's sign-in, the rest still loads and the screen says what's missing. The video shows the settings and the code.

[Watch it in the video, 1:14](https://www.youtube.com/watch?v=m-BcCwafits&t=74s)

</details>

<details markdown="1">
<summary><strong>Requirement 4: Accurate and understandable information</strong></summary>

Each medicine shows once, with every source that lists it and when that source was last updated. Until the patient settles a disagreement, staff see both sides. Missing data never counts as an answer: "No allergies in your records" only shows when every source loaded them, and a system that didn't load is named.

[Watch it in the video, 4:07](https://www.youtube.com/watch?v=m-BcCwafits&t=247s)

</details>

<details markdown="1">
<summary><strong>Requirement 5: Responsible development</strong></summary>

Brown Bag uses only made-up patients. Tokens are kept encrypted on the phone and only go to the server that gave them. Test logins and keys stay out of the repository and this page. The limits are under [About the project](#about-the-project).

[Watch it in the video, 7:44](https://www.youtube.com/watch?v=m-BcCwafits&t=464s)

</details>

<details markdown="1">
<summary><strong>Requirement 6: Kill the Clipboard</strong></summary>

The QR code is a SMART Health Link to an International Patient Summary. CMS asks for a QR code and a SMART Health Link that carry FHIR records. Brown Bag's opens in the course's viewer and in [CMS's open-source reader](https://github.com/CMSgov/kill-the-clipboard-qr-code-reader), which unlocks every file in it. The patient stops writing their medicines from memory, and nobody can open the health link without its QR code and the 6 digits. A second code, the check-in code, follows the [draft format](https://ktc-spec.github.io/) the Kill the Clipboard work group is writing, for test patients. It's a draft, and CMS hasn't reviewed or approved Brown Bag's version. Neither code has been tried with a real EHR yet. [What's next](#whats-next) has the plans.

[Watch it in the video, 5:18](https://www.youtube.com/watch?v=m-BcCwafits&t=318s)

</details>

## Copyright

Copyright © 2026 Tyler Beattie. All rights reserved. This repository holds only this page's words and pictures. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
