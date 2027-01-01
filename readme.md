# Etch-A-Sketch

A simple browser-based Etch-A-Sketch game built with HTML, CSS, and vanilla JavaScript. Choose a custom grid size, then draw or erase by hovering over the board.

## Features

- Generate a square grid with a custom number of cells
- Sketch mode to draw in slate grey
- Eraser mode to restore cells to beige
- Lightweight implementation with no dependencies

## How to Use

1. Open `index.html` in your web browser.
2. Click **Grid Maker** and enter the desired grid size.
   - The entered value determines the number of boxes across and down.
   - For example, enter `16` for a 16 × 16 grid.
3. Click **SKETCH** and move your pointer across the board to draw.
4. Click **ERASER** and move over the board to erase.
5. Click **Grid Maker** again to start with a fresh grid.

## Running the Project

Because this project uses only static files, you can open `index.html` directly in a browser.

Alternatively, use an extension such as **Live Server** in VS Code:

1. Open the project folder in VS Code.
2. Start **Live Server** from `index.html`.
3. Use the local URL provided by the extension.

## Project Structure

```text
Etch-A-Sketch/
├── index.html  # Page structure and controls
├── style.css   # Board, button, and layout styles
├── app.js      # Grid generation and drawing logic
└── readme.md   # Project documentation
```

## Technologies

- HTML5
- CSS3
- JavaScript

## License

This project is open source. Add a license file if you plan to distribute or publish it under specific terms.
