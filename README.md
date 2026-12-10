# Hunaifa's Gold

A single-screen gold coin tracker for GitHub Pages. The default coin is 2 g of 22K gold purchased in Hyderabad on August 7, 2026.

The purchase total was ₹29,100, including charges and GST. The purchase date USD/INR reference rate was 95.15, making the original dollar cost about $305.83. The estimate is the latest published India benchmark for the selected karat multiplied by the coin's weight. It is indicative, not a jeweller's buyback offer. Today's USD value uses the latest USD/INR reference rate. Dollar change compares today's converted value with the original dollar cost.

The gear opens editing for the coin details and an optional local Hyderabad or Malabar rate. Changes are saved only in that browser's local storage. The gold rate comes from the [India API IBJA bullion feed](https://api.dharun.dev/docs/bullion), with [snapdata](https://snapdata.dev/docs/) as a fallback only when its data is recent. Both are rejected if the rate is more than five days old. USD/INR comes from [Frankfurter reference FX rates](https://frankfurter.dev/). The receipt is intentionally not included in the repository or published site.

To preview locally, run `python3 -m http.server 8000` here and open `http://localhost:8000`.

Cloudflare Pages deploys from `main` through [the GitHub workflow](.github/workflows/deploy-cloudflare.yml) whenever a site file changes. The workflow uploads only `index.html`, `styles.css`, and `app.js` to the existing `hunaifagold` Direct Upload project. It requires a GitHub Actions secret named `CLOUDFLARE_API_TOKEN` with Cloudflare Pages Edit permission for this account.
