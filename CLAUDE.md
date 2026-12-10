# ChargePet — Project Context for Claude Code

A Flutter hackathon demo that tells real phone charging behaviour as a story: a pet thrives or suffers based on how responsibly the user charged.

- Source data: real CSVs (`user_1.csv` to `user_8.csv`) of `power_connected`/`power_disconnected` events, battery %, timestamps in +05:30.
- The Flutter app is in `chargepet/`: `cd` there to run anything.
- `dart run scripts/precompute.dart` must run before `flutter run`: it scores the CSVs into `assets/data/users.json`. No runtime CSV parsing.
- `JOURNEY.md` holds all decisions (D1–D20): read it first. `DESIGN.md` has colours and type, `TODOS.md` deferred items.

## Testing

Run the scoring engine tests first, always (`dart test test/scoring_engine_test.dart`). They are the ground truth for the demo, and must all pass before building UI:
- `sessionScore(1, 99)` → `5` (User 7 Day 1 Session 1)
- `sessionScore(99, 100)` → `0` (phantom+redundant+overcharge clamped)
- `sessionScore(25, 70)` → `100` (sweet spot clamped)
- `sessionScore(25, 80)` → `50` (end=80 is a deduction, not a bonus: the boundary that matters)
- `sessionScore(25, 79)` → `100` (end=79: sweet spot + bonuses)
- `sessionScore(17, 80)` → `25` (User 1 Nov 12 showcase session)
- `sessionScore(50, 53)` → `20` (phantom session, capped at 20)

Full test plan: `~/.gstack/projects/karthik-mini-project/sreeram-master-eng-review-test-plan-*.md`

## Scoring formula (final — do not change without updating JOURNEY.md)

```dart
int sessionScore(int startPct, int endPct) {
  int score = 50;

  // End% deductions (tiered exclusive)
  if (endPct == 100) score -= 30;
  else if (endPct >= 90) score -= 20;
  else if (endPct >= 80) score -= 10;

  // Start% deductions (tiered exclusive)
  if (startPct < 15) score -= 25;
  else if (startPct < 20) score -= 15;
  else if (startPct > 85) score -= 15;

  // Sweet spot bonus
  if (startPct >= 20 && startPct <= 50 && endPct >= 60 && endPct < 80) score += 30;

  // Other bonuses
  if (endPct < 80) score += 10;       // STRICT < 80
  if (startPct >= 20) score += 10;

  // Clamp
  score = score.clamp(0, 100);

  // Phantom cap (post-processing)
  if ((endPct - startPct) < 5) score = score < 20 ? score : 20;

  return score;
}
```

## Pet state thresholds

```
THRIVING  90–100
HAPPY     75–89
TIRED     60–74
SICK      30–59
CRITICAL   0–29
```

## Key design decisions

- **D9**: Precompute to JSON — no runtime CSV parsing
- **D11**: Cross-midnight sessions attributed to start date
- **D12**: Orphaned events: skip + warn
- **D13**: Rolling health: normalize by available weights (not zero-fill)
- **D14**: Inertia rule REMOVED (was D(prev)×0.95 for no-session days)
- **D15**: Show daily + weekly + monthly scores on PetHomeScreen
- **D18**: Pet state thresholds shifted up (see above)
- **D20**: Parser uses state machine with pendingConnect variable

## What to build next (priority order)

1. `scripts/precompute.dart` — parse CSVs, compute scores, write `assets/data/users.json`
2. `lib/scoring/scoring_engine.dart` + `test/scoring_engine_test.dart`
3. `lib/data/models.dart` — data classes matching the JSON schema
4. `lib/screens/user_select_screen.dart`
5. `lib/screens/pet_home_screen.dart`
6. Download Lottie files from lottiefiles.com → `assets/animations/`
7. `lib/pet/pet_state.dart` + `lib/pet/pet_widget.dart`
8. `lib/screens/timeline_screen.dart`
9. `lib/screens/day_detail_screen.dart`
10. Polish: colors, transitions, tip boxes

## Skill routing

- Architecture questions, new features → `/office-hours`
- Bugs, errors, crashes → `/investigate`
- Pre-demo QA sweep → `/qa`
- Code review → `/review`
