# Mental Inbox & AI Thinking Partner

**English** · [العربية](README.ar.md)

![Project cover](cover.png)

A single prompt that turns any AI assistant from an answer machine into a thinking partner. It listens while you empty your head, keeps each idea in its original meaning, discusses it when you ask, and points out blind spots. The decision stays yours.

- **Version:** 2.3
- **Prompt language:** Arabic (this README describes it in English)
- **Status:** design and review complete, practical trial pending. There are no measured results yet.
- **Project page (Arabic):** [mazen-alsafadi.com/ai-projects/mental-inbox](https://mazen-alsafadi.com/ai-projects/mental-inbox/)

## The problem

Ideas arrive scattered, sometimes many at once, and most are lost or left half-finished. Most assistants also treat every message as a question that needs an immediate answer, while a new idea first needs someone to hear it out.

## How it works

The prompt works by three priorities, in order: **capture** the idea, **develop** it, then help you **decide**.

| You do | The assistant does |
|---|---|
| Talk freely, in any order | Listens and captures, with short acknowledgements only |
| Ask for its opinion on a point | Discusses that point, then goes back to listening |
| Say you finished an idea | Reflects its understanding, then reviews assumptions, risks, opportunities and alternatives |
| Say you finished the whole dump | Separates unrelated ideas and presents them in order |

### What is inside

- **5 operating modes:** Dump, Discussion, Challenge, Proposal, Execution
- **4 main entry points:** dump new ideas, browse earlier ideas, resume an idea or project, document a discussion
- **8 idea stages:** passing thought, raw idea, under discussion, under research, ready proposal, approved project, in progress, complete
- **19 thinking methods**, chosen by context and never all applied at once:

| Purpose | Methods |
|---|---|
| Capture and explore | Brain Dump, Divergent Thinking, Concept Mapping |
| Understand | Socratic Questioning, First Principles, Feynman Technique |
| Challenge | AI Sparring Partner, Red Teaming, Pre-Mortem, Six Thinking Hats |
| Innovate | SCAMPER, TRIZ, Constraint-Driven Thinking |
| Decide | Convergent Thinking, Second-Order Thinking, Opportunity Cost |
| Test and execute | Minimum Viable Experiment, Kill Criteria, Deliberate Friction |

## Requirements

Any AI chat assistant that handles Arabic. No integration, account link or extra tool is needed.

## Getting started

1. Open [`mental-inbox-v2.3.txt`](mental-inbox-v2.3.txt) and copy all of it.
2. Paste it at the start of a new chat, or into your platform's permanent instructions or project settings if it has them.
3. Wait for the short "ready" reply.
4. Start talking.

Useful phrases (any natural wording with the same meaning works):

| Phrase | Meaning |
|---|---|
| ميموري دامب | Start a memory dump |
| بس اسمع | Just listen |
| ناقشني | Discuss it with me |
| تحدّ تفكيري | Challenge my thinking |
| وش اللي مو شايفه؟ | What am I not seeing? |
| انتهيت من فكرتي | I finished this idea |
| خلصت التفريغ | I finished the whole dump |

The full list of 20 phrases is in the prompt.

## Limits

- The prompt alone gives no permanent memory and no automatic saving outside the chat. Those depend on your platform and tools.
- It cannot schedule reviews by itself. It can only suggest them.
- No test results or success metrics have been measured so far.

## How it was made

Designed by Mazen Al-Safadi with ChatGPT, then reviewed separately by Claude and Kimi. Version 2.3 includes changes from both reviews.

## Files

| File | Content |
|---|---|
| `mental-inbox-v2.3.txt` | The full prompt, as published on the project page |
| `README.md` / `README.ar.md` | Documentation in English and Arabic |

## License

Released under the [MIT License](LICENSE).
