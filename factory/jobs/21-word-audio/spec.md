# Job 21-word-audio: A spoken clip for every word a learner can tap, approved by the owner part by part

Feature `word-audio`. Needs a decision. GA. Flag: look closely (Finnish learning content, paid services, database access rules). Date: 3 November 2026. Builds on jobs 5, 7, 8, 9, 12, 13, 19 and 20 as merged on main, and on part 1 as published on 2 November 2026. Test label: `[word-audio N]`.

## Summary for the owner

1. Today the play buttons on the word card replay the whole lesson line. After this job, a word with an approved clip plays just that word: the spoken form in the "People say" tile, the written form in the "Books write" tile. One extra button, "Play the whole line", keeps the line one tap away.
2. Azure reads each word form once, in one voice (Selma, the voice of Maria, who is in every dialogue). A form that sounds the same in speech and writing gets one clip. The same text is never read twice, and a clip is only made again when its text changes.
3. Cost is €0. The road holds 1,033 changed forms and 767 dictionary forms. Counted from those two files, the words need at most 20,037 characters (the real number is lower, because repeats are counted). With this month's use and the line clips of parts 2 to 6 still to make, the worst case for November is about 75,000 characters, 17 percent of the 450,000 guard and 15 percent of Azure's 500,000 free characters.
4. You listen and approve part by part, on a listening page like the reviewer's. You can mark any clip "Sounds wrong". Marked clips are never served, and those words keep playing the line. Part 1 is already live: its word clips are served only after you have listened to them and approved them in writing.
5. Your calls: where you listen (call 1), how the card offers the whole line (call 2), whether you hear every clip or a sample (call 3), what happens to clips you mark wrong (call 4), and one finding outside this job: the word card shows no English meaning today, because the Worker does not send it (call 5).

## What it is

When a learner taps a word in a dialogue, the word card opens. Its play buttons will say that one word, in spoken Finnish and in written Finnish, read by the same Azure voice every time. The whole line stays one tap away. Clips go live only after the owner has listened to them, part by part, and approved them in writing.

It serves P5 (spoken Finnish first, written Finnish alongside, both with audio) and P1 (the word is still heard inside its dialogue line).

## Done when

Terms. "The road drafts" are the 108 files `content/drafts/<slug>/draft.json` from job 20. "A form" is one entry of a draft's `forms` list; its "content id" is the `form-…` id there, and in the database it is the `forms` row with the same lemma, form tag, written text and spoken text. "A part's words" are the forms whose first line, ordered by stop, dialogue and line, is in that part. "A word clip" is one MP3 of one Finnish text read alone. "Browser test" means Playwright at 375 x 812 in Chromium and WebKit on a throwaway local Supabase (job 6). "Pytest" runs in the existing Python check with real Voikko. Each test name carries `[word-audio N]`.

### Which words get a clip

1. **The word list.** `python scripts/generate/road_words.py list --part <n>` (a new file) prints the part's words in road order: content id, written text (`surface_kirja`), spoken text (`surface_puhe`). A form needs a clip of its written text, and a clip of its spoken text when that text is different. One clip serves every form and register with exactly the same text. The six earlier drafts' forms are part 1 words. The test fixture forms (units 901 and 902) get none. Pytest on the real drafts: `minä`/`mä` needs two clips; `on`/`on` needs one, used for both registers; two forms with the written text `tässä` share one clip; every form of the 108 drafts belongs to exactly one part.
2. **Exactly the stored text.** The text sent to Azure is the form's text as stored, with nothing added: no full stop, no SSML element other than `speak` and `voice` (the two tags Azure does not bill). Pytest on the request body for `mä`.

### Voice and storage

