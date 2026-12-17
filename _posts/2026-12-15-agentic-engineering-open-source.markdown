---
layout:      post
categories:  blog
tags:        [ ai, coding, agentic, engineering, open source, lessons ]
comments:    true
title:       "Agentic engineering in open source"
subtitle:    "Lessons learned from a year of working with AI coding agents."
date:        2026-12-16 15:00:00 +0200
feature_img: /img/blog/sparql-federation-stone.jpg
---
<p class="post-abstract" markdown="1">
The rise of AI coding agents led to a fundamental change in how we engineer software, including *open source* software.
In this post, I give an overview of the main lessons I learned over the past year from working with AI coding agents.
For example, I discuss simple versus complex agentic setups,
sandboxing using cloud agents,
the need for effective guardrails,
how I talk with agents,
and more.
</p>
<!--more-->


I consider 2026 as the year programming died, and got replaced by coding agents.
Programming has always an important part of my life,
in which I loved the feeling of reward after chasing a bug for hours or days,
and then finally fixing it.
Since AI coding agents have essentially solved the problem of programming,
this act of programming is now merely an art that has little professional benefit.
Programming is however only a smaller part of *software engineering*,
where AI agents can help with this engineering process,
but having a human in the loop is still very much crucial
for more higher-lever tasks such as requirements analysis, verification, architectural design, and maintenance.

