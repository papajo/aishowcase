---
title: "Who holds the keys: what three AI stories this week mean for a solo builder"
date: "2026-11-28T12:00:00+00:00"
published: true
source: hand-written (Muse draft, reviewed by joshi)
tags: "AI Policy, Data Ownership, AI Agents, Solo Builders, Palantir, OpenAI, Japan AI Law"
---

### Three stories, one thread

Three AI stories landed on the same day, November 27, 2026, and they are all about the same thing: who holds the keys. OpenAI countersued Apple over engineers and suppliers. Japan drafted tougher AI rules with real penalties. Poland bought Palantir's military AI only on the condition that Poland keeps the keys, the servers and the data.

None of this is about model quality. It is about people, contracts and data control. If you build AI for clients, that is now part of your product, whether you sell it that way or not.

I am not a lawyer, and none of this is legal advice. The court claims below are allegations, not findings, and Japan's rules are a draft, not law. Here is where each story stands as of November 28, 2026, checked against the reporting linked at the end.

#### 1. OpenAI vs Apple: your hires and your suppliers can become a lawsuit

Apple sued OpenAI in July 2026, saying former Apple engineers took confidential hardware details to OpenAI's device unit, io Products. On November 27, OpenAI answered with counterclaims of its own in federal court in San Jose.

OpenAI's version turns the charge around. It says an employee who left OpenAI and returned to Apple sent more than 100 confidential files about an unreleased OpenAI device to personal accounts. It also says Apple pressured suppliers the two companies share: asking them to name the workers assigned to OpenAI projects, pushing one supplier to move OpenAI work to a night shift, and getting another to drop planned work. Apple says the counterclaims are a distraction, and that OpenAI has already been ordered to stop using Apple's confidential information. Trial is set for July 19, 2027.

The lesson for a builder is already clear, and cheap to apply. A new hire's old files are a liability the day they arrive, and a shared supplier is a relationship a bigger customer can squeeze. Two plain rules cover most of it: nothing from a previous employer comes onto your machines, ever, and work accounts stay separate from personal accounts. If a hire's old files and your new files live in the same personal cloud account, you have built the exact tangle both sides are now arguing about.

#### 2. Japan: the guidance is turning into orders and fines

Japan's AI Promotion Act took full effect in September 2025. It ran on guidance and voluntary cooperation: no fines, no mandates. On November 27, a government working group outlined a draft amendment that would change that for providers of advanced AI services.

The draft would require those providers to take measures against cyberattacks, refuse questions about cyberattack methods and harmful substances, prevent likely malfunctions, and report exploitable flaws and accidents. Enforcement would run in steps: a recommendation first, then a corrective order, then a penalty for violating the order. Nikkei reports a fine of up to 100 million yen, and on-site inspections for firms whose safety measures are judged inadequate. The bill would go to the Diet in its 2027 ordinary session. No bill text exists yet, and the details, including which providers count, are still being negotiated.

The part that matters to a small builder is the reach. The draft is reported to cover foreign providers whose services are used in Japan above a threshold of users, a threshold that is not yet set. That means "I am not in Japan" is not an answer; "how many users do I have in Japan" is the question. If you serve users there, the cheap version of compliance is three things you can build now: refusal rules in your system prompt for cyberattack and harmful-substance questions, a log of what your system refused and why, and a one-page incident note template for when something goes wrong. Those cost an afternoon. Retrofitting them under a corrective order costs far more.

#### 3. Poland and Palantir: the buyer kept the keys

Poland's defence ministry signed a five-year contract on November 27, worth about $300 million by the defence minister's estimate, for Palantir's Maven Smart System, an AI platform that pulls battlefield data together for commanders. The price is the minister's figure, not a company disclosure.

The terms are the story. Defence Minister Wladyslaw Kosiniak-Kamysz said: "All keys, servers, and information are, and will remain, the exclusive property of the Polish Armed Forces." Palantir gets no encryption keys and no remote access to Polish military data. All activity is logged, and an in-house military security unit handles protection. Two domestic systems, AIRON and NEFRYT, could take over by the time the contract ends in 2031. Poland's ombudsman had already asked for a detailed risk assessment in October, and some members of parliament want the deal suspended until a public audit is done.

Read that as a buying checklist, not a military story. A serious buyer now asks, in order: who holds the keys, where do the servers live, who can reach the data remotely, and what is logged. If you sell AI to a business, a clinic, a school or a local government office, expect those four questions. They are no longer enterprise-only. A one-page data sheet that answers them honestly is now a sales document: where the data lives, who holds the keys, who can access it remotely, and what you log.

