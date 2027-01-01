# attune-privacy — Change History

Full record of changes to the published site at attuneapp.io. Read on demand; not loaded
into sessions. Deploys are GitHub Pages, so a push to `main` IS the deploy.

---

- Jan 1 2027: **FREE WORKOUTS PAGE** at `/free-workouts/`: 15 minutes with no equipment, 20 minutes with dumbbells, first day on the gym machines. Written steps, no email, Download Attune after each. Linked from the guides list and the sitemap; guide pages not touched. Written steps only, because nobody has confirmed who owns the app's exercise videos.

- Dec 28 2026: **THREE SIGN-UP PAGES BECAME FULL GUIDES.** `pcos-breakfast-fix`, `lab-panel` and `glp1-snack-guide` had about 140 words each, so Google had nothing to rank. Now about 1,000 words each, every health claim sourced in the text, same addresses, same MailerLite groups.

  Their forms no longer open the Gamma downloads. Those promised a 14 day free trial (removed Oct 3 2026) and contradicted current guidance (routine reverse T3 and fasting insulin, no oats with PCOS, overstated snack protein). They open one page checklists at `/<slug>/checklist/`, styled by `lead/checklist.css`, noindex and left out of the sitemap on purpose.

  The 9 other Gamma downloads that promised the free trial were corrected in Gamma the same day (also AI coach, cycle based plan, reverse T3 and 35+ wording). Their health claims still need the full rewrite.

- Dec 28 2026: **LAST SHORT GUIDES DONE, NO FORM OPENS GAMMA ANY MORE.** `3-daily-habits-pcos` and `glp1-muscle-protocol` (now titled "Your GLP-1 week", same address) are full guides with checklists; `glp1-muscle-preservation` got a checklist. DO NOT bring back "40 percent of weight lost is muscle": a 2026 review of 20 trials found about 35 percent on semaglutide and 25 percent on tirzepatide, and similar on diets. DO NOT claim that cutting calories makes PCOS worse, or that a set day of the injection week is best for training. `5-signs-insulin-resistance` now treats crashes and cravings as things to notice, not proof. Leave the pages alone until about 25 Jan 2027, then compare Search Console.

- Dec 28 2026: **THIRD SET OF FULL GUIDES.** `3-lifts-pcos`, `4-lifts-cardio-ir` (now titled "Weights or cardio for insulin resistance?", same address) and `glp1-off-ramp`, each with a checklist at `/<slug>/checklist/` that replaces its Gamma download. DO NOT bring back the claims that cardio worsens PCOS, insulin resistance or belly fat, or that lifting beats cardio: the 2023 PCOS guideline and a 2026 review of 37 trials found no best type of exercise, and a review of 84 trials ranked vigorous cardio among the best for visceral fat. `pcos-belly-fat` said the opposite and was corrected.
  FOLLOW UP, same day: `pcos-belly-fat` and `5-signs-insulin-resistance` now open checklists at `/<slug>/checklist/` instead of their Gamma downloads. The 5 signs guide no longer recommends fasting insulin or HOMA-IR as routine tests (NIDDK: mainly for research; PCOS guideline: not accurate enough), matching `lab-panel`. Free trial and wrong app lines removed from the belly fat, 5 signs and off ramp Gamma files.

- Dec 28 2026: **THREE MORE SIGN-UP PAGES BECAME FULL GUIDES.** `pcos-fertility`, `247am-wakeup` and `pcos-and-thyroid`, each with a one page checklist at `/<slug>/checklist/` that replaces its Gamma download. The old downloads overclaimed: food as "the treatment" for fertility, night waking as "a hormone problem", diet and brazil nuts for Hashimoto's. DO NOT bring back the claim that 3am waking is usually cortisol or blood sugar; no good evidence was found for it. Sign 2 of `5-signs-insulin-resistance` said the same and is now about snoring and unrefreshing sleep.


- Dec 28 2026: **GOOGLE WAS GETTING TWO ADDRESSES FOR EVERY GUIDE.** Canonicals, og:url, structured data, internal links and the sitemap all used `/slug`, while GitHub Pages redirects that to `/slug/`. Everything now uses `/slug/`. KEEP THE TRAILING SLASH on any new guide, in all five places. Canonicals added to privacy.html, privacy/ (points at privacy.html), coaches.html and whoop-integration.html. Search Console, 27 Sep to 26 Dec 2026: 752 impressions, 14 clicks, almost all brand searches; no sitemap had ever been submitted.

  Each guide and /guides/ got an outlined App Store block (`.lm-app` in lead.css), tracked as `click_download` with location `guide_<slug>`. Outlined on purpose so the email form stays the main action. The three long guides' form fields were falling back to plain white browser boxes; styled in article.css.

