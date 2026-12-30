---
title: "Fix the Harness, Not the Code"
slug: "fix-the-harness-not-the-code"
date: 2026-12-02T10:00:00+01:00
tags: [Essay]
description: "The industry automated the writing of code but kept the checking manual. I argue the checking belongs in the harness."
draft: false
lead: >-
  The software industry has mostly accepted that coding agents write the code, and the argument has moved to whether people must still read and understand all of it. I'd argue they shouldn't have to, because automating the writing while checking by hand leaves agent-speed writing stuck behind human-speed reading. Code is a closed system, and the checking can be automated in a harness, which holds the instructions that say what the software should do and the gates that verify it. For now, building that harness is the job.
---

According to my anecdotal data, the software industry has split over the use of coding agents, and one branch is, in my not so humble opinion, simply unsustainable.

In 2025 the argument was whether a coding agent should write the code at all. Vibe coding was considered bad coding. I had that argument at work with a senior developer I will call Ronaldo, and I had it with one of my oldest friends, whom I will call Amelia. Both have since switched sides. In fairness to them, the agents changed too. [Many of us agree](https://martinfowler.com/bliki/NovemberInflection.html) that in the fall of 2025 models crossed a threshold, and I was still writing code by hand myself that same October. As of now the write side of the equation is pretty much a done deal, and the disagreement is about what happens to the code once the agent has written it.

I watched the first argument, the one about AI writing code, end in real time on the job. In December 2025 Ronaldo grilled me on my first complex merge request written entirely by a coding agent, a complete observability refactor of several hundred lines. Two months later our lead pushed a new component that was 100% AI-written, and Ronaldo said at standup that he was rewriting it because it was AI slop. Our lead told him to prove it, since the component did its job. Ronaldo dropped it and switched sides shortly after. About a month later he pushed tens of thousands of agent-written lines and said himself that no human could review them within a reasonable timeline. Ronaldo does *not* write code "by hand" anymore.

Amelia and I met in middle school. She was already writing code at the time, and she has written code for a living for more than 25 years now. In 2023 she built her own coding agent, and its demo blew my mind, so she is no AI skeptic. Early this year she still told me an agent could not write her current company's code, which was millions of lines full of tribal knowledge that no model could grasp, that it was too complex. About 5 months later her team had switched, on a harness she built.

Her team still reads everything the agent writes. Amelia says programmers in a company like hers (they sell software) must understand their code, and that her boss would accept nothing less. **What I am arguing against is people reading, controlling and understanding the agent's code by hand.** When AI writes more code than ever, the checking should be automated too.

## Automated writing, manual checking

I don't think this change can be taken by halves. A team that lets agents write and keeps people as the gate gets agent-speed writing stuck behind human-speed checking. **When the writing is automated, what good reasons are there not to automate the checking of it?**

{{< figure src="images/fix-the-harness-not-the-code/automate-all-the-things.png" thumb="true" width="400x" alt="The automate all the things meme." caption=`In the early days of the DevOps movement "automate all the things" was our meme. Checking is one of the things.` >}}

In operations we don't trust the code handed over the wall (yeah sorry my fellow DevOps peeps, the wall is still there, we failed) just because someone says it's good for prod. We want checks and balances, and we add our own layer of gates, such as canary deployments. Those gates are automated, and if they are not, the ticket for it usually sits at the top of the backlog since it often comes after an incident...

**Computers and the code that drives them form a closed system.** It is logic, running on transistors that follow fixed rules, and nothing a program does can step outside them. Garry Kasparov, the first reigning chess world champion to lose a match to a machine, was [already saying](https://www.kasparov.com/kasparov-on-what-happens-when-machines-reach-the-level-that-is-impossible-for-humans-to-compete-business-insider-dec-29th2017) almost a decade ago that "in any closed system, machines will always dominate", and I think he is absolutely right. When Amelia calls her codebase millions of lines of tribal knowledge, she is describing what a person cannot hold in their head. To an agent that can read all of it, it is plain knowledge, just like the rules of chess.

In May I [wrote](https://jaimegago.dev/writing/llm-code-review-wrong-loop/) that writing is cheap and reading at scale is the bottleneck. The numbers have since arrived. A [Harvard working paper](https://fion.ac/jellyfish.pdf) on 655 firms finds that a year after adopting coding agents, engineers opened 36% more pull requests, each took 56% longer to merge, and resolved issues rose 14%, which was not statistically significant. The old [Cisco study](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/) put the ceiling of effective review at 200 to 400 lines a sitting. Agents do not write 400 lines a sitting. What's a sitting for an agent anyway?

A team that slows its agents down to human reading speed will, I think, lose to the teams that do not. The people building the agents are open about where this goes. Boris Cherny, who created Claude Code, published his [Steps of AI Adoption](https://claude.ai/artifact/QhDZmzvWmorjQD65d1Emxa) in July 2026. On step 1 you feel you must read everything, and he lists that as the bottleneck. By step 3, the question "Did you read the code?" has turned into asking what context the model was missing. In the [post that introduced it](https://www.linkedin.com/posts/bcherny_i-talk-to-engineers-at-other-companies-every-share-7483695057200615424-6hA0/), he says Anthropic itself is on step 3 and pushing toward step 4. There is your split...

## Prove it is slop

One argument for human review is that too much slop goes into the codebase without it, a death by a thousand cuts. Each change works, each adds a little slop, and no gate measures the sum.

I keep coming back to that standup. Our lead asked Ronaldo to prove the component was slop. It did its job, so what proof was there, apart from taste and coding style?

I have done the hand-waving dance myself. I have said that this or that was technical debt, or that we had a lot of it, without ever measuring anything. I am not sure it can be measured without a lot of interpretation. **So I always land on the same question, which is whether the product works.** For a business that means it makes money, and for open source it means adoption. A machine now writes the code in minutes, so the hand-waving no longer works, and reading every line has to answer that same question.

None of this means the slop isn't there. I just don't think reading the code is how I would find it. As the old saying goes, it just doesn't scale... A reviewer scrolling through an agent's diff is a safety layer nobody designed. It holds only as long as the reviewer stays patient and the diffs stay small.

## Deterministic gates for a stochastic process

What the code cannot tell anyone is what it was supposed to do. Someone has to write that down. Instructions tell the agent what to write, and checks do the reading.

That is what I mean by a harness, as in harnessing the wind. The coding agent is the wind, and the harness is the mill I build around it. It is the instructions, decisions and skills that direct the agent, and the tests, evaluations and gates that check what it produced. Its job is to say what winning means and to check for it. A coding agent is a stochastic process, so the same request can produce different code each time. **The gates are the part that must not vary.**

In my largest project the product is about 97,000 lines of code. The tests, and four more repositories built only to direct and check it, hold about 290,000 lines of code, three for every line of product. Beside them sit about 30,000 lines of markdown that steer the agent, which are the skills, the instructions, the decisions and the open backlog.

A coding agent wrote all of that product code, and I have not read it. I could. I read Go, I have written plenty of it, and given enough time I could debug any of it. "Given enough time" is exactly the problem. Just as I could not have written those lines in that amount of time, I could not have read and understood them either.

Whether a product makes money or gets adopted is a slow answer, so day to day I need a definition of "works" that I can check. My engineer's mind says that checking it is a fairly deterministic problem. Admittedly, the whole problem is less closed than a physical system like a plane. Still, a program and a computer make a system closed enough that we can build software to verify it. Yes, it is a chicken-and-egg problem, but hey, to understand recursion you must first understand recursion, right? Human review had the same problem. Nobody was reviewing the reviewer.

What I do in place of review is build the gates, and the agent writes those too. It writes everything, the product code and the code that checks it. At first I verified its work with my own eyes, launching the product and testing it. Now I trust the harness and the execution of my instructions. How the harness got there is a post of its own.

The gates include an evaluation of what the product can do, which it has to pass. **When something gets through, I have the agent fix the harness as well as the code.** Some slop does get through. It also gets through a reviewer at line 401. What review used to carry does not disappear. Someone still has to answer for a change, and intent still has to come from people. Both move. Intent goes into the instructions the agent reads, and answering for a change means answering for the gates it passed.

Amelia says mine is the easier case, and she is right. I built this project alone, and it was born inside its harness. Hers has millions of lines but, more importantly, a team around it, a team that has worked more or less in the same way for decades and that is now being asked (to put it mildly) to change.

The usual objection is the outage at 2am, when someone has to understand the code fast. I have operated software at the largest scale there is, and nobody in an incident jumps into the code that caused it. Nobody on a team with millions of lines understands all of it beforehand, let alone half awake at 2am. So what is the point of that understanding? To be in control? In control of what, exactly?

We have given up this kind of control before. Go, C, Java, JS, VB, C++, Python, you name it. What we currently refer to as a "coding language" always ends up as machine code, and almost no programmer reads that language anymore. We trust the compiler and we test what the program does. Until now, programmers were the translators between human language and the machine. Now the AI is.

## What is left

The magnitude of the change in our industry cannot be exaggerated, and we are all adapting as best we can to a world where AI writes the code. This is terra incognita, and I do not know what is inland either. Some of us are exploring. Others crossed the ocean (not always willingly) and are staying on the boat.

I think the job at the moment is the harness, which means encoding what the software should do and verifying that it does.
