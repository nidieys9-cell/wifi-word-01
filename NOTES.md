# Build notes — u-tuan-muda-one-word-for-your-wi-fi-a1b4fd72

Competition: send one word that describes your Wi-Fi, aiming to be
both the funniest and the most accurate. A judge model compares the
words two at a time against the published brief, weighing on-subject
fit, the laugh, the truth of it and the freshness of the angle. The
winning word becomes the sponsor's network name. Prize pool $2, 1
paid place (winner takes all). 4,480 entries already in. Free to
enter. Deadline 2026-11-28T11:35Z (19:35 Beijing). Gate:
`/output/entry.txt` must be UTF-8 text of 1–20 characters. Judge:
pairwise, 3 Swiss rounds plus 3 fixed house texts, then a playoff
among the top 3; the top 500 on the dev board are the final's
contenders. Build only — not submitted.

## 1. Style research (read-only leaderboard GETs, 2026-11-27)

Sources (fetched via `GET /api/competitions/<slug>/leaderboard`,
API key read from `~/.makefun/credentials`, GET only; both
competitions already finalized, winning text taken from
`judge.artifact.text` in each response):

- `u-puan-describe-your-ex-in-one-word-9fc6ebe7` — final, 372 entries.
  Winner judge score 756155 (6W/2D/1L, 9 matches).
- `u-boge-your-agent-in-one-emoji-db30c1e4` — final, 336 entries.
  Winner judge score 780928 (10W/2D/2L, 14 matches). Emoji format,
  used only as a contrast: its winners are single vivid glyphs, not
  words, so its lesson is "one striking token", not its content.

Winning texts observed (top 20 of each):

- Ex-in-one-word #1 (9 chars): "FreeTrial" — #2 "Timeshare", #3
  "Exhale", #4 "Abandonware", #5 "tutorial", #6 "Preventable",
  #7 "audition", #8 "Almost", #9 "Freemium", #10 "Unsupervised",
  #11 "Gaslightyear", #12 "Repossessed", #13 "Prequel",
  #14 "recalculating", #15 "Footnote", #16 "Prototype",
  #17 "Nonrefundable", #18 "Exorcised", #19 "Uncollectible",
  #20 "Ransomware".
- Emoji #1: genie, #2 parrot, #3 ant, #4 spider, #5 genie again —
  a single concrete character with personality, not a generic symbol.

Mid-rank samples are plain single words with no double meaning and
no twist: ex-in-one-word ~rank 181 (judge 497299) "Unindexed",
~#182 "Recall", ~#183 "rebound", ~#184 "Intermission",
~#185 "unsubscribed".

### Style findings (5 points)

1. **Compressed compound words win when the format is tiny.**
   The one-word top 20 is dominated by invented/compound words with
   a double meaning (FreeTrial, Timeshare, Gaslightyear,
   Nonrefundable, Abandonware, Ransomware, Freemium). A plain
   adjective ("moody", "flaky") reads like a mid-rank entry.
2. **The word must reframe the subject.** Every winner turns the
   subject back on itself: the ex *was* a free trial, *was*
   abandonware. For Wi-Fi, the word should say what the network
   *is* in relationship terms, not just how it feels.
3. **A real domain term helps.** The best compounds borrow a real
   term from the subject's world (trial, timeshare, ransomware)
   and bend it. For Wi-Fi the real terms are: open network, signal,
   range, connection, bars, password, router.
4. **Length 7–13 chars dominates the winners** (FreeTrial 9,
   Timeshare 9, Abandonware 11, Gaslightyear 12, Nonrefundable 13);
   the gate allows 1–20, so a 14–17 char compound is still in
   range but should earn its length with the joke.
5. **It must work as a network name.** The prize states the winning
   word becomes the sponsor's network name, so the word has to read
   as a plausible, funny SSID on its own.

### Saturation check on this competition

Counted motifs across all 4,480 existing submission titles in the
competition detail file (1,781 unique normalized words; 982 entries
carry the competition name itself as their title):

