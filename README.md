# Robin

Robin is a terminal application that plays song lyrics with a typewriter effect: each character and each line appears at its own speed. Songs are plain JSON files, so you can add your own.

> **Status:** works. Choosing a song and playing its lyrics are complete, with two sample songs. It shows text only and plays no sound, see [Known Limitations](#known-limitations).

## Technical Specifications

* **Language:** [Go](https://go.dev/) 1.25+
* **Terminal UI:** [Bubble Tea](https://github.com/charmbracelet/bubbletea) (Model-View-Update)
* **Data:** JSON files, no database
* **Architecture & Pattern:** Repository pattern for reading songs

## Features

1. **Song list:** choose a song with the keyboard.
2. **Typewriter effect:** every line has its own typing speed and its own pause, so the text can follow the rhythm of the song.
3. **Songs as data:** every JSON file in `songs/` appears in the list, without changing the code.
4. **Back to the list:** when a song ends, the list opens again.

## Project Structure

```text
robin/
├── internal/
│   ├── model/           # Song and lyric line
│   ├── player/          # Typewriter effect
│   ├── repository/      # Reads the songs from JSON files
│   └── ui/              # Song list and key bindings
├── songs/               # One JSON file per song
├── main.go              # Entry point: list, play, back to the list
├── go.mod
└── LICENSE
```

## Getting Started

**Prerequisites:** Go 1.25 or newer, and a terminal that supports ANSI escape sequences.

```bash
git clone https://github.com/HanashiroYuriku/robin.git
cd robin
go run .
```

## Usage

| Command | Purpose |
| --- | --- |
| `go run .` | Start the application |
| `go build -o robin .` | Build a program you can start with `./robin` (on Windows, use `-o robin.exe`) |

Start it from the root of the repository, because it reads the songs from `./songs`.

### Key Bindings

| Key | Action |
| --- | --- |
| `↑` or `k` | Move up |
| `↓` or `j` | Move down |
| `Enter` | Choose the song, then press it again to play |
| `q` or `Ctrl+C` | Quit |

While a song is playing, only `Ctrl+C` stops it.

### Example Output

```text
Select Song:

> My Love - Westlife
  Shape of My Heart - Backstreet Boys

(q: Quit)
```

## Configuration

To add a song, put a JSON file in `songs/`:

```json
{
  "id": "unique-slug",
  "title": "Song Title",
  "artist": "Artist Name",
  "lyrics": [
    {
      "text": "Lyric line",
      "char_delay": 0.08,
      "line_pause": 0.5
    }
  ]
}
```

| Field | Purpose |
| --- | --- |
| `id` | Unique name of the song |
| `title`, `artist` | Shown in the list and above the lyrics |
| `description` | Optional, not shown yet |
| `text` | One line of the lyrics |
| `char_delay` | Seconds between two characters |
| `line_pause` | Seconds to wait after the line |

## Development

| Command | Purpose |
| --- | --- |
| `go build ./...` | Compile everything |
| `go vet ./...` | Look for common mistakes |
| `gofmt -w .` | Format the code |

### Pre-Push Checklist

Before committing and pushing, run the verification suite locally:

```bash
# 1. Format the code
gofmt -w .

# 2. Compile and look for common mistakes
go build ./...
go vet ./...
```

## Known Limitations

* There is no sound; only the lyrics are shown.
* Pressing `q` after choosing a song still plays that song.
* Pressing `Enter` with an empty `songs/` folder crashes the application.
* A file with invalid JSON is skipped without a message.
* There are no tests yet.

## License

[MIT](LICENSE)

## Credits & Acknowledgements

* **Hanashiro Yuriku | Dionisius Geovanni Caesario**
* Gemini
* **Claude Code** - *AI Pair Programmer*
  Checked this README against the code and brought it into the shared format.
* **Yuriku & Agents** - *Personal AI team, powered by Claude*
  Tokiha (Application Maintainer): checks this README against the shared format, and its entry in the shared project list.

**Disclaimer:** *The name Robin is inspired by the character of the same name from the Penacony region in Honkai: Star Rail. This project is open-source, purely for personal/educational purposes, and is not affiliated with, endorsed, or sponsored by HoYoverse/Cognosphere.*
