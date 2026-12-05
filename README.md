# BookPriceScraper Bot

A beginner-friendly **Automation Anywhere Community Edition (Automation 360)** bot built on **macOS** that automatically scrapes book titles and prices from [Books to Scrape](https://toscrape.com) and saves them into a CSV spreadsheet on your Desktop.

## Bot Workflow Preview

![BookPriceScraper Workflow](img/BookScraperBot.png)


---

## What This Bot Does
1. Opens `https://toscrape.com` in Google Chrome.
2. Loops through all **20 books** displayed on the first page.
3. Captures each book's **full title** and **price** using macOS Accessibility properties.
4. Stores each book into a structured data table (`tBookData`).
5. Exports the final table to `/Users/<YOUR_USERNAME>/Desktop/books.csv`.

---

## Prerequisites
* **Platform:** macOS with **Automation Anywhere Bot Agent** installed and connected to Control Room.
* **macOS Permissions:** **Accessibility** and **Screen & System Audio Recording** enabled for both Google Chrome and Automation Anywhere Bot Agent (*System Settings → Privacy & Security*).
* **Browser:** Google Chrome with the **Automation 360** extension enabled.

---

## Variables Used

| Variable Name | Data Type | Purpose |
| :--- | :--- | :--- |
| `nCounter` | Number | Tracks the current loop iteration (`1` to `20`) to move from book to book. |
| `sTitle` | String | Temporarily holds the scraped full title of the current book. |
| `sPrice` | String | Temporarily holds the scraped price (e.g., `£51.77`) of the current book. |
| `rBookrow` | Record | Represents a single row with two String columns: `Title` and `Price`. |
| `tBookData` | Table | Stores all 20 rows (`1x2` schema) before exporting to CSV. |

---

## Bot Workflow (Step-by-Step)

1. **Browser: Open**
   * Launches `https://toscrape.com`.
2. **Loop (`20 times`)**
   * Repeats 20 times and saves the current loop index into `nCounter`.
3. **Recorder: Capture (Book Title)**
   * Targets the `Currently active` application window using macOS Accessibility.
   * **Property captured:** `AXHelp` (retrieves the full, untruncated book title) → saved to `sTitle`.
   * **Dynamic XPath:** `//AXList/AXGroup[$nCounter.Number:toString$]/AXGroup/AXHeading/AXLink`
4. **Recorder: Capture (Book Price)**
   * Targets the `Currently active` application window using macOS Accessibility.
   * **Property captured:** `AXValue` (retrieves the price string) → saved to `sPrice`.
   * **Dynamic XPath:** `//AXList/AXGroup[$nCounter.Number:toString$]/AXGroup/AXGroup/AXStaticText[1]`
5. **Message box** *(Optional Debugging Step)*
   * Displays `Loop #$nCounter.Number:toString$ | Title: [$sTitle$] | Price: [$sPrice$]` to verify captured values during testing. *(Remove or disable this step for hands-free execution.)*
6. **Record: Update column (`Title`)**
   * Writes `$sTitle$` into the `Title` column of `rBookrow`.
7. **Record: Update column (`Price`)**
   * Writes `$sPrice$` into the `Price` column of `rBookrow`.
8. **Data Table: Insert row**
   * Appends `rBookrow` to the last position of `tBookData`.
9. **Data Table: Write to file** *(Outside the Loop)*
   * Saves `tBookData` to `/Users/<YOUR_USERNAME>/Desktop/books.csv` (creates the file if missing and overwrites existing data).

---

## How to Run
1. Update the output path in **Step 9 (`Data Table: Write to file`)** with your macOS username (find yours by running `whoami` in Terminal).
2. Make sure no other windows cover Google Chrome once the bot starts.
3. Open `BookPriceScraper` in Automation Anywhere Control Room, click **Save**, and click **Run**.
4. Wait for the bot to finish, then open **`books.csv`** on your Desktop (using Apple Numbers, Excel, or any text editor) to view the results.

---

## Troubleshooting Tips
* **Blank CSV output:** Confirm `tBookData` has **2 columns** configured and that the `Currently active` window during capture is the Books to Scrape browser tab.
* **Bot pauses on every book:** Disable or delete **Step 5 (`Message box`)** once you verify that titles and prices are being captured properly.
