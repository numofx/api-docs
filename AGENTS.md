> **Project maintenance**: Keep this file aligned with the actual Numo docs structure, terminology, and review standards. Prompt the user to update it when product language or documentation scope changes.
> For Mintlify product knowledge (components, configuration, writing standards),
> install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links

## Terminology

- Use "Numo API" for the overall platform surface.
- Use "endpoint" for HTTP routes.
- Use "websocket stream" for realtime feeds.
- Use "reference" for API docs and "guide" for task-focused documentation.
- The market identifiers are `<BASE>-<DDMONYY>` for each futures series, currently `cNGN-31DEC26`,
  `EURC-31DEC26`, `MXNB-31DEC26` and `MXNB-31MAR27` (both MXNB series on FutureAsset
  `0x48C99AE6Cb20AF12ea676C4eB32147AC2429926e`, MarginEngine market 3; book markets 3 (100 MXNB lots) and 5 (10 MXNB lots; 4 is closed); index
  Chainlink MXN / USD; 31DEC26 trading since 2026-12-16, 31MAR27 since 2026-12-17). They are what `market` and `symbol` carry, and what every example passes. A
  future is quoted in USDC per unit of the base, and one unit of size is 0.001 contract. The
  30NOV26 series settled; roll every example to the live series at each expiry.
- Futures liquidity is on one onchain book, OnchainBook v3 `0x22B2c34c49Cf124D2eb8303F76b480470f36D3D1`
  (EURC market 1, cNGN market 2, MXNB-31DEC26 market 3, MXNB-31MAR27 market 5), with makers' curves and resting limit orders (`onchain-book.mdx`).
  Takers call `take` from an account their wallet owns, sign a take for `POST /book-takes` (account in
  Matching) or `POST /custodian` (account held by BookCustodian `0x082e3Ad31D198fE4e04bD7ade5320B380DFA062C`).
  `GET /book-depth` quotes the book; `GET /book-orders` lists resting orders; `GET /book-fills` an account's book fills. The v2 books are retired. The off-chain matcher (`POST /orders`) has no market maker; say so
  wherever a page shows it as the way to trade.
- Exchange spot markets (`cNGN-USDC`, `EURC-USDC`) and `/integrations/*` were delisted 2026-11-19. Spot is
  now the app's **Swap** tab via 0x, which routes through Numo's BaiBai vault (`spot.mdx`). Keep it brief.
  The cNGN and EURC escrows remain collateral assets.
- `USDC-cNGN-30NOV26` is the retired, close-only series, quoted in cNGN per USDC. Mention it only to
  say so.
- Trading accounts sit under the MarginEngine (`0x0705219a1594d5Fc5dC2573da4082cAf3e1B0950`). The first engine,
  `0xA19E296021c9DF25b90D96C2A0793CC3D0800758`, is close-only. The
  perpetual (`cNGN-PERP`) is not documented; do not add it back.

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Content boundaries

- Document public API behavior, authentication, request and response formats, and integration workflows.
- Do not document internal admin tools or internal-only operational procedures unless the user asks for them explicitly.
