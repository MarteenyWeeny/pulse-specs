# Use Case Model

TITLE: Development of a Web and Android-based Community-Driven Audiophile Listening Journal and Gear Pairing Platform using Next.js, Kotlin, and Supabase for Personal Audio Enthusiasts
TEAM: Pulse Audio Collective

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate user: Sign up, sign in, and sign out with Google Sign-In
    a. Show authentication error
B. Manage user accounts and settings
    b. Assign user roles
    c. Update platform settings
C. Build audio signal chains
    d. Browse gear catalog
    e. Submit missing gear
D. Record and sync listening notes
    f. Tag synergy descriptors
    g. Synchronize offline records
    h. Soft-delete listening note
E. Discover gear pairings and notes
    i. Filter notes and catalog
    j. Mark note as helpful
F. Share and browse audition pins
    k. Post coarse-location pin
    l. Expire outdated pins
G. Manage privacy and data rights
    m. Update consent preferences
    n. Export personal journal
    o. Request account erasure
H. Moderate gear and community content
    p. Merge duplicate gear
    q. Issue private guideline hit
    r. Show newcomer and sponsor notices
I. Manage supporter plan and add-ons
    s. Subscribe to supporter plan
    t. Purchase journal add-on pack
J. Manage tags, sponsorships, and trend reports
    u. Curate synergy tags
    v. Manage contextual sponsorships
    w. Access anonymized trend reports

## Actors
1. Guest
2. Contributor
3. Moderator
4. Administrator
5. Partner
6. Google Sign-In Service
7. Payment Gateway

## Generalizations

## Communications
1 -> {E, F, G}
2 -> {A, C, D, E, F, G, H, I}
5 -> J
A <- {3, 4, 6}
B <- 4
H <- 3
I <- 7
J <- 4

## Relationships
a <- A
B -> {b, c}
C -> d
e <- C
D -> {f, g}
h <- D
E -> i
j <- E
F -> l
k <- F
m <- G
n <- G
o <- G
H -> r
p <- H
q <- H
s <- I
t <- I
u <- J
v <- J
w <- J

## Specifications
A:
- pre-condition: The user has an active Google account.
- post-condition: The user is signed in to an authenticated session or signed out cleanly.
- exception: If the Google Sign-In verification fails, then show an authentication error on the sign-in screen.
B:
- pre-condition: The administrator is signed in with an administrator role.
- post-condition: The updated user account role or platform setting is saved.
- exception: If the administrator submits an invalid role or configuration value, then show a validation error on the administration dashboard.
C:
- pre-condition: The contributor is signed in on Web or Android.
- post-condition: The personal audio signal chain and any submitted gear entry are saved locally for synchronization.
- exception: If a required transducer or gear field is missing, then show a required-field warning on the signal-chain builder screen.
D:
- pre-condition: The contributor has created at least one audio signal chain.
- post-condition: The listening note is stored locally with updated timestamps and synchronized to the server when online.
- exception: If the server rejects a public note because an active posting cooldown applies, then show a cooldown notice on the listening journal screen.
E:
- pre-condition: Public audio gear entries and listening notes exist in the catalog.
- post-condition: Matching gear pairings and listening notes are displayed with anonymity-gated helpfulness counts.
- exception: If no listening notes match the selected filters, then show an empty-results message on the discovery screen.
F:
- pre-condition: The user opens the local audition pins view.
- post-condition: Active coarse-location audition pins are displayed or a new time-limited pin is saved without precise coordinates.
- exception: If a contributor enters precise geographic coordinates instead of a coarse city code, then show a location-privacy error on the pin creation form.
G:
- pre-condition: The user opens the privacy and regulatory compliance page.
- post-condition: Privacy disclosures are shown and any consent change, data export, or account erasure request is recorded.
- exception: If an unauthenticated guest requests a personal data export or account erasure, then show a sign-in prompt on the privacy settings page.
H:
- pre-condition: A community report, gear submission, or public reply requires moderation review or guidance.
- post-condition: Duplicate gear is merged, deceptive content is hidden, private guideline hits are recorded, or newcomer and sponsor notices are shown.
- exception: If the moderator attempts to merge a gear item into itself, then show a merge-conflict error on the moderation queue.
I:
- pre-condition: The contributor is signed in and selects a supporter plan or journal add-on pack.
- post-condition: The payment is confirmed and the supporter features or add-on pack are unlocked on the account.
- exception: If the local payment gateway declines or times out, then show a payment failure message on the billing screen.
J:
- pre-condition: The administrator or authorized partner is signed in with the required permissions.
- post-condition: Curated tags or contextual sponsorships are updated, or anonymity-gated pairing trend reports are delivered.
- exception: If the contributor count for a requested pairing trend falls below the minimum anonymity threshold, then show a suppressed-data notice on the analytics report screen.

