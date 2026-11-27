# AI-Assisted Software Development Guide (full reference)

A practical guide for building a portfolio project with a terminal coding agent such as Claude Code or Codex. Written on November 19, 2026.


## How to read this guide

This guide covers the full software development life cycle (SDLC) for a small project, from the first idea to a public release. Each stage says what to do, what the agent does, and what finished looks like, and it gives a template or a sample prompt you can copy. The aim is a project you can show to an employer and explain line by line.

A name in parentheses, such as (DORA 2025), points to the Sources list at the end. Advice with no source name is the guide's own recommendation based on common engineering practice, not a research finding. Tools change fast, so check the linked documentation before you rely on a command, a setting, or a model name. The sources describe public research and public documentation. None of them describes the private process of one specific company, so the section on tech teams reports patterns found across many teams.


## Summary

Use the agent for speed and keep yourself in charge of the problem, the design, the tests, and the final review. Research points the same way from four sides. AI tends to amplify the habits a team already has (DORA 2025). Experienced developers can feel faster with AI while measuring slower (METR study). People who hand all the thinking to an AI understand less of what they built (Anthropic skills study). Generated code also contains security flaws often enough that it needs checks (Veracode press release). The workflow below answers each of these with small steps, written specs, automatic tests, and a human review before every merge. A project built this way ends with a repository whose history, tests, and write-up show your own decisions.


## What the research says

AI use is now normal, and trust lags behind. Google's 2025 DORA report drew on survey responses from nearly 5,000 technology professionals, and 90% of respondents said they use AI at work (DORA 2025). The research also found a gap between how much developers use AI tools and how much they trust the output (InfoQ on DORA).

AI amplifies what a team already does. DORA describes AI as an amplifier. It strengthens high-performing teams and exposes the weaknesses of struggling ones (InfoQ on DORA). Google's summary says teams with loosely coupled systems and fast feedback loops see gains, while teams with slow processes see little or no benefit (DORA 2025). The lesson for a solo project is to build the feedback loops first, which means tests, version control, and a clear spec.

Seven capabilities make AI work better. DORA's AI Capabilities Model names seven capabilities that amplify the benefit of AI. Four of them fit a solo project directly. A clear and communicated AI stance means you write down how AI may be used. Strong version control means frequent commits and easy rollback. Working in small batches keeps AI output reviewable. A user-centric focus keeps speed pointed at a real need, and DORA found that teams without it can see performance decline after adopting AI (DORA AI Capabilities Model).

Feeling fast is not the same as being fast. METR ran a randomized trial with 16 experienced open-source developers who completed 246 tasks in their own large repositories. When AI was allowed, tasks took 19% longer. The developers had predicted a 24% speedup and, after the study, still believed AI had saved them about 20% (METR study). They accepted fewer than 44% of AI generations, and most said they made major changes to clean up AI code (METR study). The authors say the result applies to experienced developers on mature codebases and does not mean tools never help. Track your own results instead of trusting the feeling.

Learning needs effort. Anthropic ran a randomized trial with 52 mostly junior engineers who learned a new Python library. The AI group scored 50% on a later quiz and the hand-coding group scored 67%, while task time was similar. The largest gap was on debugging questions. People who asked follow-up or conceptual questions while using AI kept more understanding, and the group that relied most on AI scored below 40% on average (Anthropic skills study). The study measured one hour of learning, so treat it as a warning about handing over all the thinking, not as proof that AI always harms learning.

Generated code needs security checks. Veracode tested more than 100 models on 80 coding tasks and found that AI-generated code introduced OWASP Top 10 vulnerabilities in 45% of cases (Veracode press release). Cross-site scripting went undefended in 86% of the relevant samples, and newer or larger models were not more secure (Veracode blog). This is one security vendor's study, so use the exact numbers as one data point and keep the lesson that scanning and review are required.


## How tech teams work with AI in practice

The sources do not document the internal process of any named company, so this section describes practices that research and tool documentation point to across many teams.