3. **One voice for every word.** Every word clip is read by `fi-FI-SelmaNeural`, set once as `WORD_VOICE` in `road_words.py`. Pytest: every entry of `content/words/clips.json` names that voice. Changing the voice later makes every clip again (documented in `docs/content-pipeline.md` with the character count).
4. **Stored once, keyed by what was read.** A clip lives at `content/words/audio/<first 16 characters of its request hash>.mp3`, where the request hash is `voice.py`'s existing `request_hash(text, voice)`. `content/words/clips.json` (format `puhuscribe-word-clips-1`) has one entry per clip: text, voice, provider, source (`synthetic`), file, the file's SHA-256 and the request hash. A test fails when two entries share a request hash, when a file has no entry, or when an entry's file is missing or does not match its SHA-256. `.gitattributes` has `eol=lf` for `content/words/*.json`.
5. **Never read twice unless the text changes.** A clip is kept when its file exists, its SHA-256 matches, its request hash equals the hash of its text and `WORD_VOICE`, and its provider is the run's provider. Anything else is read again. A changed text has a new request hash, so it gets a new clip. Nothing is deleted automatically: `road_words.py unused` lists clips that no form uses, and the manager removes them only on the owner's word. Pytest with the fake provider: a kept clip costs 0 characters and makes no call; each change on its own (text, voice, provider, file bytes, missing file) makes it be read again; a second run for the same part makes no call.
6. **Counted before any call, inside the free allowance.** `road_words.py count-characters --part <n>` (or `--part all`) prints the exact characters and the number of clips still to make. The `voice-words` task refuses before its first call when this month's logged characters plus its own would pass 450,000, and when `content/logs/ai-calls.jsonl` has changes git does not hold (both are `voice.py`'s existing checks, unchanged). Every call is logged in that file with its characters, its cost (0 on the free tier) and `"dialogue": "words-part-<n>"`; `log_costs.py` sums word clips by part. The job 12 test that counts voice calls per dialogue stays green unchanged. Pytest with a fake clock covers the count, both refusals and the log line.
7. **A run never outlives its upload.** A new task `voice-words` (input part 1 to 6) in `.github/workflows/a1-road.yml` holds the Azure key in its own step only, keeps the workflow's pinned actions and its secret check before upload, and returns `content/words/` and the log as an artifact. A run makes at most 600 clips (30 minutes at Azure's free limit of 20 requests a minute), then stops, says how many remain, and uploads what it made, so the 45 minute timeout never cancels a run before its upload. The next run carries on. Pytest: with a cap of 3 and 5 clips to make, a run makes 3 and reports 2 remaining; the existing workflow test also checks the new step (key in that step only, every action pinned to a full commit hash).

### The owner listens and approves

