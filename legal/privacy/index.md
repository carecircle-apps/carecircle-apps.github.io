---
layout: default
permalink: /legal/privacy/
title: "Privacy Policy"
description: "How Juntos handles your data — what we collect, where it lives, and your rights over it."
---
**Updated: December 23, 2026**

Juntos is a family-led care coordination app provided by Figure 8 Studios LLC, a California limited liability company ("Figure 8 Studios," "we," or "us"). This Privacy Policy explains what information we collect, how we use it, where it lives, and your rights over it. It's written to be understood, not just to satisfy a checklist.

If you have questions, email **carecircle89@icloud.com**.

---

## What Juntos Is — and Isn't

Juntos helps families coordinate the care of a hospitalized or chronically ill loved one. Multiple family members can share patient context, log shifts, communicate, and use AI assistance to draft physician questions and family updates.

Juntos is intended for family coordination, not diagnosis, treatment or emergency response. It is not a healthcare provider. AI output can be wrong and does not replace advice from your loved one's healthcare team.

Juntos is intended for family care coordination, not as a clinical records system for healthcare providers. We do not currently offer Business Associate Agreements (BAAs). Healthcare organizations should not deploy the app for regulated clinical workflows without a separate assessment of their obligations and the service arrangements required.

---

## What We Collect

Juntos collects information in three categories.

### 1. Information you provide

- **Optional profile photo:** the photo you select and crop is uploaded privately to your account in Supabase. It is not sent to AI or shared with other circle members. You can replace or remove it in Account settings; it is deleted from the active database when your account is deleted.
- **Account info:** your name, email address, and password (stored hashed by Supabase Auth)
- **Patient information:** the patient's name, care type, medical history, current diagnoses, medications, symptoms, and any other context you choose to add
- **Shift logs:** vitals, mood, events, notes, follow-ups, and any other observations you record during a caregiving shift
- **Chat messages:** messages you send to other members of your care circle
- **Safety reports and blocks:** when you report a message, we store a copy of the selected message (up to 8,000 characters), your chosen reason, reporter and reported-account identifiers, circle and message identifiers, and review status/timestamps in private Supabase records. Blocking stores your account identifier, the blocked account identifier/name and the time of the block. These records support user safety; they are not sent to AI or automatically forwarded by email.
- **Documents and scanned text:** text you import or save from a selected photo. Photo recognition runs on your device; saved text can become shared patient context.
- **AI conversations and drafts:** questions you ask, selected care context, generated answers, and optional notes you save with a guided AI draft

### 2. Service information

- **Authentication and security records:** our hosting and authentication providers process technical request information, such as IP addresses and request timestamps, to operate and secure the service.
- **AI usage and purchase records:** account- and circle-linked request identifiers, allowance counts, answer-source identifiers, latency, model and token counts, estimated provider cost, and subscription and extra-question purchase information support limits, retries, billing and troubleshooting. Bought-question grants, reservations, successful-answer debits and refund adjustments are kept in an account-linked ledger. The cost ledger does not contain the question or answer text. Each circle receives one shared 25-answer free allowance. Existing circles receive a new launch allocation when the shared allowance is introduced; historical per-account usage stays in its historical ledger and is not reassigned. Joining or rejoining a circle does not add questions. Paid allowances remain personal to the purchaser. These records are not anonymous screen-usage analytics.
- This version does not include a separate advertising, screen-tracking or crash-reporting SDK.

### 3. Information we do NOT collect

- We do not access your contacts, calendar, location, microphone, or camera unless you explicitly grant permission for a specific feature
- We do not collect health data from Apple Health or any external medical record
- We do not track you across other apps or websites
- We do not sell your data to anyone, ever, under any circumstances

---

## Where Your Data Lives

### Your device

Juntos keeps care records and app state in its private device storage. Context-document content, remembered AI conversation content and saved guided AI drafts use application-level encryption with a key stored in iOS Keychain; this does not mean that every cached field is separately encrypted by Juntos. Device operating-system protections also apply. Your device PIN is stored as a salted hash; authentication session tokens and encryption keys use Keychain. Your password is processed by the authentication service; this statement does not mean the app stores your password in Keychain.

The current iOS app excludes the app's Documents and Application Support folders from device backups. This does not remove copies from older backups or change backups of images already in your personal Photos library. Signing out removes the active session and visible care data. Your PIN, as a salted hash, your Face ID / Touch ID setting and your acceptance of the Terms and this policy stay on this device so the same account can use them again after signing in with its password. Choosing "Forgot PIN", resetting your password or deleting your account removes them. Account- and circle-scoped care caches and unsent shift updates may remain on this device for the same account's return; ordinary sign-out is not complete device erasure. After successful account deletion, Juntos also runs its local device-data cleanup. Cloud data is managed separately.

