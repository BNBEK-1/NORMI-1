# Loomwake testing report

## Gameplay and browser coverage

| Check | Result |
| --- | --- |
| Chromium 156 | Completed the practice shot, scored hits, exercised all three tiers, paused and resumed, finished a run, and restarted. Verified results, personal bests, and session totals. A separate real-time run reached results in 60.37 seconds and reset the clock on replay. |
| WebKit 26.5 | The unmodified game passed practice, scoring, pause, finish, and replay. Opening the standalone file and then going offline also passed. |
| Firefox 153 | The headless browser could not start in the test environment. Firefox gameplay remains unverified. |
| Timing and scoring | Checked 792 sampled double-eye placements. Every sampled ideal shot earned a Perfect, and the shortest sampled hit window was 118 ms. Verified inclusive hit boundaries, partial double-eye misses, and streak multipliers. |
| Layout and input | Tested touch and pointer input at six viewport sizes, including a 320 px phone, a tablet, a desktop, and a landscape phone. Also checked Space, Enter, P, and Escape. |
| Accessibility | axe reported zero WCAG 2.0 and 2.1 A/AA violations across the title, practice, run, pause, settings, and results views. Keyboard and operating-system reduced-motion checks passed. The timing challenge relies on tracking the visible thread. |
| Preferences and recovery | Verified saved settings and personal bests across reloads and tabs, recovery with malformed or blocked storage, and play when audio was unavailable. Checked oscillator creation, mute, and the haptic callback with a simulated device interface. |
| Sharing and offline play | Exercised native share, clipboard, and manual copy paths. Play continued after the browser went offline and produced no further network requests. |
| Console and frame pacing | The Chromium suite and WebKit smoke test produced no JavaScript or console errors. The final 3.5-second Chromium sample averaged 59 FPS with a 16.8 ms 95th-percentile frame interval. |

The browser runs used automation and emulated touch. The screenshots are captures of the working game from those runs. Physical phone performance and player enjoyment have not been measured.

## Design review

| Perspective | Finding and adjustment |
| --- | --- |
| First-time player | A single practice hit teaches the gesture and starts the clock. The eye lights up during the practice window, and players can skip when ready. |
| Experienced player | The pin changes sides after each attempt, so the next angle responds to the previous tap. Double-eye shots and higher streak multipliers add precision as the run progresses. |
| Game design | The shuttle gives players another pass if they wait. Time spent waiting costs scoring opportunities, while misses give a clear timing cue and reset the streak. |
| Behavioral psychology | Immediate feedback links outcomes to input. Early and Late labels give a next action, and the results screen now gives players with all Perfects feedback that matches their run. |
| Frontend engineering | Timing and grading follow the visible thread. Backgrounding freezes the board and clock, and the game keeps its highest saved score when multiple tabs are open. |
| Mobile player | The active board and pause control fit the sampled short landscape viewport. The phone hint uses touch language, and common controls stay at least 44 px high. |

## Potential follow-ups

- Run short playtests on physical phones to tune the opening pace and final timing windows.
- Prototype a practice mode for double-eye shots and a daily pattern that friends can replay on equal terms.
