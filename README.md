# 🍅 TomatoWise

A cozy, zero-API web app that helps you decide whether to buy fresh tomatoes or switch to pantry substitutes based on today's Indian market price (`₹/kg`).

**Live Demo:** https://neharikapadukone.github.io/TomatoWise/

## 💡 The Idea

Tomato prices in India swing widely—from roughly ₹20–₹40/kg in good seasons to ₹120–₹200+/kg during shortages. Most people either overpay without realizing it or guess a substitute and throw off the taste of their dish.

**TomatoWise** answers one practical question in seconds: *"Given today's tomato price and the dish I'm making, should I buy fresh, mix 50/50, or switch to a pantry substitute?"* It turns market prices into actual per-dish savings and exact spoon/gram swap ratios.

## ✨ Features

* **Today's Pick** — Instant **Buy Fresh**, **Mix 50/50**, or **Use Substitute** verdict based on price per kg, quantity (count or grams), and dish (*Curries, Dal / Sambhar, Salads, Pasta*).
* **Worth It?** — Side-by-side cost comparison across 6 substitutes (*Tomato Puree, Paste/Ketchup, Tamarind/Imli, Curd/Yogurt, Amchur/Kokum, Red Bell Pepper*) with inline editable prices to match your local shop or quick-commerce app.
* **Pantry** — Exact gram and spoon swap ratios, dish-specific cooking tips, storage advice, and a quick nutrition & shelf-life table.

## 🎨 UI & Design

Inspired by the warm, tactile feel of *Good Pizza, Great Pizza* rather than a dense spreadsheet:

* **Palette:** Warm cream background (`#FFF8EE`), parchment panels, dark cocoa text (`#4A3222`), with tomato red, basil green, and butter-yellow accents for instant visual cues.
* **Typography:** **Fraunces** (warm editorial serif for headings and numbers) paired with **Plus Jakarta Sans** (clean body text).
* **Layout:** Rounded tactile cards with soft bottom drop-shadows, split into a welcoming homepage and three uncluttered tabs.

## ⚙️ How It Works

TomatoWise runs 100% client-side inside a single `index.html` file—no backend, database, or API keys required:

* **State Management:** A single JavaScript `state` object tracks the current tomato price (`₹90/kg` default), quantity mode (`4 medium` / `400g`), selected dish (`curry`), selected swap (`puree`), and editable substitute prices.
* **Live Calculation Engine:** Whenever an input changes, `renderAll()` calculates the fresh cost, scales the equivalent substitute weight (using built-in ratios per 100g of fresh tomato), computes `₹` and `%` savings, and sorts **Worth It?** from cheapest to most expensive.
* **Rule-Based Verdict:** Evaluates the price and dish type to recommend **Buy Fresh** (`<= ₹60/kg`), **Mix 50/50** (`₹61–₹115/kg` for cooked dishes), **Texture Alert / Red Bell Pepper** (`> ₹115/kg` for salads), or **Use Substitute** (`> ₹115/kg` for cooked dishes).

## 🛠️ Tech Stack

* **HTML5 & Vanilla JavaScript** (zero backend / no API keys)
* **Tailwind CSS** (CDN)
* **Google Fonts** (`Fraunces` & `Plus Jakarta Sans`)
* **Deployment:** GitHub Pages via GitHub Actions (`static.yml`)

## 📊 Project Status

* **TRL 4** — Functional prototype deployed and validated in browser.

## 🚀 Future Scope

* Connect to live mandi/retail pricing via Agmarknet (`data.gov.in`) or Gemini Search Grounding for automatic daily price updates.
* Add browser `localStorage` to remember custom store prices across visits.
