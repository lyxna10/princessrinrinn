# YOUWARE.md

This file provides guidance to YOUWARE Agent (youware.com) when working with code in this repository.

# Project Overview

This is a single-page digital scrapbook application built with vanilla HTML, CSS, and JavaScript. It features a multi-page interface simulated within a single HTML document, allowing users to navigate through different "pages" of memories, upload photos (preview only), and read/write notes.

## Development

### Commands

- **View Site**: Open `index.html` in any modern web browser.
- **Edit**: Modify `index.html` directly. No build step is required.

### Architecture

- **Single Entry Point**: `index.html` contains all markup, styles, and scripts.
- **Styling**: CSS is embedded in the `<head>`. It uses Google Fonts (Caveat, Dancing Script, Pacifico) and responsive design principles.
- **Logic**: JavaScript at the bottom of `index.html` handles:
  - Page navigation (showing/hiding `.page` divs).
  - Image preview functionality for file inputs.
  - Dynamic page indicator generation.

## Structure

- `index.html`:
  - **Styles**: CSS definitions for layout, typography, and animations.
  - **Markup**:
    - `.container`: Main wrapper.
    - `.page`: Individual content sections (e.g., `#page1`, `#page2`).
    - `.polaroid`: Photo containers with captions.
    - `.navigation`: Buttons for "Previous" and "Next".
  - **Scripts**: Logic for interactivity.

## Key Features

- **Page Navigation**: Uses a simple state variable `currentPage` to toggle the `.active-page` class.
- **Image Upload**: Uses `FileReader` to preview selected images immediately in the browser (client-side only).
- **Editable Content**: Some elements use `contenteditable` or `<textarea>` for user input.

## Assets

- Images are sourced from Youware public assets or uploaded by the user (local preview).
- External fonts are loaded from Google Fonts.
