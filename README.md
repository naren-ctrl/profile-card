# profile-card

# Profile Card

A small, responsive personal profile card built as a single HTML page. It has a light/dark theme toggle and a "Save contact" button that downloads a contact file.

**Live page:** https://naren-ctrl.github.io/profile-card/

## Features
- **Light/dark mode toggle.** It follows the system theme on the first visit, then remembers your choice.
- **Save contact button.** It creates a `.vcf` file in the browser, so the card can be added to a phone or address book.
- **Responsive.** It works from a 320px phone screen up to a wide desktop screen, with no sideways scrolling.
- **Photo with a fallback.** If the photo cannot load, the "NV" initials show instead.
- **Accessible.** Clear button labels, visible keyboard focus, alt text on the photo, contrast designed for readability in both themes, and support for reduced motion.

## How to open it
Download the files and double-click `index.html`. No install and no internet connection are needed.

## How it is built
- **One file.** HTML, CSS and JavaScript are all in `index.html`. No frameworks and no libraries.
- **Theming.** Colours are CSS variables. A `data-theme` attribute on `<html>` swaps the whole set, so the toggle only changes one attribute.
- **No flash on load.** A small script in `<head>` sets the saved theme before the page is painted.
- **Safe storage.** `localStorage` is wrapped in `try/catch`, so the toggle still works if storage is blocked.
- **Save contact.** JavaScript reads the name, role, email and phone from the page, builds a vCard 3.0 file, downloads it, then releases the temporary URL. The card and the downloaded contact always match.
- **Hover effects.** They only apply on devices that support hover, so they do not stick after a tap on a phone.

## What I tested
- Theme toggle, and that the choice stays after a refresh
- Layout at 320px and on desktop
- The downloaded `.vcf` file opens with the correct details
- Keyboard navigation with the Tab key
- Fallback initials when the photo file is missing

## Files
- `index.html` — the page
- `photo-avatar.jpg` — the profile photo (400×400)

Built with OpenAI Codex.
