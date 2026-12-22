# Simon Says Game

A browser version of the classic Simon memory game, written in plain HTML, CSS and JavaScript with no libraries and no build step. Each level the game flashes one new colour, and you have to click back the whole sequence, from the first colour to the newest. One wrong click ends the game. Your best score is saved in the browser.

<img width="1538" height="917" alt="Simon Says game running in the browser" src="https://github.com/user-attachments/assets/6c7408f5-1b0e-4726-b30b-adfcd088f8e5" />

## Game loop

```mermaid
flowchart TD
    subgraph sgStart["Start"]
        A["Page loads<br/>best score read from localStorage"]
        B["Player presses any key"]
    end
    subgraph sgGame["Game turn"]
        C["levelUp<br/>level plus 1, clear player input"]
        D["Pick a random colour<br/>and add it to gameSeq"]
        E["Flash the new button white"]
    end
    subgraph sgPlayer["Player turn"]
        F["Player clicks a button<br/>it flashes green"]
        G{"Same colour as gameSeq<br/>at this position?"}
        H{"Whole sequence<br/>repeated?"}
    end
    subgraph sgOver["Game over"]
        I["Save the score to localStorage<br/>if it beats the best score"]
        J["Show the score and<br/>flash the page red"]
        K["reset<br/>level 0, empty sequences"]
    end

    A --> B --> C --> D --> E --> F --> G
    G -->|yes| H
    H -->|not yet| F
    H -->|yes, next level after 1 second| C
    G -->|no| I --> J --> K
    K -->|press any key| B

    classDef cStart fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D2A4A
    classDef cGame fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#4A2C00
    classDef cPlayer fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B3D1E
    classDef cOver fill:#FCE4EC,stroke:#D81B60,stroke-width:2px,color:#4A0E25
    class A,B cStart
    class C,D,E cGame
    class F,G,H cPlayer
    class I,J,K cOver
```

## How to play

1. Open the page and press any key on your keyboard to start.
2. One of the four buttons flashes white. Click it.
3. Every new level adds one more colour to the sequence. Only the new colour flashes, so you have to remember the earlier ones yourself.
4. Click the whole sequence in order, starting from the first colour.
5. A wrong click ends the game: the page flashes red and shows your score. Press any key to play again.

Your score is the number of levels you completed. If it beats your best score, it is saved in `localStorage`, so it is still shown after you reload the page.

## Features

- Four coloured buttons (red, yellow, green, purple) in a 2 x 2 grid
- A random sequence that grows by one colour every level
- Visual feedback: the game's flash is white, your click flashes green, a wrong answer flashes the whole page red
- Current level shown in the heading
- Best score kept in the browser with `localStorage`
- Runs straight from `index.html`, nothing to install

## Tech stack

| Part | File | Used for |
|---|---|---|
| HTML5 | `index.html` | Title, level text, best score and the four buttons |
| CSS3 | `style.css` | Flexbox layout, button colours, the `flash` and `userflash` classes |
| JavaScript (ES6) | `app.js` | Game state, random sequence, key and click handlers, best score |

## How the code works (`app.js`)

| Piece | What it does |
|---|---|
| `keypress` listener | Starts a game when none is running |
| `levelUp()` | Clears the player's input, raises the level, adds a random colour to `gameSeq` and flashes that button |
| `btnPress()` | Runs on every button click: flashes the button green, records its colour in `userSeq`, calls `checkAns()` |
| `checkAns(idx)` | Compares the player's latest click with `gameSeq` at the same position. When the whole sequence is done it calls `levelUp()` after 1 second; on a mismatch it ends the game |
| `reset()` | Sets the level back to 0 and empties both sequences |

## Project structure

```text
Simon-Says-Game/
├── index.html   # page markup: title, level text, best score, 4 buttons
├── style.css    # layout, button colours, flash styles
└── app.js       # game logic
```

## Run it locally

Nothing to install. Clone the repo and open `index.html` in a browser:

```bash
git clone https://github.com/KaranDevda/Simon-Says-Game.git
cd Simon-Says-Game
open index.html          # macOS. Windows: start index.html   Linux: xdg-open index.html
```

Or serve the folder and visit http://localhost:8000:

```bash
python3 -m http.server 8000
```

## Not built yet

- The game starts only on a key press, so it cannot be started on a phone without a keyboard.
- Only the newest colour flashes each level; the full sequence is not replayed.
- There are no sounds.
