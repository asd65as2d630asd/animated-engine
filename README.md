This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## TradingView Pine Script Indicator

This repository includes a professional **TradingView Pine Script indicator** for detecting the "no close sweep + rejection" trading strategy across multiple timeframes.

### Quick Access

📁 **Location**: `/pine-scripts/` directory

📄 **Files**:
- `no_close_sweep_rejection.pine` - Main indicator code (copy/paste into TradingView)
- `README.md` - Complete documentation and usage guide
- `TESTING_GUIDE.md` - Detailed testing instructions for all markets
- `QUICK_REFERENCE.md` - Quick reference and cheat sheets

### Features

- ✅ **Multi-timeframe analysis** (3m, 5m, 15m - customizable)
- ✅ **Universal compatibility** (Forex, commodities, crypto, stocks, indices)
- ✅ **Smart alerts** (trigger only on candle close, no false signals)
- ✅ **Visual indicators** (labels, target lines, info table)
- ✅ **No repainting** (signals are final and don't change)
- ✅ **Pine Script v5** (latest TradingView version)

### Quick Start

1. Open TradingView Pine Editor (Alt+E)
2. Copy code from `/pine-scripts/no_close_sweep_rejection.pine`
3. Paste into Pine Editor and save
4. Add to chart and configure alerts

**Full documentation**: See `/pine-scripts/README.md` for complete setup instructions, strategy explanation, and optimization guide.

---

## Next.js Application

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
