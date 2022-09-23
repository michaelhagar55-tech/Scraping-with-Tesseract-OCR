# Scraping with Tesseract OCR

Automates the [Infolot](https://appli.foncier.gouv.qc.ca/infolot/) (Québec land registry) web application with [Pyppeteer](https://github.com/pyppeteer/pyppeteer), then reads administrative labels from map screenshots using [Tesseract](https://github.com/tesseract-ocr/tesseract) via [pytesseract](https://github.com/madmaze/pytesseract) and OpenCV.

## What it does

1. Opens Infolot in Chromium, accepts the free-access terms, and solves the visual CAPTCHA flow (retrying until the session is valid).
2. Searches for random lot numbers in a configured range.
3. For each result, opens the “Entités administratives” fields and OCRs the map image for: région administrative, MRC, municipalité, communauté métropolitaine, arrondissement, and circonscription foncière.
4. Appends rows to `output.csv` with the lot number and those six fields.

## Requirements

- **Python 3** with pip
- **Google Chrome** or Chromium (used by Pyppeteer)
- **Tesseract OCR** installed on the system (`tesseract` on your `PATH`)
- Python packages: `pyppeteer`, `pytesseract`, `opencv-python`, `numpy`, `requests`

Install dependencies:

```bash
pip install pyppeteer pytesseract opencv-python numpy requests
```

On Debian/Ubuntu, Tesseract is typically:

```bash
sudo apt-get install tesseract-ocr
```

## Configuration

In `scrape.py`, `executable_path` points at the Windows Chrome location by default:

```python
executable_path = "C:/Program Files/Google/Chrome/Application/chrome.exe"
```

On Linux or macOS, set this to your Chrome or Chromium binary (or remove `executablePath` if the default discovery works on your system). Pyppeteer downloads a compatible Chromium if needed when not specifying a path—see the [Pyppeteer docs](https://github.com/pyppeteer/pyppeteer) for your version.

## Usage

From the project directory:

```bash
python scrape.py
```

The script runs a non-headless browser (`headless=False`) so you can see the automation. Results are appended to `output.csv` (header written on each run as the code is written today).

## Files

| File          | Role                                                                 |
| ------------- | -------------------------------------------------------------------- |
| `scrape.py`   | Browser automation, Infolot navigation, CSV output                   |
| `tesseract.py`| Downloads map image URLs and runs OCR with OpenCV + pytesseract      |

## Legal and ethical use

This tool interacts with a government web service. Use it only in line with the site’s terms of use and applicable law. The authors are not responsible for misuse.
