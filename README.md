# Practice_PP2

Coursework and practice projects from **Programming Practice 2 (PP2)** at Kazakh-British Technical University (KBTU) — Python fundamentals through applied mini-projects: OOP, file handling, databases, and Pygame games.

## 📁 Repository Structure

| Folder | Topic | Highlights |
|---|---|---|
| `Practice-01` | Python basics | Variables, data types, lists, indentation |
| `Practice-02` | Control flow | If/else, boolean logic, loops (`for`, `while`, `break`/`continue`) |
| `Practice-03` | OOP & functional tools | Classes, inheritance, `super()`, lambda functions (`map`/`filter`/`sorted`) |
| `Practice5` | Regex practice | Parsing receipt data with regular expressions |
| `Practice6` | File & directory handling | Read/write/copy/delete files, `enumerate`/`zip`, built-in functions |
| `Practice7` | Databases | PostgreSQL integration — creating tables, inserting from CSV/user input |
| `Practice9` | Pygame — graphics & I/O | Animated clock, moving ball, simple music player |
| `Practice10` | Pygame — games | Snake, Paint, Racer (base versions) |
| `TSIS` | Pygame — games | Snake, Paint, Racer |
| `TSIS2/TSIS1` | Database app | Phonebook (PostgreSQL + CSV/JSON import-export) |
| `TSIS2/TSIS2` | Extended Paint app | Multi-shape drawing, flood fill, text tool, save-to-PNG |
| `TSIS2/TSIS3` | Extended Racer game | Menus, leaderboard, power-ups, difficulty scaling, persistence |

Each project folder that includes its own `README.md` has more detail on setup and controls.

## 🛠 Tech Stack

- **Python 3**
- **Pygame** — game/graphics projects
- **PostgreSQL** (via `psycopg2`) — database projects
- Standard library: `re`, `csv`, `json`, `os`

## 🚀 Running the Projects

**Pygame projects** (Snake, Paint, Racer, etc.):
```bash
pip install pygame
python main.py
```

**Database projects** (Practice7, TSIS1 Phonebook):
```bash
pip install psycopg2
python create_tables.py
```
> Requires a local PostgreSQL instance. Copy the `.ini` config template, then fill in your own credentials — do not commit real database passwords.

## 📌 Notes

- This repo is a running log of coursework, not a single production project — quality and completeness vary by folder as skills progressed through the course.

## 👤 Author

Nurassyl — Mechatronics & Robotics Engineering student at KBTU.
