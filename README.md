# Country Info Finder — Search Any Country with the REST Countries API (JavaScript, Bootstrap 5)

**Country Info Finder** is a responsive web application to **search any country by name** and view its flag, capital, currency, population, and languages. Built with **HTML5, CSS3, Bootstrap 5, and vanilla JavaScript (Fetch API)** using live data from the **REST Countries API** — no backend required. By Thushan Rathnayaka, a Sri Lankan software student in Japan.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-Fetch_API-F7DF1E?logo=javascript&logoColor=black)

## What is Country Info Finder?

You type a country name, the app queries the REST Countries API with the Fetch API, and displays the flag, common and official name, capital, currency, population, languages, and a Google Maps location link. A practice project for asynchronous API calls and responsive Bootstrap 5 UI.

## Features

- Search any country by name
- Flag, common/official name, capital, currency, population, languages
- Google Maps location link
- Responsive Bootstrap 5 UI
- Live REST Countries API data — no backend or database

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 (`index.html`) |
| Styling | CSS3, Bootstrap 5 |
| Logic | Vanilla JavaScript, Fetch API (`app.js`) |
| Data | REST Countries API |
| Assets | Local fonts in `public/fonts/`, `img1.jpg` |
| Backend | None |

## How It Works

```mermaid
flowchart TD
    A[User types a country name] --> B[app.js Fetch API request]
    B --> C[REST Countries API returns data]
    C --> D[Render flag capital currency population languages]
    D --> E[Google Maps location link]
```

## Project Structure

```text
-COUNTRY_INFO_FINDER/
├── index.html
├── app.js
├── img1.jpg
├── public/fonts/
└── README.md
```

## How to Run

Internet required (REST Countries API). Open `index.html` in a browser, or serve locally: `python -m http.server 8000` then `http://localhost:8000`. Try searching `Japan` or `Sri Lanka`.

## FAQ

### What does Country Info Finder show?
Flag, common/official name, capital, currency, population, languages, and a Google Maps link.

### Where does the data come from?
The REST Countries API, fetched at search time. No backend, no stored data.

### Does it need an API key?
No API key is configured in this repository; the app calls the API directly from the browser.

## Project Summary

| Field | Detail |
|---|---|
| Project | Country Info Finder |
| Author | Thushan Rathnayaka — Sri Lankan software student in Japan |
| Type | Frontend web app / REST API practice project |
| Tech | HTML5, CSS3, Bootstrap 5, vanilla JavaScript, REST Countries API |
| Purpose | Fast country lookup |
| Status | Complete small project; static page |

## Author

**Thushan Rathnayaka** — Sri Lankan software student in Japan.
- GitHub: https://github.com/tt25304025-dev
- Website: https://thushanrathnayaka.com

## Licence

No licence specified yet.
