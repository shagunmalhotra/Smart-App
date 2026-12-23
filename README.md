# MedSync

**All your medicines, in one list.**

MedSync is a patient-facing SMART on FHIR app for people who see several doctors and take several medicines. It reads the patient's medicines, allergies, weight and height from their clinic's FHIR server. It turns that record into a simple daily routine, lets the patient flag anything that looks wrong, and shares an up-to-date list with any doctor through a QR code that expires after 30 minutes.

All data is synthetic, from the SMART Health IT R4 sandbox. This is a demo and not medical advice.

- **Application link:** https://shagunmalhotra.github.io/Smart-App/
- **Repository link:** https://github.com/shagunmalhotra/Smart-App

## Launch instructions

**First URL to open:** https://shagunmalhotra.github.io/Smart-App/

Use a private or incognito window. A phone works best, or a desktop browser narrowed to phone width.

**Sandbox:** SMART Health IT R4 sandbox (https://launch.smarthealthit.org/). You don't need to open the launcher yourself, because MedSync builds the sandbox address for you.

**Launch mode:** standalone patient launch.

**Public configuration values:** you don't need to enter any. The client ID is `my_web_app`, the test patient is `brownbag-recon-miley` (Miley Reconcyrus, synthetic), and both are already in the code.

**Steps, in order:**

1. On the welcome screen, tap **Scan my clinic's QR code**.
2. Tap **Simulate scan (demo)**. The app shows **"We found your clinic!"** Tap **Continue**.
3. The setup code **MED-4821** is already filled in from the scanned QR code. Tap **Text me a code**.
4. Enter the demo one-time code **123456** and tap **Sign in**.
5. The **Before You Connect** screen explains, in plain words, what MedSync will ask the clinic to see and why. Tap **Continue to my clinic**.
6. The browser goes to the sandbox's authorization server. The **Authorize App Launch** screen lists the permissions MedSync is asking for. Tap **Approve**, and the sandbox sends you back to MedSync.

**What a successful launch shows:**

- The Home screen says **"Good morning/afternoon/evening, Miley"** and "Connected to SMART Demo Clinic".
- **To Take Today** lists metformin (Morning and Evening), sertraline, lisinopril and atorvastatin (Once Today), and methotrexate (Once a Week).
- The progress ring shows **0/5 doses**.

**To try sharing (Requirement 6):**

1. Open the **Share** tab and tap **Make my QR code**.
2. Scan the QR code with a phone camera, or open the link under it. The SMART Health Link viewer opens Miley's medicine list.

**If something goes wrong:**

- **Signed in automatically:** if MedSync opens already signed in, sign out or use a new private window.
- **Health check:** `health.html` confirms the site is being served.

---

## Requirement 1: Working app and clear purpose

**Who it's for:** patients, especially older adults, who take several medicines prescribed by different doctors.

**The problem:**

- Each doctor sees only part of a patient's medicine list, and the patient is asked to remember everything at every visit.
- Lists that don't match lead to errors. Examples: a weekly medicine taken daily, a stopped medicine still being taken, or an allergy one doctor doesn't know about.

**What the user can do:**

- **Set up with their clinic:** connect by scanning a QR code from their clinic plus a texted code (simulated in this demo), followed by a real SMART sign-in.
- **Home:** see today's medicines grouped by time of day (Morning, Midday, Evening, Bedtime, Once Today, Only When Needed, Once a Week) and tick each dose after taking it. See a notice when a medicine was recently started or stopped.
- **Medicines:**
  - Read how to take each medicine in plain words, for example "1 tablet, twice a day".
  - Open **Learn more** for the clinic's own information: what it's for, who prescribed it, refills and clinic notes.
  - Report a problem with **Something wrong?**
- **My Info:** check name, date of birth, weight, height and allergies, and use **Fix it** or **Add allergy** to send corrections for the clinic to review.
- **Share:** make a QR code (a SMART Health Link) that another doctor can scan to see the current list. It expires after 30 minutes.

**Designed as a phone app:**

- MedSync is designed for phones, with large tap targets, an adjustable text size (the **A A** button), plain language and bottom tab navigation.
- For this project it's hosted as a SMART on FHIR web app so it can run against the sandbox. A real rollout would package it as an iOS and Android app.

**What changed from the starter app:** the starter app signed a patient in and showed a general patient summary with a button to create a SMART Health Link. MedSync turns that into a focused medicine-reconciliation app:

- **Clinic setup flow:** a QR-code setup flow (scan, setup code, texted code) before the SMART sign-in.
- **Daily schedule:** a schedule built from each prescription's dosage timing, with safety rules:
  - weekly medicines are never shown as daily,
  - "every 8 hours" is read as 3 times a day,
  - medicines given in hospital (inpatient, IV or injection) are kept off the home lists.
- **Dose ticks:** dose ticks with a daily progress ring, saved on the device.
- **Plain-language directions:** plain-language dosing, and **Learn more** that shows only clinic-provided information.
- **Changes notice:** a notice for new and stopped medicines.
- **Patient corrections:** corrections to medicines, personal details and allergies, which are also included when sharing.
- **Focused sharing:**
  - a focused shared summary (medicines, allergies, weight and patient corrections),
  - a 30-minute expiry with a countdown,
  - a QR code shown in the app.
- **Fewer scopes:** scopes trimmed to only the resources MedSync needs.
- **New design:** a new phone-first design and navigation.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 sandbox. The FHIR base URL is built by `launch/launch.html` from the clinic QR's server address (`https://launch.smarthealthit.org/v/r4/sim/…/fhir`).

**Resources and requests:** all requests are reads for the patient in context. They're made in `loadData()` in `index.html` through the authorized client.

- **Patient** with `client.patient.read()` gives name and date of birth, for the greeting and My Info.
- **MedicationRequest** with `MedicationRequest?patient={id}` gives the medicine list. The app uses:
  - `status` and `authoredOn` for current, new and stopped medicines,
  - `medicationCodeableConcept` for the name,
  - `dosageInstruction` (`timing.repeat`, `doseAndRate`, `route`, `asNeeded`, `additionalInstruction`, `patientInstruction`) for the schedule and how to take it,
  - `category` to find hospital medicines,
  - `requester`, `reasonCode`, `note` and `dispenseRequest` for Learn more.
- **AllergyIntolerance** with `AllergyIntolerance?patient={id}` gives allergies, reactions and criticality.
- **Observation** with `Observation?patient={id}&code=http://loinc.org|29463-7` (weight) and `…|8302-2` (height) returns all matching readings. `newestObservationFor()` sorts them by date and keeps the latest weight and height.

**How the resources relate:**

- Every MedicationRequest, AllergyIntolerance and Observation points to the Patient through its `subject` or `patient` reference.
- The app always searches with the patient id from the SMART launch (`client.patient.id`), so it only ever reads the signed-in patient's records.
- MedicationRequest's `requester` points to the Practitioner who prescribed it, which appears as "Prescribed by".

**How the app uses the responses:**

- **Home and Medicines:** `renderToday()` groups active MedicationRequests into time-of-day sections using `slotsFor()`. `howToTake()` turns the dosage into plain words, and `renderMedicines()` builds the medicine cards.
- **Changes notice:** `renderChanges()` compares `status` and `authoredOn` to show new (last 90 days) and stopped medicines.
- **My Info:** `renderAbout()` and `renderAllergies()` fill My Info.
- **Sharing:** `ipsBundle()` puts the same resources into an International Patient Summary-style FHIR document Bundle for sharing (see Requirement 6).

## Requirement 3: SMART workflow and settings

**Library (SDK):** `fhirclient.js` version 3.0.1 from SMART Health IT, loaded from jsDelivr.

**Launch type:**

- MedSync uses a **standalone patient launch**. The patient starts MedSync on their own, from the app's welcome screen, instead of from inside an EHR.
- The server information (iss) comes from the clinic QR code's server address.
- The launch context (which patient) comes from the authorization server: the `launch/patient` scope asks the server to pick the patient during authorization, and the server returns the patient id with the access token.

**FHIR server base URL (iss):**

- The server is the SMART Health IT R4 sandbox. `launch/launch.html` builds the iss from the sandbox address plus encoded sandbox options, and passes it to `authorize()`.
- `fhirclient.js` then reads the server's SMART configuration at `{iss}/.well-known/smart-configuration` to find the authorization endpoint and token endpoint. This step is called discovery.

**Client ID:**

- The client ID is `my_web_app`. It's a public name that tells the authorization server which application is asking.
- A **client secret** is a private password that proves an app's identity, used only by apps with a server. MedSync runs in the browser, so it has no secret. Instead it uses **PKCE**: a one-time random code that proves the same app that started sign-in is the one finishing it.
- An **access token** is different again. It's the short-lived key the server issues after authorization, and it's what actually allows FHIR requests.

**Scopes (requested in `launch/launch.html`):**

- `launch/patient` asks the server to set a patient context for a standalone launch.
- `openid fhirUser` returns an ID token that identifies the signed-in user.
- `patient/Patient.read` reads the patient's name and date of birth.
- `patient/MedicationRequest.read` reads the medicine list, the core of the app.
- `patient/AllergyIntolerance.read` reads allergies, which doctors need alongside medicines.
- `patient/Observation.read` reads weight and height, which affect dosing.

MedSync only reads, so it asks for no write scopes.

**How granted scopes can differ:**

- The server or the patient can grant fewer scopes than requested. The granted scopes come back in the token response.
- If a search isn't allowed or fails, MedSync shows "We couldn't load …" for that section and the rest of the app keeps working.

**Redirect URI:**

- The redirect URI is `https://shagunmalhotra.github.io/Smart-App/index.html`, written as `../index.html` relative to the launch page.
- After authorization, the browser returns there with an authorization code.
- In a real deployment this URL must exactly match the one registered for the client ID. That way the server never sends an authorization code to a site an attacker controls. The SMART sandbox accepts any redirect URI for testing.

**Starting authorization with `FHIR.oauth2.authorize()`:**

- `launch/launch.html` calls `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })`.
- The library does discovery, creates the `state` value and PKCE challenge, saves them in the tab's session storage, and sends the browser to the authorization endpoint.

**Completing authorization with `FHIR.oauth2.ready()`:**

- The sandbox redirects back to `index.html?code=…&state=…`. `index.html` calls `FHIR.oauth2.ready()`, which:
  - checks that `state` matches,
  - sends the authorization code and PKCE verifier to the token endpoint,
  - receives the access token, patient id and ID token,
  - returns a ready `client`.
- MedSync only calls `ready()` when it's returning from authorization. Any other visit shows the welcome screen and clears old session data.

**From redirects to FHIR requests:**

1. `authorize()` redirects the browser to the authorization server.
2. The server redirects back with a one-time authorization code.
3. `ready()` exchanges the code for an access token.
4. `client.patient.read()` and `client.request("MedicationRequest?patient=" + client.patient.id)` send the token as `Authorization: Bearer …` on each FHIR request.
5. Patient context (`client.patient.id`) makes sure every search is for the signed-in patient only.

**Approval screen and demo-only settings:**

- Before sign-in, MedSync's **Before You Connect** screen lists each permission in plain words with a short reason. For example, "Your allergies – so any doctor you share with knows what to avoid". It also says MedSync can only read, not change, the record. This matches the scopes requested in `authorize()`.
- During sign-in, the sandbox shows its **Authorize App Launch** screen listing the requested permissions. The patient taps **Approve** (or **Deny**).
- The sandbox's patient-picker login is skipped, because the clinic QR has already linked the patient (Miley). The clinic setup screens and texted code stand in for it.
- The authorization code and access-token exchange happens in full.

## Requirement 4: Accurate and understandable information

**How information is presented:**

- Medicines are grouped by time of day, with plain directions such as "1 tablet, twice a day" and "4 tablets, once a week".
- The prescription's own timing decides each group.
- A note under the list says the times are suggestions based on the prescription, and to follow the doctor's or pharmacist's directions.
- Weekly medicines carry a warning: "NOT every day – check which day with your pharmacist".
- Medicines given in hospital aren't shown as home medicines.
- **Learn more** shows only what the clinic recorded. MedSync never adds outside drug information.
- Large text, high contrast and an adjustable text size make it easier to read.

**Missing or unavailable information:**

- **No records found is not "none":**
  - For allergies: "No allergy records were found from your clinic. This doesn't mean you have no allergies – tell your doctor about any you have." MedSync never shows "No known allergies".
  - For medicines: "No current medicines were found from your clinic. This doesn't mean you take none – check with your doctor."
- **Failed searches:** the app says "We couldn't load your allergies (or medicines) from your clinic", and the rest of the app still works.
- **No directions:** "Your prescription doesn't say. Ask your pharmacist how to take this." The medicine goes in "Once Today – your prescription doesn't say when". The app doesn't guess a time.
- **Missing clinic details:** if the clinic didn't record a reason, notes or refills, that row is left out of Learn more instead of being made up. For example, Miley's metformin says "twice a day" but has no meal instruction, so MedSync doesn't add "with meals".
- **Missing vitals or birth date:** "No weight on file", "No height on file", "Not on file".

**Communicating limitations:**

- The app footer says the data comes from the clinic only and may be missing or out of date.
- Corrections are labelled as waiting for clinic review.
- Allergies added by the patient are marked unconfirmed when shared.

## Requirement 5: Responsible development

**Synthetic data:**

- All patient data comes from the SMART Health IT R4 sandbox, which contains only synthetic (made-up) patients.
- The test patient, Miley Reconcyrus, isn't a real person.
- The clinic name, setup code (MED-4821) and texted code (123456) are demo values.

**Secret protection:**

- **No secrets in the code or video:** the repository contains no passwords, client secrets, API keys or access tokens. MedSync is a public browser client, so it uses PKCE instead of a client secret.
- **Tokens stay in the browser:** the access token is issued at run time and kept only in the browser tab's session storage. It's never written to the code, the repository or the page.
  - **Sign out** clears it.
  - Opening the app fresh also clears it, so the next person on a shared device can't see the last person's data.
- **Shared summaries are encrypted:** the summary is encrypted in the browser before it's uploaded. The decryption key is only inside the QR link, never sent to the hosting server.
- **Nothing private in the recording:** the video shows only synthetic data and no tokens.

**Limitations:**

- **Simulated setup:** the clinic QR scan and texted code are simulated. A real version needs the clinic's system to issue setup codes and send texts.
- **Device-only storage:** ticks and corrections are saved only on the device (browser local storage). They aren't sent to the clinic yet.
- **One FHIR server:** MedSync connects to one clinic or hospital at a time. Connecting several is planned (see Real-world rollout and next steps).
- **Limited sandbox data:** for example, there are no pharmacy dispensing records and no clinic notes for the test patient.
- **Dose times are estimates:** dose times are suggestions from the prescription's frequency unless the prescription gives exact times.
- **Sandbox login skipped:** the sandbox's own patient login is skipped for the demo because the patient is linked by the clinic QR. A real clinic would use its own patient login.
- **Link expiry isn't enforced by the server:** sharing uses a public demo link server and viewer. The 30-minute expiry is written into the link and shown in the app, but the demo server doesn't delete the file. A real version would use the clinic's own link server, which would enforce expiry.
- **Not an app-store app yet:** MedSync is a web app designed for phones, not yet packaged for the app stores.

## Requirement 6: "Kill the Clipboard" feature

**What it shares:**

- The patient's current medicines, allergies, latest weight and height.
- Any corrections the patient reported, such as a medicine they stopped or an allergy their clinic doesn't have.

**How it works:**

1. On the **Share** tab, the patient taps **Make my QR code**.
2. `ipsBundle()` builds an International Patient Summary-style FHIR document Bundle with a Composition. It has sections for medicines, allergies, vital signs and patient-reported corrections.
3. The app creates a random 256-bit key and encrypts the Bundle in the browser (JWE, A256GCM, using the jose library).
4. The encrypted file is uploaded to the public SMART Health Links demo server (api.vaxx.link). The server only ever holds the encrypted file.
5. The app builds a SMART Health Link (`shlink:/…`) holding the file's address, the key, a label ("My Medicines (MedSync)") and an expiry 30 minutes ahead. It shows this as a QR code with a countdown.
6. The doctor scans the QR code with any phone camera. It opens the SMART Health Link viewer (viewer.tcpdev.org), which downloads the file, decrypts it in the doctor's browser and shows the patient's medicines and allergies.

**How it reduces repeated data entry:**

- Instead of filling out a medication and allergy form at each new doctor, the patient shows one QR code.
- The doctor gets the list from the clinic's record, plus the patient's own corrections, without retyping anything.
- Because it comes from the record, it avoids misremembered names and doses.

**What works now:**

- Making the encrypted summary, hosting it, the QR code, the 30-minute countdown, and opening it in the viewer as the recipient.

**Planned improvements:**

- A clinic-run link server that enforces expiry and lets the patient cancel a link.
- An optional passcode.
- Letting the patient choose what to include.
- Importing the shared list directly into the receiving doctor's EHR.

---

## Real-world rollout and next steps

These are plans, not features of the current demo.

**How a patient gets access**

- **Invite at a visit:** during a visit, clinic staff tap "Invite to MedSync" in the patient's chart. A QR code holds the clinic's FHIR server address and a one-time setup code linked to the patient's record.
- **Scan and confirm:** the patient downloads MedSync and scans the code. A one-time code is texted to the phone number already in the chart, which confirms it's the patient without creating another password.
- **Sign in at the clinic:** the patient signs in on the clinic's own login page (their patient-portal account) and approves MedSync's read-only access. MedSync never sees that password.
- **Assumption:** this relies on the clinic's EHR having a patient portal (for example MyChart) with SMART patient access turned on. If the patient doesn't have a portal account yet, the clinic can activate one when it sends the MedSync invite.

**How a clinic or hospital connects**

- **Clinics and hospitals alike:** anywhere that keeps the patient's record in a SMART-enabled EHR can connect, including hospitals. A connected hospital would add discharge prescriptions to the list, while medicines only given during the stay stay off the home list.
- **Register once:** the clinic or hospital, or the health system that runs its EHR, registers MedSync once as a SMART app. That gives MedSync a client ID and sets the approved redirect address and read-only scopes.
- **Share the FHIR address:** the clinic publishes its FHIR server address.

**Connecting more clinics and hospitals**

- **Adding a clinic:** the patient taps "Add another clinic" and scans that clinic's QR code, or picks it from a published list of SMART endpoints (the SMART "User-access Brands and Endpoints" standard).
- **One connection per clinic or hospital:** each one is its own SMART sign-in, with its own access token. MedSync would request `offline_access` to get a refresh token for each one, so the patient stays connected.
- **Combining the lists:** MedSync pulls MedicationRequests from every connected clinic, matches the same medicine across clinics by its RxNorm code, and labels each medicine with where it came from.
- **Flagging conflicts:** it flags conflicts instead of resolving them. Examples are the same medicine at two doses, a medicine stopped at one clinic but active at another, or two medicines that do the same job. The patient reviews these with their doctor.
- **Clinics without SMART:** they can give the patient a SMART Health Link or IPS summary to import.

**Pilot: a diabetes clinic**

- **Why diabetes:** people with type 2 diabetes often take several medicines at once (for blood sugar, blood pressure and cholesterol). They also see several clinicians, for example a family doctor, an endocrinologist, and eye and kidney specialists.
- **High stakes:** doses change often, and errors with medicines like insulin can cause dangerously low blood sugar.
- **Easy to measure:** patients return about every three months, so results are easy to track. The pilot would measure:
  - medication mismatches found per visit,
  - time spent on intake,
  - how many patients set up MedSync and share their list,
  - whether patients feel they understand their medicines.

**Next steps**

1. Test the design with older patients and clinic staff.
2. Connect to a real EHR vendor's developer sandbox.
3. Send patient corrections back to the clinic as FHIR resources (for example Task or Communication) instead of saving them only on the device.
4. Stay signed in with refresh tokens and Face ID or a PIN, and add reminders and app-store packaging.
5. Connect several clinics and combine their lists, as described above.
6. Run the diabetes clinic pilot.

---

## Files

- `index.html`: the app (welcome screen, Home, Medicines, My Info, Share) and the SMART redirect target. It calls `FHIR.oauth2.ready()`, loads the FHIR data and creates the SMART Health Link.
- `launch/launch.html`: clinic setup (simulated QR scan, setup code, texted code) and `FHIR.oauth2.authorize()`.
- `launch.html`: a direct developer launch that skips the clinic setup screens.
- `health.html`: a static hosting check.
- `.nojekyll`: tells GitHub Pages to serve the files as they are.

## Built with

- HTML, CSS and JavaScript, with no build step and no backend.
- Hosted on GitHub Pages.
- fhirclient.js 3.0.1 (SMART on FHIR).
- jose 4.15.5 (encryption for SMART Health Links).
- qrcodejs (QR codes).
- SMART Health IT R4 sandbox (synthetic data).
