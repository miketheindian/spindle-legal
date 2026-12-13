 # Privacy Policy
                                                                                                                                                                                                                 
  **Effective: 2026-12-12**                                 

  Spindle is a vinyl-collection and listening tracker built by Mike                                                                                                                                              
  Warner. This policy describes what data Spindle collects, how it's
  used, and what control you have over it.                                                                                                                                                                       
                                                                                                                                                                                                                 
  Contact: **info@spindle.app**
  Moderation contact: **mod@spindle.app**                                                                                                                                                                        
                                                            
  ---

  ## 1. What we collect                                                                                                                                                                                          
   
  When you sign up and use Spindle, the following data is stored on                                                                                                                                              
  our servers (hosted by Supabase):                         
                                                                                                                                                                                                                 
  - **Account**: email address and a password hash. Used to sign you
    in and recover access.                                                                                                                                                                                       
  - **Profile**: username, display name, and optional bio. Visible to
    other signed-in Spindle users. If you've connected Discogs, your
    Discogs profile photo is loaded directly from Discogs and shown
    only to you — it is never uploaded to or stored on our servers.
  - **Your collection**: the records you've imported from Discogs                                                                                                                                                
    (album, artist, year, cover URL, format) plus any per-record
    customizations you've made in-app (vinyl color, design, etc.).                                                                                                                                               
  - **Listening history**: each spin you log — record, start time,                                                                                                                                               
    end time, optional side, optional mood, optional rating, optional                                                                                                                                            
    private notes.                                                                                                                                                                                               
  - **Social activity**: who you follow, your reactions, your                                                                                                                                                    
    comments on challenge picks, your optional captions on picks,                                                                                                                                                
    your optional public status note while spinning.
  - **Moderation activity**: reports you file and users you block.                                                                                                                                               

  **Microphone (iPhone and iPad only).** Spindle uses the microphone
  only when you ask it to: Listen (identify the record playing),
  listen along (Spindle follows the record while the app is open,
  either when you turn it on or, if you choose the "Listen when I
  open Spindle" setting, when you open the app), and the visualizer.
  iOS shows its orange microphone indicator whenever it's on.
  Listening stops when you leave the app or lock the screen.
  Spindle never records, stores, or uploads what the microphone
  hears. To identify a song, Apple's ShazamKit turns a few seconds
  of audio into a fingerprint on your device, and only that
  fingerprint is sent to Apple (see "Apple ShazamKit" below). The
  visualizer reads sound levels on the device and sends nothing. If
  you record a visualizer clip with room audio turned on, that audio
  goes into the video on your device and leaves it only if you
  share it. You can turn
  microphone access off any time in Settings → Spindle.
                                                                                                                                                                                                                 
  Spindle does **not** collect device contacts, location, photos,
  audio recordings, or any third-party tracking identifiers.                                                                                                                                                                                          
   
  ## 2. Third-party services                                                                                                                                                                                     
                                                            
  - **Supabase** hosts our database, authentication, and realtime                                                                                                                                                
    messaging. Data lives in Supabase's US-region servers under our
    account. See Supabase's privacy policy at https://supabase.com/privacy.                                                                                                                                      
  - **Discogs** is connected via OAuth when you import your 
    collection. Discogs tokens are stored only on the device that                                                                                                                                                
    authorized them — they're never synced to our servers.  
  - **PostHog** is our product analytics provider. We send a small
    set of typed product events (taps, screen transitions, completed
    spins) associated with your Spindle account ID so we can
    understand how Spindle is used and where it can improve. No
    email, display name, handle, search text, caption text, or other
    personal content is sent. See PostHog's privacy policy at
    https://posthog.com/privacy.
  - **Sentry** is our crash and error reporting provider. When the
    app crashes or hits an unexpected error, we send a diagnostic
    report (stack trace, app version, device model, OS version, and
    your Spindle account ID). Sensitive values like tokens, note
    text, and search queries are scrubbed client-side before sending.
    See Sentry's privacy policy at https://sentry.io/privacy.
  - **Last.fm** is optionally connected via OAuth so the app can
    scrobble completed spins to your Last.fm account. Last.fm
    receives the artist, album, and track title of each scrobbled
    spin plus the Last.fm username you authorized it with. Last.fm
    is not contacted unless you explicitly connect your account. See
    Last.fm's privacy policy at https://www.last.fm/legal/privacy.
  - **Apple ShazamKit** identifies songs when you use Listen or
    listen along. A short audio fingerprint, made on your device, is
    sent to Apple's Shazam catalog, which returns the song's title
    and artist. No audio recording and no Spindle account details
    are sent. Spindle then matches the song against your collection
    on your device. See Apple's privacy policy at
    https://www.apple.com/legal/privacy.
  - **Apple In-App Purchase** and **Google Play Billing** handle
    any optional support tips you choose to send through the tip
    jar. The transaction is processed by Apple or Google directly;
    Spindle receives only a confirmation that the tip completed
    and never sees your payment details or stores any purchase
    history on our servers. See Apple's privacy policy at
    https://www.apple.com/legal/privacy and Google's at
    https://policies.google.com/privacy.
                                                                                                                                                                                                                 
  We don't sell your data, don't share it with advertisers, and don't                                                                                                                                            
  use it for any purpose other than running Spindle.                                                                                                                                                             
                                                                                                                                                                                                                 
  ## 3. How we use it                                       

  - To show you your collection, history, stats, and challenges.                                                                                                                                                 
  - To show your public profile, picks, comments, status, and
    current spin to other Spindle users.                                                                                                                                                                         
  - To deliver realtime emoji reactions and presence to active spin
    rooms (these messages are **ephemeral** — never written to the                                                                                                                                               
    database).                                                                                                                                                                                                   
  - To send you notifications you've opted into (forgotten-spin                                                                                                                                                  
    reminders, streaks, challenge announcements).                                                                                                                                                                
  - To enforce community standards via the moderation system                                                                                                                                                     
    described in §6.                                                                                                                                                                                             
                                                                                                                                                                                                                 
  ## 4. Data retention and deletion                                                                                                                                                                              
   
  You can permanently delete your Spindle account from **Profile → Delete                                                                                                                                                
  Account** in the app. Deletion is immediate and cascades through
  the database — your records, spins, profile, comments, follows,                                                                                                                                                
  likes, and any captions or status notes are removed atomically. Spindle keeps no
  backup copy and applies no retention period — once deleted, your
  data is gone. You can also delete individual spins and comments
  at any time without deleting your account.                                                                                                                                                
                                                                                                                                                                                                                 
  You can hide individual records from your collection                                                                                                                                                           
  (**Album detail → Remove from Spindle**) without deleting your                                                                                                                                                 
  account; hidden records are still accessible from                                                                                                                                                              
  **Profile → Hidden Records** so you can restore them.
                                                                                                                                                                                                                 
  ## 5. Children's privacy                                  
                                                                                                                                                                                                                 
  Spindle isn't directed at children under 13 and we don't knowingly                                                                                                                                             
  collect data from them. If you believe a child has signed up, email
  **mike@spindle.app** and we'll remove the account.                                                                                                                                                             
                                                            
  ## 6. User-generated content and moderation                                                                                                                                                                    
   
  Spindle includes user-generated text in the following surfaces:                                                                                                                                                
                                                            
  - Profile bio, display name, and username                                                                                                                                                                      
  - Captions you can attach to a challenge pick
  - Comments on other people's challenge picks                                                                                                                                                                   
  - A public status note shown while you're spinning                                                                                                                                                             
   
  We moderate these surfaces with a layered system:                                                                                                                                                              
                                                            
  ### 6.1 Report                                                                                                                                                                                                 
                                                            
  Every UGC surface has a **Report** action accessible via long-press                                                                                                                                            
  (picks, status notes) or a kebab/⋮ menu (profiles, comments).
  Reports are submitted to our `content_reports` table and tagged                                                                                                                                                
  with a reason: Spam, Harassment or hate, Sexually explicit / NSFW,
  Self-harm or dangerous, Illegal content, or Other.                                                                                                                                                             
                                                            
  **Operator review target: within 24 hours** of the report being                                                                                                                                                
  filed. Reports are triaged manually by Mike Warner. To follow up
  on a report or contest a moderation decision, email                                                                                                                                                            
  **mod@spindle.app**.                                                                                                                                                                                           
                                                                                                                                                                                                                 
  ### 6.2 Auto-suppression                                                                                                                                                                                       
                                                            
  When three distinct users have reported the same piece of content,
  that content is automatically hidden from everyone except the
  author. The author still sees their own content (the "shadow-ban"                                                                                                                                              
  property), but no one else does. An operator reviews the reports
  within 24 hours and either:                                                                                                                                                                                    
                                                                                                                                                                                                                 
  - Leaves the suppression in place if the reports are valid, or                                                                                                                                                 
  - Restores the content if the reports are invalid or coordinated.                                                                                                                                              
                                                            
  ### 6.3 Per-user shadow-ban                                                                                                                                                                                    
   
  When a user has accumulated **three suppressed pieces of content**,                                                                                                                                            
  their entire UGC footprint — captions, comments, profile fields,
  status notes — is hidden from every other user. The user                                                                                                                                                       
  themselves continues to see their own content. They receive no
  notification. This protects the community from repeat offenders                                                                                                                                                
  while avoiding adversarial escalation.                    
                                                                                                                                                                                                                 
  ### 6.4 Block                                             
                                                                                                                                                                                                                 
  Any user can block any other user via the kebab menu on a profile
  or a long-press on a pick row. Blocking is one-way and silent: the
  blocked user is not notified. After blocking:                                                                                                                                                                  
   
  - The blocked user's picks, comments, reactions, presence pings,                                                                                                                                               
    and live-spin status no longer appear anywhere in your view of
    Spindle.                                                                                                                                                                                                     
  - Your content remains visible to the blocked user (consistent                                                                                                                                                 
    with industry norms — blocks aren't broadcasts).
                                                                                                                                                                                                                 
  You can review and undo blocks at any time.               
                                                                                                                                                                                                                 
  ### 6.5 Rate limiting and anti-abuse                      

  - Each user can file at most **10 reports per 24-hour window**.                                                                                                                                                
  - Self-reports are blocked at the database level.
  - Duplicate reports on the same content are silently de-duplicated.                                                                                                                                            
  - All report and block actions are server-mediated via RPCs; the
    underlying tables refuse direct writes from clients.                                                                                                                                                         
                                                                                                                                                                                                                 
  ## 7. Your rights                                                                                                                                                                                              
                                                                                                                                                                                                                 
  - **Access**: every piece of data Spindle stores about you is
    visible to you in-app. We don't keep hidden profiles or shadow
    data.                                                                                                                                                                                                        
  - **Correction**: you can edit your profile, comments, status
    notes, and pick captions at any time.                                                                                                                                                                        
  - **Deletion**: as described in §4.                       
  - **Export**: a CSV export of your spin history is on our roadmap;                                                                                                                                             
    email **mike@spindle.app** in the meantime if you need a copy                                                                                                                                                
    before the in-app feature ships.                                                                                                                                                                             
                                                                                                                                                                                                                 
  ## 8. Security                                                                                                                                                                                                 
                                                            
  - All network traffic uses TLS.                                                                                                                                                                                
  - Authentication tokens are stored in platform secure storage
    (iOS Keychain, Android EncryptedSharedPreferences).                                                                                                                                                          
  - Our Discogs and Last.fm OAuth consumer secrets are stored only                                                                                                                                               
    on our server — never bundled into the app binary or transmitted
    to your device.                                                                                                                                                                                              
                                                            
  ## 9. Changes to this policy                                                                                                                                                                                   
                                                            
  We'll update the **Effective** date at the top of this document                                                                                                                                                
  when the policy materially changes. Significant changes will be
  announced via in-app banner before they take effect.                                                                                                                                                           
                                                                                                                                                                                                                 
  ## 10. Contact
                                                                                                                                                                                                                 
  - General: **info@spindle.app**                                                                                                                                                                                
  - Moderation: **mod@spindle.app**

  ## 11. Users in the EU, UK, and similar jurisdictions

  If you live in the European Economic Area, the United Kingdom, or
  another jurisdiction with similar privacy laws (e.g., Brazil LGPD,
  Quebec Law 25, California CCPA), the protections in §§1–10 apply to
  you and you have additional rights described below.

  ### 11.1 Data controller

  Spindle is operated by Mike Warner. For privacy requests or
  questions, contact **info@spindle.app**.

  ### 11.2 Legal basis for processing

  Under GDPR and UK GDPR, we rely on the following lawful bases:

  - **Performance of a contract** — account, profile, your collection,
    spins, social content, and deletion. We can't run Spindle without
    these.
  - **Legitimate interest** — product analytics (PostHog) and crash
    reporting (Sentry), used to improve and stabilize the app. You can
    object at any time (see §11.3).
  - **Consent** — Last.fm scrobbling and push notifications. Opt-in
    only; withdraw at any time in-app or by email.
  - **Legal obligation and legitimate interest** — moderation under §6.

  ### 11.3 Your rights

  In addition to access, correction, deletion, and export (see §7),
  you have the right to:

  - **Restrict processing** while we resolve a dispute about your data.
  - **Object to processing** based on legitimate interest — especially
    product analytics and crash reporting.
  - **Withdraw consent** for processing that depends on it (Last.fm
    scrobbling, push notifications).
  - **Lodge a complaint** with your local data protection authority.
    EU members are listed at https://edpb.europa.eu/about-edpb. The UK
    authority is the Information Commissioner's Office at
    https://ico.org.uk.

  To exercise any of these rights, email **info@spindle.app**.

  ### 11.4 International data transfers

  Your data is stored on Supabase's US-region servers (see §2).
  Transfers of personal data from the EEA or UK to the United States
  are made under Standard Contractual Clauses (SCCs) via our data
  processing agreement with Supabase. The same legal mechanism covers
  PostHog (analytics) and Sentry (crash reporting) where they process
  data outside your region.

  ### 11.5 Retention

  We retain your account data for as long as your Spindle account
  exists. Upon account deletion (§4), no copy is retained by us.
  Supabase performs short-window backups on our database for disaster
  recovery; those backups are subject to Supabase's standard backup
  policy and not directly accessible to us.

  ### 11.6 Automated decision-making

  We do not use your data to make automated decisions that produce
  legal or similarly significant effects about you. We do not profile
  you beyond the aggregate product analytics described in §2.
