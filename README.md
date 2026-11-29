# Stars API — PRO-C136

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

The name lookup currently indexes each record with the query value as a key. Correct it to compare against the record’s name field before using `/star`.