Write down the rules. Teams keep a clear AI stance and store agent instructions in the repository. Claude Code reads a CLAUDE.md file at the start of every conversation (Claude Code docs), and Codex reads AGENTS.md files before doing any work (OpenAI Codex docs).

Plan before code. Claude Code's recommended workflow has four phases, which are explore, plan, implement, and commit, because jumping straight to code can solve the wrong problem (Claude Code docs). Spec Kit, an open source toolkit from GitHub, applies the same idea with a spec, a plan, tasks, and then implementation (Spec Kit).

Work in small batches and commit often. DORA found that version control discipline and small batches turn AI speed into stable results (DORA AI Capabilities Model).

Build verification into the loop. Anthropic's documentation says to give the agent a way to verify its work, such as tests it can run (Claude Code docs). For features that depend on a model, OpenAI recommends writing evals early and running them on every change (OpenAI evaluation guide).

Review and scan. Veracode recommends static analysis and software composition analysis so that flaws in generated code and its dependencies are caught early (Help Net Security).

Stay user focused. Without a focus on user needs, speed goes into the wrong work (DORA AI Capabilities Model).


## The AI-assisted life cycle at a glance

The life cycle has eleven stages. They frame the problem, set up the repo and agent rules, Write the spec, Design and plan, Build in small slices, Verify with tests and evals, Review the code, Secure the app, Ship and operate, Document for your portfolio, and Reflect and iterate. Stages 5 to 7 repeat for every slice of work, so one project is many small loops inside one larger loop. Each stage below has the same parts, which are a goal, your job, the agent's job, a template or sample prompt, and a finish line.


## Frame the problem (Stage 1)

Goal. Decide what you are building, for whom, and how you will know it works. DORA found that AI can lower team performance when the team has no strong focus on users, because the speed goes to the wrong work (DORA AI Capabilities Model).

Your job. Write the problem down before you open the agent. Answer these questions in plain words.

Who is the user?

What single task do they want to finish?

What does done look like?

What will you not build?

How will you measure success?

Pick a project small enough to finish in two to three weeks, and choose a real user, even if it is a classmate.

The agent's job. Challenge your idea. Do not let it write the requirements for you.

Sample prompt.

“Here is my problem statement. Do not write code. List the three weakest assumptions, ten questions a first-time user would ask, and anything that makes this too big for three weeks.”

Done when. You can describe the project in two sentences and name three features you will not build.


## Set up the repo and agent rules (Stage 2)

Goal. Give the agent the same starting context in every session, and keep a clean history.

Your job. Create a git repository, a .gitignore that lists your .env file and other secrets, a README stub, and one instruction file.

Claude Code loads CLAUDE.md at the start of every conversation, and the /init command can generate a starter file (Claude Code docs). Codex reads AGENTS.md files before doing any work, and you can combine a global file with project files (OpenAI Codex docs). Keep the file short. The Claude Code documentation suggests asking every line whether removing it would cause mistakes, and cutting the line if not (Claude Code docs).

Add a short AI use statement to the README that says how you will use AI on this project, which follows DORA's point about a clear AI stance (DORA AI Capabilities Model).

Permissions. Claude Code asks before it writes files or runs commands in its manual mode, and the documentation warns that after many approvals people click through instead of reviewing. It suggests allowlisting commands you know are safe, such as lint or commit (Claude Code docs). Keep permission prompts on and allow only commands you understand.

Template for the instruction file. Project in one sentence. Stack and versions. Commands to install, run, test, and lint. Code style rules. Agent rules, such as run the tests after every change, ask before adding a dependency, never read or print the .env file, and stay inside the files named in the task. Where the spec, plan, and decision log live.

Done when. A new session can install, run, and test the project using only the instruction file.


## Write the spec (Stage 3)

Goal. Turn the idea into requirements that the agent can build and you can test.

