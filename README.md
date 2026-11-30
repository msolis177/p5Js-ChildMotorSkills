# Tiny Tots Playroom

Tiny Tots Playroom is an ASU FSE100 team project by Hank, Mirella, Cayden, and Omar. It is a browser-based p5.js application for toddlers ages 1 to 3. Four short activities use simple cause-and-effect feedback to practice controlled hand and finger movements.

## Play the complete application

Start a local web server in this folder:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/index.html`. No package installation or build step is required; the p5.js libraries and all game assets are included in the repository.

Opening the HTML files directly from a file manager is not recommended because browsers may block the sound files.

## Activities

| Activity | Fine motor interaction | Completion goal |
| --- | --- | --- |
| Pump It Up | Press and release with controlled timing | Make three balloons without overinflating them |
| Pour It In | Drag a colored pitcher and hold it over the matching cup | Complete five correct pours |
| Feed the Dragon | Scoop cake and move the spoon slowly to the dragon's mouth | Feed the dragon three bites |
| Bubbles | Trace a circular path, then tap the bubble | Make and pop four bubbles |

Each activity gives immediate visual and sound feedback. Home returns to the shared game menu, where completed activities receive a checkmark. Completing all four activities opens the birthday celebration screen. Play Again clears the completion marks and starts a new round.

## Project structure

| Path | Purpose |
| --- | --- |
| `index.html` | Application start screen |
| `accessmenu.html` | Shared activity selection and completion tracking |
| `games/` | One folder for each activity |
| `cayden-hud-preview.html` | Feed the Dragon activity page |
| `finishScreen.html` | Final celebration after all activities are complete |
| `Global.js` | Shared music, mute state, and touch support |
| `assets/` | Images and sound effects used by the application |
| `libraries/` | Local p5.js and p5.sound libraries |

## Testing checklist

1. Open the application through a local server.
2. Confirm the Start button opens the four-game menu.
3. Open each activity and confirm Home returns to the menu.
4. Complete each activity and confirm its menu card receives a checkmark.
5. Confirm the final activity redirects to the celebration screen.
6. Select Play Again and confirm all completion marks are cleared.
7. Test once with sound on and once with sound muted.

## Sound credits

The WAV effects in `assets/sounds/` come from Kenney's Interface Sounds pack, released under CC0. The project also includes music and activity-specific effects in the same folder.
