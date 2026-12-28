# Changelog - Week of December 28, 2026

## Recent Releases

### v1.669.3
Released: 2026-12-26T21:50:05Z



---

### v1.669.2
Released: 2026-12-26T04:49:28Z



---

### v1.669.1
Released: 2026-12-23T18:30:11Z



---

### v1.669.0
Released: 2026-12-22T01:36:01Z

## What's Changed

 * : Add an endpoint to sync a form response with PWN 

 * : Require authentication on the text2hpo endpoint 

 * Send no zygosity to PWN when Ambry's Genotype is Gain 



---

### v1.668.0
Released: 2026-12-22T00:07:55Z

## What's Changed

 * Stop password reset from revealing which emails have accounts 

 * : Tell the patient when the live or selected time has passed 

 * : Add a loading skeleton for the slot picker 

 * : Refresh the times in place instead of reloading the page 

 * : Return uniform 401 from Hydra auth checks 

 * : Return the starting-soon threshold from /start/ 

 * : Fix biotech portal access checks, add sign-in throttling 

 * : Show PWN rebookings in the patient portal 

 *  Patient education progress bar 

 * : Harden auth checks in symptom-checker APIs 



---

### v1.667.0
Released: 2026-12-21T21:13:49Z

## What's Changed

 * : Count existing v0.1 pipeline outputs as finished and import them 

 * : Fix the E2E from-scratch seed's consent policy id collision 

 *  Patient Education specific symptoms groups 

 * : Fix the Mezmo archive bucket policy 

 * Fix the nightly E2E flake on "Add address manually" 

 * : Stop serving Hydra API docs on staging 

 * Fix nightly insurance E2E for Review details, 3-step entry and face sheet 

 * : Show research copy on the info-needed dashboard card 

 *  Patient education age of onset copy 



---

### v1.666.0
Released: 2026-12-21T17:31:26Z

## What's Changed

 * : Correct StatusCard headlines for completed lab steps 

 * : Hide the "Other available times" heading when no other days follow 

 *  Patient education GeneticHistory and PreviouslyDiagnosed copy 

 *  Patient Education SymptomAssessment copy 

 * : Remove exclamation marks from StatusCard kit headlines 

 * : Dashboard copy fixes (, , , , ) 

 * : Match APOL1 marketing event criteria to the Vertex offer 



---

### v1.665.0
Released: 2026-12-18T21:56:52Z

## What's Changed

 * : Save the SteadyMD terms consent when an async review is sent 

 * : Send the accepted SteadyMD terms to SteadyMD as a consent claim 

 * : Dev panel: fail the async review ID check and records import 

 * : Dev "Connect records" makes a face sheet from sample records 

 * : Make the SteadyMD letter and Medical Necessity before the order starts 

 * : Dev shortcut gives a finished relative their details 

 * Document how to add new events to Iterable's data schema 

 * : Fix "gift card" typo in ARPA-H invite card 

 * : Show Pending eyebrow on Pending Approval 

 * : Send an event when the starting-soon tile is shown 

 * : Pull the slot picker's callbacks out of the JSX 

 *  Ask for patient intent when adding new patient 



---

### v1.664.0
Released: 2026-12-18T19:04:16Z

## What's Changed

 * : Fix the High findings from the doc/code consistency audit 

 *  Refactor FlowHeader and add layout stories 

 * : Always show the same-day experience 

 *  Add SymptomAssessment stories 

 * : Offer today's soonest slot as a call now 

 *  Add missing Prime Dragon stories 



---

### v1.663.0
Released: 2026-12-18T00:16:35Z

## What's Changed

 *  remove preferred lab setting from health 

 *  Add lab testing reason to insurance_reimbursement:referral_created 

 * : Review and rewrite smart filter insurance tests 

 * : Wait for the EHR face sheet before starting a SteadyMD order 

 * : Ask for the parent's date of birth and send it to SteadyMD 

 *  Add genetic history stories 

 * : Make the same-day lead time an env var, default 0 

 *  Move the PWN redirect out of render on the schedule page 

 * : Move SlotPicker out of the schedule-select route 



---

### v1.662.0
Released: 2026-12-17T17:56:49Z

## What's Changed

 * Bump retool to 4.34.21-stable-hardened 

 *  Update terraform to archive mezmo logs 

 * : Run document validation through the OpenAI Agents SDK 

 * : Re-enable biotech portal for existing users, remove signup 

 *  Add and use Prime Dragon Spinner 

 * Fix Hydra tests: compare_lmn.py imports the renamed OpenAI request loggers 

 *  Fix MissingDetails flash 

 * : Write the async review records and ID check failure states, and require records before Send 

 * : Split the face sheet builder into a package 

 * : Add the shared pieces the new face sheet sections use 

 * : Build Diagnostic Results and Vital Signs from EHR records 

 * : Build Procedures, Devices, Alerts and Functional Status from EHR records 

 * : Ask async patients for relatives they skipped before HIPAA 

 * : Dev panel: Force insurance flow creates a seizure referral 

 * : Recheck async review eligibility when the Review step changes the DOB 

 * : E2E for SteadyMD async review rules, one failing rule at a time 

 * : E2E: changing the DOB to an adult's on Review details turns off async review 

 * : Build the storage admin principal list in one module 

 *  Remove InputMask component 

 * : Link the approved card's cost estimator as text 

 *  Add storybook skill and gap test 



---

### v1.661.0
Released: 2026-12-16T18:52:32Z

## What's Changed

 * : E2E for no async review card after choosing a call, and a required insurance card 

 * : SteadyMD-branded letter of medical necessity PDF 

 * No follow up comments in doc files 

 * Fix PWN phone call copy 



---

### v1.660.0
Released: 2026-12-16T00:47:54Z

## What's Changed

 * Order lab management command 



---

### v1.659.0
Released: 2026-12-15T23:08:20Z

## What's Changed

 * : Add SteadyMD platform events SQS queue (production) 

 * : Run the Nextflow head job in private subnets 

 *  Clean up details-review-confirm experiment 

 *  Delete the RAPID patient selector page 

 * : Offer SteadyMD async review to pediatric seizure patients, 2 to 17, with a parent 

 * : Only offer SteadyMD async review on plans that don't need a live consult 

 * Restrict Metabase to the office IP 



---

### v1.658.0
Released: 2026-12-15T18:22:43Z

## What's Changed

 *  Add mask prop to InputText 

 * : Match the async review & send page to its Figma frame 

 * : Check every async review dashboard state in e2e 

 * : Let the sequencing service tag what a head job submit names 

 * : Post pipeline messages to pg-bot-sequencing and flag the ones that need action 

 * : Sync SteadyMD order status to Hydra engagement 

 * : E2E async review through the real SteadyMD order 

 * : SteadyMD terms checkbox before sending an async review 

 *  Add MSW to storybook and enable bearded-dragon story tests in CI 

 * Add runbook for rotating the Retool PG-API-TOKEN JWTs 

 *  Enable a11y tests in bearded dragon 

 * SteadyMD async 1/5: dashboard cards match Figma (badges, View status, cost link) 

 * SteadyMD async 2/5: Book a call once the review has an outcome 

 * SteadyMD async 3/5: comparators and records steps not hidden 

 * SteadyMD async 4/5: SteadyMD secondary findings document 

 * SteadyMD async 5/5: needs_more_info status end to end 

 * SteadyMD async 6/6: e2e coverage for the QA doc, and two fixes it found 

 * : Add the SteadyMD letter of medical necessity generator to hydra 

 *  Clean up patient education flag 



---

### v1.657.0
Released: 2026-12-14T16:57:19Z

## What's Changed

 * : Add SteadyMD version of the comparator consent policy 

 * : Show the SteadyMD comparator consent on SteadyMD referrals 

 * Remove unused Hydra OTP login endpoints 

 * Stop listing unlinked patients to anonymous callers, lock down reset-password 



---

### v1.656.0
Released: 2026-12-14T02:23:36Z

## What's Changed

 * Gate the biotech portal API behind a setting and deactivate on prod 

 * Lock down legacy auth endpoints 

 * Fix S3 server access log delivery 

 * Return 403 for invalid internal JWTs and test internal route auth 



---

### v1.655.0
Released: 2026-12-13T22:29:24Z

## What's Changed

 * : Show async patients a not-finished card on their dashboard (SteadyMD 13/n) 

 * : Link comparators to the SteadyMD episode like the parent 

 * Dev panel shortcuts for testing async review locally (ID check, records, relatives) 

 * : Parse Ambry's Mode of Inheritance into Variant.inheritance 

 *   Add setting lab preferred via env variable 

 * : Tell async patients when their review waits on relatives' consent (SteadyMD 14/n) 

 * : Hide the appointments page from async review patients (SteadyMD 18/n) 

 * : Async review outcome cards on the dashboard (frontend) 

 * : Backfill a released plugin version over finished primary samples 

 * Keep the internal API signing key out of Sentry 

 * Remove unauthenticated Hydra form response lookup 

## New Contributors

 * @ayang-pg made their first contribution in https://github.com/Probably-Genetic/Phenotyper/pull/5995


---

### v1.654.1
Released: 2026-12-12T20:13:57Z