Evidence. Letting the agent jump straight to coding can produce code that solves the wrong problem (Claude Code docs). Spec-driven development starts with the specification, then a plan, then tasks, then implementation, and Spec Kit supports this with Claude Code, GitHub Copilot, Gemini CLI, and other tools (Spec Kit). One write-up of Claude Code practice recommends having the agent interview you and then write a spec file, and says good specs name the files and interfaces involved, state what is out of scope, and end with an end-to-end check (Analytics Vidhya).

Your job. Answer the interview questions yourself. You own every decision, and the agent records them.

Sample prompt.

“Interview me about this project one question at a time. Cover users, inputs, outputs, edge cases, errors, and limits. Keep going until nothing is unclear, then write SPEC.md using the template below. Do not write code.”

Template for SPEC.md. Goal in two sentences. Users and user stories. Requirements, each written so a test can pass or fail. Out of scope. Data and interfaces. Edge cases and error behavior. Acceptance checks. One end-to-end check that proves the main feature works. Open questions.

Done when. Every requirement can be answered with yes or no by a test or a manual check.


## Design and plan (Stage 4)

Goal. Choose a structure, then break the work into small tasks.

Evidence. Claude Code's documentation says to explore first in plan mode, where the agent reads files and answers questions without changing anything, then write a plan, then implement, then commit.

It says planning pays off when the approach is uncertain or the change touches many files, and that a change you could describe in one sentence can skip the plan (Claude Code docs). DORA found that large blocks of AI-generated code are hard to review and test, and that small batches keep speed from turning into instability (DORA AI Capabilities Model).

Your job. Sketch the components and the data flow on paper first. Ask the agent for two options for the riskiest decision, choose one, and record why in a decision log.

For a retrieval chatbot, one early decision is whether to use a hosted tool or build your own retrieval. OpenAI's file search tool in the Responses API is hosted by OpenAI, searches uploaded files in vector stores with semantic and keyword search, and returns file citations. The same documentation notes that limiting the number of results can lower token use and latency but may reduce answer quality (OpenAI file search docs). Model names in documentation examples change often, so copy the current name from the docs.

Sample prompt (plan mode).

“Read the repo and SPEC.md. Do not change any file. Write PLAN.md with tasks that each take under an hour and end with a passing check. For each task list the files to touch and how I will verify it. For the riskiest decision, give two options with trade-offs and wait for my choice.”

Templates. PLAN.md has one row per task with task, files, check, and status. The decision log has one entry per decision with options, choice, reason, and date.

Done when. Every task has a check and fits in one small commit.


## Build in small slices (Stage 5)

Goal. Get one slice working from end to end, then repeat.

Evidence. The Claude Code documentation says its practices rest on one constraint, which is that the context window fills quickly and performance drops as it fills (Claude Code docs). DORA found that frequent commits and easy rollback make AI-assisted work safer (DORA AI Capabilities Model). Anthropic's learning study found the best outcomes when people asked the AI follow-up and conceptual questions instead of handing off everything (Anthropic skills study).

The loop. Pick the next task from PLAN.md. Write the test or check first when you can. Ask the agent to do only that task. Read the whole diff. Run the tests. Explain the change back in your own words. Commit with a clear message. Then start the next slice, and begin a fresh session when the topic changes so the context stays focused.

Sample prompt.

“Implement task 3 from PLAN.md only. Write the failing test first, then the code. Run the tests and show me the output. Do not change files outside the ones listed. When done, explain the new code in simple words and name one concept I should study.”

Sample prompt for a part you want to learn. “Do not give me code yet. Explain what this step must do and which concepts I need. Give me a hint, and wait for me to try.”

Done when. The slice works, the tests pass, and the commit is small enough to read in a few minutes.


## Verify with tests and evals (Stage 6)

Goal. Make correctness checkable without relying on your memory or the agent's word.

Evidence. The Claude Code documentation has a section on giving the agent a way to verify its work, and its example prompt asks the agent to write tests, run the suite, and fix failures (Claude Code docs). Apps that call a model can give different outputs for the same input, so traditional tests are not enough. OpenAI recommends eval-driven development, which means writing task-specific evals early, logging as you develop so you can mine real cases, and running evals on every change. It names vibe-based evals, meaning judging by whether it seems to work, as a common mistake (OpenAI evaluation guide). Its example for question answering over documents sets targets such as context recall of at least 0.85, context precision above 0.7, and 70% or more answers rated positively (OpenAI evaluation guide). Use these as an example of how to write targets, and set your own.

