# Anki tutorial demo files

These are the files used during the Anki tutorial demo. The tutorial follows Maya, an MIT undergraduate studying enzymes for her biology exam, and it was recorded with **Anki 26.11**.

New to Anki? Start with the [installation guide](INSTALL.md).

## What's in this repo

| File | What it is |
| --- | --- |
| [`demo-files/enzymes.csv`](demo-files/enzymes.csv) | The spreadsheet file imported in the demo. It has 8 enzymes, one per line, with no header row. The columns are Enzyme, Function, Location, Substrate. |
| [`demo-files/enzyme-diagram.png`](demo-files/enzyme-diagram.png) | The enzyme diagram used for the image occlusion cards. |
| [`demo-files/biology-enzymes-demo.apkg`](demo-files/biology-enzymes-demo.apkg) | The whole **Biology** deck from the demo as one Anki deck package, including the note types, all cards, and the diagram. |
| [`templates/`](templates/) | The card templates and styling for the **Enzyme** and **Enzyme Typed** note types, plus the cloze text and image occlusion settings. |
| [`INSTALL.md`](INSTALL.md) | How to install Anki on Windows, macOS, and Linux, with notes on mobile apps and AnkiWeb sync. |

## What the demo built

- **Biology::Enzymes**: 8 Enzyme notes (amylase typed in by hand, the other 7 imported from `enzymes.csv`). Each note makes 2 cards, so the deck has 16 cards.
- **Biology::Advanced**: 1 cloze card, 3 image occlusion cards, and 1 typed-answer card (lipase), so 5 cards.

## Import `enzymes.csv`

Before importing, create the **Enzyme** note type and the **Biology::Enzymes** deck, as shown in the tutorial. The templates are in [`templates/enzyme/`](templates/enzyme/).

1. In Anki, choose **File > Import** and select `demo-files/enzymes.csv`.
2. Set **Note Type** to **Enzyme**.
3. Set **Deck** to **Biology::Enzymes**.
4. Check the field mapping: column 1 goes to **Enzyme**, column 2 to **Function**, column 3 to **Location**, and column 4 to **Substrate**.
5. Click **Import**.

The file is UTF-8, has no header row, and separates fields with commas. If amylase is already in your collection, as it was in the demo, set **Existing notes** to **Preserve**. Anki then leaves that note alone and adds the other 7 enzymes.

## Use the diagram

Click **Add**, choose the **Image Occlusion** note type, and load `demo-files/enzyme-diagram.png`. Then draw a box over the **Active site**, **Substrate**, and **Products** labels, choose **Hide One, Guess One**, and add the cards. See [`templates/advanced/advanced-cards.md`](templates/advanced/advanced-cards.md) for details.

## Import the whole deck

If you just want the finished decks, import `demo-files/biology-enzymes-demo.apkg`:

1. Choose **File > Import** and select the file, or double-click it.
2. Confirm the import.

This adds **Biology::Enzymes** and **Biology::Advanced** with all 21 cards, the Enzyme and Enzyme Typed note types, and the diagram image. The package has no scheduling information, so every card starts as new.

One small thing you might notice: if your collection already has Anki's built-in **Cloze** and **Image Occlusion** note types, Anki may name the imported copies **Cloze+** and **Image Occlusion+**. The cards work the same way.

## Install Anki

See [INSTALL.md](INSTALL.md), or download Anki from the official site: <https://apps.ankiweb.net>.
