# Renewable Energy Certificates (RECs) Trading Platform

## Overview

The Renewable Energy Certificates (RECs) Trading Platform is a blockchain-based marketplace built on the Stacks blockchain using Clarity smart contracts. This decentralized platform enables the issuance, verification, trading, and retirement of renewable energy certificates, facilitating corporate sustainability commitments and green energy accountability in a transparent and immutable manner.

## What are Renewable Energy Certificates?

Renewable Energy Certificates (RECs), also known as Green Tags or Renewable Energy Credits, represent proof that 1 megawatt-hour (MWh) of electricity was generated from a renewable energy source and fed into the grid. RECs allow organizations to claim renewable energy usage even when they cannot physically source renewable power, supporting the growth of renewable energy infrastructure.

## Features

### 1. **Certificate Issuance**
- Register renewable energy generators (solar, wind, hydro, biomass, geothermal)
- Issue RECs tied to verified energy generation
- Automatic unique certificate ID generation
- Timestamp and block-height tracking for audit trails
- Support for various renewable energy types

### 2. **Generation Verification**
- Third-party verifier registration and management
- Multi-step verification process for energy generation claims
- Verifier authorization and credential tracking
- Immutable verification records on blockchain
- Prevention of double-issuance

### 3. **REC Trading & Marketplace**
- List RECs for sale with custom pricing
- Browse available RECs by energy type and vintage
- Peer-to-peer trading functionality
- Automatic ownership transfer on purchase
- Transaction history and provenance tracking
- Price discovery through open marketplace

### 4. **Corporate Commitment Tracking**
- Companies can register sustainability commitments
- Track REC purchases against renewable energy goals
- Monitor progress toward carbon neutrality targets
- Transparent reporting for stakeholders
- Annual commitment tracking and verification

### 5. **Certificate Retirement**
- Permanent retirement of RECs to claim renewable energy usage
- Prevention of double-counting
- Retirement records linked to corporate commitments
- Compliance reporting for regulatory requirements
- Immutable retirement certificates

## Smart Contract Architecture

### REC Trader Contract (`rec-trader.clar`)

The main contract manages all core functionality:

- **Data Maps**: Store generators, certificates, verifiers, trades, corporate commitments, and retirements
- **Public Functions**: Enable certificate issuance, verification, trading, commitment tracking, and retirement
- **Read-Only Functions**: Query certificate details, ownership, trading status, and commitment progress
- **Error Handling**: Comprehensive error codes for validation and business logic
- **Access Control**: Role-based permissions for generators, verifiers, and buyers

## Technical Specifications

- **Blockchain**: Stacks (Bitcoin Layer 2)
- **Smart Contract Language**: Clarity
- **Development Tool**: Clarinet
- **Testing Framework**: Vitest with Clarinet bindings
- **Certificate Standard**: 1 REC = 1 MWh renewable energy generation

## Project Structure

```
Renewable-energy-certificates/
├── contracts/
│   └── rec-trader.clar              # Main REC trading contract
├── tests/
│   └── rec-trader.test.ts           # Contract tests
├── settings/
│   ├── Devnet.toml                  # Development network config
│   ├── Testnet.toml                 # Testnet configuration
│   └── Mainnet.toml                 # Mainnet configuration
├── Clarinet.toml                     # Project configuration
├── package.json                      # Node.js dependencies
└── README.md                         # This file
```

## Getting Started

### Prerequisites

- [Clarinet](https://docs.hiro.so/clarinet) installed
- Node.js and npm (for testing)
- Git

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Renewable-energy-certificates
```

2. Install dependencies:
```bash
npm install
```

3. Check contract syntax:
```bash
clarinet check
```

4. Run tests:
```bash
clarinet test
```

## Usage Examples

### Issuing RECs

Renewable energy generators register and issue certificates for verified energy generation:

```clarity
(contract-call? .rec-trader issue-certificate u100 u1 u2024)
;; Issues 100 RECs for solar energy generated in 2024
```

### Trading RECs

Certificate owners can list RECs for sale and buyers can purchase:

```clarity
(contract-call? .rec-trader list-for-sale u1 u50)
;; List certificate #1 for sale at 50 STX

(contract-call? .rec-trader purchase-certificate u1)
;; Purchase certificate #1
```

### Retiring RECs

Companies retire certificates to claim renewable energy usage:

```clarity
(contract-call? .rec-trader retire-certificate u1 u1)
;; Retire certificate #1 for commitment #1
```

## Energy Types Supported

1. **Solar** - Photovoltaic and concentrated solar power
2. **Wind** - Onshore and offshore wind farms
3. **Hydro** - Hydroelectric generation (small and large scale)
4. **Biomass** - Organic material combustion for energy
5. **Geothermal** - Earth heat energy generation

## Use Cases

### For Renewable Energy Generators
- Monetize renewable energy generation beyond electricity sales
- Access broader markets for renewable energy credits
- Build reputation through verified generation records
- Transparent transaction history

### For Corporations
- Meet sustainability and carbon neutrality goals
- Demonstrate environmental commitment to stakeholders
- Comply with renewable energy mandates
- Track and report renewable energy usage transparently

### For Traders & Brokers
- Facilitate REC transactions between generators and buyers
- Arbitrage opportunities across different energy types and vintages
- Build liquidity in renewable energy markets
- Transparent price discovery

### For Regulators & Auditors
- Immutable records for compliance verification
- Real-time monitoring of renewable energy certificate markets
- Prevention of fraud and double-counting
- Transparent audit trails

## Benefits of Blockchain Implementation

1. **Transparency**: All transactions visible and auditable on blockchain
2. **Immutability**: Prevention of fraud and certificate tampering
3. **Efficiency**: Automated trading without intermediaries
4. **Trust**: Decentralized verification eliminates single points of failure
5. **Global Access**: Borderless marketplace for renewable energy certificates
6. **Cost Reduction**: Lower transaction costs compared to traditional REC markets
7. **Real-Time Tracking**: Instant visibility into certificate status and ownership

## Compliance & Standards

This platform is designed to align with:
- Green-e Energy certification standards
- EPA Green Power Partnership requirements
- Renewable Energy Guarantee of Origin (REGO) principles
- International REC Standard (I-REC)
- State and national renewable portfolio standards (RPS)

## Security Features

- **Double-Issuance Prevention**: Verification workflow prevents duplicate certificates
- **Ownership Verification**: Only certificate owners can list for sale or retire
- **Verifier Authorization**: Only approved verifiers can validate generation claims
- **Immutable Records**: All transactions permanently recorded on blockchain
- **Access Control**: Role-based permissions for different operations

## Future Enhancements

- Integration with smart meters for automated generation verification
- Support for fractional certificate trading
- Carbon offset credit integration
- Multi-year commitment tracking
- Advanced marketplace features (auctions, bulk purchases)
- Mobile application for certificate management
- API for enterprise integration
- Automated compliance reporting

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Write or update tests
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For questions or issues, please open an issue in the GitHub repository.

## Disclaimer

This system is provided for demonstration and development purposes. Ensure compliance with all applicable renewable energy certificate regulations and standards in your jurisdiction before using in production environments. Certificate values and trading should comply with local market rules and regulations.