Platform note. OpenAI is deprecating its Evals platform. The Japanese edition of the evaluation guide says it became read-only on October 31, 2026 and is scheduled to shut down on November 30, 2026, so check the deprecation page for current dates (OpenAI evaluation guide). Keep your eval set and a small script in your own repository so the work does not depend on one platform.

Template for an eval set. A file with 20 to 30 cases. Each case has a question or input, the expected answer or behavior, the expected source, and a flag for cases where the app must refuse. Decide the pass thresholds before you run it, run it on every change, and save results in a table in the README.

Sample prompt.

“Draft 30 test cases for this app. Include 20 normal cases, 5 cases the source cannot answer, and 5 attempts to make the app ignore its rules. For each, give the expected behavior. I will review and edit every case.”

Done when. Tests and evals run with one command, and the last results are saved in the repository.


## Review the code (Stage 7)

Goal. Catch what the agent got wrong before it reaches the main branch.

Evidence. In the METR study developers accepted fewer than 44% of AI generations (METR study), and DORA notes that large AI-generated changes are harder to review (DORA AI Capabilities Model). Review is where human judgment enters the process.

Your job. Review every diff before you commit. Check that it matches SPEC.md, that no extra files or dependencies appeared, that errors are handled, that no secrets are present, and that the tests check real behavior and do not simply pass.

You can also ask a second agent session or subagent to review a diff against the plan. One summary of Claude Code practice gives the example of checking that every requirement is implemented, that listed edge cases have tests, and that nothing outside the task changed (Analytics Vidhya).

Sample prompt.

“Review this diff against SPEC.md as a strict senior engineer. List bugs, missing tests, security problems, and anything outside the scope. Do not edit files.”

Pull request checklist. Does it match the spec. Is it small enough to understand? Do the tests fail when the feature breaks. Are inputs validated? Are secrets and personal data kept out. Is there anything I cannot explain?

Done when. You can explain every changed file without looking at the agent's summary.


## Secure the app (Stage 8)

Goal. Check the generated code and the risks that are specific to model-based apps.

Evidence. Veracode found vulnerabilities in 45% of AI-generated code samples (Veracode press release) and recommends static analysis and software composition analysis for dependencies (Help Net Security).

The OWASP Top 10 for LLM Applications 2025 lists prompt injection, sensitive information disclosure, supply chain, data and model poisoning, improper output handling, excessive agency, system prompt leakage, vector and embedding weaknesses, misinformation, and unbounded consumption.

It notes that no foolproof prevention for prompt injection is known (OWASP LLM Top 10 summary), and it advises teams not to treat the system prompt as a secret (Aembit). Suggested mitigations include filtering input and output, limiting privileges, requiring human approval for high-risk actions, separating external content, and running adversarial tests (KiteMetric). Aembit's article points to a 2026 edition, so check OWASP for the current list.

Your job. Keep keys in environment variables and out of git. Run a linter or static analysis tool and a dependency audit. Treat model output as untrusted, which means escaping it before showing it in a browser and never running it as code or a database query. Put a rate limit and a spending cap on any public demo. If you use retrieval, add a hostile instruction to a test document and check that the app ignores it. Do not put private documents in a public demo.

Sample prompt. “Act as a security reviewer. Check this code against the OWASP Top 10 for web applications and the OWASP Top 10 for LLM applications. For each issue give the file, the risk, and a fix. Do not change any file.”

Done when. No secrets are in the git history, scans have run, and each major LLM risk has a test or a written mitigation.


## Ship and operate (Stage 9)

Goal. Put a live demo online and keep it safe, cheap, and easy to roll back.

