# Contrast background surfaces 2026-12-28 23:57 CST (local only, clone-hackathon)

Scope: red-team leftover from evidence/red-team-20261228-2210.md —
"danger/success contrast ratios state no background surface". No
registration, submission, push, spend, post, or board sync. Blind score
stays 76/100 (pre-fix, 19:06); no new score claimed. Not a repeat of
the 23:07 list.moved fix.

## Defect

The worked specimen stated danger `#B42318` (6.57:1) and success
`#067647` (5.69:1) with no surface named. Those numbers are ambiguous:
contrast is symmetric, so 6.57:1 is both danger text on white and white
text on a danger fill — a judge cannot tell which pairing is meant, nor
whether the colours still clear the proposal's own 4.5:1 text floor on
the board background `#F6F7F9` where toasts/badges may actually sit.
Muted `#475569` likewise named only white; accent named only "with
white text".

## Recomputed locally (WCAG relative luminance, this round)

| pair | ratio |
|---|---|
| danger `#B42318` text on white card `#FFFFFF` | 6.57:1 |
| danger text on board `#F6F7F9` | 6.13:1 |
| white text on danger fill | 6.57:1 |
| success `#067647` text on white card | 5.69:1 |
| success text on board `#F6F7F9` | 5.31:1 |
| white text on success fill | 5.69:1 |
| muted `#475569` on white / on board | 7.58:1 / 7.07:1 |
| white on accent `#1D4ED8` | 6.70:1 |
| ink `#1B2430` on white / on board (unchanged, re-verified) | 15.65:1 / 14.60:1 |

Every approved pairing clears the 4.5:1 text floor; the weakest is
success on board at 5.31:1.

## Fix applied (English proposal + compressed fallback + Chinese note)

- Danger/success are measured on both approved surfaces (white card,
  board `#F6F7F9`) with each ratio naming its surface; as filled
  badges/buttons they carry white text at 6.57:1 / 5.69:1.
- Danger/success text is never placed on a tinted or coloured fill
  (label chips included) without re-measuring that pair first — the
  unmeasured-pairing hole is closed by rule, not just by numbers.
- Colour stays a redundant signal beside icon/text, never the only one
  (consistent with the accessibility section).
- Muted gains its board ratio (7.07:1); accent is stated as white text
  on an accent fill.

Counts after fix (mechanical): English proposal 16,595 → 17,144 chars
/ 2,633 words; compressed body 9,631 → 9,854 chars / 1,374 words.
Compressed usage thresholds updated in its header (>=17,144 full /
9,854-17,143 compressed / below 9,854 cut order). Both drafts grew;
C32 still fails: live form limit unverified.

## Still open (not claimed cleared)

- 72h rest blocks: working-hour sizing asserted, not itemised
  (last red-team leftover).
- C29 still fails: no external-source round, no 3 consecutive
  zero-change rounds, 30 real rounds not met; blind 76 unrejudged.
- External P0s unchanged: registration/OTP, live form fields/limit,
  China eligibility/payout/KYC, anti-collision status, push
  authorisation, token 0.