(https://github.com/Probably-Genetic/Phenotyper/commit/e12de70aa7ecf9cbcfe80ab5e164ab0f36baa29c)


---

### v1.654.0
Released: 2026-12-11T23:48:20Z

## What's Changed

 *  Remove delayed intake /survey pages 

 * : Offer async review 

 * : Look up CLIA labs through symptom-checker 

 * Make rpa_service a standalone uv project 

 * Add person_reference_id to relevant family diagnosis event 

 * : Let async patients review and send their request (SteadyMD 11/n) 

 *  Handle analytics timestamp in Celery 

 * : Test the async review submit step (SteadyMD 11b/n) 

 *  Add ButtonCards component 



---

### v1.653.0
Released: 2026-12-11T18:28:58Z

## What's Changed

 * : Show EHR face sheets in the Patient History PDF 

 * : Record terms of service consent on the few-questions page 

 *  Block minors from signup 

 * : Backfill terms of service consent 

 * Remove arpa-h-research-supplemental-data-collection flag 

 * : Share insurance PWN referral creation, and refuse it for async review (SteadyMD 7a/n) 

 * : Let async patients switch to a call from any async step (SteadyMD 7b/n) 

 * : Add e2e test for the ARPA-H research happy path 

 * : Let a CLIA lab search say how many labs it wants 



---

### v1.652.0
Released: 2026-12-10T21:44:42Z

## What's Changed

 * : Add terms of service consent policy 

 *  Remove identity verification on account page 



---

### v1.651.0
Released: 2026-12-10T21:25:53Z

## What's Changed

 * : Render a human-readable EHR face sheet from the saved IPS 

 *  Clear physician search when someone adds a physician manually 

 * : Add consent claims, testing type and file IDs to SteadyMD intake 

 * Bump retool to 4.34.20-stable-hardened 

 * : Load the CMS CLIA lab list into OpenSearch 

 * : Ask async patients to connect their medical records (SteadyMD 6/n) 

 *  Updating utm tags for pags 

 * : Migrate rpa_service from Poetry to uv 

 * : Start SteadyMD orders once comparators finish 

 * : Add physician_network to comparator consent request event 

 * : Add an internal CLIA lab search endpoint 

 * Ignore Turborepo cache at the repo root 

 * : Let wes_pipeline release CI create new image repositories 

 * : Remove the old pipeline SQS queue and its last producer 

 * : Add commands to try the SteadyMD comparator flow 

 *  Use single masked field for DOB input 

 *  Emit event on consent answer 

 * Add how-to for adding a new informed consent version 

 * : Send comparator details to SteadyMD in the intake 

 * : Send the lab portal link in the SteadyMD intake 

 * : Report why the genetic report sync gave up 

 * : Add a CLIA lab search to the symptom-checker client 

 * : Start the pipeline daily for samples a lab trigger missed 

 *  Intake more screens QA fixes 



---

### v1.650.0
Released: 2026-12-09T19:06:09Z

## What's Changed

 * : Gather the SteadyMD intake data from symptom-checker 

 *  Intake add "more steps" skeleton flow 

 * : Ask async patients to verify their identity with Stripe (SteadyMD 5b/n) 

 * Bump black and isort pre-commit hooks to python-linter:3.12 

 *  Consolidate missing modules 

 * : Add start_steadymd_workflow to test SteadyMD orders 

 *  Add new screens for "Intake more steps"  

 *  Intake "more screens" experiment copy 

 *    betty clean up 3 

 *  iterable identify to expose intent and patient type 

 *  Show when file upload has completed on dashboard 

 * fixing copy in e2e test for loading product offering page 

 * Send no zygosity to PWN when Ambry's Genotype is N/A 



---

### v1.649.0
Released: 2026-12-08T21:36:27Z

## What's Changed

 *  Route legacy pag patients 

 * : Rename the select-page slot tests and add analytics-failure tests 

 * : Collect the insurance card in the async flow, and keep it from PWN (SteadyMD 4b/n) 

 * : Pull the identity verification step into a shared panel (SteadyMD 5a/n) 

 * : Fix invalid CSS border in email template 

 * : Remove the realtime GC card and the fake door 

 * : Rename PWN_NON_REALTIME_SLOT_MIN_LEAD_HOURS 

 *  Rename /finish to /collect-missing 

 *  Clean up patient dashboard to match few questions 

 * Fix the docs index check failing in git hooks from a linked worktree 



---

### v1.648.0
Released: 2026-12-07T23:02:33Z

## What's Changed

 * : Start a Broad sample's pipeline when its files arrive 

 * Add python/django skills and linting rules to help with agent bloat and direction 

 * : Add same-day and POA properties to scheduler events 

 * : Remove the old SQS-based WES pipeline 

 * Match Linear ticket IDs in release notes in any case 

 * Document the feature_flags test decorator in the Django standards 

 * : Let eligible patients choose async review or a live call (SteadyMD 2/n) 

 * : Pick the pipeline runner per environment, with a fake for staging 

 * : Ask async patients for a secondary findings answer (SteadyMD 3/n) 

 * : Warn in Slack when a head job waits too long for Batch to start it 

 * : Enforce SSL/TLS connections on the Retool RDS instance 

 * : Pull the insurance card form into a shared hook and fields (SteadyMD 4a/n) 

 * Fix the fake insurance flow context in tests 

 * : Post every finished sample to Slack while a lab is first turned on 

 * : Save the EHR face sheet after each Fasten sync 

 * : Test the face-sheet step and the cached-PDF refresh 

 * : Hide EHR face sheets from the patient's file list and delete route 



---

### v1.647.0
Released: 2026-12-07T17:44:26Z

## What's Changed

 *  Add polling to the genetic test page 

 * Stop analytics SDK threads from hanging the test process at exit 

 * : Read the EHR's own IPS summary from a Fasten export 

 * Add feature_flags test decorator to the experimenter lib 

 * : Stop erroring on unpaid incentives when auto-pay is off 

 * : Add the same-day callout card to the appointment picker 

 * : Add SteadyMD async review as a product offering (SteadyMD 1/n) 

 * Use the feature_flags decorator in the same-day appointment tests 

 * : Tag bookings with lead time and the same-day flag 

 * Bump E2E Playwright to 1.65.2 so it installs on Ubuntu 26.04 runners 

 * chore(deps): bump linear/linear-release-action from 0.18.2 to 0.18.3 



---


---

# Changelog - Week of December 07, 2026

## Recent Releases

### v1.646.0
Released: 2026-12-04T18:33:16Z

## What's Changed

 * Add same-day-appointments

 * Remove the genetic test processing icon to reduce confusion 

 * Better support HEIC images in file analysis 

 * Fix analytics for rejected orders 


---

### v1.645.0
Released: 2026-12-03T18:27:46Z

## What's Changed

 * Hide genetic test on file upload 

 * ARPA-H flow clean up from expert feedback



---

### v1.644.0
Released: 2026-12-03T17:54:51Z

## What's Changed

 * Update file upload and genetic test styling 


---

### v1.643.0
Released: 2026-12-03T17:01:09Z

## What's Changed

 * Use sex assigned at birth copy 

 * Only show genetic test on the genetic test page 

 * Add research variant to GetStarted 


---

### v1.642.0
Released: 2026-12-02T23:07:24Z

## What's Changed

 * Show an enable-cookies message when the browser blocks storage 

 * Build an IPS face sheet from EHR records


---

### v1.641.0
Released: 2026-12-02T21:36:34Z

## What's Changed

 * Show PoA and guardianship users appointment slots 7 business days out to allow time for verification

 * ARPA-H dashboard cards 

 * Route ARPA-H qualified users after reengagement 



---

### v1.639.0
Released: 2026-12-02T00:26:00Z

## What's Changed

 * Change hallmark phenotypes to sentence case 

 * Require ARPA-H consent for PAG and research-intent patients 


---

### v1.638.0
Released: 2026-12-01T17:54:56Z

## What's Changed

 * Show the realtime GC card to patients who picked video 

 * Require ARPA-H eligibility before incentive payments 



---

# Changelog - Week of November 30, 2026

## Recent Releases

### v1.637.0
Released: 2026-11-30T16:41:00Z

## What's Changed

 * missing modules can count tests we have done for patients 

 * dynamically change text for arpa-h patients 



---

### v1.636.0
Released: 2026-11-25T23:48:38Z

## What's Changed

 * Use gpt-5.6-luna for document validation 

 * Let the prepare-pr skill open a PR after approval 

 * Re-engagement flow implementation 



---

### v1.635.0
Released: 2026-11-25T21:01:54Z

## What's Changed

 * Cleanup StatusCard 

 * Keep utm tags when going from sign up to log in 

 * Research intent copy updates

 * Return to the genetic test research page if genetic test fails 


---

### v1.634.0
Released: 2026-11-24T23:05:29Z

## What's Changed

 * Update copy for arpa-h/research flow 

 * Update patient education auto enroll copy 

 * Route legacy PAG patient to arpa-h flow

 * Display status of EHR in sidebar

 * Add animated transitions to intake


---

### v1.633.0
Released: 2026-11-24T19:03:26Z

## What's Changed

 * Add the Review & confirm step after missing data 

 * Review & confirm page with per-card save 

 * Update OPQRST analytics

 * Use "caregiver" wording with "family member" relationship type 

 * Remove identity card from dashboard for the time being 



---

### v1.632.0
Released: 2026-11-23T18:39:07Z

## What's Changed

 * Add patient education variant to GetStarted 

 * Research required steps 

 * Patient education InsuranceEntry & ComparatorInfoForm 

 * Patient education booking screens 

 * Patient Education DuoTrioGuidedChoice 

 * Qualify ARPA-H on completed chat only 



---

### v1.631.0
Released: 2026-11-19T21:52:11Z

## What's Changed

 *  Block insurance possible for PAG patients

 *  Add intake intent step 

 *  Rename "Unusual Facial Features" option 



---

### v1.630.0
Released: 2026-11-19T17:48:34Z

## What's Changed

 * Accept research:genetic_test as a genetic test upload source 

 * Flush Rudderstack on events to guarantee sends 



---

### v1.629.0
Released: 2026-11-18T22:43:31Z

## What's Changed

 * Don't show 500 for existing form response sponsor entries 

 * Update questioner to put OPQRST as follow ups 

 * Add HIPAA copy to the symptom select intake step 

 * Check report files against portal before release 

 * Add intent field to form_response 


---

### v1.628.0
Released: 2026-11-17T22:25:47Z

## What's Changed

 * Emit scheduler:slots_viewed and show_more_times_clicked on the slot list 

 * Track the PWN appointment slots offered to the patient 

 * Add a parent or guardian and parental consent to orders 

 * Update legacy components 



---

### v1.627.0
Released: 2026-11-16T21:45:05Z

## What's Changed

 * Updating eligible age for apol1 program: 20 -> 10 

 * Filter out facebook errors likely from crawlers 


---

### v1.626.0
Released: 2026-11-14T00:07:25Z

## What's Changed

 * Pin the common conditions the clinical review chose 

 * Capture PAG utm tags on sign up and login front end 

 * Fix typeahead gaps in diagnosis index search 


---


### v1.623.0
Released: 2026-11-12T20:00:56Z

## What's Changed

 * Create and track kits from matched shipments 

 * Improve diagnosis search

 * Update secondary findings 

 * Find doctors when patients type "Dr" or credentials around the name 


---

### v1.622.0
Released: 2026-11-11T23:55:31Z

## What's Changed

 * Removing error for patient synthesis threshold 


---


### v1.620.0
Released: 2026-11-11T17:53:56Z

## What's Changed

 * Alert patient success when a kit can't be matched

 * Intake wizard value prop experiment 

 * Conversation animated progress bar 



---

### v1.619.0
Released: 2026-11-10T17:07:03Z

## What's Changed

 * Find doctors when the first letter of the name is mistyped 

 * Find doctors when the half-typed last word has a typo 

 * Keep relatives' diagnoses out of the insurance tier reasoning 

 * Add Fasten EHR integration

 * Let patients add a diagnosis that isn't listed 

 * Track kits with two return labels and keep Shippo status moving forward 


---


---

# Changelog - Week of November 09, 2026

## Recent Releases

### v1.618.0
Released: 2026-11-05T22:54:32Z

## What's Changed

 * Add physician order workflow support 

 * Fix product offerings feature flag not being read properly 



---

### v1.617.0
Released: 2026-11-05T19:37:24Z

## What's Changed

 * Add initial sequencing service integration 

 * Fix login error display 

 * List uploaded test reports in the clinical document 

 * Skip diagnoses whose name doesn't match their MONDO term during refresh 



---

### v1.616.0
Released: 2026-11-04T22:45:43Z

## What's Changed

 * Pre-approve APOL1 offers until a physician is added 

 * Improve doctor search performance and location matching 

 * Add electronic health record (EHR) sync 

 * Send documents to the new referral after a reissue 

 * Record where a patient file was uploaded 

 * Send the form response reference ID as the MRN on referrals 

 * Apply dependency security updates 



---

### v1.615.0
Released: 2026-11-03T20:29:59Z

## What's Changed

 * Add doctor search 

 * Improve the weekly doctor directory refresh 

 * Add EHR file upload and management 

 * Hide animal pathology and obsolete terms from diagnosis search 

 * Pin preferred diseases only on exact or prefix matches 

 * Support refreshing stored diagnoses from a pinned MONDO release 

 * Time out and retry slow doctor searches 

 * Send the intake transcript as a separate confidential PDF with referrals 

 * Align the clinical document with the genetic counseling template 



---

### v1.614.0
Released: 2026-11-03T16:26:30Z

## What's Changed

 * Fix back button alignment in the flow footer 



---

### v1.613.0
Released: 2026-11-02T23:12:18Z

## What's Changed

 * Generate the clinical document after the referral is created 

 * Stop listing family members' diagnoses as the patient's in the clinical document 

 * Keep relatives' diagnoses out of patient summaries and lab orders 

 * Sync the patient's secondary findings choice to the lab order 

 * Remove transcription feature 



---

### v1.612.0
Released: 2026-11-02T18:37:04Z

## What's Changed

 * Add a secondary findings consent step to the insurance flow 

 * Advance orders to pending approval when the consult is completed 

 * Apply dependency security updates 



---

### v1.611.0
Released: 2026-10-30T15:41:03Z

## What's Changed

 * Speed up HPO extraction 

 * Tag rebooked pre-test consult bookings 



---

### v1.610.0
Released: 2026-10-29T23:11:51Z

## What's Changed

 * Remove resource card 

 * Only send the insurance card with referrals 

 * Update temporality description to omit onset information 

 * Comparator page updates 



---

### v1.609.0
Released: 2026-10-29T16:45:01Z

## What's Changed

 * Sync patient phone number to sequencing orders 

 * Add in-network banner to insurance selection 

 * Remove hallmark phenotype and field value from the clinical document 



---

### v1.608.0
Released: 2026-10-28T17:08:20Z

## What's Changed

 * Clear stale portal booking when a referral is reissued 

 * Add EHR connection and sync foundations 

 * Mitigate Django REST Framework security advisories 

 * Update patient info header copy 

 * Update modal copy in the cancel and reschedule appointment flow 



---

### v1.607.0
Released: 2026-10-27T22:44:02Z

## What's Changed

 * Add citation support to HPO extraction 



---

### v1.606.0
Released: 2026-10-27T21:42:20Z

## What's Changed

 * Update insurance flow and consultation copy 

 * Allow updating the order contact phone number 

 * Increase real-time genetic counseling lead time from 15 to 30 minutes 

 * Reduce frontend bundle size 

 * Fall back to OCR for PDFs without a text layer 



---

### v1.605.0
Released: 2026-10-26T18:40:33Z

## What's Changed

 * Upgrade services to Python 3.12 

 * Apply dependency security updates 

 * Upgrade the HPO extraction model 

 * Update the real-time appointment confirmation page design 

 * Fix address autocomplete 



---

### v1.604.0
Released: 2026-10-23T20:36:56Z

## What's Changed

 * Internal improvements 



---

### v1.603.0
Released: 2026-10-23T19:55:01Z

## What's Changed

 * Add real-time genetic counseling appointments 



---

### v1.602.0
Released: 2026-10-23T18:44:28Z

## What's Changed

 * Map hemizygous genotypes to heterozygous in lab reports 

 * Improve form response query performance 



---

### v1.601.0
Released: 2026-10-23T16:22:08Z

## What's Changed

 * Fix the genetic tests page linking uploads to the wrong test 



---

### v1.600.0
Released: 2026-10-22T21:38:23Z

## What's Changed

 * Remove legacy intake flow 



---

### v1.599.0
Released: 2026-10-22T18:16:13Z

## What's Changed

 * Keep diagnosis search working when an external ontology service is unavailable 

 * Validate that the policy holder date of birth is in the past 



---

### v1.598.0
Released: 2026-10-21T23:50:16Z

## What's Changed

 * Internal improvements 



---

### v1.597.0
Released: 2026-10-21T23:02:28Z

## What's Changed

 * Remove the /referral intake page 

 * Route in-network insurance patients to the in-network lab 



---

### v1.596.0
Released: 2026-10-21T20:14:31Z

## What's Changed

 * Internal improvements 



---

### v1.595.0
Released: 2026-10-21T16:45:51Z

## What's Changed

 * Add back button to multistep intake 

 * Include comparator email in referral data 

 * Distrust compromised intermediate certificate authorities 



---

### v1.594.0
Released: 2026-10-20T21:23:39Z

## What's Changed

 * Prevent the chat assistant from asking about genetic testing 



---

### v1.593.0
Released: 2026-10-20T18:18:17Z

## What's Changed

 * Prevent lab report footnote rows from being parsed as variants 



---

### v1.592.0
Released: 2026-10-19T19:58:59Z

## What's Changed

 * Add missing security headers 

 * Fix conversation errors when the feedback flag is off 

 * Fix intake heading styles 

 * Fix comparator event association 

 * Add checkbox to auto-populate the first comparator's info with the user's 

 * Make Add to calendar events 30 minutes 

 * Update appointment length copy on the time picker 



---

### v1.591.0
Released: 2026-10-15T18:46:07Z

## What's Changed

 * Link the informed consent to the IRB-approved v06 PDF 



---

### v1.590.0
Released: 2026-10-15T17:23:24Z

## What's Changed

 * Switch to updated informed consent policies 

 * Record SMS consent collected during intake 

 * Replace the per-file upload limit with a single 8 MB PDF limit and clarify size errors 



---


---

# Changelog - Week of September 21, 2026

## Recent Releases

### v1.574.0
Released: 2026-09-17T17:11:27Z

## What's Changed

 * Fix patient name showing as "Probably Genetic" in cancellation emails 

 * Add seizure severity predictor 

 * Adding hearing loss profile predictor 

 * Add immunodeficiency severity predictor  

 * Add GDD Fit Predictor 

 * Add developmental regression fit predictor 

 * Implement new insurance profiles predictors dev metric 



---

### v1.573.0
Released: 2026-09-16T23:21:53Z

## What's Changed

 * Add comparators backend 

 * Email Input Spellcheck 

 * Make backfill_target_condition_v2 support limits 



---

### v1.572.0
Released: 2026-09-16T20:29:40Z

## What's Changed

 * Normalize Labs-Module contact-log slug so schedule events keep join_link 

 * Serialise PWN referral minting per form response 

 * Prevent orders from entering GC pre-test consult flow when sponsor does not require it 

 * Seed a health plan in the insurance E2E tests 

 * Adding Ambry as possible lab for the rest of insurance profiles 

 * Automate Ambry SFTP report ingestion 

 * Fix stuck-order recovery to actually use the corrected fabric case id 

 * Update elastic search terraform 

 * Add new referral:relevant_family_diagnosis event 

 * Patch medium-severity dependency advisories 


---


---

# Changelog - Week of September 14, 2026

## Recent Releases

### v1.571.0
Released: 2026-09-14T22:02:13Z

## What's Changed

* Add temporal to phenotyper depends_on
  
* Update ambry workflow to parse PDF properly

* Patch high-severity js-yaml, brace-expansion, and pyjwt advisories

* Finish the uv migration: make phenotyper Django tests runnable locally

* Fix oaklib-service build: semantic-sql databases moved off S3

* Reduce Ambry payload size

---

### v1.570.0
Released: 2026-09-11T16:21:26Z

## What's Changed

 * Added a new appointment dashboard

 * Fixed an issue where the verification challenge wouldn't reset after a form error

 * Rolled out split-phenotypes to all users

 * Internal Update

---

### v1.569.1
Released: 2026-09-10T23:43:04Z

- Internal Update

---

### v1.569.0
Released: 2026-09-10T20:18:30Z

## What's Changed

 * Add links between Sequencing Service and Symptom Checker in django admin

 * Fixed an issue affecting in-progress patient offerings

 * Update hooks and components in appointment dashboard

 * Support processing and submitting results from Ambry

 * Internal Update

## New Contributors

 * @jessica-pg made their first contribution in https://github.com/Probably-Genetic/Phenotyper/pull/5035


---

### v1.568.0
Released: 2026-09-09T18:25:12Z

## What's Changed

 * Appointments are now automatically marked as no-shows when a patient doesn't attend



---

### v1.567.1
Released: 2026-09-09T17:56:43Z

## What's Changed

 * Internal Update

 * Fixed the report status card so it hides once your report is ready



---

### v1.567.0
Released: 2026-09-09T16:19:47Z

## What's Changed

 * Internal Update

 * Improved reliability of saving insurance information after a network interruption

 * Fixed an issue where uploading an insurance card photo could fail



---

### v1.566.0
Released: 2026-09-08T23:10:13Z

## What's Changed

 * Improved error messages on flow pages and fixed an issue with stale review information

 * Added dashboard links and joining details to appointment calendar invites

 * Clarify alerts to users when saving insurance information fails

 * Added validation to ensure phone numbers follow US formatting rules

 * Added support for Global Privacy Control (GPC) signals to automatically opt out of marketing tracking

 * Internal Update



---


---

# Changelog - Week of September 07, 2026

## Recent Releases

### v1.565.0
Released: 2026-09-05T01:35:50Z

## What's Changed

 * Internal Update

---

### v1.564.0
Released: 2026-09-05T01:01:14Z

## What's Changed

 * Internal Updates
 * Update dependencies

---

### v1.563.0
Released: 2026-09-04T18:37:21Z

## What's Changed

 * Internal updates
 * Update internal testing
 * update sms consent copy for intake
 * Improve insurance routing based on if your insurance provider is in network


---

### v1.562.1
Released: 2026-09-04T05:57:57Z

* Internal updates

---

### v1.562.0
Released: 2026-09-01T22:06:49Z

## What's Changed

 * Internal updates

---

### v1.561.0
Released: 2026-08-28T20:52:25Z

## What's Changed

 * Internal updates

---

### v1.560.0
Released: 2026-08-27T22:55:21Z

## What's Changed

 * Internal updates

---

### v1.559.0
Released: 2026-08-27T00:02:14Z

## What's Changed

 * Internal updates

---

### v1.558.0
Released: 2026-08-25T22:11:30Z

## What's Changed

 * Remove default insurance appointment selection, users must now select time for insurance consultation


---

### v1.557.0
Released: 2026-08-24T21:53:49Z

## What's Changed

 * Internal Updates

---

### v1.556.0
Released: 2026-08-21T21:16:55Z

## What's Changed

 * Improve reliability of getting available consultation time slots from PWN


---

### v1.555.0
Released: 2026-08-20T18:29:58Z

## What's Changed

 *  Internal updates

---

### v1.554.0
Released: 2026-08-19T23:14:53Z

## What's Changed 

 * Update insurance calendar event to be 1 hour long

 * Send appointment confirmation email immediately after booking 

 * Add the option to add insurance appointment to Google, Outlook, or Apple calendar

 * Add information about how insurance consultation with occur, either over the phone or video call



---

### v1.553.0
Released: 2026-08-18T20:01:20Z

## What's Changed

 * Internal updates
 * Fix dashboard report ready card disappearing for some patients who were already went through intake
 * Fix issue where a blank appointment page was showing when trying to reschedule an appointment with PWN 



---

### v1.552.2
Released: 2026-08-17T23:24:22Z

- Internal updates

---

### v1.552.1
Released: 2026-08-15T15:34:33Z

- Internal updates

---

### v1.552.0
Released: 2026-08-13T22:55:30Z

## What's Changed

 * Empty message error feedback in conversation 

 *  Fixing e2e and updating PR template 

 * swap insurance consult modality default to phone 

 *  Self-recovering legacy form response processes 

 * Fix incorrect consent being submitted 



---

### v1.551.0
Released: 2026-08-13T17:58:50Z

## What's Changed

 * Add conversation locking mechanism for conversation to prevent multiple answers to a single question 

 * Add management commands to find and fix broken conversations 

 * Allan/pro 11663 resolving few questions loading slowly 

 *  Increasing timeout for post submit eligiblitiy loading page 



---


---

# Changelog - Week of August 24, 2026

## Recent Releases

### v1.550.0
Released: 2026-08-12T22:41:42Z

## What's Changed

* Include join link and conference type in telehealth emails

---

### v1.556.0
Released: 2026-08-21T21:16:55Z

## What's Changed

* Add order-documents S3 storage and document migration command skeleton
* Add internal documentation guidance
* Create how-to folder structure and reorganize setup files
* Clean dependencies
* Stop replaying stale consult statuses on every webhook
* Classify referral-not-schedulable causes and auto-reissue
* Recover booking-timeout failures instead of desyncing local state
* Invalidate the stale cached referral ID on reissue
* Bound the indefinite reissue-wait spinner
* Tag reissue mint failures so the frontend never redirects to telehealth partner
* Add static assets alias to the static assets distribution
* Improve infrastructure deployment scripts
* Add identity verification runbook and how-to guides
* Bring back pycurl, remove createcache table

---

### v1.555.0
Released: 2026-08-20T18:29:58Z

## What's Changed

* Add minimal CI stack for the insurance end-to-end test suite
* Clean up runbooks front end
* Add template for runbooks to docs
* Fix migration conflict
* Fix backend database migration

---

### v1.554.0
Released: 2026-08-19T23:14:53Z

## What's Changed

* Update end-to-end test framework and shared components for insurance redesign
* Refactor few questions consent
* Make calendar events 1 hour long
* Send appointment confirmation email immediately after booking
* Fix missing join link on pre-test consult schedule webhook
* Update end-to-end tests for insurance pages and embedded scheduler
* Remove stale full-flow insurance end-to-end tests
* Update packages to resolve security vulnerabilities
* Update end-to-end tests for dashboard paths
* Update end-to-end tests for live-redirect and full embedded-scheduler booking
* Update end-to-end tests for scheduler paths and workflow variants
* Offer Google/Outlook/Apple choice in Add to calendar
* Update end-to-end tests for eligibility matrix
* Update end-to-end tests for full-flow and assessments
* Add modality information to appointment .ics events
* Re-organize docs before making runbook changes

---

### v1.553.0
Released: 2026-08-18T20:01:20Z

## What's Changed

* Update security dependencies
* Remove label from send event
* Remove automated offering
* Track SMS marketing consent via Person post-save signal
* Report workflow should skip any invalid status code from reporting partner API
* Retry transient telehealth partner rate-limits on idempotent reads
* Fix card disappearing for report-ready users
* Allow for consent to be sent on few questions endpoint
* Add test-support endpoints for the insurance suite
* Fix blank appointment page after reschedule

---

### v1.552.2
Released: 2026-08-17T23:24:22Z

---

### v1.552.1
Released: 2026-08-15T15:34:33Z

---

### v1.552.0
Released: 2026-08-13T22:55:30Z

## What's Changed

* Add empty message error feedback in conversation
* Fix end-to-end tests and update PR template
* Swap insurance consult modality default to phone
* Self-recovering legacy form response processes
* Fix incorrect consent being submitted

---

### v1.551.0
Released: 2026-08-13T17:58:50Z

## What's Changed

* Add conversation locking mechanism to prevent multiple answers to a single question
* Add management commands to find and fix broken conversations
* Resolve few questions loading slowly
* Increase timeout for post-submit eligibility loading page

---

### v1.549.1
Released: 2026-08-12T20:28:49Z

## What's Changed

* Remove delayed intake override

---

### v1.549.0
Released: 2026-08-12T19:00:51Z

## What's Changed

* Send uploaded genetic test reports to the telehealth scheduler referral
* Insurance entry design updates

---

### v1.548.1
Released: 2026-08-12T05:24:35Z

## What's Changed

* Remove check for product offering feature flag on polling

---

### v1.548.0
Released: 2026-08-12T04:18:19Z

## What's Changed

* Frontend changes

---

### v1.547.0
Released: 2026-08-12T03:46:54Z

## What's Changed

* Backend changes

---

### v1.546.0
Released: 2026-08-12T03:17:04Z

## What's Changed

* Update hallmark phenotypes to prioritize insurance relevance
* Allow easier opening of the draft PR page
* Handle unexpected responses when the calendar endpoint returns an ics file

---

### v1.545.0
Released: 2026-08-11T21:37:56Z

## What's Changed

* Add "Add to Calendar" button to appointment scheduling
* Fix security vulnerabilities
* Send staging notifications to the staging channel
* Move every insurance redirect into one router
* Handle patient-facing data for missed/past appointments
* Deduplicate consult cancel webhooks on redelivery

---

### v1.544.0
Released: 2026-08-11T17:51:39Z

## What's Changed

* Fix stale question on conversation
* Fix reschedule styling
* Age of onset error states
* Prevent double-sending on frontend and improve backend idempotency
* Merge the insurance entry pages into one
* Retire the embedded-scheduler experiment

---

### v1.543.0
Released: 2026-08-08T02:42:16Z

## What's Changed

* Backfill diagnosis info in production
* Split the insurance form off the booking confirmation
* Force-resend contact event signal on lab partner consult reschedule
* Add lab workflow signal to force rerun

---

### v1.542.0
Released: 2026-08-07T23:32:48Z

## What's Changed

* Add backend for appointment calendar lookup and scheduler status
* Implement appointment page under dashboard layout and sidebar link
* Build cancel/reschedule actions on the appointment page

---

### v1.541.0
Released: 2026-08-07T01:37:28Z

## What's Changed

* Include cancel/join links and conference type on consult schedule webhooks

---

### v1.540.1
Released: 2026-08-06T23:45:57Z

---

### v1.540.0
Released: 2026-08-06T21:46:22Z

## What's Changed

* Remove skip-intervention-history AB test
* Update backend to allow for optional physician data
* Extend get status cancellation email
* Frontend for physician move
* Add end-to-end tests for physician move
* Fix insurance-physician page flow
* Add new predictor to LLM library for autism severity
* Add script to simulate the file upload pipeline locally
* Run autism severity predictor after chat with other insurance predictor
* Move universal file upload page
* Update lab routing to include moderate to profound routing
* Send autism growth event when anyone with autism comes through
* Short circuit autism severity routing if autism level diagnosis present
* Emit event on physician update
* Conversation feedback: eyebrow text

---

### v1.539.2
Released: 2026-08-06T01:31:59Z

---

### v1.539.1
Released: 2026-08-05T22:38:49Z

---

### v1.539.0
Released: 2026-08-04T18:26:20Z

## What's Changed

* Stop clipping the post-booking call-to-action on mobile
* Fix DisallowedHost header error for internal containers

---

### v1.538.0
Released: 2026-08-03T22:56:29Z

## What's Changed

* Update frontend and backend packages
* Update end-to-end tests for lab tests and hallmark phenotype changes
* Diagnosis history copy update
* Fix outdated package in shared library
* Add scheduler client cancel consult method
* Migrate legacy document validation results

---

### v1.537.0
Released: 2026-07-31T23:38:01Z

## What's Changed

* Reduce required fields on manual physician entry
* Remove lab tests page from intake flow and dashboard sidebar
* Remove family history question
* Split top level hallmark phenotypes AB Test

---

### v1.536.0
Released: 2026-07-30T00:49:33Z

## What's Changed

* Fix insurance card offerings
* Add testing lab to insurance qualify events
* Select initial time in scheduler
* Update the prompt for insurance predictor to v2
* Small UI changes for scheduler select

---

### v1.535.0
Released: 2026-07-29T17:41:51Z

## What's Changed

* MVP fix for appointment management
* Small cosmetic changes to scheduler
* Swap Age of Onset and Family History Questions
* Update HIPAA documentation

---

### v1.534.0
Released: 2026-07-28T20:51:03Z

## What's Changed

* Book-first insurance flow (functional page swap)
* Insurance flow — design & cosmetic polish
* Update packages to patch security advisories
* Stop blocking internal error URLs in frontend analytics
* Recompute eligibility on insurance missing info submit

---

# Changelog - Week of July 20, 2026                                                                                                                                                                         
                                                                                                                                                                                                            
## Recent Releases                                                                                                                                                                                          
                                                                                                                                                                                                            
### v1.527.1                                                                                                                                                                                                
Released: 2026-07-19T01:29:00Z                                                                                                                                                                              
                                                                                                                                                                                                            
## What's Changed                                                                                                                                                                                           
 * Save feature flag to local storage                                                                                                                                                                       
                                                                                                                                                                                                            
---                                                                                                                                                                                                         
                                                                                                                                                                                                            
### v1.527.0                                                                                                                                                                                                
Released: 2026-07-18T23:43:30Z                                                                                                                                                                              
                                                                                                                                                                                                            
## What's Changed                                                                                                                                                                                           
 * Refactor dashboard status cards                                                                                                                                                                          
 * Delayed Intake Survey Pages                                                                                                                                                                              
 * Analytics for Delayed Intake                                                                                                                                                                             
                                                                                                                                                                                                            
---                                                                                                                                                                                                         
                                                                                                                                                                                                            
### v1.526.0                                                                                                                                                                                                
Released: 2026-07-18T02:20:40Z                                                                                                                                                                              
                                                                                                                                                                                                            
## What's Changed                                                                                                                                                                                           
 * Release of new insurance predictor                                                                                                                                                                       
                                                                                                                                                                                                            
---                                                                                                                                                                                                         
                                                                                                                                                                                                            
### v1.525.0                                                                                                                                                                                                
Released: 2026-07-17T23:30:44Z                                                                                                                                                                              
                                                                                                                                                                                                            
## What's Changed                                                                                                                                                                                           
 * Keep insurance schedule button enabled once slots load                                                                                                                                                   
                                                                                                                                                                                                            
---                                                                                                                                                                                                         
                                                                                                                                                                                                            
### v1.524.0                                                                                                                                                                                                
Released: 2026-07-16T18:56:08Z                                                                                                                                                                              
                                                                                                                                                                                                            
## What's Changed                                                                                                                                                                                           
 * Change insurance copy to Policy Number (Member ID)                                                                                                                                                       
 * Improve server-side error handling                                                                                                                                                                       
                                                                                                                                                                                                            
---                                                                                                                                                                                                         
                                                                                                                                                                                                            
### v1.523.0                                                                                                                                                                                                
Released: 2026-07-15T23:11:49Z                                                                                                                                                                              
                                                                                                                                                                                                            
## What's Changed                                                                                                                                                                                           
 * Phone validation improvements                                                                                                                                                                            
 * Continue assessment feature                                                                                                                                                                              
 * Untouched phone validation on few questions page                                                                                                                                                         
 * Basic entry router                                                                                                                                                                                       
                                                                                                                                                                                                            
---                                                                                                                                                                                                         
                                                                                                                                                                                                            
### v1.522.2                                                                                                                                                                                                
Released: 2026-07-14T20:42:23Z                                                                                                                                                                              

## What's Changed
 * Fix frontend and backend phone validation

---

### v1.522.1
Released: 2026-07-14T00:06:49Z

## What's Changed
 * Fix phone number feature flag

---

### v1.522.0
Released: 2026-07-13T22:11:49Z

## What's Changed
 * Fix chat error message
 * Disable auto-offer for several programs

---

# Changelog - Week of July 13, 2026

## Recent Releases

### v1.521.0
Released: 2026-07-10T22:32:52Z

## What's Changed

 * Remove SSO Feature for further testing

 * Fix infinite sign-in redirect loop on forbidden deep links 

 * Add phone collection to account create 

 * Fix issue where users are getting stuck at the missing info page 

 * Resizing and positioning manual physician input modal to fit better on mobile


---

### v1.520.0
Released: 2026-07-09T02:42:40Z

## What's Changed

 * Updating dependencies

 * Properly resizing insurance card images before sending to PWN 

 * Fix text carryover on conversation 

 * Update insurance pathway copy



---

### v1.519.1
Released: 2026-07-07T05:59:21Z


 * Internal Updates


---

# Changelog - Week of July 06, 2026

## Recent Releases

### v1.519.0
Released: (pending)

## What's Changed

 * Update insurance eligibility
 * Limit insurance eligibility to patients in the US
 * Factor previous genetic testing into insurance eligibility
 * Don't show the insurance interstitial when a patient has no insurance
 * Stack insurance card buttons full-width on mobile
 * Show an "Upload image" label on the insurance card upload on mobile
 * Few Questions: show validation errors and scroll to the first one when you click Continue
 * Fix a missing document validation route
 * Fix spelling in patient-facing content
 * Internal updates

---

### v1.518.0
Released: 2026-06-30T18:02:15Z

## What's Changed

 * Improve manual physician entry in the Few Questions form
 * Validate the physician field when you move away from it
 * Internal updates

---

### v1.517.0
Released: 2026-06-29T18:09:23Z

## What's Changed

 * Add a manual address entry option to the address step
 * Show soft-launch messaging after an incentive payout
 * Redirect logged-out users to sign-in (and back) instead of hanging on the homepage
 * Fix the file upload page loading indefinitely when disabled by a feature flag
 * Internal updates

---

### v1.516.1
Released: 2026-06-27T01:05:22Z

## What's Changed

 * Internal updates

---

### v1.516.0
Released: 2026-06-26T18:28:47Z

## What's Changed

 * Internal updates

---

### v1.515.0
Released: 2026-06-26T16:41:32Z

## What's Changed

 * Add single sign-on (SSO) support
 * Internal updates

## New Contributors

 * Introducing @jleven!

---

### v1.514.0
Released: 2026-06-25T23:02:38Z

## What's Changed

 * Internal updates

---

### v1.513.0
Released: 2026-06-24T22:59:54Z

## What's Changed

 * Add a new insurance filter for congenital heart disease
 * Internal updates

---

### v1.512.0
Released: 2026-06-23T22:57:02Z

## What's Changed

 * Internal updates

---

### v1.511.0
Released: 2026-06-22T22:30:13Z

## What's Changed

 * Internal updates

---

### v1.510.0
Released: 2026-06-22T21:47:18Z

## What's Changed

 * Update copy on the insurance authorization intro page
 * Update copy on the appointment set-up page
 * Stop using patient-provided symptoms in insurance smart filters
 * Fix orders being dropped while a questionnaire is still pending
 * Internal updates

---

# Changelog - Week of June 22, 2026

## Recent Releases

### v1.509.0
Released: 2026-06-18T16:54:46Z

## What's Changed

 * Fix sentence case
 * Add eligibility check via product offerings
 * Gate insurance reimbursement on supported states
 * Fix multi-patient insurance interstitial and dashboard patient-switch bugs

---

### v1.508.0
Released: 2026-06-16T15:52:03Z

## What's Changed

 * Disable the smart filter for the skeletal profile

---

### v1.507.0
Released: 2026-06-15T16:19:12Z

## What's Changed

 * Internal updates

---

### v1.506.0
Released: 2026-06-12T21:19:29Z

## What's Changed

 * Fix object source and EHR source relationship
 * Internal updates

---

### v1.505.0
Released: 2026-06-11T17:07:07Z

## What's Changed

 * Improve sequencing service fallback into start and select
 * Internal updates

---

### v1.504.0
Released: 2026-06-11T05:12:51Z

## What's Changed

 * Add insurance referral profile
 * Internal updates

---

### v1.503.0
Released: 2026-06-10T23:19:26Z

## What's Changed

 * Pre-generate patient document on form submission
 * Add eligibility calls to frontend
 * Internal updates

---

### v1.502.0
Released: 2026-06-09T19:44:39Z

## What's Changed

 * Filter lab tests out of genetic history endpoint
 * Internal updates

---

# Changelog - Week of June 08, 2026

## Recent Releases

### v1.501.0
Released: 2026-06-06T00:17:35Z

## What's Changed

 * Internal Updates 



---

### v1.500.0
Released: 2026-06-05T21:52:34Z

## What's Changed

 * Dont send emails for past appointments 

 * Cap insurance card upload at 5 MB 

 * Internal Updates



---

### v1.499.0
Released: 2026-06-05T07:25:36Z

## What's Changed

 * Enable updated insurance embedded scheduler 

 * Accept Canadian addresses during intake flow 

 * Internal Updates 



---

### v1.498.0
Released: 2026-06-02T23:04:05Z

## What's Changed

 * Fix analytics call causing timeouts and gunicorn crashes

 * Update more dependencies 

 * Creating APIs for custom insurance scheduling

 * Remove confusing thank you message from ChatPG conversation completion

 * Add tracking suppprt for pwn reffereals

 * Internal Updates



---


---

# Changelog - Week of June 01, 2026

## Recent Releases

### v1.497.0
Released: 2026-05-28T22:47:27Z

## What's Changed

 *  Remove patient medical data table 

 *  Improvements to insurance reimbursement

 *  General improvements and updates to our back-end system



---

### v1.496.0
Released: 2026-05-28T16:45:04Z

## What's Changed

 *  Small bug fixes



---

### v1.495.0
Released: 2026-05-27T21:16:15Z

## What's Changed

 *  Improvements to our internal database tables



---

### v1.494.0
Released: 2026-05-27T18:41:47Z

## What's Changed

 * Small UI improvements

 * Improvments for submitting insurance information to our PWN partner

 * Improvements for our workflow system

 * Fix for physician system

 * Updates for Rosetta patients and genetic counsellors



---

### v1.493.0
Released: 2026-05-26T20:14:14Z

## What's Changed

 * Fix for referrals getting stuck

 * Fix for Psomagen kit-mailing

 * Improvements to our internal database tables

 * Updates for HPO terms in Fabric analysis 

 * Shortened questions to ~150 characters max 

## New Contributors

 * Introducing @ivyfriedman-pg!


---


---

# Changelog - Week of May 25, 2026

## Recent Releases

### v1.492.0
Released: 2026-05-22T23:17:19Z

## What's Changed

 * Fixed race condition in form response state

 * Added monitoring for patient synthesis generation and verification

 * Improved verification prompt



---

### v1.491.1
Released: 2026-05-22T18:30:12Z

## What's Changed

 * Fixed lab scheduler authentication and appointment booking

 * Fixed bug where confidence value is returned as null



---

### v1.491.0
Released: 2026-05-22T17:19:53Z

## What's Changed

 * Added synthesis verification

 * Added patient synthesis triggers

 * Fixed error when submitting long clinical notes

 * Fixed import error on frontend when there's stale browser cache

 * Updated patient document PDF to use new synthesis sections



---

### v1.490.0
Released: 2026-05-21T22:14:45Z

## What's Changed

 * Added API to trigger patient synthesis generation

 * Updated insurance questions



---

### v1.489.0
Released: 2026-05-21T15:47:58Z

## What's Changed

 * Reduced scheduled appointment email reminder timer from 30 mins to 5 mins

 * Added patient summary synthesis

 * Added family history synthesis

 * Connected insurance information to form responses

 * Added medical necessity synthesis



---

### v1.488.0
Released: 2026-05-20T17:39:22Z

## What's Changed

 * Updated agents configuration

 * Added fallback to patient-submitted NPI

 * Updated symptom select mobile styling

 * Updated ethnicities dropdown styling

 * Added validation on blur

 * Added validation warnings on few-questions page

 * Abstracted breakpoint type



---

### v1.487.0
Released: 2026-05-18T22:34:49Z

## What's Changed

 * Reduced AI-generated questions from 14 to 10 (16 total)

 * Reduced non-critical error noise

 * Improved handling of missing physician data

 * Fixed patient ID not showing on consent refresh

 * Fixed processing of unsupported file formats

 * Improved handling of previously answered questions



---

# Changelog - Week of May 18, 2026

## Recent Releases

### v1.486.0
Released: 2026-05-15T19:09:17Z

## What's Changed

 * Fixed a date filter error in the patient handoff document

 * Improved layout and organization of the patient handoff document — reorganized symptom categories, updated formatting, and refined patient information ordering



---

### v1.485.0
Released: 2026-05-14T23:33:22Z

## What's Changed

 * Updated copy for duo and trio testing options

 * Corrected symptom mappings for affected patient conversations

 * Improved dashboard to show more relevant status cards based on the patient's testing pathway



---

### v1.484.0
Released: 2026-05-13T18:00:47Z

## What's Changed

 * Fixed an issue where some patients completing consent were not being routed correctly to schedule their appointment

 * Improved eligibility evaluation accuracy

 * Internal reliability improvements



---

### v1.483.0
Released: 2026-05-13T02:09:53Z

## What's Changed

 * Fixed a race condition that could cause errors when patients navigated to the appointment scheduling page



---

### v1.482.0
Released: 2026-05-12T22:59:57Z

## What's Changed

 * Internal update



---

### v1.481.0
Released: 2026-05-12T19:03:05Z

## What's Changed

 * Fixed an issue where patients navigating directly to a URL could be unexpectedly redirected

 * Fixed a missing consent checkbox on the insurance pathway missing data page

 * Internal reliability and error monitoring improvements



---

### v1.480.0
Released: 2026-05-11T22:00:42Z

## What's Changed

 * Internal update



---

### v1.479.0
Released: 2026-05-11T17:02:16Z

## What's Changed

 * Fixed appointment scheduling authentication and improved handling for internal test accounts

 * Dependency security updates



---

### v1.478.0
Released: 2026-05-08T18:12:57Z

## What's Changed

 * Patients who have had whole exome or whole genome sequencing in the past 12 months do not qualify for testing

 * Fixed an issue where navigating directly to a page via URL could cause an unexpected redirect

 * Internal reliability improvement



---

### v1.477.0
Released: 2026-05-07T05:29:41Z

## What's Changed

 * Internal update



---

### v1.476.0
Released: 2026-05-07T01:34:34Z

## What's Changed

 * Consent terms are now linked as a PDF rather than displayed inline, reducing visual clutter and making it easier to spot form errors

 * Improved accuracy of eligibility evaluation — eligibility is now determined only after symptom extraction is fully complete

 * Streamlined the age of onset questions in chat — only the most relevant symptoms are shown (up to 5), reducing the number of questions patients need to answer

 * Simplified the age of onset page by removing the rarely-used "age of resolution" field

 * Updated insurance eligibility logic to support conditions requiring multiple specific symptoms



---

### v1.475.0
Released: 2026-05-05T18:42:03Z

## What's Changed

 * Revamped insurance eligibility evaluation with improved logic and better-organized condition tiers

 * Internal updates



---

### v1.474.0
Released: 2026-05-01T21:58:54Z

## What's Changed

 * Appointment confirmation emails now include a calendar invite (.ics) that automatically integrates with Gmail, Outlook, and other calendar apps

 * Improved reliability of the appointment scheduling flow

 * Internal updates and cleanup



---

### v1.473.0
Released: 2026-04-28T19:02:43Z

## What's Changed

 * Renamed "Submit" button to "Continue" on the file upload page for clearer guidance

 * Internal updates



---


---

# Changelog - Week of April 27, 2026

## Recent Releases

### v1.472.0
Released: 2026-04-23T19:03:21Z

## What's Changed

 * Internal update



---

### v1.471.1
Released: 2026-04-22T23:20:30Z

## What's Changed

 * Internal update

 * Improved reliability of file uploads



---

### v1.471.0
Released: 2026-04-21T21:52:23Z

## What's Changed

 * Internal update

 * Updated support support for duo and trio testing



---

### v1.470.0
Released: 2026-04-21T16:18:37Z

## What's Changed

 * Internal update

 * Updated upload button label to "file"



---


---

# Changelog - Week of April 20, 2026

## Recent Releases

### v1.469.0
Released: 2026-04-17T23:42:39Z

## What's Changed

 * Frontend vulnerability updates 

 * Consent hotfix 

 * Remove unneeded logging

 * Update UI on duo/trio page


---

### v1.468.0
Released: 2026-04-15T18:08:24Z

## What's Changed

 *  New events created

 *  Update frontend deps 

 *  Backend security updates

 *  Remove unneeded logging



---

### v1.467.0
Released: 2026-04-14T22:41:40Z

## What's Changed

 * Improved logging visibility

 * Added new tracking metrics
 
 * Fix e2e tests

 *  Update biotech portal sponser orders

 *  UI fixes


---


---

# Changelog - Week of April 13, 2026

## Recent Releases

### v1.466.1
Released: 2026-04-10T23:43:57Z

## What's Changed

 *  Insurance flow improvements  



---

### v1.466.0
Released: 2026-04-10T22:32:43Z

## What's Changed
 * E2E improvements
 * Retool update

---

### v1.465.0
Released: 2026-04-09T18:42:24Z

## What's Changed

 *  fix physician autocomplete required validation 

 *  Disable persistent DB connections in local phenotyper dev 

 * Reskin landing page 

 *  Delete incentive payment if user become uneligible for arpah 

 *  Updating address search on physician pop up and dashboard 

 * Support `--profile` on the s3 search command 

 * update dv prompt to exclude non-variant tests 



---

### v1.464.0
Released: 2026-04-07T23:55:02Z

## What's Changed

 *  Adding event for arpah eligible change
 *  Migration of some older frontend components
 *  Fabric integration updates



---

### v1.463.2
Released: 2026-04-07T17:09:43Z

## What's Changed

 *  Fixing supressed error name to exception 



---

### v1.463.1
Released: 2026-04-07T16:43:38Z

## What's Changed

 * Bugfixes and consent updates

---

### v1.463.0
Released: 2026-04-06T23:11:33Z

## What's Changed

 * Storybook updates
 * Form functionality updates 
 * Update E2E tests

---

# Changelog - Week of April 06, 2026

## Recent Releases

### v1.462.1
Released: 2026-04-04T00:39:13Z

## What's Changed

 * Bug fixes

---

### v1.462.0
Released: 2026-04-03T21:35:46Z

## What's Changed

 *  Updated Autocomplete component

 *  Extended internal API

 *  Added support for overriding patient status

 *  Extra support for duo/trio insurance testing

 *  Extra support for creating referrals



---

### v1.461.0
Released: 2026-04-02T22:48:07Z

## What's Changed

 * Insurance duo/trio recommended badge 

 * Removed review page 

 * Updated Textarea component

 * Update backend dependencies

 * Fix for PWN workflows not being found when appointments are cancelled  



---

### v1.460.0
Released: 2026-04-01T23:58:53Z

## What's Changed

 * Updated Autocomplete component

 * Updated Radio Group component

 * Updated Checkbox component

 * Updates for product offerings

 * Fix sign out issue

 * Re-enabled duo-trio insurance testing

 * General stability updates 

 * Update Focus styling for form components

 * Updates for our event handler



---

### v1.459.0
Released: 2026-04-01T18:09:22Z

## What's Changed

 *  Fixed issue with logged in email notification

 *  Removed facial file upload from review page

 *  Improved offerings for biopharma programs



---

### v1.458.0
Released: 2026-03-31T20:08:40Z

## What's Changed

 * Improved Button sizing

 * Changed color of link for physicians 

 * Improved offerings for insurace program

 * Improved testing

 * Updated upstream dependencies

 * Updated progress bar to match brand



---

### v1.457.0
Released: 2026-03-30T21:48:15Z

## What's Changed

 * Stability improvments

 * Improved file upload

 * Improved conversation for rare genetic diseases



---


---

# Changelog - Week of March 30, 2026

## Recent Releases

### v1.456.2
Released: 2026-03-28T01:17:05Z

## What's Changed

 * Update Iterable variables
 * Update physician search

---

### v1.456.1
Released: 2026-03-28T00:09:44Z

## What's Changed

 *  Hotfix for PWN schedule event 

---

### v1.456.0
Released: 2026-03-27T22:13:16Z

## What's Changed

 * Eligibility scaffolding and updates
 * New E2E feature integration updates
 * Fix Mobile get started page
 * Add datetime utils, timezone aware scheduling event data
 * update intake flow header for mobile
 * Intake updates for button + heading sizing
 * Replace more instances of old user/me call

---

### v1.455.0
Released: 2026-03-26T21:03:28Z

## What's Changed

 * Use navigate instead of redirect 
 * Fixing duplicated fn in oaklib
 * Internal oaklib package updates
 * Format "get started" page
 * Fix bug where delting one diagnosis deletes all in selection
 * Update text component
 * Button updates, styling fixes
 * Disable screenshot on testing. Might fix.

---

### v1.454.1
Released: 2026-03-25T16:37:38Z

## What's Changed

 * Hotfix update BROAD_VCF_FILE_NAME 

---

### v1.454.0
Released: 2026-03-25T00:26:02Z

## What's Changed

 * Add badge component 
 * Update genetic history copy

---

### v1.453.0
Released: 2026-03-24T20:59:35Z

## What's Changed

 * Update e2e to match current frontend
 * Updating some styling on file upload page
 * Removing has_verified_genetic_test_history from patient type /me api
 * Insurance pathway updates
 * Add another React dep for query to avoid race condition on conversation gate

---

### v1.452.0
Released: 2026-03-24T17:54:29Z

## What's Changed

 * Doc Val prompt improvements 
 *  Hook for post submit navigation


---

### v1.451.0
Released: 2026-03-24T16:31:40Z

## What's Changed

 *  After review go to dashboard if has valid genetic doc 
 *  Fixing genetic test file upload page showing skip instead of continue
 * Fix missing / incorrectly styled back buttons
 *  Flake8 GH action
 *  Better organizing self reported tests in me api
 * Remove conversation page blocker

---

### v1.450.0
Released: 2026-03-23T16:31:21Z

## What's Changed

 *  Add flake8 to precommit + config 
 * chore(deps): bump docker/build-push-action from 6 to 7
 * chore(deps): bump aquasecurity/trivy-action from 0.34.1 to 0.35.0
 * chore(deps): bump codecov/codecov-action from 5.5.2 to 5.5.3
 *  /me api now includes flag if patient has valid genetic doc
 * chore(deps): bump pnpm/action-setup from 4 to 5

---

### v1.449.0
Released: 2026-03-19T21:32:54Z

## What's Changed

 * Check for informed consent 
 *  Update patient consent
 * chore(deps): bump docker/metadata-action from 5 to 6
 * chore(deps): bump actions/setup-node from 6.2.0 to 6.3.0
 * chore(deps): bump dopplerhq/cli-action from 3 to 4
 * chore(deps): bump docker/setup-buildx-action from 3.12.0 to 4.0.0
 *  Product offerings scaffold & core types
 * Remove NPI number requirement, disable pdf tampering check
 * Update tests for conversation respond, E2E
 * fix: validate person name before creating PWN insurance order

---

### v1.448.0
Released: 2026-03-18T21:06:16Z

## What's Changed

 * Remove multi-patient feature flag frontend 
 *  updating InterventionHistoryFreeTextQuestion copy
 *  Fix insurance import issue



---

### v1.447.0
Released: 2026-03-18T19:49:14Z

## What's Changed

 * Prime Dragon button sizes 
 * Add muscle weakness to hallmark phenotypes
 * style: Update insurance consent alert copy and design to match mockups
 *  Adding support for soft launch milestone
 *  Filter rare diseases from chat messages
 * Fix CNV status for Broad orders
 *  Fixing import bug
 *  adding set coockie to dev/staging intake page
 *  Fix pdf library regression, rollback manual error handling
 * White status card backgrounds
 *  Removing identity and incentive feature flags
 *  Chatpg condition filter list for aprah soft launch
 *  Mark apra soft launch eligible for payment
 *  Ensuring base disease ids are also included + adding log content
 * Add paid research copy to get started page
 * Allow Images for Document Validation

---


---

# Changelog - Week of March 16, 2026

## Recent Releases

### v1.446.0
Released: 2026-03-12T23:27:23Z

## What's Changed

 *  Internal changes



---

### v1.445.1
Released: 2026-03-12T01:54:34Z

## What's Changed

 * UI hotfix for infinite load on duo / trio testing


---

### v1.445.0
Released: 2026-03-11T21:33:43Z

## What's Changed

 * Fix Sequencing Service bug

 * API updates

 * Database changes

 * User feedback on file deletion



---

### v1.444.2
Released: 2026-03-11T00:20:11Z

## What's Changed

 * UI updates

 * API dependency changes



---

### v1.444.1
Released: 2026-03-10T23:45:15Z

 * Internal Updates

---

### v1.444.0
Released: 2026-03-10T16:43:16Z

## What's Changed

 * Database updates

 * Internal API changes



---


---

# Changelog - Week of March 09, 2026

## Recent Releases

### v1.443.1
Released: 2026-03-06T20:48:43Z

 * Bug fixes

---

### v1.443.0
Released: 2026-03-04T19:52:03Z

## What's Changed

 * Internal tooling updates

---

### v1.442.0
Released: 2026-03-04T00:18:46Z

## What's Changed 

 * Removing legacy code 

 * Reducing size of our docker builds 

 * Update dependency packages to address external vulnerabilities 

 * Fixing bug in PDF parsing 

 * Add keyboard navigation to dashboard sidebar 

---

### v1.441.0
Released: 2026-03-02T18:52:11Z

## What's Changed

 * Updates to front-end to follow Web Content Accessibility Guidelines (WCAG) standard  

 * Dependency updates

 * Internal tooling updates 

---

### v1.440.0
Released: 2026-02-28T01:40:54Z

## What's Changed

 * Internal Update 

---

### v1.439.0
Released: 2026-02-28T00:18:59Z

## What's Changed

 * Add get started intro page at the begining of intake 

 * Fix user state not getting resolved properly 

 * Update dependencies to address external vulnerabilities 

 * update insurance completion pricing experiment UI 


---

### v1.438.1
Released: 2026-02-27T07:19:17Z

 * Internal updates

---

### v1.438.0
Released: 2026-02-26T22:58:17Z

## What's Changed

 * Adding UI component for Document Validation status card 

 * Fixing bug where genetic history was sometimes deleted when new changes came in

 * Fix state management in insurance to prepare for multi-patient per user support  

 * Fix sequencing service bug



---

### v1.437.0
Released: 2026-02-26T00:38:07Z

## What's Changed

 * Update dependencies to address external vulnerabilities    

 * Backend improvements to support Document Validation 


---

### v1.436.0
Released: 2026-02-25T00:00:29Z

## What's Changed

 * Updates to front-end to follow Web Content Accessibility Guidelines (WCAG) standard 

 * Bug fix to get the correct patient now that a single user can have multiple patients 

 * Update dependencies to address external vulnerabilities  


---

### v1.434.0
Released: 2026-02-23T19:37:24Z

## What's Changed

 * Updates to front-end to follow Web Content Accessibility Guidelines (WCAG) standard

 * Small UI updates for the identity verification feature

 * Improving address autocommplete styling   



---


---

# Changelog - Week of February 23, 2026

## Recent Releases

### v1.433.0
Released: 2026-02-20T21:11:24Z

## What's Changed

 * Updating hydra tooling to better support async
 * Updates to identity verification service
 * Incentive updates
 * Bugfixes for patient deletes
 * New address lookup component

---

### v1.432.0
Released: 2026-02-19T23:50:59Z

## What's Changed

 * Component UI/UX update for new questions and accessibility
 * Removing trailing slash from identity forwarding symptom-checker api 
 * New question API integration
 * New events
 * Bugfixes for identity and add patient features
 * Sequencing updates
 * chore(deps): bump aquasecurity/trivy-action from 0.33.1 to 0.34.0 
 * Bugfix for hallmark phenotypes
 * Collapsible dashboard menu on mobile 

---

### v1.431.2
Released: 2026-02-19T21:54:44Z

- Removing trailing slash from identity forwarding symptom-checker api — @probably-thomas  
- Refactoring and improving errors in identity service — @probably-thomas  
-  Identity fix ups 1 — @probably-thomas  
-  Identity loading button — @probably-thomas  


---

### v1.431.1
Released: 2026-02-18T04:17:57Z



---

### v1.431.0
Released: 2026-02-17T21:31:08Z

## What's Changed

 *  Identity additional error handling 

 *  Identity account page section 

 *  Adding test data to test stripe identity in dev/staging 

 *  Fix for patient age in chat summary 

---

### v1.430.1
Released: 2026-02-14T00:45:22Z

## What's Changed

 * Update docker actions 



---

### v1.430.0
Released: 2026-02-13T22:45:24Z

## What's Changed

 * Event handling upgrades 
 * Incentives analytics 
 * Incentive payment history updates
 * New component updates

---

### v1.429.0
Released: 2026-02-13T17:19:12Z

## What's Changed

 * UX/UI Design updates
 * Adding new model for inentive payments 

---

### v1.428.0
Released: 2026-02-12T17:16:23Z

## What's Changed

 * Updates to add multiple patients 
 * Update E2E testing
 * Frontend query logic updates
 * User file upload event handling 
 * Login fixes
 *  Identity metrics 
 * Sentry and internal tooling updates
 * Adjust settings for temporal tasks 
 *  Adding identity verification section component for account page 
 *  Fix unexpected `None` on EHR 
 * Incentives integration updates
 * Async bugfixes

## New Contributors

 * @eng-probably-genetic made their first contribution in https://github.com/Probably-Genetic/Phenotyper/pull/3964


---

# Changelog - Week of February 09, 2026

## Recent Releases

### v1.427.1
Released: 2026-02-05T17:28:34Z



---

### v1.427.0
Released: 2026-02-04T22:14:33Z

## What's Changed

 * Fix insurance tracking 

 * Fix Sentry sourcemaps, optimize bundle sizes 

 *  Add patient to existing user backend 

 *  Update dependencies

 *  Sentry testing updates

 *  Fix node tooling

 *  Reverting front-end update to fix some styling issues



---

### v1.426.0
Released: 2026-02-03T17:13:39Z

## What's Changed

 *  1-many patient switcher on dashboard 


---

### v1.425.0
Released: 2026-02-03T01:22:43Z

## What's Changed

 * Identity webhook in progress status 

 * fix:  scroll to top on insurance interstitial 

 *  Updating copy of identity validation cards 

 *  Updating urllib3 

 *  Bugfix: NPC Smart Filter not firing 



---


---

# Changelog - Week of February 02, 2026

## Recent Releases

### v1.424.0
Released: 2026-01-31T02:51:19Z

## What's Changed

 * Internal tooling updates
 * Front-end updates to prepare for multi patient per user support
 * add insurance interstitial that conditionally appears after new user complete the intake processes

---

### v1.423.2
Released: 2026-01-30T19:02:37Z

## What's Changed

 *  Disabling stripe in front-end since it isn't used yet and is causing some errors to pop-up 

---

### v1.423.1
Released: 2026-01-30T17:17:37Z

## What's Changed

 * Fix bug in EHR search 

---

### v1.423.0
Released: 2026-01-29T19:47:50Z

## What's Changed

 *  Adding support for stripe identity validation in front-end 
 *  Adding support for new disease program 

---

### v1.422.0
Released: 2026-01-28T18:59:16Z

## What's Changed

 * Fix PWN management command 

 *  Adding new models and apis for creating identity verification 
 *  Remove panel analysis from WGS tests 
 *  Backend changes to support a user being able to manage multiple patients  

---

### v1.421.0
Released: 2026-01-27T18:00:46Z

## What's Changed

 * Switch to use pnpm 
 * Update internal tooling
 * Fix bug with supplying to proper shipping address to Broad institute
 * Fix bugs in insurance workflow  

---

### v1.420.0
Released: 2026-01-26T20:10:36Z

## What's Changed

 * Internal Updates and tooling bug fixes
 * Fixing changelog ask time to be 9am PST not UTC  

---


---

# Changelog - Week of January 26, 2026

## Recent Releases

### v1.419.0
Released: 2026-01-24T08:25:49Z

## What's Changed

 * Internal updates


---

### v1.418.0
Released: 2026-01-23T23:30:35Z

## What's Changed

 * Backend integration updates

 * Internal updates

 * UI bug fixes


---

### v1.417.3
Released: 2026-01-23T00:39:11Z

## What's Changed

 * Internal updates


---

### v1.417.2
Released: 2026-01-22T23:32:11Z

## What's Changed

 * Internal updates


---

### v1.417.1
Released: 2026-01-22T21:13:59Z

## What's Changed

 * Internal updates


---

### v1.417.0
Released: 2026-01-21T23:34:38Z

## What's Changed

 * UI updates


---

### v1.416.0
Released: 2026-01-21T19:46:41Z

## What's Changed

 * Internal updates

 * Rollback UI changes

 * UI updates

 * Update package versions



---

### v1.415.1
Released: 2026-01-21T06:28:47Z

## What's Changed

 * Internal updates


---

### v1.415.0
Released: 2026-01-16T21:55:35Z

## What's Changed

 * Bug fixes

 * Remove depricated services

 * UI updates


---

### v1.414.1
Released: 2026-01-14T19:57:33Z

## What's Changed

 * Internal updates


---

### v1.414.0
Released: 2026-01-13T22:45:02Z

## What's Changed

 * Additional metrics

 * Backend updates

 * Upgrade internal tooling


---


---

# Changelog - Week of January 12, 2026

## Recent Releases

### v1.413.2
Released: 2026-01-10T05:00:01Z

## What's Changed

 * Insurance updates



---

### v1.413.1
Released: 2026-01-10T03:53:53Z

## What's Changed

 * Insurance updates



---

### v1.413.0
Released: 2026-01-09T22:59:09Z

## What's Changed

 * Insurance updates



---

### v1.412.0
Released: 2026-01-09T21:17:11Z

## What's Changed

 * Broad integration updates

 * Dashboard Status Cards 
 
 * Update Dockerfiles

 * Update logic for PWN contact scheduled 



---

### v1.411.4
Released: 2026-01-09T05:20:16Z

## What's Changed

 * Internal updates


---

### v1.411.3
Released: 2026-01-09T01:42:25Z

## What's Changed

 * Internal updates


---

### v1.411.2
Released: 2026-01-08T22:54:14Z

## What's Changed

 * Resolve vulnerabilities

 * UI bug fixes and enhancements

 * Update insurance checks

 * Docker changes


---

### v1.411.1
Released: 2026-01-07T06:04:12Z

## What's Changed

 * Internal updates


---

### v1.411.0
Released: 2026-01-06T18:06:52Z

## What's Changed

 *  Disabling legacy service 



---

### v1.410.0
Released: 2026-01-06T00:31:54Z

## What's Changed

 * CI/CD Updates

 * Bug Fixes

 * Update packages

 * Backend integration updates


---

# Changelog - Week of January 05, 2026

## Recent Releases

### v1.409.2
Released: 2026-01-03T05:49:02Z

 * Fix bug in accepting form consent feature

---

### v1.409.1
Released: 2025-12-25T01:27:43Z

## What's Changed

 *  Release dynamic file upload feature 



---

### v1.409.0
Released: 2025-12-24T23:33:53Z

## What's Changed

 *  Preparing for dynamic file upload request feature release 

 *  Improving dynamic file upload request text wording

 *  Add reply-to email to Docuseal submission creation



---

### v1.408.0
Released: 2025-12-23T17:45:53Z

## What's Changed

 *  Update pre & post genetic counseling scheduling links 


---

### v1.407.1
Released: 2025-12-23T02:00:21Z

## What's Changed

 * Fxing upload file bug 



---

### v1.407.0
Released: 2025-12-22T22:09:02Z

## What's Changed

 *  Updating date of birth input  

 *  Updating malware scanning for uploaded files 

 *  Update Metabase image 

 *  Patient Consent Frontend 

 *  Preparing for dynamic file upload request release



---


---

# Changelog - Week of December 15, 2025

## Recent Releases

### v1.406.0
Released: 2025-12-12T22:23:10Z

## What's Changed

 *  Internal changes

 *  Migrate functionality to new backend

 *  Tooling updates for compliance

 *  UI enhancements to support new functionality


---

### v1.405.2
Released: 2025-12-12T04:41:33Z

 * Internal changes


---

### v1.405.1
Released: 2025-12-12T03:33:33Z

 * Internal changes


---

### v1.405.0
Released: 2025-12-11T01:26:22Z

## What's Changed

 * Adding functionality to new backend

 * Backend versioning changes

 * Internal changes


---

### v1.404.0
Released: 2025-12-09T23:29:16Z

## What's Changed

 * Internal changes

 * Improved error tracking

 * Linting updates
   
 * Migrate functionality to new backend

 * Package versioning for compliance

 * Request forwarding for inter-service communication

 * Setup integrations in new backend
  
 * Trainer enhancements

 * UI bug fixes




---


---

# Changelog - Week of December 08, 2025

## Recent Releases

### v1.403.0
Released: null

## What's Changed

 * Updating Frontend tests in CI/CD 

 * Internal Updates

---

### v1.402.1
Released: 2025-12-06T00:49:41Z

 * Interal updates

---

### v1.402.0
Released: 2025-12-04T21:33:30Z

## What's Changed

 * Internal updates

 * Fixing typo in ChatPG Chat question 


---

### v1.401.0
Released: 2025-12-04T19:43:58Z

## What's Changed

 *  Updating Alpha Mannosidosis predictor logic to include developmental delay

---

### v1.400.0
Released: 2025-12-04T17:10:58Z

## What's Changed

 * Updating packages and running audit fix for front-end 

 * Fix e2e test 

 * Adding new internal APIs

 * Fix for medicare/medicaid getting required for trainer intake



---

### v1.399.2
Released: 2025-12-04T01:50:40Z

 * Internal updates


---

### v1.399.1
Released: 2025-12-02T23:07:48Z

## What's Changed

 *  Update intake form text 

---

### v1.399.0
Released: 2025-12-02T22:16:23Z

## What's Changed

 * Fixed custom modal bug where close button did nothing

 * Fix EHR error on patient dashboard page

 * Configure new front-end theme with correct font-family 

 * Adding JWT auth via email otp 

 * Package updates

 * Add new flow to insurance testing

 * Fixing database url in staging envrionment 

 * Updating auto E2E tests



---

### v1.398.0
Released: 2025-11-26T22:27:34Z

## What's Changed

 * Configuring new react component library for front-end 

 * Release new patient dashboard design 

 * Fix issue where the PG logo is not visible in some emails

 * Created new UTM campaign



---


---

# Changelog - Week of November 24, 2025

## Recent Releases

### v1.397.0
Released: 2025-11-22T00:46:17Z

## What's Changed

 *  Insurance updates
 *  Internal update to frontend libraries
 *  Fix bug in Fabric integration
 *  Fix bugs in Broad integration
 *  Fix bug with internal ordering service
 *  Fix bug with testing in New York State
 

---

### v1.396.0
Released: 2025-11-19T23:05:20Z

## What's Changed

 *  Internal update for Fabric integration


---

### v1.395.1
Released: 2025-11-19T00:21:32Z

## What's Changed

 *  Update requests library to address vulnerabilities
 *  Internal infra configuration


---

### v1.395.0
Released: 2025-11-18T22:23:39Z

## What's Changed

 *  Prevent insurance referral deletion on form response deletion for audit purposes
 *  Changes to PWN integration
 *  Internal tooling updates
 *  Event log for insurance referrals 
 *  Updating certifi, joserfc, idna to address vulnerabilities 
 *  Expose docker port for new backend service 
 *  management command to backfill amended reports


---

### v1.394.0
Released: 2025-11-17T22:01:05Z

## What's Changed

 *  Upload HIPAA and patient history to PWN
 *  Fix internal issue with patient files 


---


---

# Changelog - Week of November 17, 2025

## Recent Releases

### v1.393.0
Released: 2025-11-14T22:59:31Z

## What's Changed

 *  Local development VSCode improvements
 *  Support for multiple signers on documents
 *  Released multi-modal file upload service
 *  Add production docuseal template ids 



---

### v1.392.0
Released: 2025-11-13T19:07:24Z

## What's Changed

 *  Adding aws alarms in preparation to launch multi-modal file upload service
 *  Adding delete patient file API 
 *  Adding PDF Document Verify 
 *  Adding HIPAA request logging 
 *  Fixed PWN consult report type 
 *  Extension fix patient files 
 *  Adding support for new insurance flow pathway



---

### v1.391.2
Released: 2025-11-11T04:18:54Z

## What's Changed

 *  Adding PWN Analytics script 
 *  Increase user info api call timeout 


---

### v1.391.1
Released: 2025-11-11T00:35:29Z

## What's Changed

 *  Upgrading django to 4.2.26 to fix vulnerability 
 *  Update brotli and fonttools to address vulnerabilities 
 *  Removing tagging for alpha mann condition
 *  Fix insurance flow login issues


---


---

# Changelog - Week of November 10, 2025

## Recent Releases

### v1.390.0
Released: 2025-11-07T23:57:29Z

## What's Changed

 *  Update internal documentation
 *  Run early the insurance check and prevent running again if a referral was already created

---

### v1.389.1
Released: 2025-11-07T21:54:57Z

## What's Changed

 * Remove WHIM - last update missed something 

---

### v1.389.0
Released: 2025-11-07T21:11:32Z

## What's Changed

 * Updating auto offer service to no longer include whim syndrome
 * Add chromatic back to frontend 

---

### v1.388.0
Released: 2025-11-06T23:04:15Z

## What's Changed

 * Exclude insurance reinbursement if proband had a WES/WGS testing in the past 3 years. 
 * reduce fields on insurance intake form flow

---

### v1.387.0
Released: 2025-11-05T23:18:27Z

## What's Changed

 * Add a timeout for user info API call 
 * Updating PWN Consult scheduled event name
 * Improving build times 
 * Updating Insurance Flow

---

### v1.386.0
Released: 2025-11-05T20:00:02Z

## What's Changed
 
 * Fix PWN consult complete check 

---

### v1.385.2
Released: 2025-11-05T17:19:45Z

## What's Changed

 * Fix intro screen getting skipped on insurance 

---

### v1.385.1
Released: 2025-11-05T00:08:32Z

## What's Changed



---

### v1.385.0
Released: 2025-11-04T23:42:43Z

## What's Changed

 * Updating internal documentation

 * Allow unauth users to go back to insurance pathway with a `redirectTo`  

 * Consult log parsing fix 

---

### v1.384.0
Released: 2025-11-04T00:25:18Z

## What's Changed

 * Setting up service for new file upload service
 * Fix patient status card 

---

### v1.383.0
Released: 2025-11-03T22:55:53Z

## What's Changed

 * Setting infrastructure for up new file upload service 
 * Updating insurance flow



---


---

# Changelog - Week of November 03, 2025

## Recent Releases

### v1.382.0
Released: 2025-10-30T17:01:09Z

## What's Changed

 * E2E tests for insurance flow  

 * Fix PWN Webhook types 

---

### v1.381.0
Released: 2025-10-29T22:17:51Z

## What's Changed

 * Add support for multiple signatures in Docuseal 

 * Update playwright npm deps  

 * PWN Referral Workflow Follow ups 

 * Setup for PWN launch 

 * Logging bug fix 

 * Updating feature flag implementation 

 * Updating prediction marketing events 



---

### v1.380.1
Released: 2025-10-29T19:18:42Z

 * Internal Changes


---

### v1.380.0
Released: 2025-10-28T22:17:44Z

## What's Changed

 *  Updating prediction system 


---

### v1.379.0
Released: 2025-10-28T20:59:10Z

## What's Changed

 * Pin local Temporal DB image version 

 * Updating PWN referral webhooks 

 * Internal tooling improvements

 * Adding Dynamic Intro Page 

 * logging and failure imrovements 

---

# Changelog - Week of October 27, 2025

## Recent Releases

### v1.378.0
Released: 2025-10-24T22:34:01Z

## What's Changed

 *  Update insurance flow


---

### v1.377.0
Released: 2025-10-24T18:21:02Z

## What's Changed

 * Update text copy for insurance flow
 * Internal tooling bug fix



---

### v1.376.1
Released: 2025-10-24T00:03:51Z

## What's Changed

 * Bug Fix


---

### v1.376.0
Released: 2025-10-23T23:31:28Z

## What's Changed

 * Updating internal tooling 


---

### v1.375.0
Released: 2025-10-23T20:42:11Z

## What's Changed

 *  Improving analytics identification 

 *  Updating insurance flow 

 * Add medicare/medicaid to main chatpg flow 

 * Updating internal tooling  



---

### v1.374.1
Released: 2025-10-23T00:42:27Z

 * Internal Update

---

### v1.374.0
Released: 2025-10-21T22:22:10Z

## What's Changed

 * Fix generate changelog auto versioning  


---

### v1.373.4
Released: 2025-10-21T17:56:49Z

## What's Changed

 * Update insurance flow

---

### v1.373.3
Released: 2025-10-21T17:41:30Z

## What's Changed

 * Update insurance flow 

---

### v1.373.2
Released: 2025-10-21T17:11:52Z

## What's Changed

 * chore(deps): bump actions/setup-node from 5.0.0 to 6.0.0 

 * Add insurance referrals to django admin 


---

### v1.373.1
Released: 2025-10-20T19:06:37Z

## What's Changed

 * Fix rename insurancereferral service

---


---

# Changelog - Week of October 20, 2025

## Recent Releases

### v1.373.0
Released: 2025-10-17T22:57:48Z

## What's Changed

 * Updating automatic restore testing configuration
 * Bug Fixes
 * Added required address input for insurance flow
 * Internal updates


---

### v1.372.0
Released: 2025-10-14T19:30:18Z

## What's Changed

 * Added duo/trio/proband genetic testing input page for insurance flow
 * Fix bug with Fabric integration
 * Removing extra fields from genome medical referral 
 * Testing program updates


---

# Changelog - Week of October 13, 2025

## Recent Releases

### v1.371.1
Released: 2025-10-09T22:23:06Z

## What's Changed

 * Internal changes

---

### v1.371.0
Released: 2025-10-09T21:47:59Z

## What's Changed

 *  Internal updates
 *  Removing WHIM auto offers



---

### v1.370.0
Released: 2025-10-08T21:01:57Z

## What's Changed

 * Internal improvements and bug fixes

---

### v1.360.0
Released: 2025-10-08T17:33:52Z

## What's Changed

 * Cleaning up unused infrastructure
 * Upgrading internal tooling
 * Improving internal alarms

---

# Changelog - Week of October 06, 2025

## Recent Releases

### v1.359.1
Released: 2025-10-03T23:52:37Z

## What's Changed

 * Remove EHR login from few-questions page. It will now only be in the review page.

 * Fix modal showing up (briefly) when navigating to new gate page 



---

### v1.359.0
Released: 2025-10-03T22:29:33Z

## What's Changed

 *  Updating django 4.2.24 -> 4.2.25 

 *  updating packagges to address dependency vulnerabilities 

 * Internal updates

---

### v1.358.0
Released: 2025-10-02T18:12:04Z

## What's Changed

 * Compliance related internal updates 

 * Update dependencies 

 * Documentation update  


---

### v1.357.0
Released: 2025-09-30T17:04:24Z

## What's Changed

 *  Internal Update 

---

### v1.356.0
Released: 2025-09-29T23:09:28Z

## What's Changed

 * Small bug fixes
 * Dependency updates

---

### v1.355.2
Released: 2025-09-29T18:37:12Z

  * Internal updates 

---

### v1.355.1
Released: 2025-09-29T16:48:06Z

## What's Changed

 * Improved vulnerability scanning

---

# Changelog - Week of September 29, 2025

## Recent Releases

### v1.355.0
Released: 2025-09-26T19:54:22Z

## What's Changed

 * Improved data recovery testing
 * Adding additional security scanning
 * Internal update

---

### v1.354.3
Released: 2025-09-25T23:05:07Z

## What's Changed

 * Internal update

---

### v1.354.2
Released: 2025-09-25T03:12:41Z

## What's Changed

 * Internal update

---

### v1.354.1
Released: 2025-09-25T02:16:13Z

## What's Changed

 * Internal update 


---

### v1.354.0
Released: 2025-09-25T00:22:13Z

## What's Changed

* Copy updates
* Internal Updates

---

# Changelog - Week of September 24, 2025

## Recent Releases

### v1.353.0
Released: 2025-09-23T22:06:34Z

## What's Changed

 * Internal bug fixes

---

### v1.352.0
Released: 2025-09-23T18:48:15Z

## What's Changed

 * Internal Bug fixes

---

### v1.351.0
Released: 2025-09-22T20:59:28Z

## What's Changed

 *  Improved internal monitoring

---

### v1.350.0
Released: 2025-09-22T17:02:18Z

## What's Changed

 * Improve security scanning