### What to do about it

For a solo builder or a small project, four plain rules cover most of this.

#### Key Takeaways

1. **Keep old employers out of your machines**
   - A new hire, contractor or collaborator brings skills, not files. No old laptops, no old cloud accounts, no "just this one document". Wipe the boundary on day one and write down that you did.
   - Keep work and personal accounts separate for everyone on the project, including yourself. Mixed accounts are how a routine departure turns into a trade-secret claim.

2. **Know where your users are**
   - Japan's draft turns on a user threshold that is not yet set. Check where your users actually are before you assume a rule does not apply to you. A dozen users in Tokyo is a different position from zero.
   - The same check applies to any rule that follows users, not companies. Count first, assume later.

3. **Write your data sheet before a client asks for it**
   - One page: where the data lives, who holds the keys, who can reach it remotely, what is logged, and how a client gets their data back out. If you cannot fill in a line, that line is your next job.
   - This is the small-business version of Poland's deal terms. You do not need a military security unit. You need straight answers.

4. **Build refusal and logging in now, not after an incident**
   - Refusal rules for cyberattack methods and harmful substances, a log of refusals, and a short incident template. These are the exact things Japan's draft would require of large providers, and they are good practice at any size.
   - A log you already keep is evidence. A log you start after the problem is an apology.

### A quick decision table

| Your situation | Do first |
| --- | --- |
| Hiring or taking on a contractor | No old files on your machines; separate work accounts; note the boundary in writing |
| Users in Japan, or unsure | Count users by country; add refusal rules and an incident template now |
| Selling AI to a business or public body | Write the one-page data sheet: keys, servers, remote access, logs, export |
| A few private users, no client data | Separate accounts and a short data note are enough; skip the rest until you grow |
| Storing client data with a big vendor | Ask the vendor the four questions in writing; keep their answer with the contract |

### What to watch

- **July 19, 2027.** Trial date for Apple's case against OpenAI. Whatever the court decides about supplier pressure and employee files will set the tone for how far a big company can go to keep suppliers and engineers away from a rival.
- **Early 2027.** Japan's bill goes to the Diet. Watch the user threshold and the fine: both are still undecided, and the threshold is the number that decides whether small foreign builders are in scope.
- **2031 and before.** Poland's contract ends in 2031, with domestic systems meant to take over. Watch whether the audit calls succeed, and whether other European buyers copy the keys-and-servers terms. If they do, those terms become the standard ask in every government AI purchase.

### Conclusion

The model is no longer the whole product. The week of November 27 showed the rest of it in plain sight: who you hire and what they bring with them, which countries your users sit in, and who holds the keys to the data your system touches. A solo builder cannot match a big company's legal team, and does not need to. The cheap version is a clean boundary on hiring, a count of where your users are, a one-page data sheet, and refusal rules with a log. Build those four things now, while they are an afternoon's work, and the next rule change is a small edit instead of a rebuild.

---

**References:**

1. [OpenAI countersues Apple, alleging trade secret theft and supplier threats (9to5Mac)](https://9to5mac.com/2026/11/27/openai-countersues-apple-alleging-trade-secret-theft-and-supplier-threats/?extended-comments=1)
2. [OpenAI countersues Apple, saying it took OpenAI's device secrets and pressured shared suppliers (Think Facility)](https://www.thinkfacility.com/blog/openai-countersues-apple-trade-secrets-suppliers/)
3. [Japan's AI strategy panel proposes penalties for breaches of cyber-safety rules (AI Affairs, via Nippon.com)](https://www.aiaffairs.com/government/japan-ai-law-cyber-safety-penalties-draft/)
4. [Japan moves to give its AI rules real teeth (DailyAI)](https://dailyai.com/2026/11/japan-moves-to-give-its-ai-rules-real-teeth/)
5. [AI regulation in Japan: laws, status and penalties (background on the AI Promotion Act)](https://artificialintelligenceregulations.com/jurisdictions/japan.html)
6. [Poland signs $300 million Palantir deal for military decision-making AI (Daily AI Brief)](https://dailyaibrief.com/news/poland-signs-300-million-palantir-military-ai-deal-1Nw4h19n)
7. [Poland signs $300m Palantir military AI deal (The Outpost)](https://theoutpost.ai/news-story/poland-to-sign-palantir-ai-defence-deal-over-privacy-protests-34188/)