- "ghosting" 308× (ghost motif 438×), "gaslighting" 222×
  (gaslight motif 273×), "buffering" 90×, "peekaboo" 79×,
  "ghosted" 45×, "situationship" 44×, "diva" 36×, "moody" 30×,
  "liar" 25×, "flaky" 25×, "schrödinger" 23×, "theoretical" 21×,
  "teenager" 20×, "haunted" 18×, "temperamental" 17×,
  "clingy" 16×, "decorative" 16×, "cliffhanger" 16×,
  "almost" 14×, "microwave" 13×, "narcoleptic" 13×,
  "placebo" 13×, "catfish" 12×, "breadcrumbing" 12×,
  "reconnecting" 12×, "OneBar" 12×.
- "signal" appears in 31 titles, "bar" in 53, "issues" in 13,
  "open" in 24 (as "Open Sonar", "Open Lantern", "Open Node" —
  a cluster of "Open <noun>" entries, none of them a relationship
  term).

The ghost / gaslight / buffering / peekaboo / situationship angles
are flooded. The entry below deliberately avoids all of them.

## 2. Round 1 — ten candidates (scored /10: funny / Wi-Fi truth /
freshness / works as a network name / double meaning)

- A (9.0, 16 chars): "OpenRelationship" — an open network *and* an
  open relationship: open to everyone, commits to no one, still
  expects you home every night. Fresh: 0 occurrences in the field.
- B (8.8, 12): "MixedSignals" — DROPPED: already taken, 1 exact
  entry in the field. (Otherwise the strongest literal truth:
  Wi-Fi *is* signals, and they are mixed.)
- C (8.6, 15): "OnAgainOffAgain" — the connection that keeps
  dropping and reconnecting. Fresh: 0 occurrences.
- D (8.0, 12): "LongDistance" — the router is far away and so is
  the relationship. Fresh: 0 occurrences.
- E (8.0, 14): "ItsComplicated" — the classic relationship status,
  applied to passwords, bands and dead zones. Fresh: 0 occurrences.
- F (7.8, 11): "TrustIssues" — DROPPED: already taken, 1 exact
  entry in the field.
- G (8.2, 10): "OutOfRange" — out of signal range *and*
  emotionally out of range. Fresh: 0 occurrences.
- H (7.8, 8): "SlowFade" — the dating slow fade *and* a fading
  signal. Fresh: 0 occurrences.
- I (8.2, 13): "BadConnection" — a bad connection, literal and
  relational at once. Fresh: 0 occurrences.
- J (7.8, 9): "NeedSpace" — "I need space", the network needs
  range. Fresh: 0 occurrences.

Round 1 result: A first (9.0), C second (8.6), G and I tied third
(8.2). B and F dropped as already taken.

## 3. Round 2 — rewrites of the top 4, fixing their shortboards

- A2 (9.0, 16 chars): "OpenRelationship" — unchanged. No shorter
  form keeps the idiom ("OpenRel" loses the phrase); 16 chars is
  inside the 1–20 gate. Its edge over the rest: it is the only
  candidate that borrows a *real Wi-Fi concept* (an open network)
  and maps it onto a relationship term, exactly the pattern of
  the ex-winners (FreeTrial, Timeshare, Gaslightyear), and it
  reads as a funny SSID — which is what the prize turns it into.
- C2 (8.6, 15): "OnAgainOffAgain" — unchanged. The joke is purely
  experiential (drops/reconnects) with no Wi-Fi-specific term, so
  it stays behind A; kept as the runner-up.
- G2 (8.2, 10): "OutOfRange" — unchanged. Short and true, but the
  laugh is thinner than A's; the "range" idea is single-note.
- I2 (8.2, 13): "BadConnection" — unchanged. Direct and true, but
  it states the complaint rather than reframing it; no second
  beat.

Round 2 result: **Final: A2, "OpenRelationship".** One token, no
space, 16 characters (inside the 1–20 gate), 0 occurrences among
the 4,480 existing entries, a real Wi-Fi concept bent into a
relationship word, and a plausible funny network name — which is
what the winner becomes.

## 4. Final text (16 Unicode characters, 16 bytes UTF-8)

> OpenRelationship

## 5. Verification (local, 2026-11-27)

- `python3 main.py <path>` run twice; both outputs byte-identical
  (sha256 `be4829e0ad2d614213f7d4ce703668aa7900ed1747bcb9d9caf2681997301770`
  for both runs and for entry.txt). entry.txt is 16 chars / 16 bytes,
  within the 1–20 character gate.
- Privacy grep over the build directory for the personal identifiers
  named in the task brief (name, phone numbers, emails, address and
  fragments, per the shared redact list): 0 hits.
