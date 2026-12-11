# Brown Bag

<img src="assets/BrownBagLogoReadme.png" alt="Brown Bag logo" width="320">

### Every pill bottle, without the bag.

*By Tyler Beattie*

**[Try Brown Bag (test patients only)](https://brownbag-demo.northcentralus.cloudapp.azure.com/#/cast/82e03ee57abd8bd88cfe7190fa06d6eb)**: a copy of the app runs on a server and streams to your browser, with a made-up test patient. Nothing to install. Brown Bag's code is private, so only a picture of the screen reaches your browser, never the code. On daily, 8 AM to 11 PM Central. Each visit lasts 15 minutes and is wiped.

Your doctor, the ER, your hospital and your pharmacy each keep their own list of your medicines, and the lists rarely match. Brown Bag puts them on your phone as one list, and a healthcare worker scans a QR code to see it. The name comes from the "brown bag" review pharmacists and doctors do: you bring every pill bottle, vitamin and over-the-counter medicine you take in a bag to go through together.

<img src="assets/readme-tour-1.gif" width="160" alt="Tour, part 1: unlocking with the passkey, then the sandbox's records connected.">

[Watch a silent tour of the app, 1½ minutes](https://burroclurse.github.io/BrownBag-Showcase/media/brownbag-tour.mp4) · [QR code for this page](assets/showcase-qr.png)

**Reviewing it for the FHIR App Builder Credential?** Start at [Course requirements](#course-requirements). It has what I changed from the starter, the SMART settings and each requirement.

**What it does**
- **One list from many (medication reconciliation).** Brown Bag reads your prescriptions, allergies and pharmacy pickups from each health system you sign in to, and you can add anything else yourself. It matches the same medicine across them by its RxNorm code and ingredients, so Zoloft from one place and sertraline from another show as one card. Each card says where it came from. Nothing is overwritten, and nothing joins on a guess.
- **You settle what the records disagree on.** When one place lists a different dose, or says you stopped, Brown Bag asks you one plain question: how much do you take, how often, or do you still take it. "I'm not sure" is always an answer. Anything left open is marked for the person checking, with both sides and who said each.
- **It points out what to ask about.** Two medicines with the same ingredient (Tylenol and Tylenol with Codeine), or two of the same kind (two statins), each get a note to ask your pharmacist. Brown Bag points them out and leaves the call to them.
- **Share it with a QR code.** Staff scan it and type a 6-digit code you tell them. The health link opens in other health apps too, and with no signal a backup code carries the list itself.
- **Simple by design.** Nothing to learn. The technical detail stays behind the screen.

**Is it safe?**
- The list is locked on your phone (encrypted). A passkey (Face ID or a fingerprint) or a PIN opens it.
- Scanning the QR code isn't enough. Staff also need the 6-digit code.
- Records only come from a health system you sign in to with your own login. If the name or birth date on them doesn't match yours, Brown Bag asks before adding them.
- Brown Bag has no server of its own. The health link's host only gets a locked copy it can't read.

**Where it stands**

It works only with made-up test patients, on Epic's and SMART Health IT's test systems. It has passed <!-- showcase-stats -->2,463 automated tests and 280 checks on iPhone and Android test phones. Its matching was tested by combining the records of 1,672 test patients from two places, 13,358 times<!-- /showcase-stats -->. Most copies were changed the way real records often differ: a brand name instead of the generic, different strengths, conflicting schedules, stopped prescriptions, missing medicines, missing codes, or conflicting names.

*This is a showcase page. To try Brown Bag, use the demo link at the top. The app and its code are private; the Back end shows a few short snippets. Brown Bag is not a medical device and doesn't give medical advice. Go over the list with a doctor or pharmacist.*

**On this page:** [Front end](#front-end-what-people-see) · [Back end](#back-end-what-happens-behind-the-screen) · [Standards](#standards) · [About the project](#about-the-project) · [Course requirements](#course-requirements) · [Questions and comments](#questions-and-comments)

## Front end: what people see

**The patient**
- They set a lock, a passkey or a PIN. Then they connect a health record with one tap. The places that can't connect yet, found by searching for a hospital, clinic or insurer, are folded away under one line.
- With no health record to connect yet, they can start the list by hand with their name and birth date. It works like any other list, and records connected later join it, so nothing is typed twice.
- If records arrive with a different name or birth date from the list, Brown Bag shows both and asks whether they're the patient's. Nothing from them is kept until the patient answers.
- **My medicines** shows allergies first, then the medicines from every source, merged. This is called medication reconciliation. The same medicine shows once when its RxNorm code (the national code for each medicine), ingredients and form match; possible duplicates stay separate and are marked for the person checking. Each medicine shows where it came from, its brand name, its pharmacy pickups where the record has them, and when it was last prescribed.
- Health records lists each source with the date it was last updated. Every source updates without signing in again while the patient's permission lasts, including Epic's sandbox. When Epic or the sandbox ends it, the card goes back to Sign in to update and says so.
- They can mark a medicine As needed or Not taking, and add one of their own, which Brown Bag checks against RxNorm. One picked from Brown Bag's list and the same medicine from their records are one card, and a newer record that says another dose or that it stopped asks which is right. The saved list opens with no signal.<br><br><img src="assets/readme-tour-2.gif" width="160" align="top" alt="Tour, part 2: answering a question where the records disagree, then adding an allergy."><br>&nbsp;
- Two medicines that share an ingredient, or are the same kind of medicine (two statins), each say so, with a note to ask a pharmacist or provider. Adding one asks the same first. It's a note, never advice.
- **Show my QR code** opens on the health link, with a 6-digit code to say out loud. With no signal, it shows the backup code instead. If the list changes after a health link was made, Brown Bag says the link still shows the older list.<br><br><img src="assets/readme-tour-3.gif" width="160" align="top" alt="Tour, part 3: making a new health link and its 6-digit code."><br>&nbsp;
- **Delete my data** erases one person's list, or everything on the phone, after the PIN or passkey. It tries to switch off health links and end sign-ins first, offering Try again or Delete anyway if one stays on, then says what stays elsewhere, like the demo host's locked copy.<br><br><img src="assets/readme-tour-4.gif" width="160" alt="Tour, part 4: More options, then signing out.">

**The person checking medicines**
- They scan the QR code and type the 6 digits. They see the name, birth date and allergies, then the medicines, each labeled with its source, and a last updated date for each source. Medicines in the same class are marked, by FDA class where there is one. The patient's choices come first, each with what every other record says differently, then what the sources disagree on. Each fact is said once, with dates like Dec 5, 2026. A list started by hand says the patient typed the name and birth date.
- **Save patient summary** saves an International Patient Summary (IPS), a standard health record file.

[Watch the whole tour](https://burroclurse.github.io/BrownBag-Showcase/media/brownbag-tour.mp4) (1½ minutes, no sound, with a made-up test patient)

## Back end: what happens behind the screen

For developers. Everything runs in the browser, talking only to the health system, RxNav (NLM's medicine lookup) and a public demo host for health links. It follows the five SMART Health Link steps:

1. **Retrieve:** SMART on FHIR sign-in, then FHIR reads ([Sign-in](#sign-in), [Reads](#reads)).
2. **Assemble:** an International Patient Summary ([The FHIR file](#the-fhir-file)).
3. **Encrypt:** locked on the phone with a new key ([Storage and the lock](#storage-and-the-lock), [The QR code](#the-qr-code)).
4. **Upload:** only the locked files go to a host that can't read them ([The QR code](#the-qr-code)).
5. **Share:** the QR code holds the link and key; staff add the 6-digit code ([The QR code](#the-qr-code)).

A separate test puts thousands of made-up medicine lists from synthetic patients through the same matching each week. It changes a copy of each patient's records (a brand name, a strength, a stop, someone else's name, a look-alike medicine a pharmacist would watch for, or several of these at once), so it knows what the list should show, and it checks whether the QR codes and the patient summary say what the screen says.

### Finding a place

The search list (Epic's and Oracle Health's public lists, Medicare and each state's Medicaid) lives on the phone, so nothing typed leaves it. Only two test systems connect for now: the SMART Health IT sandbox and Epic's sandbox.

### Sign-in

It's a SMART App Launch standalone patient launch: OAuth 2.0 with PKCE, as a public client, asking only to read. Brown Bag finds the sign-in page in the server's SMART configuration. It asks for v2 scopes where the server offers them and v1 where it doesn't. OpenID Connect says who signed in. Where a server gives a refresh token, it keeps the list current without signing in again. It's kept encrypted on the phone, and Sign out revokes it where the server allows. Epic's sandbox gives apps like this none, so after the first sign-in Brown Bag registers the phone with Epic (OAuth 2.0 dynamic client registration) with a private key the browser won't let out, then asks for new access tokens with a signed assertion (the JWT bearer grant, RFC 7523), with no sign-in page. Only Epic refusing ends it.

### Reads

FHIR R4 searches, every page, for the Patient, MedicationRequest, MedicationStatement, ExplanationOfBenefit (pharmacy claims) and AllergyIntolerance. RxNav adds ingredients, package codes and brand names; same-class notes come from an RxClass table on the phone. Records join the list only if the name and birth date match or the patient says they're theirs. Nothing is written back.

One search per kind, with the Medications it points to:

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

### Storage and the lock

Everything health-related is encrypted on the phone with AES-GCM. The key comes from the PIN (PBKDF2) or a passkey (WebAuthn PRF, then HKDF). Delete my data switches off health links and revokes sign-ins before erasing.

The PIN's key, then the lock:

```js
export async function deriveKeyFromPin(pin, salt) {
  var material = await subtle.importKey("raw", new TextEncoder().encode(pin), "PBKDF2", false, ["deriveKey"]);
  return subtle.deriveKey(
    { name: "PBKDF2", hash: "SHA-256", salt: salt, iterations: PBKDF2_ITERATIONS },
    material,
    { name: "AES-GCM", length: 256 },
    false,
    ["encrypt", "decrypt"]
  );
}
```

```js
var iv = globalThis.crypto.getRandomValues(new Uint8Array(IV_BYTES));
var plain = new TextEncoder().encode(JSON.stringify(value));
var sealed = new Uint8Array(await subtle.encrypt({ name: "AES-GCM", iv: iv }, key, plain));
```

### The QR code

A SMART Health Link: an address and a key. Three files, the IPS, Brown Bag's own list and the records as each source sent them, are locked as JWE and put on a public demo host, which asks for the 6-digit code and never gets the key. It works until 11:59 PM the next day or until switched off.

Lock each file, then upload it:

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

```js
var sent = await ask(fetchFn, HOST + "/api/shl/" + encodeURIComponent(record.id) + "/file", {
  method: "POST",
  headers: { authorization: "Bearer " + record.token, "content-type": type },
  body: jwe,
  signal: signal
});
```

The link in the QR code (P flag: needs the code):

```js
export function payloadFor(link) {
  return { url: link.url, key: link.key, exp: link.exp, flag: "P", label: LABEL, v: 1 };
}

export function linkText(baseUrl, payload) {
  return baseUrl + "share.html#" + PREFIX + toBase64Url(asciiBytes(JSON.stringify(payload)));
}
```

Staff side: send the code, get the files, unlock them in the browser:

```js
var response = await ask(fetchFn, payload.url, {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ recipient: RECIPIENT, passcode: passcode }),
  signal: signal
});
```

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

Built on the phone:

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

The health and security standards Brown Bag uses, for reviewers and developers. Brown Bag uses current HL7 releases, including the International Patient Summary and SMART Health Links, made for sharing records across borders and by QR code.

| <small>Health data</small> | <small>Used for</small> |
| --- | --- |
| <small>[HL7 FHIR](https://hl7.org/fhir/R4/) R4 (4.0.1)</small> | <small>[Reads](#reads), [the QR code](#the-qr-code), [the FHIR file](#the-fhir-file)</small> |
| <small>[SMART App Launch](https://hl7.org/fhir/smart-app-launch/STU2/) 2.0, v2 scopes (v1 for older servers)</small> | <small>[Sign-in](#sign-in): a standalone patient launch</small> |
| <small>[US Core](https://hl7.org/fhir/us/core/STU9/) 9.0.0, [CARIN Blue Button](https://hl7.org/fhir/us/carin-bb/STU2.2/) 2.2.0</small> | <small>The records and claims it [reads](#reads)</small> |
| <small>[IPS](https://hl7.org/fhir/uv/ips/2.0.1/) 2.0.1</small> | <small>[The FHIR file](#the-fhir-file)</small> |
| <small>[SMART Health Cards and Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/STU1/) 1.0.0</small> | <small>Ideas from Cards for [the QR code](#the-qr-code)'s trimmed Bundle, and Links for [the health link](#the-qr-code)</small> |
| <small>RxNorm, NDC, SNOMED CT, LOINC, UCUM</small> | <small>Medicine, package, allergy, document and unit codes</small> |

| <small>Security and access</small> | <small>Used for</small> |
| --- | --- |
| <small>[OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749) + [PKCE](https://www.rfc-editor.org/rfc/rfc7636) S256</small> | <small>[Sign-in](#sign-in), as a public client (the stronger PKCE method)</small> |
| <small>[OpenID Connect](https://openid.net/specs/openid-connect-core-1_0.html), [revocation](https://www.rfc-editor.org/rfc/rfc7009)</small> | <small>Who signed in, and ending it on sign out</small> |
| <small>[Web Crypto](https://www.w3.org/TR/2017/REC-WebCryptoAPI-20170126/) Level 1, [WebAuthn](https://www.w3.org/TR/webauthn-3/) Level 3 PRF</small> | <small>[The lock](#storage-and-the-lock) and the QR code (newest WebAuthn; passkeys can't be phished)</small> |
| <small>[AES-GCM](https://csrc.nist.gov/pubs/sp/800/38/d/final), [PBKDF2](https://www.rfc-editor.org/rfc/rfc8018), [HKDF](https://www.rfc-editor.org/rfc/rfc5869), [JWE](https://www.rfc-editor.org/rfc/rfc7516)</small> | <small>[The lock](#storage-and-the-lock) and the health link (256-bit AES, the strongest key size)</small> |
| <small>[CSP](https://www.w3.org/TR/CSP3/) Level 3</small> | <small>What each page may contact (newest CSP level)</small> |
| <small>[WCAG](https://www.w3.org/TR/WCAG22/) 2.2 AA</small> | <small>The target; spot checks so far with axe, VoiceOver and TalkBack</small> |

## About the project

**What problem does it solve, and for whom?** Medicine lists that don't match are how mistakes happen at a new visit, a hospital stay or the pharmacy counter. I built Brown Bag for the patient and for whoever checks their medicines, whether that's a nurse, a pharmacist or a doctor.

**How does it work?** The patient signs in to each health record with SMART on FHIR. Brown Bag reads their medicines and allergies and uses RxNorm codes from RxNav to match the same medicine across sources. Where the records disagree, it asks the patient one question at a time. The list stays locked on the phone. Tapping Show my QR code makes a SMART Health Link. The phone locks three files (an IPS, Brown Bag's own list and the records as each source sent them), then uploads them to a host that can't read them. Staff scan the code and type the 6 digits.

**Why these design choices?**
- There's no Brown Bag server for me to host or to breach. Records stay on the phone, and the link's host only ever gets locked copies.
- It asks only to read, and it signs in with PKCE as a public client. That's least privilege, and a web app can't leak a secret it doesn't have.
- The key sits after the # in the link, so the host never sees the list. The 6-digit code and the end time mean a photo of the QR code isn't enough.
- There are two QR codes. The health link opens in any SMART Health Links viewer, and the backup code works with no signal.
- I used the IPS so other systems can read the file. Encryption uses the browser's own Web Crypto, so there's no extra library to trust.

**What was challenging?**
- One medicine has many names and codes. Prescriptions use RxNorm and pharmacy claims use NDC. RxNav turns both into RxNorm codes and ingredients. When sources still disagree, the patient decides.
- Epic's sandbox gives no refresh token, and signing in meant unlocking the app twice. I moved sign-in to a pop-up, so the app stays unlocked behind it.
- A whole list is hard to fit in a QR code. The backup code trims codes and dates to fit, and it says so. The health link carries everything.
- The shared sandbox keeps changing, and test patients disappear. Now the app says the place didn't find the records instead of failing.

**Limits, and what's next?** It only works with made-up test patients, two sandboxes and a public demo host that never deletes files. It doesn't read health problems, and accessibility has only had spot checks. Its matching is tested on thousands of synthetic patients, and that testing goes on with every change. Before real patients could use it, it would need its own hosting, outside security and privacy reviews, identity checks, and approval to connect to real health systems. For more on what's planned, ask me under [Questions and comments](#questions-and-comments).

**What did I learn?** I learned that one medicine can go by a lot of names and codes. Matching it across two health systems was the hardest part of building Brown Bag.

**Tools and AI.** Brown Bag uses the SMART on FHIR client library, a QR code library and NLM's RxNav. I built it with an AI coding assistant, Claude Code. I checked its work with the automated tests and hand checks above, HL7's validator for the IPS file and a standards review. Every decision is in a log, and I approved each one. I also built an [interactive SMART on FHIR lab](https://burroclurse.github.io/SMART-on-FHIR-Interactive-Lab/) to practice each step.

**Compared with the course's health link design.** The course also gave us a design for making the health link, and Brown Bag's differs from it in a few ways. It reads records at sign-in, not when the link is made. It encrypts with the browser's Web Crypto instead of the jose library. It uploads three files, so the upload step happens three times. The link has no U flag, so viewers ask for the manifest. Every link also has a 6-digit code and ends at 11:59 PM the next day.

## Course requirements

Brown Bag started as my project for a course on HL7 FHIR and SMART on FHIR. The course asks each app's page to answer six requirements. My demonstration video shows each one working, with the code, and this is the short version.

**How to launch it.** The app and its code are private, so reviewers see it in the recorded demonstration. The course agreed to that. In the video it runs on my own test server. I open Brown Bag's sign-in page with the SMART Health IT sandbox's FHIR address, sign in as a made-up test patient and approve. A good launch lands on My medicines with her medicines and allergies. Then I connect Epic's sandbox the same way, from Health records.

### Requirement 1: Working app and clear purpose

Brown Bag is for patients, and for the nurse, pharmacist or doctor who checks their medicines. A doctor, a hospital and a pharmacy each keep a medicine list, and they often don't match. The patient signs in to each health system and gets one list on their phone. Where the records disagree, they answer a plain question. At a visit, they show a QR code.

The [course starter](https://github.com/samoanGuy7/Smart-App) signed in to the SMART sandbox, asked only for the Patient record and showed one page with the patient's details. Here's what I changed, and why. See [Front end](#front-end-what-people-see) for all of it.

| <small>What I changed</small> | <small>Why</small> | <small>What it does now</small> |
| --- | --- | --- |
| <small>Reads medicines, allergies and pharmacy claims, not only the Patient</small> | <small>To add prescriptions, medicines the patient reported, allergies and pharmacy fills to the name and birth date</small> | <small>My medicines shows each medicine with where it came from</small> |
| <small>Connects a second health system, Epic's sandbox</small> | <small>More test patients with different records to test against, and most people get care in more than one place</small> | <small>The same medicine from both shows as one card, matched by RxNorm</small> |
| <small>Asks the patient when the records disagree</small> | <small>The app can't know which dose is right, and the patient usually can</small> | <small>Staff see the answer and what each record said</small> |
| <small>Locks the list on the phone</small> | <small>It's health information on a device that can be lost</small> | <small>A passkey or PIN opens it</small> |
| <small>Shares it with a QR code and a 6-digit code</small> | <small>So nobody has to copy the list onto a clipboard again</small> | <small>Staff open it in a browser and can save the summary file</small> |

### Requirement 2: FHIR data retrieval and use

Brown Bag connects to the SMART Health IT sandbox and Epic's sandbox. Both are FHIR R4 servers with made-up patients. It reads the Patient first. Then it searches for that patient's MedicationRequests and MedicationStatements, with the Medication each one points to. It also searches AllergyIntolerances and ExplanationOfBenefits, which are the pharmacy claims. Every record points back to the patient.

Prescriptions and statements become medicine cards. Brown Bag matches the same medicine across systems by RxNorm code and ingredients. Allergies show first. A claim's fill goes on its medicine's card, found by the claim's package code. See [Reads](#reads).

### Requirement 3: SMART workflow and settings

- **Launch type:** a standalone patient launch. The app starts on its own, and the server's address comes in the link that opens the sign-in page.
- **FHIR server base URL (iss):** the sandbox's FHIR address. Brown Bag reads the server's SMART configuration first, to find where to sign in and where to get a token.
- **Client ID:** each sandbox has Brown Bag's own registered Client ID. It's public and only names the app. Brown Bag is a public client, so it has no client secret. The access token is the pass for one patient's records, and it only comes at the end of sign-in.
- **Scopes:** who signed in, the patient picked at sign-in, and a long-lasting pass where the source gives one. The rest are read and search on each kind of record Brown Bag uses. A server can grant fewer, and the token response says which.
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

Start sign-in:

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

Back from sign-in:

```js
client = await FHIR.oauth2.ready();
```

See [Sign-in](#sign-in).

### Requirement 4: Accurate and understandable information

Each medicine shows once, with every source that lists it and the date each source was last updated. Where sources disagree, the patient is asked. Until they answer, staff see both sides.

Missing data never counts as an answer. Allergies that didn't load say they couldn't be loaded. "No allergies in your records" only shows when every source loaded them. A system that didn't load is named on the cards, and the medicine count is left off. Brown Bag also says it doesn't read health problems, and the backup code says what it trimmed. The staff page says Brown Bag isn't a medical device and only shows what came from the patient's connected records or what they added.

### Requirement 5: Responsible development

- **Synthetic data:** only made-up test patients on the two sandboxes, plus synthetic patients for the matching test.
- **Secrets:** there's no client secret. Access and refresh tokens are kept encrypted on the phone and only go to the server that gave them. Test logins and keys stay out of the repository, this page and the video. The app's repository is private.
- **Limitations:** it only works with test patients and two sandboxes. The public demo host keeps the locked files. It doesn't read health problems, and accessibility has only had spot checks. See [About the project](#about-the-project).

### Requirement 6: Kill the Clipboard

Instead of filling in a medicine list on a clipboard at every visit, the patient shows a QR code. It shares their name, birth date, allergies and medicines, where each came from and their answers. That's an International Patient Summary inside a SMART Health Link. It's locked on the phone and opens with a 6-digit code. Staff see the list in their browser and can save the summary file into their own system instead of typing it.

Working now are the health link, the backup code for when there's no signal, and opening it in other SMART Health Links viewers. Planned is Brown Bag's own health link host, which would delete the files when the link ends. See [The QR code](#the-qr-code).

## Questions and comments

Questions, ideas, or a mistake on this page? [Open an issue](https://github.com/BurroClurse/BrownBag-Showcase/issues). Use made-up details only, never real health information.

## Copyright

Copyright © 2026 Tyler Beattie. All rights reserved. This repository holds only this page's words, pictures and code snippets. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
