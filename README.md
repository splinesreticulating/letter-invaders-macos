# Letter Invaders - macOS Port

A classic typing game to help improve your typing skills, now running on macOS.

## About

Letter Invaders is based on the 1980s PC game "Letter Invaders," which was itself inspired by Space Invaders. Words fall from the top of the screen, and you must type them correctly before they reach the bottom. It's a fun way to practice typing skills!

This is a port of the original UNIX version to modern macOS, with fixes for C99+ compatibility and optimizations for 1-3 letter words to make it more suitable for quick typing practice.

## Original Authors & Credits

**Original Game (1991):**
- Larry Moss (lm03_cif@uhura.cc.rochester.edu) - Original UNIX version
- Brent J. Nordquist (brent@limabean.veggard.mn.org) - Amiga version, bug fixes, improvements

**Contributors:**
- Chris Uppal (chrisu@sco.com) - Variable speed words, SYSV compatibility, performance improvements
- Brad Keister (keister@poincare.phys.cmu.edu) - MS-DOS port, handicap option
- Adrian Godwin (agodwin@acorn.co.uk) - System V r2 port, -s and -d options
- David C Sterratt - Maintained version at https://github.com/davidcsterratt/letter-invaders
- D. A. Gwyn - usleep() implementation
- Kim Storm - nn code reference for termcap usage

**macOS Port (2025):**
- Updated for modern macOS with BSD/ncurses support
- Fixed C99+ compatibility issues
- Added 1-3 letter word dictionary and configuration

## Installation

### Prerequisites
- macOS with Xcode Command Line Tools
- gcc (comes with Xcode CLT)
- Dictionary file at `/usr/share/dict/words` (standard on macOS)

### Build

```bash
make
```

The binary will be created as `letters`.

## Usage

```bash
# Run with default settings (uses system dictionary)
./letters

# Run with 1-3 letter words dictionary (great for kids!)
./letters -dshort_words.txt

# Run in quiet mode (no beeping)
./letters -q

# Start at a specific level
./letters -l3

# Use custom dictionary
./letters -d/path/to/wordlist.txt

# Use specific characters for random words
./letters -sabcdefg
```

## Game Controls

- **Type letters** - Type the falling words before they reach the bottom
- **Ctrl+C** - Pause/Exit (prompts before exiting)
- **Ctrl+L** - Redraw screen
- **Ctrl+N** - Skip to next level
- **Ctrl+Z** - Suspend (job control)

## Command Line Options

- `-q` - Quiet mode (no beep)
- `-b` - Beep when words are completed or mistyped
- `-h` - Show high scores
- `-l#` - Start at level # (e.g., `-l5` for level 5)
- `-H#` - Apply handicap to slow down word speed
- `-ddictionary` - Use alternate dictionary file
- `-sstring` - Generate words from specific character string

## Features

- Progressive difficulty - Words fall faster as you advance
- Score tracking with high score table
- WPM (words per minute) calculation
- Bonus rounds every 3 successful rounds
- Shorter words fall faster than longer ones
- Smart word matching (matches partial input)

## macOS-Specific Changes

This port includes:
- BSD/ncurses compatibility (instead of termcap)
- C99+ standard compliance fixes
- Modern compiler warning fixes
- `unistd.h` includes for POSIX functions
- Proper function prototypes and return types
- Renamed `pause()` to `game_pause()` (system function conflict)
- Updated Makefile for macOS paths

## Files

- `letters` - The game executable
- `short_words.txt` - Dictionary of 1,639 words (1-3 letters)
- `letters.high` - High score file (created on first run)

## License

Please put this on as many different machines as you like. If you make changes or bug fixes, please share them. Feel free to use the entire program or portions of it in any way you like as long as the original authors get credit for what they've done.

## See Also

**Modern Go Version:** For a modern rewrite using Go and the Bubble Tea framework (~300 lines vs ~2000+ lines of C), check out:
https://github.com/splinesreticulating/letter-invaders-go

## Bugs

"Transmogrifier" doesn't appear frequently. (This is a feature, not a bug!)
