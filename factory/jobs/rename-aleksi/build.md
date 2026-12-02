# rename-aleksi: build notes

Branch `factory/rename-aleksi`, pull request https://github.com/fumnanyanketa/puhuscribe-v3/pull/36 (open, not merged). Origin/main was merged in before the push, so the owner's final hero subline (merge 80a760b) is kept word for word.

## What I built

The owner's decision of 4 November 2026: the app and the AI tutor are both called Aleksi.

- Every learner-visible "PuhuScribe" and "Otso" now says "Aleksi". That covers the app's page title, the landing page's title and share tags, the landing page, both sign in code emails and their subject line, the privacy notice (first layer, full notice, "More about Aleksi"), the data download's "about" text, both consent texts, the tutor's screens and status lines, the account page row, the avatar's alt text (its fallback letter is now "A"), the owner page sign in line and the design reference page.
- The tutor's system prompt (`worker/tutor-prompt.ts`) now starts "You are Aleksi", and the chat it sends labels the tutor's turns "Aleksi:". Personality and rules are unchanged.
- The downloaded data file is now called `aleksi-data-<date>.json` (it was `puhuscribe-data-<date>.json`). Learners see that name, so I counted it as learner-facing.
- Wordmark: "Aleksi" in Poppins ExtraBold (800), one colour (the ink the old "Puhu" used), beside the same sprout mark, in the same two places (owner page, design reference page). I made the outlines the same way as the old ones: fontTools traced `poppins-latin-800-normal.woff` from `@fontsource/poppins` at 40 px with -0.03em spacing. The same method reproduces the old PuhuScribe outlines exactly, which I checked. `design/assets/wordmark.svg` and its README row are updated.
- Landing pictures: I ran `e2e/landing-shots.spec.ts` against a fresh build. The two chat pictures (`otso.webp`, `hero-otso.webp`) now show "Talk with Aleksi", the name "Aleksi" and "Aleksi's replies are written by AI". The other five came out byte for byte the same, except `say-it.webp`, which differs only in its random sound wave, so I kept the old file. I checked every picture by eye.
- `factory/jobs/17-landing-page/approved-copy.md` matches the page; the old wording of each changed sentence is kept after "Was:".

### Consent versions (please note)

- **Tutor consent** text changed, so `TUTOR_NOTICE_VERSION` moves from `tutor-2026-11.2` to `tutor-2026-11.3`. Consequence: anyone who already turned the tutor on sees the consent screen once more before their next chat.
- **Voice consent** text changed too (it named PuhuScribe and Otso), and its test refuses a changed text without a new label, so `VOICE_NOTICE_VERSION` moves from `voice-2026-11.1` to `voice-2026-11.2`, with the new fingerprint added and the old ones kept. I kept `voice-2026-11.1` in `TUTOR_VOICE_VERSIONS`, so a learner who agreed under the old text can still speak to the tutor without being asked again. The only differences are the name and "we keep" in place of "PuhuScribe keeps". If the owner wants everyone to re-agree, remove `voice-2026-11.1` from that list.

### Not renamed, on purpose

- Internal names, as the plan says: database tables and columns, API routes, cookie names (`puhuscribe-auth`), env names, local storage keys, file and folder names (`public/otso/avatar.webp`, `public/landing/otso.webp`, `src/tutor/OtsoAvatar.tsx`), constants such as `OTSO_UNAVAILABLE`, the JSON field `otso` between Worker and app, the health check's `service: 'puhuscribe'`, and test labels and test names.
- Code comments that mention Otso or PuhuScribe (history; learners never see them). Some of these comments end up inside the built browser files as CSS comments and a JSON note, but nothing shows them on screen.
- The landing page's `og:url` still says `https://puhuscribe.exentrik.co/`. The plan said not to add meetaleksi.com, and choosing the live address is the owner's later call.
- The review site for the native reviewer ("PuhuScribe review"): reviewer-facing, not learner-facing.
- The token `--color-wordmark-quiet` is no longer used by the wordmark. I left it in `tokens.css` and `design.md` to keep the diff small; it can go in a later tidy-up.

## Finnish learning content

