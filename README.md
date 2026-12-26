# Mekala Anirudh Yadav

**AI Product Manager & Forward Deployed Engineer**  
M.S. Data Analytics student at Touro University · [LinkedIn](https://www.linkedin.com/in/mekala-anirudh-yadav-594b481a5/)

I design and build AI workflows for teams handling customer emails, insurance submissions and incident logs. I start with the decision a person needs to make, then build the software and tests that help them make it safely.

## Featured project · [ReplyFlow AI](https://github.com/Ani-107/ReplyFlow-AI)

[Read the three-page case study (PDF)](https://github.com/Ani-107/ReplyFlow-AI/blob/main/docs/portfolio/ReplyFlow-AI-Case-Study.pdf) · [How I built it](https://github.com/Ani-107/ReplyFlow-AI/blob/main/docs/portfolio/README.md) · [Explore the code](https://github.com/Ani-107/ReplyFlow-AI)

**Can a coordinator reply faster without promising an appointment the business can’t honor?** I built a local prototype around 500 synthetic inquiries and 16 policies. Staff can inspect evidence, revise a draft and escalate an uncertain booking.

**AI Product Manager** — I mapped coordinator and manager responsibilities and made approval specific to the exact draft. I proposed a pilot target of 25% faster median first replies, with no slowdown at the 90th percentile and zero unauthorized sends. A customer pilot has yet to run.

**Forward Deployed Engineer** — I connected Next.js to FastAPI and traced an approval gap to the timing of a date check. After I moved the check into approval and scheduling, all 112 affected synthetic cases blocked ordinary approval on a fresh run.

### Five improvements I tested in a separate local lab

| Product risk | What I built and verified |
| --- | --- |
| Restricted policies could reach the wrong team | [Role and tenant filtering](https://github.com/Ani-107/ReplyFlow-AI/blob/main/supabase/migrations/20261226000001_document_access.sql) returned 16 authorized citations and 16 neutral responses across 32 cases. |
| An assistant could overwrite a reviewer’s decision | [MCP ticket proposals](https://github.com/Ani-107/ReplyFlow-AI/blob/main/services/field/actions.py) require human approval. Tests cover stale decisions and repeated requests. |
| A migration could trigger unwanted reminders | [Side-by-side replay](https://github.com/Ani-107/ReplyFlow-AI/blob/main/services/field/migration.py) matched all 500 eligibility decisions. One injected mismatch blocked the check. |
| Cheaper routing could change response time | [Routing and fallback](https://github.com/Ani-107/ReplyFlow-AI/blob/main/services/field/router.py) reduced modeled cost by 44% across 1,000 simulated requests. The 95th percentile stayed at 220 ms. |
| A code change could break a safety rule | [Automated pull request checks](https://github.com/Ani-107/ReplyFlow-AI/actions/runs/51967855711) passed all 32 retrieval and 37 inquiry cases. |

**Public checkout** · 256 tests passed locally, including the 69 lab cases. Eight tests require private files and were skipped. AI and delivery are simulated. Cost estimates come from the simulation.

## Other projects

| Project | What I built |
| --- | --- |
| [Insurance Submission Intake](https://github.com/Ani-107/AI-Insurance-Submission-Intake-Automation) | A workflow that turns broker emails into structured records, checks required fields and routes incomplete cases to a person. |
| [IncidentLens](https://github.com/Ani-107/IncidentLens) | A triage tool that cites the log lines behind its severity assessment and flags uncertainty for the engineer investigating the incident. |
| [PM Agent Studio](https://github.com/Ani-107/product-studio) | A multi-agent workspace that turns a product idea into draft requirements, strategy and design specifications. |

## How I work

I write acceptance criteria before choosing where to use AI. I prototype the workflow, test cases where it could fail and define what a pilot would need to measure. My focus is the handoff between a model’s suggestion and the person accountable for the outcome.

**Tools I use** · Python, FastAPI, TypeScript, Next.js, PostgreSQL, pgvector, n8n, Google ADK, pytest and Playwright.
