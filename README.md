#  Multichain Launchpad Kit

A flexible, open-source launchpad solution for deploying token sale platforms across multiple EVM-compatible blockchains. Built with React and ethers.js.

## Features

- Multi-Chain Support: Configure for any EVM-compatible network
- IPFS Integration: Metadata storage with Infura IPFS support
- DEX Compatibility: Support for Uniswap V2-style DEXs
- Admin Dashboard: Complete control over launchpad settings
- Responsive Design: Mobile-friendly interface

## Quick Start

### Prerequisites

- Node.js 16+
- Yarn or npm
- Infura IPFS account
- Domain name

### Installation

1. Clone the repository
```bash
git clone https://github.com/your-username/multichain-launchpad-kit.git
cd multichain-launchpad-kit
```

2. Install dependencies
```bash
yarn install
```

3. Add blockchain networks
Edit `src/config/networksInfo.js`:

```javascript
export const networks = {
  137: {
    name: "Polygon",
    rpc: "https://polygon-rpc.com/",
    chainId: 137,
    explorer: "https://polygonscan.com",
    baseCurrency: {
      decimals: 18,
      name: "MATIC",
      symbol: "MATIC"
    },
    wrappedToken: {
      address: "0x0d500B1d8E8eF31E21C99d1Db9A6444d3ADf1270",
      name: "Wrapped MATIC",
      symbol: "WMATIC"
    }
  }
};
```

4. Configure DEX routers
```javascript
export const chainRouter = {
  137: [
    {
      name: "QuickSwap",
      FACTORY: "0x5757371414417b8C6CAad45bAeF941aBc7d3Ab32",
      WETH: "0x0d500B1d8E8eF31E21C99d1Db9A6444d3ADf1270",
      ROUTER: "0xa5E0829CaCEd8fFDD4De3c43696c57F7D7A678ff",
    }
  ]
};
```

### Deployment

1. Build the application
```bash
yarn build
```

2. Deploy to hosting
- Upload `build/` folder contents to web server
- Configure domain DNS settings
- Ensure HTTPS is enabled

3. Initial Setup
- Access deployed application
- Connect wallet and set admin account
- Configure IPFS settings
- Set up WebSocket RPC
- Deploy launchpad contracts

## Network Configuration

### Required Network Parameters

```javascript
{
  name: "Network Name",
  rpc: "https://rpc.url",
  chainId: 1,
  explorer: "https://explorer.url",
  baseCurrency: {
    decimals: 18,
    name: "Currency Name",
    symbol: "SYMBOL"
  },
  wrappedToken: {
    address: "0x...",
    name: "Wrapped Token",
    symbol: "wSYMBOL"
  }
}
```

### Required DEX Parameters

```javascript
{
  name: "DEX Name",
  FACTORY: "0x...",
  WETH: "0x...",
  ROUTER: "0x..."
}
```

## Advanced Configuration

### Custom Domain Setup
Edit `src/utils/utils.js`:

```javascript
export const getCurrentDomain = () => {
  return "your-launchpad.com";
};
```

## Contributing

1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Open Pull Request

## License

MIT License - see LICENSE file for details.

## Support

If you encounter issues:
1. Check Network Configuration guide
2. Verify RPC endpoints
3. Ensure contracts are properly deployed
4. Open GitHub issue with details

## Useful Links

- [Ether.js Documentation](https://docs.ethers.org/)
- [Infura IPFS Documentation](https://infura.io/docs/ipfs)
- [MetaMask Chain Configuration](https://chainlist.org/)
