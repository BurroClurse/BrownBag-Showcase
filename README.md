# Brown Bag

<img src="assets/BrownBagLogoReadme.png" alt="Brown Bag logo" width="320">

### Every pill bottle, without the bag.

*By Tyler Beattie*

**[Try Brown Bag (test patients only)](https://brownbag-demo.northcentralus.cloudapp.azure.com/#/cast/82e03ee57abd8bd88cfe7190fa06d6eb)**\
*This is a showcase page. Brown Bag's code is private, and only a few short snippets of it are shown here. The demo link above streams from a server with a made-up patient, at any hour for now, 15 minutes a visit.*

Your doctor, the ER, your hospital and your pharmacy each keep their own list of your medicines, and they rarely match. **Bringing them together is where the magic happens.** Brown Bag matches the same medicine across sources, asks you when something doesn’t line up, and puts one clear list on your phone. A healthcare worker scans a QR code to see it. The name comes from the “brown bag” review, where you bring every pill bottle, vitamin and over-the-counter medicine you take to go through with a pharmacist or doctor.

<img src="assets/readme-tour-1.gif" width="160" alt="Tour, part 1: unlocking with the password, then the connected places in Health records.">

[Watch my demonstration video, 8 minutes](https://www.youtube.com/watch?v=m-BcCwafits) · [Watch a silent tour of the app, 1¾ minutes](https://burroclurse.github.io/BrownBag-Showcase/media/brownbag-tour.mp4) · [QR code for this page](assets/showcase-qr.png)

_**Reviewing it for the FHIR App Builder Credential?** Start at [Course requirements and Kill the Clipboard](#course-requirements). It has what I changed from the starter, the SMART permissions/settings and each requirement._

**What it does**
- **One list from many.** It reads your prescriptions and allergies from each health system you sign in to, plus pharmacy pickups where a source shares them. It matches the same medicine across them by its RxNorm code and ingredients, so Zoloft and sertraline are one card. You can add anything else yourself. Nothing is overwritten, and a near match gets a note, never a join.
- **You settle what the records disagree on.** Brown Bag asks one plain question at a time: how much, how often, how you take it, or do you still take it. "I'm not sure" is always an answer, and anything left open is marked for the person checking.
- **It points out what to ask about.** Two medicines with the same ingredient (Tylenol and Tylenol with Codeine), or two of the same kind (two statins), each get a note to ask your pharmacist.
- **Share it with a QR code.** Staff scan it and type a 6-digit code you tell them. With no signal, a backup code carries the list itself.

**Is it safe?** The list is encrypted on your phone and opens with a passkey (Face ID or a fingerprint) or a password of 15 or more characters. Records only come from a health system you sign in to yourself, and if their name or birth date doesn't match yours, Brown Bag asks first. Brown Bag has no server of its own. The demo link at the top runs on a rented server, but that's only for testing and this showcase, and it'll be taken down. The health link's host only gets a locked copy it can't read.

**Where it stands**

It works only with made-up test patients, on Epic's and SMART Health IT's test systems.

**Tested so far:** <!-- showcase-stats -->_3,527 automated tests · 131,180 merged lists from 1,672 made-up patients · 38 ways records can disagree, across 32 [MedTax](https://doi.org/10.1016/j.sapharm.2019.04.005) error types<!-- /showcase-stats --> · 0 errors from HL7's FHIR validator_

Each merged list pairs a patient's records with a second clinic's changed copy: a brand name for the generic, another strength or schedule, a stopped prescription, a missing medicine or code, or another name. The test also checks that the QR codes and the patient summary say what the screen says. These tests can change as Brown Bag does, and the numbers update by themselves.

*This is a showcase page. To try Brown Bag, use the demo link at the top. The app and its code are private; the Back end shows a few short snippets. Brown Bag is not a medical device and doesn't give medical advice. Go over the list with a doctor or pharmacist.*

**On this page:** [Front end](#front-end-what-people-see) · [Back end](#back-end-what-happens-behind-the-screen) · [Standards](#standards) · [About the project](#about-the-project) · [Course requirements](#course-requirements) · [Questions and comments](#questions-and-comments)\
**Requirements:** [1](#requirement-1-working-app-and-clear-purpose) · [2](#requirement-2-fhir-data-retrieval-and-use) · [3](#requirement-3-smart-workflow-and-settings) · [4](#requirement-4-accurate-and-understandable-information) · [5](#requirement-5-responsible-development) · [6](#requirement-6-kill-the-clipboard)

## Front end: what people see

**The patient**
- They set a lock, a passkey or a password, then connect a health record with one tap. Places that can't connect yet are folded under one line. With nothing to connect yet, they can start the list by hand with their name and birth date, and records connected later join it.
- If records arrive with a different name or birth date, Brown Bag shows both and asks whether they're the patient's. Nothing from them is kept until the patient answers.
- **My medicines** shows allergies first, then the medicines from every source, merged (medication reconciliation). The same medicine shows once when its RxNorm code (the national code for each medicine), ingredients and form match; possible duplicates stay separate and are marked. Each card shows where it came from, its brand name, its pharmacy pickups and when it was last prescribed.
- **Health records** lists each source with when it last updated. Each one updates without signing in again while the patient's permission lasts, Epic's sandbox included. If the patient unticks a kind of record at Epic's sign-in, the screens where it would show say it wasn't shared, with **Sign in again**.
- They can mark a medicine As needed or Not taking, or add their own, which Brown Bag checks against RxNorm. If a record says another dose than theirs, or that it stopped, Brown Bag asks which is right. The saved list opens with no signal.<br><br><img src="assets/readme-tour-2.gif" width="160" align="top" alt="Tour, part 2: answering a question where the records disagree."><br>&nbsp;
- Two medicines that share an ingredient, or are the same kind, each say so, with a note to ask a pharmacist or provider. It's a note, never advice.
- **Show my QR code** opens the health link with a 6-digit code to say out loud, or the backup code with no signal. If the list changed since the link was made, it says so.<br><br><img src="assets/readme-tour-3.gif" width="160" align="top" alt="Tour, part 3: making a new health link and its 6-digit code."><br>&nbsp;
- **Delete my data** erases one person's list, or everything on the phone, after the password or passkey. It switches off health links and ends sign-ins first, then says what stays elsewhere.<br><br><img src="assets/readme-tour-4.gif" width="160" alt="Tour, part 4: More options, Your data, then deleting everything on this phone.">

**The person checking medicines**
- They scan the QR code and type the 6 digits. They see the name, birth date and allergies, then the medicines, each with its source and when that source last updated. Medicines in the same class are marked. The patient's answers come first, with what each other record says, then what's still open. They're told what the patient didn't share, and when someone with proxy access signed in instead.
- **Save patient summary** saves an International Patient Summary (IPS), a standard health record file, as FHIR JSON: patient-summary-YYYY-MM-DD.json ([see inside](#the-fhir-file)).

[Watch the whole tour](https://burroclurse.github.io/BrownBag-Showcase/media/brownbag-tour.mp4) (1¾ minutes, no sound, with a made-up test patient)

## Back end: what happens behind the screen

Everything runs in the browser, talking only to the health system, RxNav (NLM's medicine lookup) and a public demo host for health links. It follows the five SMART Health Link steps:

1. **Retrieve:** SMART on FHIR sign-in, then FHIR reads ([Signing in to a health system](#signing-in-to-a-health-system), [Reads](#reads)).
2. **Assemble:** an International Patient Summary ([The FHIR file](#the-fhir-file)).
3. **Encrypt:** locked on the phone with a new key ([Storage](#storage), [The QR code](#the-qr-code)).
4. **Upload:** only the locked files go to a host that can't read them ([The QR code](#the-qr-code)).
5. **Share:** the QR code holds the link and key; staff add the 6-digit code ([The QR code](#the-qr-code)).

Each week the matching test from the top of the page runs thousands of made-up patients through these same steps.

### Signing in to Brown Bag

Brown Bag has no accounts and no server, so signing in just unlocks the list saved on the phone. The patient picks a passkey (Face ID or a fingerprint) or a password of 15 or more characters. The password makes a key with PBKDF2, and that key wraps the list's own random key. A passkey lock makes the list's key straight from the passkey, with WebAuthn PRF and HKDF. Brown Bag locks again after 5 minutes without a tap, or 5 minutes away, and forgets the key.

The password's key (vault.js):

```js
export function keyFromPassword(password, salt) {
  return deriveKeyFromPin(String(password).normalize("NFKC"), salt);
}
```

The wrap that keeps the list's key under it (lock.js):

```js
var salt = randomBytes(16);
var wrapped = await encryptJSON(await keyFromPassword(password, salt), toBase64Url(bytes));
```

### Finding a place

The search list (Epic's and Oracle Health's public lists, Medicare and each state's Medicaid) lives on the phone, so nothing typed leaves it. Only two test systems connect for now: the SMART Health IT sandbox and Epic's sandbox.

### Signing in to a health system

Brown Bag uses a SMART App Launch standalone patient launch, with OAuth 2.0 and PKCE as a public client, and only asks to read. The server's SMART configuration says where to sign in. Before keeping anything, Brown Bag checks the OpenID Connect ID token with the server's own key. A refresh token keeps the list current and is encrypted on the phone. Epic's sandbox doesn't give one, so Brown Bag registers the phone with Epic (dynamic client registration) and gets new tokens by signing a request with a key the browser won't let out (the JWT bearer grant, RFC 7523). [Requirement 3](#requirement-3-smart-workflow-and-settings) has the settings in plain words.

### Reads

FHIR R4 searches, every page, for the Patient, MedicationRequest, MedicationStatement, ExplanationOfBenefit (pharmacy claims) and AllergyIntolerance. RxNav adds ingredients, package codes and brand names; same-class notes come from an RxClass table on the phone. Records join the list only if the name and birth date match or the patient says they're theirs. Nothing is written back.

One search per kind, with the Medications it points to (med-list.js):

```js
var asked = kind + "?patient=" + encodeURIComponent(patientId);
var options = { pageLimit: 0, flat: false };
try {
  results[kind] = await request(asked + "&_include=" + kind + ":medication", options);
} catch (error) {
  if (statusOf(error) !== 400) throw error;
  results[kind] = await request(asked, options);
}
```

### Storage

Everything health-related is encrypted on the phone with AES-GCM, under the list's key from [Signing in to Brown Bag](#signing-in-to-brown-bag). Delete my data switches off health links and revokes health system sign-ins before erasing.

Locking the list itself (vault.js):

```js
var iv = globalThis.crypto.getRandomValues(new Uint8Array(IV_BYTES));
var plain = new TextEncoder().encode(JSON.stringify(value));
var sealed = new Uint8Array(await subtle.encrypt({ name: "AES-GCM", iv: iv }, key, plain));
```

### The QR code

A SMART Health Link: an address and a key. Three files, the IPS, Brown Bag's own list and the records as each source sent them, are locked as JWE. For now the locked files go to the course's demo host, api.vaxx.link, which asks for the 6-digit code and only ever gets locked copies. It will be replaced. It works until 11:59 PM the next day or until switched off.

Each file is locked on the phone before it goes anywhere (shl.js):

```js
var header = JSON.stringify({ alg: "dir", enc: "A256GCM", cty: contentType || FHIR_TYPE });
var protectedPart = toBase64Url(asciiBytes(header));
var iv = globalThis.crypto.getRandomValues(new Uint8Array(IV_BYTES));
var sealed = new Uint8Array(await subtle.encrypt(
  { name: "AES-GCM", iv: iv, additionalData: asciiBytes(protectedPart), tagLength: TAG_BYTES * 8 },
  await aesKey(key, "encrypt"),
  new TextEncoder().encode(text)
));
```

The link in the QR code, with the P flag that asks for the code (shl.js):

```js
export function payloadFor(link) {
  return { url: link.url, key: link.key, exp: link.exp, flag: "P", label: LABEL, v: 1 };
}

export function linkText(baseUrl, payload) {
  return baseUrl + "share.html#" + PREFIX + toBase64Url(asciiBytes(JSON.stringify(payload)));
}
```

The phone then uploads the locked files. On the staff side, the browser sends the 6-digit code, gets the files back and unlocks them with the key from the QR code.

The backup code carries a trimmed FHIR Bundle itself, compressed and locked with the 6-digit code, so it works with no signal. It says what it trimmed.

### The FHIR file

**Save patient summary** makes an IPS 2.0.1 document; sample files pass HL7's validator. A Provenance resource lists what the patient changed, and in the health link's copy each record points back to the one its source sent (derivedFrom). The Composition comes first, then the Patient, a "Brown Bag" Device and the records:

```json
{
  "resourceType": "Bundle", "type": "document",
  "meta": { "profile": ["http://hl7.org/fhir/uv/ips/StructureDefinition/Bundle-uv-ips"] },
  "entry": [
    { "resource": { "resourceType": "Composition", "title": "Patient summary from Brown Bag",
        "type": { "coding": [{ "system": "http://loinc.org", "code": "60591-5" }] },
        "section": [
          { "title": "Medicines", "code": { "coding": [{ "system": "http://loinc.org", "code": "10160-0" }] } },
          { "title": "Allergies", "code": { "coding": [{ "system": "http://loinc.org", "code": "48765-2" }] } },
          { "title": "Problems",  "code": { "coding": [{ "system": "http://loinc.org", "code": "11450-4" }] } }
        ] } }
  ]
}
```

Built on the phone (ips.js):

```js
var composition = {
  resourceType: "Composition",
  status: "preliminary",
  type: loinc("60591-5", "Patient summary Document"),
  subject: patient,
  date: bundle.timestamp,
  author: [patient, device],
  title: "Patient summary from Brown Bag",
  section: [
    section("Medicines", loinc("10160-0", "History of Medication use Narrative"), medicineWords(groups), medicines, caution),
    section("Allergies", loinc("48765-2", "Allergies and adverse reactions Document"), allergyWords(groups), allergies, allergyCaution),
    section("Problems", loinc("11450-4", "Problem list - Reported"), [["p", "Brown Bag doesn't read health problems."]], [], [])
  ]
};
```

## Standards

The health and security standards Brown Bag uses, for reviewers and developers. Brown Bag uses published HL7 standards, at the versions listed, including the International Patient Summary and SMART Health Links, made for sharing records across borders and by QR code.

| <small>Health data</small> | <small>Used for</small> |
| --- | --- |
| <small>[HL7 FHIR](https://hl7.org/fhir/R4/) R4 (4.0.1)</small> | <small>[Reads](#reads), [the QR code](#the-qr-code), [the FHIR file](#the-fhir-file)</small> |
| <small>[SMART App Launch](https://hl7.org/fhir/smart-app-launch/STU2/) 2.0, v2 scopes (v1 for older servers)</small> | <small>[Signing in to a health system](#signing-in-to-a-health-system): a standalone patient launch</small> |
| <small>[US Core](https://hl7.org/fhir/us/core/STU9/) 9.0.0, [CARIN Blue Button](https://hl7.org/fhir/us/carin-bb/STU2.2/) 2.2.0</small> | <small>The records and claims it [reads](#reads)</small> |
| <small>[IPS](https://hl7.org/fhir/uv/ips/2.0.1/) 2.0.1</small> | <small>[The FHIR file](#the-fhir-file)</small> |
| <small>[SMART Health Cards and Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/STU1/) 1.0.0</small> | <small>Ideas from Cards for [the QR code](#the-qr-code)'s trimmed Bundle, and Links for [the health link](#the-qr-code)</small> |
| <small>RxNorm, NDC, SNOMED CT, LOINC, UCUM</small> | <small>Medicine, package, allergy, document and unit codes</small> |

| <small>Security and access</small> | <small>Used for</small> |
| --- | --- |
| <small>[OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749) + [PKCE](https://www.rfc-editor.org/rfc/rfc7636) S256</small> | <small>[Signing in to a health system](#signing-in-to-a-health-system), as a public client (the stronger PKCE method)</small> |
| <small>[OpenID Connect](https://openid.net/specs/openid-connect-core-1_0.html), [revocation](https://www.rfc-editor.org/rfc/rfc7009)</small> | <small>Who signed in (the ID token, checked with the place's key), and ending it on sign out</small> |
| <small>[Web Crypto](https://www.w3.org/TR/2017/REC-WebCryptoAPI-20170126/) Level 1, [WebAuthn](https://www.w3.org/TR/webauthn-3/) Level 3 PRF</small> | <small>[The lock](#signing-in-to-brown-bag) and the QR code (newest WebAuthn; passkeys resist phishing)</small> |
| <small>[AES-GCM](https://csrc.nist.gov/pubs/sp/800/38/d/final), [PBKDF2](https://www.rfc-editor.org/rfc/rfc8018), [HKDF](https://www.rfc-editor.org/rfc/rfc5869), [JWE](https://www.rfc-editor.org/rfc/rfc7516)</small> | <small>[The lock](#signing-in-to-brown-bag) and the health link (256-bit AES, the strongest key size)</small> |
| <small>[CSP](https://www.w3.org/TR/CSP3/) Level 3</small> | <small>What each page may contact (newest CSP level)</small> |
| <small>[WCAG](https://www.w3.org/TR/WCAG22/) 2.2 AA</small> | <small>The target; spot checks so far with axe, VoiceOver and TalkBack</small> |

## About the project

**What problem does it solve, and for whom?** Medicine lists that don't match are how mistakes happen at a new visit, a hospital stay or the pharmacy counter. I built Brown Bag for the patient and for whoever checks their medicines, whether that's a nurse, a pharmacist or a doctor.

**How does it work?** The patient signs in to each place with their records, settles what the places disagree on and shows a QR code at a visit. [Front end](#front-end-what-people-see) walks through it.

**Why these design choices?**
- No Brown Bag server means no central store of patients' lists to breach. The app's code and the phone still need protecting, and the link's host only ever gets locked copies.
- Read only, with PKCE as a public client: least privilege, and a web app can't leak a secret it doesn't have.
- The key sits after the # in the link, so the host never sees the list. For the health link, the 6-digit code and the end time mean a photo of the QR code isn't enough.
- Two QR codes: the health link follows the SMART Health Links standard and also opens in the course's viewer, the only other one tried so far, and the backup code works with no signal.
- The IPS, so other systems can read the file, and the browser's own Web Crypto, so there's no encryption library to trust.

**What was challenging?**
- One medicine has many names and codes: prescriptions use RxNorm, and some pharmacy claims only have the package code (NDC). RxNav turns both into RxNorm codes and ingredients, and when sources still disagree, the patient decides.
- Epic's sandbox gives no refresh token, and signing in meant unlocking the app twice. Sign-in moved to a pop-up, so the app stays unlocked behind it.
- A whole list is hard to fit in a QR code. The backup code trims codes and dates to fit and says so; the health link carries everything.
- The shared sandbox keeps changing and test patients disappear, so the app now says the place didn't find the records instead of failing.

**Limits, and what's next?** It only works with made-up test patients, two sandboxes and a public demo host that never deletes files. The backup code works with no signal, so nothing limits guesses at its 6 digits: a computer could try them all on a photo of it. It doesn't read health problems, accessibility has only had spot checks, and the matching tests go on with every change. Before real patients could use it, it would need its own hosting, outside security and privacy reviews, identity checks, and approval to connect to real health systems. For more on what's planned, ask me under [Questions and comments](#questions-and-comments).

**What did I learn?** I learned FHIR's concepts by building with them. I also learned that even when medicine records arrive as coded FHIR data, reconciling them can produce discrepancies and errors that pharmacists themselves disagree on. Matching one medicine across multiple health systems was the hardest part of building Brown Bag.

**Tools and AI.** Brown Bag uses the SMART on FHIR client library, a QR code library and NLM's RxNav. I built it with an AI coding assistant, Claude Code. I checked its work with the automated tests above, hand checks, HL7's validator for the IPS file and a standards review. Every decision is in a log, and I approved each one. I also built an [interactive SMART on FHIR lab](https://burroclurse.github.io/SMART-on-FHIR-Interactive-Lab/) to practice each step.

**Compared with the course starter.** It got me started, but Brown Bag only shares the core of any SMART on FHIR app with it now: the launch, the patient's approval, scopes and FHIR reads. [Requirement 1](#requirement-1-working-app-and-clear-purpose) lists what I changed and why.

## Course requirements

Brown Bag started as my project for a course on HL7 FHIR and SMART on FHIR, which asks each app's page to answer six requirements. [My demonstration video](https://www.youtube.com/watch?v=m-BcCwafits) shows each one working, with the code; this is the short version. I recorded it on December 19, 2026, and the app may have changed since.

**Where each one is in the video**

| <small>Time</small> | <small>What it shows</small> |
| --- | --- |
| <small>[0:00](https://www.youtube.com/watch?v=m-BcCwafits&t=0s)</small> | <small>Requirement 1: the app and its purpose</small> |
| <small>[1:14](https://www.youtube.com/watch?v=m-BcCwafits&t=74s)</small> | <small>Requirement 3: SMART sign-in, settings and code</small> |
| <small>[3:16](https://www.youtube.com/watch?v=m-BcCwafits&t=196s)</small> | <small>Requirement 2: FHIR requests</small> |
| <small>[3:35](https://www.youtube.com/watch?v=m-BcCwafits&t=215s)</small> | <small>Signing in to Epic's sandbox</small> |
| <small>[4:07](https://www.youtube.com/watch?v=m-BcCwafits&t=247s)</small> | <small>Requirement 4: one list, and missing data</small> |
| <small>[5:18](https://www.youtube.com/watch?v=m-BcCwafits&t=318s)</small> | <small>Requirement 6: Kill the Clipboard</small> |
| <small>[7:15](https://www.youtube.com/watch?v=m-BcCwafits&t=435s)</small> | <small>How I tested it</small> |
| <small>[7:44](https://www.youtube.com/watch?v=m-BcCwafits&t=464s)</small> | <small>Requirement 5: responsible development</small> |

**How to launch it.** You can open it yourself with the demo link at the top of this page. My video shows the same launch, with the code behind it.

| <small>What</small> | <small>Details</small> |
| --- | --- |
| <small>First link to open</small> | <small>[The demo link at the top of this page](#brown-bag)</small> |
| <small>When</small> | <small>Any hour, day or night, for now. Each visit lasts 15 minutes, then it's wiped.</small> |
| <small>Sandbox</small> | <small>SMART Health IT's sandbox and Epic's sandbox (sign in with one of [Epic's test logins](https://fhir.epic.com/Documentation?docId=testpatients)), plus Valley Clinic, a made-up second clinic on the demo's own test server</small> |
| <small>Launch type</small> | <small>Standalone patient launch</small> |
| <small>Settings to enter</small> | <small>None. The test patient's button already has them.</small> |

**Steps**

1. Open the demo link. It says "Starting your Brown Bag…", then shows the demo's start page.
2. Press the button with Miley's name on it. For the lock, choose **Use a password instead**, type four words like brown bag demo lock in both boxes, then press **Save password**.
3. Under **Add another**, press **Connect** on **Valley Clinic**, then press **Done**.
4. **Success:** **My medicines** shows Miley's allergies and medicines from both places, and **Check them** asks about where the two places disagree.
5. To see what staff see, press **Show my QR code**, then **Show 6-digit code** to see its 6 digits. Press **Share** ▸ **Send the link** ▸ **Copy link**, close Brown Bag with its **X**, then press **Open the staff page** and type the 6 digits.
6. When you're done, open the tab on the left edge and press **Delete Session**.

Scanning the QR code with your own phone won't work in the demo, so use **Open the staff page**. In the video Brown Bag runs on my own test server, and I connect Epic's sandbox too, with Epic's public test login.

### Requirement 1: Working app and clear purpose

Brown Bag is for patients, and for the nurse, pharmacist or doctor who checks their medicines. The patient signs in to each health system and gets one list on their phone, answers a plain question where the records disagree, and shows a QR code at a visit.

The [course starter](https://github.com/samoanGuy7/Smart-App) signed in to the SMART sandbox, asked only for the Patient record and showed one page with the patient's details. Here's what I changed, and why. See [Front end](#front-end-what-people-see) for all of it.

| <small>What I changed</small> | <small>Why</small> | <small>What it does now</small> |
| --- | --- | --- |
| <small>Reads medicines, allergies and pharmacy claims, not only the Patient</small> | <small>To add prescriptions, medicines the patient reported, allergies and pharmacy fills to the name and birth date</small> | <small>My medicines shows each medicine with where it came from</small> |
| <small>Connects a second health system, Epic's sandbox</small> | <small>More test patients with different records to test against, and most people get care in more than one place</small> | <small>The same medicine from both shows as one card, matched by RxNorm</small> |
| <small>Asks the patient when the records disagree</small> | <small>The app can't know which dose is right, and the patient usually can</small> | <small>Staff see the answer and what each record said</small> |
| <small>Locks the list on the phone</small> | <small>It's health information on a device that can be lost</small> | <small>A passkey or a password opens it</small> |
| <small>Shares it with a QR code and a 6-digit code</small> | <small>So nobody has to copy the list onto a clipboard again</small> | <small>Staff open it in a browser and can save the summary file</small> |

### Requirement 2: FHIR data retrieval and use

Brown Bag connects to the SMART Health IT sandbox and Epic's sandbox, both FHIR R4 servers with made-up patients. All of these are reads. Brown Bag never writes anything back.

| <small>Record</small> | <small>What Brown Bag asks the server for</small> | <small>Sandbox</small> | <small>Used for</small> |
| --- | --- | --- | --- |
| <small>Patient</small> | <small>Patient/{id}</small> | <small>Both</small> | <small>The name and birth date, checked against the list's</small> |
| <small>MedicationRequest</small> | <small>MedicationRequest?patient={id}&_include=MedicationRequest:medication</small> | <small>Both</small> | <small>Prescriptions, with the Medication each one points to</small> |
| <small>MedicationStatement</small> | <small>MedicationStatement?patient={id}&_include=MedicationStatement:medication</small> | <small>SMART</small> | <small>Medicines the patient said they take</small> |
| <small>ExplanationOfBenefit</small> | <small>ExplanationOfBenefit?patient={id}</small> | <small>SMART</small> | <small>Pharmacy claims, shown as fills on each card</small> |
| <small>AllergyIntolerance</small> | <small>AllergyIntolerance?patient={id}</small> | <small>Both</small> | <small>The Allergies box, shown first</small> |

Each search follows every page of results to the end. If a server won't send the Medications along with the search, Brown Bag searches again without them. Brown Bag's Epic registration doesn't include statements or claims, so Epic's sandbox gives no pharmacy fills.

**How the records connect.** Every record points back to its Patient, and a prescription points to the Medication it's for, which is why Brown Bag asks for the Medications in the same search. Prescriptions and statements become medicine cards, matched across places by RxNorm code and ingredients. A pharmacy claim usually has an RxNorm code too. When it only has the package code (NDC), Brown Bag asks RxNav which RxNorm code that package had on the day it was filled. The fill then goes on the card with the same code, or else the same ingredient, form and salt. Allergies show first. See [Reads](#reads).

### Requirement 3: SMART workflow and settings

- **Launch type:** a standalone patient launch. The app starts on its own, and the server's address comes in the link that opens the sign-in page.
- **FHIR server base URL (iss):** the sandbox's FHIR address. Brown Bag reads the server's SMART configuration first, to find where to sign in and where to get a token.
- **Client ID:** Epic's sandbox has Brown Bag's own registered Client ID. The SMART sandbox accepts any Client ID without registering, so Brown Bag uses its example one, my_web_app. A Client ID is public and only names the app. Brown Bag is a public client, so it has no client secret. The access token is the pass for one patient's records, and it only comes at the end of sign-in.
- **Scopes:** who signed in, the patient picked at sign-in, and a long-lasting pass where the source gives one. The rest are read and search on each kind of record Brown Bag uses. A server can grant fewer, and the token response says which: Epic's sign-in lets the patient untick kinds of records, while the SMART sandbox is all or nothing. Brown Bag never asks for what wasn't granted, the rest of the list still loads, and each screen says what's missing, like "You didn't share your allergies from Epic sandbox. To add them, sign in again and share them." Without the patient's name and birth date, nothing is kept.
- **Redirect URI:** Brown Bag's own page, where the browser comes back after sign-in. It has to match the registered address exactly, so a sign-in code can't be sent anywhere else.
- **Starting and completing authorization:** the SMART on FHIR client library's authorize call runs in launch.html. It builds the sign-in address from the server's SMART configuration, and Brown Bag sends the browser there, with PKCE required. On the way back, its ready call runs in index.html. It trades the authorization code and the PKCE secret for the access token and gives back a FHIR client that knows the server, the token and the patient's ID. Every FHIR request after that goes through that client, for that patient only.
- **One implementation choice:** PKCE is required, not just used when offered. Without that setting, the library would sign in with no PKCE at all on a server that doesn't say it supports it.

The settings, as the app sends them:

| <small>Setting</small> | <small>SMART Health IT sandbox</small> | <small>Epic's sandbox</small> |
| --- | --- | --- |
| <small>Launch type</small> | <small>Standalone patient launch</small> | <small>Standalone patient launch</small> |
| <small>FHIR server (iss)</small> | <small>https://launch.smarthealthit.org/v/r4/fhir (a test patient's link adds the sandbox's own settings to it)</small> | <small>https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4</small> |
| <small>Client ID</small> | <small>my_web_app</small> | <small>21937d9c-bc9b-451f-a46e-6e3827c87fdd</small> |
| <small>Scopes</small> | <small>launch/patient openid fhirUser offline_access patient/Patient.rs patient/MedicationRequest.rs patient/MedicationStatement.rs patient/Medication.rs patient/ExplanationOfBenefit.rs patient/AllergyIntolerance.rs</small> | <small>launch/patient openid fhirUser offline_access patient/Patient.r patient/MedicationRequest.rs patient/Medication.r patient/AllergyIntolerance.rs</small> |
| <small>Redirect URI</small> | <small>index.html, as the app's full address</small> | <small>index.html, as the app's full address, registered with Epic</small> |
| <small>Client secret</small> | <small>None, a public client with PKCE</small> | <small>None, a public client with PKCE</small> |

On a server without the newer scopes, each one ends in .read instead.

Start sign-in (launch.html):

```js
return FHIR.oauth2.authorize({
  clientId: clientId,
  scope: scope,
  redirectUri: "index.html",
  iss: server,
  pkceMode: "required",
  noRedirect: true
});
```

Back from sign-in (app.js, which index.html loads):

```js
client = await FHIR.oauth2.ready();
```

[Signing in to a health system](#signing-in-to-a-health-system) in the Back end has the technical version, including how Epic's sandbox stays connected.

### Requirement 4: Accurate and understandable information

Each medicine shows once, with every source that lists it and the date each source was last updated. Where sources disagree, the patient is asked. Until they answer, staff see both sides.

Missing data never counts as an answer. Allergies that didn't load say so, and "No allergies in your records" only shows when every source loaded them. A system that didn't load is named on the cards, and the medicine count is left off. Brown Bag says it doesn't read health problems, the backup code says what it trimmed, and the staff page says Brown Bag isn't a medical device.

### Requirement 5: Responsible development

- **Synthetic data:** only made-up test patients on the two sandboxes, plus synthetic patients for the matching test.
- **Secrets:** there's no client secret. Access and refresh tokens are kept encrypted on the phone and only go to the server that gave them. Test logins and keys stay out of the repository and this page. The only login in the video is Epic's public test login, with the password hidden as dots. The app's repository is private.
- **Limitations:** see Limits, and what's next, under [About the project](#about-the-project).

### Requirement 6: Kill the Clipboard

*[Watch it in my video, at 5:18](https://www.youtube.com/watch?v=m-BcCwafits&t=318s).*

At a new doctor, an urgent care or the ER, the patient gets a clipboard: write down every medicine, the dose, how often, and every allergy. They fill it in from memory, often while they're sick or for a parent. Those records already exist, spread across every place that treated them. [CMS's Kill the Clipboard initiative](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard) asks for apps that let patients get their own records and share them with providers through a QR code and a SMART Health Link, as FHIR. Brown Bag does that for medicines and allergies, the part of the form where a forgotten pill or a wrong dose can hurt someone. The clipboard asks a patient to remember everything. Brown Bag only asks about what their records disagree on.

**What the patient gets out of it**
- **They stop writing it out from memory.** The list comes from their own records at each health system they sign in to, with the names and strengths those records use.
- **They walk in with one list, already settled.** Brown Bag joins the same medicine from every place and asks them, at home and at their own pace, about anything the records disagree on. Staff see their answers instead of a guess.
- **Every place sees the same list.** A new specialist, the ER and the pharmacy counter each see it when the patient shows the code, with where each medicine came from.
- **They stay in charge of it.** Nobody can open the list without the QR code and the 6 digits the patient says out loud, so a photo of the code isn't enough. The link ends at 11:59 PM the next day, or sooner if they switch it off, and Delete my data switches off their links.
- **It still works with no signal.** The backup code carries the list itself.

**What it shares, and how.** The QR code holds a SMART Health Link to the patient's name, birth date, allergies and medicines, where each one came from, and their answers. Brown Bag builds that list as an [International Patient Summary](https://hl7.org/fhir/uv/ips/2.0.1/) (IPS), HL7's standard FHIR document for a patient's health summary, and test copies pass HL7's validator with 0 errors. The phone locks it before it goes anywhere. The key rides inside the QR code, so the host only ever holds files it can't read. [The QR code](#the-qr-code) has the technical steps.

**What staff open.** They scan the code, type the 6 digits and see the list in their browser. Allergies come first, then each medicine with its source and when that source last updated, the patient's answers, and what's still open to ask about. One button, **Save patient summary**, saves the IPS file. Nobody types the list in again.

**Why it's a FHIR file.** The summary is structured FHIR data, the same standard EHRs use, with standard codes such as RxNorm for medicines. A PDF would still have to be retyped. This file doesn't. An EHR that reads IPS could bring it straight into the patient's chart and update their medicine and allergy lists automatically, with a nurse or pharmacist checking the changes before they're saved. That's where Kill the Clipboard is headed, and it's where I want Brown Bag to go. It hasn't been tried with a real EHR yet.

**Working now,** with made-up test patients: the health link and its 6-digit code on the course's demo host, the backup code with no signal, the staff page, the IPS file, and opening the link in the course's SMART Health Links viewer and in [CMS's open-source Kill the Clipboard reader](https://github.com/CMSgov/kill-the-clipboard-qr-code-reader). CMS's reader scans the code, asks for the 6 digits, unlocks all three files and shows the patient's name and birth date.

**What's next.** None of these is built yet.
- **My own health link host.** It would delete the locked files when a link ends, keep one link current as the list changes, and show the patient each time their list was opened, with the name the opener gives. For now the course's demo host keeps every file.
- **Straight into a chart.** Testing the IPS file with an EHR that can bring it in.
- **The visit coming back.** CMS's Kill the Clipboard pledge says visit records should go back to patients in the same format, when possible. Brown Bag would bring a clinic's FHIR visit summary into the list, so a dose changed at one visit is on the list at the next.
- **Proving who the patient is.** An identity check through an approved identity service, at the level CMS asks for, and a connection to a CMS Aligned Network to reach real hospitals.
- **More of the patient's medicines.** Medicare Part D pharmacy fills through CMS's Blue Button (designed, waiting on Medicare's approval), and Oracle Health's sandbox as the next source.
- **Choosing what to share.** Leaving one medicine out of the QR code for privacy, with a note so staff know something was held back.

## Questions and comments

Questions, ideas, or a mistake on this page? [Open an issue](https://github.com/BurroClurse/BrownBag-Showcase/issues). Use made-up details only, never real health information.

## Copyright

Copyright © 2026 Tyler Beattie. All rights reserved. This repository holds only this page's words, pictures and code snippets. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