Your job. Deploy early with a small version. Set environment variables on the host and never in code. Run tests, lint, and the eval script in continuous integration on every push, and block merges when they fail. Tag each release so you can roll back, because DORA names version control and rollback as a key capability (DORA AI Capabilities Model). Log requests without personal data, since OpenAI advises logging as you develop so real cases can become evals (OpenAI evaluation guide). Add a billing cap, because unbounded consumption is one of the OWASP LLM risks (OWASP LLM Top 10 summary).

Sample prompt. “Write a CI workflow that installs dependencies, runs lint, tests, and the eval script on every push. Explain each step in simple words.”

Done when. A stranger can open the link and use the app, and a failing test blocks a merge.


## Document for your portfolio (Stage 10)

Goal. Make the project easy to judge in five minutes and easy to defend in an interview.

Your job. Write a README with a one-line pitch, a screenshot or short video, the live link, the problem and the user, an architecture diagram, the tech stack, how to run it, test and eval results, known limits, what you learned, and an AI use statement. State which parts the agent wrote, what you changed, and how you checked it. Link to SPEC.md, PLAN.md, and the decision log. Small commits with clear messages show your process. Keep two or three key prompts and what you changed afterward in a short notes file. Be ready to explain each component and one bug you found and fixed yourself, because Anthropic's study found the largest skill gap on debugging questions (Anthropic skills study).

Sample prompt. “Read the repo and draft a README from my outline. State only what you can verify in the code or in files I give you. Mark anything uncertain with TODO.”

Done when. A new person can run the project in ten minutes by following the README.


## Reflect and iterate (Stage 11)

Goal. Learn from the project and choose the next small step.

Your job. METR found that developers misjudged their own speed (METR study), so keep a simple log for each task with planned time, actual time, how many agent suggestions you rejected, and bugs found after merge. When the agent repeats a mistake, add a rule to the instruction file. The Claude Code documentation says to treat CLAUDE.md like code, reviewing it when things go wrong and pruning it regularly (Claude Code docs).

Retro template. What went faster than expected. What went slower. What the agent got wrong more than once. What I can now do without the agent. What I will study next. Which one feature I will add next.

Done when. The retro is written, the instruction file is updated, and the next tasks are in PLAN.md.


## Choosing how much to delegate

Use two modes. In ship mode the agent writes most of the code for setup, boilerplate, and areas you already know, and you review the result. In learn mode you ask for explanations and hints, try the work yourself first, and ask the agent to review your code. Anthropic's study supports this split, since people who asked conceptual and follow-up questions kept more understanding (Anthropic skills study). InfoQ reports that Claude Code has Learning and Explanatory modes and that ChatGPT has a Study mode for this purpose (InfoQ on the Anthropic study). Use learn mode for the topics where you are weakest, and ship mode for the parts you can already read quickly. This split is the guide's own recommendation.


## Do's and don'ts


### Do

Write or approve the spec and plan before the agent writes code (Claude Code docs).

Work in small batches and commit often (DORA AI Capabilities Model).

Give the agent a way to check its own work, such as tests it can run (Claude Code docs).

Read every diff and explain it back in your own words (Anthropic skills study).

Ask the agent conceptual questions while it builds (Anthropic skills study).

Write evals before you ship and run them on every change (OpenAI evaluation guide).

Scan for security problems and treat model output as untrusted input (Help Net Security; OWASP LLM Top 10 summary).

Keep the instruction file short and update it when the agent repeats a mistake (Claude Code docs).

Say openly how you used AI in the README (DORA AI Capabilities Model).

Measure your own time and results instead of trusting how fast it feels (METR study).


### Don't

Do not accept code you cannot explain.

Do not ask for a whole app in one prompt, because large changes are hard to review and test (DORA AI Capabilities Model).

Do not judge quality by whether it seems to work (OpenAI evaluation guide).

Do not commit secrets or paste them into a prompt.

Do not approve every permission prompt without reading it (Claude Code docs).

Do not let the agent invent requirements or choose your architecture without your approval.

Do not trust the agent's summary of its own work. Read the code and run the tests.

Do not add features before the core feature passes its evals.

