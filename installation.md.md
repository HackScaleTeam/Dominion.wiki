# Installation

## Requirements
- Python 3.11 (via Wine for Windows builds)
- PyInstaller
- Required Python packages:
  - requests
  - pynput
  - thread6

## Quick Setup
```bash
git clone https://github.com/HackScaleTeam/Dominion.git
cd Dominion

# Example for Linux:
python3 setup.py --webhook <YOUR_WEBHOOK> --linux

# Example for Windows:
python3 setup.py --webhook <YOUR_WEBHOOK> --windows



---

###  ** build-instructions.md**
```markdown
# Build Instructions

1️⃣ Run `setup.py`  
2️⃣ Provide your Discord webhook URL and interval.
3️⃣ The script checks Wine & Python, installs dependencies if missing.
4️⃣ It builds the binary inside `/dist/`.

**Run the binary:**
```bash
cd dist/
./start       # for Linux
start.exe     # for Windows
yaml
Copy
Edit

---

###  ** how-it-works.md**
```markdown
# How it Works

- `keylogger.py` handles keystroke logging.
- `start.py` runs the logger with your provided webhook and interval.
- Logs are sent automatically to your Discord webhook.
- Data is NOT stored locally.

 Educational proof-of-concept only.
