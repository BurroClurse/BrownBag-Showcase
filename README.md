# Brown Bag

***This is a showcase page.** Brown Bag can't be used here. The app and its code are private; the Back end shows a few short snippets of it.*

**On this page:** [Front end](#front-end-what-people-see) · [Standards](#standards) · [Back end](#back-end-what-happens-behind-the-screen) · [How the health link is made](#how-the-health-link-is-made) · [The demo, step by step](#the-demo-step-by-step)

### Every pill bottle, without the bag.

<img src="assets/BrownBagLogoReadme.png" alt="Brown Bag logo" width="320">

Your doctor, your hospital and your pharmacy each keep their own list of your medicines, and the lists rarely match. Brown Bag puts them on your phone as one list, and a healthcare worker scans a QR code to see it.

**One list from many.** Brown Bag merges the lists from your health records into one. This is called medication reconciliation. The same medicine shows once when its RxNorm code (the national code for each medicine), ingredients and form match; possible duplicates stay separate and are marked for the person checking. When medication lists from different sources disagree, Brown Bag asks the patient one question at a time and flags anything still unresolved for the healthcare worker reviewing the list.

<img src="assets/readme-tour-2.gif" width="160" alt="Tour, part 2: answering a question where the records disagree, then adding an allergy.">

The name comes from the "brown bag" review pharmacists and doctors do: you put every pill bottle, vitamin and over-the-counter medicine you take in a bag and bring it in to go through together.

**Simple by design.** Made to be easy and intuitive for anyone, with nothing to learn. The technical detail below stays behind the screen.

**Share it at a visit.** Brown Bag reads your prescriptions and allergies from your health records, and your pharmacy pickups (fills) where a record has them. You can add any medicine yourself, prescription or over the counter. There are two QR codes:

- **The health link** (a SMART Health Link), which other health apps can open too. It needs signal.
- **The backup code**, which holds the locked list itself, for when your phone has no signal.

Built as a web app on SMART on FHIR R4, the [standards](#standards) for health record formats (FHIR) and app sign-in (SMART), it only works with made-up test patients for now. Brown Bag can connect to the SMART Health IT sandbox and Epic's sandbox. The loop above shows a made-up test clinic as the second source.

*So far, Brown Bag has <!-- showcase-stats -->1,967 automated tests and 193 checks by hand on Android and iPhone test phones, using 13 made-up test patients<!-- /showcase-stats -->. Next comes testing medicine reconciliation on thousands of synthetic patients, and more testing as new sources are added.*

**Is it safe?**
- The list is locked on the phone (encrypted). It opens with a passkey (Face ID, a fingerprint or the device's lock) or a PIN.
- Whoever scans the QR code also needs the 6-digit code the patient tells them.
- Brown Bag has no server of its own. The health link opens a locked copy of the list on a public demo server, which can't read it.
- It uses PKCE sign-in, passkeys that can't be phished, 256-bit AES and a Content Security Policy ([Standards](#standards)).

*Brown Bag is not a medical device and doesn't give medical advice. Go over the list with a doctor or pharmacist.*

## Front end: what people see

**The patient**
- They set a lock, a passkey or a PIN. Then they add a health record by searching for a hospital, clinic or insurer.<br><br><img src="assets/readme-tour-1.gif" width="160" align="top" alt="Tour, part 1: unlocking with the passkey, then the sandbox's records connected."><br>&nbsp;
- With no health record to connect yet, they can start the list by hand with their name and birth date. It works like any other list, and records connected later join it, so nothing is typed twice.
- If records arrive with a different name or birth date from the list, Brown Bag shows both and asks whether they're the patient's. Nothing from them is kept until the patient answers.
- **My medicines** shows allergies first, then the medicines from every source, merged. Each medicine shows where it came from, its brand name, its pharmacy pickups where the record has them, and when it was last prescribed.
- Health records lists each source with the date it was last updated. A source that can't keep the patient signed in, like Epic's sandbox, offers Sign in to update.
- They can mark a medicine As needed or Not taking, and add one of their own, which Brown Bag checks against RxNorm. One picked from Brown Bag's list and the same medicine from their records are one card, and a newer record that says another dose or that it stopped asks which is right. The saved list opens with no signal.
- Two medicines that share an ingredient, or are the same kind of medicine (two statins), each say so, with a note to ask a pharmacist or provider. Adding one asks the same first. It's a note, never advice.
- **Show my QR code** opens on the health link, with a 6-digit code to say out loud. With no signal, it shows the backup code instead. If the list changes after a health link was made, Brown Bag says the link still shows the older list.<br><br><img src="assets/readme-tour-3.gif" width="160" align="top" alt="Tour, part 3: making a new health link and its 6-digit code."><br>&nbsp;
- **Delete my data** erases one person's list, or everything on the phone, after the PIN or passkey. It tries to switch off health links and end sign-ins first, offering Try again or Delete anyway if one stays on, then says what stays elsewhere, like the demo host's locked copy.<br><br><img src="assets/readme-tour-4.gif" width="160" alt="Tour, part 4: More options, then signing out.">

**The person checking medicines**
- They scan the QR code and type the 6 digits. They see the name, birth date and allergies, then the medicines, each labeled with its source, and a last updated date for each source. Medicines in the same class are marked, by FDA class where there is one. The patient's choices come first, each with what every source's record said, then what the sources disagree on. A list started by hand says the patient typed the name and birth date.
- **Save as FHIR file** saves an International Patient Summary (IPS), a standard health record file.

[Watch the whole tour](https://burroclurse.github.io/BrownBag-Showcase/media/brownbag-tour.mp4) (1½ minutes, no sound, with a made-up test patient)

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

## Back end: what happens behind the screen

This part is technical, for developers. Everything runs in the browser. It talks only to the health system, RxNav (the National Library of Medicine's medicine lookup) and, for a health link, a public demo server.

It follows the five steps of a SMART on FHIR app that shares records with a SMART Health Link:

1. **Retrieve.** The patient signs in with SMART on FHIR, and Brown Bag reads their FHIR records. See [Sign-in](#sign-in) and [Reads](#reads).
2. **Assemble.** It builds an International Patient Summary from the list. See [The FHIR file](#the-fhir-file).
3. **Encrypt.** It locks the files on the phone with a new key. See [Storage and the lock](#storage-and-the-lock) and [The QR code](#the-qr-code).
4. **Upload.** It sends only the locked files to the health link host, which can't read them. See [The QR code](#the-qr-code).
5. **Share.** The QR code holds the link and the key; staff scan it and type the 6-digit code. See [The QR code](#the-qr-code).

#### How the health link is made

<a href="assets/showcase-health-link-make.png"><img src="assets/showcase-health-link-make.png" width="100%" alt="Sequence diagram: the patient's phone signs in, reads FHIR records, checks codes with RxNav and saves the list locked; then it assembles the IPS, encrypts two files with Web Crypto, uploads them to the health link host and shows the QR code and 6-digit code."></a>

*The patient's side in 21 steps. Tap the picture to see it full size.*

### Finding a place

The places to search come from Epic's and Oracle Health's public lists of health systems, plus Medicare and each state's Medicaid. The list is kept on the phone, so the search sends nothing and what's typed never leaves the phone. For now only two public test systems can connect, the SMART Health IT sandbox and Epic's sandbox, both with made-up patients. Epic's works only from the developer's test server.

### Sign-in

It's a SMART App Launch standalone patient launch: OAuth 2.0 with PKCE, as a public client, asking only to read. Brown Bag finds the sign-in page in the server's SMART configuration. It asks for v2 scopes where the server offers them and v1 where it doesn't. OpenID Connect says who signed in. Where a server gives a refresh token, it keeps the list current without signing in again. It's kept encrypted on the phone, and Sign out revokes it where the server allows. Epic's sandbox gives apps like this none, so an update from it means signing in again.

The sign-in page loads the SMART on FHIR client library, then starts the standalone launch with PKCE:

```html
<script src="vendor/fhir-client-3.0.1.js" integrity="sha384-KCMFUEhPpmBodyBFJ/fdPsY5TQrayEi08dDvK6gTHSvz4BVSRtn8fpbMBFg2nmCJ"></script>
```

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

The scopes it asks for, read-only, v2 or v1 as the server says:

```js
function scopes(entry, v2) {
  var start = "launch/patient openid fhirUser" + (entry.staysSignedIn ? " offline_access" : "");
  return start + Object.keys(entry.kinds).map(function (kind) {
    return " patient/" + kind + (v2 ? "." + entry.kinds[kind] : ".read");
  }).join("");
}
```

Back on the app's page, the library finishes the sign-in and hands over the client:

```js
client = await FHIR.oauth2.ready();
```

### Reads

Brown Bag runs FHIR R4 searches for the patient and their prescriptions (MedicationRequest), the medicines they report (MedicationStatement), pharmacy claims (ExplanationOfBenefit) and allergies (AllergyIntolerance), for each kind the source has. It reads every page of each. RxNav adds ingredients, package codes and brand names. Each source's records are kept as they came and compared fresh on every update. Records join the list only when their patient has the same name and birth date, or the patient says they're theirs. Until then they're held in memory, never saved. Same-class notes come from a drug class table kept on the phone, built from RxClass. Nothing is written back.

Each kind of medicine record is one FHIR search for the patient, with the Medications it points to:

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

The list, the patient's own entries and the refresh token are encrypted on the phone with AES-GCM. The key comes from the PIN through PBKDF2, or from a passkey (Face ID or a fingerprint) through the WebAuthn PRF extension and HKDF. Brown Bag keeps settings that hold no health records without encryption. A list started by hand is saved under a private ID that never leaves the phone, and moves to the patient's record when records join.

The key from the PIN, and the lock on the saved list:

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

Deleting tries to switch off health links and revoke sign-ins (OAuth 2.0 token revocation) before it erases the encrypted data.

### The QR code

The health link is a SMART Health Link: a web address and a key. Brown Bag locks two files with that key (AES-GCM, as JWE), the IPS and its own list, and puts them on a public demo host. The host asks for the 6-digit code first and never gets the key. Staff can open the files until 11:59 PM the day after the link is made, or until it's switched off. It's for sandbox patients only. The phone keeps a short hash of what each link holds, so it can tell the patient when the list has changed since.

Each file is locked as a JWE with a new 256-bit key, then uploaded with the host's management token:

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

The QR code holds the link: the file list's address, the key, the end time and the P flag (it needs the 6-digit code), after shlink:/ in Base64URL:

```js
export function payloadFor(link) {
  return { url: link.url, key: link.key, exp: link.exp, flag: "P", label: LABEL, v: 1 };
}

export function linkText(baseUrl, payload) {
  return baseUrl + "share.html#" + PREFIX + toBase64Url(asciiBytes(JSON.stringify(payload)));
}
```

On the staff side, the page sends the 6-digit code to the host, gets the list of locked files, and unlocks each one in the browser with the key from the link:

```js
var response = await ask(fetchFn, payload.url, {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({ recipient: RECIPIENT, passcode: passcode }),
  signal: signal
});
```

<a href="assets/showcase-health-link-staff.png"><img src="assets/showcase-health-link-staff.png" width="100%" alt="Sequence diagram: staff scan the QR code, type the 6 digits, the staff page asks the host for the manifest, fetches the two locked files and decrypts them in the browser, then draws the medicine list."></a>

*The staff side in 12 steps. Tap the picture to see it full size.*

The backup code holds a trimmed FHIR Bundle of the patient, their medicines and their allergies. To fit, it may drop some codes, class notes and dates, and says so; the health link has everything. A very long list may not fit at all. It's compressed and encrypted with a key made from the 6-digit code, then carried after the # in a link, the part a browser never sends to a server. So it works with no signal.

### The FHIR file

**Save as FHIR file** makes an IPS 2.0.1 document in the browser. Made-up sample files passed HL7's validator with no errors. Its outline shows the Composition, which comes first. After it come the Patient, a Device named "Brown Bag", and each record the sections point to.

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

The Composition, built on the phone:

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

## The demo, step by step

*A 5–8 minute demo, presented from this page, top to bottom.*

| Time | Scroll to | Cover |
| --- | --- | --- |
| 0:00–1:00 | [The top](#brown-bag) | The problem and who it's for |
| 1:00–3:00 | [Front end](#front-end-what-people-see) and its loops | The patient's side, then the person checking |
| 3:00–5:30 | [Back end](#back-end-what-happens-behind-the-screen): the five steps, the diagram, the parts | How it works, with the table below |
| 5:30–7:30 | [The five questions](#the-five-questions) | Choices, challenges, limits, what's next |
| 7:30–8:00 | | One line to close, then questions |

**In one breath:** Brown Bag **retrieves** the patient's records at sign-in and keeps the list on the phone. Show my QR code **assembles** an IPS, **encrypts** it on the phone, **uploads** only the locked file to a host that can't read it, and **shares** a link and QR code that hold the file's address and the key.

| Step | Show | Say | Key words |
| --- | --- | --- | --- |
| 1. Retrieve | Add a health record ▸ SMART sandbox, then My medicines | A SMART standalone launch: the discovery document, sign-in with PKCE and read-only scopes, then FHIR reads with the token. Records are read at sign-in, not when the link is made. | standalone launch, PKCE (S256), public client, scopes, access token, patient context, refresh token |
| 2. Assemble | Show my QR code ▸ See what's inside | The IPS is a document Bundle: Composition first, LOINC sections, RxNorm codes. A second file holds Brown Bag's own list. | resource, Bundle, IPS, Composition, LOINC, RxNorm, US Core |
| 3. Encrypt | "Making your health link" | A new 256-bit key for every link locks each file as a JWE, with the browser's Web Crypto. The key never goes to the host. | Web Crypto, AES-GCM, JWE |
| 4. Upload | "Making your health link" | Two locked files go to the demo host, with the 6-digit code and an end time. The host returns a management token, kept to switch the link off. | management token, passcode, end time |
| 5. Share | The QR code, "Works until 11:59 PM tomorrow" and the 6 digits | The link is the manifest address, key, end time and P flag, in Base64URL after shlink:/. The key sits after the #, so no server sees it. | SMART Health Link, manifest, P flag, Base64URL |

#### The five questions

**What problem does it solve, and for whom?** Medicine lists from the doctor, hospital and pharmacy rarely match. Brown Bag merges them on the patient's phone, for the patient and for the nurse, pharmacist or doctor checking their medicines.

**How does it work?** SMART on FHIR sign-in and reads, RxNorm matching, one question at a time where records disagree, then a SMART Health Link locked on the phone. The five steps are in the table above.

**Why these choices?**
- No server of its own: health records stay on the phone.
- Read-only scopes, PKCE, a public client: least privilege, no secret to leak.
- The key after the #, a 6-digit code and an end time: the host never sees the list, and a photo of the QR code isn't enough.
- Two QR codes: one any SMART Health Links viewer opens, one that works with no signal.
- The IPS and the browser's own Web Crypto: a standard file, and no extra library to trust.

**What was hard?**
- One medicine, many codes: RxNav turns them into RxNorm, and the patient settles the rest.
- Epic's sandbox gives no refresh token, and sign-in meant unlocking twice: a sign-in pop-up fixed that.
- Fitting a list in a QR code: the backup code trims and says so.
- A shared sandbox where test patients vanish: the app says the records weren't found.

**Limits and what's next?** Made-up test patients, two sandboxes and a demo host only; no health problems read; accessibility spot checks only. Next: matching tested on thousands of synthetic patients, Brown Bag's own link host, real health systems, a phone app.

**Tools and AI?** The SMART on FHIR client library, a QR code library and NLM's RxNav. Built with an AI coding assistant, checked with the tests and hand checks above, HL7's validator and a log of every decision.

**Against the course diagram:** records are read earlier; Web Crypto replaces the jose library; the upload happens twice, once per file; and with no U flag, viewers ask for the manifest.

**If they ask**
- **What does the host see?** Locked files, the 6-digit code and the end time. Never the key.
- **Why 6 digits?** A photo of the QR code isn't enough. Five wrong tries switch the link off.
- **When does it stop?** At 11:59 PM tomorrow, or sooner with Stop sharing, a new link, Sign out or Delete my data.
- **No signal?** The backup code: a trimmed copy of the list, locked with the same 6 digits.
- **Other apps?** It follows the SMART Health Links spec, so other viewers open it too.
- **The list changed?** The host can't swap files, so Brown Bag says the link shows the older list until a new one is made.
- **Real patients?** Not yet: test patients and a demo host only. Real patients need Brown Bag's own link host, identity checks and outside reviews.

<details>
<summary><b>Key words in plain terms</b></summary>

- **Discovery document:** the settings a SMART server publishes; the app reads it first, to find where to sign in.
- **Standalone launch:** the app starts on its own, outside the health system's records, and the patient signs in.
- **PKCE (S256):** the app sends only a hash of a secret at sign-in, then proves it has the secret to get the token. A stolen sign-in code is useless.
- **Scope:** a permission asked for at sign-in. Brown Bag's are read and search only.
- **Access token:** the pass sent with each request. **Patient context:** the patient ID that comes with it.
- **Refresh token:** gets a new access token without signing in again.
- **Resource and Bundle:** a resource is one kind of record, like MedicationRequest; a Bundle groups them.
- **US Core and USCDI:** USCDI lists the data health systems must share; US Core says how it looks in FHIR.
- **Code system:** a standard list of codes, like RxNorm for medicines and LOINC for sections.
- **IPS:** a short summary for any new care setting; medicines, allergies and problems are required.
- **JWE:** a standard wrapper for encrypted data, here AES-GCM with a 256-bit key.
- **Base64URL:** data written with only letters, digits, hyphens and underscores, safe in a web address.
- **Manifest:** what the staff's browser asks for, with the 6 digits, to get the locked files.

Most of these come from the [SMART on FHIR Interactive Lab](https://burroclurse.github.io/SMART-on-FHIR-Interactive-Lab/).

</details>

## Copyright

Copyright © 2026 Tyler Beattie. All rights reserved. This repository holds only this page's words and pictures, and the short snippets of Brown Bag's code on this page. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
