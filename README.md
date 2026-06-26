# mina-broadcast-transaction

Client-side web app to broadcast a signed Mina transaction to the network.

**Try it out:** https://t4top.github.io/mina-broadcast-transaction/

## Features

- **Paste & broadcast** — paste a signed Mina transaction JSON and broadcast it
- **Dual-channel** — sends via both REST (MinaExplorer) and GraphQL (MinaScan) in parallel for redundancy
- **Auto-detect type** — detects Payment vs Delegation from the payload
- **Forgiving parser** — handles single quotes, unquoted keys, and trailing commas
- **Format & Clear** — one-click JSON formatting and textarea clearing
- **Copy hash** — copy the resulting transaction hash to clipboard
- **Dark mode** — toggle persisted in localStorage

## Usage

1. Go to [t4top.github.io/mina-broadcast-transaction/](https://t4top.github.io/mina-broadcast-transaction/)
2. Paste a signed Mina transaction JSON into the textarea
3. Select **Mainnet** or **Devnet**
4. Click **Broadcast Transaction**
5. View results from both API channels

Or run locally — no build step required:

```bash
git clone https://github.com/t4top/mina-broadcast-transaction.git
cd mina-broadcast-transaction
open index.html
```

For proper fetch behavior, serve with any HTTP server:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Tech stack

Vanilla HTML, CSS, and JavaScript — zero dependencies, no build tools.

## License

GNU General Public License v3. See [LICENSE](LICENSE).
