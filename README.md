<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-CN.md">中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.pt-BR.md">Português</a>
</p>

<p align="center">
  <img src="assets/logo.svg" width="100" alt="clean-code-skills"/>
</p>

<h1 align="center">zzzhangjian/clean-code-skills</h1>

<p align="center">
  Book-grounded AI agent skills for Claude Code, Cursor, Copilot, and Windsurf.<br/>
  Expert knowledge from canonical programming books — packaged as skills, agents, and rules.
</p>

<p align="center">
  <a href="https://github.com/zzzhangjian/clean-code-skills/stargazers"><img src="https://img.shields.io/github/stars/zzzhangjian/clean-code-skills?style=flat" alt="stars"/></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="license"/></a>
  <a href="https://github.com/zzzhangjian/clean-code-skills/blob/main/CHANGELOG.md"><img src="https://img.shields.io/badge/Actively%20Maintained-✓-brightgreen" alt="actively maintained"/></a>
  <a href="https://github.com/zzzhangjian/clean-code-skills/actions"><img src="https://img.shields.io/github/actions/workflow/status/zzzhangjian/clean-code-skills/check.yml?branch=main" alt="CI/CD status"/></a>
</p>

<p align="center">
  <b>22 skills</b> &nbsp;·&nbsp; <b>8 agents</b> &nbsp;·&nbsp; <b>6 rules</b> &nbsp;·&nbsp; <b>22 commands</b> &nbsp;·&nbsp; <b>9 profiles</b>
</p>

---

## What it is

Each skill packages the key practices from a specific programming book into structured instructions an AI agent can apply directly to code. Instead of one generic "be a good programmer" prompt, you get targeted expertise grounded in sources like *Effective Java*, *Designing Data-Intensive Applications*, and *Clean Code*.

```bash
# Install everything globally
npx github:zzzhangjian/clean-code-skills add --all --global

# Or install just what your stack needs
npx github:zzzhangjian/clean-code-skills add --profile=ts --global       # TypeScript
npx github:zzzhangjian/clean-code-skills add --profile=python --global   # Python
npx github:zzzhangjian/clean-code-skills add --profile=rust --global     # Rust
npx github:zzzhangjian/clean-code-skills add --profile=jvm --global      # Java / Kotlin
```

## Four tiers

| Tier | Count | How it activates | Install path |
|------|-------|-----------------|--------------|
| **Skills** | 22 | Automatically, based on file type and task context | `.claude/skills/` |
| **Commands** | 22 | Explicit — `/effective-python`, `/design-patterns`, etc. | `.claude/commands/` |
| **Agents** | 8 | On demand — `@python-reviewer`, `@architecture-reviewer` | `.claude/agents/` |
| **Rules** | 6 | Always — loaded every session, no trigger needed | `.claude/rules/` |

**Profiles** bundle all four tiers by language or domain:

```bash
npx github:zzzhangjian/clean-code-skills add --profile=python        # Python skills + commands + agent + rules
npx github:zzzhangjian/clean-code-skills add --profile=ts            # TypeScript
npx github:zzzhangjian/clean-code-skills add --profile=rust          # Rust
npx github:zzzhangjian/clean-code-skills add --profile=jvm           # Java + Kotlin + Spring Boot
npx github:zzzhangjian/clean-code-skills add --profile=architecture  # DDD + microservices + system design
npx github:zzzhangjian/clean-code-skills add --profile=data          # Data pipelines + DDIA
npx github:zzzhangjian/clean-code-skills add --profile=ui            # Refactoring UI + animations + data viz
npx github:zzzhangjian/clean-code-skills add --profile=lean          # Lean Startup
npx github:zzzhangjian/clean-code-skills add --profile=core          # Skill router + clean code — good default
```

---

## Skills

