# F1 Save Tools

Edit F1 Manager 24 career saves (Compatible with the 2026 mod) as a normal SQLite database in VS Code. One Python script unpacks a save into an editable `.db`, then packs your edits back in, with a backup and safety checks first.

A personal tool for my own career saves. The game stores each career as a zlib-compressed block holding SQLite databases, so once it's unpacked any SQLite editor works on it.

**Stack:** Python (standard library only) · SQLite · VS Code tasks

## What it does

- **Unpack.** Finds the compressed block in a `.sav`, pulls out the live career database to `work/<slot>_db1.db`, and stamps it with a hash of the save it came from.
- **Edit.** Open the `.db` in VS Code's SQLite3 Editor and change cells, or run a query from `queries.sql`: set your balance, boost a driver's stats, read contracts with clean names, swap car 1 and car 2.
- **Install.** Repacks your database with the original career-start snapshot, checks the result decompresses correctly, and writes it in place of the game's save.
- **Setup helper.** `python save_tool.py setup` reads a save made during a race weekend and prints each car's perfect setup next to the current one.

Before installing, the script also:

- refuses while the game is running, so the game can't overwrite your edit
- asks first if you've played since unpacking, because installing would discard that progress
- refuses if the editor still has unsaved changes, and runs SQLite's `integrity_check`
- backs up the game's current save to `backups/`, keeping the newest 5 per slot

## Use it

You need Windows with F1 Manager 24, Python 3.11+ and VS Code. Install the recommended extensions when VS Code offers them (SQLite3 Editor and Python).

1. Save and quit the game to the desktop.
2. `Ctrl+Shift+P` → **Tasks: Run Task** → **Unpack save**, then type the slot (`save14` or `14`).
3. Open `work/save14_db1.db`. Pick a table, double-click a cell to edit, or run queries from `queries.sql`. `Ctrl+S` saves the `.db`.
4. `Ctrl+Shift+B` (**Repack & install**) with the same slot. You can keep the tab open, edit more and install again.
5. Load the save in the game. If Steam reports a cloud conflict, choose the **local** files.

From a terminal instead:

```bash
python save_tool.py list             # saves in the game folder
python save_tool.py unpack save14
python save_tool.py install save14
python save_tool.py setup            # newest save; or setup save17
```

Saves are read from `%LOCALAPPDATA%\F1Manager24\Saved\SaveGames`. Set `F1_SAVE_DIR` to use another folder. To undo an install, copy a file from `backups/` back into that folder and rename it to `save14.sav`.

## Useful tables

| What | Table | Key columns |
|---|---|---|
| Money | `Finance_TeamBalance` | TeamID, Balance |
| Your team | `Player` | TeamID |
| Teams | `Teams` | TeamID, TeamName |
| People | `Staff_BasicData` | StaffID, FirstName, LastName |
| Stats | `Staff_PerformanceStats` | StaffID, StatID, Val, Max (names in `Staff_Enum_PerformanceStatTypes`) |
| Driver traits | `Staff_DriverData` | Improvability, Aggression, Marketability |
| Contracts | `Staff_Contracts` | TeamID, PosInTeam, Salary, EndSeason |
| Staff role | `Staff_GameData` | StaffType: 0 Driver, 1 Tech Chief, 2 Race Eng, 3 Head of Aero, 4 Sporting Dir |
| Car parts | `Parts_Designs`, `Parts_Designs_StatValues` | stat names in `Parts_Enum_Stats` |
| Rules | `Regulations_Enum_Changes` | Name, CurrentValue |
| Facilities | `Buildings_HQ` | TeamID, BuildingType, DegradationValue |

## Layout

```
save_tool.py          unpack, install, list, setup
queries.sql           ready-made queries for the unpacked database
.vscode/tasks.json    Unpack save, Repack & install (Ctrl+Shift+B)
work/                 the database you're editing (git-ignored)
backups/              game saves from before each install (git-ignored)
```

## Known limits

- Built and tested on F1 Manager 24 only.
- Safe to edit: money, staff and driver stats, contracts, rules values. Car part performance is risky, and changing IDs breaks the save.
- Only the live career database is editable. The career-start snapshot is copied from the game's save unchanged.
