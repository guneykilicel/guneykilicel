# Güney Kılıçel

### AI Engineer · Full-Stack Developer · Automation

I turn manual business processes into working software, using LLMs, RAG and workflow automation on top of solid full-stack foundations.

🎯 **Open to** AI Engineer, Full-Stack (AI), AI Automation / Agent Developer and Integration Engineer roles
📫 **Contact** [kilicelguney@gmail.com](mailto:kilicelguney@gmail.com)

---

## What I build

- 🤖 **LLM features and agents:** tool use, streaming, human approval before actions
- 📚 **RAG systems:** answers grounded in your own documents
- ⚙️ **Automations:** n8n and Make workflows connecting APIs, databases and messaging tools
- 🧩 **Full-stack products:** from database design to the user interface

## Selected work

### [AI-Powered Salon Management SaaS](https://github.com/guneykilicel/ai-powered-salon-management-saas) · [live](https://igncreative.com)
A multi-tenant SaaS used by hair salons: each salon gets its own website, online booking, point of sale and revenue reports. It also has a **Claude AI agent that manages the salon's Facebook and Instagram ads**.
- The agent reads real campaign results and proposes changes through a streaming tool-use loop with 11 tools.
- Anything that spends money becomes an approval card. The server re-validates it before applying, and new campaigns are always created paused.
- Data isolation is enforced with Postgres row-level security.
- 151 unit tests, plus Playwright end-to-end tests that run against mock Meta and Claude servers.

`Next.js 16` `TypeScript` `Supabase` `Claude API` `Meta Marketing API` `Playwright`

### RAG-based HR assistant
Answers HR questions from company documents: PDFs are split into semantic chunks, embedded, and retrieved by similarity search.
`Next.js` `LangChain` `OpenAI` `pgvector`

### Real-time inventory and alerting system
Natural-language questions about stock levels, with anomaly alerts sent to Telegram, WhatsApp, Slack and email.
`Supabase` `Database Triggers` `LLM`

### Scheduling engine
Two-way sync between the app and Google Calendar that prevents double bookings and automates customer onboarding.
`n8n` `Next.js` `Supabase` `Google Calendar API`

*The salon platform is public. The other projects are not public; details are available on request.*

## Public code

| Project | What it shows | Stack |
|---|---|---|
| [AI-Powered Salon Management SaaS](https://github.com/guneykilicel/ai-powered-salon-management-saas) | Production multi-tenant SaaS with an AI agent and human approval before actions | Next.js 16, Supabase, Claude API, Meta API |
| [Student Admin](https://github.com/guneykilicel/student-admin-ASP.NET-Core-API-app-with-angular) | Layered full-stack CRUD application | ASP.NET Core, EF Core, SQL Server, Angular |
| [Portakal](https://github.com/guneykilicel/portakal) | JWT auth, database triggers and stored procedures | PostgreSQL, Express, React, Node.js |
| [Netflix-style Movie Browser](https://github.com/guneykilicel/netflix-angular-tmdb-api) | Third-party API and Google sign-in | Angular 17, TMDB API |
| [Micro Frontend PoC](https://github.com/guneykilicel/micro-frontend-multi-zones-main-app) | Multi-Zones architecture with a [separate blog zone](https://github.com/guneykilicel/micro-frontend-multi-zones-blog-app) | Next.js |

## Tech stack

| Area | Technologies |
|---|---|
| **AI & LLMs** | Claude API, OpenAI API, LangChain, RAG, Prompt Engineering, Tool Use |
| **Vector databases** | Supabase pgvector, Pinecone |
| **Automation** | n8n, Make, Webhooks |
| **Frontend** | TypeScript, JavaScript, React, Next.js, Angular, Tailwind CSS, Zustand, Redux |
| **Backend & APIs** | Node.js, ASP.NET Core Web API, Entity Framework Core, REST, GraphQL, Zod |
| **Data** | PostgreSQL, Supabase, SQL Server, Firebase |
| **DevOps & testing** | Docker, GitHub Actions, Git, Jest, Vitest, Playwright |
| **Mobile** | Java (Android) |
