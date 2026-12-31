# Pokédex CLI

A command-line Pokédex written in Go. Explore locations, catch Pokémon, and look up their stats using data from the [PokéAPI](https://pokeapi.co/). I built it for a [Boot.dev](https://www.boot.dev) course.

## Run it

You need Go 1.25 or later.

```bash
git clone https://github.com/dlashock/Pokedex.git
cd Pokedex
go run .
```

## Commands

| Command | What it does |
|---|---|
| `map` | Shows the next 20 locations |
| `mapb` | Shows the previous 20 locations |
| `explore <area>` | Lists the Pokémon in a location |
| `catch <pokemon>` | Tries to catch a Pokémon |
| `inspect <pokemon>` | Shows the stats of one you've caught |
| `pokedex` | Lists everything you've caught |
| `help` | Lists the commands |
| `exit` | Quits |

Your collection lasts until you quit. It isn't saved to disk.

## Example

```
Pokedex > explore pastoria-city-area
Exploring pastoria-city-area...
Found Pokemon:
 - tentacool
 - tentacruel
 - magikarp
 - gyarados

Pokedex > catch magikarp
Throwing a Pokeball at magikarp...
magikarp was caught!
You may now inspect it with the inspect command
```

## How it works

- **Caching:** API responses are kept in memory, so repeat lookups don't call the API again. A background goroutine checks every 2 minutes and removes entries older than that. A mutex keeps access to the cache thread-safe.
- **Catching:** the odds depend on a Pokémon's base experience. The weakest are caught about 95% of the time and the strongest about 15%.

| Path | Contents |
|---|---|
| `main.go`, `input.go` | The prompt and input handling |
| `commands.go` | The commands |
| `internal/api/` | PokéAPI requests |
| `internal/pokecache/` | The cache |

## Tests

```bash
go test ./...
```
