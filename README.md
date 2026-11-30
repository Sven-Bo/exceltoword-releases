# ExcelToWord Add-in 1.0.1

Create one Word document (or PDF) per row of an Excel table, from your own Word template. ExcelToWord adds a ribbon tab to desktop Excel and works with any ordinary `.xlsx` workbook. No macros.

[Download the Windows installer](https://pythonandvba.com/go/exceltoword-addin-download) · [Getting started](https://pythonandvba.com/go/exceltoword-add-in-getting-started) · [Product page](https://pythonandvba.com/exceltoword/)

## Install

1. Save your work and close Excel.
2. Run **ExcelToWord-Setup.exe** and choose **Install ExcelToWord**.
3. Open Excel and select the **ExcelToWord** ribbon tab.

Setup installs for your Windows user. Run a newer installer to update. Remove the add-in through Windows Installed Apps.

Requires desktop Excel and desktop Word (Microsoft 365 or Office 2016 or later) on 64-bit Windows, with .NET Framework 4.8 or later. Both 32-bit and 64-bit Excel are supported. Mac, Excel for the web and native ARM64 Office are not supported. On a Mac, use the [ExcelToWord template for Mac](https://pythonandvba.com/exceltoword-mac/); the same license covers both.

The installer is currently unsigned. Windows may show "Windows protected your PC": click **More info**, then **Run anyway**. Your organization's policy may prevent installation.

## Free and Pro

| | Free | Pro (Single or Team license) |
| --- | --- | --- |
| Documents per run | Up to 3 | Unlimited |
| Word (.docx) output | Yes | Yes |
| PDF and Word + PDF output | No | Yes |
| Placeholders, images, Excel tables, ranges as pictures, filters, multiple templates | Yes | Yes |

No watermark and no time limit. Enter your license key under **ExcelToWord > License** to switch to Pro immediately, no restart needed. Existing ExcelToWord template license keys work in the add-in.

## Verify the download

`SHA256SUMS.txt` lists the SHA-256 hash of every file in a release. In PowerShell:

```powershell
Get-FileHash .\ExcelToWord-Setup.exe -Algorithm SHA256
```

## Support

Documentation: https://pythonandvba.com/go/exceltoword-add-in-documentation
Contact: https://pythonandvba.com/contact/

ExcelToWord is a product of Bosau Digital LLC (Python & VBA).
