# The glass stack

Everything about software is changing as automation takes over the software development lifecycle.  Included in this list of changes is the spectrum of what open means in the world of open source.  In the past, we've accepted that open source meant, quite literally, its own name.  The **source code** was open.  Today, source code being open isn't the only thing that we're interested in.  We have the ability to expand the ideas behind open source to a new level of provenance.  We can establish not only that the source code is open, but we can also establish a completely open and transparent process that creates it.

We can explore highly visible, public-facing software factories that govern and write all code that goes into an open source project.  We can, and should, explore extending that concept to all software.

|                  | Open source | Open intent                                       | Open process                                                                                        |
| ---------------- | ----------- | ------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **The software** | The code    | The ideas and requests that asked for each change | The plans, agent sessions, reviews, and [verification](../concepts/agent-verification.md) behind it |
| **The factory**  | The code    | The ideas and requests that shaped the factory    | The plans, agent sessions, reviews, and verification that built the factory                         |

The **glass stack** is a type of software that is built with open source, intent, and process by a software factory that also builds with open source, intent, and process.

## Software factories, now

As of November of 2026, large commercial software factories are emerging as configurable systems that are advertised to give *factory engineers* the tools they need to run their own factory.  They promise experimentation, workflow graphs driven by YAML files, human-on-the-loop gates, cadenced work, triggers, and a variety of other integrations or tools.  None of these solutions are extraordinarily novel.  If you ask your favorite frontier model about creating a dynamic software factory, it'll walk you through writing your own Devin or Warp Factory.  But what it doesn't tell you is how to keep your software factory from being a slop howitzer.  It also doesn't tell you if that factory itself is a product of such a slop howitzer.

I feel pretty strongly that non-engineers can create a software factory.  I know someone who made one.  They have a queue of dozens of work items being processed by multiple agents, all writing an application in Rust.  They have no software development background at all.

How do we know these software factories aren't just going to produce a security-nightmare, vibe-coded mess?

Right now, we don't.

Those people who are emitting 10,000 or more lines of code per day using a factory can't even be sure their own product isn't a mess.  They may not know how.  A glass stack can help people understand what good is and what bad is.

## Layers of transparency

**Open source** lets us see the source code.  We can evaluate it, interrogate it for vulnerabilities, and run a slop-o-meter LLM to assess it.  This is what we have today.  Vulnerabilities can be found with frontier agents, providing a more secure and stable universe of software.

**Open intent** gives us a piece of software where code is entirely written by AI, but the intent is completely open.  If we can assert that the code matches the intent, we can now reasonably believe that the software contains no malicious or ill-intended capabilities.

**Open process** gives us the complete picture, which allows us to detect LLM-based hallucinations that have occurred.  It lets us see that there are reasonable precautions taking place to prevent security, performance, scalability, or other high-impact issues.

Visibility into your company's processes is what the current commercial software factory vendors are trying to enable us to have.  This lets us ratchet our altitude up and build software at a scale we have never experienced before.  They are presenting these ideas as must-haves for the future, but their narrative is self-motivated.  They want the world to use their factory and they profit from that choice.  The motivation is not to produce a better future in software; it's at least slightly influenced by a desire for power, money, or recognition.  It is okay that people have these desires.  We all do.  We need to be okay talking about it and bringing it up.  We need to weigh alternative perspectives and bring consumers closer to producers to talk about what we really need.  **This essay itself is not exempt from a desire for recognition**.

## Let us peek behind the curtain

I don't trust a software factory to produce reliable output unless I can see that the creators and maintainers are of an equal to or higher level of engineering maturity than I am.  Prior to 2026, it was acceptable to merely open source software and that was enough provenance.  Today, the bar is raised by the ability for any individual, including myself, to do an assessment of the entire codebase across any number of axes in **minutes**.  Recently, a well-known commercial software factory solution was open-sourced.  I assessed it.  The AI showed me its architectural issues and [tech debt](../application-architecture/tech-debt.md).  It even presented to me a way to extract their own internal Linear API token by uploading an image as an artifact (reported and fixed).

A commercial software factory solution with a security hole that an Opus-class agent can find.

How can I recommend this solution to anyone?

I want a software factory that is built completely transparently and can withstand the entirety of OpenAI's inference capabilities for two weeks.  And I want all software to be built by that caliber of engineering, with that caliber of engineering.

## Inside the software factory

For those of us who are talking about software factories, we all know that there is no shortage of opinions on what a factory is, what it does, what it should do, and how it should work.  There is an abundance of chatter but there are very few factories that are out there, right now, running around the clock, that **allow us to take a tour**.  All we receive, as consumers, is a list of things someone else thinks we should implement without tangible reasons that we can completely understand and agree on.

The glass stack enables engineers to see what actually works and doesn't work.

- How does the factory handle work items that are related or depend on each other?
- How does the factory handle many agents working in the same area?
- How does the factory handle drift in the codebase or product functionality?
- How does the factory throttle review feedback vs. interval-based review sweeps?
- What context exists outside of the deterministic code of the factory that enables the factory to produce reliable output?
- How do social interactions occur between people operating the factory?
- How is work attributed to humans when it is fully autonomous?
- What isn't working well?
- **What other questions do we not even know to ask because we don't get to see how the factory is made**?

It isn't just the code.  That isn't enough.  We need to be able to see the agent kanban board, the artifacts, the mistakes, and the successes.  We need to see each piece of context and how it's integrated into each agent conversation.  We need to see what is in progress, what's in the queue, and watch work navigate to delivery.  **We need to see inside the factories that create the software**.

## How open source projects need to change

I see a lot of open source projects still accepting contributions from individual developers via pull requests.  While we move to completely automated setups, we should begin to think about what a contribution really means to an open source project.  My own projects can't take pull requests.  It takes more time for me to assess the pull request and discern if it fits the standards of my project than it would take for me to simply tell my software factory to implement that request.  What would be beneficial?

- Ideation: crowdsourced ideas that enable many perspectives to contribute to a single product
- Specs: the new substrate that replaces raw code, the specs that AI-generated code is derived from
- Harness / factory engineering: enabling many people to level up the harness and factory so that it continues to work more efficiently
- Inference budget: sponsorship from companies like Anthropic or OpenAI or anyone else

We need to adopt a new culture for glass stack development.  We need a public-facing software factory that everyone can look at that shows exactly what is going on for a given open source project.  This enables people to understand *why* individual pull requests don't fit.  It shows how the solution is developed, so they can contribute to the ideas, the specs, and the harness.  It shows where sponsorship would make a reasonable impact by assessing the token spend.

## A new era of trust

We now live in a world where software mistakes are exploited on a daily basis with a great amount of economic impact.  Many of us have anxiety about whether or not our personal bank will be taken out by a malicious AI-assisted cyberattack.  As consumers of these products, we need to be able to know that the software is solid, the process by which it is made is well fortified, and that the tools and factories that are used to make it are of equal stature.

As a culture of engineering, we need to begin to adopt the glass stack and embrace a new era of transparency and knowledge sharing.  We need to build a new type of trust.  We need to let go of our belief that our innovations can somehow be protected by being closed source or closed process.  We need to start accepting that anything we build can now be built by anyone, engineer or not.  We need to start accepting that a lot of our ideas aren't really our own and that thousands of people around the world are getting the exact same stream of tokens in their LLM output as we are.