### Cloud sync (Supabase)

If you create or join a care circle, the following is stored in our backend, hosted on **Supabase** (PostgreSQL + Auth, hosted in AWS us-east-2):

- Your name and email (in the `profiles` and `auth.users` tables)
- Care circle membership and role (caregiver or external family member)
- Invite codes
- Chat messages (in plaintext, protected by Row-Level Security policies)
- Recovery milestones
- Patient context documents (in plaintext at the backend, with caregiver access restricted by circle in the app)
- Shift records, observations, schedules and assignments
- AI-extracted learning records, where previously synced; current remembered AI conversations and guided drafts are stored on the device as described below

For the care-circle features described here, we use circle membership, roles, Postgres Row-Level Security and server-side authorization checks to restrict ordinary app access. Authorized backend services and administrators have separate operational access; circle permissions do not make the data unreadable to the service operator.

### Circle invitations and chat safety

Both caregiver and family invite codes create a request that the circle’s original creator must approve. Having a code alone does not grant circle access. Existing approved memberships are not removed by introducing this approval process.

When you request to join, the circle’s original creator sees your name and email address so they can decide on your request. Members of a circle, including family members, can see each other’s names and email addresses.

In Chat, you can report a selected message or block its sender. A block hides messages between those two accounts; it does not remove either person from their circles or prevent access to other shared care features. You can manage blocked members in Chat. A narrow automated phrase filter rejects certain clearly abusive messages; it is not comprehensive, does not evaluate medical accuracy and can miss harmful content.

Figure 8 Studios reviews the private report queue daily and within 24 hours of a report. Depending on the review, the operator may remove a message, suspend chat posting, or suspend or terminate the account that posted it. Reports are not visible to ordinary circle members. This process is not an emergency service or continuous monitoring. For immediate danger, contact local emergency services.

Closed reports are scheduled for manual removal from the active database within 30 days after closure. This is an operator task, not an automated deletion job; a missed task can delay removal. Account deletion also removes linked reports according to their database relationships. Backups can retain earlier copies under the provider’s backup policy. Contact us if you need a retention or deletion review.

### AI processing (Anthropic Claude)

When you enable AI sharing and send a question, your question and selected care context pass through **Juntos's server** to **Anthropic's Claude API**. Figure 8 Studios supplies the provider account; you do not need to supply an API key. This processing can include sensitive health information you have chosen to record. Only share information you are authorized to share.

**Optional automatic Roadmap updates:** An authorized caregiver can separately enable milestone sharing and automatic updates for their account and selected circle in Plan → Sharing & automatic updates. This permission is separate from the sharing switch for AI questions and guided tools. When permitted by the refresh limits, Juntos checks after saved context changes, at sign-in or when returning to the app. It sends bounded excerpts of saved context documents, recent recorded shift observations and handoff notes, existing milestones, and selected unverified AI conversation memory from this device through Juntos’s server to Anthropic. A saved observation can be considered while its shift is active; the shift does not need to end first. A manual “Update milestones” check uses the same permission and sources. Remembered AI conversations can help identify topics but cannot establish patient facts or support a milestone on their own; new steps must be supported by a source document or recorded care observation. Detailed AI-organized milestones are displayed in caregiver view. Family view displays only generic roadmap topics, such as rehabilitation or coming home, without milestone titles, descriptions or source details; server access to detailed milestone rows is restricted to caregivers. The family overview uses only generic discussion-topic keys and does not indicate a confirmed clinical stage or completion percentage. This is not medical advice, a recovery assessment, or a guarantee of accuracy; review results against the original care records. New automated steps remain pending, and caregivers confirm completion. Automation does not change completion status. Manual edits take precedence over later automated updates. Turn the switch off to stop future automatic processing for that account and circle; this does not recall information already sent. Manual milestone updates include a trial of 10 successful checks per account, shared across its care circles. A successful check counts even if it finds no new milestones; failed or blocked checks and automatic updates do not consume this trial. Automatic refreshes have a separate company-funded limit. Neither type of milestone refresh deducts AI question credits. The refresh ledger stores consent, request timestamps, counters and content fingerprints, not additional copies of the source content. Unedited AI milestones are removed when their supporting context document, shift observation or shift record is deleted; shared milestones that people edited remain subject to the deletion limitations below.

