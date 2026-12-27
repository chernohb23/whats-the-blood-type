# What's The Blood Type?

A small browser game built while learning HTML, CSS, and JavaScript. Identify a blood sample's ABO and Rh type by watching how it reacts with Anti-A, Anti-B, and Anti-Rh antibodies.

## Run the game

Open `blood_game.html` in a web browser. There is no build step, package manager, or server required.

## How to play

1. Select **Start**.
2. Look at the three sample reactions. A reaction indicates that the corresponding antigen is present.
3. Choose one of the eight blood types before the 10-second timer runs out.
4. Play through 20 samples. Correct answers earn more points when selected sooner: 100 points with 10 seconds left, decreasing by 10 for each second elapsed. Incorrect answers and timeouts earn no points.
5. At the end, view your score and choose **Play Again** to restart.

## Project files

- `blood_game.html` — page content, reaction image elements, and answer buttons.
- `blood_game.css` — layout, sizing, and which game elements are shown or hidden.
- `blood_game.js` — random sample reactions, blood-type matching, timer, scoring, and game flow.

## Notes

The clot reaction image is loaded from a Google-hosted URL in `blood_game.js`. The normal reaction image is currently assigned an empty URL (`norm = ""`), so its visual may not render as intended. To use local images, put them in the project and update the `norm` and `clot` values to their relative paths.

The HTML also references favicon and web manifest files under `/.idea/` and `/site.webmanifest`; those files are not included in this project, and the game itself does not depend on them.
