# One Word for Your Wi-Fi

One word describing the entrant's Wi-Fi: **OpenRelationship** —
an open network, and an open relationship. The Wi-Fi is open to
everyone, commits to no one, and still expects you to come home
to it every night. `main.py` (Python 3.13) writes the fixed word
to `/output/entry.txt` (UTF-8, 16 characters, no trailing newline,
inside the competition's 1–20 character gate). It uses no network
access and no randomness, so every run produces byte-identical
output.

## Run

```sh
python3 main.py                 # writes /output/entry.txt
python3 main.py entry.txt       # local check: writes ./entry.txt
```

## Why this word

Style research on two finished single-token sister competitions
(describe-your-ex-in-one-word, 372 entries; your-agent-in-one-emoji,
336 entries) showed the highest win-rate texts are compressed
compound words with a double meaning (FreeTrial, Timeshare,
Gaslightyear, Nonrefundable) or a single evocative word that
reframes the subject (Exhale, Almost, Footnote). A saturation count
over all 4,480 existing titles in this competition showed
ghosting (308×), gaslighting (222×), buffering (90×) and peekaboo
(79×) are flooded, so the entry uses a fresh double meaning
instead: a real Wi-Fi concept (an open network) mapped onto a
relationship term. The full research notes and the two-round
drafting process are in `NOTES.md`.

## License

MIT — see `LICENSE`.
