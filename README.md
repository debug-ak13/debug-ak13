## Hi, I'm Alex

Full-stack software engineer at Advisable, in Patras, Greece. I build across the whole path a request
takes: the page in the browser, the API behind it, and the production system where it has to
actually work.

### What I do

- Custom features and integrations on a PHP/CodeIgniter ecommerce platform, plus the upstream
  merges that keep each client installation upgradable
- A ferry ticketing platform: a Nuxt 4 / Vue 3 / TypeScript storefront (SSR, 8 languages) and its
  PHP admin, including the ticketing and payment flow
- Shipping, payment and analytics integrations, where "the API said Success" is where the work starts
- Production debugging and releases: checkout errors, failing pipelines, the "it worked yesterday" kind

### What I'm building

**[Tend](https://github.com/debug-ak13/tend)**: a self-hosted agent for small open-source and
civic projects. Someone reports a problem in plain language, in any language. Tend drafts the GitHub
issue, a proposed fix and a reply, and nothing is posted until a maintainer approves it. It runs on
a local model through Ollama. *Open source, MPL-2.0.*

**[Every Language Read](https://github.com/debug-ak13/every-language-read)**: a control and review
layer for AI-assisted language work, not a translation app. A language community writes rules for
each language and task: whether AI may help, under which conditions, and who must check the result.
A deterministic rules engine applies them before any model is called, every machine result goes to
a person, and each decision is logged. *Early demonstrator on synthetic data; no community has used
or endorsed it yet. Open source, MPL-2.0.*

**Direct Booking Concierge**: an AI concierge for independent hotels. It answers guests only from
facts the owner approved and sends them to the hotel's own booking engine. *Private.*

**Personal AI Hub**: a layer over Claude Code that routes requests to the right tool, guards
irreversible actions, and runs long work in steps that can be resumed. *Private.*

### Things production taught me

- A guard I'd written off as a safety net turned out to be the only thing stopping a carrier API
  from quietly turning locker deliveries into door-to-door. Test the cases you don't support.
- Every check was green on a page every visitor saw as an error, because every check read the
  server's HTML and none read the browser's. Four questions in real Chromium now catch it.
- A trade-off that was fine at four minutes became a bug at two seconds, and the documentation was
  right the whole time. A cost that's fine because it arrives later is a bug when it arrives at once.

The full stories are [on LinkedIn](https://www.linkedin.com/in/alexkaisis/recent-activity/all/).

### Stack

- **At work:** PHP · CodeIgniter · Vue · Nuxt · TypeScript
- **On the side:** Next.js · React · Node.js · SQLite · Docker
- **AI:** Claude Code (agents, hooks, plugins) · Anthropic API · Ollama and open-weight models
- **Testing:** Vitest · Playwright

### Elsewhere

- LinkedIn: [alexkaisis](https://www.linkedin.com/in/alexkaisis/)
- Studied at the University of Peloponnese · Greek, English, some German
