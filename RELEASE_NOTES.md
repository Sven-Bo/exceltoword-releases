# ExcelToWord Add-in 1.0.3 (Dec 6, 2026)

- Fixed: a {{placeholder}} inside a Word table stopped the document with "Word could not advance past placeholder …" unless it sat in the last cell of its row. Placeholders side by side in a table (for example an invoice or letter header), a value above a label in the same cell, and placeholders in a table inside a table now all work.

Save your work, close Excel, and run **ExcelToWord-Setup.exe**. It updates your installation and keeps your settings and license.

# ExcelToWord Add-in 1.0.2 (Dec 2, 2026)

- Fixed: "Couldn't finish exporting documents … TrackRevisions … not available for reading". This happened when Word opened your template in Read Mode.
- Fixed: About > Check for updates now works. When a newer version exists, it shows a Download update button.
- Simpler Create documents window: the document count sits next to the button, a short hint shows how to use {{placeholders}}, and **Show my placeholders** lists them ready to copy. Problems are shown right in the window.
- Free version: when your table has more than 3 rows, choose **Create the first 3** instead of filtering the table.
- After creating documents: "3 documents created" with **Open folder**.
- New **Try the demo** button opens a ready-made example without changing your workbook. The demo is now one clean sheet.
- Workbooks without a table get **Use my data**, which turns your data into a table for you.
- Cleaner License window, clearer messages, and an **Email support** button on error windows.

Save your work, close Excel, and run **ExcelToWord-Setup.exe**. It updates your installation and keeps your settings and license.

# ExcelToWord Add-in 1.0.1 (Nov 30, 2026)

- Fixed: Excel could close at startup when another Excel add-in built on modern .NET was loaded first.

Save your work, close Excel, and run **ExcelToWord-Setup.exe**. It updates your installation and keeps your settings and license.

# ExcelToWord Add-in 1.0.0 (Nov 30, 2026)

First release of ExcelToWord as a Windows Excel add-in.

- ExcelToWord ribbon tab in desktop Excel. Works with any workbook, no macros.
- One Word document per table row from your Word template: {{placeholders}} in the body, headers, footers and text boxes; images; Excel tables as editable Word tables (optionally filtered per document); Excel ranges as pictures (including any charts placed on them); a different Word template per row; hyperlinks kept; numbers and dates as shown in Excel.
- Output to the workbook folder or any folder, including synced OneDrive and SharePoint folders. Keep both, skip or replace existing files.
- Progress window with Cancel, and a result for every document.
- Built-in demo with two client proposals.
- Free version: up to 3 Word documents per run. Pro: unlimited documents, plus PDF and Word + PDF.
- Your existing ExcelToWord license key works.