- No approved Finnish line, audio file or approval file names Otso. The only "otso" in the data is the lemma in `data/finnish_frequency_lemmas.json` (a frequency list, not a line learners see). Nothing changed there, and nothing goes to the native reviewer from this job.
- No approved line or speaker is called Aleksi either, so the tutor's name does not clash with a dialogue character today.
- The tutor's phrase rule (`content/checks/tutor-thresholds.json`, `src/lib/tutor-words.ts`) has no special case for "Otso": the tutor plays a person in today's dialogue and never says its own name, and a name it has not met is outside the allowed words. "Aleksi" is handled the same way, so nothing needed changing.

## Wording for the owner to approve

Every learner-facing sentence that changed, old then new. The first group changes more than the name; the rest only swap the name.

### Reworded because the app and the tutor now share a name

1. Landing, "Remember the words you learn".
   Old: "PuhuScribe brings each word back just before you would forget it, so it stays with you."
   New: "Each word comes back just before you would forget it, so it stays with you."
2. Landing, question "What happens to my voice and data?".
   Old: "What PuhuScribe keeps is stored in the EU, and you can download or delete it any time. Chats with Otso are handled by an AI provider in the US and aren’t saved."
   New: "What we keep is stored in the EU, and you can download or delete it any time. Chats with Aleksi are handled by an AI provider in the US and aren’t saved."
3. Tutor consent screen and privacy notice (shared sentence).
   Old: "PuhuScribe does not keep your messages or Otso’s answers. It keeps only a line for each AI call: which session, when, which model, how many tokens and what it cost."
   New: "We do not keep your messages or Aleksi’s answers. We keep only a line for each AI call: which session, when, which model, how many tokens and what it cost."
4. Speaking feedback consent, last paragraph.
   Old: "When you speak an answer to Otso, the AI tutor, the service turns your recording into text in the same way. That text goes to Anthropic in the United States so Otso can answer, and PuhuScribe keeps neither the recording nor the text."
   New: "When you speak an answer to Aleksi, the AI tutor, the service turns your recording into text in the same way. That text goes to Anthropic in the United States so Aleksi can answer, and we keep neither the recording nor the text."
5. Tutor chat, "Speak to Aleksi" sheet.
   Old: "Your recording goes to Microsoft's speech service in the EU, which turns it into text. That text goes to Anthropic in the United States so Otso can answer. PuhuScribe keeps neither the recording nor the text. Turning this on also turns on speaking feedback in your lessons."
   New: "Your recording goes to Microsoft's speech service in the EU, which turns it into text. That text goes to Anthropic in the United States so Aleksi can answer. We keep neither the recording nor the text. Turning this on also turns on speaking feedback in your lessons."
6. Privacy notice, first layer, "Talking with Aleksi".
   Old: "Only if you turn Otso on. Your chats with Otso, typed or spoken, go as text to Anthropic in the United States. PuhuScribe does not save them."
   New: "Only if you turn Aleksi on. Your chats with Aleksi, typed or spoken, go as text to Anthropic in the United States. We do not save them."
7. Privacy notice, Anthropic's role.
   Old: "Writes Otso's replies, only if you turned Otso on. It receives your chats with Otso as text: what you type, the text of what you say and Otso's earlier lines, with Otso's instructions and the Finnish words and lesson lines you have met. PuhuScribe does not save the chat."
   New: "Writes Aleksi's replies, only if you turned Aleksi on. It receives your chats with Aleksi as text: what you type, the text of what you say and Aleksi's earlier lines, with Aleksi's instructions and the Finnish words and lesson lines you have met. We do not save the chat."
8. Privacy notice, "More about Aleksi".
   Old: "Anthropic Ireland, Limited processes the chats for PuhuScribe, as our processor, in the United States. The transfer is covered by the EU Standard Contractual Clauses."
   New: "Anthropic Ireland, Limited processes the chats as our processor, in the United States. The transfer is covered by the EU Standard Contractual Clauses."
9. Privacy notice, "More about Aleksi".
   Old: "PuhuScribe adds nothing that identifies you, such as your email, account or guest id, or your IP address."
   New: "We add nothing that identifies you, such as your email, account or guest id, or your IP address."
