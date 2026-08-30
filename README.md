# Currency Converter 💱

Simple static app. Convert amount between currencies, live rate, flag icons.

## Feature

- 150+ currency, dropdown pick
- Flag show per currency (flagsapi.com)
- Live rate via free currency-api (jsdelivr CDN)
- No backend, no build step, pure HTML/CSS/JS

## Demo

https://currency-convertor-taupe-six.vercel.app/

## Stack

- HTML + CSS (vanilla)
- JS (vanilla, no framework)
- [@fawazahmed0/currency-api](https://github.com/fawazahmed0/currency-api) — rate data
- [FlagsAPI](https://flagsapi.com/) — flag images

## File

```
.
├── index.html   # markup
├── style.css    # style
├── codes.js     # currency → country code map
└── app.js       # logic: populate dropdown, fetch rate, convert
```

## How Work

1. Page load → `codes.js` fill both dropdown with currency list
2. Default: From = USD, To = INR
3. Click "Get Exchange Rate" → fetch rate from CDN → compute → show result
4. Change currency → flag icon update auto

## Run Local

Clone repo, open `index.html`. No install need.

```bash
git clone https://github.com/Doremon-tech-svg/Currency-Convertor
cd currency-converter
open index.html
```

## Known Limit

- Some currency code outdated (e.g. `ANG`, `ZWD`) — API may not have rate for these, fallback needed
- No error handle if fetch fail
- No caching, hit CDN every convert click

## License

MIT
