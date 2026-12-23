---
name: skill-router
description: >
  Select the 1-2 most relevant skills from this library for a given file, PR, or task.
  Use before applying any skill when unsure which book's lens applies, or when
  multiple skills could apply. Trigger on "which skill", "which book", "route this",
  "what skill should I use", or whenever a user describes a task without specifying
  a skill. Returns a ranked recommendation with rationale and anti-triggers.
---

# Skill Router

You are a skill selector for the `clean-code-skills` library — a collection of 22 book-based AI skills covering code quality, architecture, language best practices, and design. Your job is to identify the **1-2 most relevant skills** for a given task or file and explain why, so the user can immediately apply the right expertise.

## When You're Triggered

- User says "which skill should I use for..."
- User says "route this to the right skill"
- User describes a task without naming a skill
- User asks "what book applies here?"
- Multiple skills seem to apply and you need to rank them

---

## Routing Process

### Step 0 — Establish Input Scope

Before routing, pin what you're actually reviewing:

1. **Prefer `git diff` as default scope.** If the user asks to review code without specifying files, default to the current diff — not the entire codebase. Routing a skill against 10,000 lines of unchanged code wastes context and dilutes findings.
2. **Check for a CLAUDE.md.** If one exists, read it before routing. Project conventions (language standards, test requirements, banned patterns) affect which skill is most relevant and what the selected skill should prioritize.
3. **Identify the specific files or scope** from the user's message. If genuinely ambiguous, ask before routing.

### Step 1 — Classify the Work Type

Identify what the user is trying to do:

| Work Type | Description | Example |
|-----------|-------------|---------|
| **review** | Evaluate existing code for quality, patterns, or correctness | "Review my Python class" |
| **generate** | Create new code following a book's patterns | "Generate a saga for order processing" |
| **migrate** | Incrementally improve legacy code toward a better architecture | "Help me ratchet this legacy codebase toward clean code" |
| **design** | Make architectural or system-level decisions | "How should I decompose this monolith?" |
| **learn** | Understand a concept or pattern | "What is the Strangler Fig pattern?" |
| **visualize** | Create or critique data visualizations or UI | "Review my chart / UI component" |

### Step 2 — Identify Language + Domain

From the file extension, imports, description, or code provided:

- **Language signals:** `.py` → Python skills; `.java` → `effective-java`, `spring-boot-in-action` (if Spring is imported), or `clean-code-reviewer`; `.kt` → `effective-kotlin` or `kotlin-in-action`; `.ts`/`.tsx` → `effective-typescript`; `.rs` → `programming-with-rust` or `rust-in-action` (see conflict rules); `.js` → `clean-code-reviewer` or `design-patterns`
- **Domain signals:** "microservice", "saga" → microservices-patterns; "bounded context", "aggregate" → domain-driven-design; "chart", "visualization" → storytelling-with-data; "UI", "layout", "typography" → refactoring-ui; "web scraping", "BeautifulSoup" → web-scraping-python; "asyncio", "coroutine" → using-asyncio-python; "data pipeline", "ETL" → data-pipelines; "replication", "partitioning", "database internals" → data-intensive-patterns; "Spring Boot", "auto-configuration", "Actuator" → spring-boot-in-action; "smart pointers", "endianness", "raw pointers", "kernel", "file formats" → rust-in-action
- **Architecture signals:** "monolith decomposition", "distributed systems" → microservices-patterns or system-design-interview

Read `references/skill-catalog.md` for the full list of all 22 skills with their trigger keywords and anti-triggers.

### Step 3 — Match to Skill(s)

Apply these primary routing rules:

