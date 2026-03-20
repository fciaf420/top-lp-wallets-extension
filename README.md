# Top LP Wallets - Chrome Extension

View top liquidity provider wallets on Meteora DLMM pools, powered by LP Agent.

## Installation

### 1. Get Your API Keys

#### LP Agent API Key (required)

1. Go to [portal.lpagent.io](https://portal.lpagent.io/)
2. Sign up / log in (email, Google, or Discord)
3. Select a plan:
   - **Free** - $0/month, 5 requests per minute
   - **Premium** - $20/month, 10 requests per minute
   - **Enterprise** - $40/month, 20 requests per minute
4. Generate your API key from the dashboard
5. Copy the key (starts with `lpagent_`)

Full API docs: [docs.lpagent.io](https://docs.lpagent.io/api-key-dashboard/dashboard)

#### Jupiter API Key (required for token data)

1. Go to [portal.jup.ag](https://portal.jup.ag/)
2. Sign up with your email
3. Generate an API key (takes 2-5 minutes to activate)
4. Copy the key

The free tier gives you 60 requests per minute, which is plenty for this extension.

Full API docs: [dev.jup.ag/portal/setup](https://dev.jup.ag/portal/setup)

### 2. Configure the Extension

1. In the extension folder, copy `config.example.js` to `config.js`:
   ```
   cp config.example.js config.js
   ```
2. Open `config.js` and replace the placeholder values with your actual keys:
   ```js
   const CONFIG = {
     LP_AGENT_API_KEYS: [
       "lpagent_your_key_here",
     ],
     JUP_API_KEY: "your_jupiter_key_here",
     API_BASE: "https://api.lpagent.io/open-api/v1",
   };
   ```

You can add multiple LP Agent keys to rotate between them and avoid rate limits (each key gets its own 5 RPM allowance on the free tier).

### 3. Load in Chrome

1. Open Chrome and go to `chrome://extensions/`
2. Enable **Developer mode** (toggle in the top right)
3. Click **Load unpacked**
4. Select the extension folder (the one containing `manifest.json`)
5. The extension icon should appear in your toolbar

### 4. Use It

1. Go to any Meteora DLMM pool page: `https://app.meteora.ag/dlmm/<pool-address>`
2. The extension overlay will load automatically
3. Click any wallet row to see detailed revenue, positions, and token holdings

## Updating

After making changes to extension files:
1. Go to `chrome://extensions/`
2. Click the refresh icon on the extension card
3. Reload the Meteora page

## Troubleshooting

- **"Overview data unavailable"** - The LP Agent API may be slow to respond. Wait a moment and click the wallet again.
- **Rate limit errors** - Add more LP Agent API keys to `config.js` to increase your request capacity.
- **Extension not showing** - Make sure you're on a `https://app.meteora.ag/dlmm/` page and the extension is enabled.
- **Console debugging** - Open DevTools (F12) and filter console by `[TLW]` to see API responses and debug info.
