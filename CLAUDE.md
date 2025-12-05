# ChromePuzzles - Chess Training Platform

## Project Overview

ChromePuzzles is a web-based chess training platform featuring two primary components:
1. **Chess Puzzle System**: Interactive tactical puzzles with rating system
2. **Opening Learning System**: Progressive chess opening training with interactive move choices

The application is built with HTML, CSS, and JavaScript, using chess.js and chessboard.js for chess functionality, with jQuery for DOM manipulation.

## Architecture

### Main Components

- **index.html**: Main puzzle interface with chessboard, puzzle info, and controls
- **openings.html**: Opening learning system with interactive move selection
- **js/main.js**: Core puzzle logic, rating system, move validation
- **js/openings.js**: Opening learning system logic, move selection algorithms
- **js/ui.js**: UI utilities and modal functionality
- **styles.css**: Responsive styling for both systems

### Key Features

#### Puzzle System
- Over 100,000 tactical puzzles from Lichess database
- Dynamic puzzle selection based on user rating
- Pre-move functionality allowing moves when not your turn
- Hint system with rating penalties
- Success/failure tracking with rating adjustments
- Local storage for progress preservation

#### Opening Learning System
- Interactive move selection with multiple-choice format
- Color preference selection (white, black, or both)
- Multiple-choice learning with two options per move
- Automatic progression through opening lines
- Progress tracking for openings and variations
- Review system for mastered moves

## File Structure

```
ChromePuzzles/
├── index.html          # Main puzzle interface
├── openings.html       # Opening learning interface
├── styles.css          # Global styling
├── puzzles.txt         # Puzzle database (100k+ puzzles)
├── best_chess_openings.json     # Opening data
├── evaluated_openings.json      # Opening evaluation data
├── js/
│   ├── main.js         # Puzzle system logic
│   ├── openings.js     # Opening learning system
│   └── ui.js           # UI utilities
├── images/             # Chess piece images
├── Sounds/             # Audio files for moves
└── QWEN.md             # This file
```

## Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Chess Logic**: chess.js (chess library)
- **Chess Board**: chessboard.js (visualization)
- **UI Framework**: jQuery
- **Animations**: CSS animations and transitions
- **Audio**: HTML5 Audio API
- **Storage**: LocalStorage API

## Data Sources

- **Puzzles**: puzzles.txt (formatted as: ID,FEN,moves,rating,rating_deviation,plays,themes)
- **Openings**: JSON files with opening names, moves, variations, and play statistics

## Building and Running

The application is client-side only and can be run directly in a browser:

1. **Local Development**: Open `index.html` or `openings.html` in any modern browser
2. **Web Server**: Deploy all files to a web server (no backend required)
3. **Chrome Extension**: The project appears to be designed as part of a Chrome extension called "ChessBreak"

### Key Dependencies (via CDN)
- jQuery 3.6.0
- Chess.js 0.10.3
- Chessboard.js 1.0.0
- Anime.js 3.2.1 (for animations)

## Development Conventions

- **Code Style**: Standard JavaScript with clear function organization
- **Naming**: Descriptive function and variable names with camelCase
- **Comments**: JSDoc-style comments for complex functions
- **Error Handling**: Try-catch blocks with user-friendly error messages
- **Responsive Design**: Mobile-friendly layout with CSS media queries
- **Accessibility**: Semantic HTML and keyboard navigation support

## Configuration

The application uses several constants defined in the JavaScript files:
- Default rating: 650
- Rating range for puzzle selection: ±200
- Success points: 10
- Failure points: 5
- Hint penalty: 5 rating points

## Data Storage

User progress is stored locally in the browser:
- Puzzle rating and solved count
- Completed puzzles (to avoid repetition)
- Current position in opening learning
- Opening progress and mastered lines

## Key Algorithms

### Puzzle Selection Algorithm
1. Load puzzles from puzzles.txt or fallback to embedded puzzles
2. Filter puzzles within rating range (±200) of user rating
3. Randomly select from suitable puzzles
4. If no suitable puzzles, use fallback puzzle

### Opening Learning Algorithm
1. Present two move options at each position
2. One option is correct from current opening line
3. One option is incorrect (from other opening or random legal move)
4. Track successful completions (requires 2 correct attempts per move)
5. Progress to next move after 2 successful completions

## Known Features

- **Premove functionality**: Allows moves when not your turn
- **Hint system**: Visual highlighting of correct piece with rating penalty
- **Success animations**: Countdown timer and rating change animations
- **Sound effects**: Move sounds and success/failure indicators
- **Color customization**: Randomized button colors for move selection
- **Progress tracking**: Detailed statistics for both systems
- **Responsive design**: Works on desktop and mobile devices

