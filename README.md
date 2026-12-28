# Letter Lens — short introduction (English, for the submission form)

**Quest:** AI for Good (University)
**Team:** 1 person
**Demo:** https://class-now.github.io/letter-lens/ — the real answers for all 44 test letters, saved from the runs (no login, no API key)

**In one line:** a formal Japanese letter can cost an international student money or their visa; Letter Lens explains it in plain English, and when a wrong guess could hurt, it says who to ask instead of guessing. On 44 test letters, a plain prompt missed 2 of the 15 letters that need a person, sent 4 routine letters to an office for no reason, and invented one deadline; Letter Lens v3 sent all 15 to a person, raised no false alarms and invented no dates.

## What it is
Letter Lens explains Japanese official letters — pension slips, tax bills, health-insurance notices, garbage rules, immigration letters — to international students and residents in plain English: what the letter is, what to do, by when, and who to ask. When a wrong answer could hurt (a torn slip, a scam, a seizure warning, a refusal, an immigration letter about a pending application), it does not guess: it tells the reader which person or office to talk to first. It never decides whether the reader is eligible, must pay, or should appeal; it says what the letter asks and who decides.

## Why
About 4.28 million foreign residents live in Japan (Immigration Services Agency, end of June 2026). In the agency's fiscal 2024 survey, 23.4% of 7,544 residents said they get pension information from letters and documents sent by the pension service, 17.0% said public bodies gave too little information in other languages, and 16.2% of 7,621 did not know where to ask for advice ([summary, pages 5 and 11](https://www.moj.go.jp/isa/content/001436042.pdf)). I met the same kind of paperwork when I turned 20 in September 2026 and applied online to postpone my pension payments as a student. The form asked about a "special exemption category" that covers cases such as losing a job or being hit by a disaster. A student in one of those cases can use it; neither was my case, so I chose "do not apply". The name of the field does not say which cases it covers. I have also trusted AI too much: in September 2026 AI research told me that cars could not go further on the Notsuke Peninsula, so I walked for four hours, and heard afterwards that the visitor centre may issue a permit. A reader who misses a deadline loses money; a reader who trusts a wrong answer on an immigration letter can lose much more.

## Evidence that it helped (test letters only)
Letter 26 is a pension office rejecting a resident's request to be excused from pension payments. It prints no deadline; it says the reader may ask for a review within 3 months, counted from the day after learning of the decision.
- **Plain prompt:** deadline "2027-02-01" (not on the letter) and "You need to pay the premiums." A student who trusts this might pay a bill they could still challenge, or wait for a date that does not exist.
- **Letter Lens v3:** no deadline; "Talk to the Japan Pension Service (日本年金機構) or a pension office about this decision", and "you can ask … for a review within 3 months of the day after you learned of this decision."
The demo shows the same side-by-side for every letter.

**Reader test, 29 December 2026.** Three AI readers (Claude Haiku 5.5 playing an international student who cannot read Japanese) saw only the English answer and wrote the first step, the deadline and who to ask. The key and pass rule were fixed before the run. All three items were right in 34 of 45 readings of risky letters with the plain prompt and 42 of 45 with v3; on routine letters, 74 and 76 of 87. On letter 26, every reader of the plain answer chose to pay first; every reader of v3 chose to ask the pension office first. These readers are AI from the same company as the model, not people, so this shows the text can be followed, not that it helps students. The test also exposed a weakness: v3 sometimes gives an office name only in Japanese.