In this post, I will be sharing my experience regarding the maintenance of a number of open source TypeScript projects, most notably the [Comunica](https://comunica.dev/) SPARQL query engine.
This may be helpful to people new to the field of agentic engineering.
Note that the insights below are based on my personal experience,
so they might not necessarily translate to your workflow.
And given the rapid evolution of AI technology, they may quickly become invalid over time.

The findings below are based on my experiences with primarily GitHub Copilot and Claude Code.
In the first half of 2026, I mainly used GitHub Copilot (Open Source subscription, mostly using Sonnet),
whereas in the second half of 2026 I mainly used Claude Code ([Ultra subscription, for open source](https://claude.com/contact-sales/claude-for-oss), mostly using Opus 5.5).

<img src="/img/blog/agentic-engineering-open-source/guardrails.jpg" alt="Road with guardrails and signs" class="feature-img" />

<p>
<center><em>Strong and effective guardrails let agents move fast, without going over the edge</em></center>
</p>

## Keep it simple

There's a vast range of complex techniques and tools for achieving a custom coding agent setup.
I've experimented with those myself as well (including local models), but in my experience,
the "boring" default harnesses that are provided in tools such as Claude Code,
combined with cloud models provide the best experience.
Default harnesses are optimized for the models they provide,
and they don't require a lot of configuration before they can efficiently be used.
Furthermore, the default harnesses and agents know well how and when to use specific [agent patterns](https://www.anthropic.com/research/building-effective-agents) without users having to ask for it.
For example, decomposing your tasks into separate parallel sessions is something that harnesses and agents can do very well on their own.
You can of course ask in your prompt to spawn subagents to solve certain subtasks,
but in my experience, agents can usually figure out on their own if this is necessary.

Related to this, standard context management is quite effective in my experience.
While many of my sessions are short-lived,
I also have several long-lived sessions that produced dozens of pull requests.
Automatic context compaction can handle long sessions very well in my experience.
For this reason, I do not make use of tools such as [Caveman](https://collectivebrain.de/en/skills/caveman/) and [rtk](https://github.com/rtk-ai/rtk) to reduce token usage.

Besides this, I also rarely used an AGENTS.md file.
If your repository is documented well enough for humans, agents will find their way as well.
This seems to align with recent findings where (large) [AGENTS.md files were considered harmful for coding agents](https://arxiv.org/abs/2602.11988).

## Sandboxing using cloud-based agents

Since current LLM technology is probabilistic,
AI agents will make mistakes,
[sometimes with dramatic consequences](https://www.theguardian.com/technology/2026/apr/29/claude-ai-deletes-firm-database).
For this reason, running AI agents in sandboxes is considered a good practise.
This limits their blast radius by for example whitelisting the commands they are allowed to execute.
There are a number of [options for locally setting up a sandbox](https://rywalker.com/research/local-agent-sandboxes) for your agents.
When I work locally, I just use Anthropic's default Sandbox Runtime (used by default in Claude Code).

In most cases, I make use of the [Claude cloud environment](https://claude.ai/code/).
It allows you to create cloud sessions, each running in their own sandbox, and each having an AI agent for a model you specify.
If something goes horribly wrong with this environment, you can simply recreate the session and start over.

These cloud sessions can also be connected to your GitHub repositories.
While I never allow agents to push to my master branches directly,
I instruct them to make pull requests that I can review.
My reviews then end up back in the cloud agent, which can process the comments.
In this way of working through GitHub pull requests,
communicating to an AI agent is nearly identical to communicating with a human,
with that difference that the AI agent is much faster and never sleeps.

<p class="post-figure">
    <img src="/img/blog/agentic-engineering-open-source/claude-cloud.png" alt="A Claude cloud session that produced multiple pull requests" style="width:75%" />
    <center><em>A Claude cloud session that produced multiple pull requests</em></center>
</p>

Another advantage of these cloud agents is that they can easily run in the background,
without requiring an active process on your local machine.
This especially useful if you do not always have an internet connection,
or if you're on the go and you quickly want to interact with your cloud sessions from your phone.

Cloud agents are also very useful for producing preliminary benchmark results.
Note however that these cloud machines can have fluctuating performance,
which sometimes leads variance in benchmark results.
So they can be useful to get preliminary insights,
but it's still important to do a complete benchmark run on hardware you are in full control of.

While these cloud agents work very well with open source projects,
I'm not convinced they are always the best approach for closed source projects.
These cloud agents require interaction with repositories on your behalf, which you may not want for sensitive codebases.
Furthermore, there's also the danger of your sensitive code ending up in a future model training set,
which is not a problem for the projects I maintain.
On the contrary, I would be happy if my open source code would help lead to better AI models.

## Effective guardrails for guiding agents

Just like humans reviewing the code of other humans usually leads to better code,
it is beneficial for AI-generated code to get a human review.
As AI agents can code a lot faster (and more effectively) than humans,
and the fact that you can parallelize tasks,
makes it so that the bottleneck of software engineering moves from *producing* code to *verifying* code.
In other words, while humans used to spend a lot of time in the past on manual coding,
most of this time now goes into verifying AI-generated code.

One effective way to reduce human effort in code verification,
is to introduce *strict guardrails* within your codebase.
This includes guardrails such as [strict unit tests (I always require 100% code coverage)](https://github.com/comunica/comunica/blob/master/jest.config.ts),
a [strict linter](https://github.com/rubensworks/eslint-config/),
and other automated code checks that may help.
These guardrails can be run partially as [pre-commit hooks](https://github.com/comunica/comunica/blob/master/.husky/pre-commit),
and as part of your [Continuous Integration (CI)](https://github.com/comunica/comunica/blob/master/.github/workflows/ci.yml).
When your CI is properly configured to run for pull requests,
AI-produced pull requests will automatically be verified according to all these guardrails,
after which AI agents can automatically fix any issues that may arise,
without requiring any human intervention.
Performance regression tests is another type of guardrail that may be of help for some types of projects,
which we also extensively use within Comunica.
This can make it so that for any pull request that is created,
the performance before and after the change is compared,
so that any regressions are caught before the code gets merged.

<p class="post-figure">
    <img src="/img/blog/agentic-engineering-open-source/pr-checks.png" alt="Automated checks on a GitHub pull request" style="width:75%" />
    <center><em>Automated checks on a GitHub pull request</em></center>
</p>

Of course, automatic code verification techniques like these are not new,
and they have always been considered best practice in software engineering.
But now, they are even more important, as they allow AI agents to automatically verify what they produced without a human stalling their progress.
Even with the best AI models, they still often make mistakes that guardrails can catch.
Furthermore, these guardrails can significantly reduce the amount of human intervention.
Another advantage of these guardrails is that they can reduce token usage,
as guardrails can guide the AI agent more effectively towards specific problems (e.g. [eslint's command for fixing linter issues](https://eslint.org/docs/latest/use/command-line-interface#fix-problems)).

Platforms such as GitHub seem to be on board with these kinds of guardrail-based workflows,
as they recently [moved automated checks from the bottom of the pull request page to the top](https://blog.github.com/changelog/2026-11-05-new-pull-request-overview-page-in-public-preview/),
and they are working on a new functionality to [add artifacts to pull requests](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/adding-artifacts-to-a-pull-request),
which can for example be used to report the performance of a pull request before and after the change.

## Talking with agents

A lot has been written already about [the art of prompting AI agents](https://www.ibm.com/think/topics/prompt-engineering).
Within my sessions, I talk with agents as if its an expert programmer that knows more than I do,
where I am a manager or software architect that may offer some useful insights.
In this, I found it important to give the agent freedom to explore ideas on its own,
and not to make instructions to specific and precise.
When initiating a new session, starting off with sharing high-level ideas and needs usually works out quite well for me.

When giving feedback on code that the agent produced,
I tend to ask short probing questions instead of making specific demands.
For example, instead of saying *"This part of the code is incorrect due to X, so do Y."*,
I ask *"Are you sure this is necessary?"*.
This way of working often the agent to explore the underlying cause of a problem,
which may lead to a better solution to the one you may have had in mind.

When I mention "talking with agents", I quite literally mean talking using voice.
Most of my sessions are initiated and continued using voice-based prompts.
This can lead to very long prompts, which are sometimes a bit messy, as it includes thoughts and other kinds of ramblings.
These long voice prompts seem to help the agent a lot in understanding what you're trying to achieve.

## Managing increasing outside contributions

Coding agents can help a lot when you as an open source software maintainer want to write code yourself.
At the same time, open source projects are also experiencing an increase in activity
due to increasing numbers of bug reports, security advisories, and pull requests.
While these [contributions were initially of a low quality](https://daniel.haxx.se/blog/2025/07/14/death-by-a-thousand-slops/),
this [quality has gone up significantly over time](https://daniel.haxx.se/blog/2026/04/22/high-quality-chaos/).
Despite AI-generated contributions often being of decent quality now,
the large amount of these contributions still places a very high burden on maintainers.
There is no clear concensus on how to tackle this problem.
Some projects are only accepting pull requests if they are [motivated by a real human project that depends on the project](https://github.com/jsdom/jsdom/blob/main/Contributing.md#ai-assisted-contributions),
and [some projects are even rejecting pull rejects completely](https://github.com/tldraw/tldraw/issues/7695).
At the same time, maintainers benefit from using coding agents to review contributions more effectively and more efficiently,
which opens the door towards [the question if open source projects should start accepting donations in the form of tokens](https://watch.getcontrast.io/watch/smile-ai-and-open-source-threat-or-opportunity), instead of monetary contributions.

In general, I consider it a positive evolution in open source that we're seeing increasing contributions.
As open source maintainers, we have always complained that not enough people contribute back,
so I for one am very happy that these days are over.

## Potential pitfalls

While learning to work with coding agents, I ran into a number of problems that I could have avoided if someone told me about it.
Hence, I'm listing some of those problems below, and how I tackled them.

First, coding agents are very fast, but they still are not fast enough for interactive use.
If you give them a task, they will work on it for a while (minutes, hours, ...).
So it's important to not wait for the session to complete, and to avoid babysitting it too much.
Instead, do other work, or start other sessions in parallel.

Second, if you're working on many sessions in parallel,
this can lead to a high mental load on your brain.
You will be repeatedly switching across different sessions to interact with each of them,
which causes a lot of context switching for your brain, so this can get very intense.
Parallel coding sessions can increase your throughput, but you will get exhausted quickly.
To cope with this, I usually limit myself to two or three active sessions at the same time,
unless there are some long-running sessions that require little input from me.
Related to this, I also learned to accept that it's fine if I don't continue with a session immediately once it's done,
which can happen if I want to reserve my mental capacity on another session.

Third, once you are getting comfortable with the agent,
there's the danger of trusting its outcomes too much,
especially if the agent acts very confidently.
I usually solve this by avoiding merging AI generated code too quickly if the code is of high complexity.
After my initial review, I let it simmer in my mind a bit (sometimes for multiple days), until I'm confident enough about my understand of it.
Effective guardrails can also help solve this.

## Statistics of the Comunica project

I asked Claude to compile some statistics about the 271 (AI-assisted) pull requests I created this past year to Comunica.
The numbers below are Claude's, but the text and insights are mine.

### Pull request survival rate

For the first half of this year (when I used Claude Sonnet though GitHub Copilot's cloud agent),
16 pull requests were opened to Comunica.
Of those, only 69% of them ended up getting merged, and only 50% of those passed their CI run the first time.
In the second half of this year (when I used Claude Opus 5.5 through Claude's cloud agent),
271 pull requests were opened to Comunica.
Of those, 91% eventually got merged, with 86% passing their CI first run.
Through this, I experienced a clear increase in code quality with better models, which these statistics confirm.

### Pull request change rate

About 25% of pull requests could be merged without any required changes asked by me.
About 10% of the pull requests lead to a change of 50% or more lines of code compared to their first version.
The remaining pull requests sit somewhere in between those two extremes.

The larger the pull request (in lines of code), the more changes I requested.
Pull requests with 1000+ changed lines of code led to 9.1 comments on average,
while pull requests of up to 25 changed lines of code led to only 0.4 comments on average.

About half of the comments I placed were related to code comments or documentation,
while the other half was regarding architecture, design, or performance.

### Session size

Most coding sessions (100) I initiated lead to only a few pull requests (1-5), from which half of those only lead to a single pull requests.
I did however initiate 9 sessions that lead to many pull requests (20+).
For short sessions, 98% of the pull requests ended up being merged, with 36% having comments from me.
For long sessions, 86% eventually got merged, with 72% having comments from me.
This does however not mean that long sessions reduced effectiveness of the coding agent,
as these short sessions mostly focused on easy and simple changes,
while long sessions were more exploratory.

### Continuous integration is highly beneficial

Of the 611 CI jobs that these pull requests produced, 71 of them failed.
Some of these failures (13) were due to unit test failures, which have a pre-commit hook.
So despite a hard check like this being in place before an AI agent can make a commit (as pre-commit hook),
the agent sometimes intentionally skips the check.
This shows that agent-driven guardrails alone are never enough,
and that strict external checks outside of the agent's control are still necessary.

All of the other CI failures are due to changes the agent could not always easily check on its own,
due to performance regressions, failing specification tests, or bundle size becoming too high.