## Privacy and Data Usage

The application is privacy-focused:
- No data is transmitted to external servers
- All data stored locally in browser's localStorage
- No tracking or analytics implemented
- Third-party ads may use cookies (Google Ads)

## Troubleshooting

- If puzzles don't load, check if puzzles.txt is accessible
- If the board doesn't render, verify all CDN resources are loaded
- For opening learning issues, ensure JSON files are properly formatted
- Local storage may need clearing if progress tracking is corrupted

---

# ChessBreak Chrome Extension:
"D:\Extensions\ChessBreak"
# ChessBreak Extension - QWEN Context

## Project Overview

ChessBreak is a Chrome browser extension that provides chess puzzles while browsing. The extension opens a chess puzzle every few websites to help users maintain their chess skills during regular browsing. It's a browser extension with manifest version 3 that integrates with an external chess puzzle service.

### Key Features
- Automatically opens chess puzzles after a configurable number of website visits
- Configurable puzzle frequency through a popup interface
- Option to exclude specific websites from puzzle triggering
- Toggle to enable/disable the extension
- Configurable starting rating and ability to continue after puzzle failure
- Rating tracking system that persists through Chrome storage

### Architecture
The extension consists of three main components:
1. **Background script** (`background.js`) - Handles website visit tracking, puzzle triggering, and state management
2. **Content script** (`content.js`) - Runs on puzzle website to detect puzzle completion and extract rating
3. **Popup interface** (`popup.html`, `popup.js`) - Provides user settings and controls

### External Service
The extension integrates with an external chess puzzle service at `https://chessbreakpuzzles.onrender.com/` to serve puzzles to users.

## File Structure

```
D:\Extensions\ChessBreak\
├── background.js          # Main background service worker
├── content.js            # Content script for puzzle detection
├── manifest.json         # Extension manifest
├── popup.html            # Settings UI
├── popup.js              # Popup functionality
├── CLAUDE.md             # Project documentation
└── logos/
    ├── ChessPauseLogo128.png
    ├── ChessPauseLogo16.png
    └── ChessPauseLogo48.png
```

## Key Files and Their Functions

### `manifest.json`
- Defines the extension with manifest version 3
- Specifies required permissions (tabs, storage, activeTab)
- Configures background service worker, popup, and content script
- Defines extension icons and action properties

### `background.js`
- Tracks website visits and manages puzzle scheduling
- Handles communication between extension components
- Manages user settings and preferences storage
- Controls puzzle tab opening and switching

### `content.js`
- Detects puzzle completion on the chess puzzle website
- Extracts and reports user rating back to background script
- Uses MutationObserver for efficient DOM monitoring
- Implements timeout fallback for puzzle completion

### `popup.html` / `popup.js`
- Provides user interface for configuring the extension
- Controls include puzzle frequency, excluded websites, and ratings
- Saves settings to Chrome storage and communicates with background script

## Development and Configuration

### Building and Running
1. Load the extension in Chrome:
   - Open `chrome://extensions/`
   - Enable "Developer mode"
   - Click "Load unpacked" and select this directory

### Settings Management
- Puzzle frequency (default: every 3 websites)
- Excluded websites list (comma-separated domains)
- Continue on puzzle failure option
- Starting rating configuration
- Extension enable/disable toggle

### Storage Keys Used
- `searchInterval` - Number of sites between puzzles
- `excludedWebsites` - Comma-separated list of excluded domains
- `continueOnFailure` - Whether to continue after puzzle failure
- `extensionEnabled` - Whether the extension is active
- `currentRating` - Current user rating from puzzles
- `startingRating` - Initial rating when starting to use the extension

### Security Considerations
- Content Security Policy limits script sources to 'self'
- Permissions limited to essential browser APIs
- External puzzle service runs on a dedicated domain

## User Interaction Flow

1. User configures settings via popup (frequency, exclusions, etc.)
2. Extension tracks website visits while browsing
3. After configured number of unique websites, opens puzzle tab
4. Content script detects puzzle completion/success or failure
5. Updates user's rating and returns to original browsing
6. Continues cycle based on remaining settings

## Contact Information
- Support: ChessPauseContactUs@gmail.com

## Additional Notes
- The extension uses a 5-minute timeout for puzzle completion
- Supports rating persistence to maintain skill level across sessions
- Includes visual elements with a chess-themed UI and golden/yellow color scheme