# Merikh | فرار از مربع‌ها

An early-stage concept for a Persian browser dodge game. The idea: move a player with the arrow keys and avoid red squares for 30 seconds while score and time are tracked.

## Current Status

This repository is a **UI shell only**. The game is not playable yet.

`index.html` contains:

- a Persian RTL page titled «فرار از مربع‌ها»
- score and 30-second time readouts
- a game area with a `#player` element and a start button «شروع بازی»
- an instruction line telling the player to move with the arrow keys and escape the red squares

The page links to `style.css` and `script.js`, but neither file is in the repository. Styling, arrow-key movement, the red squares, the round timer and the scoring logic still need to be implemented.

## Planned Stack

- HTML5 and CSS3 for the page and game area
- Vanilla JavaScript for movement, collisions, timing and score

## Getting Started

Open `index.html` in a browser to see the bare page. Styles and gameplay will appear once the missing `style.css` and `script.js` files are added next to it.

```bash
git clone https://github.com/Melika2082/Merikh.git
cd Merikh
```

## Project Structure

```text
Merikh/
├── index.html   # Page shell; references style.css and script.js
└── README.md
```
