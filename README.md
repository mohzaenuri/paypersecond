# PayPerSecond

Content paid per second via Fiber Network micropayments (CKB).

PayPerSecond is an entry for the [Show Me the Use Case: Fiber Network Product Hackathon](https://ckboost.netlify.app/campaign/0x279c0e333974713deec12ddb210bb787ae07ae54b884cbc141d26fe9f03ca450) ($20,000 prize pool). Creators charge viewers per second of content consumed, settled over Fiber payment channels on CKB — no subscription, no upfront payment. Open an article or video, the channel streams micropayments per second; close it and the payment stops.

## Status

Scaffold stage (29 Nov 2026). Build period: 4–18 Dec 2026. Submissions close 19 Dec 2026 06:59 WIB.

## Tech

- Vite + React 19 + TypeScript
- [@nervosnetwork/fiber-js](https://www.npmjs.com/package/@nervosnetwork/fiber-js) 0.10.1 — runs a Fiber node in the browser (WASM)
- CKB testnet

## Run it

```bash
npm install
npm run dev     # http://localhost:5173
npm run build   # production build
```

## Links

- Fiber Network docs: https://fiber.world
- Hackathon announcement: https://talk.nervos.org/t/show-me-the-use-case-fiber-network-product-hackathon-announcement/11371
