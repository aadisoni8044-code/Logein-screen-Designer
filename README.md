
# Game audit report — NOCTURNE COFFEE

Audit date: 2026-12-07
Build under test: current working tree (Python 3.12, Ursina 8.3.0, Windows 10/11)
Method: full automated smoke tour plus programmatic screenshot analysis. No
screenshot was edited or synthesised; every image in `screenshots/` was written
by the running game through `win.saveScreenshot()`.

## 1. Verdict

**PASS.** The game no longer starts in active gameplay. The complete launch
sequence — main menu → blood-red title → eyes opening → empty shop → rules paper
→ quiet exploration → first ordinary customer → normal shift — runs in order,
and the saved-shift CONTINUE path restores correctly without replaying the
cinematics.

Final run evidence:

- `python main.py --smoke-test --windowed` → `EXIT=0`, `SMOKE complete`,
  `SMOKE check-failures 0`.
- `python tools/smoke_test.py --skip-run` → `SMOKE TEST PASSED`.
- `python -m compileall -q game main.py tools` → clean.
- Entity cleanup: `baseline=761 spawned=102 after=761 leak=0`.
- 57 screenshots, all at the requested 1280×720.

## 2. Scene-by-scene evidence

All numeric values are measured from the PNG frames; “mean” is mean luminance
(0–255), “std” is luminance spread, “colours” is the distinct-colour count of a
160×90 downsample.

| # | Scene | State | Frame | Measured evidence |
|---|-------|-------|-------|-------------------|
| 1 | Main menu (rainy exterior) | `menu` | `00_menu.png` | mean 31.3, std 17.3, 2533 colours. 23,577 warm pixels (window glow / sign) spanning x 0.18–0.80, y 0.10–0.82. |
| 2 | Menu SETTINGS | `menu` | `00b_menu_settings.png` | mean 8.4, std 14.7; 22.65 pixel diff vs menu (panel opened). |
| 3 | Menu RULES | `menu` | `00c_menu_rules.png` | mean 7.4, std 13.5; 25.10 pixel diff vs menu (rules page opened). |
| 4 | CONTINUE available | `menu` | `00d_menu_continue.png` | 0.06 diff vs `00_menu` — the button lights up without changing the scene. |
| 5 | Title cut to black | `title_intro` | `00e_title_black.png` | mean 0.65, std 0.62, 100 % of pixels under 6 — true black, not a failed render. |
| 6 | Blood-red wordmark | `title_intro` | `00f_title_intro.png` | mean 4.11, std 3.67, 156 colours; mean RGB (16.4, 0.7, 1.4); sampled wordmark pixels measure r=93 g=6 b=7. |
| 7 | Dripping title | `title_intro` | `00g_title_drip.png` | mean 7.54, std 6.81, 206 colours; drip columns are visibly longer than in `00f`. |
| 8 | Eyes closed / hazy | `wake_up` | `01a_wake_up.png` | mean 14.4, std 7.3, 1211 colours; 14.3 % dark — lids and focus haze cover the view. |
| 9 | Eyes open | `wake_up` | `01b_wake_open.png` | mean 54.1, std 27.2, 4390 colours; 46.77 diff from the title frame, i.e. the shop is revealed. |
| 10 | Empty shop reveal | `empty_shop` | `01c_empty_shop.png` | mean 24.5, std 12.3, 2083 colours; dim but fully readable; 28.63 diff from the bright exploration frame (veil lifting). |
| 11 | Quiet exploration | `exploration` | `01d_exploration.png` | mean 54.2, std 27.4, 4559 colours. |
| 12 | Rules paper prompt | `exploration` | `01e_rules_paper.png` | mean 51.0, std 23.3, 3325 colours; paper on the counter with the `READ RULES` prompt. |
| 13 | Rules page open | `rules` | `02_rules_paper_open.png` | mean 7.0, std 13.5, 541 colours; 1.22 diff vs the pause-screen rules page — same rule text, different backing. |
| 14 | Return to exploration | `exploration` | `02b_exploration_return.png` | mean 51.7, std 23.5; the paper is closed and free look resumes. |
| 15 | Doorbell / first arrival | `playing` | `02c_first_bell.png` | mean 54.2, std 27.4; doorbell fires before the customer appears. |
| 16 | First customer (normal) | `playing` | `03_first_customer_normal.png` | mean 54.3, std 27.3, 4521 colours; 28.68 diff vs the empty shop; spec `normal/customer_delivery`, customer number 1, breaches 0. |

Supporting checks from the same run:

