# Stars API

A Flask server provides a list of stars at `/` and a name-based lookup at `/star?name=...`.

## Setup and usage

Use Python 3 and run commands from the repository root. A virtual environment keeps the project dependencies isolated.

The local `data.py` module provides the catalog. Open the development server URL printed in the terminal.

```sh
python -m pip install flask
python main.py
```

## Repository contents

- [data.py](data.py)
- [main.py](main.py)
