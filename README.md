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

For developers. Everything runs in the browser, talking only to the health system, RxNav (NLM's medicine lookup) and a public demo host for health links. It follows the five SMART Health Link steps:

1. **Retrieve:** SMART on FHIR sign-in, then FHIR reads ([Sign-in](#sign-in), [Reads](#reads)).
2. **Assemble:** an International Patient Summary ([The FHIR file](#the-fhir-file)).
3. **Encrypt:** locked on the phone with a new key ([Storage and the lock](#storage-and-the-lock), [The QR code](#the-qr-code)).
4. **Upload:** only the locked files go to a host that can't read them ([The QR code](#the-qr-code)).
5. **Share:** the QR code holds the link and key; staff add the 6-digit code ([The QR code](#the-qr-code)).

#### How the health link is made

<a href="assets/showcase-health-link-make.png"><img src="assets/showcase-health-link-make.png" width="100%" alt="Sequence diagram: the patient's phone signs in, reads FHIR records, checks codes with RxNav and saves the list locked; then it assembles the IPS, encrypts two files with Web Crypto, uploads them to the health link host and shows the QR code and 6-digit code."></a>

*The patient's side. Tap to enlarge.*

### Finding a place

The search list (Epic's and Oracle Health's public lists, Medicare and each state's Medicaid) lives on the phone, so nothing typed leaves it. Only two test systems connect for now: the SMART Health IT sandbox and Epic's sandbox.

### Sign-in

A SMART standalone patient launch: OAuth 2.0 with PKCE, a public client, read-only scopes (v2 where offered, else v1), found through the server's SMART configuration. OpenID Connect says who signed in. A refresh token, where given, is stored encrypted and revoked on Sign out; Epic's sandbox gives none, so updating from it means signing in again.

The client library, then the launch:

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

The scopes:

```js
function scopes(entry, v2) {
  var start = "launch/patient openid fhirUser" + (entry.staysSignedIn ? " offline_access" : "");
  return start + Object.keys(entry.kinds).map(function (kind) {
    return " patient/" + kind + (v2 ? "." + entry.kinds[kind] : ".read");
  }).join("");
}
```

Back on the app's page:

```js
client = await FHIR.oauth2.ready();
```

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

A SMART Health Link: an address and a key. Two files, the IPS and Brown Bag's own list, are locked as JWE and put on a public demo host, which asks for the 6-digit code and never gets the key. It works until 11:59 PM the next day or until switched off.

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

<a href="assets/showcase-health-link-staff.png"><img src="assets/showcase-health-link-staff.png" width="100%" alt="Sequence diagram: staff scan the QR code, type the 6 digits, the staff page asks the host for the manifest, fetches the two locked files and decrypts them in the browser, then draws the medicine list."></a>

*The staff side. Tap to enlarge.*

The backup code carries a trimmed FHIR Bundle itself, compressed and locked with the 6-digit code, so it works with no signal. It says what it trimmed.

### The FHIR file

**Save as FHIR file** makes an IPS 2.0.1 document; sample files pass HL7's validator. The Composition comes first, then the Patient, a "Brown Bag" Device and the records:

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

## The demo, step by step

*5–8 minutes, top to bottom.*

| Time | Scroll to | Cover |
| --- | --- | --- |
| 0:00–1:00 | [The top](#brown-bag) | The problem and who it's for |
| 1:00–3:00 | [Front end](#front-end-what-people-see) and its loops | The patient's side, then the person checking |
| 3:00–5:30 | [Back end](#back-end-what-happens-behind-the-screen) | How it works, with the table below |
| 5:30–7:30 | [The five questions](#the-five-questions) | Choices, challenges, limits, what's next |
| 7:30–8:00 | | One line to close, then questions |

**In one breath:** Brown Bag **retrieves** records at sign-in. Show my QR code **assembles** an IPS, **encrypts** it on the phone, **uploads** the locked file to a host that can't read it, and **shares** a QR code holding the address and key.

| Step | Show | Say | Key words |
| --- | --- | --- | --- |
| 1. Retrieve | Add a health record ▸ SMART sandbox, then My medicines | Standalone launch: discovery document, PKCE, read-only scopes, FHIR reads. Read at sign-in, not at link time. | standalone launch, PKCE (S256), public client, scopes, access token, patient context, refresh token |
| 2. Assemble | Show my QR code ▸ See what's inside | A document Bundle: Composition, LOINC sections, RxNorm codes. Plus Brown Bag's own list. | resource, Bundle, IPS, Composition, LOINC, RxNorm, US Core |
| 3. Encrypt | "Making your health link" | A new 256-bit key per link; each file a JWE via Web Crypto. The key never leaves. | Web Crypto, AES-GCM, JWE |
| 4. Upload | "Making your health link" | Two locked files, the 6-digit code and an end time; a management token comes back to switch it off. | management token, passcode, end time |
| 5. Share | The QR code and the 6 digits | Manifest address, key, end time, P flag, in Base64URL after shlink:/. The key sits after the #. | SMART Health Link, manifest, P flag, Base64URL |

#### The five questions

**What problem, for whom?** Medicine lists from the doctor, hospital and pharmacy rarely match. Brown Bag merges them on the patient's phone, for the patient and whoever checks their medicines.

**How does it work?** The five steps above, plus RxNorm matching and one question at a time where records disagree.

**Why these choices?**
- No server: records stay on the phone.
- Read-only scopes, PKCE, public client: least privilege, no secret.
- Key after the #, a 6-digit code, an end time: the host can't read it, and a photo isn't enough.
- Two QR codes: one for any viewer, one for no signal.
- IPS and Web Crypto: a standard file, no extra library.

**What was hard?**
- One medicine, many codes: RxNav maps to RxNorm; the patient settles the rest.
- Epic's sign-in meant unlocking twice: a sign-in pop-up fixed it.
- Fitting a list in a QR code: the backup code trims, and says so.
- Test patients vanish from the shared sandbox: the app says so.

**Limits and next?** Test patients, two sandboxes and a demo host only; no health problems; accessibility spot-checked. Next: matching tested on thousands of synthetic patients, its own link host, real health systems, a phone app.

**Tools and AI?** The SMART client library, a QR library, RxNav, and an AI coding assistant, checked by the tests above, HL7's validator and a decision log.

**Against the course diagram:** records read earlier; Web Crypto, not jose; two uploads; no U flag, so viewers use the manifest.

**If they ask**
- **What does the host see?** Locked files, the code and the end time. Never the key.
- **Why 6 digits?** A photo of the QR isn't enough; five wrong tries end the link.
- **When does it stop?** 11:59 PM tomorrow, or on Stop sharing, a new link, Sign out or Delete my data.
- **Other apps?** Any SMART Health Links viewer opens it.
- **The list changed?** The host can't swap files, so Brown Bag says the link is older.
- **Real patients?** Not yet: that needs its own link host, identity checks and outside reviews.

<details>
<summary><b>Key words in plain terms</b></summary>

- **Discovery document:** where a SMART server says to sign in.
- **Standalone launch:** the app starts on its own and the patient signs in.
- **PKCE (S256):** a hashed secret that makes a stolen sign-in code useless.
- **Scope:** a permission; Brown Bag's are read and search only.
- **Access token / patient context:** the pass for each request, and whose records.
- **Refresh token:** a new access token without signing in.
- **Resource / Bundle:** one kind of record; a group of them.
- **US Core / USCDI:** how shared US data looks in FHIR; the list that must be shared.
- **Code system:** standard codes, like RxNorm (medicines) and LOINC (sections).
- **IPS:** a short patient summary for any care setting.
- **JWE:** a standard encrypted wrapper.
- **Base64URL:** text safe in a web address.
- **Manifest:** the list of locked files staff get with the code.

Most of these come from the [SMART on FHIR Interactive Lab](https://burroclurse.github.io/SMART-on-FHIR-Interactive-Lab/).

</details>

## Copyright

Copyright © 2026 Tyler Beattie. All rights reserved. This repository holds only this page's words, pictures and code snippets. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
