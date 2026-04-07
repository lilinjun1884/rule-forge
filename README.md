# RuleForge — AI IDE Rules That Actually Work

> **Stop your AI from writing legacy code.** Battle-tested rules for Cursor, Claude Code, GitHub Copilot, and Codex.

Your AI coding assistant is powerful — but it defaults to outdated patterns. RuleForge provides professionally crafted rules files that force AI to follow modern best practices for your specific tech stack.

**One purchase → 4 IDE formats → instant improvement.**

## Free Lite Rules

Download these free samples — 5 rules per stack:

| Stack | Free Rules | Full Version |
|-------|-----------|--------------|
| React 19 | [react19-lite.cursorrules](free/react19-lite.cursorrules) | [Frontend Collection →](https://app.lemonsqueezy.com/share/954888) |
| Next.js 15 | [nextjs15-lite.cursorrules](free/nextjs15-lite.cursorrules) | [Frontend Collection →](https://app.lemonsqueezy.com/share/954888) |
| Go 1.22+ | [go-lite.cursorrules](free/go-lite.cursorrules) | [Backend Collection →](https://app.lemonsqueezy.com/share/954886) |
| Python/FastAPI | [python-fastapi-lite.cursorrules](free/python-fastapi-lite.cursorrules) | [Backend Collection →](https://app.lemonsqueezy.com/share/954886) |

## Pro Collections

### Frontend Engineer Collection — $29

8 stacks × 15-20 rules × 4 IDE formats:

- **React 19** — `use()`, Server Components, `useActionState`, no manual memo
- **Next.js 15** — App Router, Server Actions, Prisma, Tailwind v4
- **Vue 3** — Composition API, `defineModel`, Pinia, VueUse
- **Nuxt 3** — `useFetch`, auto-imports, Nitro, `useState`
- **Svelte 5** — Runes, Snippets, SvelteKit
- **Angular 19** — Signals, `@if`/`@for`/`@defer`, `httpResource`
- **Tailwind CSS v4** — CSS-first config, `@utility`, container queries
- **TypeScript 5.x** — `satisfies`, branded types, `using`, no `any`

[**Get Frontend Collection →**](https://app.lemonsqueezy.com/share/954888)

### Backend Engineer Collection — $49

8 stacks × 15-18 rules × 4 IDE formats:

- **Go 1.22+** — `log/slog`, generics, `rangefunc`, ServeMux patterns
- **Rust** — `thiserror`/`anyhow`, axum, sqlx, `tracing`
- **Python / FastAPI** — Pydantic v2, async SQLAlchemy 2.0, Alembic
- **Node.js + TypeScript** — ESM, Zod, Pino, `AsyncLocalStorage`
- **Kubernetes** — Resource limits, security contexts, probes, PDB
- **Terraform** — `import` blocks, `for_each`, remote state, validation
- **Docker** — Multi-stage builds, non-root, layer caching, Compose v2
- **PostgreSQL** — Parameterized queries, `jsonb`, partial indexes, RLS

[**Get Backend Collection →**](https://app.lemonsqueezy.com/share/954886)

### Full Bundle — $69

Both collections + lifetime updates.

[**Get Full Bundle →**](https://app.lemonsqueezy.com/share/954840)

## How It Works

1. **Download** the rules for your stack
2. **Copy** the file to your project root:
   - Cursor: `.cursorrules`
   - Claude Code: `CLAUDE.md`
   - Copilot: `.github/copilot-instructions.md`
   - Codex: `codex.md`
3. **Code** — your AI now follows best practices

## Each Rule Includes

- **CONTEXT** — when the rule applies
- **DO** — what to do, with working code examples
- **DON'T** — what to avoid, with counter-examples
- **WHY** — the technical reason behind the rule

## Why RuleForge?

| Without Rules | With RuleForge |
|--------------|----------------|
| AI uses Pages Router | AI uses App Router |
| AI adds unnecessary `'use client'` | AI defaults to Server Components |
| AI writes `console.log` | AI uses structured logging |
| AI builds SQL with string concat | AI uses parameterized queries |
| AI generates `var` and `any` | AI writes strict TypeScript |
| AI runs containers as root | AI adds security contexts |

## FAQ

**Q: Do I need to buy both collections?**
A: Only if you work across frontend and backend. Each collection is self-contained.

**Q: What if my stack isn't listed?**
A: Email ruleforge@proton.me — we're adding new stacks regularly.

**Q: Can I combine rules from multiple stacks?**
A: Yes! Concatenate the relevant `.cursorrules` files for multi-stack projects.

**Q: Do rules work with team projects?**
A: Yes. Commit the rules files to your repo and the entire team benefits.

## License

Free lite rules: MIT license — use freely.
Pro collections: Personal/team use license — see LICENSE in the purchased package.

---

Built by developers who got tired of fixing AI-generated code.
