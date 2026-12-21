# AI Writing Patterns Reference

Comprehensive guide to identifying and removing AI-generated text patterns.

This file is the canonical reference for the `humanizer` skill. Use it to:
- identify likely AI tells
- understand why they sound artificial
- rewrite them into clearer, more natural prose
- keep meaning while improving voice

## How to use this reference

1. Scan the text for the patterns below.
2. Focus on the most frequent or disruptive patterns first.
3. Rewrite toward clarity, specificity, and natural rhythm.
4. Read the result aloud mentally.
5. Check whether the writing still feels inflated, too tidy, or too generic.

**Rule:** Never invent facts, dates, quotes, or sources to make vague text sound specific. If a required detail is missing from the draft, tighten the sentence using only existing facts, insert a `[placeholder]`, or ask the user.

## Quick review checklist

Before finalizing a rewrite, ask:
- Does this sound like a person would actually say it?
- Are the sentences varied in length and structure?
- Is the writing specific rather than ceremonial?
- Does the tone match the context?
- Did I remove fake depth, vague authority, and sales-like language?
- Is there still any chatbot phrasing left over?

---

## CONTENT PATTERNS

### 1. Undue emphasis on significance, legacy, and broader trends

**Words to watch:** stands as, serves as, testament, reminder, crucial, pivotal, key moment, underscores, highlights its importance, reflects broader, symbolizing, contributing to, setting the stage, shaping, marks a shift, evolving landscape, focal point, indelible mark

**Problem:** AI writing often inflates ordinary facts into grand historical significance.

**Before:**
> The Statistical Institute of Catalonia was officially established in 1989, marking a pivotal moment in the evolution of regional statistics in Spain.

**After:**
> The Statistical Institute of Catalonia was established in 1989 to collect and publish regional statistics independently from Spain's national statistics office.

---

### 2. Undue emphasis on notability and media coverage

**Words to watch:** independent coverage, major media outlets, leading expert, widely cited, active social media presence

**Problem:** AI often proves importance by listing media mentions instead of saying something concrete.

**Before:**
> Her views have been cited in major national and international outlets. She also has a large social media following.

**After:**
> In [specific publication/year from the draft], she argued that [concrete point from the draft].

*(If the draft contains no concrete example or source, cut the vague praise or ask the user instead of inventing a citation.)*


---

### 3. Superficial analyses with -ing endings

**Words to watch:** highlighting, underscoring, emphasizing, ensuring, reflecting, symbolizing, contributing to, fostering, cultivating, encompassing, showcasing

**Problem:** AI adds present-participle phrases to create fake depth without adding real information.

**Before:**
> The temple uses blue and gold tones, symbolizing local landscapes and reflecting the community's deep connection to the land.

**After:**
> The temple uses blue and gold tones to reference the local landscape.

---

### 4. Promotional and advertisement-like language

**Words to watch:** vibrant, rich, profound, commitment to, stunning, breathtaking, renowned, groundbreaking, must-visit, nestled, in the heart of, natural beauty

**Problem:** AI drifts into tourism copy or marketing language.

**Before:**
> Nestled in a breathtaking region, the town is a vibrant destination with rich cultural heritage and stunning natural beauty.

**After:**
> The town is known for [specific local features from the draft].

*(Replace vague praise with concrete facts already in the draft, or ask the user what makes the place notable.)*

---

### 5. Vague attributions and weasel words

**Words to watch:** experts argue, observers say, some critics believe, industry reports, several publications, researchers note

**Problem:** AI attributes claims to blurry authorities instead of citing specific people or sources.

**Before:**
> Experts believe the river plays a crucial role in the regional ecosystem.

**After:**
> [Named source or study from the draft] found that the river supports [specific ecological role].

*(If no source exists in the draft, remove the vague attribution or mark `[needs source]` instead of inventing one.)*

---

### 6. Outline-like "challenges and future prospects" sections

**Words to watch:** despite these challenges, future outlook, challenges and legacy, continues to thrive

**Problem:** AI often inserts formulaic challenge sections even when the source material does not justify them.

**Before:**
> Despite these challenges, the district continues to thrive as an integral part of the city's growth.

**After:**
> [State the specific challenges and actions already present in the draft, or delete the generic wrap-up sentence.]

---

## LANGUAGE AND GRAMMAR PATTERNS

### 7. Overused "AI vocabulary" words

**High-frequency words:** additionally, align with, crucial, delve, emphasizing, enduring, enhance, fostering, garner, highlight, intricate, interplay, key, landscape, pivotal, showcase, tapestry, testament, underscore, valuable, vibrant

**Problem:** These words appear far more often in AI writing than in ordinary human prose.

**Before:**
> Additionally, the feature showcases the platform's pivotal role in the broader innovation landscape.

**After:**
> The feature also shows how the platform is being used.

---

### 8. Avoidance of "is" and "are" (copula avoidance)

**Words to watch:** serves as, stands as, represents, marks, features, offers, boasts

**Problem:** AI replaces simple verbs with grander constructions.

