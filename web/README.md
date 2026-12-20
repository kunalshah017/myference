# Myference web

The Myference marketplace and account/provider console. It uses React, TypeScript, Vite, TanStack Query, and Viem.

```bash
npm install
npm test -- --run
npm run lint
npm run build
npm run dev
```

Build-time environment variables (Vite reads them when you run `dev` or `build`):

| Variable | Default | Purpose |
|---|---|---|
| `VITE_MYFERENCE_API_URL` | empty (same origin) | Broker API base URL |
| `VITE_MONAD_RPC_URL` | `https://testnet-rpc.monad.xyz` | RPC used by the wallet client |
| `VITE_MONAD_EXPLORER_URL` | `https://testnet.monadexplorer.com` | Explorer links for transactions |

The application renders no sample marketplace records. Models, providers, balances, requests, receipts, and Monad transactions must come from the real control-plane API or confirmed chain state.
