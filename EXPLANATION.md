# Snake Game — full code explanation

## Project files
- `index.html`: all code for this simple version is in one file.
- `README.md`: quick setup and feature list.
- `EXPLANATION.md`: this detailed walkthrough.

## A. HTML: page structure

HTML describes what elements exist on the page.

### Document setup
- `<!DOCTYPE html>` tells the browser to interpret the file as modern HTML.
- `<html lang="en">` is the root element and declares English as the page language.
- `<head>` stores metadata and the page title.
- `meta charset="UTF-8"` allows a wide range of text/symbols.
- The viewport meta tag tells mobile browsers to size the layout to the phone screen and sets zoom behavior.
- `<title>Snake</title>` is the browser tab/page title.

### The two screens
`<section id="homeScreen">` is the title screen. It contains the SNAKE title, subtitle, START button and hint.

`<section id="gameScreen">` is the game screen. It starts hidden by CSS (`display: none`) and contains:
- the game title,
- score and best-score labels,
- the canvas board,
- directional buttons,
- pause and home buttons,
- status text,
- the game-over panel and replay button.

`id` values are unique names. JavaScript uses them to find and update the right elements.

### Buttons and data attributes
The START button has `id="startButton"`. Later, JavaScript finds it and connects a click event to `startGame()`.

Direction buttons use `data-direction="up"` (and the other directions). `data-*` attributes are custom HTML attributes used here to identify the direction without writing four separate button handlers.

### Canvas
`<canvas id="gameCanvas" width="400" height="400">` creates a 2D drawing surface. The 400-by-400 pixel drawing coordinates are the internal resolution; CSS scales the canvas to fit the screen while retaining its square shape.

## B. CSS: appearance and layout

CSS rules are made of a selector and declarations inside braces. Example:
`body { background: #101510; }`
The selector `body` chooses the page body. `background` is the property and `#101510` is its value.

### Global rules
- `* { box-sizing: border-box; }` makes width/height calculations include padding and borders.
- `body` removes default margins, uses a minimum screen height, sets background/text/font, centers the app and adds outer padding.
- `button` inherits the font, removes default borders, sets a pointer cursor, and uses `touch-action: manipulation` to make touch interactions more direct.

### Responsive title and app width
- `.app { width: min(100%, 440px); }` lets the app use the screen width but never exceed 440 pixels.
- `text-align: center` centers the text.
- `clamp(...)` on the heading font size means the title can grow/shrink within a minimum and maximum size based on screen width.
- `letter-spacing` spaces out the letters.

### Buttons
`.primary` styles important actions like START and PLAY AGAIN.
`.secondary` styles PAUSE and HOME.
`min-height: 48px` makes controls easier to tap.
`:active` applies a small press animation when a button is pressed.

### Screen visibility
`#gameScreen { display: none; }` hides the game until Start is pressed. JavaScript toggles display values to switch between screens.

### Board
Canvas uses `width: 100%`, `aspect-ratio: 1 / 1` so it scales and remains square. Border/background/radius give it the visual style. `touch-action: none` prevents browser gestures from interfering with swiping on the board.

### Direction controls
`.controls` uses CSS Grid to lay out arrow buttons in a cross.
`grid-template-columns` makes three columns, `grid-template-rows` makes two rows, and the `.up/.left/.down/.right` classes place each arrow into its position.

## C. JavaScript: game behavior

JavaScript is the language that makes the game interactive. It reads input, changes the game state, checks rules, and redraws the canvas.

### 1. Strict mode
`"use strict";` enables stricter JavaScript rules and helps catch some accidental mistakes.

### 2. DOM element references
`document.getElementById(...)` looks up an element by its unique HTML ID. The variables such as `canvas`, `scoreLabel`, and `gameOverPanel` are saved references so the program doesn't have to look them up repeatedly.

`canvas.getContext("2d")` gets the canvas's 2D drawing API, stored in `ctx`.

### 3. Board constants
`const TILE_SIZE = 20;` means each game square is 20 canvas pixels.

`const TILE_COUNT = canvas.width / TILE_SIZE;` calculates the number of squares in one row. With 400 pixels and 20-pixel squares, there are 20 tiles in a row and 20 rows.

`const` is used for values that don't get reassigned. It does not mean every object property is frozen.

### 4. Game state variables
- `snake`: array of `{x, y}` objects. The first object is the head; later objects are the body/tail.
- `food`: object containing the food's grid coordinates.
- `direction`: direction used for the current movement.
- `queuedDirection`: direction requested by input and applied on the next update.
- `score`: points earned in the current round.
- `bestScore`: top score stored on this device.
- `running`: whether the round is active.
- `paused`: whether an active round is temporarily stopped.
- `timerId`: ID returned by `setInterval`, used to stop or replace the timer.
- `tickMs`: delay between game steps in milliseconds. Lower values make the snake faster.

### 5. Best score and localStorage
`localStorage` is browser storage that can save small text values on the same device/browser. The game reads `snakeBestScore` when it loads. When a new best score is earned, it writes it back. It is not a server account and won't automatically sync between phones.

`Number(...)` converts the saved text into a number. `|| 0` uses zero when no saved score exists.

### 6. startGame()
This function is called by START and PLAY AGAIN:
1. Hide the home screen and show the game.
2. Hide the game-over panel.
3. Set the starting snake segments.
4. Reset direction and score.
5. Reset speed and pause state.
6. Mark the game as running.
7. Update the visible score/status.
8. Place food.
9. Draw the first board.
10. Start the repeating timer.

Because the function resets everything, it can safely be used to start a new round.

