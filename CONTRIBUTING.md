# Contributing to Discordify

Thanks for helping make Discordify better. Bug reports, ideas and pull requests are all welcome.

## Reporting a bug

Open an issue and include:

- your Windows version (10 or 11) and your GPU, if you have one;
- the Discordify version (shown in the window title or the release you downloaded);
- what you dropped in (resolution, frame rate, length and size of the video);
- what you expected and what happened instead.

Please don't attach private videos. A short description of the clip is usually enough.

## Working on the code

Discordify targets Windows 10 and 11, 64-bit, with Python 3.11.

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python build.py
```

Run the app from source with `python src/discordify.py`.

Before opening a pull request, run the tests:

```powershell
.venv\Scripts\python tests\test_compression.py
.venv\Scripts\python tests\test_encoding.py
.venv\Scripts\python tests\test_drag.py
.venv\Scripts\python tests\test_shell.py
```

## Pull requests

- Keep each pull request focused on one change.
- Describe what changes for the user, and how you tested it.
- New code is licensed under [GPL-3.0-or-later](LICENSE), like the rest of the project.
