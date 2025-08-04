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
