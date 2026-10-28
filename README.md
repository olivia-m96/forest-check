# Forest Check: prototype setup

A phone web app that scans a product barcode and shows whether its palm oil, cocoa or coffee is certified, with a buzz and vibration for uncertified products and a chime for certified or low-risk ones.

## 1. Add your products

Open `index.html` in a text editor and find `PRODUCTS` near the top of the script. For each product, fill in:

- `barcode`: the number printed under the barcode
- `name`
- `level`: `"red"` (not certified), `"amber"` (certified) or `"green"` (none of these ingredients)
- `commodity`: `"palm oil"`, `"cocoa"`, `"coffee"` or `""`
- `reason` and `tip`: one short sentence each
- `alternatives`: the barcodes of better products on your shelf

Tip: if you scan a product that isn't in the list, the test menu shows its barcode number so you can copy it in.

## 2. Add your maps

Save your screenshots in the `maps` folder as `palm-oil.png`, `cocoa.png` and `coffee.png`. Then change each `credit` line in `MAPS` to name the source, e.g. "Map: NASA FIRMS fire hotspots, Oct 2026."

## 3. Put it online (needed for the camera)

Phones only allow camera access on a secure (https) address. The easiest option is GitHub Pages:

1. Create a free GitHub account and a new public repository, e.g. `forest-check`.
2. Click **Add file → Upload files** and upload `index.html` and the `maps` folder.
3. Go to **Settings → Pages**. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
4. After a minute or two, the page shows your link, like `https://yourname.github.io/forest-check/`.
5. Open the link in **Chrome** on your Android phone, allow the camera, and use **Menu → Add to Home screen**.

To update it later, upload the changed `index.html` again.

## 4. During a session

- Type the participant code (P1, P2, …) and tap **Start scanning**.
- **Test menu:** tap the "Forest Check" name three times quickly. From there you can pretend-scan a product if a barcode won't read, export or copy the log, end a participant, or delete all data.
- Turn the phone's volume up and make sure vibration is on.

## 5. After the sessions

Open the test menu and tap **Export log (CSV)**. Put the file in your project's `materials` folder. Each row is one event with a timestamp: `session_start`, `scan`, `unknown_barcode`, `alternatives_shown`, `alternative_tap`, `map_open`, `map_close`, `scan_next`, `session_end`.

The log is stored on the phone in Chrome. Don't clear Chrome's data until you've exported it.