- Sep 17 2026 (commit `96ad2b3`) — **THE FIRST SCREEN CARRIED A CLAIM AND A DOWNLOAD BUTTON WITH NO OUTSIDE VALIDATION.** The only review on the page, Daisy's five star App Store quote, sat below three full sections, so nothing on first paint told a visitor that anyone else had used the app. Added a `.hero-proof` block directly under the hero buttons: five stars, one verbatim sentence from that review ("As someone with PCOS this finally feels like it was built for me."), and the attribution. Cormorant italic so it reads as a pull quote rather than a badge; fades in at 0.9s behind the buttons; scales to 19px under the 900px breakpoint.

  DELIBERATE, do not "fix" either back. (1) ONE SENTENCE, not the whole review: the full paragraph in the hero buried the download button. Daisy's words are unedited, just trimmed. (2) THE FULL REVIEW STAYS in the testimonial section further down, so the quote appears twice on purpose. Cutting the lower section was offered and not taken.

  WHAT WAS REJECTED: aggregate social proof. A star average, a review count or a user total would all be more persuasive and Attune's real numbers cannot honestly carry any of them yet. The credible proof at this stage is specificity, one named review, not volume. Do not add invented counts.

  COST: hero button margin dropped 80px -> 34px and the proof block carries 56px, so the phone mockups start 112px lower. On a 900px tall viewport their top edge no longer peeks above the fold; it did before, by about 67px. Accepted knowingly. Spacing was tightened twice to limit it; going further made the hero cramped.

  ORIGIN: a gtm.help preview board told Denis the page "loses people" on the headline against "13 competing choices" with "no verified ratings". Checked against the live page: the headline quote was exact, the count was invented (8 clickables above the fold, 25 on the whole page), and the ratings claim was half true, right at first paint and wrong for the page. Only the first-paint half was worth acting on.

  VERIFIED: measured in a local render before pushing (quote at 787-847px inside a 1440x900 viewport, mobile overrides computing at 52px/19px, the existing `.phone-side` hide rule still applying after the new rules were inserted into that media query), then confirmed live with a cache buster after the Pages build.

  NOT COVERED: the drop off this does not touch. Attune's failure is post signup, 8 workout starts to 3 completions, and no hero change moves that number.

- Sep 6 2026 (commit `387dcac`) — **THE LIVE PRIVACY POLICY NAMED A VENDOR THE APP HAD STOPPED USING AND OMITTED ONE IT HAD JUST ADDED.** Attune moved analytics from Amplitude to PostHog and turned on masked session replay the same day. The policy still said "App interactions tracked via Amplitude analytics (anonymised)", still listed Amplitude as a data-sharing recipient, and **did not mention screen recording at all**. It had read "Last updated: April 2026" throughout.

  Three corrections: Amplitude replaced with PostHog in both the usage-data list and the sharing list; session recording disclosed explicitly, including what masking does and does not hide, on the reasoning that a user cannot judge "we record your sessions" without knowing her bloodwork, cycle data and photos are masked before the recording leaves the device; and **"anonymised" dropped**, because the app calls `identify()` with the Supabase user id, so usage data is linked to her account and the old wording was not accurate.

  TWO TRAPS THIS REPO SETS, both hit during the change. (1) `privacy.html` and `privacy/index.html` are DUPLICATES — editing one silently leaves the other serving the old text. (2) Verifying the deploy with a plain fetch returns a CACHED page and looks like a failed deploy; use a cache buster, `curl -s "https://attuneapp.io/privacy/?cb=$(date +%s)"`, and expect a minute or two of Pages rebuild.

  ROOT CAUSE WORTH NAMING: the policy lives in a DIFFERENT repo from the app, so no code change can ever remind anyone it has gone stale. A privacy check was added to the `release` skill as preflight step 6, conditional on the diff actually changing data collection.

  NOT COVERED BY THIS: the **App Store Connect App Privacy declarations** are a separate legal statement and were left to Denis.
