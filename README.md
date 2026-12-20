# Bangla Sentiment Analyzer — বাংলা ফিডব্যাক বিশ্লেষণ (Demo)

**Live demo:** https://mrprobem.github.io/bangla-sentiment-analyzer/

Classify customer feedback written in Bangla, Banglish (Roman Bangla) or English
as **positive, negative or neutral** — and see *why*: every verdict shows the
words that drove it, plus a breakdown by aspect (delivery, price, quality,
service/support, app/payment).

> **Demo with sample data.** The 15 reviews on the demo page are fictional.
> No real customer data is used anywhere in this repository.

## The problem

Bangladeshi customers rarely write feedback in clean English. They write
"ডেলিভারি খুব দ্রুত ছিল, কিন্তু দামটা বেশি", or "service ta ekdom baje, keu help
kore na", or a mix of all three scripts in one sentence. English sentiment tools
miss most of this, so support and product teams end up reading every comment
by hand — or not reading them at all, and the angriest customers wait the longest.

## What the demo does

- **Single-feedback analysis** — paste any Bangla / Banglish / English text and
  get a label, a score, a sentiment meter, and the matched words highlighted
  in the original text with their weights.
- **Negation and intensifier handling** — "ভালো না" (not good) flips negative,
  "not very good" flips and scales, "খুব দ্রুত" / "khub baje" weigh more than
  the plain word.
- **Sentence-by-sentence breakdown** — multi-sentence feedback is split on
  the Bangla danda (।), `.` `!` `?` and newlines, and each sentence gets its
  own label, score and matched words, with a count summary (for example
  "2 sentences · 1 positive, 1 negative — mixed"). So a review that praises
  delivery but complains about price no longer hides behind one averaged
  verdict. It uses the same lexicon scorer as the overall verdict.
- **Aspect breakdown** — feedback is split into clauses, so
  "মান ভালো, কিন্তু ডেলিভারিতে দেরি" credits quality and blames delivery
  separately instead of averaging into mush.
- **Feedback dashboard** — the sample set (plus anything you add in your
  browser) rolls up into positive / negative / neutral counts, an aspect
  table, and a "look at these first" queue of the most negative feedback,
  the way a support team would triage.
- **CSV export** of the analysed list for further work in a spreadsheet.

## How it works

**This demo:** a single self-contained `index.html` (hand-written CSS/JS, no
frameworks, no backend). Scoring is **lexicon-based**: a hand-built dictionary
of Bangla, Banglish and English sentiment words with weights, plus rules for
negators (না / নাই / na / nai / not …) and intensifiers (খুব / অনেক / khub /
very …). The sentence breakdown splits the text on । . ! ? and newlines
(a decimal point between digits does not split) and runs that same scorer
on each sentence. Aspect detection matches clause text against keyword lists for
delivery, price, quality, service and app/payment. Everything runs client-side;
text you type never leaves your browser.

**Production concept:** the same product shape — triage queue, aspect trends,
explainable verdicts — backed by a model trained on labelled Bangla/Banglish
feedback, with human review for low-confidence cases and alerts when a negative
spike hits one aspect (for example payment failures after a release).

## Honest limits

- This is a rule-based lexicon demo, **not a trained ML model**. It will miss
  sarcasm, context, spelling variants and words outside its dictionary, and
  its "score" is a word-weight sum, not a probability.
- Sample reviews are fictional and labelled as sample data on the page.
- Aspect assignment is keyword matching per clause, so unusual phrasing can
  attach sentiment to the wrong aspect.

## Built by

**Yeasin Ahammed** — Product Manager (fintech & logistics), Dhaka.
[yeasinahammed.com](https://yeasinahammed.com) ·
[GitHub](https://github.com/MrProbeM)

Part of AI Projects Week (13–19 December 2026): one AI project shipped to
GitHub every day.
