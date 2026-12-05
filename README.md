# AI Analyst Pro

A single-file web app that turns a few inputs (ticker, price, timeframe, context) into a structured trade idea: signal, entry range, stop loss, targets, risk:reward and key risks, for equity and options. It uses the Google Gemini API directly from your browser.

## Important limitations

- **No live market data.** The AI only sees what you type. Support, resistance, targets and option strikes are estimates, not verified chart readings.
- **Not investment advice.** For education and idea generation only. Verify every level on your own chart and size positions to a loss you can afford.
- Options and small-cap stocks can lose money quickly.

## Features

- Equity, options, or both
- Intraday to long-term timeframes
- NSE/BSE, US markets and crypto
- Structured output cards (signal, R:R, confidence)
- "Copy prompt" mode to use with any AI chat instead of the API
- Clear-output button
- Light and dark mode
- No build step, no dependencies

## Run locally

1. Download or clone this repo.
2. Open `index.html` in a browser.
3. Open **Gemini API settings**, paste your key from https://aistudio.google.com/app/apikey, and optionally tick "Remember".
4. Fill in the stock details and click **Generate analysis**.

If the default model name stops working, change it in the Model field (see Google's current model list).

## Host it free with GitHub Pages

1. Push the repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Your app will be live at `https://<your-username>.github.io/<repo-name>/` after a minute or two.

## Security

- The API key is typed into your browser and sent only to Google. If you tick "Remember", it is stored in that browser's localStorage.
- **Never hard-code your key in `index.html` or commit it.** Anyone who sees it can use your quota.
- If a key leaks, delete it in Google AI Studio and create a new one.

## License

MIT, see `LICENSE`.
