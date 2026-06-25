# Material Portal Dashboard

> ⚠️ **Work in progress.** This dashboard is under active development. Layouts, entities, and templates are still changing and things may break between updates.

A custom [View Assist](https://github.com/dinki/View-Assist) dashboard for [Home Assistant](https://www.home-assistant.io/), built with `custom:button-card` templates. Material Portal turns a smart display into a clean, Material-style touch interface for clock, weather, music, calendar, smart-home controls, and an app launcher.


## Screenshots

### Clock / standby
![Standby screen](Images/IMG_4624.jpg)
![Clock face](Images/IMG_4668.jpg)

### Home
![Home dashboard](Images/IMG_4618.jpg)

### Music
![Music player](Images/IMG_4627.jpg)

### Apps
![App launcher](Images/IMG_4660.jpg)

## Features

- **Clock & standby** — ambient clock with weather, greeting, and date.
- **Home** — at-a-glance overview: month/day progress, system stats, quick toggles, lights, and timers.
- **Weather** — current conditions and forecast.
- **Music** — now-playing view with album art and transport controls.
- **Calendar** — upcoming events.
- **Transit** — commute / transit info.
- **Apps** — launcher for SmartTube, Browser, Files, Termux, Camera, Portal Settings, and more.
- **Info / Infopic / Intent** — View Assist response and info screens.
- **Responsive** — adapts between portrait and landscape orientations.

## Requirements

- Home Assistant with [View Assist](https://github.com/dinki/View-Assist) installed and configured.
- The following custom frontend resources (via HACS):
  - [`button-card`](https://github.com/custom-cards/button-card)
  - View Assist custom cards / clock component
- A View Assist satellite device (e.g. an Echo Show or other smart display).

## Installation

1. Copy `Dashboard.yaml` into your Home Assistant View Assist dashboard configuration.
2. Make sure the required custom resources above are installed.
3. Reload the dashboard and assign it to your View Assist satellite.

> Entity IDs, weather entity, and media players are wired to a specific setup. You'll need to adjust them to match your own Home Assistant entities.

## Notes

- This is a personal config shared as-is — expect rough edges while it's a work in progress.