```
SMOKE check menu: state=menu buttons=['PLAY GAME','CONTINUE','SETTINGS','RULES','QUIT GAME']
                  customer=False shift=False ok=True
SMOKE check menu-keys: down=True up=True
SMOKE check menu return: state=menu customer=False shift=False ok=True
SMOKE check continue: advertised=True activated=True state=playing active=True
                      customer=3 served=2 next=3 breaches=1 ok=True
SMOKE check continue-reset: state=menu save=True
SMOKE check opening-intro: state=title_intro customer=False shift=False hud=False ok=True
SMOKE check opening-exploration: state=exploration customer=False shift=False
                      player=True min=30.0 hud=True ok=True
SMOKE check opening-first-customer: state=playing shift=True number=1
                      spec=normal/customer_delivery breaches=0 ok=True
```

## 3. What the checks prove

### Main menu
- Five buttons exist and every callback is callable.
- Keyboard down/up moves and restores the highlight.
- No customer exists and no shift is active while the menu is on screen; the
  camera is outside the shop (`player.z < -6.0`), so gameplay input is not live.
- SETTINGS and RULES open real panels and return to the same menu.
- CONTINUE is advertised only when a save exists; when activated it resumes
  customer 3 with served/breaches intact. The smoke test backs the save up in
  memory and restores it afterwards, so player progress is never rewritten.

### Cinematic opening
- PLAY GAME enters `title_intro` with the HUD hidden and no customer or shift.
- The black frame is genuinely black; the wordmark frame is genuinely dark but
  red; the drip frame extends the drips, so the reveal is animated rather than a
  static image swapped in.
- The wake phase keeps the lids and haze over the scene; the open-eyes frame is
  bright and colourful, and clearly different from the title.
- The empty-shop frame is dim but readable, consistent with a fade-in over a
  real shop rather than a placeholder.
- The intro can be skipped; skipping still lands in a safe, playable state.

### Exploration and first customer
- `EXPLORATION_MIN_SECONDS = 30.0`, and the runtime check fails the run if it is
  ever shortened below 30.
- During exploration: state `exploration`, no customer, no active shift, player
  active, HUD visible.
- The first scheduled customer is scripted index 0 (`normal/customer_delivery`),
  arrives after `FIRST_CUSTOMER_GAP = 2.6 s`, and the horror timer stays parked
  (`horror.auto = False`) until that sale completes.

## 4. Preservation of the existing game

The opening work did not replace the shift. The same run also exercised:

- Customer sequence `normal ×3 → strange ×3 → supernatural ×4`.
- Payment-before-brew enforcement and the full coffee chain
  (`empty → placed → brewing → sugar → ready → served`).
- Shutter defence, wrong-close handling and breach accounting.
- CCTV: feed texture 640×360, pan 7.0°, zoom 1.00, real outside camera, read-only.
- Pause, settings mixer, house rules from pause, and the win/fail/restart screens.
- 10 expressions, 14 identities, 9 gaits, 8 personalities, clue weighting.
- 75 voice clips, 24 animation clips, all reported present.
- Spawn/despawn leaves the scene at the original entity count (`leak=0`).

The earlier safety rules still hold in code and tests:

- Not serving a customer is never a game over.
- Closing the shutter is never a game over.
- Serving an ordinary customer is never a game over.
- Serving a dangerous supernatural visitor as if safe is a game over.

## 5. Screenshot inventory

57 frames, all 1280×720, in `screenshots/`:

- Menu and opening: `00_menu`, `00b_menu_settings`, `00c_menu_rules`,
  `00d_menu_continue`, `00e_title_black`, `00f_title_intro`, `00g_title_drip`,
  `01a_wake_up`, `01b_wake_open`, `01c_empty_shop`, `01d_exploration`,
  `01e_rules_paper`, `02_rules_paper_open`, `02b_exploration_return`,
  `02c_first_bell`, `03_first_customer_normal`.
- Shift, customers, CCTV, horror, pause, room views, endings, menu return: the
  remaining 41 frames, listed in `tools/smoke_test.py` under `EXPECTED`.

## 6. Known limitations

- The frames were validated programmatically (luminance, contrast, colour count,
  region probes, frame-to-frame diffs). This model cannot literally look at the
  images, so “looks good” is inferred from those measurements, not asserted from
  visual taste.
- Windows is the only verified platform. Linux/macOS launch, GUI and audio were
  not tested.
- Voices are Windows SAPI clips and models are procedural rigs; both remain
  stand-ins for recorded actors and authored GLB assets.
- The original nine house rules were never supplied, so the current wording is a
  faithful authored reconstruction consistent with the implemented mechanics.
- `git` is not installed, so there is no commit history to diff against.

## 7. Reproduce

```powershell
python -m compileall -q game main.py tools
python tools/logic_test.py
python main.py --smoke-test --windowed *> smoke_run.log
python tools/smoke_test.py --skip-run
```

Pass criteria: `SMOKE complete` with `SMOKE check-failures 0`, then
`SMOKE TEST PASSED` from the validator.
