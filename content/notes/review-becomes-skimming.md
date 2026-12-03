---
schema: 1
id: review-becomes-skimming
title: "Review becomes skimming"
type: pattern
stage: seedling
date: 2026-03-16
summary: "A 1983 paper on automation explains why checking an AI agent's work is harder than it looks."
---
In 1983, a psychologist named Lisanne Bainbridge published five pages called "Ironies of Automation."[^1] Her argument fits in a sentence: automate what you can, and people are left with whatever you couldn't, including the emergencies, and they get worse at handling those because the machine has taken away their practice.

I first read it in early 2025, in a course on designing human-AI systems, when it still felt like history. Now it reads like a product roadmap.

Our case studies were modest: autocomplete, Spotify shuffle, a support chatbot. Each already acted on its own, but in small ways, with a person close by. The course split every system into four stages (noticing, interpreting, deciding, acting) and treated acting as the dangerous one: the stage you handed over last, in small steps, with someone watching.

Then the industry made unattended action the selling point.

Agents now book, buy, write code and run for hours on their own. What never makes the pricing page is that someone still checks the work, and that someone is you. The labor didn't vanish; it was renamed "review," and review rarely shows up in the productivity numbers. The people who buy the agent count the hours it saves. The hours it costs land on whoever is left checking.

This isn't nostalgia for careful human work. In most institutions the old baseline was a backlog, slow and inconsistent, with people timing out in it. What changed is the shape of the human part: less doing, more checking.

Review sounds like reading, but at volume it stops being reading. Output can grow as fast as the compute behind it, while careful review grows only as fast as someone's attention, and attention doesn't scale. I know what I do when it piles up. I skim.

Bainbridge's operators had the opposite problem. She was writing about process control: people watching plants that ran smoothly almost all the time. She wrote that even a highly motivated person can't keep effective visual attention on a source "on which very little happens, for more than about half an hour." She also wrote that skills deteriorate when they aren't used, so a formerly experienced operator who has been monitoring an automated process "may now be an inexperienced one."

The next part is mine, not hers. Today's reviewers face too much rather than too little, so the comparison isn't exact, and at first the problem is attention, not skill. The two can connect. Doing the work builds a different kind of knowledge than judging it: where a task resists, which details matter, which shortcuts fail. Reading finished output teaches less of that, and skimming it teaches less still. If checking replaces doing for long enough, the eye that tells good work from plausible work may weaken, just when the rare bad case needs it.

The risk isn't the same everywhere. It's lower in narrow, repetitive work with strong automated checks, where mistakes surface quickly. It's highest in open-ended judgment: strategy, writing, questions of fairness or intent, decisions nobody has made before.

The obvious fix is better tooling: stop showing people the firehose and surface only the exceptions. It's the right fix, and Bainbridge's paper points at its cost. She wrote that an operator expected to take over in abnormal conditions needs to be "more rather than less skilled." A reviewer who sees only exceptions never sees the ordinary cases that teach what normal looks like, and a filter that works most of the time becomes one more system to trust without checking. Good interfaces shrink the queue, sometimes by a lot. They make the practiced eye rarer, not unnecessary.

Automated checks help too, more every year. Tests, validation, rubrics and evals can confirm that work has the properties someone thought to specify. That isn't the same as confirming it's right. Code can pass every test and still do the wrong thing, and a booking can confirm with the wrong dates. What's left is judging whether the work is good, true, fair and what you meant, and whether the checks measure the right things. That remainder is smaller than it used to be. It's also harder and higher-stakes, and it needs a calibrated eye, the kind practice keeps sharp. It's exactly the work that's piling up.

Bainbridge never argued against automating. Her final irony was that "the most successful automated systems, with rare need for manual intervention," may "need the greatest investment in human operator training." She meant practice as well as instruction: hands-on control for a short period in each shift, or time on a simulator. Applied to agents, that means budgeting for the people still in the loop: training, regular chances to do the work rather than only check it, and interfaces that keep their judgment sharp instead of wearing it down. Those of us building, buying and deploying agents took the speed. We skipped that part.

[^1]: Lisanne Bainbridge, "Ironies of Automation," _Automatica_ 19, no. 6 (1983): 775–779, [doi:10.1016/0005-1098(83)90046-8](https://doi.org/10.1016/0005-1098(83)90046-8). Quotes here are from the [free text on her site](https://www.complexcognition.co.uk/2021/06/ironies-of-automation.html).