- Questions may also be sent to Juntos's server for safety and reference-library lookups. Juntos does not keep a shared cache of AI answers.
- The app does not submit questions or AI answers to a library-curation queue. Questions queued by older versions were deleted in December 2026.
- The model receives the context selected for that request. Saved document text is searched for relevant passages, including later parts of a file. A full readable file can be included when it fits the request limit; otherwise the app supplies selected excerpts with document names and source details. Some saved files may be unreadable or omitted from a request. The originals are not shortened by this selection. An omitted passage is not evidence that the information is absent from the saved record; missing or outdated context can affect answers.
- Anthropic processes submitted data under its applicable commercial terms and [privacy policy](https://www.anthropic.com/legal/privacy).
- Juntos processes the request to provide the answer and enforce usage limits. The AI quota service does not retain plaintext prompts or context. Successful answers are encrypted for safe retries. Retry access expires after 24 hours. A scheduled cleanup removes expired encrypted retry answers from the active database; a service interruption can delay that cleanup. This is server encryption, not end-to-end encryption. Database backups may retain earlier encrypted copies under the hosting provider's backup retention. The app may separately retain answers in your conversation history.
- Account-linked usage records, request identifiers, and subscription status are used to prevent duplicate charges, enforce allowances, and control service costs. These records do not contain your prompt text.
- You can turn off AI sharing in AI options to stop future question and guided-tool AI requests. Milestone processing has its own sharing switch in Plan → Sharing & automatic updates. Turning either permission off cannot recall information already processed. AI sharing permission is separate from buying a subscription or extra questions.

Care coordination features can be used without enabling AI sharing. Older app versions allowed personal API keys. The updated app does not read or use those keys for AI requests.

### Remembered AI conversations and guided drafts

Successful AI conversations can be remembered as bounded question-and-answer excerpts, encrypted on this device for the same Juntos account and care circle. These are unverified conversation notes, not confirmed patient facts or changes to care records or medication instructions. When you make another permitted AI request, selected remembered excerpts can be sent as background to Juntos’s server and Anthropic. Optional milestone sharing can also include selected memory as described above. Remembered conversations are not automatically synced to other devices or circle members.

You can review remembered conversations in AI Insights, reached from Assistant or Patient context → View AI conversations. Clear learnings removes the remembered conversation entries for the current account and circle on this device. It does not delete original care records, uploaded documents, separately saved guided drafts, server retry records or information already processed by a provider.

Doctor Rounds, Handoff Brief and Environment can save a generated draft, its request and optional notes in encrypted local storage, separated by Juntos account, circle, tool and language. Successfully saved drafts can be reopened after navigation or an app restart without sending another AI request. These drafts are not automatically synced to other devices or shared with circle members. Account sign-out or deletion uses the local cleanup flow to remove these account-scoped copies.

### Copy, Share and PDF exports

Copy places the selected AI output on the device clipboard. Share opens the system sharing controls so you can choose a destination. Doctor Rounds PDF exports can include the generated draft, its date, source notes and any conversation notes you entered. Juntos creates a temporary PDF for the export and attempts to remove its temporary copy afterward. Copies you save, paste or send through another app are managed by that destination; clearing Juntos history or deleting your account does not recall them. Review the content and recipient before sharing sensitive information.

### Apple purchases

Apple processes subscription and extra-question payments. Juntos receives purchase and transaction identifiers, product information, subscription renewal/expiration information, and an account identifier linking a verified purchase to your Juntos account. We use Apple’s signed transaction and refund/revocation information to verify access and maintain the bought-question balance. Account-linked purchase and credit records allow the same Juntos account to recover unused extra questions across its devices. Juntos does not receive your full payment-card or bank details from Apple. Manage or cancel a subscription through your Apple account; deleting your Juntos account does not itself cancel an Apple subscription.

### Photos and document scanning

You choose which photos and files the app may read. Text recognition runs on the device; text you review and save becomes part of your care context and can be synced or used for an AI answer with your sharing permission. Local image references do not provide cross-device photo sharing. Juntos does not manage your personal iCloud Photos library. The updated import flow removes its own temporary picker copy when import or recognition finishes, including failure paths. It does not delete originals or blanket-delete other cached files. Cleanup of historical temporary copies remains under review.

---

## Service Providers

Figure 8 Studios LLC uses these service providers to run Juntos:

- **Supabase** hosts the database, sign-in and authentication, and cloud sync (AWS us-east-2).
- **Anthropic** generates AI answers, guided drafts and milestone suggestions, only when you turn on AI sharing or milestone sharing.
- **Resend** sends account emails, such as sign-up confirmation and password-reset messages, using your email address and the message content.

Each of these providers receives only the information it needs and processes it only to provide its service to Figure 8 Studios LLC, and as its terms allow for security, abuse prevention and legal compliance. Each is required to protect that information with the same or equal protection described in this policy.

**Apple** sells subscriptions and extra questions through the App Store and processes those purchases under its own terms and privacy policy, as part of your agreement with Apple. Juntos gives Apple only an account identifier that links a purchase to your Juntos account, and uses Apple's transaction information to check purchase status, as described under Apple purchases above.

---

## What We Use Your Data For

- **Provide the service:** show your patient information, sync across your devices, deliver chat messages
- **Enable family coordination:** display care circle members and their roles
- **AI assistance:** route your AI requests to Anthropic Claude with the relevant context
- **Troubleshooting:** service request status and timing help diagnose failures; the app does not claim that these account-linked records are anonymous
- **Security:** detect and prevent unauthorized access

We do not use your data for:
- Advertising of any kind
- Sale to third parties
- Training our own machine learning models (provider processing is described above)
- Profile-building
- Research without your explicit consent

---

## Your Rights

You can manage your account and permissions in the app, and request an export by email:

- **Export your data** by emailing carecircle89@icloud.com
- **Delete your account** via More → Account & security → Delete account, or Account in family view. This removes your active sign-in identity, profile and memberships and starts local account cleanup. The service removes attributable messages, shift updates and AI learnings linked to your account, along with supported new records tracked as exclusively yours. If you are the last member of a care circle, that circle and all of its care records are deleted too. Circles that still have other members, and those members’ contributions, are kept; older or collaboratively edited records in them can remain, including names or information written into shared text. Other members’ accounts and contributions are not deleted. Apple subscriptions must be managed separately in Apple Subscriptions.
- **Sign out from any device** via More → Account & security → Sign out.
- **Withdraw consent for AI processing** by switching off AI sharing in AI options.
- **Leave a care circle** without deleting your account, through the care-circle management controls.

Depending on where you live and which laws apply, you may have rights to access, correct, obtain a copy of, or delete personal information, withdraw consent, or object to certain processing. Email carecircle89@icloud.com to make a request. We may need to verify your identity and authority without requesting unnecessary health information. We will respond within the applicable legal deadline and explain any permitted extension or limitation. This policy does not determine which jurisdictions' laws apply to every user.

---

## Children's Privacy

Juntos is intended for adults coordinating care for a loved one (who may be a child). The app is not directed at children under 13. Children may not create their own accounts. An authorized adult may record information about a child receiving care.

If your loved one is a minor, the responsible adult (parent, guardian, or healthcare surrogate) is the account holder and is responsible for the information shared in the care circle.

---

## Security

We use the following measures to protect your information:

- **Transport encryption:** the app uses HTTPS connections to its cloud and AI services.
- **Storage protection:** Supabase provides encryption at rest for hosted database storage. iOS Keychain protects the secrets stored in it. Other local app records use iOS app-storage protections, and selected context fields have additional application-level encryption; not every local field is separately encrypted by Juntos.
- **Authentication:** device-level PIN, optional Face ID / Touch ID, and Supabase email + password
- **Access controls:** database policies and server checks restrict ordinary app access by account, circle membership and role.
- **Administrative access:** authorized service operators can access hosted records for support and operations. Administrative access is separate from circle membership; we do not describe this as end-to-end encryption

No system is completely secure. If a security incident requires notification, we will notify affected people and authorities as required by the laws that apply. Applicable deadlines and obligations require review for each incident.

---

## Data Retention

- **Account data:** the in-app deletion action removes the active sign-in identity, profile and memberships. It does not immediately remove every record held by the service, hosting backups or provider logs.
- **Care circle data:** the current account-deletion flow removes attributable account contributions and supported exclusively authored records. A circle whose last member deletes their account is deleted with all of its records. In circles that still have members, older records without reliable edit history and collaboratively edited care history can remain for those members. Removing an account link does not remove names or health information written into shared text. We do not currently apply a fixed automatic age-based deletion period to those shared records. Contact carecircle89@icloud.com to request removal of personal information that remains; we will assess the request and explain its outcome under applicable law. Leaving a circle and signing out are separate actions.
- **Purchase and security records:** some purchase-ownership and anti-abuse records remain after account deletion. They are separate from your active sign-in account. We have not established a single automatic deletion period for every operational record; do not assume that account deletion erases all of them.
- **Provider systems and backups:** Supabase backups and logs, Anthropic processing records, Resend email delivery logs and Apple transaction records follow their applicable service arrangements. These copies can persist after a record is removed from the active app database. We do not promise a fixed deletion deadline for all provider-held copies.
- **Requests:** email carecircle89@icloud.com for access, correction or deletion requests, including questions about information retained after account deletion. We will evaluate the request, identify applicable legal obligations and explain any retention limitation. We do not need your app password or API credentials to receive a request.

---

## Changes to This Policy

We may update this policy as Juntos evolves and will show the effective date of each published version. Material changes require appropriate notice and, where required, renewed consent before the changed processing begins. A policy update does not by itself authorize a new use of sensitive information. Past published versions are kept in our public GitHub repository.

---

## Contact

Figure 8 Studios LLC
Email: **carecircle89@icloud.com**

For privacy-specific questions: **carecircle89@icloud.com**

---

*Cuidamos juntos.*
