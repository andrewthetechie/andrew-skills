# Rewrite examples

Read this file when doing an explicit rewrite or calibrating borderline structural tells. Each example applies both controlled English and the unslop pass.

## Inflated contrasts (`not X, but Y`)

Before:

```text
This does not mean every choice is equal. It means no outside system confirms the right choice. The options come from the selected item, no guessing.
```

After:

```text
The choices differ, but no outside system confirms which choice is right. The selected item supplies the options, so the user does not guess.
```

## One-line closers and dramatic fragments

Before:

```text
Caching cuts repeat work.

That is the real win.

Then the scheduler arrived. No aesthetic prior. No nostalgia for legacy queues. The old rules were gone.
```

After:

```text
Caching cuts repeat work.

The new scheduler ignores legacy queue ordering, so the old rules no longer apply.
```

## Staged run-ups and fake depth

Before:

```text
Let's dive into build caching. Honestly? The hard part is dependencies. At its core, what really matters is cache invalidation.
```

After:

```text
Dependencies cause most build delays, and cache invalidation controls whether builds reuse prior artifacts.
```

## Arguing with no one

Before:

```text
This isn't mainly about uptime. A tempting approach would be to rotate session tokens by restarting the auth service on a cron job, but that would drop active sessions. Rotation happens in place, and clients refresh transparently.
```

After:

```text
The auth service rotates session tokens in place every 24 hours, and clients refresh tokens without dropping sessions.
```

## Forced triads and repeated openings

Before:

```text
The service checks the header. The service validates the token. The service logs the result. Teams get speed, reliability, and clarity.
```

After:

```text
The service checks the header and token, then logs the result.
```

## Inflated significance, sales language, and shallow `-ing` tails

Before:

```text
The Statistical Institute of Catalonia was officially established in 1989, marking a pivotal moment in regional statistics and underscoring Spain's commitment to modern governance. The robust, seamless portal serves as a testament to open data.
```

After:

```text
Spain established the Statistical Institute of Catalonia in 1989 as part of administrative decentralization. The portal publishes regional statistics as open data.
```

## Document self-narration

Before:

```text
This function was added to replace the previous loop that caused O(n^2) scans. The table below compares the two implementations.
```

After:

```text
This function uses a hash map for O(1) lookups instead of an O(n^2) scan.
```

## Wrong reader (thread reply)

Before:

```text
Yeah, you're right, this works around the issue rather than fixing it. The real fix is in `MergeService`: when we move a child under a new parent, it should update `pipeline_id` with `parent_id`. I checked QA: 123 past merges, 6 rows wrong. Since `MergeService` is shared, I'd rather open a separate ticket than widen this PR.
```

After:

```text
Agreed, this is a workaround. I want to keep this PR account-specific and open a separate ticket for the `MergeService` fix and backfill.

`MergeService` is shared across accounts, so fixing it here requires auditing every account's merge flow.
```

## Repeated heading sentence

Before:

```markdown
## Performance

Speed matters.

Slow pages increase user drop-off.
```

After:

```markdown
## Performance

Slow pages increase user drop-off.
```

## Informal register (no change)

Input and output are the same:

```text
ordered the large, got the small. tried restarting the app, still charged me twice. disgusting. Worst. Service. Ever.
```

The text has no chatbot residue and no two unrelated tells, so it stays unchanged.