| Skill | Book | Author |
|-------|------|--------|
| [animation-at-work](./skills/animation-at-work/) | *Animation at Work* | Rachel Nabors |
| [clean-code-reviewer](./skills/clean-code-reviewer/) | *Clean Code* | Robert C. Martin |
| [data-intensive-patterns](./skills/data-intensive-patterns/) | *Designing Data-Intensive Applications* | Martin Kleppmann |
| [data-pipelines](./skills/data-pipelines/) | *Data Pipelines Pocket Reference* | James Densmore |
| [design-patterns](./skills/design-patterns/) | *Head First Design Patterns* | Freeman & Robson |
| [domain-driven-design](./skills/domain-driven-design/) | *Domain-Driven Design* | Eric Evans |
| [effective-java](./skills/effective-java/) | *Effective Java* (3rd ed) | Joshua Bloch |
| [effective-kotlin](./skills/effective-kotlin/) | *Effective Kotlin* (2nd ed) | Marcin Moskała |
| [effective-python](./skills/effective-python/) | *Effective Python* (2nd ed) | Brett Slatkin |
| [effective-typescript](./skills/effective-typescript/) | *Effective TypeScript* (2nd ed) | Dan Vanderkam |
| [kotlin-in-action](./skills/kotlin-in-action/) | *Kotlin in Action* (2nd ed) | Elizarov & Isakova |
| [lean-startup](./skills/lean-startup/) | *The Lean Startup* | Eric Ries |
| [microservices-patterns](./skills/microservices-patterns/) | *Microservices Patterns* | Chris Richardson |
| [programming-with-rust](./skills/programming-with-rust/) | *Programming with Rust* | Donis Marshall |
| [refactoring-ui](./skills/refactoring-ui/) | *Refactoring UI* | Wathan & Schoger |
| [rust-in-action](./skills/rust-in-action/) | *Rust in Action* | Tim McNamara |
| [skill-router](./skills/skill-router/) | Meta-skill — routes to the right skill automatically | zzzhangjian |
| [spring-boot-in-action](./skills/spring-boot-in-action/) | *Spring Boot in Action* | Craig Walls |
| [storytelling-with-data](./skills/storytelling-with-data/) | *Storytelling with Data* | Cole Nussbaumer Knaflic |
| [system-design-interview](./skills/system-design-interview/) | *System Design Interview* | Alex Xu |
| [using-asyncio-python](./skills/using-asyncio-python/) | *Using Asyncio in Python* | Caleb Hattingh |
| [web-scraping-python](./skills/web-scraping-python/) | *Web Scraping with Python* | Ryan Mitchell |

---

## Agents

Autonomous reviewers that apply multiple skills in a single pass. Invoke with `@agent-name` in Claude Code.

| Agent | Model | Skills applied |
|-------|-------|----------------|
| `@skills-reviewer` | sonnet | Auto-routes to the best skill — use this when unsure |
| `@python-reviewer` | sonnet | effective-python · asyncio · web-scraping |
| `@ts-reviewer` | sonnet | effective-typescript · clean-code-reviewer |
| `@jvm-reviewer` | sonnet | effective-java · effective-kotlin · kotlin-in-action · spring-boot |
| `@rust-reviewer` | sonnet | programming-with-rust · rust-in-action |
| `@architecture-reviewer` | opus | domain-driven-design · microservices-patterns · system-design · data-intensive |
| `@data-reviewer` | sonnet | data-intensive-patterns · data-pipelines |
| `@ui-reviewer` | sonnet | refactoring-ui · storytelling-with-data · animation-at-work |

---

## Rules

Always-on coding standards — installed to `.claude/rules/` and loaded every session without any trigger conditions.

| Rule | Language | Source |
|------|----------|--------|
| `clean-code` | all | *Clean Code* — naming, functions, comments, structure |
| `effective-python` | Python | *Effective Python* — Pythonic style, types, error handling |
| `effective-typescript` | TypeScript | *Effective TypeScript* — types, inference, null safety |
| `effective-java` | Java | *Effective Java* — creation, classes, generics, concurrency |
| `effective-kotlin` | Kotlin | *Effective Kotlin* — safety, coroutines, collections |
| `rust` | Rust | *Programming with Rust* + *Rust in Action* — ownership, errors, idioms |

