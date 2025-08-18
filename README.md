# Favorites App (Anchor + Solana)

This project is an **Anchor-based Solana program** that lets users store and manage their favorites list.  
It uses **Program Derived Accounts (PDAs)** to ensure each user can only update their own data securely.

## 📌 Features
- Built with [Anchor](https://www.anchor-lang.com/) on Solana
- Rust-based smart contract
- TypeScript + Mocha tests
- Automated formatting with Prettier
- Fully localnet compatible

## 🛠 Setup & Installation
```bash
# Install dependencies
pnpm install

# Build Solana program
anchor build

# Run tests
anchor test
