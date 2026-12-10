# IRT_C2 — IRT Inventory & Velociti Requests

Stock by location, upcoming deployments, Velociti requests and counts, live from monday.com.
Single static page (`index.html`), no build step.

## Publish with GitHub Pages
1. Upload `index.html` (and this README) to the root of the `IRT_C2` repository.
2. Repository **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`. Save.
3. After a minute the site is at `https://insightrisktech.github.io/IRT_C2/`.

## Signing in
Each person pastes their own monday.com API token the first time they open the page
(monday.com → profile picture → **Developers** → **My access tokens** → Show → copy).
The token is stored only in that browser. "Change monday token" at the bottom of the page clears it.
The page can do whatever that person can do in monday.com.

**Never commit a monday.com token to this repository.** GitHub Pages sites are public.

## Boards used (monday.com)
IRT Parts & Stock 18443351675 · Inventory Movements 18443352137 · Velociti Requests 18435111203 ·
Equipment Manager & Forecasting 18407540019 (subitems 18407540086) · Accounts 9554269814.
Column IDs are set at the top of the script in `index.html`.

## How it talks to monday.com
The first `<script>` block is a small adapter that sends the app's reads and writes to
`https://api.monday.com/v2` with the user's token. Opened inside Claude, the same file uses Claude's
monday.com connector instead.
