# Obsidian-Sync-Visual-Guide
A clean, dark-themed visual card explaining how to sync your Obsidian vault across all your devices.
# Obsidian Sync Visual Guide

A clean, dark-themed visual card explaining how to sync your Obsidian vault across all your devices. Built as a single self-contained HTML file and exported as a PNG for sharing on LinkedIn.

Made by **Connor Gibson**.

---

## 📦 Files

| File | Description |
|---|---|
| `obsidian-sync-visual.html` | Source code for the card |
| `obsidian-sync-visual.png` | Exported PNG — ready to post |

---

## 🎨 Design

- Dark background with purple accents
- [Syne](https://fonts.google.com/specimen/Syne) display font + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) for code
- 5 numbered steps with pill-style sync option tags
- Warning callout for safety rules
- Exported at 2x resolution for crisp display

---

## 🛠️ How to Export to PNG

### 1. Install dependencies

```bash
pip install playwright
python -m playwright install chromium
```

### 2. Run the export script

```python
import asyncio
from playwright.async_api import async_playwright

async def main():
    async with async_playwright() as p:
        browser = await p.chromium.launch()
        page = await browser.new_page(viewport={"width": 800, "height": 1400}, device_scale_factor=2)

        with open('obsidian-sync-visual.html', 'r') as f:
            html = f.read()

        await page.set_content(html, wait_until='networkidle')
        await page.wait_for_timeout(1000)

        card = await page.query_selector('.card')
        await card.screenshot(path='obsidian-sync-visual.png')

        await browser.close()

asyncio.run(main())
```

---

## 📬 Connect

Follow me on [LinkedIn](https://www.linkedin.com/in/connorwgibson) for more guides like this.
