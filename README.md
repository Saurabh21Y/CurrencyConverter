# Currency Converter

A responsive, single-page Currency Converter built with HTML, CSS, and vanilla JavaScript. It allows users to convert an amount between any two global currencies in real time using the CurrencyAPI service and displays country flags for the selected currencies.

This project is designed to be simple, readable, and HR-friendly, showcasing clean UI, API integration, and basic front-end architecture without frameworks.

## Demo

- Open `index.html` directly in your browser to try it locally.
- You can deploy it to any static hosting (GitHub Pages/Netlify/Vercel). See Deployment below.

## Features

- Real-time currency conversion via CurrencyAPI
- Auto-populated currency dropdowns with 150+ currencies
- Country flag rendering via Flags API
- Input validation and graceful error handling
- Clean, modern, responsive UI (mobile-friendly)
- Sensible defaults: From `USD` to `INR` with amount preset

## Tech Stack

- HTML5 (`index.html`)
- CSS3 with responsive design (`style.css`)
- Vanilla JavaScript (`app.js`, `codes.js`)
- External services:
  - Currency data: https://currencyapi.com/
  - Country flags: https://flagsapi.com/

## Project Structure

```
Cuccreny Converter/
├── index.html       # App shell and markup
├── style.css        # Styling and responsive rules
├── codes.js         # Currency code -> ISO country code map
└── app.js           # Application logic, API calls, interactions
```

## How It Works

1. `codes.js` defines `countryList`, a map of currency codes (e.g., `USD`) to ISO 3166-1 alpha-2 country codes (e.g., `US`).
2. On page load (`app.js`):
   - Populates both dropdowns with currency codes using `countryList`.
   - Sets defaults to `USD` (from) and `INR` (to).
   - Loads initial exchange rate and prints a message such as `100 USD = 8,310.00 INR`.
3. When a user changes a currency, `updateFlag()` updates the flag image using `flagsapi.com/{country}/shiny/64.png`.
4. Clicking the button calls `updateExchangeRate()` which:
   - Validates the amount (defaults to `1` for invalid inputs).
   - Calls CurrencyAPI `GET /v3/latest` with `base_currency` and `currencies` query params.
   - Computes and renders the converted amount in `.msg`.

## Screenshots

You can add screenshots to help reviewers quickly understand the UI.

- Create a `screenshots/` folder.
- Add images like `screenshots/desktop.png`, `screenshots/mobile.png`.
- Then reference them here:

```
![Desktop](screenshots/desktop.png)
![Mobile](screenshots/mobile.png)
```

## Local Setup

No build tools are required. This is a static site.

1. Clone the repo.
2. Ensure you have a CurrencyAPI key (see below).
3. Open `index.html` in your browser.

Tip: You can also serve it via a lightweight local server (optional) to avoid any CORS issues with some browsers:

- VS Code Live Server extension, or
- Python 3: `python -m http.server 5500` and open `http://localhost:5500/`

## Configuration: CurrencyAPI Key

The project uses CurrencyAPI. Sign up and get a free key at https://currencyapi.com/

Important:
- Do not commit your personal API keys in public repos.
- For this educational demo, the key is referenced in `app.js` as `API_KEY`. Replace it with your own before using the app.
- Consider storing keys in environment variables and injecting at build-time if you use a bundler. For a static demo, you can keep it in a local, private copy.

Where to update the key:
- File: `app.js`
- Variable: `API_KEY`

```
const BASE_URL = "https://api.currencyapi.com/v3/latest";
const API_KEY = "<your_api_key_here>"; // Replace this
```

Request built in `app.js`:

```
GET `${BASE_URL}?apikey=${API_KEY}&base_currency=${fromCurr.value}&currencies=${toCurr.value}`
```

Expected response shape (simplified):

```
{
  "data": {
    "INR": {
      "code": "INR",
      "value": 83.1
    }
  }
}
```

## Error Handling

- Invalid inputs (non-numeric or < 1) auto-correct to `1`.
- API/network errors render a friendly message in the `.msg` area and log details to the console.

## Accessibility & UX

- Large, high-contrast UI with clear labels
- Keyboard accessible form controls
- Logical focus order
- Responsive down to small screens with rotated swap icon and stacked controls

## Security Notes

- Front-end apps cannot fully hide API keys. For production, proxy requests through your own backend to protect secrets and add rate-limiting.
- Use HTTPS-only endpoints.

## Possible Improvements

- Add a currency swap button (swap `from` and `to`)
- Persist last selections and amount in `localStorage`
- Display historical charts (e.g., via a charting lib)
- Add unit tests for formatting and calculation
- Internationalization (number/date formatting per locale)
- Offline fallback with cached last-known rates

## Deployment

This is a static site; you can host it anywhere:

- GitHub Pages
  - Push to `main` and enable Pages for the repo.
  - Ensure paths are relative (already the case).
- Netlify/Vercel
  - Drag-and-drop the folder or connect the repo.
  - No build command required.

## License

Specify a license if you intend this to be open source (e.g., MIT). If omitted, all rights reserved.

## Author

- Your Name
- LinkedIn: <your-linkedin>
- Email: <your-email>

## Acknowledgments

- Currency data by [CurrencyAPI](https://currencyapi.com/)
- Flags by [Flags API](https://flagsapi.com/)
- Icons by [Font Awesome](https://fontawesome.com/)