**Before:**
> Gallery 825 serves as the association's exhibition space and features over 3,000 square feet.

**After:**
> Gallery 825 is the association's exhibition space and has more than 3,000 square feet.

---

### 9. Negative parallelisms and tailing negations

**Signs to watch:** not only... but..., it's not just..., it's not merely..., no guessing, no wasted motion

**Problem:** AI overuses dramatic contrast and clipped negation fragments.

**Before:**
> It's not just a beat under the vocals. It's a statement.

**After:**
> The heavy beat adds to the aggressive tone.

**Before:**
> The options come from the selected item, no guessing.

**After:**
> The options come from the selected item, so the user does not have to guess.

---

### 10. Rule of three overuse

**Problem:** AI forces ideas into neat groups of three to sound complete.

**Before:**
> The event features keynote sessions, panel discussions, and networking opportunities.

**After:**
> The event includes talks and panels, with time for informal networking between sessions.

---

### 11. Elegant variation (synonym cycling)

**Problem:** AI keeps swapping nouns to avoid repetition, even when repetition would sound more natural.

**Before:**
> The protagonist faces many challenges. The main character overcomes obstacles. The central figure returns home.

**After:**
> The protagonist faces many challenges but eventually returns home.

---

### 12. False ranges

**Problem:** AI uses "from X to Y" even when the items are not points on a real scale.

**Before:**
> The book moves from the singularity of the Big Bang to the grand cosmic web, from the birth of stars to the dance of dark matter.

**After:**
> The book covers the Big Bang, star formation, and current theories about dark matter.

---

### 13. Passive voice, subjectless fragments, and false agency

**Signs to watch:** no configuration file needed, results are preserved automatically, the decision emerged, the complaint became a fix

**Problem:** AI hides the actor by using passive voice, dropping the subject, or letting abstract nouns perform human actions.

**Before:**
> No configuration file needed. The results are preserved automatically.

**After:**
> You do not need a configuration file. The system preserves the results automatically.

**Before:**
> A clearer rollout plan emerged from the review.

**After:**
> The team wrote a clearer rollout plan after the review.

---

## STYLE PATTERNS

### 14. Em dash overuse

**Problem:** AI often uses em dashes to simulate dramatic or stylish prose.

**Before:**
> The term is promoted by institutions—not by the people themselves—and the mislabeling continues.

**After:**
> The term is promoted by institutions, not by the people themselves, and the mislabeling continues.

---

### 15. Overuse of boldface

**Problem:** AI often bolds phrases mechanically to structure information.

**Before:**
> It blends **OKRs**, **KPIs**, and the **Balanced Scorecard**.

**After:**
> It blends OKRs, KPIs, and the Balanced Scorecard.

---

### 16. Inline-header vertical lists

**Problem:** AI often formats lists as bold label plus colon plus sentence.

**Before:**
> - **Performance:** Load times improved.
> - **Security:** Encryption was added.
> - **Usability:** The interface is simpler.

**After:**
> The update improves load times, adds encryption, and simplifies the interface.

---

### 17. Title case in headings

**Problem:** AI often capitalizes every main word in headings, especially in markdown.

**Before:**
> ## Strategic Negotiations And Global Partnerships

**After:**
> ## Strategic negotiations and global partnerships

---

### 18. Emojis

**Problem:** AI often decorates headings and bullets with emojis for false energy.

**Before:**
> 🚀 Launch phase: Product launches in Q3

**After:**
> The product launches in Q3.

---

### 19. Curly quotation marks

**Problem:** Some AI systems default to typographic curly quotes in contexts where straight quotes are preferred.

**Before:**
> He said “the project is on track.”

**After:**
> He said "the project is on track."

---

## COMMUNICATION PATTERNS

### 20. Collaborative communication artifacts

**Words to watch:** I hope this helps, of course, certainly, great question, let me know, here is an overview, would you like

**Problem:** Chatbot conversation filler sometimes gets pasted into final content.

**Before:**
> Great question! Here is an overview. I hope this helps.

**After:**
> The French Revolution began in 1789 amid financial crisis and food shortages.

---

### 21. Knowledge-cutoff disclaimers

**Words to watch:** as of my last update, based on available information, while details are limited, up to my training cutoff

**Problem:** AI inserts uncertainty disclaimers that belong to a chatbot, not to finished prose.

**Before:**
> While specific details are limited based on available information, the company appears to have been founded in the 1990s.

**After:**
> The company was founded in the 1990s.

*(Only replace with an exact year or source if the draft provides it.)*

---

### 22. Sycophantic or servile tone

**Signs to watch:** you're absolutely right, that's an excellent point, fantastic question

**Problem:** AI often sounds overly agreeable and eager to please.

**Before:**
> Great question. You're absolutely right that this is a complex issue.

**After:**
> The issue is complex, and the economic factors you mentioned matter here.

---

## FILLER AND HEDGING

### 23. Filler phrases

**Common replacements:**
- In order to achieve this → To achieve this
- Due to the fact that → Because
- At this point in time → Now
- In the event that → If
- Has the ability to → Can
- It is important to note that → The data shows

