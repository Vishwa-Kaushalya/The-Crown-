# The Crown

A live tournament management dashboard for debate competitions. Built with Flask and vanilla Tailwind CSS, it handles candidate registration, preliminary rounds, outround brackets, scoring, and a public Hall of Fame — all from a single-page admin interface with no database required.

---

## Features

- **Live Leaderboard** — real-time rankings sorted by wins then total marks, with outround team indicators
- **Preliminary Rounds** — create matches (R1–R6), assign rooms, attach motions, score teams, and undo rounds
- **Outround Bracket** — form permanent teams, run Octofinals through Finals, track eliminations
- **Multi-Tournament Workspaces** — run multiple tournaments concurrently; switch the live tournament instantly without deleting any data
- **Hall of Fame** — archive completed tournaments as immutable public snapshots
- **Motion Repository** — draft and publish motions per round; attach them to matches at creation time
- **Official Timer** — configurable countdown timer with bell presets, shareable via `/timer`
- **Live Dashboard** — public screen showing top 10 candidates and all pending matches (`/live`)
- **Audit Log** — full action history with timestamps, filterable and printable
- **Role-based Access** — master admins have full system control; regular admins handle match operations only

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3 / Flask |
| Frontend | Jinja2 templates + Tailwind CSS (CDN) |
| Storage | JSON flat files (no database) |
| Fonts | Playfair Display, Inter, JetBrains Mono (Google Fonts) |
| Charts | Chart.js (CDN) |

---

## Getting Started

```bash
# 1. Clone the repo
git clone https://github.com/your-org/the-crown.git
cd the-crown

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
python app.py
```

The app starts on **http://localhost:5001** by default.

---

## Project Structure

```
The-Crown/
├── app.py                      # Flask app — all routes and business logic
├── requirements.txt
├── templates/
│   ├── index.html              # Public leaderboard
│   ├── matches.html            # Prelim rounds + outround summary (admin)
│   ├── outrounds.html          # Outround bracket management (admin)
│   ├── score.html              # Prelim match scoring form
│   ├── outround_score.html     # Outround match scoring form
│   ├── leaderboard_outrounds.html  # Top-16 outround progression view
│   ├── candidate_profile.html  # Individual candidate match history
│   ├── live_dashboard.html     # Public live screen (/live)
│   ├── timer.html              # Official countdown timer
│   ├── login.html              # Admin login
│   ├── admin_users.html        # User management (master only)
│   ├── admin_settings.html     # Tournament workspaces + archive settings (master only)
│   ├── motions.html            # Motion repository (master only)
│   ├── audit_log.html          # Audit log viewer
│   ├── audit_print.html        # Printable audit log
│   ├── hall_of_fame.html       # Public archive gallery
│   └── hall_of_fame_view.html  # Individual archived tournament view
└── data/
    ├── admins.json             # Admin accounts and roles
    ├── master_data.json        # Legacy file (migrated automatically on first run)
    ├── motions.json            # Motion repository
    ├── timer.json              # Timer presets
    ├── audit_log.json          # Action audit trail
    ├── archives_index.json     # Hall of Fame index
    ├── archives/               # Immutable tournament snapshots (Hall of Fame)
    ├── tournaments_index.json  # Active workspace pointer + all workspace metadata
    └── tournaments/            # One JSON file per tournament workspace
```

---

## Admin Roles

| Role | Access |
|------|--------|
| `admin` | Register candidates, create/score matches, reset rounds, manage outround teams and timer presets |
| `master` | Everything above + manage admin users, motions, tournament workspaces, archives, audit log, and system settings |

Log in at `/login`. The default master account credentials are stored in `data/admins.json`.

---

## UI Design

The interface is built around a dark, high-contrast theme with amber gold as the primary accent. All public-facing pages share a consistent design language.

### Leaderboard (`/`)

- **Hero header** — tournament title, live candidate count, and qualified count displayed above the table
- **Tiered rank badges** — rank #1 gets a gold gradient circle with a glow; #2 silver; #3 bronze; all others are a plain muted number
- **Row colour treatments** — top 3 rows each have a unique colour tint (gold/silver/bronze fade). Ranks 4–16 have a subtle amber left border. The visual hierarchy is immediately readable without scanning numbers
- **Win pips** — each win is shown as a glowing green dot out of 6 (e.g. `● ● ● ○ ○ ○`) rather than just a number
- **Marks bar** — a thin progress bar under each total score shows that candidate's standing relative to the top score
- **Staggered entrance animation** — rows animate in sequentially on load (30ms delay per row) so the leaderboard builds itself rather than appearing all at once
- **Gradient chart** — the speaker points bar chart uses a top-to-bottom amber gradient fill and shows aliases as labels

