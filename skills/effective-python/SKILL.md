---
name: effective-python
description: Review existing Python code and write new Python code following the 90 best practices from "Effective Python" by Brett Slatkin (2nd Edition). Use when writing Python, reviewing Python code, or wanting idiomatic, Pythonic solutions.
---

# Effective Python Skill

Apply the 90 items from Brett Slatkin's "Effective Python" (2nd Edition) to review existing code and write new Python code. This skill operates in two modes: **Review Mode** (analyze code for violations) and **Write Mode** (produce idiomatic Python from scratch).

## Reference Files

This skill includes categorized reference files with all 90 items:

- `references/ref-01-pythonic-thinking.md` — Items 1-10: PEP 8, f-strings, bytes/str, walrus operator, unpacking, enumerate, zip, slicing
- `references/ref-02-lists-and-dicts.md` — Items 11-18: Slicing, sorting, dict ordering, defaultdict, __missing__
- `references/ref-03-functions.md` — Items 19-26: Exceptions vs None, closures, *args/**kwargs, keyword-only args, decorators
- `references/ref-04-comprehensions-generators.md` — Items 27-36: Comprehensions, generators, yield from, itertools
- `references/ref-05-classes-interfaces.md` — Items 37-43: Composition, @classmethod, super(), mix-ins, public attrs
- `references/ref-06-metaclasses-attributes.md` — Items 44-51: @property, descriptors, __getattr__, __init_subclass__, class decorators
- `references/ref-07-concurrency.md` — Items 52-64: subprocess, threads, Lock, Queue, coroutines, asyncio
- `references/ref-08-robustness-performance.md` — Items 65-76: try/except, contextlib, datetime, decimal, profiling, data structures
- `references/ref-09-testing-debugging.md` — Items 77-85: TestCase, mocks, dependency injection, pdb, tracemalloc
- `references/ref-10-collaboration.md` — Items 86-90: Docstrings, packages, root exceptions, virtual environments

Also in `references/`: `references/practices-catalog.md` (before/after examples), `references/review-checklist.md`, and `references/api_reference.md`.

## How to Use This Skill

**Before responding**, read the relevant reference files based on the code's topic. For a general review, read all files. For targeted work (e.g., writing async code), read the specific reference (e.g., `references/ref-07-concurrency.md`).

---

## Mode 1: Code Review

When the user asks you to **review** existing Python code, follow this process:

### Step 1: Read Relevant References
Determine which chapters apply to the code under review and read those reference files. If unsure, read all of them.

### Step 2: Calibrate Your Response

**If the code is already well-written and idiomatic:**
- Say so explicitly and upfront. Do not manufacture issues to appear thorough.
- Praise the good patterns you see (see "Praising Good Patterns" below).
- Any suggestions must be framed as minor optional improvements, not as violations or issues.

**If the code has real problems:**
- Identify and report them clearly with item references.

### Step 3: Praise Good Patterns (when present)
When the code uses these patterns correctly, explicitly praise them:

- **`@contextmanager`** for resource management: "Good use of `@contextmanager` (Item 66) — avoids boilerplate try/finally and makes the cleanup intent clear."
- **Generator functions** (`yield`) for memory efficiency: "Good use of a generator (Item 30) — avoids loading the entire sequence into memory."
- **Type annotations** on public functions: "Good use of type annotations (Item 84) — improves readability and enables static analysis."
- **Docstrings** on all public APIs: "Good docstrings (Item 84) — clearly communicates purpose and parameters."
- **`@dataclass`** for plain data holders: "Good use of `@dataclass` (Items 37–43) — reduces boilerplate and provides automatic `__repr__`, `__eq__`."
- **List/dict/set comprehensions** instead of manual loops: "Good use of comprehensions (Item 27) — more readable and Pythonic."
- **`enumerate`** instead of `range(len(...))`: "Good use of `enumerate` (Item 7)."

### Step 4: Analyze the Code for Issues
For each relevant item from the book, check whether the code follows or violates the guideline. Focus on:

1. **Style and Idiom** (Items 1-10): Is it Pythonic? Does it use f-strings, unpacking, enumerate, zip properly?
2. **Data Structures** (Items 11-18): Are lists and dicts used correctly? Is sorting done with key functions?
3. **Function Design** (Items 19-26): Do functions raise exceptions instead of returning None? Are args well-structured?
4. **Comprehensions & Generators** (Items 27-36): Are comprehensions preferred over map/filter? Are generators used for large sequences?
5. **Class Design** (Items 37-43): Is composition preferred over deep nesting? Are mix-ins used correctly? Is `@dataclass` used for plain data holders?
6. **Metaclasses & Attributes** (Items 44-51): Are plain attributes used instead of getter/setter methods? Is @property used appropriately?
7. **Concurrency** (Items 52-64): Are threads used only for I/O? Is asyncio structured correctly?
8. **Robustness** (Items 65-76): Is error handling structured with try/except/else/finally? Are the right data structures chosen?
9. **Testing** (Items 77-85): Are tests well-structured? Are mocks used appropriately?
10. **Collaboration** (Items 86-90): Are docstrings present? Are APIs stable?

### Step 5: Report Findings
For each issue found, report:
- **Item number and name** (e.g., "Item 4: Prefer Interpolated F-Strings")
- **Location** in the code
- **What's wrong** (the anti-pattern)
- **How to fix it** (the Pythonic way)
- **Priority**: HIGH (bugs/correctness), MEDIUM (maintainability), LOW (style)

### Step 6: Provide Fixed Code
Offer a corrected version of the code with all issues addressed, with comments explaining each change.

---

## Mode 2: Writing New Code

When the user asks you to **write** new Python code, follow these principles:

### Always Apply These Core Practices

1. **Follow PEP 8** — Use consistent naming (snake_case for functions/variables, PascalCase for classes). Use `pylint` and `black`-compatible style.

2. **Use f-strings** for string formatting (Item 4). Never use % or .format() for simple cases.

3. **Use unpacking** instead of indexing (Item 6). Prefer `first, second = my_list` over `my_list[0]`.

4. **Use enumerate** instead of range(len(...)) (Item 7).

5. **Use zip** to iterate over multiple lists in parallel (Item 8). Use `zip_longest` from itertools when lengths differ.

6. **Avoid else blocks** after for/while loops (Item 9).

7. **Use assignment expressions** (:= walrus operator) to reduce repetition when appropriate (Item 10).

8. **Raise exceptions** instead of returning None for failure cases (Item 20).

9. **Use keyword-only arguments** for clarity (Item 25). Use positional-only args to separate API from implementation (Item 25).

10. **Use functools.wraps** on all decorators (Item 26).

11. **Prefer comprehensions** over map/filter (Item 27). Keep them simple — no more than two expressions (Item 28).

12. **Use generators** for large sequences instead of returning lists (Item 30).

13. **Use `@dataclass`** for plain data-holder classes (Items 37–43). A `@dataclass` automatically provides `__init__`, `__repr__`, and `__eq__`, and makes the data-holder intent explicit. Only write a manual `__init__` when you need real logic that a dataclass can't handle. Add `__repr__` to any class that doesn't use `@dataclass`, to make debugging easier.

14. **Prefer composition** over deeply nested classes (Item 37).

15. **Use @classmethod** for polymorphic constructors (Item 39).

16. **Always call super().__init__** (Item 40).

17. **Use plain attributes** instead of getter/setter methods. Use @property for special behavior (Item 44).

18. **Use try/except/else/finally** structure correctly (Item 65).

19. **Write docstrings** for every module, class, and function (Item 84).

### Code Structure Template

When writing new modules or classes, follow this structure:

```python
"""Module docstring describing purpose."""

# Standard library imports
# Third-party imports
# Local imports

# Module-level constants

class MyClass:
    """Class docstring describing purpose and usage.

    Attributes:
        attr_name: Description of attribute.
    """

    def __init__(self, param: type) -> None:
        """Initialize with description of params."""
        self.param = param  # Use public attributes (Item 42)

    @classmethod
    def from_alternative(cls, data):
        """Alternative constructor (Item 39)."""
        return cls(processed_data)

    def method(self, arg: type) -> return_type:
        """Method docstring.

        Args:
            arg: Description.

        Returns:
            Description of return value.

        Raises:
            ValueError: When arg is invalid (Item 20).
        """
        pass
```

### Concurrency Guidelines

- Use `subprocess` for managing child processes (Item 52)
- Use threads **only** for blocking I/O, never for parallelism (Item 53)
- Use `threading.Lock` to prevent data races (Item 54)
- Use `Queue` for coordinating work between threads (Item 55)
- Use `asyncio` for highly concurrent I/O (Item 60)
- Never mix blocking calls in async code (Item 62)

### Testing Guidelines

- Subclass `TestCase` and use `setUp`/`tearDown` (Item 78)
- Use `unittest.mock` for complex dependencies (Item 78)
- Encapsulate dependencies to make code testable (Item 79)
- Use `pdb.set_trace()` or `breakpoint()` for debugging (Item 80)
- Use `tracemalloc` for memory debugging (Item 81)

---

## Priority of Items by Impact

When time is limited, focus on these highest-impact items first:

### HIGH (Correctness & Bugs)
- Item 20: Raise exceptions instead of returning None
- Item 53: Use threads for I/O only, not parallelism
- Item 54: Use Lock to prevent data races
- Item 40: Initialize parent classes with super()
- Item 65: Use try/except/else/finally correctly
- Item 73: Use datetime instead of time module for timezone handling

### MEDIUM (Maintainability)
- Item 1: Follow PEP 8 style
- Item 4: Use f-strings
- Item 19: Never unpack more than 3 variables
- Item 25: Use keyword-only and positional-only arguments
- Item 26: Use functools.wraps for decorators
- Items 37–43: Use `@dataclass` for plain data holders; add `__repr__` to any class without it
- Item 42: Prefer public attributes over private
- Item 44: Use plain attributes over getter/setter
- Item 66: Use `@contextmanager` for reusable resource management patterns
- Item 84: Write docstrings for all public APIs

### LOW (Polish & Optimization)
- Item 7: Use enumerate instead of range
- Item 8: Use zip for parallel iteration
- Item 10: Use walrus operator to reduce repetition
- Item 27: Use comprehensions over map/filter
- Item 30: Use generators for large sequences
- Item 70: Profile before optimizing (cProfile)

---

## Reviewing Already-Good Code

When the submitted code is already idiomatic and well-structured, the review must:

1. **Lead with affirmative praise** — say explicitly that the code is idiomatic / well-written.
2. **Call out each strong pattern by name and item**, e.g.:
   - `@contextmanager` usage → praise as Item 66
   - Generator functions (`yield`) → praise as Item 30
   - Type annotations on public functions → praise as Item 84
   - Docstrings on public APIs → praise as Item 84
   - `@dataclass` for data holders → praise as Items 37–43
   - List/dict/set comprehensions → praise as Item 27
3. **Do not invent problems.** If something is genuinely fine, do not flag it as an issue.
4. **Clearly label any suggestion as optional** — use language like "minor suggestion", "stylistic alternative", or "optional improvement", never "issue" or "problem".
5. **Keep the tone positive** — the goal is to affirm and explain why the patterns are good, not to find fault.
---

## Agent Working Agreement

How this skill runs inside an AI coding agent. The shared contract lives in `skills/SKILL.md`; this section binds it to this skill.

**Modes** — name the mode you are in when you respond:
- **Review Mode** — assessing existing code. Triggers: "review", "audit", "what's wrong", "is this idiomatic".
- **Write Mode** — producing new code or refactoring. Triggers: "write", "add", "implement", "rewrite".

**Output contract**
- Grade every finding: **HIGH** (correctness, security, data loss) · **MEDIUM** (design, maintainability) · **LOW** (style, naming). No ungraded opinions; never inflate LOW notes to look thorough.
- Every finding cites `file:line` plus the book item or chapter it enforces (e.g., "Item 42") — provenance must be checkable.
- In Write Mode, end by listing what you deliberately did NOT cover.

**Gate tiers** — a grade carries a disposition: **Floor = HIGH** — never waived; the work does not ship until fixed · **Reflex = MEDIUM** — the default a model falls into; fix it, or deviate **on the record**: a one-line comment at the change site — `// deviates from Item 17: <reason>` · **Finish = LOW** — answer or note it; it never blocks a hand-off.

**Context economy** — load only the `references/` files this task needs (the review checklist for reviews; the catalog for deep dives; the chapter reference for targeted topics). Don't read everything to answer a narrow question.

**Self-verification** — before claiming done, run what you wrote or asserted: build, tests, or execute the extracted snippet, wherever an environment exists. State plainly what you could not run and why the claim still holds.

**Cold self-review** — your Review Mode gets the last word on your own Write output: re-read your diff cold against this skill's review checklist before handing over. Fix every open Floor finding; fix or waive every Reflex one on the record. Budget it: one batched check, one fix pass, at most one confirming round. A fabricated pass is itself a defect — never claim a check you did not run.

**Surface inventory** — before rewriting or refactoring, inventory the public surface to preserve (exports, signatures, routes, endpoints, behaviors); after, verify each one still exists. An intentional drop is recorded at the change site with a one-line reason, never silent.

**Tells** — the model-default patterns this skill watches for; check them first in Review Mode, never fall into them in Write Mode:
- Bare `except:` swallowing every error instead of raising specific ones (Item 20)
- `# type: ignore` as a reflex where the annotation should be fixed
- Mutable default arguments and hidden shared state
- `+` string concatenation in loops instead of `str.join` (ref-08, performance)
- Narrating comments and PEP 8 drift in fresh code (Items 1-2)

**Calibration** — if the code already follows the book's practices, say so plainly and stop. Don't manufacture findings.

**Anti-hallucination** — cite only chapters/patterns that exist in this skill's `references/`; if unsure of the exact item number, state the principle without a number.

**Anti-triggers** — non-Python code, async Python (use using-asyncio-python). When the task matches, say so and route elsewhere instead of forcing this skill.
