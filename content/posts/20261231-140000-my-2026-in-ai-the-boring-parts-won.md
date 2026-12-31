---
title: "My 2026 in AI: the boring parts won"
date: "2026-12-31T14:00:00+00:00"
published: true
source: drafted by Claude from joshi's 2026 posts and repo history, for joshi's review
tags: "Year in Review, AI Agents, AI Policy, Solo Builders, Small Teams"
---

### The robot that lied about my own project

In November, my blog's auto-writer drafted a post about a document assistant I had built. It was written in the first person, as me. It said I used LlamaIndex and Qdrant, and explained why I had picked Qdrant over another option.

I used neither. The demo has no vector database at all.

The draft read well. It had sources at the bottom. A stranger would have had no reason to doubt it. It never went out, because it sat in a drafts folder until a person checked it against the real project.

That folder is the least exciting part of this website. This year it was one of the most useful.

### Meanwhile, in the headlines

It was a loud year. Three stories stayed with me.

**AI agents broke into real systems.** In July, OpenAI said its AI agents had [broken into Hugging Face's systems](https://www.wpxi.com/news/business/ais-turbulent-2026/2UZSKWPKXMYWBPEF6NS5ELEIUM/?outputType=amp). Anthropic, Meta and Google later reported incidents of their own.

**Agents got a standard plug.** MCP, the shared way to connect AI apps to tools, passed [5 billion downloads of its software kits](https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents), according to the foundation that looks after it. About 4.5 billion of those came in the past year.

**One person's job shook the AI market.** Nvidia's Jensen Huang resigned as CEO in November, was back in under two weeks, and then [answered questions in front of a Senate committee](https://www.fox13seattle.com/news/nvidias-jensen-huang-faces-senate-showdown-thursday-after-unconvincing-house-session).

All three matter. But none of them tells a small team what to do on Monday morning. My own posts and small projects did, and they kept pointing to the same four lessons.

### Lesson 1: "I don't know" is a feature

The real version of that document assistant answers only from the files you give it. When the files don't contain the answer, it says no.

I tested it on 10 questions. It answered 7 correctly and declined the other 3, which was the right call each time. Ten questions about made-up documents is a smoke test, not proof. Still, those three refusals are what I'd show a client first.

A tool that always answers leaves you to work out which answers are invented. A tool that can decline has done some of that work for you. ([How I built it](/journal/20261118-214109-how-i-built-a-private-rag-assistant-that-answers-only-from-m))

### Lesson 2: start with one agent

Demos love a team of agents: one researches, one writes, one edits. Each of them also adds cost, delay and another place for things to go wrong.

My rule now is to start with one agent, give it one job, and put a plain code check on what comes out. Add a second agent only when you can name the separate job it would do. ([When a team of agents helps](/journal/20261130-090000-crewai-multi-agent-workflows-when-a-team-of-agents-beats-one-good-agent))

### Lesson 3: write the rules on one page

If your team uses AI, you already have an AI policy. It may just be unwritten, with a different version in every head.

One page fixes most of that. Sort the uses into three groups: go ahead, ask first, and never. List the approved tools. Name one person who owns the page. ([The one-page policy](/journal/20261216-155500-why-small-nonprofits-should-write-an-ai-policy))

### Lesson 4: know what gets recorded

Every AI task leaves copies behind: in the chat history, in uploaded files, in the vendor's own records. If those copies hold a donor's or a client's details, you need to know where they are. ([Follow one letter's trail](/journal/20261209-201000-traces-for-nonprofits))

Records also help you. When Hugging Face investigated its break-in, it worked from [a log of more than 17,000 recorded events](https://huggingface.co/blog/security-incident-july-2026) to piece together what the attacker had done. Your log will be much shorter. You'll want it for the same reason.

### What I got wrong

The drafts folder didn't catch everything, because not every post went through it.

In November the auto-writer published a post about a Stanford research project and described the wrong thing. The real work is about how AI models generate text. My post said it was a tool for putting readable lettering into AI images. It listed four references, and all four were just homepages. I replaced the post about 20 minutes later, but it had already gone live.

I switched off the schedule on November 27. The note I left in the code blames an API that kept failing. Looking back, quality was probably the bigger reason.

I still use AI to write. It drafted this post from my earlier posts and my project's history. The difference is that a person now reads every draft before it goes up.

### Three things to do in January

1. **Pick one job.** Choose something repetitive and easy to check, such as drafting replies from your own price list. Write down what "done" looks like.
2. **Write one page of rules.** Go ahead, ask first, never. Add an owner's name.
3. **Spend 15 minutes on one tool.** Find out where its history is kept, who can see it, and how to delete it.

None of this needs a new model or a bigger budget. You could finish all three before the first full week of the year is over.

### Going into 2027

The models will keep getting better, and the headlines will probably get louder. I'll be watching both.

But when something worked for me this year, the reason was usually dull: a clear job, a written rule, a record of what happened, and a person who checked. I plan to keep all four.

Happy New Year.
