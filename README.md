# ✦ Celestial Observer — Live Sky Tracker

A dynamic astronomy observation app that computes real-time sky data for any day you open it.

**Live at:** [branfrk99.github.io/messier/](https://branfrk99.github.io/messier/)

## Features

### 🌙 Real-Time Astronomy (No API Keys)
- **Moon phase** — Meeus algorithms compute phase name, illumination %, age, and render an accurate moon graphic
- **Sunset & twilight** — Calculated from your coordinates using solar position formulas
- **Deep-sky rating** — Automatic conditions assessment based on moon illumination
- **Geolocation** — Uses browser location for precise calculations (defaults to Atlanta, GA)

### 🔭 Seasonal Targets
- 30+ deep-sky objects (nebulae, galaxies, clusters) tagged by visible months
- Automatically filters to show only what's in season today
- Difficulty ratings, catalog data, constellation, magnitude, and observing tips

### 🤖 AI Sky Briefing
- Claude-powered personalized sky report for tonight
- Covers conditions, specific targets, planets, and pro tips

### 📷 Photo Gallery & Export
- Upload and manage astrophotography collection
- **8 export formats:**
  - Social: Instagram Post/Story, X/Twitter, Facebook
  - Print: Large Poster (24×36"), Medium Poster (18×24"), Photo Print (8×10"), Postcard (6×4")
- Canvas-rendered previews with title overlays and branding
- Hi-res PNG download

### 📝 Observation Journal
- Log observations with date, conditions, equipment, rating, location, notes, and photos
- Searchable journal with CSV export
- Equipment manager

## Tech
- Single-file HTML/CSS/JS — no build step, no dependencies
- Astronomical algorithms (Meeus) for moon phase and sun times
- localStorage for data persistence
- Anthropic API integration for AI briefings
- Canvas API for moon rendering and export image generation

## Deploy
Just serve `index.html` via GitHub Pages or any static host.
