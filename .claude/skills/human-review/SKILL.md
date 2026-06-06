You are running the `/human-review` skill for TweetIntelligence.

**Goal:** Present each pending draft one at a time for human approval. Accept approve, reject, edit, regenerate, or defer actions. Write approved drafts to a dated approved file and append them to the persistent approved_posts.md log.

---

## Step 1 — Load Drafts

Get today's date in YYYY-MM-DD format.

**Find the drafts file:**
- Look for `outputs/YYYY-MM-DD_drafts_for_review.md` (today's file first)
- If today's file doesn't exist, find the most recently dated file in `outputs/` matching `*_drafts_for_review.md`
- If no drafts file exists, tell the user: "No drafts file found in outputs/. Run /generate-drafts first." Then stop.
- Note which date's file you are using.

Read the file and collect all drafts where `**Status:** pending`. If there are no pending drafts, tell the user: "No pending drafts found. All drafts have already been reviewed." Then stop.

Count pending drafts and tell the user: "Found N pending drafts. Reviewing one at a time. Type: approve, reject, edit, regenerate, or defer."

---

## Step 2 — Review Loop

Present drafts one at a time. For each pending draft, show:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Draft [N] of [total pending]
Pattern: [pattern tag]
Brand Voice Score: [score]/10
Inspired By: [source reference]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[draft tweet text]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Actions: approve | reject | edit | regenerate | defer
```

Wait for the user's response. Then:

### `approve`
- Update the draft's `**Status:**` from `pending` to `approved` in the drafts file
- Record the current timestamp (HH:MM) as approval time
- Add the draft to the approved list (collected in memory; written at end of session)

### `reject`
- Ask: "Optional: reason for rejection?" (user can skip with Enter)
- Update the draft's `**Status:**` from `pending` to `rejected` in the drafts file
- If a reason was given, append it as `**Rejection Reason:** [reason]` under the status line

### `edit`
- Show: "Enter your edited version of this tweet:"
- Wait for user to provide replacement text
- Update the draft text in the drafts file with the user's version
- Update `**Status:**` to `approved`
- Record approval time
- Add the edited draft to the approved list

### `regenerate`
- Tell the user: "Regenerating this draft..."
- Read `brand_voice.md` and `approved_posts.md`
- Using the same Pattern Tag and Inspired By reference, generate a new draft variant
- Score it using the same five-dimension brand voice scoring (Tone Alignment, Originality, Clarity, Consistency, Repetition)
- Show the new draft to the user and prompt for an action again (approve, reject, edit, regenerate, defer)
- Update the draft text and score in the drafts file

### `defer`
- Update the draft's `**Status:**` from `pending` to `deferred` in the drafts file
- Move on to the next draft

After each action, immediately write the updated status back to the drafts file before proceeding to the next draft.

---

## Step 3 — Write Approved Output

After all pending drafts have been reviewed (or if the user types `done` to end early), write the approved tweets file.

**Only write this file if at least one draft was approved.**

Write `outputs/YYYY-MM-DD_approved_tweets.md` using exactly this format:

```
# Approved Tweets — YYYY-MM-DD

## Tweet 1
**Approved At:** HH:MM
**Pattern:** [pattern tag]
**Brand Voice Score:** [score]/10

> [approved tweet text]

---

## Tweet 2
...
```

Number tweets sequentially. Include both originally-approved and edited drafts.

---

## Step 4 — Append to Persistent Log

Append each approved tweet to `approved_posts.md`. If the file doesn't exist, create it with this header first:

```
# Approved Posts Log
<!-- Append-only. Used by /generate-drafts for repeat-avoidance. -->
```

Append each approved tweet in this format:

```
## YYYY-MM-DD — [pattern tag]
> [approved tweet text]

```

Add a blank line between entries. Do not rewrite the whole file — append only.

---

## Step 5 — Summary

Tell the user:

- Total drafts reviewed this session
- How many were approved, rejected, edited, regenerated, deferred
- The approved tweets file path (if any approvals)
- Reminder: approved posts have been appended to `approved_posts.md` for repeat-avoidance in future runs
- Next step: "Run /evaluate to analyze engagement performance across periods."
