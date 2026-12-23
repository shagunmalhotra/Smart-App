# MedSync

**All your medicines, in one list.**

MedSync is a patient-facing SMART on FHIR app for people who see several doctors and take several medicines. It pulls the patient's medicines, allergies, weight and height from their clinic's FHIR server. It turns that record into a simple daily routine, lets the patient flag anything that looks wrong, and lets them share an up-to-date list with any doctor through a QR code that expires after 30 minutes.

All data is synthetic. It comes from the SMART Health IT R4 sandbox. This is a demo and not medical advice.

- **Live app:** https://shagunmalhotra.github.io/Smart-App/
- **Repository:** https://github.com/shagunmalhotra/Smart-App

## The problem

Patients who see a family doctor, specialists and a hospital often end up with medicine lists that don't match. Each doctor sees only part of the picture, and the patient is asked to remember everything at every visit. Older patients with many prescriptions carry the most risk, for example a weekly medicine taken daily by mistake, or a stopped medicine that's still being taken.

MedSync gives the patient one list from their clinic's record. It also lets them report mismatches back to the clinic and hand an accurate list to a new doctor in seconds.

## Designed as a phone app

MedSync is designed as a mobile app for patients. It has:

- a phone-sized layout,
- large tap targets,
- an adjustable text size (the **A A** button),
- plain language,
- bottom tab navigation like a native app.

For this project it's built and hosted as a SMART on FHIR web app, so it can be launched from a link and tested against the SMART sandbox. In a real rollout it would be packaged as an iOS and Android app, which is easier than a browser for older patients to open.

## How to launch and test it

**Where to start:** open https://shagunmalhotra.github.io/Smart-App/ on a phone, or in a desktop browser narrowed to phone width. Use a private or incognito window so no earlier sign-in is reused.

