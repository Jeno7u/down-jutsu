# DownJutsu

Terminal Scraper app for downloading anime from [https://jut.su](https://jut.su).

---

## Requirements

- **Python** (official download page [https://www.python.org/downloads/](https://www.python.org/downloads/))

---

## Verify Installation of Requirements

```bash
python --version
```

Output should be like:
```bash
Python 3.13.2
```

---

## Installation

1. Creating and activating venv (optional)

    **Creating venv**:

    ```bash
    python -m venv env
    ```

    **Activating venv**:

    | Platform | Shell     | Command to activate virtual environment|
    |----------|-----------|----------------------------------------|
    | POSIX   | bash/zsh   | `$ source env/bin/activate`            |
    |         | fish       | `$ source env/bin/activate.fish`       |
    |         | csh/tcsh   | `$ source env/bin/activate.csh`        |
    |         | pwsh       | `$ env/bin/Activate.ps1`               |
    | Windows | cmd.exe    | `C:\> env\Scripts\activate.bat`        |
    |         | PowerShell | `PS C:\> env\Scripts\Activate.ps1`     |


2. Installing packages

    ```bash
    pip install -r requirements.txt
    ```

3. Running app

    After successfully installing all requirements:

    ```bash
    python code/main.py
    ```

---

## Tech Stack

**Language**: Python

**Libraries**: requests, bs4, fake-useragent, python-cfonts, colorama

---

## License

This project is licensed under the [MIT License](LICENSE).