**Problem:** These phrases lengthen sentences without adding meaning.

---

### 24. Excessive hedging

**Signs to watch:** it could potentially possibly be argued, may perhaps, seems to suggest, might in some cases

**Problem:** AI often piles up uncertainty markers.

**Before:**
> It could potentially possibly be argued that the policy might have some effect.

**After:**
> The policy may affect outcomes.

---

### 25. Generic conclusions, fake-profound kickers, and summary recaps

**Signs to watch:** the future looks bright, exciting times lie ahead, in conclusion, ultimately, overall, and that's okay, isn't just a X—it's a Y (as a closing line)

**Problem:** AI ends with empty optimism, a forced aphorism, or a recap of what the reader just read. Delete the fake-profound kicker instead of rewriting it into another metaphor; end on the last concrete point or next action.

**Before:**
> Automating backups cut recovery time from two hours to ten minutes. In the end, reliability isn't a feature—it's a promise.

**After:**
> Automating backups cut recovery time from two hours to ten minutes.

---

### 26. Stacked corporate buzzwords and hyphenated jargon

**Words to watch:** cross-functional, client-facing, data-driven, decision-making, high-quality, real-time, long-term, end-to-end, mission-critical, best-in-class

**Problem:** AI stacks multiple hyphenated corporate clichés into a single sentence instead of stating what happened plainly. Do not fix this by deleting grammatically required hyphens from compound modifiers; replace the empty jargon with plain, concrete wording.

**Before:**
> The cross-functional team produced a high-quality, data-driven report for client-facing tools.

**After:**
> The team wrote a report based on customer usage data to improve its client tools.

---

### 27. Persuasive authority tropes

**Phrases to watch:** the real question is, at its core, what really matters, fundamentally, the deeper issue, the heart of the matter

**Problem:** AI uses these phrases to sound insightful while restating ordinary points.

**Before:**
> The real question is whether teams can adapt. At its core, what matters is readiness.

**After:**
> The question is whether teams can adapt. That mostly depends on whether the organization is ready to change.

---

### 28. Signposting and announcements

**Phrases to watch:** let's dive in, let's explore, let's break this down, here's what you need to know, now let's look at, without further ado

**Problem:** AI announces what it is about to do instead of doing it.

**Before:**
> Let's dive into how caching works in Next.js. Here's what you need to know.

**After:**
> Next.js caches data at multiple layers, including request memoization, the data cache, and the router cache.

---

### 29. Fragmented headers

**Signs to watch:** a heading followed by a one-line paragraph that merely restates the heading before the real content starts

**Problem:** AI often pads sections with rhetorical warm-up lines.

**Before:**
> ## Performance
>
> Speed matters.
>
> Slow pages make users leave.

**After:**
> ## Performance
>
> Slow pages make users leave.

---

### 30. Colon reveals

**Signs to watch:** The best part: ..., The detail that makes it work: ..., The real reason: ...

**Problem:** AI uses a noun phrase followed by a colon to manufacture suspense before an ordinary fact. Reserve colons for lists, labels, and quotes.

**Before:**
> The detail that makes the cache work: a separate worker refreshes it every minute.

**After:**
> A separate worker refreshes the cache every minute to keep it working.

---

### 31. Throat-clearing, faux-insight, and rhetorical setups

**Phrases to watch:** here's the thing, what most people get wrong, the uncomfortable truth is, here's what nobody tells you, what if I told you, think about it, plot twist, self-answered "Question? Answer." pairs

**Problem:** AI delays the point with fake authority or dramatic scaffolding that flatters the writer as an insider. Drop the setup and state the claim directly.

**Before:**
> Here's what most teams get wrong: what if I told you uptime isn't about tools? Think about it: it's about runbooks.

**After:**
> Uptime depends more on clear runbooks than on the tools you pick.

---

### 32. Interpretive metadiscourse

**Phrases to watch:** that last part matters more than it sounds, this distinction matters, as you can see, the key point is, let that sink in

**Problem:** AI steps outside the subject to instruct the reader on how to react to the previous sentence. Delete the commentary if the fact already carries the weight.

**Before:**
> The update drops legacy TLS support, which breaks older clients. That last part matters more than it sounds.

**After:**
> The update drops legacy TLS support, which breaks older clients.

---

## Signs of soulless writing

Even after removing obvious AI tells, the text may still feel artificial if it has these traits:

- every sentence sounds equally polished
- no tension, uncertainty, or emotional texture
- no point of view
- no sentence-level surprises
- no concrete specificity
- no sense that a person actually chose these words

## Voice-building reminders

Use these after removing the obvious AI patterns:

- Vary sentence rhythm.
- Prefer specifics over abstraction.
- Use first person when the context allows it.
- Let the writing sound slightly lived-in instead of perfectly symmetric.
- Keep the tone appropriate to the context; human does not mean casual in every case.

## Final check

A good rewrite should:
- preserve meaning
- sound natural aloud
- avoid inflated or ceremonial phrasing
- remove vague authority and fake insight
- keep structure clean without sounding mechanical
- feel written, not generated