**FHIR server:** SMART Health IT R4 sandbox (https://launch.smarthealthit.org/).

**Launch type:** standalone patient launch. The patient opens the app directly instead of from inside an EHR.

**Test patient:** Miley Reconcyrus (synthetic), FHIR id `brownbag-recon-miley`.

**Steps:**

1. On the welcome screen, tap **Scan my clinic's QR code**.
2. Tap **Simulate scanning the clinic's code**. In real life, the clinic would show this code at the patient's visit. The app shows **"We found your clinic!"** Tap **Continue**.
3. The setup code **MED-4821** is already filled in from the scanned QR code. Tap **Text me a code**.
4. Enter the demo one-time code **123456** and continue.
5. MedSync starts the real SMART sign-in with the sandbox. The sandbox approves the requested scopes and sends the patient back to the app.

**What success looks like:** the Home screen greets **Miley** and shows "Connected to SMART Demo Clinic". It also shows the day's medicines grouped by time of day, with a progress ring.

**Other pages:**

- `health.html` is a simple check that the site is being served.
- `launch.html` at the repository root is a direct developer launch that skips the clinic setup screens.

## What the app does

**Home (today's medicines)**

- Medicines are grouped into Morning, Midday, Evening, Bedtime, "Once today" and "Only when needed". The grouping comes from the prescription's timing: `timing.repeat.when`, `timeOfDay`, `timing.code` (BID, TID, QID, QHS), or frequency and period.
- "Every 8 hours" is read as 3 times a day.
- Weekly medicines, such as methotrexate, go in a separate **"Once a week – NOT every day"** group. Taking methotrexate daily instead of weekly is a well-known, dangerous medication error.
- Medicines given in hospital are left off the home lists, because the patient doesn't take them at home. The app treats a medicine as given in hospital if it's marked `inpatient` or given by IV or injection.
- The patient ticks each dose after taking it, and the progress ring updates.
- A notice shows any new or stopped medicines from the last 90 days.

**Medicines**

- Each medicine shows how to take it in plain words, for example "1 tablet, twice a day". Meal timing ("with meals", "before meals") is shown only when the prescription includes it.
- **Learn more** shows only information from the clinic's record: what it's for, how to take it, who prescribed it, refills, and notes from the clinic. MedSync never adds outside drug information, so everything the patient reads is clinician-approved.
- **Something wrong?** lets the patient report that they stopped a medicine, take it differently, or that it isn't theirs.

**My info**

- Shows name, date of birth, weight, height and allergies.
- **Fix it** and **Add allergy** save corrections for the clinic to review. The app never changes the clinic's record.

**Share with a doctor**

- Creates a **SMART Health Link** QR code with the patient's medicines, allergies, weight and any corrections they reported.
- The link is encrypted and **stops working after 30 minutes**. A countdown shows how long is left.
- Another doctor scans it with a phone camera and sees the list in the SMART Health Link viewer, with no account or portal needed.

## How SMART on FHIR is used

The app uses the [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) framework through the `fhirclient.js` library (version 3.0.1).

**Launch type:** standalone patient launch, started from `launch/launch.html`.

**iss (the FHIR server):**

- The app builds the sandbox's FHIR base URL from the clinic QR code's server address.
- `fhirclient.js` reads the server's `.well-known/smart-configuration` file to find the authorization and token endpoints. This step is called discovery.

**Client ID:**

- The client ID is `my_web_app`. It's a public identifier, not a secret.
- MedSync is a public client running in the browser, so it has no client secret. It uses PKCE to protect the authorization code exchange instead.
- No passwords, secrets or tokens are stored in the code.

**Scopes (least privilege; MedSync only reads):**

- `launch/patient` asks the server to choose a patient context.
- `openid fhirUser` returns an ID token identifying the signed-in user.
- `patient/Patient.read` reads name and date of birth.
- `patient/MedicationRequest.read` reads the medicine list.
- `patient/AllergyIntolerance.read` reads allergies.
- `patient/Observation.read` reads weight (LOINC 29463-7) and height (LOINC 8302-2).

**Redirect URI:** `index.html` (https://shagunmalhotra.github.io/Smart-App/index.html), where the server sends the patient back with an authorization code.

**`FHIR.oauth2.authorize()`:** called in `launch/launch.html`. It sends the patient to the sandbox's authorization endpoint with the client ID, scopes, redirect URI, state and PKCE challenge.

**`FHIR.oauth2.ready()`:** called in `index.html` when the patient comes back. It checks the state and exchanges the authorization code for an access token at the token endpoint. Then it returns a client ready to make FHIR requests.

**Patient context:** every FHIR search uses `client.patient.id`, the patient chosen during authorization, never a hardcoded id. Examples: `MedicationRequest?patient=…`, `AllergyIntolerance?patient=…`, `Observation?patient=…&code=…`.

**Security:**

- The access token lives only in the browser tab's session storage.
- It's cleared on **Sign out** and whenever the app is opened fresh, so the next person on the device can't see the last person's records.

## FHIR resources used

- **Patient:** name and date of birth.
- **MedicationRequest:**
  - status, authoredOn, requester,
  - `dosageInstruction` (timing, doseAndRate, route, asNeeded, additionalInstruction, patientInstruction),
  - reasonCode, note,
  - `dispenseRequest` (refills),
  - category (to find hospital medicines).
- **AllergyIntolerance:** substance, reaction and criticality.
- **Observation:** the most recent weight and height.
- **Shared document:** the shared summary is built as an [International Patient Summary](https://hl7.org/fhir/uv/ips/)-style FHIR document Bundle with a Composition. It has sections for medicines, allergies, vital signs and corrections reported by the patient. Allergies the patient added are marked as unconfirmed.

## Handling missing or incomplete data

- **No records found:** if a search returns nothing, the app says so plainly. For example: "No current medicines were found from your clinic. This doesn't mean you take none – check with your doctor."
- **Search failed:** if a search fails, the app says it couldn't load that section, and the rest of the app still works.
- **Missing details:** if a medicine has no dose or timing, it shows "Ask your pharmacist how to take this" and goes in the "Once today" group. The app doesn't guess.
- **Missing clinic information:** if the clinic didn't record a reason, notes or refills, those rows are left out of **Learn more** instead of being invented. For example, Miley's metformin record says "twice a day" but has no meal instruction, so MedSync doesn't add "with meals".
- **Missing vitals:** if there's no Observation, My info shows "No weight on file" or "No height on file", and "Not on file" for a missing date of birth.
- **Dates:** dates are shown in the patient's local time, so they don't shift by a day.

## Limitations

- **Simulated setup:** the clinic QR scan and the texted code are simulated for the demo. A real version would need the clinic's system to issue the setup code and send the text message.
- **Device-only storage:** ticks and corrections are saved only on the patient's device (browser local storage). They aren't sent to the clinic yet.
- **One FHIR server:** MedSync connects to one clinic at a time. A patient whose doctors use different systems would need to connect each one.
- **Sandbox data:** the sandbox data is limited. For example, it has no pharmacy dispensing records or clinic notes for the test patient.
- **Sign-in screens skipped:** the sandbox's own login and approval screens are skipped for the demo. The real authorization code and token exchange still happens.
- **Third-party sharing services:** SMART Health Links use a public demo service (api.vaxx.link) and viewer (viewer.tcpdev.org). A real version would use the clinic's own link server.

## Future improvements

- Package MedSync as an iOS and Android app, with medicine reminders as phone notifications.
- Send patient corrections to the clinic securely, for example as a FHIR Task or Communication, instead of saving them on the device.
- Connect several clinics and pharmacies, and add pharmacy refill status (MedicationDispense).
- Support clinics without SMART on FHIR, for example by importing a SMART Health Link or an IPS document that the clinic provides.
- Add caregiver access for family members who help manage medicines.
- Let the patient choose a shorter or longer sharing time, or cancel a link early.

## Files

- `index.html`: the app (welcome screen, Home, Medicines, My info, Share) and the SMART redirect target.
- `launch/launch.html`: clinic setup (QR scan, setup code, texted code) and the SMART `authorize()` call.
- `launch.html`: a direct developer launch.
- `health.html`: a static hosting check.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

## Built with

- HTML, CSS and JavaScript, with no build step and no backend.
- Hosted on GitHub Pages.
- [fhirclient.js](https://github.com/smart-on-fhir/client-js) for SMART on FHIR.
- jose for encrypting SMART Health Links.
- qrcodejs for QR codes.
- SMART Health IT R4 sandbox for the synthetic data.
