# Slickline Tool String Builder

A single-file, offline-capable web tool for assembling slickline tool strings, drawing the
schematic to scale, and issuing the job paperwork as an A4 print-out, an Excel workbook, or a
CSV.

Everything — UI, catalogue, schematic renderer, print sheet, export — lives inside one HTML
file. No build step, no server-side code, no install. Open it in a browser and it runs.

*Created by [YK](https://www.linkedin.com/in/yovaraj/), Jul 2026 · Rev 1.1*

REACH YOVA for enquiry

---

## The two builds

> **Availability:** the HTML files are not published in this repository. [Contact YK](https://www.linkedin.com/in/yovaraj/) for a copy.

| File | Use it when |
|---|---|
| `slickline-toolstring-builder_local.html` | Working from a local copy — laptop, USB stick, rig desktop. Accessory images come from a folder you link, or from the browser's own storage. |
| `slickline-toolstring-builder-online2.html` | Hosted on a web server. Adds a **Refresh images** button and pulls accessory images from `accessories_images/` beside the HTML automatically at start-up — no click, no permission prompt. |

They are otherwise the same file: same catalogue, same builder, same outputs.

**Requirements** — a Chromium browser (Chrome/Edge) is recommended: the *Link images folder*
feature uses the File System Access API. Everything else works in any modern browser. ExcelJS is
pulled from a CDN for the Excel export, so that one feature needs a connection the first time
the page loads.

---

## Quick start

1. Open the HTML file.
2. Fill in **Well & Operation Details** (client, well no., type, max angle, date, ops summary).
3. Click tools in the **Inventory** panel to append them to the string, top-down.
4. Drag rows to reorder; every cell in the string table is editable — catalogue values are a
   starting point, not gospel.
5. Watch the **Schematic** build itself to scale on the right.
6. **Print A4**, **Export to Excel**, or **Save CSV**.

---
<img width="1837" height="902" alt="image" src="https://github.com/user-attachments/assets/ab1f86ba-643f-4ab9-9b8c-d77847e09d88" />


## Inventory

A built-in catalogue of typical slickline tools, grouped by size class (1-1/2", 1-7/8", 2-1/2")
and category (String Basics, Jars, Gauging & Drift, Pulling Tools, Running Tools, Bailers,
Fishing, Custom). Search by name, filter by size chips.

Each tool carries: `cat`, `size`, `name`, `od`, `top`, `bot`, `len`, `wt`, `shape`.

- **+ Add custom tool** — one-off tools, added straight to the string.
- **Save JSON / Load JSON** — export or import `inventory.json` to run your own asset register
  instead of the built-in list. The edited catalogue also survives a reload on its own
  (IndexedDB).
- **↺** — restore the built-in catalogue.

If you link a folder, an `inventory.json` sitting beside the HTML is picked up automatically.

> Catalogue lengths and weights are typical values. Verify against your asset register or
> manufacturer data sheets before use.

---

## Accessory images

Any tool can carry a photo or drawing, which the schematic then renders in place of the
generic shape. Open the image dialog from the tool row, then paste (Ctrl+V), *Paste from
clipboard*, or *Choose a file…*.

### Everything is stored as SVG

PNG, JPG, BMP and SVG are all accepted, and all of them are saved as `<Tool_Name>.svg`:

- **Vector uploads** stay vectors. `width`/`height` are forced onto the root `<svg>` (derived
  from the `viewBox` when absent) so the canvas can size them.
- **Rasters** are wrapped in an `<image>` element inside an SVG of identical pixel dimensions —
  same pixels, `.svg` filename, one code path everywhere downstream.
- **Legacy records** (pre-SVG `.png`/`.jpg` entries in browser storage or on disk) are upgraded
  automatically on load. Deleting an image also sweeps any stale `.png/.jpg/.bmp` file of the
  same base name.

Caveat: a wrapped raster is ~33% larger than the original (base64 overhead), and an uploaded SVG
that references external fonts or images by URL will not render on the canvas — self-contained
SVGs only.

### OD calibration

Drag the two yellow guides onto the tool body's outer edges and state what OD that width
represents (1-1/2", 1-7/8", 2-1/2", or custom). The marked span is then scaled so the tool body
prints at true OD on the schematic, whatever padding the photo carries. Without calibration the
image simply fills its slot.

Calibration is stored with the image and survives a reload — including a reload from disk that
carries no calibration of its own.

### Where images live, and who wins

Images are cached in the browser (IndexedDB) and, if you link a folder, written to
`accessories_images/` next to the HTML:

```
your-folder/
├── slickline-toolstring-builder_local.html
├── inventory.json                  ← optional, your catalogue
└── accessories_images/
    ├── accessories_images.json     ← name → {file, cal} map
    ├── Rope_Socket_1-7-8.svg
    └── ...
```

**The folder is the master copy.** On link and at start-up the builder reads the directory,
indexes every `*.svg`, and loads from disk — overriding the browser's cached copy. Lookup order
per tool:

1. `<Tool_Name>.svg` on disk (found even if `accessories_images.json` has never heard of it — you
   can drop files in by hand)
2. whatever file `accessories_images.json` names (legacy raster, upgraded to SVG on read)
3. the browser copy, only if the folder has neither

Anything the folder lacks gets pushed out of browser storage to disk. A tool whose image dialog
is open is never clobbered mid-edit.

The online build applies the same precedence against the server: `<Tool_Name>.svg` is probed
first, then the JSON-named file, on boot as well as on **Refresh images**.

> Consequence worth knowing: a browser-side image edit that never reached the folder (folder not
> linked at the time, or a failed write) will be overwritten by the disk version on the next
> launch. That's the intended precedence, but it's the one case where work can disappear.

---

## Schematic

Drawn to scale on a canvas, top-down, from the rope socket down. Tools without an image render
as generic shapes — `stem`, `tstem`, `ropesocket`, `swivel`, `knuckle`, `jar`, `hydjar`, `roller`,
`centralizer`, `crossover`, `cutter`, `lib`, `bailer`, `pulling`, `magnet`, `grab`, `kickover`,
`cylinder` — with row width tracking OD. Images with OD calibration render at true diameter; the
rest fill their slot.

The same renderer produces the schematic embedded in the A4 sheet and the Excel export.

---

## Outputs

- **Print A4** — a one-page job sheet: well header, tool table, totals band, schematic, remarks,
  branded footer. Print or save as PDF from the browser dialog.
- **Export to Excel** — `.xlsx` via ExcelJS, named `<Location>_<Well>_ToolString.xlsx`, with the
  schematic embedded as an image.
- **Save CSV / Load CSV** — round-trips a whole job. Sectioned format:

  ```
  [WELL]
  client,…
  location,…
  well,…
  type,…
  angle,…
  date,…
  ops,…
  remarks,…
  [TOOLS]
  name,od_in,top_connection,bottom_connection,length_ft,weight_lbs,shape,image_file
  ```

  `image_file` names the tool's `.svg`; the image itself is not embedded in the CSV — it's
  resolved from the images folder or browser storage on load.

---
<img width="881" height="1125" alt="image" src="https://github.com/user-attachments/assets/4b715a50-ea95-4cb0-87b1-305da0f8a481" />

## Storage

| What | Where |
|---|---|
| Accessory images + calibration | IndexedDB `toolstring-builder` → `images` |
| Edited inventory | IndexedDB → `meta.inventory` |
| Linked folder handle | IndexedDB → `handles.baseDir` |
| Images on disk | `accessories_images/*.svg` + `accessories_images.json` |
| Catalogue on disk | `inventory.json` |

The folder handle is remembered between sessions. If the browser downgrades the permission to
*prompt*, the button reads **Re-link images folder** and reconnects on your next click or
keypress (the online build skips the nag when the server already supplied the images).

Nothing leaves the machine except the ExcelJS CDN fetch and, in the online build, the image
requests to your own server.

---

## Hosting the online build

Drop the HTML and an `accessories_images/` directory in the same web root:

```
/slick/
├── slickline-toolstring-builder-online2.html
└── accessories_images/
    ├── accessories_images.json
    └── *.svg
```

Images resolve against `document.baseURI`, so any path works. Opened over `file://` it falls back
to the `REMOTE_IMG_URL` constant near the top of the images section — edit that one line to point
at your own host.

Serve `.svg` as `image/svg+xml`. The loader sniffs magic numbers rather than trusting the
extension or the `Content-Type` header, so a mislabelled file still loads — but a correct type
saves it the guesswork.

---

## Editing the file

Roughly, in source order: `INV_BUILTIN` (catalogue) → string table + drag/drop → `drawSchematic`
→ `exportExcel` → image pipeline (`toSvgDataURL`, `ensureSvg`, `syncFolder`, `loadRemoteImages`)
→ IndexedDB helpers → CSV → boot sequence. Styling sits in one `<style>` block at the top, with
CSS variables for the brand palette and a dedicated `@media print` section for the A4 sheet.
