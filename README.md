# My Health Summary

**Skip the clipboard at a walk-in clinic or new doctor.** A patient-facing SMART on FHIR app that pulls your health record from your provider, lets you choose what to share, and turns it into a QR code the clinic can scan.

**Live app:** https://meganmywu.github.io/my-health-summary-app/launch.html

Built by meganmywu for HL7 **Break the Code** (Fall 2026), starting from the course starter app [samoanGuy7/Smart-App](https://github.com/samoanGuy7/Smart-App). All patient data is synthetic.

## 🌟 Highlights

- **Your record, not a blank form.** Reads allergies, medications, conditions, immunizations and recent results from a FHIR server after SMART sign-in.
- **You choose what the clinic sees.** Every item and every section has an on/off switch. Current items are on, past items stay private unless you switch them on.
- **Honest about missing data.** "No allergy records found" is never shown as "no allergies."
- **One scan at the front desk.** Builds an International Patient Summary (IPS), encrypts it, and shares it as a SMART Health Link with a full-screen QR pass.
- **Phone first**, with a calm lilac design and the Plus Jakarta Sans typeface.

## 📸 Screenshots

Taken on an iPhone with a synthetic sandbox patient.

<table>
  <tr>
    <td align="center" valign="top" width="25%"><img src="docs/screenshots/home.png" alt="Home screen: 'Skip the clipboard', with a short explanation and a Sign in button" width="190"><br><sub>1. Home</sub></td>
    <td align="center" valign="top" width="25%"><img src="docs/screenshots/sign-in.png" alt="Sign-in page: step 1 choose your clinic (SMART Health IT sandbox), step 2 continue to your patient portal" width="190"><br><sub>2. Choose clinic, sign in</sub></td>
    <td align="center" valign="top" width="25%"><img src="docs/screenshots/summary.png" alt="Summary: a rose allergies card with a high-risk sulfa allergy, medications with on/off switches, and a bar reading 41 items selected, Create link" width="190"><br><sub>3. Choose what to share</sub></td>
    <td align="center" valign="top" width="25%"><img src="docs/screenshots/qr-pass.png" alt="Front-desk pass: name, birth date, a large QR code, 'Show this to the front desk', and Copy link, Open link, Done buttons" width="190"><br><sub>4. Show at the front desk</sub></td>
  </tr>
</table>

<img src="docs/screenshots/clinic-view.png" alt="What the clinic sees in the SMART Health Link viewer: the International Patient Summary with tables for allergies, medications, active problems, immunizations and laboratory results" width="760">

*5. What the clinic sees after scanning: the International Patient Summary in the SMART Health Link viewer, containing only the items the patient left on.*

## 🚀 Launch instructions (for reviewers)

| Setting | Value |
| --- | --- |
| First URL to open | https://meganmywu.github.io/my-health-summary-app/launch.html |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`), synthetic patients |
| Launch mode | Patient **standalone** launch (the app starts on its own, not from inside an EHR) |
| Client ID | `my_web_app` (public client, no secret, nothing to enter) |
| Other settings | None. Everything is configured in `launch.html`. |

**Steps**

1. Open the first URL above. You'll see **Sign in** with two steps.
2. Fastest route: in the **Demo only** box, click **Elvina Lemke**. This skips the sandbox's patient-picker page.
   - Or, to see the full flow, click **Continue to sign-in**, choose any patient from the sandbox's **Patient Login** list (any password works), and click **Login**.
3. On the sandbox's **Authorize App Launch** screen, review the permissions and click **Approve**.
4. You return to the app. **A successful launch shows** a profile card with the patient's name and birth date, then cards for Allergies, Medications, Health conditions, Immunizations and Recent results, each with switches, and a bar at the bottom reading "N items selected · Create link".
5. Switch a few items off, then click **Create link**. A full-screen QR pass opens.
6. Click **Open link** (or scan the QR code with a phone) to see what the clinic receives: the International Patient Summary in the SMART Health Link viewer, containing only the items you left on.

To see how the app handles missing information, sign in as **Delbert Jaskolski** instead. He has no allergy records.

If the app looks out of date, do a hard refresh (Ctrl+Shift+R, or Cmd+Shift+R on Mac).

---

## Requirement 1: Working app and clear purpose

**Who it's for:** patients visiting a clinician who doesn't have their records, such as a walk-in clinic, urgent care or a new family doctor.

**Problem:** patients are handed a clipboard and asked to recall their allergies, medications and conditions from memory, even though that information already exists electronically. This is what the CMS *Kill the Clipboard* initiative aims to fix.

**What the user can do:**

1. Sign in with their provider's patient portal (SMART standalone launch).
2. Review their summary: allergies first, then medications, conditions, immunizations and recent results.
3. Choose exactly what to share, item by item or a whole section at once.
4. Create a link and show a QR code at the front desk, or copy or open the link.

**What changed from the starter app:** the starter app read the five resource types, listed them, and could make a SMART Health Link of everything. This version adds:

| Area | Change |
| --- | --- |
| Choose what to share | A switch on every item and on every section. Only switched-on items go into the IPS and the link. |
| Current vs past | Active allergies, current medications and active conditions are on. Stopped, resolved and inactive records sit under "Show past", off. |
| Results | Only the latest reading of each test. Results from the last 12 months are on; older ones are listed but off. |
| Missing data | Three distinct states (permission not granted, request failed, nothing found), all worded so they never imply "none". |
| Readability | Repeats grouped ("Flu shot: 10 doses, latest 4 Dec 2020"), long lab names shortened, blood pressure shown as 124/74 mmHg, dates as "3 Dec 2026", dose instructions shown. |
| Sharing | Full-screen front-desk QR pass, Copy link and Open link, and a clear "Link ready" state that resets if the patient changes their choices. |
| Sign-in | A two-step page: choose your clinic (which sets the FHIR server), then sign in on the clinic's own page. |
| Design | New phone-first design shared across pages (`styles.css`). |

## Requirement 2: FHIR data retrieval and use

**Sandbox:** the SMART Health IT R4 sandbox. The app's FHIR base URL (`iss`) is a `launch.smarthealthit.org/v/r4/sim/.../fhir` address that fronts the R4 test server with synthetic, Synthea-generated patients.

**Resources requested** (all in `index.html`, function `loadSummary`):

| Resource | Request | Used for |
| --- | --- | --- |
| Patient | `client.patient.read()` | Name, birth date, age and sex on the profile card and QR pass |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&_count=100` | Allergies card: name, drug/food type, reaction, severity, "High risk" if `criticality` is high |
| MedicationRequest | `MedicationRequest?patient={id}&_count=100` | Medications: current if `status` is active or on-hold, otherwise past. Shows dose instructions and date prescribed |
| Condition | `Condition?patient={id}&_count=100` | Health conditions: current if `clinicalStatus` is active, recurrence or relapse, otherwise past |
| Immunization | `Immunization?patient={id}&_count=100` | Immunizations, grouped by vaccine with dose count and latest date |
| Observation | `Observation?patient={id}&_sort=-date&_count=200` | Recent results: newest first, latest reading per test. Blood pressure is read from its two `component` values |

**How they relate:** every clinical resource points back to the same patient through its `patient` or `subject` reference. The patient ID comes from the SMART launch context (`client.patient.id`), so every search is limited to the signed-in patient. The app requests up to 5 pages per section (Observations: the newest 200).

**How the responses are used:** each resource is turned into a display item (title, detail line, current or past, on or off). When the patient creates a link, the switched-on resources are placed, unchanged, into an IPS document Bundle: a `Composition` with Allergies, Medications and Problems sections (always present, as the IPS requires), plus Immunizations and Results when shared.

## Requirement 3: SMART workflow and settings

The app uses the [fhirclient.js](https://github.com/smart-on-fhir/client-js) library (v3.0.1).

| Component | This app |
| --- | --- |
| **Launch type** | Patient **standalone** launch. The app starts at `launch.html`, outside any EHR. The server information comes from the clinic the patient picks in step 1, and patient context comes from the sign-in (`launch/patient` scope). |
| **FHIR server base URL (`iss`)** | Built by `sandboxIss()` in `launch.html`: `https://launch.smarthealthit.org/v/r4/sim/<launch options>/fhir`. The encoded options say "patient standalone launch", and, for the demo buttons, which sample patient to use. fhirclient reads `<iss>/.well-known/smart-configuration` to discover the authorization and token endpoints. |
| **Client ID** | `my_web_app`. It identifies **which app** is asking. It's public and not a secret. A client secret would prove the app's identity (this public browser app has none, and uses PKCE instead), and an access token is the short-lived permission the server issues *after* approval. |
| **Scopes** | `launch/patient`: pick a patient during sign-in. `openid fhirUser`: identify the signed-in user. `patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, `patient/Observation.read`: read each type, for that patient only. All read-only, because the app never changes the record. The server can grant fewer scopes than requested; the app checks the granted scopes in the token response and shows "This app wasn't given permission…" for any missing type. |
| **Redirect URI** | `index.html`, which fhirclient expands to `https://meganmywu.github.io/my-health-summary-app/index.html`. The browser returns here with the authorization code. It must match the app's registered redirect URI, so an attacker can't have codes sent to their own site (the sandbox accepts any). |
| **Starting authorization** | `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })` in `launch.html`, function `startSignIn`. It discovers the endpoints, creates a PKCE challenge (S256), and redirects the browser to the sandbox's authorization endpoint. |
| **Completing authorization** | `FHIR.oauth2.ready()` at the top of `index.html`. It reads the `code` and `state` from the URL, checks the state, sends the code and PKCE verifier to the token endpoint, receives the access token and patient ID, and returns a `client`. |

**The whole flow:** `launch.html` → sandbox sign-in and **Approve** → redirect to `index.html?code=…&state=…` → `ready()` exchanges the code for an access token → `client.request(...)` sends FHIR requests with `Authorization: Bearer <token>` → the patient's data is displayed.

## Requirement 4: Accurate and understandable information

**Presentation:** one card per section, allergies first (in rose so they stand out), with plain dates, grouped repeats, shortened test names and dose instructions. The shared summary keeps the original, full FHIR resources; only the on-screen labels are simplified.

**Missing or unavailable data.** Each section ends in one of three states, and none of them is shown as "none":

| Situation | What the patient sees |
| --- | --- |
| Server didn't grant the scope | "This app wasn't given permission to read your allergies. That doesn't mean you have none…" |
| Request failed | "Your allergies couldn't be loaded right now. That doesn't mean you have none…" |
| Request worked, no records | "No allergy records were found in your health record. This doesn't confirm you have none…" |

The shared IPS carries the same distinction using FHIR `emptyReason` codes: `unavailable` ("no records were found… does not confirm there are none") versus `withheld` ("the patient chose not to share this section"). Every section also carries a plain-language narrative (`section.text`), so in the viewer **Show narrative** on an empty section reads, for example, "No records were found in the patient's record. This does not confirm there are none."

**Limitations of what's displayed:**

- Results show only the latest reading of each test, from the newest 200 observations.
- The sandbox's results almost never include normal ranges or high/low flags, and the app doesn't read them, so it never labels results as normal or abnormal.
- Medication "current" relies on the prescription's `status`; it can't confirm the patient is actually taking it.
- Shortened test names are for display only and could occasionally drop useful detail.

## Requirement 5: Responsible development

**Synthetic data:** every patient comes from the SMART Health IT sandbox's synthetic data set. No real patient data is used anywhere, including screenshots and the demo video.

**Secret protection:**

- The app is a **public client**: there is no client secret to leak. PKCE protects the code exchange instead.
- Access tokens exist only in the browser's `sessionStorage` (managed by fhirclient), are never logged or written to the repository, and are cleared on **Sign out**.
- The repository contains only static HTML, CSS and JavaScript with public configuration (client ID, sandbox URL). No keys, passwords or tokens.
- Each SMART Health Link uses a fresh random 256-bit key generated in the browser. The key travels only inside the link itself, so the hosting server stores only ciphertext.

**Limitations:**

- The encrypted summary is uploaded to the **public SHL demo server** (`api.vaxx.link`). That's fine for synthetic data but not for real use; a real deployment would host its own server.
- Links can't yet be revoked, expired or protected by a passcode. A link already shown to someone keeps working after the patient changes their choices.
- Only one FHIR server (the sandbox) is offered; a real app would list providers from an endpoint directory.
- The app can't tell which conditions are sensitive (for example pregnancy or mental health). Active ones are switched on, so the patient must review before sharing.
- Read-only: the app doesn't receive anything back from the clinic after the visit.

## Requirement 6: Patient-facing Kill the Clipboard feature

**What it shares:** an International Patient Summary containing only what the patient switched on: allergies, medications, conditions, immunizations and recent results, plus their Patient resource (name and birth date).

**How it works** (`createHealthLink` and `ipsBundle` in `index.html`):

1. **Retrieve:** read the patient's records from the FHIR server after SMART sign-in.
2. **Choose:** the patient switches items on or off.
3. **Assemble:** build an IPS document Bundle from the switched-on resources, with `emptyReason` on any empty required section.
4. **Encrypt:** encrypt the Bundle as a JWE (A256GCM) with a new random key.
5. **Upload:** store the encrypted file on the SHL demo server.
6. **Share:** build a `shlink:/` SMART Health Link (server URL and key) and show it as a QR code, with Copy link and Open link.

**What the recipient opens:** the [SMART Health Link viewer](https://viewer.tcpdev.org/), which downloads and decrypts the file and shows the summary as tables for Patient, Allergies, Medication, Active Problems, Immunizations and Laboratory Results, with Save to PDF and Save to FHIR.

**How it reduces repeated data entry:** instead of rewriting allergies and medications from memory on every clinic's form, the patient shows one QR code. The clinic receives coded, structured FHIR data (with SNOMED, RxNorm and LOINC codes where the source has them) that compatible software can import with **Save to FHIR**, instead of retyping handwriting.

**Works now:** sign-in, choosing what to share, IPS assembly, encryption, hosting, QR pass, copy and open link, and viewing in the SHL viewer.

**Planned improvements:**

- Passcode-protected and expiring links, and a "stop sharing" button (the SHL spec supports passcodes and expiry).
- Hosting the encrypted file on the app's own server instead of the public demo server.
- Choosing from multiple providers, and combining records from more than one.
- Letting the patient flag items as "no longer taking" or "please check" before the visit.
- Receiving a visit summary back from the clinic.

---

## 📁 Files

| File | Purpose |
| --- | --- |
| `launch.html` | Sign-in page. Choose a clinic, then `FHIR.oauth2.authorize()`. Demo patient shortcuts. |
| `index.html` | Redirect target and the app. `FHIR.oauth2.ready()`, FHIR requests, summary, sharing, IPS and SMART Health Link. |
| `styles.css` | Shared design for both pages. |
| `health.html` | Static hosting check. |
| `.nojekyll` | Serves files as-is on GitHub Pages. |
| `docs/screenshots/` | Screenshots used in this README (synthetic patient). |
| `launch/`, `prompts/` | From the starter app. Not used by this version. |

**Run your own copy:** fork the repository, then in **Settings → Pages** choose **Deploy from a branch**, **main**, **/(root)**. No build step and no backend. Open `https://<your-username>.github.io/<repo>/launch.html`.

## 📚 Standards used

[SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) · [CMS Kill the Clipboard guide](https://www.cms.gov/initiatives/health-technology-ecosystem/overview/health-tech-ecosystem-categories/provider-kill-clipboard-guide)