Do not claim results in your README or resume that you cannot reproduce.

Do not publish copyrighted or restricted documents in a public demo without permission.


## Before you share the project

The repository has a clear README with a live link and a screenshot.

The README explains the problem, the user, and the architecture.

Setup works from a clean clone in ten minutes.

Tests and evals run with one command, and the results are shown.

There are no secrets in the code or the git history.

The commit history is small, regular, and readable.

SPEC.md, PLAN.md, and the decision log are in the repository.

The README states how AI was used and how you verified the output.

Known limits are listed honestly.

You can explain every component, and one bug you fixed yourself, without notes.


## Sources

Claude Code docs. Best practices for Claude Code. Anthropic. https://code.claude.com/docs/en/best-practices

OpenAI Codex docs. Custom instructions with AGENTS.md. OpenAI Developers. https://developers.openai.com/codex/guides/agents-md

DORA 2025. Announcing the 2025 DORA Report, State of AI-assisted Software Development. Nathen Harvey, Google Cloud blog, September 23, 2025. https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report

DORA AI Capabilities Model. From adoption to impact, putting the DORA AI Capabilities Model to work. Nathen Harvey, Google Cloud blog, December 9, 2025. https://cloud.google.com/blog/products/ai-machine-learning/from-adoption-to-impact-putting-the-dora-ai-capabilities-model-to-work

InfoQ on DORA. DORA Report Finds AI Is an Amplifier in Software Development, But Trust Remains Low. InfoQ, September 2025. https://www.infoq.com/news/2025/09/dora-state-of-ai-in-dev-2025

METR study. Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity. METR, July 2025, as summarized by Simon Willison on July 12, 2025. https://simonwillison.net/2025/Jul/12/ai-open-source-productivity/

Anthropic skills study. How AI assistance impacts the formation of coding skills. Anthropic, January 29, 2026. https://www.anthropic.com/research/AI-assistance-coding-skills

InfoQ on the Anthropic study. Anthropic Study, AI Coding Assistance Reduces Developer Skill Mastery by 17%. InfoQ, February 2026. https://www.infoq.com/news/2026/02/ai-coding-skill-formation

Veracode press release. AI-Generated Code Poses Major Security Risks in Nearly Half of All Development Tasks. Veracode, July 30, 2025. https://www.veracode.com/press-release/ai-generated-code-poses-major-security-risks-in-nearly-half-of-all-development-tasks-veracode-research-reveals/

Veracode blog. 2025 GenAI Code Security Report. Veracode. https://www.veracode.com/blog/genai-code-security-report/

Help Net Security. AI can write your code, but nearly half of it may be insecure. Help Net Security, August 7, 2025. https://www.helpnetsecurity.com/2025/08/07/create-ai-code-security-risks/

OWASP LLM Top 10 summary. OWASP Top 10 for LLM Applications 2025, as summarized by the AI Governance Library. https://www.aigl.blog/owasp-top-10-for-llm-applications-2025

KiteMetric. OWASP Top 10 LLM Vulnerabilities 2025, a summary of the OWASP list. https://kitemetric.com/blogs/owasp-top-10-llm-vulnerabilities-2025

Aembit. The OWASP Top 10 for LLM Applications 2025 Explained. https://aembit.io/blog/owasp-top-10-llm-risks-explained/

OpenAI file search docs. File search. OpenAI API documentation. https://developers.openai.com/api/docs/guides/tools-file-search

OpenAI evaluation guide. Evaluation best practices. OpenAI API documentation. https://developers.openai.com/api/docs/guides/evaluation-best-practices

Spec Kit. Spec-Driven Development with GitHub Spec Kit, a LinkedIn Learning course repository describing the toolkit. https://github.com/LinkedInLearning/spec-driven-development-with-github-spec-kit-4641001

Analytics Vidhya. Claude Code Best Practices, 3 Lessons from 400,000 Sessions. Analytics Vidhya, August 2026. https://www.analyticsvidhya.com/blog/2026/08/claude-code-best-practices/
