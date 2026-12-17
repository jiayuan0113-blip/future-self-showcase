# Future Self

An AI life-decision agent. When you're stuck between two options, two future versions of you come back and tell you what each path really costs.

I built it in July 2026 for the BUIDL_OPC Hackathon in Singapore, on top of the engine behind AI Bazi, a conversational Bazi reading app I worked on.

## Why I built it

Big personal decisions, like quitting a job to start something or staying in a relationship, are hard to think through alone. Asking friends means giving up privacy and getting a different answer from each one. A general chatbot gives generic advice because it knows nothing about you.

I wanted a tool that starts from how you tend to make decisions, plays out both options concretely, and ends with a small 30-day experiment instead of a verdict. It doesn't predict the future or decide for you.

## What it does

- **Say what you're torn about** in one sentence. The app works out whether it's a career or relationship decision and pulls out the two options. Other kinds of decisions are declined for now.
- **Add context:** your birth date, what matters most to you right now (stability, growth, freedom, income, relationships or safety) and what you're most afraid of.
- **Correct the AI before it goes further.** It shows three statements about how you make decisions, and you mark each one as "fits", "partly", "not me" or "not sure". The path simulations are built on your answers.
- **Two paths, two costs.** For each option: what you give up, what you gain, the tensions you'll likely hit, a best case, a hard case and the regret risk.
- **Wisdom council.** Five advisor personas, each with a different decision philosophy (innovation, investing, philosophy, psychology, risk), weigh in on your case.
- **Letters from your future selves,** one from the you who took each path.
- **A 30-day experiment** in four weekly steps: ground, test, challenge, commit. It uses behavioral-science methods such as WOOP, if-then plans ("implementation intentions") and writing down predictions to check later. It also says which decisions can wait.

Bazi (Chinese birth-chart analysis) runs underneath, but users never see astrology terms. Everything on screen is plain language.

## Screenshots

![Landing page: a letter from your future self](screenshots/01-landing-letter.jpg)
*Landing page: "What if two future yous could each send a letter back?"*

![Step one on mobile](screenshots/02-ask-the-question-mobile.jpg)
*Step one: say what you're torn about. The demo fills in a sample career question.*

![Two paths, two costs](screenshots/03-two-paths-two-costs.jpg)
*Two paths, two costs, from the demo (Chinese UI). What each option takes from you comes before what it gives you.*

![Letter from the future self on path A](screenshots/04-letter-from-future-self.jpg)
*A letter from the future self who chose path A (Chinese UI).*

![30-day experiment plan](screenshots/05-30-day-experiment.jpg)
*The 30-day experiment: four weekly steps to gather evidence before deciding (Chinese UI).*

From the hackathon pitch deck:

![Pitch deck: the problem](screenshots/06-pitch-problem.jpg)
*The problem: friends, chatbots, therapy and fortune-telling each miss something.*

![Pitch deck: the five steps](screenshots/07-pitch-five-steps.jpg)
*The five-step experience.*

![Pitch deck: revenue model](screenshots/08-pitch-revenue-model.jpg)
*The proposed revenue model. These are pitch figures, not live prices.*

## How it's built

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS and Framer Motion, with Supabase for sign-in. Model calls go through OpenRouter, and results stream to the browser as server-sent events, so you watch each step finish.

1. **Bazi as a hidden engine.** The birth chart is calculated in code. The same knowledge base as AI Bazi feeds the personality statements and the path simulations. Jargon stays out of the interface because the people I'm building for include people who don't believe in astrology. The chart is a source of hypotheses, and the user gets to reject them.

2. **The user corrects the model before it simulates anything.** The calibration answers become a profile of confirmed, rejected, corrected and uncertain patterns. The path simulations receive that profile, with instructions to lean on the confirmed patterns and never use the rejected ones. The advisors, letters and plan all build on those paths.

3. **One agent chain, with models and knowledge matched to each step.** The chain runs: chart, retrieve rules and cases, then both paths in parallel, the five advisors in parallel, both letters in parallel, and finally the plan. Path simulation loads the general reasoning modules plus one for its domain: applied scenarios for career questions, relationships for relationship questions. The advisors and letters get no rulebook at all, only the chart and the simulated paths. Long-form writing (paths and letters) uses Kimi K2.6. The advisors and the plan use the faster DeepSeek V4 Flash.

Two smaller product choices: costs are shown before gains on every path, and a demo mode runs the whole flow on pre-written sample data with no model calls, so anyone can try it without entering personal details.

## Status

Built in July 2026 for the BUIDL_OPC Hackathon in Singapore. Source code is private.