10. Email sign in (two screens). Old: "If this email already has a PuhuScribe account, the code signs you in to that account instead. …" New: "If this email already has an Aleksi account, the code signs you in to that account instead. …" ("a" became "an"; the rest is unchanged.)
11. Email sign in. Old: "If this email has a PuhuScribe account, we sent it a 6 digit code." New: "If this email has an Aleksi account, we sent it a 6 digit code."

### Name swap only (PuhuScribe or Otso becomes Aleksi, nothing else changes)

Landing page
- Page title and share title: "Aleksi | Learn the Finnish people actually speak"; share site name "Aleksi".
- Hero phone description (screen readers): "The Aleksi app on a phone: the road to A1 opens with its first stop, Meeting people."
- "Along the journey, you meet Aleksi, your AI tutor, for short chats. He only uses words you’ve already learned, so you can keep up. Type your answer or say it out loud."
- Chat picture description: "A short chat with Aleksi, the AI tutor, in the app, with the English meaning under each reply."
- The small floating chat card's name: "Aleksi".

App
- Browser tab title: "Aleksi".
- Front door: "Starting creates a guest account on this device so your progress is saved. Aleksi is for adults, 18 and over."
- Owner page: "Sign in with your Aleksi account to see the numbers."
- Sign in code emails: subject "Your Aleksi code"; body "Your Aleksi code is".

Tutor
- Heading and button: "Talk with Aleksi"; voice sheet title "Speak to Aleksi"; name above the first line "Aleksi"; avatar description "Aleksi, your AI tutor".
- "Aleksi's replies are written by AI and checked to use only words you know."
- Guest card: "Aleksi is a short chat at the end of each lesson from stop 4. Add your email to talk with him, so your progress stays with your account."
- "Aleksi is not available right now."
- "Aleksi has talked enough for today. You can talk to him again tomorrow."
- Status lines: "Aleksi is answering." / "Aleksi is answering" / "Aleksi answered." / "Aleksi answered. The chat is finished." / "Aleksi did not catch that. Try again, or type your answer." / "Aleksi is waiting for your answer."; screen reader labels "Aleksi, AI" and "Aleksi".
- Consent: "Aleksi is an AI tutor. At the end of a lesson he has a short chat with you, using only Finnish words you have met." / "What you type or say in the chat, Aleksi’s earlier lines and the list of Finnish words you have met go to Anthropic, the AI company, in the United States. We never send your email or account. What you type or say to Aleksi is sent as text, so leave out personal details." / "You can turn Aleksi off at any time on your account page."
- Account page row: "Talk with Aleksi".

Speaking feedback consent
- "To give you feedback, Aleksi records your voice only while the record button is on, for a few seconds per line."
- "The recording goes from this phone through Aleksi's server to Microsoft's speech service in the EU. The service turns it into text, and Aleksi compares that text with the line."
- "Microsoft does not keep your recording, and Aleksi deletes it as soon as your feedback is ready."
- "Aleksi keeps the text the service heard and how close it was, to check that the feedback works. That text is deleted after 90 days."