### 7. startTimer()
`clearInterval(timerId)` stops the previous timer. Then `setInterval(gameStep, tickMs)` calls `gameStep()` repeatedly after each delay. The timer ID is stored so it can be cleared later.

### 8. placeFood()
The `do...while` loop picks a random grid coordinate:
- `Math.random()` creates a random decimal from 0 (inclusive) to 1 (exclusive).
- Multiplying by `TILE_COUNT` and using `Math.floor()` gives a grid coordinate.
- `snake.some(...)` checks whether any snake segment occupies that coordinate.
- If the food overlaps the snake, the loop picks another spot.

### 9. setDirection()
The `opposites` object maps each direction to its reverse. The function ignores input if the game isn't running or is paused. It prevents an immediate reversal (such as right to left) and otherwise stores the requested direction in `queuedDirection`.

### 10. gameStep()
This is one game tick, the main rules step:
1. Return immediately if the game is inactive or paused.
2. Apply the queued direction.
3. Copy the snake head with `{ ...snake[0] }`. The spread syntax copies the head object's coordinate properties so we can adjust the new head without mutating the old one.
4. Move one grid tile based on direction.
5. Check if the new head crosses a board edge. If so, end the game.
6. Check food. If the head matches food coordinates, the snake will grow.
7. Check body collision. If the snake is not eating, its tail moves away on this tick, so the current tail tile is excluded from collision checking. If eating, the tail stays and is included.
8. `snake.unshift(head)` inserts the new head at the start of the array.
9. If eating, increase score, update score text, save/update best score, create new food, and increase game speed.
10. If not eating, `snake.pop()` removes the last segment, keeping the snake the same length.
11. Redraw.

### 11. draw()
This function redraws the entire board each tick:
- `ctx.fillStyle` selects the drawing color.
- `ctx.fillRect(...)` paints the background.
- `ctx.beginPath()` begins a new shape.
- `ctx.arc(...)` draws the food as a circle.
- `ctx.fill()` fills the current shape.
- `snake.forEach(...)` loops through the segments.
- The first segment (index zero) uses a different green to distinguish the head.
- `ctx.fillRect(...)` draws each square segment with a tiny inset so the segments look separated.

Canvas coordinates start at the top-left: x increases to the right, y increases downward. The grid positions are converted to pixel positions by multiplying by `TILE_SIZE`.

### 12. endGame()
Stops the active timer, marks the game as not running, copies the score to the game-over panel, and shows that panel.

### 13. togglePause()
Changes the `paused` boolean. Updates the Pause button label to RESUME or PAUSE and shows a status message. The timer still runs, but `gameStep()` immediately returns while paused; this is simple and keeps the interval.

### 14. goHome()
Stops the game timer, resets active/pause flags, hides the game screen and shows the home screen.

### 15. Event listeners
`addEventListener("click", ...)` tells the browser to run a function when a button is clicked.

- Start and Replay call `startGame`.
- Pause calls `togglePause`.
- Home calls `goHome`.
- Direction buttons read their `data-direction` value and call `setDirection`.

### 16. Keyboard controls
The `keydown` event runs when a key is pressed. `keyMap` translates arrow keys and WASD to direction names. `event.preventDefault()` prevents the arrow keys from scrolling the webpage. Space toggles pause.

### 17. Swipe controls
`touchstart` records where the finger began.
`touchend` records where it ended and calculates `dx` (horizontal change) and `dy` (vertical change).
- If movement is shorter than 25 pixels, it is treated as a tap.
- Otherwise, the larger axis decides whether the swipe was horizontal or vertical.
- The sign of the movement chooses the direction.

## D. Improvements compared with the first version
1. **More responsive phone layout:** the app has a max-width and flexible canvas sizing.
2. **Keyboard input:** arrows and WASD work.
3. **Touch swipe:** swipe on the board to steer.
4. **Pause and resume:** button and spacebar support.
5. **Home button:** return to the title screen.
6. **Best score:** stored locally on the device/browser.
7. **Increasing difficulty:** speed increases as points are earned, capped at a playable minimum interval.
8. **Food placement:** food never spawns on snake segments.
9. **Tail collision edge case:** moving into the square the tail vacates is permitted when not eating.
10. **Restart resets state:** score, speed, direction, timer and game-over state are reset.
11. **Cleaner drawing:** food is circular, head has a different shade, and canvas is redrawn consistently.
12. **Accessible status:** status text uses `aria-live="polite"`.

## E. How to run in VS Code
1. Extract `SnakeGame_VSCode_Project.zip`.
2. Open the extracted `SnakeGame` folder in VS Code.
3. Open `index.html`.
4. Optionally install the **Live Server** extension.
5. Right-click `index.html` and choose **Open with Live Server**.
6. Press START and try controls.

You can also open the HTML file directly in a browser, though Live Server is convenient during development.

## F. Phone-installation note
The included project runs as a web page and is mobile-friendly, but it is not yet a native Android APK or iPhone app. The next step for an installable home-screen app is to add PWA files (manifest and service worker). Android packaging can also produce an APK; iPhone installation uses a different process and developer tooling.


## G. PWA additions
- `manifest.json`: describes the installed app name, icon, colors, start page, standalone display and orientation.
- `icon.svg`: scalable app icon used by the manifest and page favicon.
- `service-worker.js`: caches the app files for offline use. It only handles GET requests and caches same-origin responses.
- The manifest link in the HTML lets browsers discover app metadata.
- The service worker registration script asks the browser to register the offline cache. Registration is supported on HTTPS or localhost, not ordinary file:// pages.
