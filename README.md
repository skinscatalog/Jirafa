<p align="center"><img src="images/jirafa.png" width="120" alt="Jirafa"></p>

# Jirafa

Jirafa exports the League of Legends skins you own and copies the collection to your clipboard, ready to paste on [Skins Catalog](https://skinscatalog.com/).

## 1. Run Jirafa with League of Legends open

Install [Python 3](https://www.python.org/downloads/) (tick "Add python.exe to PATH"), open League of Legends, log in and double-click `jirafa.bat`.

![Jirafa copies your collection to the clipboard](images/1-export.png)

## 2. Paste it on Skins Catalog

Open https://skinscatalog.com/, click **Paste collection data** and press Ctrl+V.

![Paste collection data on skinscatalog.com](images/2-paste.png)

## 3. Done!

Your skins are marked and your total is shown at the top. Filter by owned or missing skins, and use **Log out** to forget the collection in that browser.

![Your collection on Skins Catalog](images/3-done.png)

## Is it safe?

Jirafa only reads your skin inventory from the League client running on your own PC (`/lol-inventory/v2/inventory/CHAMPION_SKIN` on 127.0.0.1). It sends nothing anywhere. `jirafa.bat` is plain text: open it with Notepad to read everything it does.

## Options

`jirafa.bat` runs the Python script inside it with `--format collection`. Other formats: `raw`, `table`, `csv`, and `--lockfile <path>` if League is installed somewhere else.