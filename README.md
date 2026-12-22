# Scopri l'Italia: Discover Italy

An interactive one-page site about Italy, built for a class presentation. Visitors scroll through Italy's landmarks, food, culture and landscapes, open a detailed card for each place, explore an illustrated map and chat with a Leonardo da Vinci guide.

<!-- TODO: screenshot of the hero and of an open modal -->
<!-- ![Hero](docs/screenshots/hero.png) -->
<!-- ![Landmark modal](docs/screenshots/modal.png) -->

<!-- **Live demo:** TODO: GitHub Pages link -->

## Features

- **Five themed sections:** Iconic Landmarks, Explore Italy, Gastronomy, Culture & Music and Vibrant Landscapes.
- **Detail modals:** each landmark, dish or region opens a card with photos, two paragraphs and a fun fact, loaded from a single data file (`js/modal-data.js`).
- **Interactive map:** clickable pins on an illustrated map of Italy open the matching region, with keyboard support.
- **"Leo da Vinci" chatbot:** a floating guide that answers questions about food, cities, wine and travel tips. It runs fully in the browser with keyword matching, in English and Spanish, with quick-reply buttons.
- **Background music:** Italian music through the YouTube IFrame API, toggled with the **G** key or a double tap.
- **Accessibility details:** skip link, focus handling in modals and keyboard-operable pins.

## Tech stack

- HTML5, CSS3 and vanilla JavaScript, with no frameworks and no build step
- YouTube IFrame API for music
- Self-hosted fonts: Playfair Display and Montserrat (SIL Open Font License)
- Hosted on GitHub Pages

## Run it locally

```bash
git clone https://github.com/esteban-nieto/Italy.git
cd Italy
npx serve .        # or open index.html in your browser
```

## Project structure

```
index.html          # single page with all sections
css/styles.css      # layout, theme and animations
css/postales.css    # postcard look: stamps, postmarks and travel-journal pages
js/main.js          # modal system
js/modal-data.js    # content for every modal
js/explore-map.js   # map pins
js/chatbot-data.js  # chatbot answers and keywords
js/music.js         # background music player
assets/             # images and SVG icons
```

## Team

A five-person team project.

- **Esteban Nieto:** development (all code, layout and interactions)
- **Sofía:** Iconic Landmarks content
- **Dayana:** Gastronomy and Culture & Music content
- **Jorge:** Explore Italy map content
- **Guzmán:** Hero, Vibrant Landscapes and footer content

<!-- TODO: confirm full names and whether each teammate wants to be listed -->
