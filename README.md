# GasFree Badge

A beginner-friendly dApp on Base Sepolia powered by the Universal Gas Framework. Skip the ETH funding step — sign in, act on-chain, and let UGF settle your gas in Mock USD.

## Features

- **Gasless Transactions**: Mint badges without holding ETH
- **UGF Integration**: Powered by Universal Gas Framework
- **Step-by-Step Flow**: Visual 4-step transaction process
- **Modern UI**: Built with TanStack Start, React 19, and Tailwind CSS
- **Wallet Support**: EIP-191 wallet signature → JWT authentication

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

```bash
npm install
```

### Environment Variables

Copy `.env.example` to `.env` and configure if needed:

```bash
cp .env.example .env
```

### Development

```bash
npm run dev
```

The app will be available at `http://localhost:5173`

### Build

```bash
npm run build
```

### Preview

```bash
npm run preview
```

## Project Structure

```
src/
├── components/
│   ├── badge/          # Badge-related components (ClaimModal, BadgeCard)
│   ├── site/           # Page components (Hero, Dashboard, Navbar, Footer)
│   └── ui/             # UI components (Button, Card, Input, Label)
├── hooks/              # Custom React hooks (useWallet, useCollection)
├── lib/                # Utilities (constants, utils, error handling)
├── routes/             # Page routes
├── services/           # UGF service integration
├── styles.css          # Global styles
├── contractConfig.js   # Contract configuration
└── abi.json            # Contract ABI
```

## Technology Stack

- **Framework**: TanStack Start (React Router + SSR)
- **UI**: React 19, Tailwind CSS 4
- **Blockchain**: ethers.js, @tychilabs/ugf-testnet-js
- **Icons**: Lucide React
- **Build**: Vite

## License

MIT
