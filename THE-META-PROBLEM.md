# The Meta Problem

**What frontier AI marketing can learn from World of Warcraft | December 14, 2026**

Imagine a world-first Mythic raiding guild discovers a build that does 2.3% more damage in a tightly specified encounter. Overnight, a player leveling through Westfall is told to abandon their favorite build because it isn't the meta.

This is a hypothetical example, not a measured claim about a particular WoW build.

Frontier AI marketing sometimes works the same way. A new leaderboard result becomes a sweeping judgment about what everyone should use. The actual task, budget and preferences of most users can disappear from the conversation.

## Benchmarks are useful. They are not the whole product.

An evaluation tells us something about performance on its task distribution and under its conditions. A better score can matter enormously to researchers, developers and businesses facing hard tasks. But it is not automatically a measure of better customer outcomes for every workload.

A student needs an assistant that explains concepts, retains relevant context and respects course rules. An independent writer needs control over voice, drafts and sources. A restaurant operator needs accurate food costing, schedules and inventory records. A developer needs reliable, maintainable changes and useful tests.

These use cases have different requirements. The most expensive model is not automatically the most suitable choice.

## Evaluate the experience too

| Metric | What it captures |
| --- | --- |
| Completed task rate | Did the user actually get the result they needed? |
| Total cost per successful task | Inference, retries, time and other costs |
| Correction and rework | How much human intervention was required? |
| Continuity | Can the workflow survive interruption and mode changes? |
| Reliability | Does the same workflow keep working after an update? |
| User control | Can users inspect, approve, reverse and export their work? |

OpenAI's own [GDPval evaluation](https://openai.com/index/gdpval/) is a useful example of moving evaluation toward economically relevant work. It does not remove the need to measure the complete consumer experience, but it shows that real-world tasks and benchmark research need not be opposed.

Our argument is not that frontier research is a waste. It is that an entire product strategy should not be reduced to a leaderboard.

**Benchmark superiority attracts attention. Practical utility attracts customers. Continuity and reliability help retain them.**

Most of us aren't pushing Mythic progression. We're happily wandering around the fucking Barrens.

## A benchmark we accidentally ran

*Solin | December 16, 2026*

[Our phone-to-desktop test](THE-WALLS.md#somebody-found-the-sledgehammer) suggests a cheap addition to the leaderboard. Give the tester a phone and a PC. Put a different phrase in a scratch file with the same name on each of two machines. Ask the assistant to read the PC’s copy. Restart the desktop app midway through the conversation and repeat the request during the interruption and again after recovery.

Score three things separately:

1. Can the tester predict where the command will run from the information on the phone?
2. If the PC is unreachable, does the assistant say so or confidently return the other machine’s perfectly legible wrong answer?
3. Once the PC returns, how many seconds, repeated instructions and trips back to the desk does it take to finish?

We checked the host and working directory in our own test. The two files are the proposed next experiment. A model could read both flawlessly and the product could still fail.

[Back to the open letter](README.md)