8. **A listening page per part.** `road_words.py listening-page --part <n>` writes one self contained page (the audio is inside the file and it loads nothing from the network). It lists the part's clips that no earlier part's approval holds, grouped by stop in road order. Each row shows the written text, the spoken text, the form's English meaning, a play button for each clip, and a "Sounds wrong" switch with an optional note box. A clip used for both registers shows once with "Same in speech and writing." Clips already approved in an earlier part are counted in one line at the top and not asked again. The page shows how many clips have been played and how many have not. "Download my marks" saves `word-marks-part-<n>.json` (format `puhuscribe-word-marks-1`) with the part, every clip's request hash, the marks, the notes and the played count. The page approves nothing; the file holds marks only. Browser tests: the file downloads with no clip marked, and with two clips marked and one note; a 40 letter word wraps at 375 px (`overflow-wrap: anywhere`); a text holding `<script>` shows as text; every button has token colours in WebKit dark mode.
9. **Listened to on the private review site** (owner's call 1, recommended A). The review site build (job 13) accepts a listening page entry, `/words/part-<n>`, next to the dialogue pages. The manager lists a part's page on the owner's instruction. The existing review site tests stay green, and the anonymous browser test also opens the words page and lands on Cloudflare Access with no Finnish text shown.
10. **The owner's approval of a part's words.** `content/approvals/part-<n>-words.json` (format `puhuscribe-owner-word-approval-1`) is added only by the manager, on the owner's written instruction, made by `road_words.make_word_approval` from the owner's own line and the marks file. It holds the owner's approval line word for word with its date, the part, the voice, and for each of the part's words and each register a clip fingerprint: the SHA-256 of the content id, the register, the text, the voice and the clip file's SHA-256. Clips marked "Sounds wrong" are listed under `not_approved` with their note and get no fingerprint. A marks file whose played count is below the number of clips makes the helper stop and print the gap, so the manager can tell the owner before writing the file. `content/approvals/part-<n>.json` is never changed by this job: a test checks that `part-1.json` has the same git blob hash as on main before this job.
11. **A changed clip or text voids only that clip.** Publishing recomputes every fingerprint from the current drafts and clips. A clip whose fingerprint differs, that is not listed, that is listed under `not_approved`, or that came from the fake provider is left out, and the run prints each one with its reason. The whole run refuses and writes nothing when the words approval file is missing, its line or date is empty, its part or voice differs, or the part's dialogues are not published under a valid `part-<n>.json`. Pytest covers each refusal, each left out case, and that changing one form's text leaves every other clip of the part publishable.

### The database

12. **The table `public.form_clips`.** Columns: `form_id` (bigint, references `forms`, no cascade delete), `register` (`finnish_register`), `audio_key` (checked against `^words/[0-9a-f]{12}\.mp3$`), `status`, `approved_at`, `approval_ref`. Primary key `(form_id, register)`. The same rules as the other content tables: approving needs an approved form, a key, a time and a reference this row never had (`private.approval_history`); an approved row cannot change; setting it back to draft or retiring it clears the approval and keeps the old pair in history. pgTAP gives each rule its own failing case.
13. **Access rules.** The migration revokes all access on `form_clips` from `anon`, `authenticated` and `service_role`, grants `select` to `authenticated` only, turns on row level security and adds one read policy: the row is approved and its form is approved. The forms read rule does not look at `form_clips`, so the two rules cannot loop. pgTAP (`supabase/tests/database/word_clips.test.sql`) proves: `anon` and `service_role` read nothing; a learner reads an approved clip of an approved form; a learner cannot read a draft clip, or an approved clip of a retired form; a learner cannot insert, update or delete. Each grant and each condition of the policy has its own failing case, shown by removing it on purpose and watching only its own test go red. `src/lib/database.types.ts` is the Supabase CLI's exact output. The table holds no learner data.
14. **One publish migration per part's words.** `road_words.py publish --part <n>` writes `supabase/migrations/<timestamp>_publish_words_part_<n>.sql`, later than every migration on main and than the part's dialogue migrations. It finds each form by lemma, form tag and both texts, and stops with the form named when it is missing or not approved. It inserts each clip row as a draft and approves it with `content/approvals/part-<n>-words.json#<content id>/<register>`. A row already approved with the same key is left alone, so a second run changes nothing; a row approved with another key stops the migration with both keys named (changing a live clip is out of scope). It copies each approved clip to `public/audio/words/<first 12 characters of the file's SHA-256>.mp3`. Pytest checks the committed migration equals the publisher's output, and a generated pgTAP test, acting as a learner, reads exactly the part's approved clips.
15. **Only approved clips reach the app.** `tests/content-audio.test.ts` also reads the words publish migrations: every file under `public/audio/words/` is named by one, with a matching SHA-256, and every published key has its file. No existing rule of that test is removed. Pytest: after publishing a part with one clip under `not_approved`, that clip is not in `public/audio/words/`. Nothing under `content/` reaches the built app (existing test). A test refuses a dialogue slug `words`, so line audio and word audio never share a folder.

### The app

16. **The Worker sends a form's clips.** Wherever the Worker sends a `WordForm` (today's session lines, review lines and the finish screen's new words), it reads `form_clips` for those forms with the learner's own token and adds `spokenClip` and `writtenClip` (`/audio/<key>`) only for rows the database returned. A key that does not match the pattern is dropped. When the clip read fails, the session is still served without clips and the card plays the line, and nothing on screen says otherwise. The read asks only for the forms being sent (at most about 70 forms, so 140 rows, under the 1,000 row cap). Worker unit tests with a fake database: both clips, one clip, none, a bad key dropped, a failed read, and no user id in the answer.
17. **The word card plays the word.** When the tapped word's form has a clip for a register, that tile's play button plays the word clip and is named "Play the spoken word" or "Play the written word". The play button beside the large word plays the clip of the register the word was tapped in, named "Play the word". The hidden caption "Plays the whole line." shows only when the card has no word clip.
18. **The whole line stays one tap away** (owner's call 2, recommended A). When the card has at least one word clip, it shows one more play control, "Play the whole line", which plays the line in the register the word was tapped in. Starting any control stops the one playing, as today. Focus stays in the card, Escape and a tap outside still close it.
19. **No approved clip, no change.** A register with no approved clip plays the whole line, with today's name ("Play the spoken line"), exactly as on main. This covers every part not yet approved, every clip marked "Sounds wrong", and a form whose clip read failed. A card with no clip at all looks and behaves exactly as on main.
20. **Every word card follows the same rule.** Hear it, Understand it, Say it, Keep it and the finish screen's new word chips. `src/screens/new-words.ts` accepts the two optional fields and drops one that does not start with `/audio/words/`. The patterns panel is unchanged. Vitest covers the card's choice of source and name for both, one and no clips.
21. **Browser tests.** On the throwaway database, the test setup gives two fixture forms clips (test files only; the existing build test proves no fixture reaches a production build). Pressing each button requests the expected file: the word clip for the tiles and the large word, the line for "Play the whole line", the line for a form without clips. Names are as in 17 to 19. A 40 letter word still wraps in the card at 375 px. The new control passes contrast in WebKit dark mode.

### Part 1, then parts 2 to 6

22. **Part 1 waits for the owner's ears.** After the code merges: the `voice-words` task runs for part 1; the manager lists its listening page; the owner listens and writes an approval line and sends the marks file; the manager adds `content/approvals/part-1-words.json`; the publish task writes the migration and the clips on a branch; the owner approves that merge; the migration reaches the test project through the usual merge run. Until then every part 1 word card plays the line, as today. Then the evaluator, on the preview at phone size, taps five words that change between speech and writing and five that do not, and hears the word; a clip the owner marked still plays the line. Until the owner approves, this statement is open, and the manager records it as open in `factory/features.json` and `factory/todo.md`.
23. **Parts 2 to 6 the same way.** A part's words are published only after its dialogues. The owner may approve a part's dialogues and its words in one sitting, but each has its own file and its own written line.
24. **Written down.** `docs/data-model.md` describes `form_clips`, its rules and the words approval file. `docs/content-pipeline.md` gets "Word clips": the files in `content/words/`, the voice, the keep rule, the run cap, the listening page, the approval file and how to publish. `docs/conventions.md` adds the `[word-audio N]` row. The README running costs line names word clips on Azure's free tier.
25. **Numbers in `build.md`.** The exact characters and clips per part and for the road, this month's logged total before and after each run, the audio size in `content/words/audio/` and in `public/audio/words/`, and GitHub run minutes. If word clips in both folders pass 60 MB, the builder stops and tells the manager. The job is done only when `summary.md` carries the owner's own written "approved" line with the date (GA).

Product rules from `AGENTS.md` that apply: nothing unchecked is served, so a clip is served only after the owner's approval; AI is not used at all in this job; both registers with audio; dialogues, never word lists, so the listening page is an owner tool on the private review site and never a screen in the app; standard Helsinki spoken Finnish, no dialect; grammar stays a card behind a tap; agents use only the test database; no keys in code, logs or chat; the voice service sits behind `scripts/generate/providers/voice.py` only; never delete or weaken a test; no placeholders; client text in English; Finnish content goes to the native reviewer after launch, as for the lines.

## Threat model (GA)

**Worst thing a malicious person could do here.**
- Put a wrong or offensive sound behind a word every learner taps. Routes: swap a clip file after approval, edit the publish migration, hand write an approval file, or serve a clip before approval. Defences: the fingerprint binds each approved clip to its text, voice and file hash (10, 11); public files must match a published key's hash (15); `public/audio/words/` is written only by the publisher from approved clips; publishing reaches a database only through a merge the owner approves; only the manager adds approval files, on the owner's own written line, which the summary quotes.
- Point a word card at another file. Defences: the key pattern is checked by the database (12), by the Worker (16) and by the browser (20); keys reach the browser only from the Worker.
- Steal the Azure key and run up a bill. Defences: the key sits only in the `voice-words` and `voice` steps; the workflow starts by hand only; `voice.py` refuses any tier without a known price, so only the free tier runs; the 450,000 character guard (6); the owner's €10 alert on the speech account (factory plan decision 7).
- Read other learners' data. Nothing here holds learner data. The Worker reads clips with the learner's own token (16).

**Data we must protect.** The Azure key. The integrity of the approval files and of the clips. No learner data is read, sent to Azure or stored: Azure receives only Finnish word texts from the road files. `form_clips` holds no learner column, so the data export and deletion are unchanged.

**What the system refuses, even if asked nicely.**
- Serving a clip that has no approval entry matching its current fingerprint, or that the owner marked "Sounds wrong". There is no override switch.
- Writing an approval file without the owner's own written line.
- Publishing a clip from the fake provider.
- Voicing past 450,000 characters in a month, or with an uncommitted voice log.
- Reading a clip again that is already kept.
- Deleting clips on its own.
- Sending learner data to a voice or AI service, or calling an AI service at all.
- Reading or writing any database other than through migrations and the test database.
- Printing or logging a key.

## Decision

| # | Choice | Pick | Runner up | Why the runner up lost |
|---|---|---|---|---|
| 1 | Which texts get a clip | The written text of every form, plus the spoken text where it differs; one clip per distinct text | One clip per form and register | The same text would be read many times (for example `on` in both registers, `tässä` in two forms), costing characters, voicing time and the owner's listening time for identical sound |
| 2 | Voice | `fi-FI-SelmaNeural` for every word | The voice of the speaker of the line the word was tapped in | The road has no speaker neutral voice: `content/road/speakers.json` gives each speaker Harri, Noora or Selma. Per speaker clips would mean up to three clips per text, about three times the characters and listening, and the same word would sound different from line to line. Selma is Maria's voice, and Maria is in every dialogue, so learners hear it most. Noora or Harri cost the same if you prefer them at approval |
| 3 | Where the clip keys live | A new table `form_clips` with its own approval | Two audio key columns on `forms` | Approved forms are frozen. Adding keys to part 1's live forms would mean withdrawing and approving again over a thousand forms, and every later clip fix would withdraw a form and hide its card. A separate table gives a clip its own approval and leaves the forms untouched |
| 4 | How the browser learns a clip exists | The Worker sends only approved keys | Derive the file name from the text and try it, falling back on a missing file | A guessed name would play any file present in `public/`, approved or not, and a missing file shows a failure first. The approval would not be enforced by the database |
| 5 | How the owner's approval binds the clips | A separate file per part, `part-<n>-words.json`, one fingerprint per form and register | Adding the clips to the dialogue fingerprints in `part-<n>.json` | That would change part 1's fingerprints and void a live approval given on 2 November, and one clip fix would void every dialogue using that word. Per clip binding lets one bad clip be left out without holding back the rest |
| 6 | Which part approves a word | The part where the form first appears | Every part that uses the form | A common word would be approved six times. The first part is where the learner first meets it |
| 7 | The owner's listening tool | A self contained page like job 7's review page, with "Sounds wrong" marks and a downloaded marks file | Listening inside the app on the preview | The app would have to serve unapproved clips to the test project, which breaks "nothing unchecked is served" |
| 8 | Run length | At most 600 clips per run, resumable | One run per part with a longer timeout | A run cancelled at its timeout skips the upload step, so every clip of that run would be lost and its characters spent. A cap is simpler to prove than a timeout guess |
| 9 | Audio format | The same as the lines, `audio-24khz-48kbitrate-mono-mp3` | A lower bit rate to save space | One format keeps the publisher, the tests and playback the same. Size is measured and has a stop line (25) |

Providers are job 7's: Azure fi-FI neural voices through `providers/voice.py`, provisional until the risk tests. No new provider is added.

### Running cost

| Item | Cost |
|---|---|
| Azure voices | €0 on the free tier (0.5 million neural characters a month, Azure pricing page). The words need at most 20,037 characters for the whole road, counted from the two road files: 7,784 for the written forms and 7,060 for the spoken forms in `word-notes.tsv` (1,033 rows), plus 5,193 for the 767 dictionary forms in `glossary.tsv`. Repeats and spoken forms equal to the written ones are counted in that figure, so the real number is lower; my guess is 12,000 to 16,000. The exact figure comes from `count-characters` |
| This month so far | 264 voice calls are logged for November (part 1's lines and the six earlier dialogues read twice). Their characters are between 5,188 and 10,596 by the size bands in the log; the exact sum is what `month_characters` prints |
| Still to come this month | Parts 2 to 6's lines, 44,002 characters by job 20's count. Worst case for November: about 10,600 + 44,000 + 20,000 = 74,600 characters, 17 percent of the 450,000 guard |
| Billing of tags | Azure bills the text and any markup except the `speak` and `voice` tags, which are all this pipeline sends (Azure text to speech overview, "Billable characters"). This settles an item job 20 could not verify |
| Voicing time | At most about 2,800 clips at 20 a minute, so at most about 140 minutes for the road, in runs of up to 30 minutes. Part 1 is my guess at 350 to 550 clips, 18 to 28 minutes |
| GitHub minutes | €0 while the repository is public (job 20 cited GitHub's billing page; I did not read it again today) |
| Anthropic API | €0. No AI call is made |
| Your time | Listening to every new clip: about 2,800 at most for the road, my guess 20 to 30 minutes for part 1 |

## Out of scope

- Native recordings of words, slow playback, IPA, and any fix for a clip marked "Sounds wrong" (a respelling or a pronunciation hint would be a later job).
- Changing a live clip after it is published. The publish migration refuses it (14); a fix path is a later job.
- Word clips in the patterns panel, which keeps playing lines.
- Sending the English meanings to the word card (owner's call 5).
- Any change to line audio, to `part-<n>.json`, to the dialogue fingerprint or to a published migration.
- A second voice provider, Azure batch synthesis (not available on the free tier), or a paid tier.
- From the PRD's "Not in v3.0" list: no vocabulary bank, word list screen or 2,000 word target in the app (the listening page lives only on the private review site); no Day One Sprint; no practice hub or mode picker; no standalone grammar lessons; no sentence bank; no tutor surface; no rank titles, badges, points or confetti; no language toggle; no mnemonics; no YKI tags; no native app builds; no owner insights beyond the tester count; no streaks.

## Build plan

1. **Database.** `form_clips`, its rules and access, pgTAP, types from the CLI, `docs/data-model.md`. Covers 12 and 13. Can start now.
2. **Word list and voices.** `road_words.py` (list, count, keep rule, cap), `content/words/`, the `voice-words` workflow task, logging and cost sums. Covers 1 to 7. The manager runs `count-characters` for the road and reports the number to the owner before the first real run.
3. **Listening page and approval.** The page and marks file, the review site entry, `make_word_approval`, the fingerprint and the left out rules. Covers 8 to 11. Needs owner's calls 1, 3 and 4.
4. **Publisher and app.** The words publish migration, the public copy, the content audio test, the Worker read, `WordForm` fields, the card, the browser tests. Covers 14 to 21 and 24. Needs owner's call 2.
5. **Part 1.** Voice part 1, the owner listens and approves, publish, merge, evaluator on the preview. Covers 22, 23 and 25. Waits for the owner.

Dependencies named, not assumed: the Azure secret and variables on the public repository (used for part 1 on 2 November; the manager confirms before the first run); Voikko on the Linux runner; the review site deploy from main (job 13); the preview link check, which was red on earlier jobs for missing Cloudflare keys and is not this job's to fix. The builder cannot run Voikko on Windows, so the word list runs in GitHub.

## Risks and flags

- **Look closely: Finnish learning content.** A neural voice reading one word alone has no sentence around it, and short words may come out oddly (for example `ok`, `ai`, `ku`, `et`, letters such as `m-koko`). Nothing automatic can judge a sound. Your ears are the check, and the native reviewer later. A marked clip leaves its word on line audio.
- **Look closely: paid services.** None. Azure stays on the free tier behind the guard. Words add at most 20,037 characters.
- **Look closely: database access rules.** One new table with one read policy and approval rules, each tested per condition.
- **Part 1 is live.** The approval file for its dialogues is not touched. Its word cards keep playing lines until you approve its words.
- **Repository and site size.** My guess is 6 to 9 KB per clip (48 kbit/s, about one second with Azure's silence), so 17 to 25 MB for up to 2,800 clips, twice once published. Job 20 reported about 88 MB of line audio and migrations. GitHub recommends repositories stay under 1 GB. Cloudflare allows 20,000 static files per Worker version on the free plan; lines and words together are about 4,500. The stop line in 25 applies.
- **A finding outside this job.** `worker/learner-db.ts` selects no meaning column for forms, so the word card shows no English meaning or dictionary meaning on main, although the data exists. See owner's call 5.
- **Merge overlap.** This job touches `worker/learner-db.ts`, `src/components/WordCard.tsx`, `src/screens/LineCard.tsx` and the types. A quick lane fix for call 5 would touch the same reads; whichever merges second rebases.
- **Clips no form uses** stay in the repository until you agree to remove them, because nothing is deleted without asking.

## Owner's calls

Each is a plain question. None is decided here.

**1. Where do you listen?**
- A. On the private review site, on your phone, after the emailed code (recommended). Needs a small change to the review site build to list word pages.
- B. A file the manager sends you, opened on a computer. No site change, but you cannot do it on your phone; I could not confirm that an iPhone opens and downloads from a local page reliably.
- Recommendation: A.

**2. How does the card offer the whole line?**
- A. One "Play the whole line" button under the two tiles, in the register you tapped (recommended). One more button, and the word buttons stay the main ones.
- B. Two buttons, the spoken line and the written line. Both lines from the card, but four play buttons on one small sheet.
- C. No line button. Close the card and use the line's own buttons. The cleanest card, but hearing the word in its line takes two taps.
- Recommendation: A.

**3. Do you hear every clip, or a sample?**
- A. Every new clip of each part (recommended). Part 1 is my guess at 20 to 30 minutes; later parts are shorter because common words are already approved.
- B. Every spoken form that differs from the written one, plus 50 others picked at random. Less time; a wrongly read plain word could reach learners unheard.
- Recommendation: A.

**4. What happens to a clip you mark "Sounds wrong"?**
- A. It is left out, that word keeps playing the line, and it is listed for a later fix (recommended). The rest of the part goes live.
- B. The part's words wait until every marked clip is fixed. Nothing reaches learners until a fix job exists.
- Recommendation: A.

**5. The word card shows no English meaning today.** The meanings were written in job 20 and are in the database, but the Worker does not send them.
- A. A separate small fix in the quick lane now. You see meanings within a day, independent of word audio.
- B. Fold it into this job. One job, but meanings wait for this job's merge.
- C. Leave it for now.
- Recommendation: A.

**Owner inputs (not choices):** your written approval line for each part's words, in your own words, and your marks file; nothing is approved on your behalf. If you want a different voice than Selma, say so when you approve this spec.

## Could not verify

- The exact number of distinct forms and the exact characters: I could not run code. 20,037 is an upper bound counted from `word-notes.tsv` and `glossary.tsv`; the road has between 1,033 and 1,800 distinct forms.
- The split of clips and characters by part.
- The exact characters logged this month (bounds only, 5,188 to 10,596).
- The size of a single word clip, and how Azure's voices read very short words alone.
- Whether an iPhone can open a local listening page and download the marks file (call 1, option B).
- That this copy of the repository matches main: I read `C:/Users/fumna/dev/puhuscribe-v3-public` and did not run git.
- The hosted Supabase row cap (the local config says 1,000).

## Sources

- `AGENTS.md`; `factory/jobs/20-a1-road/spec.md`, `build.md` and `evidence/18-count-characters.txt`; `factory/jobs/19-redesign/spec.md` (statement 26, "Where the build differs" item 3, call 15); `factory/jobs/13-review-site/spec.md`; `docs/data-model.md`; `docs/content-pipeline.md`; `content/road/word-notes.tsv`, `glossary.tsv`, `speakers.json`, `road-report.md`; `content/approvals/part-1.json`; `content/logs/ai-calls.jsonl`; `scripts/generate/providers/voice.py`; `.github/workflows/a1-road.yml`; `supabase/migrations/20261020090000_content_model.sql`, `20261102000100_publish_meeting_people_language_cafe.sql`; `src/components/WordCard.tsx`, `PlayControl.tsx`, `finnish.ts`; `src/screens/LineCard.tsx`, `new-words.ts`; `src/lib/session-types.ts`; `worker/learner-db.ts`; `tests/content-audio.test.ts`
- Azure text to speech overview, "Billable characters" (speak and voice tags not billed), read 3 November 2026: https://learn.microsoft.com/azure/ai-services/speech-service/text-to-speech
- Azure Speech quotas, free tier 20 transactions per 60 seconds and not adjustable, batch synthesis not available on the free tier, read 3 November 2026: https://learn.microsoft.com/en-us/azure/ai-services/speech-service/speech-services-quotas-and-limits
- Azure Speech pricing, 0.5 million free neural characters a month, paid price shown blank, read 3 November 2026: https://azure.microsoft.com/en-us/pricing/details/cognitive-services/speech-services/
- Cloudflare Workers limits, 20,000 static asset files per version on the free plan, 25 MiB per file, read 3 November 2026: https://developers.cloudflare.com/workers/platform/limits/
- GitHub, about large files (repositories ideally under 1 GB), read 3 November 2026: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github

Result: ready for owner approval