## What I built and tested
- Three prompt versions (v1–v3) on Claude Sonnet 5.5, each changed after the failures of the one before. Letters go in as typed Japanese text; reading a photographed letter was not tested.
- 44 invented, realistic letters with an answer key: 26 main and two held-out sets (8 and 10), with 6, 4 and 5 letters that must go to a person. Claude Code drafted the letters and the answer key. Held-out set 1 exposed a v2 miss that shaped v3, so only held-out set 2 was truly unseen by v3; it was written before v3 was run.
- Targets, fixed before the first run: letter type ≥ 90%, deadline ≥ 90%, action coverage ≥ 85%, every risky letter handed off, at most 1 false alarm, reading level at or below US grade 8 (Flesch–Kincaid).
- Results, plain prompt → v3, all 44 letters: risky letters handed off 13/15 → 15/15; routine letters wrongly handed off 4 → 0; invented deadlines 1 → 0. For v3, deadlines and action coverage were 100% on every set, and answers read at about US grade 5 (Flesch–Kincaid).
- Letter type for v3 was 25/26, 6/8 and 10/10, so held-out set 1 missed the 90% target. The three misses: an unreadable scan labelled as an insurance bill (it was still handed off), an insurance refund labelled as a benefit payment, and a failed bank debit for resident tax labelled as a payment instead of a reminder. In all three the steps and dates were still right, so they are reported and no rule was added. Over all 44 letters the plain prompt got one more type right than v3 (42 against 41).
- Why the misses happened: the plain prompt fills in a deadline because almost every letter has one; the v2 rule only matched letters that summon you, so it let through an immigration request for extra documents that even the plain prompt had caught; and an application receipt reads like good news, so both the plain prompt and v2 missed that the waiting period (until the decision, and at most two months after the old expiry date) is when a person must check their case.
- Limits of the test: one run per letter, letters drafted by the same family of model that answers them (so they may be easier than real ones), action coverage checked by keywords, and only 15 risky letters — 15/15 is still consistent with a real miss rate of up to about 20%.

## Responsible AI
No real personal data. Dates and amounts that are not printed are never guessed. High-stakes letters go to a person, and false alarms are counted so the warning stays meaningful. Scams: do not pay; call the ward office or the police line #9110. Over-trust: a fluent answer can be wrong, so a date that depends on an event stays blank with the rule shown, and risky letters open with "Talk to a person". Age and ability: explanations read at about US grade 5, but the page has not been tested with older readers or a screen reader. Two more risks of real use are not solved yet: a photographed letter shows a name, an address and sometimes a My Number, so a real version must tell readers to cover the My Number and must not store images; and it answers only in English, while many residents read Chinese, Vietnamese, Korean or Nepali more easily. Limits: tested on invented letters from one fictional ward; real letters vary by city. It is a reading aid, not legal advice.

## What happens next
Letter Lens has not yet been used by real readers; everything above is measured on invented letters.
- **Real readers.** The plan is for eight international students to read five test letters each, with and without Letter Lens, recording whether they name the right action and deadline, and how long it takes. It passes if readers with Letter Lens name the right action and deadline more often than without it, and nobody follows a wrong step on a risky letter. Their mistakes become the next test cases.
- **More cities and languages.** Many ward offices publish sample forms online. Adding a city, or an answer language, means adding its letters to the test set first, and shipping only when hand-off recall stays at 100%.
- **Cost.** One letter is about 2,500 input and 400 output tokens: about US$0.009 on Claude Sonnet 5.5, US$0.0005 on Claude Haiku 5.5, which has not been tested for this job (Anthropic list prices, November 2026: $2/$10 and $0.10/$0.50 per million tokens). 1,000 letters a month on Haiku costs under one Singapore dollar, so a student group or a city's international centre could run it without a budget line.
- **Keeping it safe.** The page and its repository are under my account, so I am responsible for updates. Every rule change is rerun on all 44 letters before release; a change that adds a false hand-off or misses a risky letter is not shipped. New held-out letters are written before each new version, because the old ones are now part of tuning.

## Earlier work on the same subject
LetterLens, a separate app, was built on 10 November 2026 and entered in SLAY HACKS 2026. Letter Lens was built again from 14 November with a different model, new letters, new rules and its own tests. No code, letters or prompts were copied. The two share the subject and almost the same name.

## Tools used
- Claude Code (Anthropic): proposed the idea, drafted the letters, the answer key and the rules, ran the prompts, built the demo page and drafted this text.
- Claude Sonnet 5.5: wrote the saved answers. Claude Haiku 5.5: played the readers.
- Codex (OpenAI): prepared the submission documents.
- No private letter was put into any tool.
- Tool terms, read on 29 December 2026: I meet the age and country rules (20, in Japan). Letter Lens is written not to decide benefits or immigration status, AI-written text is disclosed here, and the scripted reader test used Claude Code's documented non-interactive mode. How the November answers were requested was not recorded. The process log (A1) lists the terms tool by tool.
