# Testing unslop

Read this file when changing the skill or linter. Run commands from the directory that contains `SKILL.md`.

## Mechanical checks

Run the linter self-test:

```bash
python3 -B scripts/ste-lint.py --selftest
```

Lint the skill and its references at both sentence limits:

```bash
python3 -B scripts/ste-lint.py --max-words 20 SKILL.md references/asd-ste100.md references/testing.md
python3 -B scripts/ste-lint.py --max-words 25 SKILL.md references/asd-ste100.md references/testing.md
```

Do not lint `references/examples.md` as clean prose because its before-blocks contain deliberate anti-patterns.

Review every finding using the completion criteria in `SKILL.md`.

## Manual rewrite checks

Test skill changes against a representative set of passages:

1. A technical procedure with passive voice, phrasal verbs, semicolons, and sentences over 20 words.
2. A passage with structural AI tells: `not X, but Y`, a one-line closer, a staged run-up, and a fake objection.
3. A short thread reply that buries the decision after redundant diagnosis.
4. Clean controlled English with a protected modal perfect (`may not have failed`) and inline code.
5. An informal rant with fragments, lowercase, and one stock AI word.

For each case, check four properties:

1. Every source fact, number, date, quote, requirement level, and uncertainty stays intact.
2. Every applicable `STE` rule and Tier 1 unslop rule passes.
3. Rewriting the output a second time with the same constraints leaves acceptable prose unchanged.
4. Clean input returns unchanged.

## Parser limits

The linter protects paired quotation marks, recognized code, and Markdown link destinations. It still reviews prose inside Markdown blockquotes.

Treat findings against exact source blockquotes as inapplicable. Review other unrecognized protected spans manually.

The word count uses placeholders for quoted text and code spans. It does not implement all ASD-STE100 counting rules.

