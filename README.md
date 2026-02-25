Readme
# 📁 File Creation Finder — FastAPI App
A lightweight FastAPI web app that scans one or more Windows drives (C:, D:, E:) for files created on a specific date and displays the results in a clean, browser-accessible interface.

## 🚀 Getting Started
### Prerequisites
- Python 3.10+
- FastAPI virtual environment set up (see below)
### 1. Create and activate the virtual environment
bash
mkdir FastAPI
cd FastAPI
python -m venv venv
venv\Scripts\activate

### 2. Install dependencies

bash
pip install fastapi uvicorn

### 3. Run the server
```bash
fastapi dev main.py --port 8001

The app will be available at:
- **App:** http://127.0.0.1:8001
- **API Docs:** http://127.0.0.1:8001/docs

> **Note:** Port `8001` is used to avoid conflicts if another FastAPI server is already running on the default port `8000`.
## 🖥️ How to Use
1. Open your browser and go to **http://127.0.0.1:8001**
2. Enter a date in `MM/DD/YYYY` format (e.g. `2/25/2026`)
3. Select one or more drives to scan (C:, D:, E:)
4. Click **Search Files**
5. Results are displayed grouped by drive, showing:
   - File name
   - Full file path
   - File size (KB)

## 📂 Project Structure
FastAPI/
│
├── venv/               # Virtual environment (excluded from version control)
├── main.py             # Main FastAPI application
└── README.md           # This file
## ⚙️ How It Works
### Endpoints
| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET | Home page with search form |
| `/search` | GET | Results page — accepts `target_date` and `drives` query params |

### Core Functions
#### `get_creation_date(filepath)`
Returns the creation date of a file as a `date` object. On Windows it uses `os.path.getctime()`, which returns the true file creation time. On Linux/macOS it falls back to `st_mtime`.
#### `scan_files(root_dir, target_date)`
Recursively walks a directory using `os.walk()`, comparing each file's creation date against the target date. Returns a list of matching files with their name, full path, size, and source drive.
## 🛡️ Directories Automatically Skipped
To avoid permission errors and irrelevant system files, the scanner skips the following folders:
| Folder | Reason |
|--------|--------|
| `.git`, hidden folders | Version control / system hidden dirs |
| `__pycache__` | Python bytecode cache |
| `venv` | Virtual environment packages |
| `node_modules` | Node.js packages |
| `System Volume Information` | Windows system folder (restricted) |
| `$RECYCLE.BIN` | Windows recycle bin (restricted) |
| `Windows` | OS system files |
| `ProgramData` | Application data (often restricted) |

## 🔍 Example Query

Searching for files created on `2/25/2026` across drives C: and D: will produce a URL like:
http://127.0.0.1:8001/search?target_date=2%2F25%2F2026&drives=C%3A%5C&drives=D%3A%5C

 
 

## ⚠️ Notes & Limitations
- **Windows only** for accurate creation dates. On Linux/macOS, modification time is used as a fallback since true creation time is not always available.
- **Scanning C:\\ can be slow** depending on the number of files. Consider scanning a specific subdirectory for faster results if needed.
- Files the current user does not have permission to read are silently skipped.
- If a selected drive (e.g. E:) does not exist on the machine, it is flagged in the results rather than causing a crash.


## 🧰 Dependencies
| Package | Purpose |
|---------|---------|
| `fastapi` | Web framework |
| `uvicorn` | ASGI server |

All part of the Python standard library otherwise (`os`, `platform`, `datetime`).
## 📄 License

This project is for personal/educational use.


Improvements 

Here's a solid list of improvements and features to consider for future versions:

---

## 🛠️ Bug Fixes & Reliability

- **Progress indicator** — Long scans on C:\\ give no feedback; add a loading spinner or progress bar so the user knows it's working
- **Scan timeout** — Add a configurable timeout to prevent the browser hanging indefinitely on very large drives
- **Better error messages** — Distinguish between "drive not accessible" vs "drive not found" vs "permission denied"
- **Handle network drives** — Currently only C:, D:, E: are supported; mapped network drives (e.g. Z:\\) could be auto-detected and added

---

## 🔍 Search Enhancements

- **Date range search** — Search between two dates (e.g. "files created between 2/1/2026 and 2/28/2026") instead of just a single day
- **Filter by file type** — Add a dropdown or text input to filter by extension (`.pdf`, `.py`, `.docx`, etc.)
- **Filter by file size** — Ignore files below or above a certain size (e.g. skip files under 1KB)
- **Search by modified date** — Option to switch between creation date, last modified date, and last accessed date
- **Subdirectory scan** — Let the user enter a specific folder path (e.g. `D:\Projects`) instead of scanning an entire drive
- **Filename keyword filter** — Add a search box to filter results by filename containing a keyword

---

## 📊 Results & Display

- **Sortable columns** — Allow clicking table headers (Name, Path, Size) to sort results client-side
- **Pagination** — If hundreds of files are returned, paginate results (e.g. 50 per page) instead of dumping everything at once
- **Export to CSV** — Add a "Download as CSV" button so results can be opened in Excel
- **Export to PDF** — Generate a printable PDF report of the results
- **File type icons** — Show a relevant icon next to each file based on its extension (📄 .docx, 🐍 .py, 🖼️ .png, etc.)
- **Group by folder** — Option to group results by their parent directory instead of a flat list
- **Total stats summary** — Show total size of all found files, not just individual sizes

---

## ⚡ Performance

- **Async scanning** — Use Python's `asyncio` or background tasks (`BackgroundTasks`) so the server stays responsive during long scans
- **Caching** — Cache results for the same date + drive combination so repeated searches are instant
- **Parallel drive scanning** — Scan C:, D:, and E: simultaneously using `concurrent.futures` instead of one at a time
- **Scan status endpoint** — Add a `/status` endpoint so the frontend can poll for scan progress (useful with async scanning)

---

## 🎨 UI / UX

- **Date picker** — Replace the text input with a proper calendar date picker widget
- **Dark mode** — Add a toggle for light/dark theme
- **Responsive design** — Make the layout mobile-friendly
- **Recently searched dates** — Store the last 5 searched dates in the browser and show them as quick-select buttons
- **Clickable file paths** — Make the path column a clickable link that opens the folder in Windows Explorer using a `file:///` URI

---

## 🔐 Security & Config

- **Config file** — Move settings like default drives, skipped folders, and port number into a `config.json` or `.env` file
- **Drive auto-detection** — Automatically detect which drives exist on the machine instead of hardcoding C:, D:, E:
- **Folder exclusion UI** — Let the user add/remove folders to skip from the interface rather than hardcoding them in the source
- **Authentication** — Add a simple password login if the app is ever exposed beyond localhost

---

## 📦 Project & Deployment

- **`requirements.txt`** — Add a requirements file so dependencies can be installed with one command (`pip install -r requirements.txt`)
- **Unit tests** — Write tests for `get_creation_date()` and `scan_files()` using `pytest`
- **Logging** — Log scan activity, errors, and results to a file for debugging
- **Package as executable** — Use `PyInstaller` to bundle the app as a standalone `.exe` so it can run without Python installed

 

