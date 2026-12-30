# Mock test report

- OS: Windows 11 (build 26300.10253)
- Browser: Google Chrome (version: 159.0.8154.113)
- Commit hash: 38f55ee
- Page: http://localhost:5173/dev/mock

## Checks done

| Check | Fruit Slash | Target Rush |
|---|---|---|
| Scoring | OK. P4 finished with 390 | OK. P4 finished with 95 and was shown as winner |
| Penalties | OK. Bomb alone: -30. Bomb with one fruit: -20 | OK. Penalty target: -15. Score can go below 0 |
| Hit areas | No wrong hit seen. The bomb hit area is smaller than the bomb picture (the code does this on purpose) | No wrong hit seen |
| Timer | OK. Counted from 10 to 0 | OK. Counted from 0:10 to 0:00 |
| Round end | "TIME'S UP!" shown. Score stayed 390. See Bug 1 | "Time!" and "P4 wins!" shown. See Bug 1 |
| Window resizing (half screen) | Screen resized, but see Bug 1 and Bug 2 | Game and scores fit the window. See Bug 1 |

Player keys 1 to 4: the selected player changed correctly. P4 scored in the first rounds and P1 in the later rounds.

## Bugs

### Bug 1: MOCK info box covers the timer after a round ends

- Steps:
  1. Open /dev/mock.
  2. Press F (or T) and wait for the round to end.
  3. Look at the top of the screen.
  4. In a half-screen window, Fruit Slash also hides the timer during the whole round.
- Expected: The timer stays visible.
- Actual: The MOCK box becomes larger because it shows the "round ended" result text. It covers the timer.
- Screen size: 1920 x 1080
- Screenshot: attached in the pull request

### Bug 2: Fruit Slash throws fruit outside a narrow window

- Steps:
  1. Open /dev/mock and press F.
  2. Press Windows + Left arrow to make the window half the screen.
  3. Watch the next fruit waves.
- Expected: All fruit stay inside the screen, so the player can cut them.
- Actual: Some fruit are partly outside the left or right edge.
- Window size: about 960 x 1080
- Screenshot: attached in the pull request