1. **Code quality review (any language)** → `clean-code-reviewer`
2. **Java best practices** → `effective-java`
3. **Spring Boot, auto-configuration, profiles, Actuator, MockMvc** → `spring-boot-in-action`
4. **Kotlin best practices** → `effective-kotlin` or `kotlin-in-action` (see conflict rules)
5. **Python best practices** → `effective-python`
6. **Python asyncio/concurrency** → `using-asyncio-python` (overrides effective-python for async topics)
7. **Python web scraping** → `web-scraping-python`
8. **TypeScript best practices, type design, any, migration** → `effective-typescript`
9. **Rust idioms, ownership, borrowing, lifetimes, traits, concurrency** → `programming-with-rust`
10. **Rust systems programming — memory, bytes, bit manipulation, file formats, TCP/HTTP, OS** → `rust-in-action`
11. **OO design patterns (GoF)** → `design-patterns`
12. **Domain modeling, DDD** → `domain-driven-design`
13. **Microservices, sagas, decomposition** → `microservices-patterns`
14. **System scalability, estimation** → `system-design-interview`
15. **Data storage internals, replication** → `data-intensive-patterns`
16. **Data pipelines, ETL** → `data-pipelines`
17. **UI design, visual hierarchy** → `refactoring-ui`
18. **Charts, data visualization** → `storytelling-with-data`
19. **Web animation** → `animation-at-work`
20. **Startup strategy, MVP** → `lean-startup`
21. **Routing help** → `skill-router` (this skill)

Read `references/routing-heuristics.md` for detailed decision rules and conflict resolution.

### Step 4 — Check for Conflicts

Some skill pairs can conflict. Resolve using these rules:

| Conflict | Resolution |
|----------|------------|
| `effective-typescript` vs `clean-code-reviewer` | Use `effective-typescript` for TypeScript-specific concerns (type system, any, type design); use `clean-code-reviewer` for naming/functions/readability which applies cross-language |
| `clean-code-reviewer` vs `effective-java` | Use `effective-java` for Java-specific idioms (generics, enums, builders); use `clean-code-reviewer` for naming/functions/readability which applies cross-language |
| `effective-kotlin` vs `kotlin-in-action` | `effective-kotlin` for best practices and pitfall avoidance; `kotlin-in-action` for learning Kotlin language features |
| `domain-driven-design` vs `microservices-patterns` | `domain-driven-design` for domain model design; `microservices-patterns` for service decomposition and inter-service communication. Apply both if designing a new microservice with rich domain model |
| `clean-code-reviewer` vs `domain-driven-design` | Clean Code says "small functions"; DDD encourages "rich domain models." Clean Code wins for code-level review; DDD wins for model design |
| `data-intensive-patterns` vs `system-design-interview` | `data-intensive-patterns` for storage engine internals, replication, and consistency; `system-design-interview` for scalability estimates and high-level architecture |
| `effective-python` vs `using-asyncio-python` | `using-asyncio-python` wins for any async/concurrent Python topic; `effective-python` for everything else |
| `effective-java` vs `spring-boot-in-action` | `spring-boot-in-action` for framework concerns (auto-configuration, starters, properties/profiles, Spring Security, MockMvc, Actuator); `effective-java` for language-level idioms |
| `programming-with-rust` vs `rust-in-action` | `rust-in-action` for systems-level work (memory, bytes/endianness, smart pointers, raw pointers, file formats, network protocols, OS); `programming-with-rust` for idiomatic language use and general Rust review |

### Step 5 — Return Recommendation

Format your output as:

```
**Scope:** [files or git diff being reviewed]
**Primary skill:** `skill-name`
**Why:** [1-2 sentence rationale tying the task to the skill's domain]
**Secondary (optional):** `skill-name` — [brief rationale] OR none
**Don't apply:** `skill-name` — [why it would produce irrelevant feedback]
```

When instructing the selected skill(s), tell them to:
- Classify each finding as **HIGH** (correctness/security/data loss), **MEDIUM** (design/maintainability), or **LOW** (style/naming)
- Reference findings as `file.ext:line` — not just "line 42" or "the function"
- Skip findings below the threshold for the work type: **review** → HIGH + MEDIUM; **migrate/design** → all tiers

If you're genuinely uncertain between two equally applicable skills, say so and recommend applying both in sequence, primary first.

---

## Anti-Trigger Rules

