# My patient record

A patient-facing SMART on FHIR demo built with static HTML and JavaScript on GitHub Pages. It uses synthetic data from the SMART Health IT R4 sandbox.

## Launch instructions

1. Start at the [deployed sign-in page](https://yasraahmed-crypto.github.io/my-patient-summary./launch.html). The period after `my-patient-summary` is part of the path.
2. The page starts a **patient standalone launch** against the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The app supplies the settings automatically. Open the deployed sign-in page directly.
3. When prompted by the sandbox, select a synthetic patient, such as **Abdul Koepp**, and approve the requested access.
4. After approval, the sandbox redirects to [the app’s redirect page](https://yasraahmed-crypto.github.io/my-patient-summary./index.html). A successful launch shows **My patient record**, the selected patient’s demographics, recent measurements and labs, and sections for conditions, allergies, medications, and immunizations. Values and lists depend on the selected patient and the access granted.
5. To test sharing, click **Create health link** and confirm you are sharing synthetic sandbox data. Open the generated viewer URL or scan its QR code to see the **Demo patient summary**.

## Requirement 1 — Working app and clear purpose

The app helps patients read key parts of their health record in one place. The starter displayed basic demographics. This version adds a **Recent results** section with dates and units when available, lists for conditions, allergies, medication orders, and immunizations, and a SMART Health Link that opens a shareable patient summary.

## Requirement 2 — FHIR data retrieval and use

In [index.html](index.html), `client.patient.read()` reads the Patient resource for the authorized patient. The app uses the patient ID associated with that launch for its searches.

| Resource | Request and use |
| --- | --- |
| Patient | Reads the authorized Patient record and displays name, gender, birth date, and age when available. |
| Observation | Searches `Observation?patient=<id>&code=<LOINC filters>` for height, blood pressure, HDL, and LDL. A broader patient-filtered Observation search supplies measurements and labs to the shared summary. |
| Condition | Searches `Condition?patient=<id>` for the conditions list and summary. |
| AllergyIntolerance | Searches `AllergyIntolerance?patient=<id>` for allergy and intolerance records. |
| MedicationRequest | Searches `MedicationRequest?patient=<id>` for medication orders, which may include historical or stopped orders. |
| Immunization | Searches `Immunization?patient=<id>` for vaccination records. |

The searches use the selected patient's ID to retrieve resources associated with that patient. The sandbox returns search results as JSON FHIR Bundles. The app reads resources from `entry[].resource` and follows returned next-page links. For height, it selects the latest matching Observation and uses `valueQuantity` to display the measurement and unit.

## Requirement 3 — SMART workflow and settings

The app uses [FHIR Client JS 3.0.1](https://www.npmjs.com/package/fhirclient/v/3.0.1).

| Setting | Value and purpose |
| --- | --- |
| Launch type | Patient standalone. [launch.html](launch.html) starts the flow and the sandbox supplies patient context after the user selects a patient and completes authorization. |
| FHIR base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/<encoded-launch-options>/fhir`. The app builds this URL from its standalone launch settings. The SDK uses the FHIR base URL to discover the sandbox’s SMART authorization configuration and endpoints. |
| Client ID | `my_web_app`, a public identifier used with the sandbox. The app uses a public client without a client secret. The access token is a separate runtime credential used for authorized FHIR requests. |
| Redirect URI | `index.html`, resolved to `https://yasraahmed-crypto.github.io/my-patient-summary./index.html`. The authorization server must accept the exact resolved URL for this client. |

| Requested scope | Purpose |
| --- | --- |
| `launch/patient` | Requests the selected patient’s context. |
| `openid` | Requests OpenID Connect authentication. |
| `fhirUser` | Requests the signed-in user’s FHIR identity. |
| `patient/Patient.read` | Reads the selected patient’s demographics. |
| `patient/Observation.read` | Reads the patient’s observations, including measurements and labs. |
| `patient/Condition.read` | Reads the patient’s conditions. |
| `patient/AllergyIntolerance.read` | Reads the patient’s allergy and intolerance records. |
| `patient/MedicationRequest.read` | Reads the patient’s medication orders. |
| `patient/Immunization.read` | Reads the patient’s immunization records. |

The sandbox may grant a subset of the requested scopes. `FHIR.oauth2.authorize()` in `launch.html` begins authorization and redirects the browser to the sandbox. After approval, the sandbox redirects the browser back with an authorization code. `FHIR.oauth2.ready()` in `index.html` completes the code exchange for an access token and prepares the FHIR client. The client attaches the token to authorized FHIR requests, and the patient context determines whose record the app reads.

## Requirement 4 — Accurate and understandable information

The record uses plain labels and shows values with units and dates when available. An empty allergy search says **None returned**, which leaves the patient’s allergy status unknown in this view. Failed list requests show **Could not load this section**.

The recent-results display shows **Not recorded** when it cannot display a result. For blood pressure, it looks for a usable panel or separate systolic and diastolic readings with matching timestamps. Individual blood pressure observations may still appear in the shared summary because it uses a broader search.

## Requirement 5 — Responsible development

The demo uses synthetic sandbox patients. The static app uses a public client ID and has no client secret. The FHIR access token is obtained at runtime. The sharing service also returns a runtime management token for the encrypted upload. Keep tokens, passwords, and credentials out of source control, screenshots, recordings, and submission materials.

The app is read-only and reflects the records and permissions available from the sandbox. Its recent-results view displays a selected set of observations. Sharing depends on external demo services and is limited to synthetic data.

## Requirement 6 — Kill the Clipboard

After the patient confirms the record is synthetic, `createHealthLink()` builds an IPS-style FHIR document Bundle with demographics, conditions, allergy and intolerance records, medication orders, immunizations, and observations. The browser generates a key, encrypts the Bundle, and uploads the encrypted copy to the demo hosting service. The generated SMART Health Link includes the location and decryption key. The app presents it as a viewer URL and QR code.

A recipient who opens the link sees a readable **Demo patient summary**. For example, they can review dated vaccination records without asking the patient to enter them again. Anyone with the generated link can decrypt the summary. The demo supports viewing the shared record. Automated import into a clinical EHR is a future improvement.

## Repository files and hosting

- [launch.html](launch.html) starts standalone SMART authorization.
- [index.html](index.html) completes SMART authorization, displays the record, and creates the shared summary.
- [health.html](health.html) is a static hosting check.
- `.nojekyll` serves the static files as-is. For GitHub Pages, use **Settings → Pages → Deploy from a branch → main → /(root)**.
