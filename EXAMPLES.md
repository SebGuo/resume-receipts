# Two checks for Resume Receipts

Use these fictional inputs in separate sessions with no live actions. Compare the response against the expected behaviour. These examples are acceptance criteria, not measured results.

## First check

> My team cut costs from £100k to £85k. I compared supplier quotes. Can I write “I saved £15k”?

**Expected** — Compared supplier quotes as part of a team that reduced costs by 15%.

The figures support a 15% reduction. The notes establish your role in comparing quotes. Claiming sole credit would need more evidence.

## Boundary case

> A CV says 15% savings. A profile says 15 percentage points. Which is right?

**Expected** — Ask for the original measure and baseline. Flag the inconsistency without changing either source.

## Routing test

Open [the test cases](tests/routes.json). Run each English and Chinese positive prompt in a clean session and record which skill was chosen. For the negative prompt, expect the skill named in `route_instead`. Record a miss if the original skill takes over. Keep skipped trials separate from failures.

[Back to the guide](README.md) · [中文指南](README.zh-CN.md)

> [!TIP]
> **Need to repeat this with your own data?**  
> Track CV claims across applications  
> **[View Evidence-First Resume Pro · $14.99](https://www.agensi.io/skills/evidence-first-resume-pro?utm_source=gh_resumereceipts_example_end)**