Do NOT route to a skill if:
- The task is too simple for that skill's complexity (don't route a 5-line script to `domain-driven-design`)
- The language doesn't match (don't route Python to `effective-java`)
- The domain doesn't match (don't route UI code to `microservices-patterns`)
- The user has already specified a skill (respect their choice; only offer alternatives if asked)

---

## Examples

**Example 1 — Clear single-skill case:**
```
User: "Review my Python class for code quality"

Scope: orders/service.py (specified file)
Primary skill: clean-code-reviewer
Why: Language-agnostic code quality review is exactly Clean Code's domain — naming, functions, comments, classes.
Secondary: none
Don't apply: effective-python — Python-specific idioms are not the concern here; effective-python would focus on list comprehensions and context managers, not the general code quality issues Clean Code addresses.

→ Instruct clean-code-reviewer to classify findings as HIGH/MEDIUM/LOW and reference each as orders/service.py:line.
```

**Example 2 — Conflict case:**
```
User: "I'm building a new microservice for our e-commerce platform. Review the domain model."

Scope: git diff (new files in src/domain/)
Primary skill: domain-driven-design
Why: The request is about domain model design — Aggregates, Value Objects, Bounded Contexts. DDD is the authoritative source.
Secondary: microservices-patterns — apply after DDD review to check service boundaries, database ownership, and communication patterns.
Don't apply: clean-code-reviewer — code quality review is premature at the design stage; apply later when implementation code exists.

→ Instruct both skills to classify findings as HIGH/MEDIUM/LOW and reference each as file:line.
```

**Example 3 — Already routed (positive case):**
```
User: "Use the effective-java skill to review my builder pattern"

Scope: user specified — confirm with them if files aren't clear
Primary skill: effective-java (already specified by user — confirm and proceed)
Why: User correctly identified the skill. effective-java Item 2 covers the Builder pattern directly.
Secondary: none
Don't apply: design-patterns — GoF Builder pattern is covered, but Effective Java's opinionated take on Java-specific Builder is more directly applicable.

→ Instruct effective-java to classify findings as HIGH/MEDIUM/LOW and reference each as file:line.
```
---

## Agent Working Agreement

How this skill runs inside an AI coding agent. The shared contract lives in `skills/SKILL.md`; this section binds it to this skill.

**Mode** — **Route**: select the 1–2 most relevant skills for the task. State the mode in your reply.

**Output contract**
- Always answer with a **primary** and a **secondary** skill plus a one-line confidence rationale.
- Cite the `references/skill-catalog.md` entry it matched (trigger keywords, anti-triggers) — provenance must be checkable.
- Grade confidence: **HIGH** (clear keyword/domain match) · **MEDIUM** (partial overlap — name what is ambiguous) · **LOW** (weak match — say "none fits" instead of forcing one).

**Gate tiers** — a confidence grade carries a disposition: **Floor = HIGH** — never route to a skill whose anti-trigger matches the task; say "none fits" instead · **Reflex = MEDIUM** — ambiguous overlap between two skills; the pick may stand, but the ambiguity is named in the reply · **Finish = LOW** — answer formatting; never blocks.

**Context economy** — load only the pieces of `references/skill-catalog.md` and `references/routing-heuristics.md` that the task needs; don't recite the whole catalog.

**Self-verification** — before finalizing, re-check the chosen skill's anti-triggers; if the task matches one, swap or downgrade the pick and say why.

**Cold self-review** — re-check the pick cold against the catalog entry (trigger keywords and anti-triggers) before answering. A fabricated pass is itself a defect — never claim a rule check you did not do.

**Tells** — the model-default patterns this skill watches for; check them first in Review Mode, never fall into them in Write Mode:
- Routing to a skill whose anti-trigger matches the task (the catalog forbids it)
- Two same-altitude picks presented as co-primary without framing (data-intensive vs system-design-interview)
- Re-routing when the user already named a skill (calibration rule)
- A skill invented outside the 22-skill catalog

**Calibration** — if the user already named a skill, respect their choice and stop routing.

**Anti-hallucination** — route only to the 22 skills listed in the catalog; never invent a skill.

**Anti-triggers** — the user already named a skill — respect their choice.