Privacy notice and data download
- Headings "Talking with Aleksi", "Who runs Aleksi", button "More about Aleksi".
- "While you use Aleksi. A guest account is deleted after 90 days without use, and an email account after 24 months."
- "Aleksi is part of the product family of Exentrik, a product studio in Finland." (the owner's own sentence, name swapped)
- "This notice explains what Aleksi keeps about you and why, …"; "<name> is responsible for your data in Aleksi."; "Aleksi uses only the sign in cookies it needs to work. …"; "Aleksi is for adults, 18 and over."
- "Calls to Aleksi": "One line for each time Aleksi, the AI tutor, was asked for a reply: … No text: not your messages and not Aleksi’s answers." and "… You can turn Aleksi off at any time on the account page."
- Visit count: "When you open Aleksi, we add one to a count … Aleksi's database does not keep it. …"
- Supabase: "Until Aleksi chooses its own email sender, Supabase also sends the sign in code emails."
- "On the free plan Aleksi uses, Supabase keeps its API and database logs for 1 day …"
- Download file: "Everything Aleksi keeps about your account, as it was when you downloaded this file." and "Files kept outside the database. Aleksi keeps none today, so this part is empty."

Design reference page (owner and reviewers only): "Every design value and screen part of Aleksi, …".

### Small questions for the owner

- "You can turn Aleksi off" and "Only if you turn Aleksi on" sit under the tutor's heading, so I left them. If they read as switching off the whole app, "turn the chats with Aleksi off" is the alternative.
- The chat heading stays "Talk with Aleksi" (the old one was "Talk with Otso"), not "Chat with Aleksi".
- The wordmark keeps the sprout mark beside the name. Dropping it is a one-line change.

## Tests and which statements they protect

This job has no spec with numbered "done when" statements; it follows the owner's approved plan. I updated every test that pins learner-facing text to the new wording, keeping what each one protects:

- `src/lib/voice-consent.test.ts` [speak 1] [speak 2]: new fingerprint for `voice-2026-11.2`, old ones kept; the text checks use the new name.
- `src/screens/protected-copy.test.ts` [redesign 43] [redesign 29]: the whole speaking consent text word for word, now with `voice-2026-11.2`; the sign in and front door sentences.
- `src/privacy/first-layer.test.ts` [redesign 39] [tutor 25], `src/screens/privacy-page.test.ts` [analytics 29] and others: the new headings and sentences.
- `tests/personal-data.test.ts` [accounts 15]: the email subject "Your Aleksi code".
- `worker/account.test.ts`: the download file name.
- Browser tests (paused, not run) updated the same way: `e2e/account-pages`, `accounts`, `front-door` (tab title "Aleksi"), `redesign-pages`, `redesign-road` (the wordmark check now matches "Aleksi" exactly, so the avatar's "Aleksi, your AI tutor" cannot satisfy it by accident), `redesign-evidence`, `speaking-feedback` (version label), `landing-shots`, `tutor-evidence`.
- New: `e2e/rename-evidence.spec.ts`, which takes this job's evidence screenshots on purpose (`PUHUSCRIBE_EVIDENCE=1`).

No test was deleted or weakened.

## Check results

- `npm run check:code` (type check, lint, format check): passes. Note: in this new worktree, git's local line ending setting checked out `design-drafts/` with Windows line endings, which made the format check fail on 13 files I did not touch. I checked those files out again with Unix line endings; nothing in them changed in git.
- `npx vitest run` (all unit tests): 1267 passed, 3 failed, all three in `scripts/hooks/commit-tool.test.ts`, which took 6 to 9 seconds each under the full parallel run. Run alone, that file passes 13 of 13. It runs git and gitleaks and does not touch anything this job changed.
- Touched unit test files, run together: 8 files, 146 passed, 2 skipped.
- Commit hooks (Prettier and gitleaks) passed on every commit.
- `PUHUSCRIBE_LANDING_SHOTS=1 npx playwright test e2e/landing-shots.spec.ts --project=chromium`: 7 passed.
- `PUHUSCRIBE_EVIDENCE=1 npx playwright test e2e/rename-evidence.spec.ts --project=chromium`: 10 passed.
- The rest of the browser tests, the database tests and the evals were not run (paused until the MVP, as the plan says).
- Built browser files searched for "PuhuScribe" and "Otso": only code comments and a note in the thresholds JSON remain, none shown on screen.

## Evidence

In the branch, `factory/jobs/rename-aleksi/evidence/`, Chromium at 375 x 812, all checked by eye: `home.png`, `lesson.png`, `tutor-chat.png`, `tutor-consent.png`, `tutor-guest.png`, `account.png`, `create-account.png`, `privacy-first-layer.png`, `privacy-full.png`, `landing-top.png`, `landing-chat-section.png`, `landing-full.png`, `wordmark.png`.

## How to run it locally

From the worktree `.worktrees/rename-aleksi`:

1. `npm ci`
2. `VITE_DESIGN_REFERENCE=1 npm run build`
3. `PUHUSCRIBE_EVIDENCE=1 npx playwright test e2e/rename-evidence.spec.ts --project=chromium` remakes the screenshots; `npx vite preview --port 4173` serves the built app to open by hand (the landing page at `/`, the app at `/learn`).

Result: checks pass
