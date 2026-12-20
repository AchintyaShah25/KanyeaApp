# KanyeaApp

## TL;DR
A tiny Tkinter desktop app that shows a random Kanye West quote every time you click the button.

## What
A 300×414 window that shows a quote on a background image. Clicking the Kanye image button fetches a new quote from the public [kanye.rest](https://api.kanye.rest) API. A quote is also loaded on startup.

## Why
A learning project built while following Angela Yu's *100 Days of Code: The Complete Python Pro Bootcamp*, to practise calling a REST API and showing the result in a Tkinter GUI.

## How

### Data
- Quotes come live from `https://api.kanye.rest` (JSON field `quote`). Nothing is stored.
- Assets: `background.png`, `kanye.png`.

### Approach
- `get_quote()` calls the API with `requests`, raises on HTTP errors and updates the canvas text item.
- Tkinter `Canvas` + `Button` layout with `grid`.

### Tech stack
Python 3.11 (from the PyCharm project config), Tkinter, requests.

## Results
No metrics. This is an interactive app.

<img src="screenshots/app.png" alt="KanyeaApp showing a quote" width="260">

## How to run
There is no requirements file in the repo. These dependencies come from the imports (Tkinter ships with most Python installs):

```bash
pip install requests
python main.py   # run from the repo root so the .png assets are found
```

## Links
- Repo: https://github.com/AchintyaShah25/KanyeaApp
- API: https://api.kanye.rest