### Matches (`/matches`)

- **Pending match glow** — pending match cards pulse with a soft amber `box-shadow` so live matches are immediately distinguishable from completed ones
- **VS column** — the VS element is a full-height column with gradient rules above and below leading into a gold badge, styled like a real competition scorecard
- **Proposal / Opposition labels** — team sides are labelled by their debate role rather than generic "Team 1 / Team 2", with blue and red tints respectively
- **Winner banner** — completed matches show a green winner confirmation strip at the bottom of the card
- **Round ghost text** — each round section has its name rendered as large faded background type (e.g. a giant `R3`) alongside a gradient rule, making section breaks dramatic and clear
- **Restrained reset button** — the dangerous reset action is a small, low-contrast button at the bottom of the admin panel rather than a large red button competing with the submit action

### General

- **No emoji in navigation** — all nav links use inline SVGs instead of emoji for a cleaner, more professional look
- **Noise texture overlay** — a subtle SVG fractal noise layer sits over the background for depth
- **Ambient gradient blobs** — soft radial gradients behind the content give pages dimensionality without being distracting
- **Consistent dark base** — all pages use `#080c14` as the base background (deeper than the previous `#0f172a`) with glassmorphism cards

---

## Tournament Lifecycle

### Running a Tournament

1. Log in as a master or admin.
2. On the **Matches** page, register candidates and create preliminary matches (R1–R6).
3. Score each match via the scoring form — wins and marks are tracked automatically.
4. On the **Outrounds** page, form permanent teams from the top-16 and schedule Octofinals → Finals.
5. Score outround matches; eliminated candidates are tracked automatically.

### Multi-Tournament Workspaces

The Crown supports multiple concurrent tournament workspaces. Only one workspace is **active** (shown on the public leaderboard and all public URLs) at any time. From **Master Settings → Tournament Workspaces**, a master admin can:

- **Create** a new empty workspace at any time
- **Activate** any workspace to make it the live public tournament
- **Delete** any inactive or archived workspace permanently

### Archiving a Completed Tournament

In **Master Settings → End of Tournament Actions**, use **Archive & Close** to:

1. Freeze the current tournament's data as an immutable snapshot in the Hall of Fame
2. Automatically mark the current workspace as archived
3. Create and activate a fresh new workspace ready for the next tournament

The archived tournament remains permanently viewable at `/hall_of_fame`.

### Reset Options

| Action | Effect |
|--------|--------|
| Reset Tournament (Matches page) | Clears all rounds and scores; keeps the candidate roster |
| Reset Outrounds (Outrounds page) | Clears outround matches, teams, and elimination flags only |
| Factory Reset (Master Settings) | Wipes all data in the active workspace including the roster |

---

## Public Routes

| URL | Description |
|-----|-------------|
| `/` | Live leaderboard |
| `/matches` | Prelim and outround match overview |
| `/matches/outrounds` | Outround bracket |
| `/leaderboard/outrounds` | Top-16 progression leaderboard |
| `/candidate/<name>` | Individual candidate profile and match history |
| `/live` | Public live screen (top 10 + pending matches) |
| `/timer` | Official countdown timer |
| `/hall_of_fame` | Archived tournament gallery |
| `/hall_of_fame/<id>` | View a specific archived tournament |

---

## Data Storage

All data is stored as JSON flat files in the `data/` directory — no external database is required. Each tournament workspace lives in `data/tournaments/<id>.json` and shares the same schema:

```json
{
  "Candidates": {
    "Alice": { "Candidate Name": "Alice", "Alias": "A", "Wins": 3, "R1": 75.5, ... }
  },
  "Rounds": {
    "R1": [ { "id": "abc12345", "team1": [...], "team2": [...], "status": "Completed", ... } ],
    "Octofinals": [ { "id": "...", "is_outround": true, "team1_leader": "Alice", ... } ]
  },
  "OutroundTeams": {
    "Alice": { "Leader": "Alice", "Supporters": ["Bob", "Carol"] }
  }
}
```