## Basic flow
A:
1. The contributor opens the sign-in screen and selects Google Sign-In. -> The app requests authentication from the Google Sign-In Service.
2. The contributor approves the Google account prompt. -> {"The server verifies the token and resolves the account.", "The home journal screen loads."}
3. The contributor selects sign out from the account menu. -> {"The session ends.", "The public discovery screen loads."}
B:
1. The administrator opens the administration dashboard. -> The system displays the user accounts list and platform settings.
2. The administrator selects an account and updates its role or status. -> The system saves the updated account role.
3. The administrator edits a platform setting and confirms the change. -> The system stores the updated configuration.
C:
1. The contributor opens the signal-chain rig builder. -> The app displays the gear catalog selector and chain slots.
2. The contributor picks or submits gear items for the source, converter or amplifier, transducer, and optional accessory slots. -> The app validates the chain fields.
3. The contributor saves the signal chain. -> {"The chain is stored locally.", "The chain is queued for cloud synchronization."}
D:
1. The contributor opens the listening journal and starts a note for a saved signal chain. -> The app opens the offline note editor with curated synergy tags.
2. The contributor writes subjective impressions, adds synergy tags and reference tracks, and saves the note. -> {"The note is saved in local storage with an updated timestamp.", "The note is marked dirty for synchronization."}
3. The device connects to the network and runs synchronization. -> {"The client pushes dirty records and pulls remote updates.", "The synced records are marked clean."}
E:
1. The user opens the discovery screen and selects gear, genre, budget tier, or synergy tag filters. -> The system queries live public pairings and notes.
2. The user selects a listening note to read its signal chain and impressions. -> The system displays the note and shows the helpfulness count only when the anonymity threshold is met.
3. The contributor marks the listening note as helpful. -> The system records the helpful signal without adding public user karma.
F:
1. The user opens the local audition pins screen and selects a city or municipality code. -> The system filters out expired pins and displays active local sightings.
2. The contributor creates a new audition pin with a coarse city code, gear reference, and expiration window. -> The app strips any precise coordinates and validates the expiration window.
3. The contributor submits the pin. -> {"The coarse-location pin is saved.", "The pin appears in the active local sightings list."}
G:
1. The user opens the privacy and regulatory compliance page. -> The system displays plain-language data privacy disclosures.
2. The contributor toggles a consent preference to grant or withdraw consent. -> {"The consent log records the change.", "Optional processing stops immediately when consent is withdrawn."}
3. The contributor selects personal data export or account erasure. -> The system generates the export file or soft-deletes the account and personal records.
H:
1. The contributor opens a reply form or reports a deceptive or unsafe listing. -> {"The app displays a proactive newcomer-consideration prompt on the reply form.", "Any reported item enters the moderation queue."}
2. The moderator reviews duplicate gear submissions or flagged content. -> The system shows the candidate canonical gear items and account hit history.
3. The moderator merges duplicate gear, hides violating content, or issues a private guideline hit. -> {"The catalog or visibility state updates.", "The account receives a private notice, cooldown, or restriction according to its hit count."}
I:
1. The contributor opens the billing screen and chooses a supporter subscription or journal add-on pack. -> The system initiates checkout with the Payment Gateway.
2. The contributor completes authorization through the local payment channel. -> The Payment Gateway returns a payment confirmation to the server.
3. The server records the confirmed payment. -> {"The supporter plan or add-on pack unlocks on the account.", "A receipt summary appears on the billing screen."}
J:
1. The administrator opens the curation and sponsorship panel and updates synergy tags or contextual audio shop sponsorships. -> The system publishes the curated tags and clearly labeled non-tracked sponsorships.
2. The administrator or authorized partner requests an aggregated pairing trend report. -> The system verifies that the contributing cohort meets the minimum anonymity threshold.
3. The system compiles the anonymized summary. -> The report is displayed or delivered through the partner access endpoint without per-user trails.
```
