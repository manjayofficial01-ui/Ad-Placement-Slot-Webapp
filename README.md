# Newspaper Ad Planner

A browser-based planner for newspaper advertisement placement. It supports free manual dragging, automatic packing, floating inventory, page tags, JSON/CSV export, print output, and optional Jev AI layout comparison through a local server.

## Project details

- **Author / Vibe Coder:** Manjay Dongol
- **Country:** Nepal
- **Link:** https://github.com/manjayofficial01-ui/Ad-Placement-Slot-Webapp

## Key features

- 8-column newspaper grid with a configurable page height (default **48 cm**, range **20–64 cm**).
- Exceptional full-page ads sized at the selected height +2 cm (50 cm at the 48 cm default) expand the target page and free the remaining columns for other ads.
- Full bottom-support, overlap, and page-bounds validation for every manual or automatic placement.
- Manual placement with drag-and-drop preview, undo/redo, and collision settling.
- Automatic placement with normal and full-cap page allowances, width pairing, and optional page-tag routing.
- Optional Jev AI comparison of valid tied layouts through the included local Python server.
- JSON backup/import, CSV export, page-by-page TXT results, and print/PDF preview.

## Quick start

1. Download or clone this repository.
2. Run the launcher for your system:
   - Windows: `START_WINDOWS.bat`
   - macOS: `START_MAC.command`
   - Linux: `START_LINUX.sh` (or `python3 start_planner.py`)
3. Open `http://127.0.0.1:8765` and confirm the banner says the local server is connected.
4. Enter your own TypeSafe API key if you want to use Jev AI; offline planning works without it.

The HTML file also opens directly for offline use, but Jev AI requires the local server.

## Changing the newspaper height

In section **2. Pages & publication**, enter a whole centimetre value in **Newspaper height** and click **Apply height**. The board, ruler, CC capacities, ad-size limits, and labels update to match. The change is refused if an existing ad or placement would no longer fit on the new page.

## Tests

Run the planner test suite from the project directory:

```bash
node test_planner.js
```

It covers the default 48 cm behavior, exceptional full-page ads, manual/auto/tagged placement, and configurable 45 cm, 47 cm, and 51 cm heights.

## License

MITNC-1.0 License. See [LICENSE](LICENSE).
