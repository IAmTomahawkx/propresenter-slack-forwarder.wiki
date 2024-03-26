## Environment setup
- Using python 3.11, create a virtual environment with `python3.11 -m venv venv`.
- Activate the created venv with `. venv/bin/activate`.
- Install the development requirements with `pip install -r requirements.txt`.

## Building to .app
- Install `nuitka` from pip with `pip install nuitka`
- a build script is included for easy compilation. Simply run `. ./nuitka-build.zsh` to create an executable.

### notes
- Nuitka only supports Python 3.4 — 3.11
- Cross-compiling not supported, must build on arm64 or x86_64 directly

## Running locally
Simply run `main.py` with the activated virtual environment (venv).