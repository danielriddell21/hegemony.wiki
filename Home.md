# hegemony

> *n.* dominance of one power over the rest — here, argued out on a grid.

A territory-war simulation where competing algorithms fight to control a shared grid.

hegemony pits pluggable strategies against each other on a shared grid: factions expand, attack, and defend to claim territory. Run a batch tournament headlessly, or watch a single match in the GUI.

## Commands

| Command | Wiki page | Description |
|---|---|---|
| `hegemony headless` | [hegemony headless](hegemony-headless) | Run a batch tournament across strategies and print a result table |
| `hegemony run` | [hegemony run](hegemony-run) | Watch a match in the GUI — war map and leaderboard in separate windows |
| `hegemony evolve` | [hegemony evolve](hegemony-evolve) | Search weights for the Evolved strategy and print the best vector |

All three share the same [simulation parameters](Simulation-parameters).

## Install

### Homebrew

```bash
# headless CLI
brew install danielriddell21/tap/hegemony

# GUI
brew install --cask danielriddell21/tap/hegemony
```

### Go install

```bash
go install github.com/danielriddell21/hegemony/cmd/hegemony@latest
```

A `go install` build is headless only — the GUI sits behind the `ebiten` build tag. See [hegemony run](hegemony-run).

## Links

- [GitHub](https://github.com/danielriddell21/hegemony)
- [License](https://github.com/danielriddell21/hegemony/blob/trunk/LICENSE)