```bash
npx github:zzzhangjian/clean-code-skills add --rules             # install all rules
npx github:zzzhangjian/clean-code-skills add --rules=python      # install one language
npx github:zzzhangjian/clean-code-skills add --hooks             # install the skill suggestion hook
```

---

## Skill routing

Not sure which skill to use? The `skill-router` meta-skill selects the best match automatically, and the `@skills-reviewer` agent wraps it end-to-end:

```
User: "Review my order processing service"

→ skill-router selects:
   Primary:   domain-driven-design   — domain model design (Aggregates, Value Objects)
   Secondary: microservices-patterns — service boundaries and inter-service communication
```

**Benchmark:** [`benchmark/`](./benchmark/) shows a head-to-head comparison of a standard PR review vs. skill-router routing to two skills. The skill-router pipeline found ~47% more unique issues.

---

## Quality

Skills are evaluated with and without the skill active; the same model answers and judges. Evals auto-detect whatever provider you have — an Anthropic or OpenAI API key, any OpenAI-compatible endpoint, the Claude Code CLI, or Ollama — and `results.json` records which one produced the numbers. No provider is required; rerun on your own provider to compare scores on equal footing.

**Score gates:** pass rate ≥ 80% · delta ≥ 20pp — `skills eval` exits non-zero below 80%, and Platinum in `skills check` requires both. A lower baseline means more headroom for the skill to add value.

**Quality tiers:** `npx github:zzzhangjian/clean-code-skills check` grades every skill 🥉 Bronze → 🥈 Silver → 🥇 Gold → 💎 Platinum, and CI enforces Gold. Platinum adds the score gates above, on whatever provider the evals ran. Current status: **21 💎 Platinum · 1 🥇 Gold**.

<!-- quality-table-start -->
| Skill | Pass Rate | Baseline | Delta | Evals | Last Run |
|-------|-----------|----------|-------|-------|----------|
| animation-at-work | 96% | 64% | +32pp | 3 | 2026-03-28 |
| clean-code-reviewer | 91% | 59% | +33pp | 15 | 2026-03-28 |
| data-intensive-patterns | 91% | 62% | +29pp | 3 | 2026-03-28 |
| data-pipelines | 96% | 30% | +65pp | 3 | 2026-03-28 |
| design-patterns | 100% | 67% | +33pp | 3 | 2026-03-28 |
| domain-driven-design | 100% | 65% | +35pp | 3 | 2026-03-28 |
| effective-java | 92% | 67% | +25pp | 3 | 2026-03-28 |
| effective-kotlin | 100% | 56% | +44pp | 3 | 2026-03-28 |
| effective-python | 91% | 50% | +41pp | 3 | 2026-03-28 |
| effective-typescript | 93% | 27% | +67pp | 3 | 2026-03-28 |
| kotlin-in-action | 95% | 57% | +38pp | 3 | 2026-03-28 |
| lean-startup | 100% | 52% | +48pp | 3 | 2026-03-28 |
| microservices-patterns | 100% | 70% | +30pp | 3 | 2026-03-28 |
| programming-with-rust | 100% | 73% | +27pp | 3 | 2026-03-28 |
| refactoring-ui | 91% | 39% | +52pp | 3 | 2026-03-28 |
| rust-in-action | 94% | 63% | +31pp | 3 | 2026-03-28 |
| skill-router | 94% | 69% | +25pp | 3 | 2026-03-28 |
| spring-boot-in-action | 100% | 65% | +35pp | 3 | 2026-03-28 |
| storytelling-with-data | 100% | 100% | +0pp | 3 | 2026-03-28 |
| system-design-interview | 100% | 52% | +48pp | 3 | 2026-03-28 |
| using-asyncio-python | 91% | 67% | +24pp | 3 | 2026-03-28 |
| web-scraping-python | 96% | 38% | +58pp | 3 | 2026-03-28 |
<!-- quality-table-end -->

