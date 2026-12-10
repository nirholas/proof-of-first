# Proof of First

Proof of First (the `proof-of-first` repository) is a static browser tool that wraps the text you type (the built-in example is a claim, a canonical URL and a context line) whole in a SHA-256 hashed JSON `claim` record, and measures that record against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/proof-of-first/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name and the old tagline ("signed first-of-kind record"), it proves nothing and records nothing on chain. `createdAt` is your own browser clock, `verification` is a fixed list of three labels, and nothing is signed, published or looked up. The text is not parsed either: the "Canonical URL" line is just part of the text. A SHA-256 hash by itself does not show when the text was written or that it was written first.

## What it does

1. You edit a text box. Any text. The default is:

   ```
   Claim: I made this first.
   Canonical URL: https://example.com/artifact
   Context: permanent proof with a content digest.
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`proof`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your whole trimmed text as `claim` (so it appears in the JSON in plain form), plus `verification`, a fixed list of three labels (`contentHash`, `ownerSignature`, `blockTime`) that is the same for every input. Nothing is verified or looked up.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `proof-of-first-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not sign or publish anything, read a block time, check that a claim is original, fetch or validate the canonical URL, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/proof-of-first
cd proof-of-first
npm test          # checks concept.json and app.js
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Proof of First?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that stores your text in a hashed JSON `claim` record with fixed verification labels and shows how it sizes against Solana transaction v1.

### Does it prove that I was first?

No. Nothing in the code checks priority or originality, and the output carries no on-chain evidence. The record holds your text and a hash of it. Anyone can make the same record for the same text at any time, so the JSON alone shows nothing about who wrote it first.

### Where does the timestamp come from?

From `new Date().toISOString()` in your browser when you press Generate, so it is only as honest as your clock. The `blockTime` entry in `verification` is a label, not a value read from Solana.

### Does it check the canonical URL?

No. The page makes no network request, so it never fetches the URL, and it does not parse the line. `Canonical URL: https://example.com/artifact` is plain text inside `claim`.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

Free text. The whole trimmed text is stored as `claim`; nothing is parsed.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/proof-of-first&type=Date)](https://www.star-history.com/#nirholas/proof-of-first&Date)

<!-- three.ws:growth -->
## Support the project

If proof-of-first saves you time, **[star it on GitHub](https://github.com/nirholas/proof-of-first)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=proof-of-first%3A%20Hash%20a%20text%20claim%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fproof-of-first) · [Share on Bluesky](https://bsky.app/intent/compose?text=proof-of-first%3A%20Hash%20a%20text%20claim%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fproof-of-first) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fproof-of-first) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fproof-of-first&t=proof-of-first%3A%20Hash%20a%20text%20claim%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fproof-of-first&title=proof-of-first%3A%20Hash%20a%20text%20claim%20into%20a%20JSON%20record%20with%20a%20Solana%20v1%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/proof-of-first` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/proof-of-first/issues) or [start a discussion](https://github.com/nirholas/proof-of-first/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/proof-of-first)](https://github.com/nirholas/proof-of-first/graphs/contributors)

<!-- /three.ws:growth -->
