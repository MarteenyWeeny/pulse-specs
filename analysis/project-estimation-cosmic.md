# Project Estimation (COSMIC)

TITLE: Development of a Web and Android-based Community-Driven Audiophile Listening Journal and Gear Pairing Platform using Next.js, Kotlin, and Supabase for Personal Audio Enthusiasts
TEAM: Pulse Audio Collective

## Estimate

```
# Project Estimation (Target)
Pulse

## Data List
Data Group
Google Identities
User Accounts
Platform Settings
Gear Catalog
Audio Signal Chains
Listening Notes
Synergy Tags
Helpful Signals
Local Audition Pins
Data Consent Records
Content Reports
Guideline Hits
Supporter Subscriptions
Journal Add-On Purchases
Payment Transactions
Contextual Sponsorships

## Process List
Process,Functional Process,Layer,Trigger,User
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign up with Google Sign-In,Back-end,New user approves Google Sign-In prompt,Contributor
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign in with Google Sign-In,Back-end,Returning user approves Google Sign-In prompt,Contributor
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign out of account,Back-end,User selects sign out from account menu,Contributor
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In: Show authentication error",Display authentication error,Front-end (Web),Google Sign-In verification fails,Google Sign-In Service
Manage user accounts and settings,View user accounts list,Front-end (Web),Administrator opens accounts section on admin dashboard,Administrator
Manage user accounts and settings,View platform settings,Front-end (Web),Administrator opens settings section on admin dashboard,Administrator
Manage user accounts and settings: Assign user roles,Update user account role,Back-end,Administrator submits a role change for an account,Administrator
Manage user accounts and settings: Assign user roles,Restrict user account status,Back-end,Administrator submits an account restriction update,Administrator
Manage user accounts and settings: Update platform settings,Save platform setting override,Back-end,Administrator confirms a platform setting edit,Administrator
Build audio signal chains,View personal audio signal chains,Front-end (Android),Contributor opens signal-chain rig builder,Contributor
Build audio signal chains,Create audio signal chain,Front-end (Android),Contributor saves a new audio signal chain,Contributor
Build audio signal chains,Edit audio signal chain,Front-end (Android),Contributor saves edits to an existing signal chain,Contributor
Build audio signal chains,Archive audio signal chain,Front-end (Android),Contributor archives a saved signal chain,Contributor
Build audio signal chains: Browse gear catalog,Browse audio gear catalog,Back-end,Contributor opens or searches the gear catalog selector,Contributor
Build audio signal chains: Submit missing gear,Submit missing audio gear,Front-end (Android),Contributor submits a missing gear entry form,Contributor
Record and sync listening notes,View personal listening notes,Front-end (Android),Contributor opens the offline listening journal,Contributor
Record and sync listening notes,Draft subjective listening note,Front-end (Android),Contributor saves a new listening note for a signal chain,Contributor
Record and sync listening notes,Edit subjective listening note,Front-end (Android),Contributor saves edits to an existing listening note,Contributor
Record and sync listening notes: Tag synergy descriptors,Attach synergy tags to note,Front-end (Android),Contributor selects synergy tags and descriptors for a note,Contributor
Record and sync listening notes: Synchronize offline records,Push dirty offline records,Back-end,Client device connects and pushes dirty local records,Contributor
Record and sync listening notes: Synchronize offline records,Pull remote record updates,Back-end,Client device requests remote delta updates since watermark,Contributor
Record and sync listening notes: Soft-delete listening note,Archive listening note locally,Front-end (Android),Contributor confirms deletion of a listening note,Contributor
Discover gear pairings and notes,View public pairings feed,Back-end,User opens the public discovery feed,Guest
Discover gear pairings and notes,View listening note details,Back-end,User selects a listening note to inspect its pairing impressions,Guest
Discover gear pairings and notes: Filter notes and catalog,Filter public notes and catalog,Back-end,User submits discovery search and filter criteria,Guest
Discover gear pairings and notes: Mark note as helpful,Record helpful note signal,Back-end,Contributor toggles Helped Me Decide on a listening note,Contributor
Share and browse audition pins,Browse active audition pins,Back-end,User opens local audition pins and selects a coarse city code,Guest
Share and browse audition pins: Post coarse-location pin,Create coarse-location audition pin,Front-end (Android),Contributor submits a new coarse-location audition pin form,Contributor
Share and browse audition pins: Expire outdated pins,Archive expired audition pins,Back-end,Scheduled retention check runs for expired audition pins,System Clock
Manage privacy and data rights,View privacy disclosures and status,Front-end (Web),User opens the privacy and regulatory compliance page,Guest
Manage privacy and data rights: Update consent preferences,Save consent preference change,Back-end,Contributor toggles a granular data consent preference,Contributor
Manage privacy and data rights: Export personal journal,Generate personal data export,Back-end,Contributor requests a personal journal data export,Contributor
Manage privacy and data rights: Request account erasure,Erase account and personal data,Back-end,Contributor confirms an account erasure request,Contributor
Moderate gear and community content,Submit community content report,Back-end,Contributor flags a deceptive or unsafe listing,Contributor
Moderate gear and community content,View moderation review queue,Front-end (Web),Moderator opens the moderation queue,Moderator
Moderate gear and community content,Hide violating community content,Back-end,Moderator hides or removes a flagged note or pin,Moderator
Moderate gear and community content: Merge duplicate gear,Merge duplicate gear entry,Back-end,Moderator merges a duplicate gear submission into a canonical item,Moderator
Moderate gear and community content: Issue private guideline hit,Issue private guideline hit,Back-end,Moderator submits a private community-guideline hit,Moderator
Moderate gear and community content: Issue private guideline hit,Resolve active guideline hit,Back-end,Moderator resolves an existing guideline hit after review,Moderator
Moderate gear and community content: Show newcomer and sponsor notices,Display newcomer consideration prompt,Front-end (Web),Contributor opens a public reply form,Contributor
Moderate gear and community content: Show newcomer and sponsor notices,Display sponsor disclosure notice,Front-end (Web),User views a page with contextual audio shop sponsorship,Guest
Manage supporter plan and add-ons,View billing and entitlements,Front-end (Web),Contributor opens the billing and supporter screen,Contributor
Manage supporter plan and add-ons: Subscribe to supporter plan,Subscribe to supporter plan,Back-end,Contributor completes checkout for a supporter plan,Contributor
Manage supporter plan and add-ons: Subscribe to supporter plan,Renew supporter subscription,Back-end,Payment Gateway confirms a subscription renewal payment,Payment Gateway
Manage supporter plan and add-ons: Subscribe to supporter plan,Cancel supporter subscription,Back-end,Contributor requests cancellation of supporter plan,Contributor
Manage supporter plan and add-ons: Purchase journal add-on pack,Purchase journal add-on pack,Back-end,Contributor completes checkout for a journal add-on pack,Contributor
"Manage tags, sponsorships, and trend reports",View curation and sponsorship panel,Front-end (Web),Administrator opens the curation and sponsorship panel,Administrator
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Create curated synergy tag,Back-end,Administrator submits a new plain-language synergy tag,Administrator
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Update curated synergy tag,Back-end,Administrator saves edits or order changes to a synergy tag,Administrator
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Archive curated synergy tag,Back-end,Administrator archives a deprecated synergy tag,Administrator
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Create contextual sponsorship,Back-end,Administrator submits a new contextual audio shop sponsorship,Administrator
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Update contextual sponsorship,Back-end,Administrator edits or publishes an existing contextual sponsorship,Administrator
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Deactivate contextual sponsorship,Back-end,Administrator deactivates a contextual sponsorship,Administrator
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Generate anonymized trend report,Back-end,Administrator requests an aggregated pairing trend report,Administrator
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Deliver partner trend report,Back-end,Authorized partner requests a trend report via partner endpoint,Partner

## Movement List
Process,Functional Process,Movement,Data Group
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign up with Google Sign-In,Entry,Google Identities
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign up with Google Sign-In,Read,Google Identities
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign up with Google Sign-In,Read,User Accounts
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign up with Google Sign-In,Write,User Accounts
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign up with Google Sign-In,Exit,User Accounts
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign in with Google Sign-In,Entry,Google Identities
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign in with Google Sign-In,Read,Google Identities
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign in with Google Sign-In,Read,User Accounts
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign in with Google Sign-In,Exit,User Accounts
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign out of account,Entry,User Accounts
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign out of account,Write,User Accounts
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In",Sign out of account,Exit,User Accounts
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In: Show authentication error",Display authentication error,Entry,Google Identities
"Authenticate user: Sign up, sign in, and sign out with Google Sign-In: Show authentication error",Display authentication error,Exit,Google Identities
Manage user accounts and settings,View user accounts list,Entry,User Accounts
Manage user accounts and settings,View user accounts list,Read,User Accounts
Manage user accounts and settings,View user accounts list,Exit,User Accounts
Manage user accounts and settings,View platform settings,Entry,Platform Settings
Manage user accounts and settings,View platform settings,Read,Platform Settings
Manage user accounts and settings,View platform settings,Exit,Platform Settings
Manage user accounts and settings: Assign user roles,Update user account role,Entry,User Accounts
Manage user accounts and settings: Assign user roles,Update user account role,Read,User Accounts
Manage user accounts and settings: Assign user roles,Update user account role,Write,User Accounts
Manage user accounts and settings: Assign user roles,Update user account role,Exit,User Accounts
Manage user accounts and settings: Assign user roles,Restrict user account status,Entry,User Accounts
Manage user accounts and settings: Assign user roles,Restrict user account status,Read,User Accounts
Manage user accounts and settings: Assign user roles,Restrict user account status,Write,User Accounts
Manage user accounts and settings: Assign user roles,Restrict user account status,Exit,User Accounts
Manage user accounts and settings: Update platform settings,Save platform setting override,Entry,Platform Settings
Manage user accounts and settings: Update platform settings,Save platform setting override,Read,Platform Settings
Manage user accounts and settings: Update platform settings,Save platform setting override,Write,Platform Settings
Manage user accounts and settings: Update platform settings,Save platform setting override,Exit,Platform Settings
Build audio signal chains,View personal audio signal chains,Entry,Audio Signal Chains
Build audio signal chains,View personal audio signal chains,Read,Audio Signal Chains
Build audio signal chains,View personal audio signal chains,Read,Gear Catalog
Build audio signal chains,View personal audio signal chains,Exit,Audio Signal Chains
Build audio signal chains,Create audio signal chain,Entry,Audio Signal Chains
Build audio signal chains,Create audio signal chain,Read,Gear Catalog
Build audio signal chains,Create audio signal chain,Write,Audio Signal Chains
Build audio signal chains,Create audio signal chain,Exit,Audio Signal Chains
Build audio signal chains,Edit audio signal chain,Entry,Audio Signal Chains
Build audio signal chains,Edit audio signal chain,Read,Audio Signal Chains
Build audio signal chains,Edit audio signal chain,Read,Gear Catalog
Build audio signal chains,Edit audio signal chain,Write,Audio Signal Chains
Build audio signal chains,Edit audio signal chain,Exit,Audio Signal Chains
Build audio signal chains,Archive audio signal chain,Entry,Audio Signal Chains
Build audio signal chains,Archive audio signal chain,Read,Audio Signal Chains
Build audio signal chains,Archive audio signal chain,Write,Audio Signal Chains
Build audio signal chains,Archive audio signal chain,Exit,Audio Signal Chains
Build audio signal chains: Browse gear catalog,Browse audio gear catalog,Entry,Gear Catalog
Build audio signal chains: Browse gear catalog,Browse audio gear catalog,Read,Gear Catalog
Build audio signal chains: Browse gear catalog,Browse audio gear catalog,Exit,Gear Catalog
Build audio signal chains: Submit missing gear,Submit missing audio gear,Entry,Gear Catalog
Build audio signal chains: Submit missing gear,Submit missing audio gear,Write,Gear Catalog
Build audio signal chains: Submit missing gear,Submit missing audio gear,Exit,Gear Catalog
Record and sync listening notes,View personal listening notes,Entry,Listening Notes
Record and sync listening notes,View personal listening notes,Read,Listening Notes
Record and sync listening notes,View personal listening notes,Read,Audio Signal Chains
Record and sync listening notes,View personal listening notes,Exit,Listening Notes
Record and sync listening notes,Draft subjective listening note,Entry,Listening Notes
Record and sync listening notes,Draft subjective listening note,Read,Audio Signal Chains
Record and sync listening notes,Draft subjective listening note,Read,User Accounts
Record and sync listening notes,Draft subjective listening note,Write,Listening Notes
Record and sync listening notes,Draft subjective listening note,Exit,Listening Notes
Record and sync listening notes,Edit subjective listening note,Entry,Listening Notes
Record and sync listening notes,Edit subjective listening note,Read,Listening Notes
Record and sync listening notes,Edit subjective listening note,Read,User Accounts
Record and sync listening notes,Edit subjective listening note,Write,Listening Notes
Record and sync listening notes,Edit subjective listening note,Exit,Listening Notes
Record and sync listening notes: Tag synergy descriptors,Attach synergy tags to note,Entry,Listening Notes
Record and sync listening notes: Tag synergy descriptors,Attach synergy tags to note,Read,Synergy Tags
Record and sync listening notes: Tag synergy descriptors,Attach synergy tags to note,Read,Listening Notes
Record and sync listening notes: Tag synergy descriptors,Attach synergy tags to note,Write,Listening Notes
Record and sync listening notes: Tag synergy descriptors,Attach synergy tags to note,Exit,Listening Notes
Record and sync listening notes: Synchronize offline records,Push dirty offline records,Entry,Audio Signal Chains
Record and sync listening notes: Synchronize offline records,Push dirty offline records,Entry,Listening Notes
Record and sync listening notes: Synchronize offline records,Push dirty offline records,Entry,Gear Catalog
Record and sync listening notes: Synchronize offline records,Push dirty offline records,Entry,Local Audition Pins
Record and sync listening notes: Synchronize offline records,Push dirty offline records,Read,User Accounts
Record and sync listening notes: Synchronize offline records,Push dirty offline records,Write,Audio Signal Chains
Record and sync listening notes: Synchronize offline records,Push dirty offline records,Write,Listening Notes
Record and sync listening notes: Synchronize offline records,Push dirty offline records,Write,Gear Catalog
Record and sync listening notes: Synchronize offline records,Push dirty offline records,Write,Local Audition Pins
Record and sync listening notes: Synchronize offline records,Push dirty offline records,Exit,Listening Notes
Record and sync listening notes: Synchronize offline records,Pull remote record updates,Entry,User Accounts
Record and sync listening notes: Synchronize offline records,Pull remote record updates,Read,Audio Signal Chains
Record and sync listening notes: Synchronize offline records,Pull remote record updates,Read,Listening Notes
Record and sync listening notes: Synchronize offline records,Pull remote record updates,Read,Gear Catalog
Record and sync listening notes: Synchronize offline records,Pull remote record updates,Read,Synergy Tags
Record and sync listening notes: Synchronize offline records,Pull remote record updates,Read,Local Audition Pins
Record and sync listening notes: Synchronize offline records,Pull remote record updates,Exit,Audio Signal Chains
Record and sync listening notes: Synchronize offline records,Pull remote record updates,Exit,Listening Notes
Record and sync listening notes: Synchronize offline records,Pull remote record updates,Exit,Gear Catalog
Record and sync listening notes: Synchronize offline records,Pull remote record updates,Exit,Synergy Tags
Record and sync listening notes: Synchronize offline records,Pull remote record updates,Exit,Local Audition Pins
Record and sync listening notes: Soft-delete listening note,Archive listening note locally,Entry,Listening Notes
Record and sync listening notes: Soft-delete listening note,Archive listening note locally,Read,Listening Notes
Record and sync listening notes: Soft-delete listening note,Archive listening note locally,Write,Listening Notes
Record and sync listening notes: Soft-delete listening note,Archive listening note locally,Exit,Listening Notes
Discover gear pairings and notes,View public pairings feed,Entry,Listening Notes
Discover gear pairings and notes,View public pairings feed,Read,Listening Notes
Discover gear pairings and notes,View public pairings feed,Read,Audio Signal Chains
Discover gear pairings and notes,View public pairings feed,Read,Gear Catalog
Discover gear pairings and notes,View public pairings feed,Read,Platform Settings
Discover gear pairings and notes,View public pairings feed,Exit,Listening Notes
Discover gear pairings and notes,View listening note details,Entry,Listening Notes
Discover gear pairings and notes,View listening note details,Read,Listening Notes
Discover gear pairings and notes,View listening note details,Read,Audio Signal Chains
Discover gear pairings and notes,View listening note details,Read,Gear Catalog
Discover gear pairings and notes,View listening note details,Read,Helpful Signals
Discover gear pairings and notes,View listening note details,Read,Platform Settings
Discover gear pairings and notes,View listening note details,Exit,Listening Notes
Discover gear pairings and notes: Filter notes and catalog,Filter public notes and catalog,Entry,Listening Notes
Discover gear pairings and notes: Filter notes and catalog,Filter public notes and catalog,Read,Gear Catalog
Discover gear pairings and notes: Filter notes and catalog,Filter public notes and catalog,Read,Audio Signal Chains
Discover gear pairings and notes: Filter notes and catalog,Filter public notes and catalog,Read,Synergy Tags
Discover gear pairings and notes: Filter notes and catalog,Filter public notes and catalog,Read,Listening Notes
Discover gear pairings and notes: Filter notes and catalog,Filter public notes and catalog,Exit,Listening Notes
Discover gear pairings and notes: Filter notes and catalog,Filter public notes and catalog,Exit,Gear Catalog
Discover gear pairings and notes: Mark note as helpful,Record helpful note signal,Entry,Helpful Signals
Discover gear pairings and notes: Mark note as helpful,Record helpful note signal,Read,Helpful Signals
Discover gear pairings and notes: Mark note as helpful,Record helpful note signal,Write,Helpful Signals
Discover gear pairings and notes: Mark note as helpful,Record helpful note signal,Read,Listening Notes
Discover gear pairings and notes: Mark note as helpful,Record helpful note signal,Write,Listening Notes
Discover gear pairings and notes: Mark note as helpful,Record helpful note signal,Exit,Helpful Signals
Share and browse audition pins,Browse active audition pins,Entry,Local Audition Pins
Share and browse audition pins,Browse active audition pins,Read,Local Audition Pins
Share and browse audition pins,Browse active audition pins,Read,Gear Catalog
Share and browse audition pins,Browse active audition pins,Read,Audio Signal Chains
Share and browse audition pins,Browse active audition pins,Exit,Local Audition Pins
Share and browse audition pins: Post coarse-location pin,Create coarse-location audition pin,Entry,Local Audition Pins
Share and browse audition pins: Post coarse-location pin,Create coarse-location audition pin,Read,Gear Catalog
Share and browse audition pins: Post coarse-location pin,Create coarse-location audition pin,Read,Audio Signal Chains
Share and browse audition pins: Post coarse-location pin,Create coarse-location audition pin,Read,Platform Settings
Share and browse audition pins: Post coarse-location pin,Create coarse-location audition pin,Write,Local Audition Pins
Share and browse audition pins: Post coarse-location pin,Create coarse-location audition pin,Exit,Local Audition Pins
Share and browse audition pins: Expire outdated pins,Archive expired audition pins,Entry,Local Audition Pins
Share and browse audition pins: Expire outdated pins,Archive expired audition pins,Read,Platform Settings
Share and browse audition pins: Expire outdated pins,Archive expired audition pins,Read,Local Audition Pins
Share and browse audition pins: Expire outdated pins,Archive expired audition pins,Write,Local Audition Pins
Share and browse audition pins: Expire outdated pins,Archive expired audition pins,Exit,Local Audition Pins
Manage privacy and data rights,View privacy disclosures and status,Entry,Platform Settings
Manage privacy and data rights,View privacy disclosures and status,Read,Platform Settings
Manage privacy and data rights,View privacy disclosures and status,Read,Data Consent Records
Manage privacy and data rights,View privacy disclosures and status,Read,User Accounts
Manage privacy and data rights,View privacy disclosures and status,Exit,Platform Settings
Manage privacy and data rights,View privacy disclosures and status,Exit,Data Consent Records
Manage privacy and data rights: Update consent preferences,Save consent preference change,Entry,Data Consent Records
Manage privacy and data rights: Update consent preferences,Save consent preference change,Read,Platform Settings
Manage privacy and data rights: Update consent preferences,Save consent preference change,Read,Data Consent Records
Manage privacy and data rights: Update consent preferences,Save consent preference change,Write,Data Consent Records
Manage privacy and data rights: Update consent preferences,Save consent preference change,Exit,Data Consent Records
Manage privacy and data rights: Export personal journal,Generate personal data export,Entry,User Accounts
Manage privacy and data rights: Export personal journal,Generate personal data export,Read,User Accounts
Manage privacy and data rights: Export personal journal,Generate personal data export,Read,Data Consent Records
Manage privacy and data rights: Export personal journal,Generate personal data export,Read,Audio Signal Chains
Manage privacy and data rights: Export personal journal,Generate personal data export,Read,Listening Notes
Manage privacy and data rights: Export personal journal,Generate personal data export,Read,Local Audition Pins
Manage privacy and data rights: Export personal journal,Generate personal data export,Exit,Listening Notes
Manage privacy and data rights: Request account erasure,Erase account and personal data,Entry,User Accounts
Manage privacy and data rights: Request account erasure,Erase account and personal data,Write,User Accounts
Manage privacy and data rights: Request account erasure,Erase account and personal data,Write,Data Consent Records
Manage privacy and data rights: Request account erasure,Erase account and personal data,Write,Audio Signal Chains
Manage privacy and data rights: Request account erasure,Erase account and personal data,Write,Listening Notes
Manage privacy and data rights: Request account erasure,Erase account and personal data,Write,Helpful Signals
Manage privacy and data rights: Request account erasure,Erase account and personal data,Write,Local Audition Pins
Manage privacy and data rights: Request account erasure,Erase account and personal data,Exit,User Accounts
Moderate gear and community content,Submit community content report,Entry,Content Reports
Moderate gear and community content,Submit community content report,Write,Content Reports
Moderate gear and community content,Submit community content report,Exit,Content Reports
Moderate gear and community content,View moderation review queue,Entry,Content Reports
Moderate gear and community content,View moderation review queue,Read,Content Reports
Moderate gear and community content,View moderation review queue,Read,Gear Catalog
Moderate gear and community content,View moderation review queue,Read,Listening Notes
Moderate gear and community content,View moderation review queue,Read,Local Audition Pins
Moderate gear and community content,View moderation review queue,Read,Guideline Hits
Moderate gear and community content,View moderation review queue,Exit,Content Reports
Moderate gear and community content,Hide violating community content,Entry,Content Reports
Moderate gear and community content,Hide violating community content,Read,Content Reports
Moderate gear and community content,Hide violating community content,Write,Listening Notes
Moderate gear and community content,Hide violating community content,Write,Local Audition Pins
Moderate gear and community content,Hide violating community content,Write,Content Reports
Moderate gear and community content,Hide violating community content,Exit,Content Reports
Moderate gear and community content: Merge duplicate gear,Merge duplicate gear entry,Entry,Gear Catalog
Moderate gear and community content: Merge duplicate gear,Merge duplicate gear entry,Read,Gear Catalog
Moderate gear and community content: Merge duplicate gear,Merge duplicate gear entry,Read,Audio Signal Chains
Moderate gear and community content: Merge duplicate gear,Merge duplicate gear entry,Read,Listening Notes
Moderate gear and community content: Merge duplicate gear,Merge duplicate gear entry,Write,Gear Catalog
Moderate gear and community content: Merge duplicate gear,Merge duplicate gear entry,Exit,Gear Catalog
Moderate gear and community content: Issue private guideline hit,Issue private guideline hit,Entry,Guideline Hits
Moderate gear and community content: Issue private guideline hit,Issue private guideline hit,Read,Guideline Hits
Moderate gear and community content: Issue private guideline hit,Issue private guideline hit,Read,User Accounts
Moderate gear and community content: Issue private guideline hit,Issue private guideline hit,Write,Guideline Hits
Moderate gear and community content: Issue private guideline hit,Issue private guideline hit,Write,User Accounts
Moderate gear and community content: Issue private guideline hit,Issue private guideline hit,Exit,Guideline Hits
Moderate gear and community content: Issue private guideline hit,Resolve active guideline hit,Entry,Guideline Hits
Moderate gear and community content: Issue private guideline hit,Resolve active guideline hit,Read,Guideline Hits
Moderate gear and community content: Issue private guideline hit,Resolve active guideline hit,Read,User Accounts
Moderate gear and community content: Issue private guideline hit,Resolve active guideline hit,Write,Guideline Hits
Moderate gear and community content: Issue private guideline hit,Resolve active guideline hit,Write,User Accounts
Moderate gear and community content: Issue private guideline hit,Resolve active guideline hit,Exit,Guideline Hits
Moderate gear and community content: Show newcomer and sponsor notices,Display newcomer consideration prompt,Entry,Platform Settings
Moderate gear and community content: Show newcomer and sponsor notices,Display newcomer consideration prompt,Read,Platform Settings
Moderate gear and community content: Show newcomer and sponsor notices,Display newcomer consideration prompt,Exit,Platform Settings
Moderate gear and community content: Show newcomer and sponsor notices,Display sponsor disclosure notice,Entry,Contextual Sponsorships
Moderate gear and community content: Show newcomer and sponsor notices,Display sponsor disclosure notice,Read,Contextual Sponsorships
Moderate gear and community content: Show newcomer and sponsor notices,Display sponsor disclosure notice,Exit,Contextual Sponsorships
Manage supporter plan and add-ons,View billing and entitlements,Entry,Supporter Subscriptions
Manage supporter plan and add-ons,View billing and entitlements,Read,Supporter Subscriptions
Manage supporter plan and add-ons,View billing and entitlements,Read,Journal Add-On Purchases
Manage supporter plan and add-ons,View billing and entitlements,Read,Payment Transactions
Manage supporter plan and add-ons,View billing and entitlements,Exit,Supporter Subscriptions
Manage supporter plan and add-ons,View billing and entitlements,Exit,Journal Add-On Purchases
Manage supporter plan and add-ons: Subscribe to supporter plan,Subscribe to supporter plan,Entry,Supporter Subscriptions
Manage supporter plan and add-ons: Subscribe to supporter plan,Subscribe to supporter plan,Entry,Payment Transactions
Manage supporter plan and add-ons: Subscribe to supporter plan,Subscribe to supporter plan,Read,Payment Transactions
Manage supporter plan and add-ons: Subscribe to supporter plan,Subscribe to supporter plan,Read,User Accounts
Manage supporter plan and add-ons: Subscribe to supporter plan,Subscribe to supporter plan,Write,Supporter Subscriptions
Manage supporter plan and add-ons: Subscribe to supporter plan,Subscribe to supporter plan,Exit,Supporter Subscriptions
Manage supporter plan and add-ons: Subscribe to supporter plan,Renew supporter subscription,Entry,Payment Transactions
Manage supporter plan and add-ons: Subscribe to supporter plan,Renew supporter subscription,Read,Supporter Subscriptions
Manage supporter plan and add-ons: Subscribe to supporter plan,Renew supporter subscription,Write,Supporter Subscriptions
Manage supporter plan and add-ons: Subscribe to supporter plan,Renew supporter subscription,Exit,Supporter Subscriptions
Manage supporter plan and add-ons: Subscribe to supporter plan,Cancel supporter subscription,Entry,Supporter Subscriptions
Manage supporter plan and add-ons: Subscribe to supporter plan,Cancel supporter subscription,Read,Supporter Subscriptions
Manage supporter plan and add-ons: Subscribe to supporter plan,Cancel supporter subscription,Write,Supporter Subscriptions
Manage supporter plan and add-ons: Subscribe to supporter plan,Cancel supporter subscription,Exit,Supporter Subscriptions
Manage supporter plan and add-ons: Purchase journal add-on pack,Purchase journal add-on pack,Entry,Journal Add-On Purchases
Manage supporter plan and add-ons: Purchase journal add-on pack,Purchase journal add-on pack,Entry,Payment Transactions
Manage supporter plan and add-ons: Purchase journal add-on pack,Purchase journal add-on pack,Read,Payment Transactions
Manage supporter plan and add-ons: Purchase journal add-on pack,Purchase journal add-on pack,Read,User Accounts
Manage supporter plan and add-ons: Purchase journal add-on pack,Purchase journal add-on pack,Write,Journal Add-On Purchases
Manage supporter plan and add-ons: Purchase journal add-on pack,Purchase journal add-on pack,Exit,Journal Add-On Purchases
"Manage tags, sponsorships, and trend reports",View curation and sponsorship panel,Entry,Synergy Tags
"Manage tags, sponsorships, and trend reports",View curation and sponsorship panel,Read,Synergy Tags
"Manage tags, sponsorships, and trend reports",View curation and sponsorship panel,Read,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports",View curation and sponsorship panel,Read,Platform Settings
"Manage tags, sponsorships, and trend reports",View curation and sponsorship panel,Exit,Synergy Tags
"Manage tags, sponsorships, and trend reports",View curation and sponsorship panel,Exit,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Create curated synergy tag,Entry,Synergy Tags
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Create curated synergy tag,Write,Synergy Tags
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Create curated synergy tag,Exit,Synergy Tags
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Update curated synergy tag,Entry,Synergy Tags
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Update curated synergy tag,Read,Synergy Tags
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Update curated synergy tag,Write,Synergy Tags
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Update curated synergy tag,Exit,Synergy Tags
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Archive curated synergy tag,Entry,Synergy Tags
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Archive curated synergy tag,Read,Synergy Tags
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Archive curated synergy tag,Write,Synergy Tags
"Manage tags, sponsorships, and trend reports: Curate synergy tags",Archive curated synergy tag,Exit,Synergy Tags
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Create contextual sponsorship,Entry,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Create contextual sponsorship,Read,Gear Catalog
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Create contextual sponsorship,Read,Synergy Tags
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Create contextual sponsorship,Write,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Create contextual sponsorship,Exit,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Update contextual sponsorship,Entry,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Update contextual sponsorship,Read,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Update contextual sponsorship,Write,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Update contextual sponsorship,Exit,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Deactivate contextual sponsorship,Entry,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Deactivate contextual sponsorship,Read,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Deactivate contextual sponsorship,Write,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports: Manage contextual sponsorships",Deactivate contextual sponsorship,Exit,Contextual Sponsorships
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Generate anonymized trend report,Entry,Listening Notes
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Generate anonymized trend report,Read,Platform Settings
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Generate anonymized trend report,Read,Data Consent Records
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Generate anonymized trend report,Read,Listening Notes
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Generate anonymized trend report,Read,Audio Signal Chains
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Generate anonymized trend report,Read,Gear Catalog
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Generate anonymized trend report,Read,Synergy Tags
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Generate anonymized trend report,Read,Helpful Signals
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Generate anonymized trend report,Exit,Listening Notes
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Deliver partner trend report,Entry,User Accounts
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Deliver partner trend report,Read,User Accounts
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Deliver partner trend report,Read,Platform Settings
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Deliver partner trend report,Read,Data Consent Records
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Deliver partner trend report,Read,Listening Notes
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Deliver partner trend report,Read,Audio Signal Chains
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Deliver partner trend report,Read,Gear Catalog
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Deliver partner trend report,Read,Synergy Tags
"Manage tags, sponsorships, and trend reports: Access anonymized trend reports",Deliver partner trend report,Exit,Listening Notes
```