`storytelling-with-data` currently shows no measurable delta: the baseline model already satisfies every expectation, so its evals need harder prompts before the score means anything.

Run evals: `npx github:zzzhangjian/clean-code-skills eval <name>` — provider auto-detected (API key, OpenAI-compatible endpoint, Claude Code CLI, or Ollama)

---

## Repo structure

```
zzzhangjian/clean-code-skills/
├── skills/      22 book-grounded skills + SKILL.md capability guide (per-skill examples/references/evals)
├── agents/      8 autonomous reviewer agents
├── commands/    22 slash commands, one per skill
├── rules/       6 always-on language standards
├── hooks/       Claude Code UserPromptSubmit suggestion hook
├── benchmark/   skill-router vs. plain-review comparison
├── docs/        GitHub Pages landing page
└── bin/         CLI (skills.js)
```

---

## Trust & Transparency

### Community & Maintenance

- **Active development** — Regular updates with new skills and features
- **Clear versioning** — [Semantic Versioning](https://semver.org/) with detailed [CHANGELOG.md](./CHANGELOG.md)
- **Automated testing** — GitHub Actions CI/CD validates every commit
- **Open development** — All changes public; no surprises
- **Professional governance** — [Code of Conduct](./CODE_OF_CONDUCT.md) · [Security Policy](./SECURITY.md)

### Quality Assurance

- **Book-grounded** — Every skill extracts practices from a canonical programming book (not generic advice)
- **Evaluated** — Skills are tested with quantitative evals (pass rate, delta over baseline)
- **Quality-checked** — Every skill passes the 16-point Bronze→Gold checklist in CI; Platinum adds eval score gates (pass ≥ 80%, delta ≥ 20pp) that any provider can satisfy
- **Source accessible** — Full skill source visible; nothing hidden

### How We Stay Trustworthy

| Component | What we do |
|-----------|-----------|
| **Releases** | Tag every version; GitHub Releases with auto-generated notes |
| **Documentation** | Keep CHANGELOG.md, README, and examples current |
| **Security** | Private vulnerability reporting; 48-hour response SLA |
| **Community** | Respond to issues and PRs in good faith |
| **Dependencies** | Minimal; CLI has zero dependencies |

### Releases

This fork starts from upstream **v1.10.0** (2026-03-28). New versions will be tagged here — see [Releases](https://github.com/zzzhangjian/clean-code-skills/releases), with full lineage in [CHANGELOG.md](./CHANGELOG.md).

---

## Contributing

If you've read a book that belongs here, open a PR:

```bash
# 1. Scaffold a new skill
cp -r skills/clean-code-reviewer skills/your-book-name

# 2. Edit SKILL.md, examples/before.md, examples/after.md, evals/evals.json

# 3. Validate
npx github:zzzhangjian/clean-code-skills check your-book-name
```

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the full guide including how to add agents.

**Open requests** (tracked upstream, tagged `good first issue`): [The Pragmatic Programmer](https://github.com/booklib-ai/skills/issues/2) · [Clean Architecture](https://github.com/booklib-ai/skills/issues/3) · [A Philosophy of Software Design](https://github.com/booklib-ai/skills/issues/4) · [Accelerate](https://github.com/booklib-ai/skills/issues/8) · [more →](https://github.com/booklib-ai/skills/issues?q=is%3Aopen+label%3A%22good+first+issue%22)

---

## Credits & History

This project is a fork of [booklib-ai/skills](https://github.com/booklib-ai/skills) — the original open-source implementation of the books → AI agent skills concept. Upstream first published `@booklib/skills` v1.0.0 in February 2026 and grew it to 22 skills, 8 agents, profiles, and rules by v1.10.0 (March 2026).

All credit for the concept, the skill format, the CLI, and the original skill content goes to the upstream authors. This fork continues that work under the same MIT license; full lineage in [CHANGELOG.md](./CHANGELOG.md).

---

## License

MIT
