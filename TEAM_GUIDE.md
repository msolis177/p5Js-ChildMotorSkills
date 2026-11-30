# Tiny Tots Playroom team handoff

The complete application is on `main`. Use this guide for final testing, presentation setup, and any last team-approved corrections.

## Run the application

From the project folder, start a local web server:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/index.html`. Keep the terminal open during the demonstration. The application does not require npm, a build command, or an internet connection after the repository has been downloaded.

## Demonstration flow

1. Start at `index.html` and select Start.
2. Show that the four activity cards use one shared visual style.
3. Demonstrate each activity's motor-skill interaction and its immediate feedback.
4. Return Home after each activity and point out its completion checkmark.
5. Complete the fourth activity to open the birthday celebration.
6. Select Play Again to show that a new round clears the completion state.

## Activity locations

| Activity | Main file |
| --- | --- |
| Pump It Up | `games/Balloon Pump/balloonPump.html` |
| Pour It In | `games/Pouring/pouring.html` |
| Feed the Dragon | `cayden-hud-preview.html?game=dragon` |
| Bubbles | `games/Bubbles/bubbles.html` |

The menu stores four completion flags in the browser's local storage. Each activity sets its own flag only after the child reaches the activity goal. When all four flags are present, the menu opens `finishScreen.html`.

## Before presenting

- Pull the latest `main` branch and confirm the working folder is clean.
- Run the complete testing checklist in `README.md` on the presentation computer.
- Use the full application from `index.html`, not an individual activity page.
- Confirm sound is audible, then verify the shared mute button works.
- Keep a downloaded ZIP of the project as a backup.
- Avoid editing shared files immediately before the demonstration unless the full flow is tested again.

## Making a final correction

Create a short-lived branch, change only the necessary files, and test the entire application before merging. Confirm the destination branch and changed files before pushing. If a correction affects navigation, shared audio, or completion tracking, retest all four activities because those pieces are shared across the application.
