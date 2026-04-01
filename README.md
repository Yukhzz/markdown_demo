# Rock Paper Scissors Game - Flask Version
A responsive Rock Paper Scissors game built with Flask.

## Features
**Responsive Design** - Works on desktop,mobile devices
**Session Management** - Tracks wins,losses,and ties across sessions
**Beautiful UI** - Gradient buttons with smooth animations
**Interactive Gameplay** - Real time score updates
**Mobile Optimized** - Touch-friendly buttons and readable text on all screen sizes

# Installation
1. Make sure you have Flask installed. If not, install it:
```bash
pip install flask
```
2. Ensure you have the `game.py` module in the same directory (it contains the game logic)

## Running the Flask app
From the project directory,run:
```bash
python app_flask.py
```
The app will start on `http://localhost:5000`
open your browser and navigate to `http://localhost:5000` to play!

## How to play
1. Click one of the three buttons: **Rock**, **Paper**, or **Scissors**
2. The computer will randomly choose
3. The result will be displayed showing what you and the computer choose
4. Your stats (Wins,Ties,Losses) are updated automatically
5. cLICK **Reset Stats** to start fresh

## Game Rules
- **Rock** beats **Scissors**
- **Scissors** beats **Paper**
- **Paper** beats **Rock**

## File structure
```
Root
├── Folder A
│   ├── File A1
│   └── File A2
├── Folder B
│   ├── Subfolder B1
│   │   ├── File B1a
│   │   └── File B1b
│   └── Subfolder B2
│       └── File B2a
└── Folder C
    └── File C1
```

## Technical Details
- **Backend**: Python Flask
- **Frontend**: HTML5, CSS3, Vanilla Javascript
- **Session Management**: Flask sessions stored in secure cookies
- **Game Logic**: Uses the existing `game.py` module

## Responsive Breakpoints
- **Desktop** (> 768px): Full-width layout with optimal button sizes
- **Tablet** (< 768px): Adjusted spacing and front sizes
- **Mobile** (< 480px): Compact layout with touch-optimized buttons

## Browser support
Works on all modern browsers:
- Chrome/Edge(latest)
- Firefox(latest)
- Safari(latest)
- Mobile browsers(IOS Safari, Chrome Mobile)

## Notes
- Session date is stored in secure cookies
- Change the `app.secret_key` in `app_flask.py` for production use
- The app runs by default on `0.0.0.0:5000` making it accesible from other devices on your network
