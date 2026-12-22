---
title: "Software Singularity"
date: 2026-12-22
---

Boris Cherny’s December 21, 2026 post on the "software singularity" is written for engineering leaders, but it has direct implications for GRC. His core argument is that software is now faster to build than to plan, with AI writing nearly all of the code at Anthropic and increasingly automating deployments too. If that pace of delivery becomes the norm, manual compliance processes are going to become the main bottleneck—and teams will start looking for ways around them.

Cherny points out that as coding friction drops, the biggest slowdowns left are cross-team coordination, non-engineering functions, and internal company processes. In practice, that is GRC. Legacy models built around weekly Change Advisory Boards, manual evidence pulls, and point-in-time sampling were never designed for teams shipping at 10x speed. Having a written policy that requires thorough change review does not mean much if the actual implementation breaks down under volume.

There are four areas GRC teams need to work through now:

  * SDLC and Segregation of Duties (SoD): Frameworks like SOC 2, ISO 27001, and FedRAMP assume human-written code, independent peer review, and traceable change tickets. When an AI agent writes the application code and also modifies the CI/CD pipeline or infrastructure-as-code, we need explicit boundaries between what an agent can execute and what requires human approval. More importantly, we have to be honest about what "human oversight" actually demonstrates. An engineer approving a massive AI-generated pull request in thirty seconds checks a box on paper, but it does not prove effective review.
  * Closing the assurance gap with automated controls: Cherny shares an example of a bug that made Claude forgetful for two weeks after slipping past human reviewers, automated checks, and Opus 4.6 before Opus 4.7 caught it ten weeks later. His team’s response—treating every failure as a test case and automating the check so it cannot happen again—is the same shift GRC needs to make. Point-in-time audits and quarterly sampling will miss subtle logic flaws in high-velocity codebases. Controls need to live in the IDE and CI/CD pipeline as policy-as-code, blocking unapproved dependencies, insecure patterns, and configuration drift before code ever merges.
  * Asset sprawl and shadow AI: When one or two engineers can stand up a complex internal tool or service in a few days, keeping an accurate asset inventory gets much harder. Even if the code is clean, untracked applications create immediate gaps in access management, data classification, and vulnerability scanning. GRC needs lightweight intake and discovery mechanisms that catch new systems automatically rather than relying on teams to self-report them.
  * Third-Party Risk Management (TPRM): Our SaaS vendors are adopting these exact same workflows, often faster than our TPRM questionnaires are updating. Asking a vendor if they "have an SDLC policy" is not enough anymore. We need to start asking where AI-generated code is used in their stack, how they validate it before release, how they manage IP and open-source licensing risks, and what automated guardrails they actually enforce in production.

There is a real upside here for GRC as well. Cherny notes that engineering is shifting away from writing syntax and toward clearly articulating the problem, designing the system, and verifying assumptions. GRC has the chance to make the same move—spending less time chasing screenshots and manual tickets, and more time defining clear control requirements, building continuous monitoring, and validating that our automated guardrails actually work as intended.

The goal is not to slow engineering down to match our current audit cadence. It is to make sure our governance, evidence, and risk management scale at the same pace as the software we are trying to protect.

Here is the original article, https://borischerny.com/ai/2026/12/21/software-singularity.html
